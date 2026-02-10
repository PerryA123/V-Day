<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Charlotte 💘</title>
  <style>
    :root{
      --pink:#ff4d8d;
      --hotpink:#ff1f6a;
      --red:#ff2d2d;
      --cream:#fff1f6;
      --purple:#7a2cff;
      --shadow: 0 18px 45px rgba(0,0,0,.18);
    }

    *{ box-sizing:border-box; }
    body{
      margin:0;
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial, "Apple Color Emoji","Segoe UI Emoji";
      background:
        radial-gradient(1200px 700px at 15% 20%, rgba(255,77,141,.35), transparent 60%),
        radial-gradient(900px 600px at 85% 30%, rgba(122,44,255,.25), transparent 55%),
        radial-gradient(800px 500px at 50% 90%, rgba(255,45,45,.25), transparent 60%),
        linear-gradient(135deg, #ffb3c7 0%, #ffd1dc 35%, #ffe6ee 100%);
      overflow:hidden;
    }

    /* floating hearts background */
    .heart{
      position:absolute;
      width:18px; height:18px;
      transform: rotate(45deg);
      background: rgba(255, 77, 141, .45);
      animation: floatUp linear infinite;
      filter: drop-shadow(0 6px 10px rgba(0,0,0,.12));
    }
    .heart:before,.heart:after{
      content:"";
      position:absolute;
      width:18px; height:18px;
      background: inherit;
      border-radius:50%;
    }
    .heart:before{ left:-9px; top:0; }
    .heart:after{ left:0; top:-9px; }

    @keyframes floatUp{
      from{ transform: translateY(0) rotate(45deg); opacity:.0;}
      10%{opacity:.9;}
      to{ transform: translateY(-120vh) rotate(45deg); opacity:0;}
    }

    .card{
      width:min(680px, 92vw);
      background: rgba(255,255,255,.78);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255,255,255,.55);
      border-radius: 26px;
      box-shadow: var(--shadow);
      padding: 28px 26px 30px;
      text-align:center;
      position:relative;
    }

    .badge{
      display:inline-flex;
      align-items:center;
      gap:10px;
      padding:10px 14px;
      border-radius:999px;
      background: rgba(255, 77, 141, .12);
      border: 1px solid rgba(255, 77, 141, .25);
      color: #9b0031;
      font-weight: 700;
      letter-spacing:.2px;
      margin-bottom: 14px;
    }

    h1{
      margin: 8px 0 10px;
      font-size: clamp(30px, 4.5vw, 44px);
      line-height:1.1;
      color:#2a0b1b;
    }

    .name{
      background: linear-gradient(90deg, var(--hotpink), var(--purple));
      -webkit-background-clip:text;
      background-clip:text;
      color: transparent;
      font-weight: 900;
    }

    p{
      margin: 0 auto 18px;
      max-width: 55ch;
      color:#3a1526;
      font-size: clamp(16px, 2.2vw, 18px);
      line-height:1.55;
    }

    .stage{
      position:relative;
      height: 210px;
      margin-top: 8px;
      border-radius: 18px;
      background: linear-gradient(180deg, rgba(255,77,141,.10), rgba(255,255,255,.0));
      border: 1px dashed rgba(255,77,141,.35);
      overflow:hidden;
    }

    .buttons{
      position:absolute;
      inset: 0;
      display:flex;
      align-items:center;
      justify-content:center;
      gap: 18px;
      padding: 16px;
    }

    button{
      border:0;
      cursor:pointer;
      padding: 14px 22px;
      border-radius: 999px;
      font-size: 18px;
      font-weight: 800;
      transition: transform .08s ease, box-shadow .15s ease;
      user-select:none;
      -webkit-tap-highlight-color: transparent;
    }
    button:active{ transform: scale(.98); }

    #yesBtn{
      background: linear-gradient(135deg, #ff2d7a, #ff5aa6);
      color:white;
      box-shadow: 0 14px 30px rgba(255,45,122,.28);
    }
    #yesBtn:hover{ box-shadow: 0 16px 34px rgba(255,45,122,.36); }

    /* No button is positioned absolutely so it can move around */
    #noBtn{
      position:absolute;
      background: linear-gradient(135deg, #ffffff, #ffe6ee);
      color:#7a0028;
      border: 2px solid rgba(255,45,122,.35);
      box-shadow: 0 14px 30px rgba(0,0,0,.10);
    }

    .hint{
      margin-top: 14px;
      font-size: 13px;
      color: rgba(58,21,38,.75);
    }

    .modal{
      position:fixed;
      inset:0;
      display:none;
      align-items:center;
      justify-content:center;
      background: rgba(0,0,0,.35);
      padding: 18px;
    }
    .modalContent{
      width:min(520px, 92vw);
      background: white;
      border-radius: 22px;
      box-shadow: var(--shadow);
      padding: 22px 20px;
      text-align:center;
      border: 1px solid rgba(255,77,141,.25);
    }
    .modalContent h2{
      margin: 8px 0 8px;
      font-size: 28px;
      color:#2a0b1b;
    }
    .modalContent p{ margin-bottom: 16px; }
    .closeBtn{
      background: linear-gradient(135deg, var(--hotpink), var(--red));
      color:white;
      padding: 12px 18px;
      border-radius: 999px;
      font-weight: 900;
    }
  </style>
