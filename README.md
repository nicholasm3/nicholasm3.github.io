<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Good Ear: five house tracks every week</title>
<meta name="description" content="Five house tracks worth your ear, every week, each with a note on why it made the cut.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,800&display=swap" rel="stylesheet">
<style>
:root{--blue:#2330c9;--pink:#ffd6e6;--orange:#ff5b22;--ink:#130f3d;--white:#fff8fb}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--blue);color:var(--white);font:18px/1.55 "Bricolage Grotesque",system-ui,sans-serif}
a{color:inherit}
.wrap{max-width:1100px;margin:auto;padding:0 22px}
nav{display:flex;justify-content:space-between;padding-top:22px;font-weight:600}
nav a{text-decoration:none}
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:40px;align-items:center;padding-top:56px;padding-bottom:80px}
h1{font-size:clamp(3.2rem,9vw,7rem);line-height:.9;font-weight:800;letter-spacing:-.04em;color:var(--pink)}
.hero p{margin:24px 0;max-width:30ch;font-size:1.3rem}
.btn{display:inline-block;background:var(--orange);color:var(--ink);border:0;border-radius:99px;padding:14px 26px;font:800 1rem inherit;font-family:inherit;text-decoration:none;cursor:pointer}
.record{width:100%;max-width:430px;aspect-ratio:1;margin:auto;border-radius:50%;display:grid;place-items:center;background:repeating-radial-gradient(circle,var(--ink) 0 3px,#282260 4px 5px);animation:spin 8s linear infinite}
.label{width:40%;aspect-ratio:1;border-radius:50%;background:linear-gradient(var(--orange) 50%,var(--pink) 50%);display:grid;place-items:center}
.label i{width:14px;height:14px;border-radius:50%;background:var(--blue)}
@keyframes spin{to{transform:rotate(360deg)}}
.crate{background:var(--pink);color:var(--ink);padding:70px 0}
h2{font-size:clamp(2rem,5vw,3.4rem);line-height:1;letter-spacing:-.03em;margin-bottom:30px}
.track{border-top:2px solid var(--ink)}
.track summary{display:flex;gap:20px;align-items:baseline;padding:22px 0;cursor:pointer;list-style:none}
.track summary::-webkit-details-marker{display:none}
.track b{font-size:clamp(1.5rem,4vw,2.6rem);line-height:1.1;flex:1}
.track summary::after{content:"+";font-size:2rem;font-weight:800;color:var(--blue)}
.track[open] summary::after{content:"–"}
.body{padding:0 0 28px;max-width:60ch}
.body p{margin-bottom:16px}
iframe{width:100%;height:152px;border:0;border-radius:14px}
.join,.send{padding-top:70px;padding-bottom:70px}
form{display:flex;flex-wrap:wrap;gap:12px}
input{flex:1;min-width:220px;border:0;border-radius:99px;padding:14px 22px;font:inherit}
:focus-visible{outline:3px solid var(--orange);outline-offset:3px}
footer{padding-bottom:40px;opacity:.8}
[hidden]{display:none!important}
@media(max-width:760px){.hero{grid-template-columns:1fr}.record{max-width:300px}}
@media(prefers-reduced-motion:reduce){.record{animation:none}html{scroll-behavior:auto}}
</style>
</head>
<body>
<nav class="wrap"><a href="#top">Good Ear</a><a href="#picks">This week</a></nav>
<header class="wrap hero" id="top">
  <div>
    <h1>Good ear. Good house.</h1>
    <p>Five tracks every week, dug up by someone who's been listening for 20 years.</p>
    <a class="btn" href="#picks">Hear this week's five</a>
  </div>
  <div class="record" aria-hidden="true"><div class="label"><i></i></div></div>
</header>

<main>
<section class="crate" id="picks"><div class="wrap"><h2>This week's five</h2><div id="list"></div></div></section>
<section class="wrap join" id="join" hidden><h2>Get the five by email</h2>
  <form id="form" method="post"><input type="email" name="email" required aria-label="Email address" placeholder="Email address"><button class="btn">Sign up</button></form>
</section>
<section class="wrap send" id="send" hidden><h2>Made a house track? Send it.</h2><a class="btn" id="mail">Email your track</a></section>
</main>
<footer class="wrap">© 2026 Good Ear</footer>

<script>
// ===== EDIT THIS PART =====
const SIGNUP_URL = "";   // form address from your email service
const EMAIL = "";        // where artists send tracks
// embed = the src="..." link from Spotify, SoundCloud or YouTube's embed code
const TRACKS = [
  {title:"Closing Night", artist:"The Weeknd", note:"First pick of the week.", embed:"https://www.youtube.com/embed/JkDHARbprq8"},
  {title:"Dreams", artist:"Prospa", note:"Three plays in a row in my recent listening.", embed:"https://open.spotify.com/embed/track/4F1J5Y890NaaTUOumYzYUX"},
  {title:"Over You", artist:"Josh Baker", note:"From the Breaking Point EP.", embed:""},
  {title:"Pressure", artist:"Tommy Phillips", note:"UK house, built around a mandolin sample found in Nanjing.", embed:"https://open.spotify.com/embed/track/2cVwPi5aYMCP4R0ZtHSnaA"},
  {title:"DON'T BELIEVE IT", artist:"John Summit", note:"From CTRL ESCAPE.", embed:"https://open.spotify.com/embed/track/2YhKg5CZZ01CcdfO90D0lV"}
];
// ==========================

const make = (tag, text) => Object.assign(document.createElement(tag), {textContent: text || ""});
TRACKS.forEach((t, i) => {
  const d = make("details"), s = make("summary"), body = make("div");
  d.className = "track"; d.name = "crate"; body.className = "body"; d.open = i === 0;
  s.append(make("b", t.title), make("span", t.artist));
  body.append(make("p", t.note));
  if (t.embed) {
    const f = make("iframe");
    f.src = t.embed; f.title = t.title; f.loading = "lazy"; f.allow = "encrypted-media";
    body.append(f);
  }
  d.append(s, body);
  document.getElementById("list").append(d);
});
if (SIGNUP_URL) { form.action = SIGNUP_URL; join.hidden = false; }
if (EMAIL) { mail.href = "mailto:" + EMAIL + "?subject=Track%20submission"; send.hidden = false; }
</script>
</body>
</html>
