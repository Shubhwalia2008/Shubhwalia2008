
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shubh Walia | LinkedIn Showcase Portfolio</title>
  <meta name="description" content="A polished personal showcase website for LinkedIn featuring education, certifications, skills, projects, and future goals." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#f6f3ed;
      --paper:#fffdf8;
      --ink:#121212;
      --muted:#5f5a52;
      --line:rgba(18,18,18,.12);
      --accent:#8b5e34;
      --accent-2:#2d4f6c;
      --soft:#ebe2d3;
      --soft-2:#dde7ef;
      --shadow:0 18px 60px rgba(38,27,17,.08);
      --radius:24px;
      --max:1240px;
    }

    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family:'DM Sans', sans-serif;
      color:var(--ink);
      background:
        radial-gradient(circle at top left, rgba(139,94,52,.10), transparent 34%),
        radial-gradient(circle at 90% 20%, rgba(45,79,108,.10), transparent 26%),
        linear-gradient(180deg, #f8f5ef 0%, #f3efe7 100%);
      overflow-x:hidden;
    }

    body::before{
      content:"";
      position:fixed;
      inset:0;
      pointer-events:none;
      opacity:.35;
      background-image:
        linear-gradient(rgba(18,18,18,.025) 1px, transparent 1px),
        linear-gradient(90deg, rgba(18,18,18,.025) 1px, transparent 1px);
      background-size:32px 32px;
      mask-image:linear-gradient(to bottom, rgba(0,0,0,.8), rgba(0,0,0,.2));
    }

    h1,h2,h3,h4{
      font-family:'Space Grotesk', sans-serif;
      margin:0;
      line-height:.95;
      letter-spacing:-.03em;
    }

    p{line-height:1.65; margin:0}
    a{text-decoration:none; color:inherit}
    img{max-width:100%}

    .wrap{
      width:min(var(--max), calc(100% - 2rem));
      margin-inline:auto;
    }

    .reveal{
      opacity:0;
      transform:translateY(24px);
      transition:opacity .8s ease, transform .8s ease;
    }
    .reveal.visible{
      opacity:1;
      transform:translateY(0);
    }

    .stagger > *{
      opacity:0;
      transform:translateY(18px);
      animation:rise .8s ease forwards;
    }

    .stagger > *:nth-child(1){animation-delay:.08s}
    .stagger > *:nth-child(2){animation-delay:.18s}
    .stagger > *:nth-child(3){animation-delay:.28s}
    .stagger > *:nth-child(4){animation-delay:.38s}
    .stagger > *:nth-child(5){animation-delay:.48s}
    .stagger > *:nth-child(6){animation-delay:.58s}

    @keyframes rise{
      to{opacity:1; transform:translateY(0)}
    }

    header{
      position:sticky;
      top:0;
      z-index:50;
      backdrop-filter:blur(14px);
      background:rgba(248,245,239,.68);
      border-bottom:1px solid rgba(18,18,18,.06);
    }

    .nav{
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding:.95rem 0;
      gap:1rem;
    }

    .brand{
      display:flex;
      align-items:center;
      gap:.85rem;
      font-family:'Space Grotesk', sans-serif;
      font-weight:700;
      letter-spacing:-.03em;
    }

    .brand-mark{
      width:42px;
      height:42px;
      border-radius:14px;
      background:
        linear-gradient(135deg, var(--accent), #c89968 60%, #f1dfc4);
      position:relative;
      box-shadow:var(--shadow);
      overflow:hidden;
    }

    .brand-mark::before,
    .brand-mark::after{
      content:"";
      position:absolute;
      border-radius:50%;
      background:rgba(255,255,255,.35);
    }
    .brand-mark::before{
      width:22px;height:22px; top:5px; right:5px;
    }
    .brand-mark::after{
      width:34px;height:34px; bottom:-10px; left:-8px;
    }

    .nav-links{
      display:none;
      gap:1.25rem;
      color:var(--muted);
      font-size:.98rem;
    }

    .nav-links a{
      position:relative;
      padding:.2rem 0;
    }

    .nav-links a::after{
      content:"";
      position:absolute;
      left:0; bottom:-4px;
      width:100%; height:2px;
      transform:scaleX(0);
      transform-origin:left;
      transition:transform .3s ease;
      background:var(--ink);
    }

    .nav-links a:hover::after{transform:scaleX(1)}

    .nav-cta{
      display:flex;
      gap:.75rem;
      align-items:center;
    }

    .btn{
      border:none;
      cursor:pointer;
      border-radius:999px;
      padding:.95rem 1.2rem;
      font-family:'DM Sans', sans-serif;
      font-weight:700;
      transition:transform .25s ease, box-shadow .25s ease, background .25s ease, color .25s ease;
    }

    .btn:active{transform:scale(.98)}
    .btn-primary{
      background:var(--ink);
      color:#fff;
      box-shadow:0 14px 30px rgba(18,18,18,.14);
    }
    .btn-primary:hover{
      transform:translateY(-2px);
      box-shadow:0 18px 34px rgba(18,18,18,.18);
      background:#000;
    }

    .btn-secondary{
      background:transparent;
      color:var(--ink);
      border:1px solid var(--line);
    }
    .btn-secondary:hover{
      background:#fff;
      transform:translateY(-2px);
    }

    main{padding-bottom:4rem}

    .hero{
      padding:4.5rem 0 2.5rem;
    }

    .hero-grid{
      display:grid;
      gap:1.2rem;
      align-items:stretch;
    }

    .panel{
      background:rgba(255,253,248,.72);
      border:1px solid rgba(18,18,18,.08);
      border-radius:var(--radius);
      box-shadow:var(--shadow);
      backdrop-filter:blur(10px);
      overflow:hidden;
      position:relative;
    }

    .hero-copy{
      padding:1.4rem;
      min-height:460px;
      display:flex;
      flex-direction:column;
      justify-content:space-between;
      background:
        linear-gradient(180deg, rgba(255,255,255,.45), rgba(255,255,255,.15)),
        radial-gradient(circle at 0% 0%, rgba(139,94,52,.12), transparent 36%);
    }

    .eyebrow{
      display:inline-flex;
      width:max-content;
      align-items:center;
      gap:.5rem;
      font-size:.84rem;
      letter-spacing:.08em;
      text-transform:uppercase;
      color:var(--muted);
      border:1px solid var(--line);
      border-radius:999px;
      padding:.5rem .8rem;
      background:rgba(255,255,255,.5);
    }

    .eyebrow::before{
      content:"";
      width:8px;height:8px;border-radius:50%;
      background:var(--accent);
      box-shadow:0 0 0 5px rgba(139,94,52,.12);
    }

    .hero h1{
      font-size:clamp(3.2rem, 9vw, 7rem);
      max-width:10ch;
      margin:1rem 0 1.2rem;
    }

    .hero-lead{
      max-width:58ch;
      color:var(--muted);
      font-size:clamp(1rem, 2vw, 1.12rem);
    }

    .hero-actions{
      display:flex;
      flex-wrap:wrap;
      gap:.85rem;
      margin-top:1.5rem;
    }

    .hero-meta{
      display:grid;
      grid-template-columns:repeat(2, minmax(0,1fr));
      gap:.8rem;
      margin-top:2rem;
    }

    .meta-block{
      padding:1rem;
      border-radius:18px;
      background:rgba(255,255,255,.58);
      border:1px solid rgba(18,18,18,.08);
    }

    .meta-block small{
      display:block;
      color:var(--muted);
      margin-bottom:.35rem;
      text-transform:uppercase;
      letter-spacing:.08em;
      font-size:.74rem;
    }

    .meta-block strong{
      font-family:'Space Grotesk', sans-serif;
      font-size:1.05rem;
    }

    .hero-side{
      display:grid;
      gap:1.2rem;
    }

    .portrait{
      min-height:280px;
      padding:1.2rem;
      background:
        linear-gradient(160deg, rgba(45,79,108,.95), rgba(16,30,43,.94)),
        linear-gradient(45deg, rgba(255,255,255,.12), transparent);
      color:#f5f1ea;
      position:relative;
      isolation:isolate;
    }

    .portrait::before{
      content:"";
      position:absolute;
      inset:auto -10% -10% auto;
      width:220px;
      height:220px;
      border-radius:50%;
      background:radial-gradient(circle, rgba(255,255,255,.22), transparent 70%);
      z-index:-1;
    }

    .portrait-grid{
      display:grid;
      grid-template-columns:1.1fr .9fr;
      gap:1rem;
      align-items:end;
      height:100%;
    }

    .avatar-shape{
      aspect-ratio:4/5;
      border-radius:28px;
      background:
        linear-gradient(180deg, #f2dec6 0%, #c49b72 100%);
      position:relative;
      overflow:hidden;
      box-shadow:0 20px 45px rgba(0,0,0,.18);
    }

    .avatar-shape svg{
      position:absolute;
      inset:0;
      width:100%;
      height:100%;
    }

    .portrait-copy h2{
      font-size:clamp(1.8rem, 4vw, 3rem);
      margin-bottom:.7rem;
    }

    .portrait-copy p{
      color:rgba(245,241,234,.82);
      max-width:24ch;
    }

    .ribbon{
      display:inline-block;
      margin-top:1rem;
      font-size:.8rem;
      letter-spacing:.08em;
      text-transform:uppercase;
      border:1px solid rgba(255,255,255,.18);
      border-radius:999px;
      padding:.5rem .8rem;
      background:rgba(255,255,255,.08);
    }

    .quote-strip{
      padding:1.3rem;
      background:linear-gradient(135deg, #efe7da, #f8f4ed);
      min-height:160px;
      display:flex;
      flex-direction:column;
      justify-content:space-between;
    }

    .quote-strip p{
      font-family:'Space Grotesk', sans-serif;
      font-size:clamp(1.2rem, 2vw, 1.6rem);
      max-width:22ch;
    }

    .quote-strip span{
      color:var(--muted);
      font-size:.95rem;
    }

    section{
      padding:1.2rem 0;
    }

    .section-head{
      display:grid;
      gap:.6rem;
      margin:2.6rem 0 1rem;
    }

    .section-head h2{
      font-size:clamp(2rem, 5vw, 4rem);
    }

    .section-head p{
      max-width:60ch;
      color:var(--muted);
      font-size:1.02rem;
    }

    .split{
      display:grid;
      gap:1.2rem;
    }

    .about-panel{
      padding:1.5rem;
      min-height:100%;
    }

    .about-panel p + p{
      margin-top:1rem;
    }

    .timeline{
      padding:1.5rem;
      display:grid;
      gap:1rem;
      background:
        linear-gradient(180deg, rgba(255,255,255,.6), rgba(255,255,255,.24));
    }

    .timeline-item{
      display:grid;
      grid-template-columns:auto 1fr;
      gap:1rem;
      align-items:start;
      padding-bottom:1rem;
      border-bottom:1px solid rgba(18,18,18,.08);
    }

    .timeline-item:last-child{
      border-bottom:none;
      padding-bottom:0;
    }

    .dot{
      width:14px;height:14px;border-radius:50%;
      margin-top:.45rem;
      background:linear-gradient(135deg, var(--accent), #d5b08d);
      box-shadow:0 0 0 7px rgba(139,94,52,.12);
    }

    .timeline-item h3{
      font-size:1.25rem;
      margin-bottom:.35rem;
    }

    .timeline-item small{
      color:var(--muted);
      display:block;
      margin-bottom:.45rem;
      text-transform:uppercase;
      letter-spacing:.08em;
    }

    .focus-grid{
      display:grid;
      gap:1.2rem;
    }

    .focus-band{
      padding:1.5rem;
      min-height:220px;
      display:flex;
      flex-direction:column;
      justify-content:space-between;
    }

    .focus-band:nth-child(1){
      background:
        linear-gradient(135deg, rgba(139,94,52,.12), rgba(255,255,255,.45));
    }

    .focus-band:nth-child(2){
      background:
        linear-gradient(135deg, rgba(45,79,108,.12), rgba(255,255,255,.45));
    }

    .focus-band:nth-child(3){
      background:
        linear-gradient(135deg, rgba(18,18,18,.06), rgba(255,255,255,.45));
    }

    .focus-band h3{
      font-size:clamp(1.5rem, 3vw, 2.2rem);
      max-width:14ch;
      margin-bottom:.7rem;
    }

    .skill-cloud{
      display:flex;
      flex-wrap:wrap;
      gap:.7rem;
      margin-top:1rem;
    }

    .tag{
      padding:.7rem .95rem;
      border-radius:999px;
      border:1px solid rgba(18,18,18,.1);
      background:rgba(255,255,255,.7);
      font-weight:500;
      transition:transform .25s ease, background .25s ease, box-shadow .25s ease;
    }

    .tag:hover{
      transform:translateY(-3px);
      background:#fff;
      box-shadow:0 12px 24px rgba(18,18,18,.08);
    }

    .cert-wrap{
      display:grid;
      gap:1.2rem;
    }

    .cert{
      padding:1.4rem;
      display:grid;
      gap:1rem;
      align-items:start;
    }

    .cert-top{
      display:flex;
      justify-content:space-between;
      gap:1rem;
      align-items:flex-start;
    }

    .cert h3{
      font-size:1.35rem;
      max-width:20ch;
    }

    .pill{
      white-space:nowrap;
      font-size:.8rem;
      text-transform:uppercase;
      letter-spacing:.08em;
      color:var(--muted);
      border:1px solid rgba(18,18,18,.1);
      border-radius:999px;
      padding:.45rem .7rem;
      background:rgba(255,255,255,.72);
    }

    .cert p{color:var(--muted)}

    .cta{
      margin-top:2.4rem;
    }

    .cta-box{
      padding:1.6rem;
      background:
        linear-gradient(135deg, rgba(18,18,18,.96), rgba(45,79,108,.92));
      color:#f4efe7;
      overflow:hidden;
      position:relative;
    }

    .cta-box::before{
      content:"";
      position:absolute;
      width:360px;height:360px;
      right:-120px; top:-120px;
      border-radius:50%;
      background:radial-gradient(circle, rgba(255,255,255,.12), transparent 68%);
    }

    .cta-inner{
      display:grid;
      gap:1rem;
      position:relative;
      z-index:1;
    }

    .cta h2{
      font-size:clamp(2rem, 5vw, 4.4rem);
      max-width:10ch;
    }

    .cta p{
      max-width:52ch;
      color:rgba(244,239,231,.78);
    }

    .cta-actions{
      display:flex;
      flex-wrap:wrap;
      gap:.8rem;
      margin-top:.4rem;
    }

    .btn-light{
      background:#f4efe7;
      color:#111;
    }

    .btn-light:hover{
      transform:translateY(-2px);
      box-shadow:0 14px 28px rgba(0,0,0,.18);
    }

    .btn-ghost{
      background:transparent;
      color:#f4efe7;
      border:1px solid rgba(244,239,231,.18);
    }

    .btn-ghost:hover{
      background:rgba(255,255,255,.08);
      transform:translateY(-2px);
    }

    footer{
      padding:2rem 0 3rem;
      color:var(--muted);
    }

    .footer-line{
      display:flex;
      flex-direction:column;
      gap:.8rem;
      padding-top:1.2rem;
      border-top:1px solid rgba(18,18,18,.08);
    }

    .footer-line strong{
      color:var(--ink);
      font-family:'Space Grotesk', sans-serif;
    }

    @media (min-width: 760px){
      .nav-links{display:flex}
      .hero-grid{
        grid-template-columns:1.25fr .85fr;
      }
      .split{
        grid-template-columns:1fr 1fr;
      }
      .focus-grid{
        grid-template-columns:repeat(3, 1fr);
      }
      .cert-wrap{
        grid-template-columns:repeat(3, 1fr);
      }
      .cta-inner{
        grid-template-columns:1.2fr .8fr;
        align-items:end;
      }
      .footer-line{
        flex-direction:row;
        justify-content:space-between;
        align-items:center;
      }
    }

    @media (max-width: 640px){
      .hero h1{max-width:8ch}
      .portrait-grid{
        grid-template-columns:1fr;
      }
      .hero-meta{
        grid-template-columns:1fr;
      }
      .nav-cta .btn-secondary{
        display:none;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <a href="#top" class="brand" aria-label="Homepage">
        <span class="brand-mark" aria-hidden="true"></span>
        <span>Shubh Walia</span>
      </a>

      <nav class="nav-links" aria-label="Primary navigation">
        <a href="#about">About</a>
        <a href="#journey">Journey</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#certifications">Certifications</a>
        <a href="#contact">Contact</a>
      </nav>

      <div class="nav-cta">
        <a class="btn btn-secondary" href="#about">Explore</a>
        <a class="btn btn-primary" href="#contact">Connect</a>
      </div>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="wrap hero-grid">
        <article class="panel hero-copy">
          <div class="stagger">
            <span class="eyebrow">Student • Future Public Safety Professional</span>
            <h1>Building a path through leadership, service, and discipline.</h1>
            <p class="hero-lead">
              I’m Shubh Walia, a student in Pleasant Hill, California, developing a strong foundation in public safety, justice studies, teamwork, and real-world responsibility. This page is designed as a polished showcase for LinkedIn and future opportunities.
            </p>
            <div class="hero-actions">
              <a class="btn btn-primary" href="#contact">Let’s Connect</a>
              <a class="btn btn-secondary" href="#journey">View My Journey</a>
            </div>
          </div>

          <div class="hero-meta reveal">
            <div class="meta-block">
              <small>Current Focus</small>
              <strong>Education, Certifications, Career Readiness</strong>
            </div>
            <div class="meta-block">
              <small>Location</small>
              <strong>Pleasant Hill, California, United States</strong>
            </div>
            <div class="meta-block">
              <small>Academic Background</small>
              <strong>College Park High School + Diablo Valley College coursework</strong>
            </div>
            <div class="meta-block">
              <small>Career Direction</small>
              <strong>Public Safety, Leadership, Community Impact</strong>
            </div>
          </div>
        </article>

        <aside class="hero-side">
          <div class="panel portrait reveal">
            <div class="portrait-grid">
              <div class="avatar-shape" aria-hidden="true">
                <svg viewBox="0 0 400 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Abstract portrait illustration">
                  <rect width="400" height="500" fill="transparent"/>
                  <circle cx="210" cy="150" r="92" fill="#2f2a26"/>
                  <rect x="120" y="238" width="180" height="180" rx="80" fill="#2f2a26"/>
                  <path d="M105 470 C125 380, 280 365, 320 470" fill="#3d6b8f"/>
                  <path d="M128 122 C140 72, 270 72, 288 145 C250 100, 190 95, 128 122" fill="#1f1b18"/>
                </svg>
              </div>
              <div class="portrait-copy">
                <span class="ribbon">LinkedIn-ready personal site</span>
                <h2>Shubh</h2>
                <p>
                  A clean professional identity built around growth, credibility, and future ambition.
                </p>
              </div>
            </div>
          </div>

          <div class="panel quote-strip reveal">
            <p>“Strong profiles don’t just list achievements — they show direction.”</p>
            <span>This website can support your LinkedIn, college, and internship presence.</span>
          </div>
        </aside>
      </div>
    </section>

    <section id="about">
      <div class="wrap">
        <div class="section-head reveal">
          <h2>About Me</h2>
          <p>
            If you want a website to showcase on LinkedIn, the best idea is a personal professional profile site like this one: focused, clean, and easy for recruiters, colleges, mentors, or connections to understand in seconds.
          </p>
        </div>

        <div class="split">
          <article class="panel about-panel reveal">
            <p>
              I am a student with a growing interest in public safety, leadership, and structured career development. My background includes coursework, certifications, and extracurricular involvement that reflect responsibility, discipline, and a willingness to learn through action.
            </p>
            <p>
              Rather than trying to make a flashy website, a strong LinkedIn showcase site should do three things well: introduce who you are, prove what you’ve done, and show where you’re headed next. That is exactly the kind of site professionals respond to.
            </p>
            <p>
              This format works especially well for students because it turns limited experience into a compelling story of momentum.
            </p>
          </article>

          <article class="panel timeline reveal" id="journey">
            <div class="timeline-item">
              <span class="dot" aria-hidden="true"></span>
              <div>
                <small>Education</small>
                <h3>College Park High School</h3>
                <p>High School Diploma track with continued academic growth and future-oriented planning.</p>
              </div>
            </div>
            <div class="timeline-item">
              <span class="dot" aria-hidden="true"></span>
              <div>
                <small>Academic Exposure</small>
                <h3>Justice & Diversity Coursework</h3>
                <p>Relevant classes connected to administration of justice and cultural diversity help build early domain understanding.</p>
              </div>
            </div>
            <div class="timeline-item">
              <span class="dot" aria-hidden="true"></span>
              <div>
                <small>Professional Readiness</small>
                <h3>Certifications & Training</h3>
                <p>CPR, AED, first aid, and academy experience strengthen credibility and preparedness.</p>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="skills">
      <div class="wrap">
        <div class="section-head reveal">
          <h2>What This Website Should Highlight</h2>
          <p>
            For LinkedIn, your site should not try to be everything. It should act like a sharper, more memorable version of your profile.
          </p>
        </div>

        <div class="focus-grid">
          <article class="panel focus-band reveal">
            <div>
              <h3>Clear identity and career direction</h3>
              <p>State who you are, what you’re studying, and what kind of opportunities you want next.</p>
            </div>
            <div class="skill-cloud">
              <span class="tag">Student</span>
              <span class="tag">Leadership</span>
              <span class="tag">Service</span>
            </div>
          </article>

          <article class="panel focus-band reveal">
            <div>
              <h3>Proof through skills and involvement</h3>
              <p>Use skills, organizations, coursework, and training to show substance even before full-time work experience.</p>
            </div>
            <div class="skill-cloud">
              <span class="tag">Public Safety</span>
              <span class="tag">Justice Studies</span>
              <span class="tag">Teamwork</span>
            </div>
          </article>

          <article class="panel focus-band reveal">
            <div>
              <h3>Professional trust signals</h3>
              <p>Show certifications, language ability, discipline, and goals that make people more confident in reaching out.</p>
            </div>
            <div class="skill-cloud">
              <span class="tag">CPR / AED</span>
              <span class="tag">English</span>
              <span class="tag">Hindi</span>
            </div>
          </article>
        </div>

        <div class="section-head reveal" style="margin-top:2.6rem;">
          <h2>Core Skills</h2>
          <p>These can be positioned visually to make your strengths easier to scan than on LinkedIn alone.</p>
        </div>

        <article class="panel about-panel reveal">
          <div class="skill-cloud">
            <span class="tag">Leadership</span>
            <span class="tag">Police Officers</span>
            <span class="tag">Crime Scene Investigations</span>
            <span class="tag">Public Safety Career Academy</span>
            <span class="tag">Emergency Readiness</span>
            <span class="tag">Communication</span>
            <span class="tag">Responsibility</span>
            <span class="tag">Team Collaboration</span>
            <span class="tag">Community Awareness</span>
            <span class="tag">Professional Growth</span>
          </div>
        </article>
      </div>
    </section>

    <section id="projects">
      <div class="wrap">
        <div class="section-head reveal">
          <h2>Projects</h2>
          <p>Here are some of the projects I have worked on to develop my skills and experience.</p>
        </div>
        <div class="cert-wrap">
          <article class="panel cert reveal">
            <div class="cert-top">
              <h3>Community Safety Initiative</h3>
              <span class="pill">Leadership Project</span>
            </div>
            <p>
              Led a community safety awareness campaign involving local residents and law enforcement to improve neighborhood security.
            </p>
          </article>
          <article class="panel cert reveal">
            <div class="cert-top">
              <h3>Emergency Response Training Module</h3>
              <span class="pill">Training Development</span>
            </div>
            <p>
              Developed a training module for emergency response preparedness, focusing on CPR and first aid skills.
            </p>
          </article>
        </div>
      </div>
    </section>

    <section id="certifications">
      <div class="wrap">
        <div class="section-head reveal">
          <h2>Certifications & Credibility</h2>
          <p>
            Certifications are one of the strongest things to feature on a student website because they instantly show initiative and practical readiness.
          </p>
        </div>

        <div class="cert-wrap">
          <article class="panel cert reveal">
            <div class="cert-top">
              <h3>Adult and Pediatric First Aid / CPR / AED</h3>
              <span class="pill">American Red Cross</span>
            </div>
            <p>
              A highly practical and respected certification that communicates responsibility, preparedness, and the ability to act under pressure.
            </p>
          </article>

          <article class="panel cert reveal">
            <div class="cert-top">
              <h3>Sheriff Teen Academy</h3>
              <span class="pill">Leadership</span>
            </div>
            <p>
              Strong evidence of hands-on exposure to discipline, structure, and law-enforcement-adjacent learning experiences.
            </p>
          </article>

          <article class="panel cert reveal">
            <div class="cert-top">
              <h3>Justice-Related Coursework</h3>
              <span class="pill">Academic Track</span>
            </div>
            <p>
              Courses in administration of justice and cultural diversity help connect academic effort with a clear professional direction.
            </p>
          </article>
        </div>
      </div>
    </section>

    <section class="cta" id="contact">
      <div class="wrap">
        <article class="panel cta-box reveal">
          <div class="cta-inner">
            <div>
              <h2>What could you do for LinkedIn?</h2>
            </div>
            <div>
              <p>
                Build a personal website that acts as your professional introduction. Include a short bio, education, certifications, key skills, goals, and a contact section. Then place the website link on your LinkedIn profile so people can learn more about you instantly.
              </p>
              <div class="cta-actions">
                <a class="btn btn-light" href="https://www.linkedin.com/" target="_blank" rel="noopener">Add to LinkedIn</a>
                <a class="btn btn-ghost" href="mailto:your@email.com">Contact Me</a>
              </div>
            </div>
          </div>
        </article>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap footer-line">
      <!-- Footer content intentionally left blank -->
    </div>
  </footer>

  <script>
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.15 });

    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
  </script>
</body>
</html>
