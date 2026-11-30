# nicholasm3.github.io

<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Good Ear: five house tracks worth your time, every week</title>
<meta name="description" content="Five under-the-radar house tracks every week, with a note on why each one made the cut.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700;800&family=Hanken+Grotesk:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#F2F0FB; --surface:#E4E1F6; --ink:#1A1646; --muted:#58547F;
  --accent:#3538D9; --accent-ink:#FFFFFF; --hot:#FF7A9C; --line:#CAC6EA;
  --display:"Big Shoulders Display","Arial Narrow",Impact,sans-serif;
  --body:"Hanken Grotesk",system-ui,-apple-system,"Segoe UI",sans-serif;
}
@media (prefers-color-scheme:dark){
  :root{--bg:#171340; --surface:#221D57; --ink:#EEEBFF; --muted:#B0ABDD;
        --accent:#9AA0FF; --accent-ink:#14103A; --hot:#FF8FAE; --line:#352F73;}
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.0625rem/1.6 var(--body)}
a{color:inherit}
:focus-visible{outline:3px solid var(--accent);outline-offset:3px;border-radius:4px}
.wrap{max-width:1080px;margin:0 auto;padding:0 1.5rem}

/* header */
header .wrap{display:flex;align-items:center;justify-content:space-between;padding-top:1.5rem;padding-bottom:1.5rem}
.brand{font:800 1.9rem/1 var(--display);text-decoration:none;letter-spacing:.01em}
nav{display:flex;gap:1.5rem}
nav a{text-decoration:none;font-weight:500;color:var(--muted)}
nav a:hover{color:var(--ink);text-decoration:underline;text-underline-offset:4px}

/* hero */
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:3rem;align-items:center;padding:2.5rem 0 4.5rem}
h1{font:800 clamp(3rem,7.5vw,5.75rem)/.92 var(--display);letter-spacing:-.005em;margin:0 0 1.25rem}
.lede{font-size:1.2rem;color:var(--muted);max-width:34ch;margin:0 0 2rem}
.signup{display:flex;gap:.6rem;flex-wrap:wrap;max-width:30rem}
.signup input{flex:1 1 14rem;font:inherit;padding:.85rem 1rem;border:2px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink)}
.signup input::placeholder{color:var(--muted)}
.btn{font:700 1rem var(--body);padding:.85rem 1.4rem;border:0;border-radius:10px;background:var(--accent);color:var(--accent-ink);cursor:pointer;text-decoration:none;display:inline-block}
.btn:hover{filter:brightness(1.08)}
.fine{font-size:.9rem;color:var(--muted);margin:.75rem 0 0}

