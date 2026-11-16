<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>✨ Elyxiya339 · 二次元小窝 ✨</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@400;700;800&family=Outfit:wght@400;600;700&display=swap" rel="stylesheet">
<style>
/* ========== 全局变量（改色只改这里） ========== */
:root{
  --pink:#ff6b9d;        /* 主粉色 */
  --purple:#c44eff;      /* 主紫色 */
  --pink-soft:#ffb6d5;
  --purple-soft:#e8b6ff;
  --glass:rgba(255,255,255,.12);
  --glass-border:rgba(255,255,255,.25);
  --text-sub:rgba(255,255,255,.85);
}
*{margin:0;padding:0;box-sizing:border-box}
html,body{min-height:100%}
body{
  font-family:'M PLUS Rounded 1c','Outfit',-apple-system,sans-serif;
  color:#fff;
  /* 当背景图未配置/加载失败时，渐变会自动兜底，不会黑屏 */
  background:linear-gradient(135deg,#2b1055 0%,#4a2c8f 40%,#7a3fbf 70%,#b45ac9 100%);
  overflow-x:hidden;
}

/* ========== 背景图（⭐ TODO：把 'bg.jpg' 替换成你的二次元背景图） ========== */
.bg-image{
  position:fixed;inset:0;z-index:-2;
  background:url('bg.jpg') center/cover no-repeat;
  opacity:.45;filter:blur(2px) saturate(1.2);
}
.bg-overlay{
  position:fixed;inset:0;z-index:-1;
  background:
    radial-gradient(circle at 20% 30%,rgba(255,107,157,.25),transparent 40%),
    radial-gradient(circle at 80% 70%,rgba(196,78,255,.25),transparent 40%),
    linear-gradient(180deg,rgba(43,16,85,.5),rgba(180,90,201,.4));
}

/* ========== 樱花飘落 ========== */
.sakura{
  position:fixed;top:-24px;
  color:var(--pink-soft);
  font-size:18px;
  animation:fall linear infinite;
  z-index:999;pointer-events:none;user-select:none;
}
@keyframes fall{
  0%{transform:translateY(-24px) translateX(0) rotate(0);opacity:1}
  50%{transform:translateY(50vh) translateX(30px) rotate(180deg);opacity:.7}
  100%{transform:translateY(100vh) translateX(-20px) rotate(360deg);opacity:0}
}

/* ========== 毛玻璃导航 ========== */
nav{
  position:fixed;top:20px;left:50%;transform:translateX(-50%);
  display:flex;align-items:center;gap:24px;
  padding:12px 28px;
  background:var(--glass);
  backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);
  border:1px solid var(--glass-border);
  border-radius:999px;
  z-index:100;box-shadow:0 8px 32px rgba(0,0,0,.2);
}
nav a{
  color:var(--text-sub);text-decoration:none;
  font-size:14px;font-weight:500;transition:.25s;white-space:nowrap;
}
nav a:hover{color:var(--pink-soft);transform:translateY(-2px)}

/* ========== 主内容 ========== */
main{position:relative;z-index:10;max-width:1100px;margin:0 auto;padding:140px 24px 80px}

