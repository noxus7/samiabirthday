<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Samia 🎂</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Nunito:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --pink: #f7a8c4;
    --rose: #e8638a;
    --blush: #fde8f0;
    --peach: #ffd6c0;
    --cream: #fff9f5;
    --text: #4a2035;
    --muted: #9c6080;
  }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--cream);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* FLOATING HEARTS */
  .hearts-bg {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
    overflow: hidden;
  }
  .heart {
    position: absolute;
    bottom: -60px;
    font-size: 20px;
    opacity: 0;
    animation: floatUp linear infinite;
  }
  @keyframes floatUp {
    0% { opacity: 0; transform: translateY(0) rotate(0deg) scale(0.8); }
    10% { opacity: 0.6; }
    90% { opacity: 0.3; }
    100% { opacity: 0; transform: translateY(-110vh) rotate(360deg) scale(1.2); }
  }

  /* HERO */
  .hero {
    position: relative;
    z-index: 1;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 3rem 2rem;
  }

  .cake-emoji {
    font-size: 5rem;
    animation: bounce 2s ease-in-out infinite;
    display: block;
    margin-bottom: 1rem;
  }
  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-12px); }
  }

  .hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 10vw, 7rem);
    font-weight: 700;
    color: var(--rose);
    line-height: 1.05;
    letter-spacing: -1px;
    margin-bottom: 0.5rem;
  }

  .hero .subtitle {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: clamp(1.1rem, 3vw, 1.6rem);
    color: var(--muted);
    margin-bottom: 2.5rem;
    letter-spacing: 0.02em;
  }

  .scroll-hint {
    font-size: 0.85rem;
    color: var(--muted);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    animation: pulse 2s ease-in-out infinite;
  }
  .scroll-hint::after { content: ' ↓'; }
  @keyframes pulse {
    0%, 100% { opacity: 0.5; }
    50% { opacity: 1; }
  }

  /* MUSIC SECTION */
  .section {
    position: relative;
    z-index: 1;
    padding: 5rem 2rem;
    max-width: 760px;
    margin: 0 auto;
  }

  .section-label {
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    color: var(--pink);
    font-weight: 600;
    margin-bottom: 0.75rem;
  }

  .section h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 6vw, 3.5rem);
    font-weight: 700;
    color: var(--rose);
    line-height: 1.1;
    margin-bottom: 2rem;
  }

  /* MUSIC PLAYER */
  .player-card {
    background: white;
    border-radius: 28px;
    padding: 2.5rem;
    box-shadow: 0 8px 40px rgba(232, 99, 138, 0.12);
    border: 2px solid var(--blush);
    position: relative;
    overflow: hidden;
  }
  .player-card::before {
    content: '';
    position: absolute;
    top: -60px; right: -60px;
    width: 200px; height: 200px;
    background: radial-gradient(circle, #fde8f0 0%, transparent 70%);
    border-radius: 50%;
  }

  .song-info {
    display: flex;
    align-items: center;
    gap: 1.5rem;
    margin-bottom: 2rem;
  }

  .album-art {
    width: 80px;
    height: 80px;
    border-radius: 16px;
    background: linear-gradient(135deg, #e8638a, #f7a8c4, #ffd6c0);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 2.2rem;
    flex-shrink: 0;
    box-shadow: 0 4px 16px rgba(232, 99, 138, 0.3);
    animation: spin 8s linear infinite;
    animation-play-state: paused;
  }
  .album-art.playing { animation-play-state: running; }
  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }

  .song-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.6rem;
    font-weight: 700;
    color: var(--text);
  }
  .song-artist {
    font-size: 0.95rem;
    color: var(--muted);
    margin-top: 0.2rem;
  }

  /* Progress */
  .progress-bar {
    width: 100%;
    height: 6px;
    background: var(--blush);
    border-radius: 99px;
    margin-bottom: 0.5rem;
    cursor: pointer;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #e8638a, #f7a8c4);
    border-radius: 99px;
    transition: width 0.5s linear;
  }
  .time-row {
    display: flex;
    justify-content: space-between;
    font-size: 0.78rem;
    color: var(--muted);
    margin-bottom: 1.5rem;
  }

  .controls {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1.5rem;
  }
  .ctrl-btn {
    background: none;
    border: none;
    cursor: pointer;
    color: var(--muted);
    font-size: 1.5rem;
    transition: color 0.2s, transform 0.15s;
    padding: 0.4rem;
    display: flex;
  }
  .ctrl-btn:hover { color: var(--rose); transform: scale(1.1); }

  .play-btn {
    width: 58px; height: 58px;
    background: linear-gradient(135deg, #e8638a, #f7a8c4);
    border: none;
    border-radius: 50%;
    cursor: pointer;
    font-size: 1.4rem;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    box-shadow: 0 4px 16px rgba(232, 99, 138, 0.4);
    transition: transform 0.15s, box-shadow 0.15s;
  }
  .play-btn:hover { transform: scale(1.05); box-shadow: 0 6px 24px rgba(232, 99, 138, 0.5); }
  .play-btn:active { transform: scale(0.97); }

  .spotify-link {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    margin-top: 1.5rem;
    padding: 0.6rem 1.2rem;
    background: #1DB954;
    color: white;
    border-radius: 99px;
    font-size: 0.85rem;
    font-weight: 600;
    text-decoration: none;
    transition: opacity 0.2s, transform 0.15s;
  }
  .spotify-link:hover { opacity: 0.9; transform: translateY(-1px); }

  /* LETTER SECTION */
  .letter-section {
    position: relative;
    z-index: 1;
    padding: 5rem 2rem;
    max-width: 680px;
    margin: 0 auto;
    text-align: center;
  }

  .letter-card {
    background: white;
    border-radius: 28px;
    padding: 3rem 3rem;
    box-shadow: 0 8px 40px rgba(232, 99, 138, 0.1);
    border: 2px solid var(--blush);
    text-align: left;
    position: relative;
  }
  .letter-card::after {
    content: '✦';
    position: absolute;
    top: 1.2rem; right: 1.5rem;
    font-size: 1.5rem;
    color: var(--pink);
  }

  .letter-card p {
    font-size: 1.05rem;
    line-height: 1.9;
    color: var(--text);
    margin-bottom: 1.2rem;
  }
  .letter-card .sign {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 1.3rem;
    color: var(--rose);
    margin-top: 1.5rem;
  }

  /* WISHES ROW */
  .wishes {
    position: relative;
    z-index: 1;
    padding: 4rem 2rem;
    max-width: 900px;
    margin: 0 auto;
  }
  .wishes h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.8rem, 5vw, 3rem);
    color: var(--rose);
    text-align: center;
    margin-bottom: 2.5rem;
  }
  .wishes-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1.2rem;
  }
  .wish-card {
    background: white;
    border-radius: 20px;
    padding: 1.5rem;
    text-align: center;
    border: 2px solid var(--blush);
    transition: transform 0.25s, box-shadow 0.25s;
  }
  .wish-card:hover { transform: translateY(-4px); box-shadow: 0 8px 30px rgba(232, 99, 138, 0.15); }
  .wish-card .icon { font-size: 2rem; margin-bottom: 0.7rem; }
  .wish-card p { font-size: 0.95rem; color: var(--text); line-height: 1.5; }

  /* FOOTER */
  footer {
    position: relative;
    z-index: 1;
    text-align: center;
    padding: 3rem 2rem 4rem;
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 1.5rem;
    color: var(--rose);
  }

  /* DIVIDER */
  .divider {
    position: relative;
    z-index: 1;
    text-align: center;
    color: var(--pink);
    font-size: 1.2rem;
    letter-spacing: 0.8rem;
    margin: 0 auto;
    max-width: 300px;
  }

  /* Confetti on click */
  .confetti-piece {
    position: fixed;
    width: 10px;
    height: 10px;
    border-radius: 2px;
    pointer-events: none;
    z-index: 999;
    animation: confettiFall 1.2s ease-in forwards;
  }
  @keyframes confettiFall {
    0% { transform: translateY(0) rotate(0deg); opacity: 1; }
    100% { transform: translateY(200px) rotate(720deg); opacity: 0; }
  }
