<template>
  <div class="tab-content-wrapper">
    <div>
      <BsBox title="" boxType="info" :closable="true" class="blue-info-box">
        <div>
          <p class="blue-box-text">Analyze your matches and modify their status in the “match” row.</p>
          <p class="blue-box-text">
            To have a general view of all the data, go to the
            <a @click="goToTab(1)" class="tab-link" style="text-decoration: underline;">"Full table"</a> menu tab.
          </p>
        </div>
      </BsBox>
    </div>
  </div>

  <div class="buttons-alignment">
    <div class="q-gutter-sm q-pa-sm">
      <BsButton class="bs-secondary-button bs-font-medium-3-normal" unelevated dense @click="previousId">
        <BsIcon name="chevron-left" /> Previous
      </BsButton>
    </div>
    <div class="star-class">
      <img src="@/assets/images/star.png" alt="Star Icon" />
    </div>
    <div class="bs-font-medium-3-normal">
      {{ id.primary_id_name === "primary_id" ? id.primary_id_name : id.primary_id_name.replace(/^primary_/, '') }}
    </div>
    <div class="q-pa-sm" :style="{ 'max-width': '300px' }">
      <BsSelect v-model="selected_id" :all-options="options.id_list" label="" />
    </div>
    <div class="bs-font-medium-3-normal">{{ selected_id_occurences }} items</div>
    <div class="q-gutter-sm q-pa-sm">
      <BsButton class="bs-secondary-button bs-font-medium-3-normal" unelevated dense @click="nextId">
        Next
        <BsIcon name="chevron-right" />
      </BsButton>
    </div>
  </div>

  <div style="padding-left: 24px;padding-right: 16px;">
    <div class="bs-table-top-container bs-table-name bordered">
      Focus Table
    </div>

    <div class="table-box-wrapper">
      <!-- PRIMARY GRID -->
      <div
        class="q-pa-sm headless-table"
        :style="{ width: '30%', height: `${Math.max((rows_primary.length + extra_cols_secondary.length + 3) * 41 + 10, 100)}px` }"
      >
        <BsGrid
          title="Primary dataset"
          :rows="rows_primary"
          :columns="columns_primary"
          :row-selection="selection"
          :enable-cell-text-selection="true"
        >
          <template #searchBoxLegend>
            <div class="search-box-legend">
              <i class="dku-icon-star-fill-16" style="margin-right: 7px;"></i>
              <b style="font-size: 16px" font-style: normal>Primary dataset</b>
            </div>
          </template>
        </BsGrid>
      </div>

      <div></div>

      <!-- SECONDARY GRID -->
      <div
        class="q-pa-sm headless-table"
        :style="{ width: '70%', height: `${Math.max((rows_secondary.length + extra_cols_secondary.length + 3) * 41 + 10, 100)}px` }"
        v-if="showGrid"
      >
        <!-- Controls for per-feature JSON comments -->
        <div class="q-pa-sm" style="display:flex; align-items:center; gap:12px;">
          <div style="min-width: 260px;">
            <BsSelect
              v-model="selectedSecondaryIdx"
              :all-options="secondaryRecordOptions"
              label="Secondary record"
            />
          </div>

          <BsButton
            class="bs-secondary-button bs-font-medium-3-normal"
            unelevated
            dense
            @click="openFeatureCommentsEditor"
            :disabled="!secondaryRecordOptions || secondaryRecordOptions.length === 0"
          >
            Edit feature comments
          </BsButton>
        </div>

        <BsGrid title="Secondary dataset" :rows="rows_secondary" :columns="columns_secondary" :row-selection="selection">
          <template #searchBoxLegend>
            <div class="search-box-legend">
              <b style="font-size: 16px" font-style: normal>Secondary dataset</b>
            </div>
          </template>
        </BsGrid>
      </div>
    </div>
  </div>

  <!-- Modal editor for per-feature comments JSON -->
  <div v-if="showFeatureCommentsEditor" class="feature-comments-modal-backdrop">
    <div class="feature-comments-modal">
      <div class="feature-comments-modal-header">
        <div class="bs-font-medium-3-normal">
          Feature comments — secondary: {{ selectedSecondaryId || 'N/A' }}
        </div>
        <button class="feature-comments-close" @click="closeFeatureCommentsEditor">✕</button>
      </div>

      <div class="feature-comments-body">
        <div v-for="f in comparableFeatures" :key="f.name" class="feature-comments-row">
          <div class="feature-comments-feature">
            <div style="display:flex; align-items:center; gap:8px;">
              <span><b>{{ f.name }}</b></span>
              <span class="feature-pill" :class="f.isMatch ? 'pill-match' : 'pill-mismatch'">
                {{ f.isMatch ? 'match' : 'no match' }}
              </span>
            </div>
            <div class="feature-values">
              <span class="value-chip">P: {{ f.primaryValue }}</span>
              <span class="value-chip">S: {{ f.secondaryValue }}</span>
            </div>
          </div>

          <div class="feature-comments-input">
            <textarea
              rows="2"
              :placeholder="`Comment for ${f.name}`"
              v-model="featureCommentsDraft[f.name]"
            ></textarea>
          </div>
        </div>
      </div>

      <div class="feature-comments-footer">
        <BsButton class="bs-secondary-button bs-font-medium-3-normal" unelevated dense @click="closeFeatureCommentsEditor">
          Cancel
        </BsButton>

        <BsButton class="bs-primary-button bs-font-medium-3-normal" unelevated dense @click="saveFeatureComments">
          Save
        </BsButton>
      </div>
    </div>
  </div>