</head>

<body>
  <!-- floating hearts -->
  <script>
    // generate floating hearts
    const heartCount = 22;
    for (let i = 0; i < heartCount; i++) {
      const h = document.createElement("div");
      h.className = "heart";
      const size = 10 + Math.random() * 18;
      h.style.width = h.style.height = size + "px";
      h.style.left = Math.random() * 100 + "vw";
      h.style.bottom = (-10 - Math.random() * 60) + "px";
      h.style.animationDuration = (6 + Math.random() * 10) + "s";
      h.style.animationDelay = (Math.random() * 6) + "s";
      h.style.background = `rgba(255, ${50 + Math.floor(Math.random()*80)}, ${120 + Math.floor(Math.random()*90)}, ${0.25 + Math.random()*0.35})`;
      document.body.appendChild(h);
    }
  </script>

  <div class="card">
    <div class="badge">💌 Valentine Request</div>
    <h1>Charlotte, will you be my <span class="name">Valentine</span>? 💘</h1>
    <p>
      I have a very important question… and a suspiciously hard “No” button.
      Choose wisely 😇
    </p>

    <div class="stage" id="stage">
      <div class="buttons">
        <button id="yesBtn">Yes 💖</button>
        <button id="noBtn">No 🙈</button>
      </div>
    </div>

    <div class="hint">P.S. The “No” button is kinda shy.</div>
  </div>

  <div class="modal" id="modal">
    <div class="modalContent">
      <div style="font-size:42px; margin-top:4px;">🎉💞🥰</div>
      <h2>Yessss!!</h2>
      <p>
        Best decision ever 😌<br/>
        Happy Valentine’s Day, <strong>Charlotte</strong> 💖
      </p>
      <button class="closeBtn" id="closeBtn">Awww ❤️</button>
    </div>
  </div>

  <script>
    const stage = document.getElementById("stage");
    const noBtn = document.getElementById("noBtn");
    const yesBtn = document.getElementById("yesBtn");
    const modal = document.getElementById("modal");
    const closeBtn = document.getElementById("closeBtn");

    // Place the "No" button somewhere random inside the stage
    function moveNoButton() {
      const stageRect = stage.getBoundingClientRect();
      const btnRect = noBtn.getBoundingClientRect();

      // Keep inside stage bounds with padding
      const pad = 12;
      const maxX = stageRect.width - btnRect.width - pad;
      const maxY = stageRect.height - btnRect.height - pad;

      const x = pad + Math.random() * Math.max(0, maxX - pad);
      const y = pad + Math.random() * Math.max(0, maxY - pad);

      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    // Initial position
    // Wait a tick so sizes are computed correctly
    window.addEventListener("load", () => {
      moveNoButton();
    });

    // Make "No" dodge cursor AND taps
    noBtn.addEventListener("mouseenter", moveNoButton);
    noBtn.addEventListener("mousemove", moveNoButton);
    noBtn.addEventListener("pointerdown", (e) => {
      e.preventDefault();
      moveNoButton();
    });

    // If screen resizes, keep it in bounds
    window.addEventListener("resize", moveNoButton);

    // Yes button behavior
    yesBtn.addEventListener("click", () => {
      modal.style.display = "flex";
    });

    closeBtn.addEventListener("click", () => {
      modal.style.display = "none";
    });

    modal.addEventListener("click", (e) => {
      if (e.target === modal) modal.style.display = "none";
    });
  </script>
</body>
</html>