</style>
</head>
<body>

<!-- Floating hearts background -->
<div class="hearts-bg" id="heartsBg"></div>

<!-- HERO -->
<section class="hero">
  <span class="cake-emoji">🎂</span>
  <h1>Happy Birthday<br>Samia</h1>
  <p class="subtitle">Today the world is a little more beautiful — because of you.</p>
  <span class="scroll-hint">scroll</span>
</section>

<div class="divider">♥ ♥ ♥</div>

<!-- MUSIC SECTION -->
<section class="section">
  <p class="section-label">your song</p>
  <h2>Play it for you 🎵</h2>
  <div class="player-card">
    <div class="song-info">
      <div class="album-art" id="albumArt">🐰</div>
      <div>
        <div class="song-title">Baile</div>
        <div class="song-artist">Bad Bunny</div>
      </div>
    </div>
    <div class="progress-bar" id="progressBar">
      <div class="progress-fill" id="progressFill"></div>
    </div>
    <div class="time-row">
      <span id="currentTime">0:00</span>
      <span id="totalTime">3:45</span>
    </div>
    <div class="controls">
      <button class="ctrl-btn" onclick="restart()" title="Restart">⏮</button>
      <button class="play-btn" id="playBtn" onclick="togglePlay()">▶</button>
      <button class="ctrl-btn" onclick="toggleHeart(this)" title="Love it">🤍</button>
    </div>
    <div style="text-align:center">
      <a class="spotify-link" href="https://open.spotify.com/search/Baile%20Bad%20Bunny" target="_blank">
        ♫ Open on Spotify
      </a>
    </div>
  </div>
