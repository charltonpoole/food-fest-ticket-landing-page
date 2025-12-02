<template>
  <header style="margin-bottom: 1rem;">
    <h1>{{ title }}</h1>
    <p>{{ description }}</p>
  </header>
</template>

<script>
export default {
  props: ["title", "description"]
};
</script>