</template>

<script>
import image from "@/assets/images/bs-logo.png";
import DropDownComponent from "./DropDownComponent.vue";
import { API } from "@/Api";

// Pinia
import { mapState, mapActions } from "pinia";
import { useTableStore } from "../stores/tableStore";

/**
 * Focus tab: side-by-side primary/secondary view
 * - Primary keys are bold (NOT green)
 * - Secondary keeps green highlight when secondary value equals primary value on primary_table_keys
 * - "comments" lives in webapp_dataset: we store a JSON string like {"feature1":"...", "feature2":"..."}
 *   per (primary_id, secondary_id) row.
 */
export default {
  props: ["render"],
  components: { DropDownComponent },
  name: "FirstTabContent",
  data: function () {
    return {
      image,
      rows_primary: [],
      columns_secondary: [],
      rows_secondary: [],
      selection: "single",
      showGrid: true,

      // NEW: choose which secondary record in 1:N case
      selectedSecondaryIdx: 0,

      // NEW: per-feature comments editor (JSON stored in webapp_dataset.comments)
      showFeatureCommentsEditor: false,
      featureCommentsDraft: {},

      columns_primary: [
        {
          headerName: "col_name",
          field: "col_name",
          align: "left",
          sortable: true,
          cellDataType: "text",
          minWidth: 200,
          cellClass: (params) => {
            if (this.extra_cols_primary.includes(params.value)) return "border-right";
            return params.rowIndex % 2 === 0 ? "even-row" : "odd-row";
          },
        },
        {
          headerName: "col_value",
          field: "col_value",
          align: "center",
          sortable: true,
          cellDataType: "text",
          minWidth: 215,
          // CHANGED: primary keys are bold (no green highlight)
          cellClass: (params) => {
            if (this.extra_cols_primary.includes(params.data.col_name)) return "";
            const base = params.rowIndex % 2 === 0 ? "even-row" : "odd-row";
            const isPrimaryKey =
              this.primary_table_keys && this.primary_table_keys.includes(params.data.col_name);
            return isPrimaryKey ? `${base} bold-cell` : base;
          },
        },
      ],
    };
  },

  emits: ["navigate-to-tab"],

  computed: {
    ...mapState(useTableStore, {
      fullTable: "fullTableData", // this includes webapp_dataset columns (including comments)
      id_occurrences_data: "idOccurrencesData",
      _idList: "idList",
      _primaryIdName: "primaryIdName",
      _secondaryIdName: "secondaryIdName",
      primary_table_keys: "primaryTableKeys",
      secondary_table_keys: "secondaryTableKeys",
      extra_cols_primary: "extraColsPrimary",
      extra_cols_secondary: "extraColsSecondary",
      _selected_id_from_store: "selected_id",
    }),

    options() {
      return { id_list: this._idList };
    },
    id() {
      return { primary_id_name: this._primaryIdName };
    },
    secondary_id() {
      return { secondary_id_name: this._secondaryIdName };
    },

    selected_id: {
      get() {
        return this._selected_id_from_store;
      },
      set(value) {
        this.setSelectedId(value);
      },
    },

    selected_id_occurences() {
      if (!this.selected_id || !this.id_occurrences_data) return 0;
      return this.id_occurrences_data[String(this.selected_id)] || 0;
    },

    // --- Secondary record selector options (based on secondary_id row in the grid) ---
    secondaryRecordOptions() {
      const secIdRow = this.rows_secondary.find((r) => r.col_name === "secondary_id");
      if (!secIdRow) return [];

      const opts = [];
      let j = 0;
      while (true) {
        const key = j === 0 ? "col_value" : `col_value${j + 1}`;
        if (!(key in secIdRow)) break;
        const secId = secIdRow[key];
        opts.push({ label: `${secId}`, value: j });
        j++;
      }
      return opts;
    },

    selectedSecondaryId() {
      const secIdRow = this.rows_secondary.find((r) => r.col_name === "secondary_id");
      if (!secIdRow) return null;
      const key = this.selectedSecondaryIdx === 0 ? "col_value" : `col_value${this.selectedSecondaryIdx + 1}`;
      return secIdRow[key];
    },

    // Features eligible for JSON comments = those that can be highlighted green in Secondary (primary_table_keys)
    comparableFeatures() {
      const features = [];
      if (!this.primary_table_keys) return features;

      for (const row of this.rows_secondary) {
        const featureName = row.col_name;
        if (!this.primary_table_keys.includes(featureName)) continue;

        const primaryValue = this.rows_primary.find((r) => r.col_name === featureName)?.col_value;
        const sKey = this.selectedSecondaryIdx === 0 ? "col_value" : `col_value${this.selectedSecondaryIdx + 1}`;
        const secondaryValue = row[sKey];

        features.push({
          name: featureName,
          primaryValue,
          secondaryValue,
          isMatch: secondaryValue === primaryValue,
        });
      }
      return features;
    },
  },

  methods: {
    ...mapActions(useTableStore, ["updateCell", "setSelectedId", "nextId", "previousId"]),

    goToTab(index) {
      this.$emit("navigate-to-tab", index);
    },

    // --------------------
    // JSON COMMENTS (webapp_dataset.comments)
    // --------------------
    openFeatureCommentsEditor() {
      const existing = this.getExistingCommentsJsonForSelectedPair();
      this.featureCommentsDraft = { ...existing };
      this.showFeatureCommentsEditor = true;
    },

    closeFeatureCommentsEditor() {
      this.showFeatureCommentsEditor = false;
    },

    getMatchingIndicesForSelectedPrimary() {
      const primaryIdColName = this.id.primary_id_name;
      const idColumnObject = this.fullTable?.[primaryIdColName];

      if (!idColumnObject || typeof idColumnObject !== "object") return [];

      const matchingIndices = [];
      for (const index in idColumnObject) {
        if (Object.prototype.hasOwnProperty.call(idColumnObject, index)) {
          if (String(idColumnObject[index]) === String(this.selected_id)) {
            matchingIndices.push(index);
          }
        }
      }
      return matchingIndices;
    },

    getExistingCommentsJsonForSelectedPair() {
      // comments lives in webapp_dataset: available in this.fullTable.comments
      const commentsCol = this.fullTable?.comments;
      if (!commentsCol) return {};

      const matchingIndices = this.getMatchingIndicesForSelectedPrimary();
      if (matchingIndices.length === 0) return {};

      // secondary chosen by position (consistent with your current 1:N pivoting)
      const idx = matchingIndices[this.selectedSecondaryIdx];
      const raw = commentsCol[idx];

      if (!raw) return {};
      try {
        return typeof raw === "string" ? JSON.parse(raw) : raw;
      } catch (e) {
        console.warn("Invalid JSON in comments column:", raw);
        return {};
      }
    },

    async saveFeatureComments() {
      const primary_id = this.selected_id;
      const secondary_id = this.selectedSecondaryId;
      if (!primary_id || !secondary_id) return;

      // Keep only non-empty strings
      const cleaned = {};
      for (const k of Object.keys(this.featureCommentsDraft || {})) {
        const v = this.featureCommentsDraft[k];
        if (v !== undefined && v !== null && String(v).trim() !== "") cleaned[k] = String(v);
      }

      const newJsonString = JSON.stringify(cleaned);

      const oldObj = this.getExistingCommentsJsonForSelectedPair();
      const oldJsonString = JSON.stringify(oldObj);

      const payload = {
        oldvalue: oldJsonString,
        newvalue: newJsonString,
        celltype: "feature_comments",
        primary_id,
        secondary_id,
      };

      try {
        // optimistic update: update store (field is the dataset column name)
        this.updateCell({
          primaryId: primary_id,
          primaryIdColumn: this.id.primary_id_name,
          secondaryId: secondary_id,
          secondaryIdColumn: this.secondary_id.secondary_id_name,
          field: "comments",
          newValue: newJsonString,
        });

        await API.postCellValueChange(payload);
        this.showFeatureCommentsEditor = false;
      } catch (error) {
        console.error("Error saving feature comments:", error);
      }
    },

    // --------------------
    // Main grid build
    // --------------------
    processDataForSelectedId() {
      if (!this.selected_id || !this.fullTable || Object.keys(this.fullTable).length === 0) {
        console.warn("Selected ID is missing or full dataset is not loaded.");
        return;
      }

      try {
        // Step 1: filter indices for selected primary id
        const primaryIdColName = this.id.primary_id_name;
        const idColumnObject = this.fullTable[primaryIdColName];

        if (!idColumnObject || typeof idColumnObject !== "object") {
          console.error(`Primary ID column '${primaryIdColName}' not found or is not an object in the dataset.`);
          this.rows_primary = [];
          this.rows_secondary = [];
          return;
        }

        const matchingIndices = [];
        for (const index in idColumnObject) {
          if (Object.prototype.hasOwnProperty.call(idColumnObject, index)) {
            if (String(idColumnObject[index]) === String(this.selected_id)) {
              matchingIndices.push(index);
            }
          }
        }

        if (matchingIndices.length === 0) {
          console.warn(`No data found for selected ID: ${this.selected_id}`);
          this.rows_primary = [];
          this.rows_secondary = [];
          return;
        }

        // Keep selectedSecondaryIdx in bounds after filtering changes
        if (this.selectedSecondaryIdx > matchingIndices.length - 1) {
          this.selectedSecondaryIdx = 0;
        }

        // Step 2: create subset for those indices
        const filtered_subset = {};
        for (const key in this.fullTable) {
          if (Object.prototype.hasOwnProperty.call(this.fullTable, key)) {
            const originalColumn = this.fullTable[key];
            filtered_subset[key] = matchingIndices.map((index) => originalColumn[index]);
          }
        }

        // Step 3: Primary Table (2 cols: name/value)
        const filteredResult = Object.fromEntries(
          Object.entries(filtered_subset)
            .filter(([key]) => this.primary_table_keys.includes(key) || this.extra_cols_primary.includes(key.replace(/^primary_/, "")))
            .map(([key, value]) => {
              const formattedKey = key === "primary_id" ? key : key.replace(/^primary_/, "");
              return [formattedKey, value[0]];
            })
        );

        this.rows_primary = Object.entries(filteredResult).map(([key, value]) => ({
          col_name: key,
          col_value: value,
        }));

        // Step 4: Secondary Columns
        this.columns_secondary = [
          {
            headerName: "col_name",
            field: "col_name",
            align: "left",
            sortable: true,
            cellDataType: "text",
            minWidth: 200,
            cellClass: (params) => {
              const rowCount = params.api.getDisplayedRowCount();
              const isLastThreeRows = params.rowIndex >= rowCount - 3;
              if (this.extra_cols_secondary.includes(params.value) || isLastThreeRows) return "border-right";
              return params.rowIndex % 2 === 0 ? "even-row" : "odd-row";
            },
          },
          {
            headerName: "col_value",
            field: "col_value",
            align: "center",
            sortable: true,
            cellDataType: "text",
            minWidth: 215,
            cellClass: (params) => {
              const primaryColumnValue = this.rows_primary.find((row) => row.col_name === params.data.col_name)?.col_value;
              if (this.primary_table_keys.includes(params.data.col_name) && params.value === primaryColumnValue) {
                return "highlighted-cell";
              }
              return "";
            },
            onCellValueChanged: async (event) => {
              const { newValue, oldValue, node, colDef, data } = event;
              const rowCount = event.api.getDisplayedRowCount();
              const isSecondLastRow = node.rowIndex === rowCount - 2;
              const celltype = isSecondLastRow ? "dropdown" : "comment";

              const primary_id = this.selected_id;
              const fieldName = colDef.field;

              data[fieldName] = newValue;
              event.api.refreshCells({ rowNodes: [node], columns: [fieldName] });

              // IMPORTANT: for edits in the grid, keep your existing behavior:
              // takes secondary_id from first row (secondary_id) and same column.
              const secondary_id = this.rows_secondary[0][colDef.field];

              const payload = { oldvalue: oldValue, newvalue: newValue, celltype, primary_id, secondary_id };

              try {
                this.updateCell({
                  primaryId: primary_id,
                  primaryIdColumn: this.id.primary_id_name,
                  secondaryId: secondary_id,
                  secondaryIdColumn: this.secondary_id.secondary_id_name,
                  field: data.col_name,
                  newValue: newValue,
                });

                await API.postCellValueChange(payload);
              } catch (error) {
                console.error("Error posting cell value change:", error);
              }
            },
            cellEditorSelector: (params) => {
              const rowCount = params.api.getDisplayedRowCount();
              if (params.rowIndex === rowCount - 2) {
                return {
                  component: "agRichSelectCellEditor",
                  params: { values: ["Pending", "Approved", "Rejected"] },
                };
              }
              return null;
            },
            cellRendererSelector: (params) => {
              const rowCount = params.api.getDisplayedRowCount();
              if (params.rowIndex === rowCount - 2) {
                return { component: "DropDownComponent" };
              }
              return null;
            },
            editable: (params) => {
              const rowCount = params.api.getDisplayedRowCount();
              return params.node.rowIndex >= rowCount - 2; // Match & Comments rows
            },
            cellRenderer: (params) => {
              const isLastRow = params.node.rowIndex === params.api.getDisplayedRowCount() - 1;
              if (isLastRow && (params.value === undefined || params.value === null)) {
                return `<span style="color: #929292;">Add comment</span>`;
              }
              return params.getValue();
            },
          },
        ];

        const numValues = filtered_subset[Object.keys(filtered_subset)[0]].length;

        if (numValues > 1) {
          for (let i = 1; i < numValues; i++) {
            this.columns_secondary.push({
              ...this.columns_secondary[1],
              headerName: `col_value${i + 1}`,
              field: `col_value${i + 1}`,
            });
          }
        }

        // Step 5: Secondary Rows
        const filteredResult_secondary = Object.fromEntries(
          Object.entries(filtered_subset).filter(
            ([key]) => this.secondary_table_keys.includes(key) || this.extra_cols_secondary.includes(key.replace(/^secondary_/, ""))
          )
        );

        const tempRows = [];
        const colNames = Object.keys(filteredResult_secondary);
        const colData = Object.values(filteredResult_secondary);

        for (let i = 0; i < colNames.length; i++) {
          const key = colNames[i];
          const values = colData[i];
          const row = { col_name: key !== "secondary_id" ? key.replace(/^secondary_/, "") : key };
          for (let j = 0; j < numValues; j++) {
            row[`col_value${j === 0 ? "" : j + 1}`] = values[j];
          }
          tempRows.push(row);
        }

        this.rows_secondary = tempRows;

        // Step 6: Force re-render
        this.showGrid = false;
        this.$nextTick(() => {
          this.showGrid = true;
        });
      } catch (error) {
        console.error("Error processing data for selected ID:", error);
      }
    },
  },

  watch: {
    primary_table_keys(newKeys) {
      if (newKeys && newKeys.length > 0 && this.fullTable && Object.keys(this.fullTable).length > 0 && this.selected_id) {
        this.processDataForSelectedId();
      }
    },

    selected_id(newId) {
      if (newId && this.primary_table_keys && this.primary_table_keys.length > 0 && this.fullTable && Object.keys(this.fullTable).length > 0) {
        this.processDataForSelectedId();
      }
    },

    fullTable(newTableData) {
      if (this.primary_table_keys && this.primary_table_keys.length > 0 && this.selected_id) {
        this.processDataForSelectedId();
      }
    },

    // If user changes selected secondary record while modal is open, reload draft from that pair
    selectedSecondaryIdx() {
      if (this.showFeatureCommentsEditor) {
        const existing = this.getExistingCommentsJsonForSelectedPair();
        this.featureCommentsDraft = { ...existing };
      }
    },
  },
};
</script>

