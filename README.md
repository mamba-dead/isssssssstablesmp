<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101a13">
<title>StableSMP — Official Server</title>
<style>
:root{--bg:#101a13;--panel:#19271d;--panel2:#213327;--green:#79d65b;--lime:#b6f28b;--cream:#f1f4e8;--muted:#aab9a8;--line:#344638}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--cream);font-family:Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,sans-serif;line-height:1.6}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.12;background-image:linear-gradient(45deg,#fff 1px,transparent 1px),linear-gradient(-45deg,#fff 1px,transparent 1px);background-size:34px 34px;mask-image:linear-gradient(to bottom,black,transparent 70%)}
.wrap{width:min(1100px,calc(100% - 40px));margin:auto;position:relative}.nav{height:76px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #ffffff18}.brand{display:flex;gap:10px;align-items:center;font-weight:900;letter-spacing:.3px}.cube{width:34px;height:34px;background:linear-gradient(135deg,#a6e879 0 33%,#65b94b 33% 66%,#438c39 66%);border:2px solid #d4ffb6;box-shadow:4px 4px 0 #0005}.nav a{color:var(--muted);text-decoration:none;margin-left:24px;font-size:14px}.nav a:hover{color:var(--lime)}
.hero{padding:95px 0 78px;display:grid;grid-template-columns:1.2fr .8fr;gap:48px;align-items:center}.eyebrow{display:inline-flex;align-items:center;gap:8px;color:var(--lime);font-size:12px;font-weight:800;letter-spacing:2px;text-transform:uppercase}.dot{width:8px;height:8px;border-radius:50%;background:var(--green);box-shadow:0 0 14px var(--green)}h1{font-size:clamp(42px,6vw,72px);line-height:1.02;letter-spacing:-3px;margin:20px 0}.hero p{max-width:560px;color:var(--muted);font-size:17px}.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:30px}.btn{border:0;border-radius:8px;padding:14px 20px;font-weight:850;text-decoration:none;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;gap:8px}.primary{background:var(--green);color:#10200e;box-shadow:0 5px 0 #3d8733}.primary:hover{transform:translateY(-2px)}.secondary{border:1px solid var(--line);color:var(--cream);background:#ffffff08}.scene{height:320px;border:1px solid #ffffff20;border-radius:18px;background:radial-gradient(circle at 50% 40%,#4e8d4c55,transparent 55%),linear-gradient(160deg,#2d4933,#17251c 70%);position:relative;overflow:hidden;display:grid;place-items:center;box-shadow:0 25px 80px #0005}.sun{position:absolute;width:85px;height:85px;background:#d4f5a2;right:54px;top:42px;box-shadow:0 0 65px #c4f88b88}.mountain{position:absolute;bottom:-35px;width:120%;height:180px;background:#284b32;clip-path:polygon(0 65%,20% 18%,35% 57%,56% 0,76% 55%,90% 25%,100% 60%,100% 100%,0 100%)}.mountain.back{bottom:25px;background:#385d3d;opacity:.65;transform:scale(1.15);clip-path:polygon(0 70%,25% 10%,45% 65%,67% 5%,100% 70%,100% 100%,0 100%)}.pixel{position:absolute;width:58px;height:58px;background:#76bd53;border:5px solid #a5e27c;box-shadow:inset -10px -10px #3d873a;transform:rotate(45deg);bottom:70px;left:calc(50% - 29px)}.scene-label{position:absolute;bottom:18px;left:20px;color:#d9f7c7;font-size:11px;letter-spacing:2px;font-weight:900}
.server-card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:22px;margin-top:18px}.server-top{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:13px}.status{color:var(--lime);font-size:12px;font-weight:800}.iprow{display:flex;align-items:center;justify-content:space-between;gap:12px;background:#0e1711;border:1px solid #3b5540;border-radius:9px;padding:13px 14px;margin-top:12px}.ip{font-weight:900;font-size:18px;letter-spacing:.5px;overflow-wrap:anywhere}.copy{background:var(--green);border:0;border-radius:6px;padding:9px 12px;font-weight:900;cursor:pointer;color:#10200e;white-space:nowrap}.hint{font-size:12px;color:var(--muted);margin:10px 0 0}.section{padding:65px 0}.section h2{font-size:34px;letter-spacing:-1px;margin:0 0 10px}.sub{color:var(--muted);margin:0 0 28px}.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.card{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:22px}.card .emoji{font-size:25px}.card h3{margin:12px 0 6px}.card p{margin:0;color:var(--muted);font-size:14px}.steps{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.step{padding:20px;border-left:3px solid var(--green);background:#ffffff08}.num{color:var(--lime);font-weight:900;font-size:12px;letter-spacing:2px}.step h3{margin:8px 0 4px}.step p{color:var(--muted);font-size:14px;margin:0}.cta{background:linear-gradient(120deg,#25452c,#192c20);border:1px solid #52704a;border-radius:16px;padding:36px;display:flex;align-items:center;justify-content:space-between;gap:20px}.cta h2{margin:0 0 6px}.cta p{margin:0;color:var(--muted)}footer{border-top:1px solid #ffffff18;padding:25px 0;color:var(--muted);font-size:13px;margin-top:70px}.foot{display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}
@media(max-width:760px){.hero{grid-template-columns:1fr;padding:65px 0 45px;gap:30px}.scene{height:240px}.cards,.steps{grid-template-columns:1fr}.nav a{margin-left:12px}.nav .links a:first-child{display:none}.cta{align-items:flex-start;flex-direction:column}h1{letter-spacing:-2px}}
</style>
</head>
<body>
<header class="wrap nav">
  <div class="brand"><span class="cube"></span><span>STABLESMP <span style="color:var(--green)">SMP</span></span></div>
  <nav class="links"><a href="#about">About</a><a href="#join">How to join</a><a href="#rules">Rules</a></nav>
</header>
<main>
<section class="wrap hero">
  <div>
    <div class="eyebrow"><span class="dot"></span> COMMUNITY MINECRAFT SERVER</div>
    <h1>Your next<br><span style="color:var(--green)">adventure</span><br>starts here.</h1>
    <p>Welcome to StableSMP — a friendly Minecraft world built for exploring, creating, teaming up, and making unforgettable memories. I’m the owner, and I’d love to see you in-game!</p>
    <div class="actions"><a class="btn primary" href="#join">Join the server <span>→</span></a><a class="btn secondary" href="#about">Explore the server</a></div>
    <div class="server-card" id="join">
      <div class="server-top"><span>SERVER ADDRESS</span><span class="status">● READY TO JOIN</span></div>
      <div class="iprow"><span class="ip" id="serverIp">stablesmptime.mcsh.gg</span><button class="copy" onclick="copyIP()">COPY IP</button></div>
      <p class="hint">Java Edition · Cracked players are welcome · Join using the server address above.</p>
    </div>
  </div>
  <div class="scene" aria-label="Abstract blocky Minecraft-inspired landscape">
    <div class="sun"></div><div class="mountain back"></div><div class="mountain"></div><div class="pixel"></div><div class="scene-label">BUILD · EXPLORE · SURVIVE</div>
  </div>
</section>
<section class="wrap section" id="about">
  <h2>A world made for players</h2><p class="sub">Bring your ideas, bring your friends, and make this world yours.</p>
  <div class="cards">
    <article class="card"><div class="emoji">⛏️</div><h3>Survival gameplay</h3><p>Gather resources, build your base, explore new places, and progress at your own pace.</p></article>
    <article class="card"><div class="emoji">🏡</div><h3>Community first</h3><p>Meet other players, collaborate on builds, and help make the server welcoming.</p></article>
    <article class="card"><div class="emoji">🔓</div><h3>Cracked Minecraft supported</h3><p>Players using cracked Minecraft can also join this server.</p></article>
    <article class="card"><div class="emoji">🌄</div><h3>Your own adventure</h3><p>Discover the map, take on challenges, and leave your mark on the world.</p></article>
  </div>
</section>
<section class="wrap section" id="rules">
  <h2>How to join</h2><p class="sub">You’ll be playing in just a few steps. Cracked Minecraft players are welcome too!</p>
  <div class="steps">
    <div class="step"><div class="num">STEP 01</div><h3>Open Minecraft</h3><p>Launch the edition supported by this server.</p></div>
    <div class="step"><div class="num">STEP 02</div><h3>Add a server</h3><p>Choose Multiplayer, then Add Server. Enter the address shown above.</p></div>
    <div class="step"><div class="num">STEP 03</div><h3>Jump in!</h3><p>Save the server and connect. Please be respectful and have fun.</p></div>
  </div>
  <div style="margin-top:34px" class="cards">
    <article class="card"><div class="emoji">🤝</div><h3>Be respectful</h3><p>No harassment, hate, or bullying. Treat every player fairly.</p></article>
    <article class="card"><div class="emoji">🧱</div><h3>No griefing</h3><p>Do not destroy, steal, or alter another player's builds without permission.</p></article>
    <article class="card"><div class="emoji">🛡️</div><h3>Play fair</h3><p>No cheating, exploiting, or using unfair advantages.</p></article>
  </div>
</section>
<section class="wrap">
  <div class="cta"><div><h2>Ready to join the adventure?</h2><p>Copy the server address and see you in the world.</p></div><button class="btn primary" onclick="copyIP()">Copy server IP</button></div>
</section>
</main>
<footer><div class="wrap foot"><span>© <span id="year"></span> StableSMP · Independently owned Minecraft server</span><span>Not an official Minecraft website.</span></div></footer>
<script>
const SERVER_IP = "stablesmptime.mcsh.gg"; // Change this to your real server address.
document.getElementById("serverIp").textContent = SERVER_IP;
document.getElementById("year").textContent = new Date().getFullYear();
async function copyIP(){
  try{
    await navigator.clipboard.writeText(SERVER_IP);
    document.querySelectorAll(".copy").forEach(b=>{b.textContent="COPIED!";setTimeout(()=>b.textContent="COPY IP",1600)});
    const cta=document.querySelector(".cta .btn"); if(cta){const old=cta.textContent;cta.textContent="Copied!";setTimeout(()=>cta.textContent=old,1600)}
  }catch(e){alert("Your server IP is: "+SERVER_IP)}
}
</script>
</body>
</html>
