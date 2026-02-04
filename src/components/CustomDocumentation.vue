<template>
    <BsDocumentation>
        <template #title>
            <img :src="docLogo" style="margin-right: 12px; width: 15%" />
            Reconciliation Solution
        </template>

        <template #content>
            <div class="bs-font-medium-3-normal">
                <p>
                    The Manual Matching Webapp enables manual approval or rejection of pending matches.<br><br>
                    It allows reviewing matches individually (focus table) or through an overview (full table). Users
                    can use the dropdown button to flag matches and add comments if needed.
                </p>
            </div>
        </template>
    </BsDocumentation>
</template>
<script>
import docLogo from "../assets/images/reconciliation.svg";
export default {
    data() {
        return {
            docLogo,
        };
    },
};
</script>