/* the record: the one memorable thing */
.record{position:relative;width:min(100%,420px);aspect-ratio:1;margin-inline:auto;border-radius:50%;
  background:repeating-radial-gradient(circle at 50% 50%,#1B1750 0 2px,#2A2470 2px 4px);
  box-shadow:0 0 0 10px var(--surface);animation:spin 30s linear infinite}
.record::before{content:"";position:absolute;inset:0;border-radius:50%;
  background:conic-gradient(transparent 0 18%,rgba(255,255,255,.16) 25%,transparent 32% 68%,rgba(255,255,255,.16) 75%,transparent 82%)}
.record .label{position:absolute;inset:32%;border-radius:50%;background:var(--hot);color:#1A1646;
  display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:.5rem;line-height:1.1}
.record .label::after{content:"";position:absolute;width:7%;aspect-ratio:1;border-radius:50%;background:var(--bg);top:50%;left:50%;transform:translate(-50%,-50%)}
.label small{font:500 clamp(.55rem,1.8vw,.75rem)/1.2 var(--body);margin-bottom:.15rem}
.label strong{font:800 clamp(.95rem,3.2vw,1.45rem)/1 var(--display)}
.label span{font:500 clamp(.55rem,1.8vw,.75rem)/1.2 var(--body);margin-top:.15rem}
@keyframes spin{to{transform:rotate(360deg)}}

/* picks */
section{padding:3.5rem 0}
h2{font:800 clamp(2rem,4.5vw,3rem)/1 var(--display);margin:0 0 .5rem}
.sub{color:var(--muted);margin:0 0 2rem;max-width:52ch}
.pick{display:grid;grid-template-columns:72px 1fr auto;gap:1.25rem;align-items:center;padding:1.25rem 0;border-top:1px solid var(--line)}
.pick:last-child{border-bottom:1px solid var(--line)}
.art{width:72px;aspect-ratio:1;border-radius:6px;background:linear-gradient(140deg,var(--a),var(--b))}
.pick h3{margin:0;font:700 1.15rem/1.3 var(--body)}
.pick h3 span{font-weight:400;color:var(--muted)}
.pick p{margin:.25rem 0 0;max-width:62ch;color:var(--muted)}
.listen{font-weight:700;text-decoration:underline;text-underline-offset:4px;text-decoration-color:var(--accent)}
.listen:hover{color:var(--accent)}

/* submit */
.band{background:var(--surface);border-radius:20px;padding:3rem;display:grid;grid-template-columns:1.2fr auto;gap:2rem;align-items:center}
.band h2{margin-bottom:.75rem}
.band p{margin:0;max-width:46ch;color:var(--muted)}

footer{padding:3rem 0;color:var(--muted);font-size:.95rem}

@media (max-width:800px){
  .hero{grid-template-columns:1fr;gap:2.5rem;padding-top:1rem}
  .record{width:min(80%,340px)}
  .band{grid-template-columns:1fr;padding:2rem}
  .pick{grid-template-columns:56px 1fr;gap:1rem}
  .art{width:56px}
  .listen{grid-column:2}
}
@media (prefers-reduced-motion:reduce){
  .record{animation:none}
  html{scroll-behavior:auto}
}
</style>
</head>
<body>

<header>
  <div class="wrap">
    <a class="brand" href="#top">Good Ear</a>
    <nav aria-label="Main">
      <a href="#picks">This week</a>
      <a href="#submit">Send music</a>
      <a href="#join">Newsletter</a>
    </nav>
  </div>
</header>

<main id="top">
  <div class="wrap">
    <div class="hero">
      <div>
        <h1>Five house tracks worth your ear, every week.</h1>
        <p class="lede">Under-the-radar picks, each with a note on why it made the cut.</p>
        <!-- NEWSLETTER: replace the action URL with your provider's form endpoint (Buttondown, Kit, Mailchimp, etc.) -->
        <form class="signup" id="join" action="#" method="post">
          <label for="email" style="position:absolute;left:-9999px">Email address</label>
          <input id="email" name="email" type="email" placeholder="you@example.com" required autocomplete="email">
          <button class="btn" type="submit">Get the weekly five</button>
        </form>
        <p class="fine">One email a week. Unsubscribe any time.</p>
      </div>

      <div class="record" role="img" aria-label="A spinning record labeled with this week's top pick, Low Tide Room by Marlowe Ames">
        <div class="label">
          <small>Pick of the week</small>
          <strong>Low Tide Room</strong>
          <span>Marlowe Ames</span>
        </div>
      </div>
    </div>
  </div>

  <div class="wrap">
    <section id="picks">
      <h2>This week's five</h2>
      <p class="sub">Week of November 30, 2026. Placeholder entries: swap in your own picks and links.</p>

      <!-- Each pick: edit the title, artist, note, gradient colors, and Listen link.
           To embed a player instead, paste the Bandcamp or SoundCloud embed code under the note. -->
      <article class="pick">
        <div class="art" style="--a:#FF7A9C;--b:#3538D9"></div>
        <div>
          <h3>Low Tide Room <span>by Marlowe Ames</span></h3>
          <p>Warm Rhodes chords over a swung kick that never rushes. It sounds like a kitchen at 4 a.m. when the party has finally gotten honest.</p>
        </div>
        <a class="listen" href="#">Listen</a>
      </article>

      <article class="pick">
        <div class="art" style="--a:#FFC46B;--b:#B0336B"></div>
        <div>
          <h3>Paper Lanterns <span>by Dez Okafor</span></h3>
          <p>The bassline does the talking here, and the vocal chop only shows up when the track needs it. Restraint is the whole trick.</p>
        </div>
        <a class="listen" href="#">Listen</a>
      </article>

      <article class="pick">
        <div class="art" style="--a:#6BD1C4;--b:#2A2470"></div>
        <div>
          <h3>Third Floor Tape <span>by Kite &amp; Sable</span></h3>
          <p>Dusty drums and a hi-hat pattern that keeps tilting just off the grid. Sounds sampled from a cassette somebody kept too long, in a good way.</p>
        </div>
        <a class="listen" href="#">Listen</a>
      </article>

      <article class="pick">
        <div class="art" style="--a:#C7B6FF;--b:#3538D9"></div>
        <div>
          <h3>Slow Orbit <span>by Nia Valdés</span></h3>
          <p>A pad that swells for three minutes before the beat lands. Worth waiting for, and the payoff is bigger than it has any right to be.</p>
        </div>
        <a class="listen" href="#">Listen</a>
      </article>

      <article class="pick">
        <div class="art" style="--a:#FF8FAE;--b:#1A1646"></div>
        <div>
          <h3>Half Light <span>by Ruben Aarts</span></h3>
          <p>The closer. Sparse, patient, and built for the last hour of a night, when the people left on the floor are the ones who came to hear the music.</p>
        </div>
        <a class="listen" href="#">Listen</a>
      </article>
    </section>

    <section id="submit">
      <div class="band">
        <div>
          <h2>Make house music? Send it over.</h2>
          <p>Every submission gets listened to. Picks get a write-up here, and everyone who sends something gets a short reply.</p>
        </div>
        <!-- Replace with your real email, or swap for a form service later -->
        <a class="btn" href="mailto:hello@example.com?subject=Track%20submission">Email your track</a>
      </div>
    </section>
  </div>
</main>

<footer>
  <div class="wrap">&copy; 2026 Good Ear. Picks are chosen by ear, not by follower count.</div>
</footer>

</body>
</html>
