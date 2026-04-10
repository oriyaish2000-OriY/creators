<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Creator Program — Share-Pen</title>
  <meta name="description" content="Earn from your writing. The Share-Pen Creator Program lets you monetize your craft with tips, subscriptions, and brand partnerships.">
  <link rel="stylesheet" href="css/style.css">
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>✒️</text></svg>">
  <style>
    .page-hero { padding: 140px 0 80px; position: relative; overflow: hidden; background: var(--bg-main); }

    /* EARNINGS DASHBOARD MOCKUP */
    .dashboard-mockup {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-xl);
      overflow: hidden;
      box-shadow: var(--shadow-card), var(--shadow-glow);
    }

    .dashboard-topbar {
      background: rgba(108,99,255,0.1);
      border-bottom: 1px solid var(--border);
      padding: 16px 24px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .mock-dot { width: 12px; height: 12px; border-radius: 50%; }

    .dashboard-body { padding: 24px; }

    .earnings-big {
      font-family: var(--font-mono);
      font-size: 56px;
      font-weight: 700;
      background: linear-gradient(135deg, var(--teal), var(--ink-light));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      line-height: 1;
    }

    .mini-chart {
      display: flex;
      align-items: flex-end;
      gap: 6px;
      height: 80px;
      margin-top: 16px;
    }

    .mini-bar {
      flex: 1;
      border-radius: 4px 4px 0 0;
      background: linear-gradient(180deg, var(--ink), rgba(108,99,255,0.3));
      transition: opacity 0.2s;
    }

    .mini-bar:hover { opacity: 0.8; }

    /* TIER CARDS */
    .tier-card {
      padding: 32px;
      position: relative;
      overflow: hidden;
    }

    .tier-icon {
      font-size: 48px;
      margin-bottom: 16px;
      display: block;
    }

    .tier-name { font-size: 24px; font-weight: 700; margin-bottom: 4px; }
    .tier-subtitle { color: var(--ink-light); font-family: var(--font-mono); font-size: 13px; margin-bottom: 16px; }
    .tier-desc { color: var(--text-secondary); font-size: 14px; line-height: 1.7; margin-bottom: 20px; }

    .tier-perks { display: flex; flex-direction: column; gap: 8px; }
    .tier-perk {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 14px;
      color: var(--text-secondary);
    }
    .tier-perk .check { color: var(--teal); font-weight: 700; font-size: 16px; }

    /* CREATOR PROFILE CARD */
    .creator-profile {
      padding: 32px;
    }

    .creator-header {
      display: flex;
      align-items: flex-start;
      gap: 20px;
      margin-bottom: 24px;
    }

    .creator-stats-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      text-align: center;
      padding: 16px;
      background: rgba(255,255,255,0.02);
      border-radius: var(--radius-md);
      border: 1px solid var(--border);
    }

    .cs-num { font-family: var(--font-mono); font-size: 22px; font-weight: 700; color: var(--text-primary); }
    .cs-lbl { font-size: 11px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1px; margin-top: 2px; }

    /* MONETIZATION METHODS */
    .mono-card {
      padding: 28px;
      display: flex;
      gap: 20px;
      align-items: flex-start;
    }

    .mono-icon {
      width: 52px; height: 52px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      flex-shrink: 0;
    }

    .mono-card h3 { font-size: 18px; font-weight: 700; margin-bottom: 6px; }
    .mono-card p  { font-size: 14px; color: var(--text-secondary); line-height: 1.6; }

    /* BRAND DEAL */
    .brand-deal {
      background: linear-gradient(135deg, rgba(255,209,102,0.1), rgba(255,107,107,0.05));
      border: 1px solid rgba(255,209,102,0.25);
      border-radius: var(--radius-xl);
      padding: 48px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
      align-items: center;
      margin-bottom: 80px;
    }

    @media (max-width: 768px) { .brand-deal { grid-template-columns: 1fr; } }

    .brand-deal h2 { font-size: 36px; font-weight: 700; margin-bottom: 16px; }
    .brand-deal p  { color: var(--text-secondary); font-size: 16px; line-height: 1.7; margin-bottom: 24px; }

    .brand-logos {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .brand-logo-item {
      background: rgba(255,255,255,0.03);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 20px 12px;
      text-align: center;
      font-size: 13px;
      color: var(--text-muted);
      font-weight: 600;
    }

    .brand-logo-item .logo { font-size: 28px; display: block; margin-bottom: 8px; }
  </style>
</head>
<body>

<nav>
  <div class="nav-inner">
    <a href="index.html" class="nav-logo"><div class="logo-icon">✒️</div><span>Share<em>-Pen</em></span></a>
    <div class="nav-links">
      <a href="index.html">Home</a>
      <a href="challenges.html">Challenges</a>
      <a href="creators.html" class="active">Creators</a>
      <a href="programs.html">Programs</a>
      <a href="leaderboard.html">Leaderboard</a>
    </div>
    <div class="nav-cta">
      <button class="btn btn-outline btn-sm" data-action="signup">Sign In</button>
      <button class="btn btn-primary btn-sm" data-action="signup">Start Writing →</button>
    </div>
    <button class="hamburger"><span></span><span></span><span></span></button>
  </div>
</nav>

<!-- HERO -->
<section class="page-hero">
  <div class="hero-bg"><div class="hero-grid"></div><div class="hero-orb orb-1"></div><div class="hero-orb orb-2"></div></div>
  <div class="container" style="position:relative;z-index:2;">
    <div style="display:inline-flex;align-items:center;gap:10px;background:rgba(255,209,102,0.1);border:1px solid rgba(255,209,102,0.3);border-radius:30px;padding:8px 18px;font-size:13px;font-family:var(--font-mono);color:var(--gold);margin-bottom:24px;">
      💰 Creators earn avg. $2,400/month on Share-Pen
    </div>
    <h1 class="heading-xl" style="margin-bottom:20px;">
      Your Words.<br>Your <span class="text-gradient-gold">Income.</span>
    </h1>
    <p style="font-size:19px;color:var(--text-secondary);max-width:600px;line-height:1.7;margin-bottom:40px;">
      Turn your writing into a career. The Share-Pen Creator Program gives you every tool to build an audience, earn from your craft, and partner with brands that believe in your voice.
    </p>
    <div style="display:flex;gap:14px;flex-wrap:wrap;">
      <button class="btn btn-teal btn-lg" data-action="signup">💰 Become a Creator</button>
      <button class="btn btn-outline btn-lg">See Creator Stories →</button>
    </div>
  </div>
</section>

<div class="container" style="padding-top:80px;padding-bottom:100px;">

  <!-- EARNINGS DASHBOARD MOCKUP + STATS -->
  <div class="grid-2" style="margin-bottom:80px;gap:48px;align-items:center;">
    <div class="fade-in">
      <span class="eyebrow" style="font-family:var(--font-mono);font-size:12px;font-weight:600;text-transform:uppercase;letter-spacing:2px;color:var(--ink-light);">// creator dashboard</span>
      <h2 class="heading-lg" style="margin:16px 0;">See Your Writing Pay <span class="text-gradient">in Real Time</span></h2>
      <p style="color:var(--text-secondary);font-size:16px;line-height:1.7;margin-bottom:28px;">Every reader, every tip, every subscriber — tracked live. Know exactly how your writing performs and what earns you the most.</p>
      <div style="display:flex;flex-direction:column;gap:14px;">
        <div style="display:flex;align-items:center;gap:12px;font-size:15px;"><span style="color:var(--teal);font-size:18px;">✓</span> Real-time earnings dashboard</div>
        <div style="display:flex;align-items:center;gap:12px;font-size:15px;"><span style="color:var(--teal);font-size:18px;">✓</span> Reader analytics per piece</div>
        <div style="display:flex;align-items:center;gap:12px;font-size:15px;"><span style="color:var(--teal);font-size:18px;">✓</span> Subscriber growth tracking</div>
        <div style="display:flex;align-items:center;gap:12px;font-size:15px;"><span style="color:var(--teal);font-size:18px;">✓</span> Monthly payout via Stripe</div>
      </div>
    </div>

    <div class="dashboard-mockup fade-in animate-float">
      <div class="dashboard-topbar">
        <div class="mock-dot" style="background:#ff5f57;"></div>
        <div class="mock-dot" style="background:#ffbd2e;"></div>
        <div class="mock-dot" style="background:#28c840;"></div>
        <span style="margin-left:12px;font-family:var(--font-mono);font-size:12px;color:var(--text-muted);">creator.share-pen.com/@amara</span>
      </div>
      <div class="dashboard-body">
        <div style="font-size:12px;font-family:var(--font-mono);color:var(--text-muted);margin-bottom:4px;">JANUARY EARNINGS</div>
        <div class="earnings-big">$1,840</div>
        <div style="display:flex;gap:16px;margin-top:12px;">
          <div style="font-size:13px;color:var(--teal);">▲ +34% vs last month</div>
        </div>

        <div class="mini-chart" style="margin-top:24px;">
          <div class="mini-bar" style="height:30%;"></div>
          <div class="mini-bar" style="height:45%;"></div>
          <div class="mini-bar" style="height:38%;"></div>
          <div class="mini-bar" style="height:60%;"></div>
          <div class="mini-bar" style="height:52%;"></div>
          <div class="mini-bar" style="height:75%;"></div>
          <div class="mini-bar" style="height:68%;"></div>
          <div class="mini-bar" style="height:90%;"></div>
          <div class="mini-bar" style="height:82%;"></div>
          <div class="mini-bar high" style="height:100%;"></div>
        </div>

        <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:20px;">
          <div style="background:rgba(255,255,255,0.03);border-radius:10px;padding:12px;text-align:center;">
            <div style="font-family:var(--font-mono);font-size:18px;font-weight:700;color:var(--teal);">$940</div>
            <div style="font-size:11px;color:var(--text-muted);margin-top:4px;">Subscriptions</div>
          </div>
          <div style="background:rgba(255,255,255,0.03);border-radius:10px;padding:12px;text-align:center;">
            <div style="font-family:var(--font-mono);font-size:18px;font-weight:700;color:var(--gold);">$650</div>
            <div style="font-size:11px;color:var(--text-muted);margin-top:4px;">Tips</div>
          </div>
          <div style="background:rgba(255,255,255,0.03);border-radius:10px;padding:12px;text-align:center;">
            <div style="font-family:var(--font-mono);font-size:18px;font-weight:700;color:var(--ink-light);">$250</div>
            <div style="font-size:11px;color:var(--text-muted);margin-top:4px;">Brand Deal</div>
          </div>
        </div>

        <div style="margin-top:20px;padding-top:20px;border-top:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;">
          <div style="font-size:13px;color:var(--text-secondary);">14,200 followers · 847 paid subscribers</div>
          <span class="badge badge-teal">Payout: Feb 1</span>
        </div>
      </div>
    </div>
  </div>

  <!-- MONETIZATION METHODS -->
  <div style="margin-bottom:80px;">
    <div class="section-header fade-in" style="text-align:left;max-width:none;margin-bottom:40px;">
      <span class="eyebrow">// how you earn</span>
      <h2 class="heading-lg">4 Ways to Earn From <span class="text-gradient">Your Writing</span></h2>
    </div>

    <div class="grid-2">
      <div class="card mono-card fade-in">
        <div class="mono-icon feature-icon-teal">💳</div>
        <div>
          <h3>Paid Subscriptions</h3>
          <p>Let your most dedicated readers pay for exclusive access to your work. Set your own price. Keep 90% of every subscription. Build predictable monthly income from writing you'd create anyway.</p>
          <div style="margin-top:16px;font-family:var(--font-mono);font-size:13px;color:var(--teal);">→ Avg creator earns $940/month from subscriptions</div>
        </div>
      </div>

      <div class="card mono-card fade-in">
        <div class="mono-icon feature-icon-gold">☕</div>
        <div>
          <h3>Reader Tips (Tip Jar)</h3>
          <p>After every piece, readers can tip you directly. One button. Any amount. You keep 95%. The best pieces consistently earn $50–$500 in tips. It's writing that pays immediately.</p>
          <div style="margin-top:16px;font-family:var(--font-mono);font-size:13px;color:var(--gold);">→ Top pieces earn $200–$500 in tips in 48 hours</div>
        </div>
      </div>

      <div class="card mono-card fade-in">
        <div class="mono-icon" style="background:var(--coral-dim);">🤝</div>
        <div>
          <h3>Brand Sponsorships</h3>
          <p>Writing-adjacent brands pay to sponsor your pieces, your newsletter, or your challenge participation. We handle introductions. You handle the creative. Deals range from $200 to $5,000 per piece.</p>
          <div style="margin-top:16px;font-family:var(--font-mono);font-size:13px;color:var(--coral);">→ Master Pen creators avg. 2 brand deals/month</div>
        </div>
      </div>

      <div class="card mono-card fade-in">
        <div class="mono-icon feature-icon-ink">📚</div>
        <div>
          <h3>Writing Workshops</h3>
          <p>Host live writing workshops for your audience directly on Share-Pen. Charge for attendance. Keep 85%. Build authority, connect deeper with readers, and create recurring income from your expertise.</p>
          <div style="margin-top:16px;font-family:var(--font-mono);font-size:13px;color:var(--ink-light);">→ Popular workshops earn $1,000–$5,000 per session</div>
        </div>
      </div>
    </div>
  </div>

  <!-- INK GUARD TIERS -->
  <div style="margin-bottom:80px;">
    <div class="section-header fade-in" style="text-align:left;max-width:none;margin-bottom:40px;">
      <span class="eyebrow">// the ink guard program</span>
      <h2 class="heading-lg">Four Tiers. <span class="text-gradient">Unlimited Growth.</span></h2>
      <p style="color:var(--text-secondary);font-size:16px;margin-top:12px;">The Ink Guard is Share-Pen's elite ambassador program. Grow your tier as you grow your audience. Every level unlocks new income, tools, and opportunities.</p>
    </div>

    <div class="grid-4">
      <div class="card tier-card fade-in">
        <span class="tier-icon">🪶</span>
        <div class="tier-name">Quill</div>
        <div class="tier-subtitle">// Entry Level</div>
        <div class="tier-desc">New ambassador. You're building your audience and getting started in the creator economy.</div>
        <div style="font-size:13px;color:var(--text-muted);font-family:var(--font-mono);margin-bottom:12px;">Req: 100+ followers</div>
        <div class="tier-perks">
          <div class="tier-perk"><span class="check">✓</span> Beta features access</div>
          <div class="tier-perk"><span class="check">✓</span> Creator badge</div>
          <div class="tier-perk"><span class="check">✓</span> 10% referral revenue</div>
          <div class="tier-perk"><span class="check">✓</span> Priority support</div>
        </div>
      </div>

      <div class="card tier-card fade-in" style="border-color:rgba(0,212,170,0.3);">
        <span class="tier-icon">🖊️</span>
        <div class="tier-name">Ink</div>
        <div class="tier-subtitle" style="color:var(--teal);">// Growing</div>
        <div class="tier-desc">You're actively hosting challenges, growing your audience, and becoming known in your genre.</div>
        <div style="font-size:13px;color:var(--text-muted);font-family:var(--font-mono);margin-bottom:12px;">Req: 500+ followers</div>
        <div class="tier-perks">
          <div class="tier-perk"><span class="check" style="color:var(--teal);">✓</span> Everything in Quill</div>
          <div class="tier-perk"><span class="check" style="color:var(--teal);">✓</span> 20% referral revenue</div>
          <div class="tier-perk"><span class="check" style="color:var(--teal);">✓</span> Challenge hosting rights</div>
          <div class="tier-perk"><span class="check" style="color:var(--teal);">✓</span> Brand match program</div>
        </div>
      </div>

      <div class="card tier-card fade-in" style="border-color:rgba(108,99,255,0.4);background:linear-gradient(180deg,rgba(108,99,255,0.08),var(--bg-card));">
        <span class="tier-icon">✒️</span>
        <div class="tier-name">Fountain Pen</div>
        <div class="tier-subtitle">// Established</div>
        <div class="tier-desc">You're verified, you run your genre guild, and your writing is known beyond the platform.</div>
        <div style="font-size:13px;color:var(--text-muted);font-family:var(--font-mono);margin-bottom:12px;">Req: 5K+ followers · Verified</div>
        <div class="tier-perks">
          <div class="tier-perk"><span class="check">✓</span> Everything in Ink</div>
          <div class="tier-perk"><span class="check">✓</span> 30% referral revenue</div>
          <div class="tier-perk"><span class="check">✓</span> Verified checkmark</div>
          <div class="tier-perk"><span class="check">✓</span> Direct product team line</div>
          <div class="tier-perk"><span class="check">✓</span> Guild leadership</div>
        </div>
      </div>

      <div class="card tier-card fade-in" style="border-color:rgba(255,209,102,0.4);background:linear-gradient(180deg,rgba(255,209,102,0.08),var(--bg-card));">
        <span class="tier-icon">🏆</span>
        <div class="tier-name">Master Pen</div>
        <div class="tier-subtitle" style="color:var(--gold);">// Elite</div>
        <div class="tier-desc">The face of Share-Pen in your niche or country. You shape the platform's direction.</div>
        <div style="font-size:13px;color:var(--text-muted);font-family:var(--font-mono);margin-bottom:12px;">Req: 20K+ followers · Invite Only</div>
        <div class="tier-perks">
          <div class="tier-perk"><span class="check" style="color:var(--gold);">✓</span> Everything + more</div>
          <div class="tier-perk"><span class="check" style="color:var(--gold);">✓</span> Paid hosting fees</div>
          <div class="tier-perk"><span class="check" style="color:var(--gold);">✓</span> Annual Ink Summit invite</div>
          <div class="tier-perk"><span class="check" style="color:var(--gold);">✓</span> Platform advisory role</div>
          <div class="tier-perk"><span class="check" style="color:var(--gold);">✓</span> Curated brand deals</div>
        </div>
      </div>
    </div>
  </div>

  <!-- BRAND DEALS SECTION -->
  <div class="brand-deal fade-in">
    <div>
      <span class="badge badge-gold" style="margin-bottom:20px;">💼 Brand Partner Program</span>
      <h2>Brands Want to Work With You</h2>
      <p>Moleskine, Spotify, Grammarly, Masterclass, and 40+ writing-adjacent brands are looking for Share-Pen creators for sponsored content, challenge partnerships, and brand storytelling.</p>
      <div style="display:flex;flex-direction:column;gap:12px;margin-bottom:28px;">
        <div style="display:flex;align-items:center;gap:12px;font-size:15px;"><span style="color:var(--gold);">→</span> Average brand deal: <strong>$500–$3,000</strong></div>
        <div style="display:flex;align-items:center;gap:12px;font-size:15px;"><span style="color:var(--gold);">→</span> You keep <strong>85%</strong> of all brand revenue</div>
        <div style="display:flex;align-items:center;gap:12px;font-size:15px;"><span style="color:var(--gold);">→</span> We handle contracts & payments</div>
      </div>
      <button class="btn btn-teal" data-action="signup">Apply to Brand Program →</button>
    </div>

    <div>
      <div style="font-size:14px;color:var(--text-muted);font-family:var(--font-mono);margin-bottom:16px;text-align:center;">// PARTNER BRANDS</div>
      <div class="brand-logos">
        <div class="brand-logo-item"><span class="logo">📓</span>Moleskine</div>
        <div class="brand-logo-item"><span class="logo">🎵</span>Spotify</div>
        <div class="brand-logo-item"><span class="logo">✅</span>Grammarly</div>
        <div class="brand-logo-item"><span class="logo">🎓</span>Masterclass</div>
        <div class="brand-logo-item"><span class="logo">🖊️</span>Pilot</div>
        <div class="brand-logo-item"><span class="logo">📚</span>Penguin</div>
      </div>
    </div>
  </div>

  <!-- TOP CREATORS -->
  <div>
    <div class="section-header fade-in" style="text-align:left;max-width:none;margin-bottom:40px;">
      <span class="eyebrow">// top creators</span>
      <h2 class="heading-lg">Meet the <span class="text-gradient">Ink Guard</span></h2>
    </div>

    <div style="display:flex;flex-direction:column;gap:16px;">

      <div class="card creator-profile fade-in">
        <div class="creator-header">
          <div class="avatar" style="width:72px;height:72px;font-size:28px;background:linear-gradient(135deg,#ffd166,#e6be5e);">A</div>
          <div style="flex:1;">
            <div style="display:flex;align-items:center;gap:12px;flex-wrap:wrap;">
              <span style="font-size:20px;font-weight:700;">Amara Osei</span>
              <span class="badge badge-gold">🏆 Master Pen</span>
              <span class="badge badge-teal">✓ Verified</span>
            </div>
            <div style="font-family:var(--font-mono);font-size:13px;color:var(--ink-light);margin:4px 0;">@amara_writes · Poetry & Personal Essays · Ghana</div>
            <p style="font-size:14px;color:var(--text-secondary);">"Share-Pen turned my poetry from a private passion into a career. I never imagined I'd earn from words until I found this community."</p>
          </div>
          <div style="text-align:center;min-width:120px;">
            <div style="font-family:var(--font-mono);font-size:28px;font-weight:700;color:var(--gold);">$1,840</div>
            <div style="font-size:12px;color:var(--text-muted);">this month</div>
          </div>
        </div>
        <div class="creator-stats-grid">
          <div><div class="cs-num">14.2K</div><div class="cs-lbl">Followers</div></div>
          <div><div class="cs-num">847</div><div class="cs-lbl">Paid Subs</div></div>
          <div><div class="cs-num">312</div><div class="cs-lbl">Pieces</div></div>
        </div>
      </div>

      <div class="card creator-profile fade-in">
        <div class="creator-header">
          <div class="avatar" style="width:72px;height:72px;font-size:28px;background:linear-gradient(135deg,#6c63ff,#a29bfe);">M</div>
          <div style="flex:1;">
            <div style="display:flex;align-items:center;gap:12px;flex-wrap:wrap;">
              <span style="font-size:20px;font-weight:700;">Marcus Silva</span>
              <span class="badge badge-gold">🏆 Master Pen</span>
              <span class="badge badge-teal">✓ Verified</span>
            </div>
            <div style="font-family:var(--font-mono);font-size:13px;color:var(--ink-light);margin:4px 0;">@marcus_ink · Literary Fiction · Brazil</div>
            <p style="font-size:14px;color:var(--text-secondary);">"I was a weekend writer. Now I'm a full-time author with 28,000 readers who pay to read my work. This platform changed my life completely."</p>
          </div>
          <div style="text-align:center;min-width:120px;">
            <div style="font-family:var(--font-mono);font-size:28px;font-weight:700;color:var(--gold);">$4,200</div>
            <div style="font-size:12px;color:var(--text-muted);">this month</div>
          </div>
        </div>
        <div class="creator-stats-grid">
          <div><div class="cs-num">28.4K</div><div class="cs-lbl">Followers</div></div>
          <div><div class="cs-num">2,100</div><div class="cs-lbl">Paid Subs</div></div>
          <div><div class="cs-num">580</div><div class="cs-lbl">Pieces</div></div>
        </div>
      </div>

    </div>
  </div>

</div>

<!-- CTA -->
<section class="cta-section">
  <div class="container" style="position:relative;z-index:2;">
    <h2 class="heading-xl" style="margin-bottom:20px;">Your writing is worth <span class="text-gradient-gold">more than you think.</span></h2>
    <p style="font-size:18px;color:var(--text-secondary);max-width:500px;margin:0 auto 40px;line-height:1.7;">Join 3,000+ creators already earning from their writing on Share-Pen. Apply today — free to start.</p>
    <button class="btn btn-teal btn-lg" data-action="signup">💰 Become a Creator — Free</button>
  </div>
</section>

<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand"><a href="index.html" class="nav-logo"><div class="logo-icon">✒️</div><span>Share<em>-Pen</em></span></a><p>The complete home for every writer.</p></div>
      <div class="footer-col"><h4>Platform</h4><a href="challenges.html">Challenges</a><a href="creators.html">Creators</a><a href="programs.html">Pricing</a></div>
      <div class="footer-col"><h4>Creators</h4><a href="#">Ink Guard</a><a href="#">Brand Program</a><a href="#">Apply Now</a></div>
      <div class="footer-col"><h4>Company</h4><a href="#">About</a><a href="#">Blog</a><a href="#">Press</a></div>
    </div>
    <div class="footer-bottom"><p>© 2026 Share-Pen. Write with Purpose.</p></div>
  </div>
</footer>

<div class="modal-overlay" id="modal-signup">
  <div class="modal" style="position:relative;">
    <div style="text-align:center;margin-bottom:32px;"><div style="font-size:48px;margin-bottom:16px;">💰</div><h2 style="font-size:28px;margin-bottom:8px;">Start Earning</h2><p style="color:var(--text-secondary);">Create your free creator account.</p></div>
    <form style="display:flex;flex-direction:column;gap:14px;">
      <input class="input-field" type="email" placeholder="Email address">
      <input class="input-field" type="password" placeholder="Create password">
      <button class="btn btn-teal" style="justify-content:center;">💰 Create Creator Account</button>
    </form>
    <button data-action="close-modal" style="position:absolute;top:20px;right:20px;background:none;color:var(--text-muted);font-size:20px;">✕</button>
  </div>
</div>

<div class="toast-container"></div>
<script src="js/app.js"></script>
</body>
</html>
