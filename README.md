<!--
Tamanna_Birthday_Wish.html

INSTRUCTIONS:
1) Replace the placeholder image file name `tamanna.jpg` with the actual image file name you upload to the same folder as this HTML file.
2) If you want autoplay music to reliably start on mobile browsers, user interaction (click) may be required. The page includes a big "Play Surprise" button to handle that.
3) To host: upload this single HTML file + the image (e.g., tamanna.jpg) and the audio file (happy_birthday.mp3) to any static host (GitHub Pages, Netlify, Vercel, or simple web hosting). GitHub Pages: create a repo, add files, enable Pages on main branch.
4) Files you'll need in same folder:
   - this HTML file
   - tamanna.jpg  (replace with your uploaded photo)
   - happy_birthday.mp3 (your chosen background music file)

Usage: open the HTML file in a browser or share the hosted link on WhatsApp.
--><!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Happy Birthday Tamanna!</title>
  <style>
    :root{ --bg:#0f1724; --card:#0b1220; --accent:#ffd166; }
    html,body{height:100%;margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; background: linear-gradient(180deg,#071026 0%, #0f1724 100%); color:#fff}
    .wrap{min-height:100%;display:flex;align-items:center;justify-content:center;padding:32px}
    .card{width:100%;max-width:760px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:18px;box-shadow:0 10px 30px rgba(2,6,23,0.6);overflow:hidden;position:relative}
    .left{padding:30px 26px 26px 26px}
    .photo{width:100%;height:360px;border-radius:12px;background:#0b0f14;display:flex;align-items:center;justify-content:center;overflow:hidden}
    .photo img{width:100%;height:100%;object-fit:cover}
    .header{display:flex;align-items:center;gap:16px;margin-top:18px}
    .name{font-size:28px;font-weight:700;letter-spacing:0.2px}
    .subtitle{font-size:14px;color:rgba(255,255,255,0.75);margin-top:8px}
    .message{margin-top:18px;font-size:16px;line-height:1.5;color:rgba(255,255,255,0.92)}
    .confetti-canvas{position:absolute;left:0;top:0;width:100%;height:100%;pointer-events:none}
    .controls{display:flex;gap:12px;margin-top:18px;align-items:center}
    .btn{background:linear-gradient(90deg,#ff9f1c,#ff6b6b);border:none;padding:10px 16px;border-radius:10px;color:#081018;font-weight:700;cursor:pointer;box-shadow:0 6px 18px rgba(255,107,107,0.14)}
    .btn:active{transform:translateY(1px)}
    .small{font-size:13px;color:rgba(255,255,255,0.7)}
    .footer{display:flex;align-items:center;justify-content:space-between;padding:12px 22px;background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));}
    .sparkles{position:absolute;right:-40px;top:-40px;filter:blur(20px);opacity:0.12}/* Mobile tweaks */
@media (max-width:640px){
  .photo{height:260px}
  .name{font-size:22px}
}

/* little play overlay */
.play-overlay{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);background:rgba(0,0,0,0.45);backdrop-filter:blur(2px);padding:14px;border-radius:999px;display:flex;align-items:center;gap:10px}
.pulse{width:14px;height:14px;border-radius:50%;background:var(--accent);box-shadow:0 0 12px rgba(255,209,102,0.9);animation:pulse 1.6s infinite}
@keyframes pulse{0%{transform:scale(1);opacity:1}50%{transform:scale(1.3);opacity:0.7}100%{transform:scale(1);opacity:1}}

  </style>
</head>
<body>
  <div class="wrap">
    <div class="card" id="card">
      <canvas id="confetti" class="confetti-canvas"></canvas><div style="padding:24px;display:flex;gap:20px;flex-direction:column">
    <div class="photo">
      <!-- Replace 'tamanna.jpg' with your uploaded photo file name -->
      <img id="profilePhoto" src="tamanna.jpg" alt="Tamanna" loading="lazy" />
      <div class="play-overlay" id="playOverlay" style="display:flex;">
        <div class="pulse"></div>
        <div style="font-weight:700">Tap to Play Surprise</div>
      </div>
    </div>

    <div class="header">
      <div>
        <div class="name">Happy Birthday — Tamanna urff my carino 🎉</div>
        <div class="subtitle">A special wish made just for you.</div>
      </div>
    </div>

    <div class="message">"Zindagi ke har mod pe mile tumhe khushi ka samaan,<br>
    Har din lage jaise ek naya armaan,<br>
    Jahan jahan tumhaare kadam pade, wahan khile phoolon ka jahaan,<br>
    Janmdin mubarak ho Tamanna, khush raho tum sadaa har ek subah-shaam!" 🎂✨</div>

    <div class="controls">
      <button class="btn" id="playBtn">Play Surprise</button>
      <div class="small">Audio: Happy Birthday</div>
    </div>

  </div>

  <div class="footer">
    <div class="small">Sent with love 💖</div>
    <div class="small">Powered by: Your Name</div>
  </div>

  <audio id="bgAudio" loop preload="auto">
    <!-- Replace with your audio file name -->
    <source src="happy_birthday.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
  </audio>

</div>

  </div>  <script>
    // ---------- Confetti (simple) -----------
    (function(){
      const canvas = document.getElementById('confetti');
      const ctx = canvas.getContext('2d');
      let W, H, particles = [];

      function resize(){ W = canvas.width = canvas.offsetWidth; H = canvas.height = canvas.offsetHeight }
      window.addEventListener('resize', resize);
      resize();

      function rand(min,max){ return Math.random()*(max-min)+min }
      function initParticles(){ particles = []; for(let i=0;i<140;i++){ particles.push({x:rand(0,W), y:rand(-H,0), r:rand(6,12), d:rand(1,2), color:`hsl(${Math.floor(rand(0,360))} 85% 60%)`, tilt:rand(-10,10), tiltSpeed:rand(0.05,0.12) }) } }
      initParticles();

      let angle = 0;
      function update(){ angle += 0.01; for(let p of particles){ p.y += Math.cos(angle + p.d) + 1 + p.r/10; p.x += Math.sin(angle); p.tilt += p.tiltSpeed; if(p.y > H+20){ p.y = rand(-40, -10); p.x = rand(0,W) } } }
      function draw(){ ctx.clearRect(0,0,W,H); for(let p of particles){ ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.tilt*0.02); ctx.fillStyle = p.color; ctx.fillRect(-p.r/2, -p.r/2, p.r, p.r*0.6); ctx.restore(); } }
      function loop(){ update(); draw(); requestAnimationFrame(loop); }
      loop();

      // optional: trigger burst
      window.confettiBurst = function(){ for(let i=0;i<60;i++){ particles.push({x:W/2+rand(-100,100), y:H/2+rand(-40,40), r:rand(6,12), d:rand(1,2), color:`hsl(${Math.floor(rand(0,360))} 85% 60%)`, tilt:rand(-10,10), tiltSpeed:rand(0.05,0.2) }) } }
    })();

    // ---------- Audio + play handling ----------
    const audio = document.getElementById('bgAudio');
    const playBtn = document.getElementById('playBtn');
    const overlay = document.getElementById('playOverlay');

    function startExperience(){
      audio.currentTime = 0;
      audio.play().catch(()=>{});
      overlay.style.display='none';
      playBtn.textContent = 'Play Again';
      // confetti burst once
      if(window.confettiBurst) window.confettiBurst();
    }

    playBtn.addEventListener('click', ()=>{
      startExperience();
    });

    // Also allow tapping the photo overlay
    overlay.addEventListener('click', ()=> startExperience());

    // Attempt autoplay (may be blocked). If it succeeds, show confetti.
    window.addEventListener('load', ()=>{
      audio.play().then(()=>{ overlay.style.display='none'; if(window.confettiBurst) window.confettiBurst(); }).catch(()=>{ /* no autoplay */ });
    });

    // Make the whole card shareable: when user copies URL, it's ready to send.

  </script></body>
</html>
