<template>
    <div>
        <katcha-vue
            site_key="21smftb02t"
            :callback="onSuccess"
            ref="widget"
        ></katcha-vue>

        <button @click="testReset">click</button>
    </div>
</template>

<script>
import KatchaVue from "@katcha/vue";

export default {
    methods: {
        onSuccess(token) {
            console.log(token);
        },
        testReset() {
            this.$refs.widget.resetCaptcha();
        },
    },
    name: "App",
    components: {
        KatchaVue,
    },
};
</script>