<style scoped>
.tab-content-wrapper {
  padding-left: 20px;
  padding-top: 20px;
}

.buttons-alignment {
  display: flex;
  justify-content: center;
  align-items: center;
  align-self: stretch;
}

.star-class {
  display: flex;
  align-items: center;
  margin-right: 7px;
  margin-left: 5px;
}

.table-box-wrapper {
  display: flex;
  justify-content: flex-start;
  gap: 10px;
  width: 100%;
  padding: 0;
  height: fit-content;
  box-sizing: border-box;
  border: 0px solid #ddd;
}
</style>

<style>
/* Hiding default headers and controls of the BsGrid for a custom look */
.headless-table .ag-header-container,
.headless-table .bs-search-box-input .q-field__control,
.headless-table .q-ag-header-viewport,
.headless-table .ag-paging-panel,
.headless-table .bs-grid .bs-grid-title,
.headless-table .ag-header {
  display: none !important;
}

.headless-table {
  margin-top: 0px;
  padding: 0;
}

.bordered {
  border-width: 1px 1px 1px 1px;
  height: 51px;
}

/* Secondary green highlight for matching values */
.highlighted-cell {
  background-color: #d6f0d6;
}

.even-row {
  background-color: #e6f1fa;
  border-right: 1px solid #929292 !important;
}