/* Hero */
.hero{text-align:center;margin-bottom:80px}
.hero-avatar{
  width:120px;height:120px;border-radius:50%;
  margin:0 auto 24px;
  background:linear-gradient(135deg,var(--pink),var(--purple));
  display:flex;align-items:center;justify-content:center;
  font-size:56px;
  border:3px solid rgba(255,255,255,.3);
  box-shadow:0 0 40px rgba(255,107,157,.5),0 0 80px rgba(196,78,255,.3);
  animation:floatY 3s ease-in-out infinite;
}
@keyframes floatY{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
.hero h1{
  font-size:clamp(2rem,5vw,3.2rem);font-weight:800;margin-bottom:16px;
  background:linear-gradient(90deg,#fff,var(--pink-soft),var(--purple-soft),#fff);
  background-size:200% auto;
  -webkit-background-clip:text;background-clip:text;
  -webkit-text-fill-color:transparent;
  animation:shine 4s linear infinite;
  filter:drop-shadow(0 0 20px rgba(255,107,157,.6));
}
@keyframes shine{to{background-position:200% center}}
.hero .tagline{
  font-size:clamp(1rem,2vw,1.2rem);
  color:var(--text-sub);max-width:560px;margin:0 auto;line-height:1.9;
}
.cta-row{margin-top:32px;display:flex;gap:16px;justify-content:center;flex-wrap:wrap}
.btn{
  display:inline-flex;align-items:center;gap:8px;
  padding:12px 26px;border-radius:999px;
  font-family:inherit;font-size:15px;font-weight:600;
  text-decoration:none;border:none;cursor:pointer;transition:.3s;
}
.btn-primary{
  background:linear-gradient(135deg,var(--pink),var(--purple));color:#fff;
  box-shadow:0 8px 24px rgba(255,107,157,.4);
}
.btn-primary:hover{transform:translateY(-3px) scale(1.02);box-shadow:0 12px 32px rgba(196,78,255,.5)}
.btn-ghost{
  background:var(--glass);color:#fff;
  border:1px solid var(--glass-border);backdrop-filter:blur(10px);
}
.btn-ghost:hover{background:rgba(255,255,255,.2);transform:translateY(-3px)}

/* 卡片区 */
.section-title{
  text-align:center;font-size:1.6rem;font-weight:700;
  margin:64px 0 32px;
  text-shadow:0 0 20px rgba(255,107,157,.5);
}
.cards{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:24px;
}
.card{
  background:var(--glass);
  backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);
  border:1px solid var(--glass-border);
  border-radius:20px;padding:28px;
  transition:.4s cubic-bezier(.2,.8,.2,1);
  position:relative;overflow:hidden;
}
.card::before{
  content:'';position:absolute;inset:0;
  background:linear-gradient(135deg,rgba(255,107,157,.15),transparent 60%);
  opacity:0;transition:.4s;
}
.card:hover::before{opacity:1}
.card:hover{
  transform:translateY(-8px);
  box-shadow:0 16px 40px rgba(196,78,255,.35);
  border-color:rgba(255,182,213,.5);
}
.card .icon{font-size:32px;margin-bottom:12px}
.card h3{font-size:1.15rem;margin-bottom:8px}
.card p{font-size:.9rem;color:var(--text-sub);line-height:1.7}
.card .link{
  margin-top:16px;display:inline-block;
  color:var(--pink-soft);text-decoration:none;font-size:.9rem;font-weight:600;
}
.card .link:hover{text-decoration:underline}

/* 社交图标 */
.socials{display:flex;gap:16px;justify-content:center;margin:64px 0 32px}
.socials a{
  width:48px;height:48px;border-radius:50%;
  background:var(--glass);border:1px solid var(--glass-border);
  display:flex;align-items:center;justify-content:center;
  text-decoration:none;font-size:22px;transition:.3s;
}
.socials a:hover{
  background:linear-gradient(135deg,var(--pink),var(--purple));
  transform:translateY(-4px) scale(1.1);
  box-shadow:0 8px 20px rgba(255,107,157,.4);
}

footer{
  text-align:center;padding:32px 24px 48px;
  color:rgba(255,255,255,.6);font-size:.85rem;line-height:1.8;
}
footer a{color:var(--pink-soft);text-decoration:none}
footer a:hover{text-decoration:underline}

/* 点击涟漪 */
.ripple{
  position:fixed;width:8px;height:8px;border-radius:50%;
  background:var(--pink-soft);pointer-events:none;z-index:998;
  animation:rippleAnim .6s ease-out forwards;
}
@keyframes rippleAnim{to{transform:scale(12);opacity:0}}

/* ========== 响应式 ========== */
@media (max-width:768px){
  nav{top:12px;padding:8px 18px;gap:14px}
  nav a{font-size:13px}
  main{padding:120px 16px 60px}
  .hero{margin-bottom:48px}
  .section-title{margin:40px 0 24px}
  /* 手机端：背景图更大 cover、模糊更深，避免拉伸变形 */
  .bg-image{background-size:cover;background-position:center;background-attachment:scroll;opacity:.35;filter:blur(3px)}
  .sakura{font-size:14px}
}
@media (max-width:480px){
  nav{gap:10px;padding:6px 14px}
  nav a{font-size:12px}
  .cards{grid-template-columns:1fr}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}
}
</style>
</head>
<body>
<div class="bg-image"></div>
<div class="bg-overlay"></div>

