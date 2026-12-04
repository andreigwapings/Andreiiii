<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Julius Andrei Minoncia – Web Development Portfolio</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Space+Grotesk:wght@500;700&display=swap">
<style>
  :root {
    --deep: #450A0A;
    --ground: #7F1D1D;
    --hero: #991B1B;
    --cream: #FFF5F4;
    --accent: #FCA5A5;
    --soft: #FECACA;
  }
  * { box-sizing: border-box; }
  body { margin: 0; background: var(--ground); color: #fff; font-family: Inter, sans-serif; }
  a { text-decoration: none; }
  h1, h2, .display { font-family: 'Space Grotesk', sans-serif; font-weight: 700; }
  .wrap { max-width: 1120px; margin: 0 auto; padding: 0 32px; }
  .eyebrow { font-size: 13px; font-weight: 600; letter-spacing: .14em; color: var(--accent); }

  /* Nav */
  .nav { background: var(--deep); }
  .nav .wrap { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; padding-top: 20px; padding-bottom: 20px; }
  .nav .brand { font-size: 18px; }
  .nav .links { display: flex; flex-wrap: wrap; gap: 28px; font-size: 15px; }
  .nav .links a { color: var(--soft); }
  .nav .links a:hover { color: #fff; }

  /* Hero */
  .hero { background: var(--hero); }
  .hero .wrap { display: flex; flex-wrap: wrap; align-items: center; gap: 48px; padding-top: 88px; padding-bottom: 96px; }
  .hero-text { flex: 1 1 520px; display: flex; flex-direction: column; gap: 24px; }
  .hero h1 { margin: 0; font-size: 64px; line-height: 1.04; letter-spacing: -.02em; }
  .hero p { margin: 0; font-size: 19px; line-height: 1.6; color: #FEE2E2; max-width: 560px; }
  .buttons { display: flex; flex-wrap: wrap; gap: 14px; padding-top: 8px; }
  .btn { font-weight: 600; font-size: 16px; padding: 12px 26px; border-radius: 8px; min-height: 44px; }
  .btn:hover { opacity: .88; }
  .btn-light { background: var(--cream); color: var(--ground); }
  .btn-outline { border: 2px solid var(--soft); color: #fff; }
  .chips { display: flex; flex-wrap: wrap; gap: 10px; padding-top: 8px; }
  .chip { background: var(--ground); color: #FEE2E2; font-size: 14px; font-weight: 500; padding: 8px 16px; border-radius: 999px; }
  .latest { flex: 1 1 300px; max-width: 380px; background: var(--cream); color: var(--deep); border-radius: 16px; padding: 32px; display: flex; flex-direction: column; gap: 14px; }
  .latest .label { font-size: 13px; font-weight: 600; letter-spacing: .12em; color: var(--hero); }
  .latest .title { font-size: 26px; line-height: 1.2; }
  .latest .sub { font-size: 16px; line-height: 1.5; color: var(--ground); }

  /* Badges */
  .badge { display: inline-block; align-self: flex-start; font-size: 13px; font-weight: 600; padding: 4px 14px; border-radius: 999px; }
  .badge-done { background: var(--hero); color: #fff; }
  .badge-progress { border: 2px solid var(--hero); color: var(--hero); padding: 2px 12px; }

  /* Sections */
  section { padding-top: 88px; }
  section h2 { margin: 8px 0 32px; font-size: 40px; letter-spacing: -.01em; }
  .about { display: flex; flex-wrap: wrap; gap: 40px; }
  .about .side { flex: 1 1 260px; }
  .about .side h2 { margin-bottom: 0; }
  .about .card { flex: 2 1 480px; background: var(--cream); color: var(--deep); border-radius: 16px; padding: 36px; font-size: 18px; line-height: 1.7; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 20px; }
  .belief { background: var(--hero); border-radius: 16px; padding: 32px; display: flex; flex-direction: column; gap: 16px; }
  .belief .num { font-size: 18px; color: var(--accent); }
  .belief .text { font-size: 24px; line-height: 1.25; }
  .projects { padding-bottom: 96px; }
  .projects .grid { grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); }
  .project { background: var(--cream); color: var(--deep); border-radius: 16px; padding: 32px; display: flex; flex-direction: column; gap: 14px; }
  .project .top { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; }
  .project .task { font-size: 13px; font-weight: 600; letter-spacing: .12em; color: var(--hero); }
  .project .name { font-size: 26px; line-height: 1.2; }
  .project a { color: var(--hero); font-weight: 600; padding-top: 6px; }
  .project .soon { color: var(--ground); padding-top: 6px; }

  /* Footer */
  footer { background: var(--deep); }
  footer .wrap { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; padding-top: 40px; padding-bottom: 40px; }
  footer .thanks { font-size: 20px; }
  footer .meta { font-size: 14px; color: var(--soft); }

  @media (max-width: 600px) {
    .hero h1 { font-size: 44px; }
    section h2 { font-size: 32px; }
  }
</style>
</head>
<body>

<header class="nav">
  <div class="wrap">
    <div class="brand display">Julius Andrei Minoncia</div>
    <nav class="links">
      <a href="#about">About</a>
      <a href="#beliefs">Beliefs</a>
      <a href="#projects">Projects</a>
    </nav>
  </div>
</header>

<div class="hero">
  <div class="wrap">
    <div class="hero-text">
      <div class="eyebrow">WS101 · WEB DEVELOPMENT PORTFOLIO</div>
      <h1>Julius Andrei M. Minoncia</h1>
      <p>Laboratory activities and exercises that show what I have learned in web development, data organization, and information management.</p>
      <div class="buttons">
        <a class="btn btn-light" href="#projects">View projects</a>
        <a class="btn btn-outline" href="#about">About me</a>
      </div>
      <div class="chips">
        <span class="chip">HTML</span>
        <span class="chip">CSS</span>
        <span class="chip">Git</span>
        <span class="chip">GitHub</span>
      </div>
    </div>
    <div class="latest">
      <div class="label">LATEST ACTIVITY</div>
      <div class="title display">Midterm Lab Task 2</div>
      <div class="sub">Using Tables and Lists in HTML</div>
      <span class="badge badge-progress">In progress</span>
    </div>
  </div>
</div>

<section id="about">
  <div class="wrap about">
    <div class="side">
      <div class="eyebrow">01</div>
      <h2>About me</h2>
    </div>
    <div class="card">
      I love dancing, enjoy playing games, and like meeting new people and making friends. I enjoy having fun, connecting with others, and creating memorable experiences along the way.
    </div>
  </div>
</section>

<section id="beliefs">
  <div class="wrap">
    <div class="eyebrow">02</div>
    <h2>What I believe in</h2>
    <div class="grid">
      <div class="belief"><div class="num display">01</div><div class="text display">No Man is an Island</div></div>
      <div class="belief"><div class="num display">02</div><div class="text display">Cherish all moments in Life</div></div>
      <div class="belief"><div class="num display">03</div><div class="text display">Every little blessing counts</div></div>
    </div>
  </div>
</section>

<section id="projects" class="projects">
  <div class="wrap">
    <div class="eyebrow">03</div>
    <h2>Projects</h2>
    <div class="grid">
      <div class="project">
        <div class="top">
          <div class="task">MIDTERM LAB TASK 1</div>
          <span class="badge badge-done">Done</span>
        </div>
        <div class="name display">Resume Writing Using HTML</div>
        <a href="./resume/">Open project</a>
      </div>
      <div class="project">
        <div class="top">
          <div class="task">MIDTERM LAB TASK 2</div>
          <span class="badge badge-progress">In progress</span>
        </div>
        <div class="name display">Using Tables and Lists in HTML</div>
        <div class="soon">Link coming soon</div>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="thanks display">Thank you for visiting!</div>
    <div class="meta">Julius Andrei M. Minoncia · WS101 Web Development Portfolio</div>
  </div>
</footer>

</body>
</html>
