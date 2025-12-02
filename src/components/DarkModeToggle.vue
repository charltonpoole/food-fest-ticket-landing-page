<template>
  <label style="display: flex; align-items: center; gap: 10px; cursor: pointer;">
    <input type="checkbox" v-model="model" />
    <span>Dark Mode</span>
  </label>
</template>

<script>
export default {
  props: ["modelValue"],
  emits: ["update:modelValue"],
  computed: {
    model: {
      get() {
        return this.modelValue;
      },
      set(val) {
        this.$emit("update:modelValue", val);
      }
    }
  }
};
</script>