.odd-row {
  background-color: #eeedee;
  border-right: 1px solid #929292 !important;
}

.border-right {
  border-right: 1px solid #929292 !important;
}

.blue-info-box {
  padding: 10px 10px 1px 10px;
}

.blue-box-text {
  margin: 0 0 5px !important;
}

.q-pa-sm .bs-font-medium-2-normal {
  font-size: 16px;
}

/* NEW: make primary keys bold (instead of green highlight) */
.bold-cell {
  font-weight: 700 !important;
}

/* ---------- Modal styles ---------- */
.feature-comments-modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.35);
  z-index: 999999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
}

.feature-comments-modal {
  width: min(980px, 95vw);
  max-height: 85vh;
  background: white;
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.2);
}

.feature-comments-modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 16px;
  border-bottom: 1px solid #e6e6e6;
}

.feature-comments-close {
  border: none;
  background: transparent;
  font-size: 18px;
  cursor: pointer;
}

.feature-comments-body {
  overflow: auto;
  padding: 12px 16px;
}

.feature-comments-row {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 14px;
  padding: 10px 0;
  border-bottom: 1px solid #f0f0f0;
}

.feature-comments-input textarea {
  width: 100%;
  border: 1px solid #d8d8d8;
  border-radius: 8px;
  padding: 8px;
  font-family: inherit;
}

.feature-values {
  margin-top: 6px;
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.value-chip {
  display: inline-block;
  padding: 3px 8px;
  border-radius: 999px;
  background: #f5f5f5;
  font-size: 12px;
}

.feature-pill {
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 999px;
}

.pill-match {
  background: #d6f0d6;
}
.pill-mismatch {
  background: #f0e2e2;
}

.feature-comments-footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  padding: 12px 16px;
  border-top: 1px solid #e6e6e6;
}
</style>
