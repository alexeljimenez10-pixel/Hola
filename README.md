<!doctype html>

<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Un mensaje para ti de Alexel con mucho amor 💜</title>
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{--bg1:#0f172a;--bg2:#1f2937;--accent:#ff6bcb;--accent2:#8a7bff}
    *{box-sizing:border-box;margin:0;padding:0}
    html,body{height:100%;font-family:Poppins,system-ui,Arial;background:linear-gradient(135deg,var(--bg1),var(--bg2));color:#fff;overflow-x:hidden}
    .wrap{min-height:100%;display:flex;align-items:center;justify-content:center;padding:32px}
    .card{width:min(920px,96%);background:linear-gradient(180deg,rgba(255,255,255,0.04),rgba(255,255,255,0.02));border-radius:20px;box-shadow:0 10px 40px rgba(2,6,23,0.6);position:relative;border:1px solid rgba(255,255,255,0.04);display:grid;grid-template-columns:1fr 420px;gap:24px;padding:28px}
    @media(max-width:880px){.card{grid-template-columns:1fr;padding:20px}}
    .left{padding:12px}
    h1{font-family:'Playfair Display',serif;font-size:42px;margin-bottom:10px;letter-spacing:0.6px}
    .lead{font-size:18px;opacity:0.95;line-height:1.5}
    .bubble{margin-top:18px;padding:18px 24px;border-radius:18px;background:linear-gradient(135deg,var(--accent),var(--accent2));display:inline-block;color:#0b1020;font-weight:700;font-size:32px;box-shadow:0 8px 30px rgba(138,123,255,0.18),0 4px 12px rgba(255,107,203,0.08);animation:bounce 3s infinite}
    @keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}}
    .right{display:flex;align-items:center;justify-content:center}
    .heart{width:200px;height:200px;border-radius:50%;background:radial-gradient(circle at 30% 30%,rgba(255,255,255,0.12),rgba(255,255,255,0.02));display:flex;align-items:center;justify-content:center;flex-direction:column;backdrop-filter:blur(6px);position:relative}
    .heart:before,.heart:after{content:'';position:absolute;width:120px;height:120px;background:var(--accent);border-radius:50%;top:-36px;left:35px;transform:rotate(-45deg)}
    .heart:after{left:auto;right:35px;transform:rotate(45deg);background:var(--accent2)}
    .heart .emoji{font-size:50px;margin-bottom:6px}
    .heart .tiny{font-size:14px;opacity:0.95}
    .sparkle{position:absolute;pointer-events:none;filter:blur(.6px);opacity:0.9}
    .controls{margin-top:18px;display:flex;gap:12px}
    button{background:transparent;border:1px solid rgba(255,255,255,0.08);padding:10px 14px;border-radius:10px;color:inherit;cursor:pointer;font-weight:600}
    button.primary{background:linear-gradient(90deg,var(--accent),var(--accent2));color:#071024;border:none}
    .type{font-family:monospace;background:rgba(255,255,255,0.02);padding:10px;border-radius:10px;margin-top:14px;display:inline-block;min-height:20px}
    #confetti{position:fixed;left:0;top:0;width:100%;height:100%;pointer-events:none;z-index:0}
    audio{display:none}
  </style>
</head>
<body>
  <audio id="bgm" loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/06/audio_4f22f5f708.mp3?filename=romantic-background-143290.mp3" type="audio/mpeg">
  </audio>
  <canvas id="confetti"></canvas>
  <div class="wrap">
    <div class="card">
      <div class="left">
        <h1>Para ti, mi razón favorita</h1>
        <p class="lead">A veces las palabras son poco, así que te mando esto con todo mi cariño. Abre los ojos, respira hondo y deja que este pequeño mensaje te abrace como yo lo haría. Prefiero mil veces esto a no haberte conocido.</p>
        <div class="bubble" id="esposita">esposita 💗</div>
        <div class="type" id="typewriter"></div>
        <div class="controls">
          <button class="primary" id="surprise">Hazme brillar ✨</button>
          <button class="primary" id="music">🎶 Música</button>
        </div>
      </div>
      <div class="right">
        <div class="heart">
          <div class="emoji">💜</div>
          <div class="tiny">Eres mi esposita 💗</div>
        </div>
      </div>
    </div>
  </div>
  <script>
    const typeEl=document.getElementById('typewriter');
    const lines=["Cuando estamos juntos, mi mundo se hace pequeño y perfecto.","Hoy quiero decirte lo mucho que significas para mí.","Gracias por existir. Gracias por ser mi esposita 💗."];
    let li=0,ci=0;function type(){if(li>=lines.length)return;const text=lines[li];typeEl.textContent=text.slice(0,ci);ci++;if(ci>text.length){li++;ci=0;setTimeout(type,700);}else setTimeout(type,45);}setTimeout(type,700);
    const canvas=document.getElementById('confetti');const ctx=canvas.getContext('2d');function resize(){canvas.width=innerWidth;canvas.height=innerHeight}window.addEventListener('resize',resize);resize();
    function random(a,b){return Math.random()*(b-a)+a}
    function makeConfetti(){const pieces=[];for(let i=0;i<100;i++){pieces.push({x:random(0,canvas.width),y:random(-canvas.height,0),vx:random(-1.5,1.5),vy:random(2,6),r:random(2,6),c:['#FF6BCB','#8A7BFF','#FFD166','#8AE6C1'][Math.floor(Math.random()*4)],rot:random(0,360),spd:random(-0.12,0.12)});}let t=0;function draw(){ctx.clearRect(0,0,canvas.width,canvas.height);t++;for(const p of pieces){p.x+=p.vx;p.y+=p.vy;p.vy+=0.03;p.rot+=p.spd;ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rot);ctx.fillStyle=p.c;ctx.fillRect(-p.r/2,-p.r/2,p.r*2,p.r);ctx.restore();}if(t<240)requestAnimationFrame(draw);}draw();}
    document.getElementById('surprise').addEventListener('click',()=>{const bubble=document.getElementById('esposita');bubble.animate([{transform:'scale(1)'},{transform:'scale(1.1)'},{transform:'scale(1)'}],{duration:650});makeConfetti();});
    document.getElementById('music').addEventListener('click',()=>{const audio=document.getElementById('bgm');if(audio.paused){audio.play();}else{audio.pause();}});
    for(let i=0;i<12;i++){const s=document.createElement('div');s.className='sparkle';s.style.width=(6+Math.random()*8)+'px';s.style.height=s.style.width;s.style.left=(Math.random()*90)+'%';s.style.top=(10+Math.random()*70)+'%';s.style.background=['radial-gradient(circle,#fff8,transparent)','radial-gradient(circle,#fff4,transparent)'][Math.floor(Math.random()*2)];document.body.appendChild(s);}
  </script>
</body>
</html>
