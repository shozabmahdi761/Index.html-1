# Index.html-1
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>For You</title>
<style>
  body { margin:0; background:#000; color:#fff; font-family:sans-serif; text-align:center; overflow:hidden; }
  #ui { padding:20px; }
  #stage { position:fixed; inset:0; display:none; background:#000; }
  canvas { width:100%; height:100%; object-fit:contain; }
  #msg { position:fixed; bottom:30px; left:0; right:0; font-size:26px; color:#ffd9a0; opacity:0; transition:opacity 2s; }
  button, input { padding:10px 16px; font-size:16px; margin:6px; border-radius:8px; border:none; }
</style>
</head>
<body>
<div id="ui">
  <h2>Make your love portrait</h2>
  <input id="name" placeholder="Her name or a message"><br>
  <input type="file" id="file" accept="image/*"><br>
  <button id="go">Create</button>
</div>
<div id="stage"><canvas id="c"></canvas><div id="msg"></div></div>

<script>
const words = ["I love you","मैं तुमसे प्यार करता हूँ","میں تم سے پیار کرتا ہوں","Je t'aime","Te quiero","Ich liebe dich","Ti amo","Eu te amo","我爱你","愛してる","사랑해","Я тебя люблю","أحبك","Seni seviyorum","আমি তোমাকে ভালোবাসি","நான் உன்னை காதலிக்கிறேன்","ਮੈਂ ਤੈਨੂੰ ਪਿਆਰ ਕਰਦਾ ਹਾਂ","Ik hou van je","Jag älskar dig","Σ'αγαπώ","Kocham cię","Aku cinta kamu","Anh yêu em","Mahal kita","Ég elska þig","Rakastan sinua","Jeg elsker deg","Te iubesc","Szeretlek","Miluji tě","Ya tyabya lyublyu","Ani ohev otach","Nakupenda","Ngiyakuthanda","Mi amas vin","Te amo","Ich hab dich lieb","Ana bahebbak","Saranghae","Aishiteru"];

document.getElementById('go').onclick = () => {
  const f = document.getElementById('file').files[0];
  if (!f) { alert('Choose a photo first'); return; }
  const img = new Image();
  img.onload = () => start(img, document.getElementById('name').value);
  img.src = URL.createObjectURL(f);
};

function start(img, text) {
  document.getElementById('ui').style.display = 'none';
  const stage = document.getElementById('stage');
  stage.style.display = 'block';
  const cv = document.getElementById('c');
  const ctx = cv.getContext('2d');

  const cols = 90;
  const rows = Math.round(cols * img.height / img.width * 0.6);
  const tmp = document.createElement('canvas');
  tmp.width = cols; tmp.height = rows;
  const t = tmp.getContext('2d');
  t.drawImage(img, 0, 0, cols, rows);
  const data = t.getImageData(0, 0, cols, rows).data;

  const cell = 14;
  const W = cols * cell * 1.4, H = rows * cell * 1.4;
  cv.width = W; cv.height = H;

  let zoom = 12, shown = 0, n = 0;
  const total = cols * rows;

  function draw() {
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, W, H);
    ctx.save();
    ctx.translate(W/2, H/2);
    ctx.scale(zoom, zoom);
    ctx.translate(-W/2, -H/2);
    ctx.font = (cell * 0.9) + 'px sans-serif';
    ctx.textBaseline = 'top';
    const ox = (W - cols * cell * 1.4) / 2;
    for (let i = 0; i < Math.min(shown, total); i++) {
      const x = i % cols, y = Math.floor(i / cols);
      const k = i * 4;
      ctx.fillStyle = 'rgb(' + data[k] + ',' + data[k+1] + ',' + data[k+2] + ')';
      const w = words[(x + y) % words.length];
      ctx.fillText(w[0], ox + x * cell * 1.4, y * cell * 1.4);
    }
    ctx.restore();
    shown += total / 260;
    if (shown > total * 0.15 && zoom > 1) zoom -= 0.03 * zoom;
    if (zoom < 1) zoom = 1;
    if (shown < total || zoom > 1) requestAnimationFrame(draw);
    else {
      const m = document.getElementById('msg');
      m.textContent = text || 'I love you';
      m.style.opacity = 1;
    }
  }
  draw();
}
</script>
</body>
</html><img width="689" height="1298" alt="9277" src="https://github.com/user-attachments/assets/00ae3046-2642-484b-8a07-589703e40135" />
