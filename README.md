<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Good Ear: five house tracks every week</title>
<meta name="description" content="Five house tracks worth your ear, every week, each with a note on why it made the cut.">
<link href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,400..700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#0f1216;--line:#2a3038;--text:#e8e6e1;--dim:#969ca5;--accent:#b89b6a}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--bg);color:var(--text);font:16px/1.6 Archivo,system-ui,sans-serif}
a{color:inherit;text-decoration:none}
.wrap{max-width:920px;margin:auto;padding-left:24px;padding-right:24px}
nav{display:flex;justify-content:space-between;align-items:center;padding-top:24px;padding-bottom:24px;border-bottom:1px solid var(--line)}
nav a:first-child{font-stretch:125%;font-weight:700;font-size:1.15rem}
nav a:last-child{color:var(--dim)}
.intro{padding-top:88px;padding-bottom:56px}
h1{font-size:clamp(2.2rem,6vw,3.8rem);line-height:1.05;font-stretch:115%;font-weight:600;letter-spacing:-.02em}
.intro p{color:var(--dim);margin-top:14px}
h2{font-size:1.1rem;font-weight:600;margin-bottom:16px}
#list{counter-reset:n;border-bottom:1px solid var(--line)}
.track{border-top:1px solid var(--line);counter-increment:n}
.track summary{display:grid;grid-template-columns:44px 1fr auto;gap:2px 12px;align-items:center;padding:22px 0;cursor:pointer;list-style:none}
.track summary::-webkit-details-marker{display:none}
.track summary::before{content:counter(n);grid-row:span 2;color:var(--accent)}
.track b{font-size:1.35rem;font-weight:600;grid-column:2}
.track span{color:var(--dim);grid-column:2}
.track summary::after{content:"+";grid-column:3;grid-row:1/span 2;font-size:1.5rem;color:var(--dim)}
.track[open] summary::after{content:"–"}
.track summary:hover b{color:var(--accent)}
.body{padding:0 0 26px 56px}
.body p{margin-bottom:16px;color:var(--dim)}
iframe{width:100%;height:152px;border:0;border-radius:6px}
.join,.send{padding-top:64px}
form{display:flex;flex-wrap:wrap;gap:8px}
input,.btn{border:1px solid var(--line);border-radius:4px;padding:12px 18px;font:inherit;background:transparent;color:var(--text)}
input{flex:1;min-width:220px}
.btn{display:inline-block;border-color:var(--accent);cursor:pointer}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
footer{padding-top:80px;padding-bottom:32px;color:var(--dim);font-size:.9rem}
[hidden]{display:none!important}
@media(max-width:600px){.body{padding-left:0}}
</style>
</head>
<body>
<nav class="wrap"><a href="#top">Good Ear</a><a href="#picks">Latest selection</a></nav>
<header class="wrap intro" id="top">
  <h1>Weekly house selections</h1>
  <p>Five tracks, chosen and annotated every week.</p>
</header>

<main>
<section class="wrap" id="picks"><h2>Week of December 28, 2026</h2><div id="list"></div></section>
<section class="wrap join" id="join" hidden><h2>Newsletter</h2>
  <form id="form" method="post"><input type="email" name="email" required aria-label="Email address" placeholder="Email address"><button class="btn">Sign up</button></form>
</section>
<section class="wrap send" id="send" hidden><h2>Submissions</h2><a class="btn" id="mail">Submit a track</a></section>
</main>
<footer class="wrap">© 2026 Good Ear</footer>

<script>
// ===== EDIT THIS PART =====
const SIGNUP_URL = "";   // form address from your email service
const EMAIL = "";        // where artists send tracks
// embed = the src="..." link from Spotify, SoundCloud or YouTube's embed code
const TRACKS = [
  {title:"True", artist:"Clementine Douglas", note:"", embed:"https://open.spotify.com/embed/track/21SUW6VqiPSwSumXMPYQtz?si=3d2efcdbd24040af"},
  {title:"Dreams", artist:"Prospa", note:"From Free Your Mind.", embed:"https://open.spotify.com/embed/track/4F1J5Y890NaaTUOumYzYUX"},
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
