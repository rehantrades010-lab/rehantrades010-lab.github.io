<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Muhammad Rehan — Forex & Crypto Trader</title>
  <meta name="description" content="Muhammad Rehan | Experienced Forex & Crypto Trader | Market insights, trade setups & risk-managed strategies">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Poppins:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg1: #041824;
      --bg2: #062c3f;
      --accent: #0be7a1;
      --text: #ffffff;
    }
    * {margin:0;padding:0;box-sizing:border-box;}
    body {
      font-family: 'Inter', sans-serif;
      background: linear-gradient(135deg,var(--bg1),var(--bg2));
      color: var(--text);
      line-height:1.6;
    }
    header {
      padding: 80px 20px;
      text-align: center;
      animation: fadeDown 1s ease-out;
    }
    header h1 {
      font-family: 'Poppins', sans-serif;
      font-size: 2.8rem;
      font-weight:700;
    }
    header p {
      font-size:1.1rem;
      max-width:600px;
      margin:10px auto 0;
      opacity:0.85;
    }
    .btn-main {
      display:inline-block;
      margin-top:20px;
      background:var(--accent);
      color:#041824;
      padding:12px 26px;
      border-radius:30px;
      font-weight:600;
      text-decoration:none;
      transition:transform .2s;
    }
    .btn-main:hover {transform:scale(1.05);}
    section {
      max-width: 1000px;
      margin:60px auto;
      padding:0 20px;
      animation: fadeUp 1s ease-out;
    }
    .card {
      background: rgba(255,255,255,0.05);
      border-radius:16px;
      padding:24px;
      margin-bottom:20px;
      backdrop-filter: blur(4px);
    }
    h2 {
      font-family:'Poppins',sans-serif;
      margin-bottom:12px;
      font-size:1.8rem;
    }
    .skills span {
      display:inline-block;
      background:rgba(255,255,255,0.1);
      padding:6px 12px;
      border-radius:999px;
      font-size:0.9rem;
      margin:4px;
    }
    .socials {
      display:flex;
      justify-content:center;
      gap:14px;
      margin-top:18px;
      flex-wrap:wrap;
    }
    .socials a {
      display:flex;
      align-items:center;
      gap:6px;
      text-decoration:none;
      color:var(--accent);
      font-weight:600;
      transition:color .2s;
    }
    .socials a:hover {color:#ffffff;}
    footer {
      text-align:center;
      font-size:0.85rem;
      opacity:0.6;
      padding:30px 10px;
    }

    /* Animations */
    @keyframes fadeDown {0%{opacity:0;transform:translateY(-20px);}100%{opacity:1;transform:translateY(0);}}
    @keyframes fadeUp {0%{opacity:0;transform:translateY(40px);}100%{opacity:1;transform:translateY(0);}}
  </style>
</head>
<body>
  <header>
    <h1>Muhammad Rehan</h1>
    <p>Experienced Forex & Crypto Trader — Market insights, trade setups & risk-managed strategies.</p>
    <a class="btn-main" href="#contact">Connect With Me</a>
  </header>

  <section>
    <div class="card">
      <h2>About Me</h2>
      <p>I’m <strong>Muhammad Rehan</strong>, a seasoned Forex & Crypto trader. I analyze market trends, share trade setups, and help traders improve with risk-managed strategies.</p>
      <div class="skills">
        <span>Forex Trading</span>
        <span>Crypto Trading</span>
        <span>Technical Analysis</span>
        <span>Risk Management</span>
        <span>Market Signals</span>
      </div>
    </div>

    <div class="card">
      <h2>Follow My Updates</h2>
      <p>Get my latest trade ideas, market updates, and insights on these platforms:</p>
      <div class="socials">
        <a href="https://www.tiktok.com/@rehan_trader101" target="_blank">🎵 TikTok</a>
        <a href="https://www.instagram.com/innocext__rehan5" target="_blank">📸 Instagram 1</a>
        <a href="https://www.instagram.com/rehantrader010" target="_blank">📸 Instagram 2</a>
        <a href="https://whatsapp.com/channel/0029Vb5UiIOCnA7lvadWQz06or" target="_blank">💬 WhatsApp Channel</a>
      </div>
    </div>

    <div id="contact" class="card">
      <h2>Contact Me</h2>
      <p>Email: <a href="mailto:your.email@example.com" style="color:var(--accent);">your.email@example.com</a></p>
    </div>
  </section>

  <footer>
    © <span id="y"></span> Muhammad Rehan — Rehan Trades
  </footer>

  <script>document.getElementById('y').textContent=new Date().getFullYear();</script>
</body>
</html>
