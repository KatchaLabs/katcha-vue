<script>
import Vue from 'vue';
import KatchaVue from '@/katcha-vue.vue';

export default Vue.extend({
  name: 'ServeDev',
  components: {
    KatchaVue
  }
});
</script>

<template>
  <div id="app">
    <katcha-vue />
  </div>
</template>
