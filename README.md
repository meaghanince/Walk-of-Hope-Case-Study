# Ovarian Cancer Canada Walk of Hope
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Ovarian Cancer Canada — Walk of Hope 2025 (Case Study)</title>
  <meta name="description" content="Case study: Ovarian Cancer Canada Walk of Hope 2025 — repositioning hope to action. Portfolio page by Meaghan." />
  <style>
    /* ----- Base ----- */
    :root{
      --bg:#0f1724; /* deep navy */
      --card:#0b1220;
      --muted:#9aa4b2;
      --accent:#6ee7b7; /* fresh green */
      --accent-2:#60a5fa; /* blue */
      --white:#ffffff;
      --glass: rgba(255,255,255,0.04);
      --container:1200px;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;background:linear-gradient(180deg,#08101a 0%, #071423 100%);color:var(--white);-webkit-font-smoothing:antialiased}
    a{color:inherit}
    .container{max-width:var(--container);margin:0 auto;padding:40px 24px}

    /* ----- Header / Hero ----- */
    header{padding:28px 0; display:flex;align-items:center;justify-content:space-between}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;border-radius:10px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:flex;align-items:center;justify-content:center;font-weight:700;color:#062022}
    .site-title{font-size:18px;font-weight:700;line-height:1}
    .site-sub{font-size:13px;color:var(--muted)}
    nav a{margin-left:18px;font-weight:600;color:var(--muted);text-decoration:none}

    .hero{display:grid;grid-template-columns:1fr 420px;gap:32px;align-items:center;margin-top:20px}
    .hero-card{background:linear-gradient(180deg,rgba(255,255,255,0.03),transparent);padding:36px;border-radius:16px;box-shadow:0 6px 20px rgba(2,6,23,0.6)}
    .kicker{display:inline-block;padding:6px 10px;border-radius:999px;background:var(--glass);color:var(--accent);font-weight:700;font-size:13px}
    h1{margin:12px 0 8px;font-size:30px;line-height:1.05}
    p.lead{color:var(--muted);margin:0 0 18px}

    .stats{display:flex;gap:12px;flex-wrap:wrap}
    .stat{background:rgba(255,255,255,0.02);padding:10px 12px;border-radius:10px;font-weight:700;font-size:14px;color:var(--white)}
    .hero-cta{margin-top:16px;display:flex;gap:12px}
    .btn{padding:10px 14px;border-radius:10px;border:0;font-weight:700;cursor:pointer}
    .btn-primary{background:linear-gradient(90deg,var(--accent),var(--accent-2));color:#052023}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--white)}

    /* right column */
    .hero-media{border-radius:12px;overflow:hidden;min-height:280px;background:url('https://images.unsplash.com/photo-1514846326717-4c22bcd90a6b?q=80&w=1400&auto=format&fit=crop&ixlib=rb-4.0.3&s=') center/cover no-repeat;border:1px solid rgba(255,255,255,0.04)}
    .hero-media .overlay{background:linear-gradient(180deg,transparent,rgba(2,6,23,0.6));height:100%;display:flex;align-items:flex-end;padding:18px}

    /* ----- Sections ----- */
    section{margin-top:28px}
    .grid{display:grid;gap:20px}
    .two-col{grid-template-columns:1fr 420px}
    .three-col{grid-template-columns:repeat(3,1fr)}

    .card{background:var(--card);padding:22px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)}
    h2{margin:0 0 12px;font-size:20px}
    .muted{color:var(--muted)}

    /* role & timeline */
    .role-grid{display:flex;gap:12px;align-items:center}
    .chip{background:rgba(255,255,255,0.02);padding:8px 10px;border-radius:999px;color:var(--muted);font-weight:700}

    /* stat blocks */
    .stat-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .stat-block{padding:18px;border-radius:10px;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);text-align:center}
    .stat-num{font-size:22px;font-weight:800;color:var(--accent)}
    .stat-label{font-size:13px;color:var(--muted);margin-top:6px}

    /* results table */
    .table{width:100%;border-collapse:collapse;margin-top:12px}
    .table th,.table td{padding:10px 12px;border-bottom:1px dashed rgba(255,255,255,0.03);text-align:left}
    .table th{color:var(--muted);font-size:13px}

    /* highlights cards */
    .highlights{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-top:12px}
    .highlight{padding:16px;border-radius:10px;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent)}

    /* callouts */
    .callout{display:flex;gap:14px;align-items:flex-start;background:linear-gradient(90deg,rgba(255,255,255,0.02),transparent);padding:18px;border-radius:12px}
    .callout svg{flex:0 0 44px}

    /* quote */
    .quote{padding:18px;border-radius:10px;background:linear-gradient(180deg,rgba(96,165,250,0.06),transparent);border:1px solid rgba(96,165,250,0.08);font-weight:600}

    /* responsive */
    @media (max-width:980px){
      .hero{grid-template-columns:1fr;}
      .two-col{grid-template-columns:1fr}
      .stat-grid{grid-template-columns:repeat(2,1fr)}
      .highlights{grid-template-columns:repeat(2,1fr)}
    }
    @media (max-width:620px){
      .container{padding:18px}
      header{flex-direction:column;align-items:flex-start}
      .stat-grid{grid-template-columns:1fr}
      .highlights{grid-template-columns:1fr}
    }

    /* Accessible focus visuals */
    .btn:focus{outline:3px solid rgba(110,231,183,0.15);outline-offset:3px}
    a:focus{outline:2px dashed rgba(255,255,255,0.06)}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo" aria-hidden="true">WH</div>
        <div>
          <div class="site-title">Walk of Hope — 2025 Case Study</div>
          <div class="site-sub">Ovarian Cancer Canada • Campaign strategy & execution</div>
        </div>
      </div>
      <nav aria-label="primary navigation">
        <a href="#overview">Overview</a>
        <a href="#results">Results</a>
        <a href="#learnings">Learnings</a>
      </nav>
    </header>

    <!-- HERO -->
    <div class="hero">
      <div class="hero-card">
        <span class="kicker">Case Study</span>
        <h1>Ovarian Cancer Canada Walk of Hope 2025 — Turning Hope into Action</h1>
        <p class="lead">Reframed a national campaign to balance emotional resonance with evidence-based action — increasing engagement, storytelling performance, and community-led incentives.</p>

        <div class="stats" role="list">
          <div class="stat" role="listitem">+62% media impressions</div>
          <div class="stat" role="listitem">68% recruitment retention</div>
          <div class="stat" role="listitem">29% incentive-driven fundraising</div>
          <div class="stat" role="listitem">3% YoY participant growth</div>
        </div>

        <div class="hero-cta">
          <button class="btn btn-primary">View Campaign Assets</button>
          <button class="btn btn-ghost">Next Case Study</button>
        </div>
      </div>

      <aside class="hero-media" aria-hidden="false">
        <div class="overlay">
          <div style="color:var(--white);font-weight:700">Walk Weekend — Sept 27, 2025</div>
        </div>
      </aside>
    </div>

    <!-- OVERVIEW + ROLE -->
    <section id="overview" class="grid two-col">
      <div class="card">
        <h2>Project overview</h2>
        <p class="muted">The Walk of Hope is the nation’s largest community event for people affected by ovarian cancer. In 2025, we rebalanced the campaign to align with Ovarian Cancer Canada’s emphasis on action and research, while retaining the community’s emotional connection to hope.</p>

        <h3 style="margin-top:18px">Strategic objectives</h3>
        <ul class="muted">
          <li>Reframe the brand narrative to pair hope with action</li>
          <li>Launch earlier (March) to build momentum</li>
          <li>Improve participant experience and reduce friction</li>
          <li>Increase activation and fundraising via incentives and storytelling</li>
        </ul>

        <h3 style="margin-top:14px">My role</h3>
        <div class="role-grid" style="margin-top:8px">
          <div class="chip">Strategy</div>
          <div class="chip">Messaging</div>
          <div class="chip">Experience Design</div>
          <div class="chip">Incentives</div>
        </div>
      </div>

      <div class="card" aria-hidden="false">
        <h2>Team & timeline</h2>
        <p class="muted">Cross-functional national team: MarComms, regional staff, volunteers, digital vendors, media & PR. Timeline: Jan–Sept 2025 (March public launch).</p>

        <div style="margin-top:12px">
          <h3 style="margin:0 0 6px">Key initiatives</h3>
          <ul class="muted">
            <li>New narrative framework: actionable hope</li>
            <li>Website architecture & UX overhaul</li>
            <li>Community-designed t-shirt recognition</li>
            <li>Register + Fundraise CTA</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- CHALLENGE & APPROACH -->
    <section class="grid two-col" style="margin-top:18px">
      <div class="card">
        <h2>The challenge</h2>
        <p class="muted">The Walk’s “hope” positioning needed to be preserved for the community while being reframed to emphasize measurable action, research progress, and participant activation.</p>

        <div class="callout" style="margin-top:12px">
          <svg width="44" height="44" viewBox="0 0 24 24" fill="none" aria-hidden="true"><circle cx="12" cy="12" r="10" stroke="#60A5FA" stroke-width="1.5"/><path d="M8 12l2 2 4-4" stroke="#60A5FA" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
          <div>
            <div style="font-weight:700">Core question</div>
            <div class="muted">How do we keep hope at the heart of the Walk while motivating participants to fundraise and act?</div>
          </div>
        </div>

        <h3 style="margin-top:12px">Design constraints</h3>
        <ul class="muted">
          <li>Align with OCC brand and research-focused messaging</li>
          <li>Deliver a mobile-friendly UX (51% mobile users)</li>
          <li>Work within a limited paid media budget ($5,000)</li>
        </ul>
      </div>

      <div class="card">
        <h2>Strategic approach</h2>
        <p class="muted">We built a three-part narrative and integrated it across channels, incentives, and the participant journey.</p>

        <ol class="muted">
          <li><strong>Hope → Action → Progress:</strong> A narrative thread for all content.</li>
          <li><strong>Launch earlier:</strong> Extend campaign runway and internal planning.</li>
          <li><strong>Incentives & storytelling:</strong> Community-designed recognition and personal stories tied to research.</li>
        </ol>

        <div class="quote" style="margin-top:12px">“Hope inspires action. Action drives progress. Progress fuels hope.”</div>
      </div>
    </section>

    <!-- HIGHLIGHTS & WINS -->
    <section>
      <h2>Highlights & wins</h2>
      <div class="highlights">
        <div class="highlight">
          <strong>Actionable messaging</strong>
          <p class="muted" style="margin-top:8px">Messaging that ties hope to research and action resonated across channels.</p>
        </div>
        <div class="highlight">
          <strong>Community t-shirt</strong>
          <p class="muted" style="margin-top:8px">29% of respondents said the shirt motivated fundraising (vs 16% in 2024).</p>
        </div>
        <div class="highlight">
          <strong>Stronger storytelling</strong>
          <p class="muted" style="margin-top:8px">Personal stories that connect to research progress delivered the best engagement.</p>
        </div>
        <div class="highlight">
          <strong>Early launch payoff</strong>
          <p class="muted" style="margin-top:8px">March launch improved internal readiness and built momentum ahead of Walk Weekend.</p>
        </div>
      </div>
    </section>

    <!-- RESULTS -->
    <section id="results">
      <h2>Results</h2>
      <div class="stat-grid" style="margin-top:12px">
        <div class="stat-block">
          <div class="stat-num">3,694</div>
          <div class="stat-label">Participants registered (+3% YoY)</div>
        </div>
        <div class="stat-block">
          <div class="stat-num">29.7M</div>
          <div class="stat-label">Media impressions (+62% YoY)</div>
        </div>
        <div class="stat-block">
          <div class="stat-num">204</div>
          <div class="stat-label">Media stories (+74% YoY)</div>
        </div>
      </div>

      <div class="card" style="margin-top:14px">
        <h3>Performance summary</h3>
        <table class="table" role="table">
          <thead>
            <tr><th>Goal</th><th>2025 Result</th><th>Notes</th></tr>
          </thead>
          <tbody>
            <tr><td>Recruitment</td><td>68% (target 60%)</td><td>Exceeded target</td></tr>
            <tr><td>Retention</td><td>42% (target 40%)</td><td>Exceeded target</td></tr>
            <tr><td>Activation</td><td>58% (target 60%)</td><td>Near target; 57% in 2024</td></tr>
            <tr><td>Fundraising</td><td>On track for $1.5M by Apr 1, 2026</td><td>Strong trajectory</td></tr>
            <tr><td>Sponsor revenue</td><td>~15% YoY</td><td>Below goal due to expected sponsor loss</td></tr>
          </tbody>
        </table>
      </div>

      <div class="card" style="margin-top:12px">
        <h3>Channel & incentive performance</h3>
        <p class="muted">T-shirt incentive drove significant interest: social reach and email click rates spiked during the design reveal. Contesting performed well as paid ads and in targeted emails to registered fundraisers.</p>

        <ul class="muted" style="margin-top:10px">
          <li>29% of post-walk respondents identified the tech t-shirt as a primary motivator (2025)</li>
          <li>Facebook reach increased 149% during the shirt promo period; link clicks +49%</li>
          <li>Nintendo paid ad ($210) delivered 47,360 reach and 612 clicks ($0.34/click)</li>
        </ul>
      </div>
    </section>

    <!-- OPPORTUNITIES -->
    <section>
      <h2>Opportunities for growth</h2>
      <div class="card">
        <h3>Incentives</h3>
        <p class="muted">Start artist process earlier, build a content plan around the shirt, and expand community artist selection options.</p>
        <h3 style="margin-top:12px">Digital experience</h3>
        <p class="muted">Implement GA4, improve mobile checkout, explore FundraiseUp for peer-to-peer, and add tax receipt notifications to thank-you emails.</p>
        <h3 style="margin-top:12px">Narrative & segmentation</h3>
        <p class="muted">Segment $0 vs >$0 participants earlier; tailor autoresponders for late registrants; frontload fundraising-focused ads.</p>
      </div>
    </section>

    <!-- LEARNINGS -->
    <section id="learnings">
      <h2>Key learnings</h2>
      <div class="card">
        <ul class="muted">
          <li>Actionable hope—linking emotion to evidence—drives participation.</li>
          <li>Community-rooted recognition outperforms transactional swag.</li>
          <li>Stories must connect to research impact to sustain engagement.</li>
          <li>Longer campaign runway and simplified processes increase activation.</li>
        </ul>

        <h3 style="margin-top:12px">2026 focus</h3>
        <ol class="muted">
          <li>Mobile-first experience and analytics</li>
          <li>SMS pilot and on-site QR donations</li>
          <li>Richer artist storytelling and earlier rollout</li>
          <li>Migration off legacy systems for improved efficiency</li>
        </ol>
      </div>
    </section>

    <!-- CTA -->
    <section style="margin-top:22px">
      <div class="card" style="display:flex;align-items:center;justify-content:space-between;gap:20px;flex-wrap:wrap">
        <div>
          <h2 style="margin:0 0 6px">Let’s create campaigns that inspire action</h2>
          <p class="muted" style="margin:0">I build campaign narratives, incentives, and experiences that turn community emotion into measurable impact.</p>
        </div>
        <div style="display:flex;gap:12px">
          <a class="btn btn-primary" href="#contact">Work with me</a>
          <a class="btn btn-ghost" href="#portfolio">View next case study</a>
        </div>
      </div>
    </section>

    <footer style="margin-top:26px;padding:18px 0;border-top:1px solid rgba(255,255,255,0.02);color:var(--muted);font-size:13px">
      <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px">
        <div>Created by Meaghan — Campaign strategy & content</div>
        <div>© Ovarian Cancer Canada — Walk of Hope 2025</div>
      </div>
    </footer>
  </div>
</body>
</html>
