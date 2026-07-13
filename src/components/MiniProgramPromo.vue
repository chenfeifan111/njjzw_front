<template>
  <div class="mini-program-promo">
    <div class="promo-card">
      <div class="promo-header">
        <h3 class="promo-title">✨ 更多精彩内容</h3>
        <p class="promo-description">海量脑筋急转弯等你来挑战！</p>
      </div>
      
      <div class="qr-code-section">
        <div class="qr-code-placeholder">
          <div class="qr-icon">📱</div>
          <p class="qr-text">小程序二维码</p>
        </div>
        <div class="scan-instruction">
          <p class="instruction-text">微信扫一扫</p>
          <p class="instruction-subtext">解锁更多好题</p>
        </div>
      </div>
      
      <div class="features">
        <div class="feature-item">
          <span class="feature-icon">🎯</span>
          <span class="feature-text">海量题库</span>
        </div>
        <div class="feature-item">
          <span class="feature-icon">🏆</span>
          <span class="feature-text">排行榜</span>
        </div>
        <div class="feature-item">
          <span class="feature-icon">🎁</span>
          <span class="feature-text">每日签到</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MiniProgramPromo'
}
</script>

<style src="@/styles/MiniProgramPromo.css"></style>