<nav>
  <a href="#home">🏠 首页</a>
  <a href="#projects">📦 项目</a>
  <a href="#contact">💌 联系</a>
</nav>

<main>
  <section class="hero" id="home">
    <div class="hero-avatar">🌸</div>
    <h1>你好，这里是你的名字</h1>
    <p class="tagline">
      一位热爱二次元的开发者 ✨<br>
      在代码与幻想的交界处，写下属于我的小故事。<br>
      ✦ 欢迎光临我的GitHub小窝 ✦
    </p>
    <div class="cta-row">
      <a href="#projects" class="btn btn-primary">✨ 探索我的项目</a>
      <a href="https://github.com/你的用户名" target="_blank" rel="noopener" class="btn btn-ghost">🐙 GitHub</a>
    </div>
  </section>

  <h2 class="section-title" id="projects">📦 我的作品</h2>
  <div class="cards">
    <div class="card">
      <div class="icon">🎨</div>
      <h3>项目一 · 起个酷炫名字</h3>
      <p>简单介绍一下这个项目是干嘛的，用了哪些技术，亮点在哪里。两三行就能让人明白。</p>
      <a href="#" class="link">前往查看 →</a>
    </div>
    <div class="card">
      <div class="icon">⚡</div>
      <h3>项目二 · 又一个作品</h3>
      <p>第二个项目的介绍。可以写功能特色、解决什么问题、适合谁使用。</p>
      <a href="#" class="link">前往查看 →</a>
    </div>
    <div class="card">
      <div class="icon">🌙</div>
      <h3>项目三 · 夜晚的小实验</h3>
      <p>第三个项目。可以是博客、工具、Bot、小游戏……总之是你的小宇宙。</p>
      <a href="#" class="link">前往查看 →</a>
    </div>
  </div>

  <h2 class="section-title" id="contact">💌 找到我</h2>
  <div class="socials">
    <a href="https://github.com/你的用户名" target="_blank" rel="noopener" title="GitHub">🐙</a>
    <a href="https://space.bilibili.com/你的UID" target="_blank" rel="noopener" title="Bilibili">📺</a>
    <a href="mailto:you@example.com" title="邮箱">✉️</a>
    <a href="#" title="Twitter / X">🐦</a>
  </div>
</main>

<footer>
  <p>© 2026 你的名字 · 用 💗 和代码打造</p>
  <p>背景图素材来自 <a href="https://pixabay.com" target="_blank" rel="noopener">Pixabay</a>（CC0 可商用）· 部署于 GitHub Pages</p>
</footer>

<script>
// 樱花飘落
const sakuraEmoji=['🌸','🌸','❀','✿','🌸'];
const sakuraCount=window.innerWidth<768?12:24;
function spawnSakura(){
  const el=document.createElement('div');
  el.className='sakura';
  el.textContent=sakuraEmoji[Math.floor(Math.random()*sakuraEmoji.length)];
  el.style.left=Math.random()*100+'vw';
  el.style.fontSize=(12+Math.random()*14)+'px';
  el.style.animationDuration=(8+Math.random()*8)+'s';
  el.style.animationDelay='-'+Math.random()*8+'s';
  el.style.opacity=.6+Math.random()*.4;
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),20000);
}
for(let i=0;i<sakuraCount;i++)spawnSakura();

// 点击涟漪
document.addEventListener('click',e=>{
  const r=document.createElement('div');
  r.className='ripple';
  r.style.left=(e.clientX-4)+'px';
  r.style.top=(e.clientY-4)+'px';
  document.body.appendChild(r);
  setTimeout(()=>r.remove(),700);
});

// 平滑滚动
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click',ev=>{
    const t=document.querySelector(a.getAttribute('href'));
    if(t){ev.preventDefault();t.scrollIntoView({behavior:'smooth'})}
  });
});
</script>
</body>
</html>
