<template>
  <div class="progress-bar">
    <div class="progress-info">
      <span class="progress-text">题目进度</span>
      <span class="progress-count">{{ current }} / {{ total }}</span>
    </div>
    <div class="progress-track">
      <div 
        class="progress-fill" 
        :style="{ width: percentage + '%' }"
      ></div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProgressBar',
  props: {
    current: {
      type: Number,
      required: true
    },
    total: {
      type: Number,
      required: true
    }
  },
  computed: {
    percentage() {
      return (this.current / this.total) * 100
    }
  }
}
</script>

<style src="@/styles/ProgressBar.css"></style>
