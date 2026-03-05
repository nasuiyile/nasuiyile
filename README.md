<div class="hero">
  <h1 class="title">NASUIYILE</h1>

  <div class="card">
    <div class="tag"># BACK-END DEVELOPER</div>
    <div class="content">
      <p>👋 <b>About Me</b></p>
      <p class="desc"></p>
My main occupation now is a back-end developer.<br>
Distributed system enthusiasts <br>
If you also like distributed systems, welcome to communicate with us <br>
    </div>
    <div class="contact-box">
      <span class="label">📫 CONTACT:</span>
      <code class="email">3290213518@qq.com</code>
    </div>
  </div>
</div>

<style>
/* 引入极客感字体 */
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@900&family=JetBrains+Mono:wght@300;500&display=swap');

.hero {
  background-image: url('https://s3.bmp.ovh/2026/03/05/hG5HkQKv.jpg');
  background-size: cover;
  background-position: center;
  height: 500px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border-radius: 24px;
  position: relative;
  overflow: hidden;
  font-family: 'PingFang SC', -apple-system, sans-serif;
}

/* 增强遮罩：让背景图片深邃一点 */
.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, rgba(0,0,0,0.2) 0%, rgba(0,0,0,0.7) 100%);
  z-index: 1;
}

/* 1. 标题优化：渐变+霓虹+呼吸感 */
.title {
  position: relative;
  z-index: 2;
  font-family: 'Orbitron', sans-serif; /* 科技感字体 */
  font-size: 64px;
  font-weight: 900;
  margin-bottom: 20px;
  background: linear-gradient(to bottom, #fff, #00d2ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 0 15px rgba(0,210,255,0.5));
  letter-spacing: 8px;
  animation: title-glow 3s ease-in-out infinite alternate;
}

@keyframes title-glow {
  from { filter: drop-shadow(0 0 10px rgba(0,210,255,0.4)); transform: scale(1); }
  to { filter: drop-shadow(0 0 25px rgba(0,210,255,0.8)); transform: scale(1.02); }
}

/* 2. 毛玻璃卡片优化：更透、更亮、有流光 */
.card {
  position: relative;
  z-index: 2;
  backdrop-filter: blur(16px) saturate(180%);
  -webkit-backdrop-filter: blur(16px) saturate(180%);
  /* 极低的透明度，靠边框勾勒形状 */
  background: linear-gradient(135deg, rgba(255,255,255,0.08), rgba(255,255,255,0.03));
  border: 1px solid rgba(255,255,255,0.2);
  border-top: 1px solid rgba(255,255,255,0.4);
  border-left: 1px solid rgba(255,255,255,0.4);
  
  padding: 32px;
  border-radius: 20px;
  color: #e0e0e0;
  max-width: 480px;
  box-shadow: 0 25px 50px rgba(0,0,0,0.4);
  transition: all 0.4s ease;
}

/* 鼠标悬停卡片上浮并变亮 */
.card:hover {
  transform: translateY(-10px);
  background: rgba(255,255,255,0.12);
  border-color: rgba(0,210,255,0.5);
}

.tag {
  font-size: 12px;
  color: #00d2ff;
  letter-spacing: 2px;
  font-weight: bold;
  margin-bottom: 12px;
  opacity: 0.8;
}

.desc {
  line-height: 1.8;
  font-size: 15px;
  margin-bottom: 24px;
  color: rgba(255,255,255,0.8);
}

/* 3. 联系方式优化：代码块风格 */
.contact-box {
  background: rgba(0,0,0,0.3);
  padding: 12px 18px;
  border-radius: 12px;
  border-left: 3px solid #00d2ff;
  display: flex;
  align-items: center;
  gap: 10px;
}

.label {
  font-size: 12px;
  color: #aaa;
}

.email {
  font-family: 'JetBrains Mono', monospace;
  color: #00d2ff;
  font-size: 14px;
}

/* 背景流光动画（可选，增加灵动感） */
.card::before {
  content: "";
  position: absolute;
  top: 0; left: -100%;
  width: 50%;
  height: 100%;
  background: linear-gradient(to right, transparent, rgba(255,255,255,0.1), transparent);
  transform: skewX(-25deg);
  transition: 0.8s;
}

.card:hover::before {
  left: 150%;
}
</style>