</section>

<div class="divider">✦ ✦ ✦</div>

<!-- LETTER -->
<section class="letter-section">
  <p class="section-label">a little note</p>
  <div class="letter-card">
    <p>My dearest Samia,</p>
    <p>On your special day, I just want you to know how incredibly lucky I am to have you in my life. You make ordinary moments feel magical and every day brighter just by being you.</p>
    <p>You deserve all the love, joy, and happiness the world has to give — and I hope this birthday brings you every single bit of it.</p>
    <p>Here's to you, to us, and to all the beautiful moments still to come. 🌸</p>
    <p class="sign">With all my love, always ♥</p>
  </div>
</section>

<div class="divider">♥ ♥ ♥</div>

<!-- WISHES -->
<section class="wishes">
  <h2>Birthday Wishes for You ✨</h2>
  <div class="wishes-grid">
    <div class="wish-card">
      <div class="icon">💫</div>
      <p>May all your dreams come true this year</p>
    </div>
    <div class="wish-card">
      <div class="icon">🌸</div>
      <p>May you always bloom like the flower you are</p>
    </div>
    <div class="wish-card">
      <div class="icon">🍰</div>
      <p>May today be as sweet as you are</p>
    </div>
    <div class="wish-card">
      <div class="icon">🌙</div>
      <p>May every night bring you peace and every morning bring you joy</p>
    </div>
  </div>
</section>

<!-- NOTE SECTION -->
<section class="letter-section" style="padding-top: 2rem;">
  <p class="section-label">a note for you</p>
  <div class="letter-card">
    <p>bac fjiib nchaalah dont worry my girl 🌸</p>
  </div>
</section>

