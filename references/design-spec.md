# 设计规范详细参考

## 配色体系

| 用途 | 色值 | CSS 变量 | 说明 |
|------|------|---------|------|
| 背景 | `#040610` | `--deep` | 深海黑，主背景 |
| 次背景 | `#07090f` | `--ink` | 略浅黑，部分场景 |
| 金色主色 | `#d4a843` | `--gold` | 标题、按钮、装饰线 |
| 金色暗 | `#8a6e30` | `--gold-dim` | 副标题、弱化信息 |
| 米白文字 | `#e8dcc8` | `--cream` | 正文文字 |
| 红色指示 | `#c94a4a` | `--red-dot` | 断网信号灯 |
| 绿色成功 | `#4af0c0` | `--green` | 操作成功状态 |

## 字体

```css
/* Google Fonts 引入 */
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@200;300;400;600&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Long+Cang&display=swap');

/* 用法 */
font-family: 'Noto Serif SC', serif;     /* 中文正文 */
font-family: 'Playfair Display', serif;   /* 英文装饰 */
font-family: 'Long Cang', cursive;        /* 手写感中文 */
```

## 动画规范

```css
/* 统一缓动函数 */
transition: all 0.8s cubic-bezier(.4, 0, .2, 1);

/* 呼吸动画 */
@keyframes breathe {
  0%, 100% { transform: scale(1); opacity: 0.6; }
  50% { transform: scale(1.06); opacity: 1; }
}

/* 逐行浮现 */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}

/* 旋转光环 */
@keyframes ringRotate {
  to { transform: rotate(360deg); }
}
```

## 场景切换机制

```javascript
// 场景切换核心函数
function goScene(n) {
  tvTransition(() => {
    document.querySelector('.scene.active').classList.remove('active');
    document.getElementById('s' + n).classList.add('active');
    currentScene = n;
    updateDots();
    onSceneEnter(n);
  });
}

// TV 关机转场效果（clip-path 圆形收缩）
function tvTransition(callback) {
  const overlay = document.getElementById('tvOverlay');
  overlay.style.clipPath = 'circle(150% at 50% 50%)';
  requestAnimationFrame(() => {
    overlay.style.transition = 'clip-path 0.6s cubic-bezier(.4,0,.2,1)';
    overlay.style.clipPath = 'circle(0% at 50% 50%)';
    setTimeout(() => {
      callback();
      overlay.style.clipPath = 'circle(0% at 50% 50%)';
      requestAnimationFrame(() => {
        overlay.style.clipPath = 'circle(150% at 50% 50%)';
        setTimeout(() => {
          overlay.style.transition = '';
        }, 600);
      });
    }, 600);
  });
}
```

## Canvas 签名板实现

```javascript
function initSignaturePad() {
  const canvas = document.getElementById('sigPad');
  const ctx = canvas.getContext('2d');
  const dpr = window.devicePixelRatio || 1;
  const rect = canvas.getBoundingClientRect();

  canvas.width = rect.width * dpr;
  canvas.height = rect.height * dpr;
  ctx.scale(dpr, dpr);

  ctx.strokeStyle = '#d4a843';
  ctx.lineWidth = 2;
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';

  let drawing = false;

  function getPos(e) {
    const touch = e.touches ? e.touches[0] : e;
    const r = canvas.getBoundingClientRect();
    return { x: touch.clientX - r.left, y: touch.clientY - r.top };
  }

  canvas.addEventListener('mousedown', (e) => { drawing = true; ctx.beginPath(); const p = getPos(e); ctx.moveTo(p.x, p.y); });
  canvas.addEventListener('mousemove', (e) => { if (!drawing) return; const p = getPos(e); ctx.lineTo(p.x, p.y); ctx.stroke(); });
  canvas.addEventListener('mouseup', () => drawing = false);
  canvas.addEventListener('mouseleave', () => drawing = false);

  canvas.addEventListener('touchstart', (e) => { e.preventDefault(); drawing = true; ctx.beginPath(); const p = getPos(e); ctx.moveTo(p.x, p.y); }, { passive: false });
  canvas.addEventListener('touchmove', (e) => { e.preventDefault(); if (!drawing) return; const p = getPos(e); ctx.lineTo(p.x, p.y); ctx.stroke(); }, { passive: false });
  canvas.addEventListener('touchend', () => drawing = false);
}
```

## Canvas 卡片合成

```javascript
// 最终卡片尺寸 750×1300
function generateCard(name, signatureDataURL, message, promises) {
  const cvs = document.createElement('canvas');
  cvs.width = 750; cvs.height = 1300;
  const ctx = cvs.getContext('2d');

  // 背景
  ctx.fillStyle = '#040610';
  ctx.fillRect(0, 0, 750, 1300);

  // 金色边框
  ctx.strokeStyle = 'rgba(212,168,67,0.12)';
  ctx.lineWidth = 1;
  ctx.strokeRect(30, 30, 690, 1240);

  // 标题
  ctx.fillStyle = 'rgba(212,168,67,0.6)';
  ctx.font = '600 28px "Noto Serif SC", serif';
  ctx.textAlign = 'center';
  ctx.fillText('如果互联网消失', 375, 120);

  // 名字（Long Cang 字体）
  ctx.fillStyle = '#d4a843';
  ctx.font = '48px "Long Cang", cursive';
  ctx.fillText(name, 375, 300);

  // 签名图片
  if (signatureDataURL) {
    const img = new Image();
    img.onload = () => {
      ctx.drawImage(img, 200, 380, 350, 200);
      // 继续绘制剩余内容...
    };
    img.src = signatureDataURL;
  }

  return cvs.toDataURL('image/png');
}
```

## Edge Functions 模板（可选后端）

### 统计 API（`edge-functions/api/stats/count.js`）

```javascript
export async function onRequestGet(context) {
  const kv = context.env.KV;
  const count = await kv.get('card_count');
  return new Response(JSON.stringify({ count: Number(count || 0) }), {
    headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' }
  });
}

export async function onRequestPost(context) {
  const kv = context.env.KV;
  const count = Number((await kv.get('card_count')) || 0) + 1;
  await kv.put('card_count', String(count));
  return new Response(JSON.stringify({ count }), {
    headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' }
  });
}
```

### 留言墙 API（`edge-functions/api/wall/submit.js`）

```javascript
// POST 提交留言，GET 获取留言列表
// 数据存储在 KV，key 格式：wall_{id} 存单条，wall_ids 存 ID 列表
```
