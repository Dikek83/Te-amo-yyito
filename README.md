# Te-amo-yyito
yyito.git<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Regalo — TE AMO en muchos idiomas</title>
  <style>
    :root{--accent:#ff2d95}
    html,body{height:100%;margin:0}
    body{
      background:#000;
      color:var(--accent);
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      overflow:hidden;
      display:flex;
      align-items:center;
      justify-content:center;
      touch-action:manipulation;
    }
    .center { text-align:center; user-select:none; -webkit-user-select:none; }
    .title-row { display:flex; flex-wrap:wrap; justify-content:center; gap:12px; max-width:90vw; }
    .amo { font-weight:800; font-size:clamp(20px, 7vw, 48px); letter-spacing:1px; color:var(--accent); text-shadow:0 4px 18px rgba(255,45,149,0.12); }
    .falling { position:fixed; left:0; top:0; pointer-events:none; font-weight:900; font-size:20px; color:#fff; text-shadow:0 6px 18px rgba(0,0,0,0.8); mix-blend-mode:screen; transform:translateY(-120vh); animation: drop linear forwards; }
    @keyframes drop { 0%{transform:translateY(-120vh); opacity:1} 70%{opacity:1} 100%{transform:translateY(120vh); opacity:0} }
  </style>
</head>
<body>
  <div class="center" id="main">
    <div class="title-row" id="teamos"></div>
    <p style="margin-top:14px;color:#bbb;opacity:0.85;font-size:14px">Toca la pantalla (o haz clic) y caerá <strong>TE AMO YOYITO</strong> ✨</p>
  </div>
  <script>
    const container = document.getElementById('teamos');
    const phrases = [
      'Te amo', 'I love you', 'Je t\'aime', 'Ti amo', 'Ich liebe dich',
      'Eu te amo', 'Я тебя люблю', '愛してる', '사랑해', 'أحبك',
      'Ik hou van jou', 'Σ\' αγαπώ', 'ฉันรักคุณ', 'Te iubesc', 'Jeg elsker dig',
      'Kocham cię', 'Milujem ťa', 'Volim te', 'Szeretlek', 'Mahal kita',
      'Ngiyakuthanda', 'Ndimakukonda', 'Saya cinta padamu', 'Aloha wau ia\'oe',
      'Mi amas vin', 'Ek is lief vir jou', 'Ani ohev otach', 'Main tumse pyar karta hoon',
      'Hum tumhe pyaar karte hain', 'Aku cinta kamu', 'Ngo oiy ney', 'Wo ai ni',
      'Aš tave myliu', 'T'estimo', 'Eg elska teg', 'Ya chibak', 'Mo ni fe re'
    ];
    for(let i=0;i<phrases.length;i++){
      const s = document.createElement('div');
      s.className = 'amo';
      s.textContent = phrases[i];
      container.appendChild(s);
    }
    function spawnAdoro(clientX){
      const el = document.createElement('div');
      el.className = 'falling';
      el.textContent = 'TE AMO YOYITO';
      const vw = Math.max(document.documentElement.clientWidth || 0, window.innerWidth || 0);
      const x = (typeof clientX === 'number') ? clientX : (Math.random()*vw);
      el.style.left = Math.max(6, Math.min(vw-40, x)) + 'px';
      el.style.fontSize = (18 + Math.random()*28) + 'px';
      el.style.animationDuration = (2200 + Math.random()*1400) + 'ms';
      document.body.appendChild(el);
      setTimeout(()=>{ el.remove(); }, 4000);
    }
    function handleTap(e){
      const clientX = (e.touches && e.touches[0]) ? e.touches[0].clientX : (e.clientX || (window.innerWidth/2));
      const count = 3 + Math.floor(Math.random()*4);
      for(let i=0;i<count;i++){
        setTimeout(()=> spawnAdoro(clientX + (Math.random()*120-60)), i*80);
      }
    }
    window.addEventListener('click', handleTap);
    window.addEventListener('touchstart', function(e){ e.preventDefault(); handleTap(e); }, {passive:false});
  </script>
</body>
</html>