<!-- FOOTER with hidden "I love you" -->
<footer>
  Happy Birthday, Samia 🎂
  <span id="hiddenMsg" style="opacity:0; font-size:0; user-select:none; pointer-events:none;" aria-hidden="true">— I love you ♥</span>
</footer>
<p style="text-align:center; font-size:0.75rem; color:var(--pink); letter-spacing:0.08em; padding-bottom:2rem; position:relative; z-index:1;">
  <em>psst… hover here ↓</em>
</p>
<p id="secretMsg" style="text-align:center; font-size:1.4rem; font-family:'Playfair Display',serif; font-style:italic; color:transparent; padding-bottom:3rem; position:relative; z-index:1; cursor:default; transition: color 0.6s; user-select:none;"
  onmouseenter="this.style.color='var(--rose)'"
  onmouseleave="this.style.color='transparent'"
  ontouchstart="this.style.color='var(--rose)'"
  ontouchend="setTimeout(()=>this.style.color='transparent',2000)"
>I love you ♥</p>

<script>
  // Floating hearts
  const heartsBg = document.getElementById('heartsBg');
  const emojis = ['♥', '🌸', '✨', '💕', '🌺', '💖', '🎀', '💝'];
  function spawnHeart() {
    const h = document.createElement('div');
    h.className = 'heart';
    h.textContent = emojis[Math.floor(Math.random() * emojis.length)];
    h.style.left = Math.random() * 100 + 'vw';
    h.style.fontSize = (14 + Math.random() * 18) + 'px';
    const dur = 6 + Math.random() * 8;
    h.style.animationDuration = dur + 's';
    h.style.animationDelay = Math.random() * 4 + 's';
    heartsBg.appendChild(h);
    setTimeout(() => h.remove(), (dur + 4) * 1000);
  }
  for (let i = 0; i < 18; i++) setTimeout(spawnHeart, i * 600);
  setInterval(spawnHeart, 1200);

  // Music player simulation
  let playing = false;
  let elapsed = 0;
  const totalSeconds = 225;
  let timer = null;
  const playBtn = document.getElementById('playBtn');
  const albumArt = document.getElementById('albumArt');
  const progressFill = document.getElementById('progressFill');
  const currentTimeEl = document.getElementById('currentTime');

  function fmtTime(s) {
    return Math.floor(s / 60) + ':' + String(Math.floor(s % 60)).padStart(2, '0');
  }
  function updateProgress() {
    elapsed++;
    if (elapsed >= totalSeconds) { elapsed = 0; }
    progressFill.style.width = (elapsed / totalSeconds * 100) + '%';
    currentTimeEl.textContent = fmtTime(elapsed);
  }
  function togglePlay() {
    playing = !playing;
    playBtn.textContent = playing ? '⏸' : '▶';
    if (playing) {
      albumArt.classList.add('playing');
      timer = setInterval(updateProgress, 1000);
    } else {
      albumArt.classList.remove('playing');
      clearInterval(timer);
    }
  }
  function restart() { elapsed = 0; progressFill.style.width = '0%'; currentTimeEl.textContent = '0:00'; }
  function toggleHeart(btn) { btn.textContent = btn.textContent === '🤍' ? '❤️' : '🤍'; }

  // Confetti on play btn click
  document.querySelector('.play-btn').addEventListener('click', function(e) {
    const colors = ['#e8638a','#f7a8c4','#ffd6c0','#fde8f0','#a855f7'];
    for (let i = 0; i < 20; i++) {
      const c = document.createElement('div');
      c.className = 'confetti-piece';
      c.style.left = (e.clientX + (Math.random()-0.5)*60) + 'px';
      c.style.top = (e.clientY + (Math.random()-0.5)*30) + 'px';
      c.style.background = colors[Math.floor(Math.random()*colors.length)];
      c.style.animationDelay = Math.random()*0.3 + 's';
      document.body.appendChild(c);
      setTimeout(() => c.remove(), 1500);
    }
  });
</script>
</body>
</html>
