<script>
export default /*#__PURE__*/ {
  name: "KatchaVue",
  props: {
    value: {},
    site_key: {},
    invisible: {
      default: false,
    },
    callback: {
      default: false,
    },
    rendered_callback: {
      default: false,
    },
    error_callback: {
      default: false,
    },
    reset_callback: {
      default: false,
    },
    expired_callback: {
      default: false,
    },
    chlexpired_callback: {
      default: false,
    },
    closed_callback: {
      default: false,
    },
    color: {
      type: String,
      default: "normal",
    },
    lang: {
      type: String,
      default: "fa",
    },
    theme: {
      type: String,
      default: "light",
    },
  },
  data() {
    return {
      widget_id: "",
      id: "",
      loadScriptPromise: "",
    };
  },
  computed: {
    _value: {
      get() {
        return this.value;
      },
      set(v) {
        this.$emit("input", v);
      },
    },
  },
  created() {
    this.id = `katcha-widget-${this.getRandomID()}`;
  },
  methods: {
    getRandomID() {
      return (
        new Date().getTime().toString(36) + Math.random().toString(36).slice(2)
      );
    },
    setClasses(classes) {
      this.classes = classes;
    },
    resetClasses() {
      this.setClasses("");
    },
    execute() {
      return katcha.execute(this.widget_id);
    },
    reset() {
      return katcha.reset(this.widget_id);
    },
    disableErrorPrint() {
      return katcha.disableErrorPrint(this.widget_id);
    },
    loadCaptcha() {
      this.widget_id = katcha.render(`#${this.id}`, {
        "site-key": this.site_key,
        size: this.invisible ? "invisible" : "",
        color: this.color,
        theme: this.theme,
        lang: this.lang,
        callback: this.callback,
        rendered_callback: this.rendered_callback,
        error_callback: this.error_callback,
        reset_callback: this.reset_callback,
        expired_callback: this.expired_callback,
        chlexpired_callback: this.chlexpired_callback,
        closed_callback: this.closed_callback
      });
    },
    loadScript(url) {
      if (window.katcha) {
        this.initialize();
        return;
      }
      let script = document.head.querySelector("#katcha-script");
      if (!script || !window.katchaWidgetLoading) {
        const isNew = !script;
        if (isNew) {
          script = document.createElement("script");
          script.src = url;
          script.id = "katcha-script";
          script.defer = true;
        }
        window.katchaWidgetLoading = new Promise((resolve, reject) => {
          script.addEventListener("load", resolve, { once: true });
          script.addEventListener("error", () => {
            script.remove();
            delete window.katchaWidgetLoading;
            reject(new Error("Failed to load the Katcha widget"));
          }, { once: true });
        });
        if (isNew) document.head.appendChild(script);
      }
      window.katchaWidgetLoading
        .then(() => {
          if (document.getElementById(this.id)) this.initialize();
        })
        .catch(error => this.$emit("onError", error));
    },
    initialize() {
      this.loadCaptcha();
      addEventListener(
        `katcha-token-changed-${this.widget_id}`,
        (event, v) => {
          this._value = event.detail;
        }
      );
    },
  },
  mounted() {
    this.loadScript("https://widget.katcha.eu/1/api.js");
    //.then((res) => { });
  },
};
</script>

<template>
  <div class="katcha-vue" :id="this.id"></div>
</template>

<style scoped></style>
