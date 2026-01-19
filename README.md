<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>LifeTrack — Plan • Track • Grow</title>

<!-- Chart.js for finance charts (optional) -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
:root{
  --bg:#05050b; --card:#0f0f16; --primary:#6f3cff; --accent:#b49bff; --white:#ffffff; --muted:rgba(255,255,255,0.78); --glass: rgba(255,255,255,0.03);
  --max-width:1180px;
}

/* white-mode base */
.light-theme {
  --bg:#f8f8fb; --card:#ffffff; --primary:#6f3cff; --accent:#caaaff; --white:#0b0b0b; --muted:rgba(0,0,0,0.7); --glass: rgba(0,0,0,0.03);
}

/* Additional AMOLED color modes applied to body for full-app theming */
.mode-amethyst { --primary: #7a4bff; --accent:#c7b0ff; }
.mode-rose { --primary: #ff6fb5; --accent:#ffb8e0; }
.mode-brown { --primary: #b6764c; --accent:#d9b79a; }
.mode-gold  { --primary: #d4a017; --accent:#f1d07b; }
.mode-green { --primary: #22c55e; --accent:#9ef4b4; }
.mode-red   { --primary: #ff4d6d; --accent:#ff9aa8; }
.mode-blue  { --primary: #2fb0ff; --accent:#9fe6ff; }
.mode-yellow{ --primary: #ffd24d; --accent:#ffe99a; }

*{box-sizing:border-box;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial;}
html,body{height:100%;margin:0;background:linear-gradient(180deg,var(--bg),#000);color:var(--white);padding:12px;display:flex;justify-content:center;}
.app{width:100%;max-width:var(--max-width);margin:0 auto;padding-bottom:40px;min-height:100vh;}

/* Header */
.header{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:12px;}
.logo{display:flex;align-items:center;gap:12px;padding:10px;border-radius:12px;background:linear-gradient(90deg,var(--primary),#2b0064);box-shadow:0 8px 30px rgba(0,0,0,0.35);cursor:pointer;user-select:none;flex:1;min-width:0}
.logo-left{display:flex;align-items:center;gap:10px;min-width:0}
.logo .logo-text{font-weight:800;color:var(--white);width:48px;height:48px;border-radius:10px;display:grid;place-items:center;flex:0 0 auto}
.logo .brand{min-width:0}
.logo .brand .title{font-weight:800;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.logo .brand .motto{font-size:0.86rem;margin-top:2px;color:var(--white);opacity:0.95}

/* Header right */
.header-right{display:flex;gap:10px;align-items:center;flex:0 0 auto}
.icon-btn{padding:8px;border-radius:10px;background:transparent;border:1px solid rgba(255,255,255,0.06);cursor:pointer}
.btn{padding:10px 14px;border-radius:10px;border:0;cursor:pointer;font-weight:700;white-space:nowrap}
.btn-primary{background:linear-gradient(90deg,var(--primary),var(--accent));color:var(--white)}
.btn-muted{background:rgba(255,255,255,0.04);color:var(--white)}
.btn-outline{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--white)}
.small-btn{padding:6px 8px;font-size:0.9rem}

/* Cards & grid */
.card{background:linear-gradient(180deg,var(--card),rgba(0,0,0,0.06));padding:12px;border-radius:14px;box-shadow:0 6px 20px rgba(0,0,0,0.45);margin-bottom:12px;width:100%}
.grid{display:grid;grid-template-columns:1fr 360px;gap:14px}
@media(max-width:1100px){ .grid{grid-template-columns:1fr 320px} }
@media(max-width:900px){ .grid{grid-template-columns:1fr} }

.muted{color:var(--muted)}
.row{display:flex;gap:8px;flex-wrap:wrap}
.row-between{display:flex;justify-content:space-between;align-items:center}
.quick-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:8px}
.quick{background:var(--glass);padding:14px;border-radius:10px;text-align:center;cursor:pointer}
.progress-row{display:flex;gap:12px;align-items:center;margin-top:12px;flex-wrap:wrap}
.ring{width:66px;height:66px;border-radius:999px;display:grid;place-items:center;background:conic-gradient(var(--primary) 0%, rgba(255,255,255,0.06) 0%);font-weight:800}
.quote{min-height:44px;padding:8px;margin-top:8px;border-radius:8px;background:rgba(255,255,255,0.02);outline:none;overflow:auto}
.scroll-list{max-height:420px;overflow:auto;margin-top:10px;display:flex;flex-direction:column;gap:8px}
.list-item{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:8px;background:var(--glass);align-items:flex-start}
.list-item .left{max-width:78%;overflow-wrap:anywhere;word-break:break-word;white-space:normal}
.badge{padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.04);font-weight:800;font-size:0.85rem}
.input,select,textarea{width:100%;padding:10px;border-radius:10px;border:0;background:rgba(255,255,255,0.03);color:var(--white);margin-top:8px}
.small-select{width:160px;padding:8px}
.footer{margin-top:14px;text-align:center;color:rgba(255,255,255,0.45);font-size:0.85rem;}

/* Back arrow fixed bottom-left */
#back-arrow{position:fixed;left:12px;bottom:18px;z-index:9999;border-radius:12px;padding:8px 10px;background:rgba(0,0,0,0.45);backdrop-filter:blur(6px);cursor:pointer}
#back-arrow.hidden{display:none}

/* ensure large numbers/text wrap vertically so full-screen view is used */
.full-display{width:100%;display:block;word-break:break-word;overflow-wrap:anywhere;white-space:normal}

/* adapt to extra wide screens */
@media(min-width:1400px){ :root{ --max-width:1400px } }

/* small touches */
button:active{transform:translateY(1px)}
</style>
</head>
<body>
<div class="app" id="app-root">
  <header class="header">
    <div class="logo" id="logo" aria-label="LifeTrack logo">
      <div class="logo-left">
        <div class="logo-text">LT</div>
        <div class="brand">
          <div class="title">LifeTrack</div>
          <div class="motto">Plan • Track • Grow</div>
        </div>
      </div>
    </div>

    <div class="header-right">
      <!-- replaced moon icon with 💪 -->
      <button id="theme-toggle" class="icon-btn" aria-label="Toggle theme">💪</button>
      <button id="open-settings" class="btn btn-outline small-btn">Settings</button>
    </div>
  </header>

  <main id="main-wrap">
    <!-- PAYWALL -->
    <section id="paywall" class="card">
      <h2>Welcome to LifeTrack</h2>
      <p id="pay-sub" class="muted">Organize habits, Tasks, Goals, Finance and Wellness--Offline web app • Age 12+ • PG for 11 years below.</p>

      <div id="trial-info" class="muted small"></div>

      <div class="row" style="margin-top:10px;">
        <button class="btn btn-primary" id="pay-btn">Free Full Access for 31 Days</button>
        <button class="btn btn-muted" id="trial-btn"></button>
        <button class="btn btn-outline" id="creator-btn" style="display:none">CREATOR UNLOCK</button>
      </div>

<div style="max-width:720px;margin:auto;font-family:Arial,sans-serif">

<h3>🌏 JOHN’S TECH – Global Support and Donations</h3>
Thank you for supporting JOHN’S TECH.
By contributing, you are not just donating — you are helping build LifeTrack to perfection and the foundation for 150+ apps, websites, and platforms designed to impact millions to billions of lives globally.

We are currently in an early-stage execution phase.

🔒 For safety, donate only via links posted on this web. Do not trust reposts with edited links.

Your support directly funds:

• Product development (LifeTrack & JOHN’S TECH projects)
• Infrastructure & tools
• Team expansion
• Scaling execution capacity.

Every contribution helps move this vision from execution into real global impact.

💳 HOW TO SUPPORT (SAFE & TRANSPARENT)

🌍 USD Donations – Paystack (Individual Account)

🔁 Each payment button can be pressed to donate and used multiple times. You can support more than once if you want.

Click a button to pay the fixed amount securely via Paystack. You do not need to enter any amount — it is pre-fixed per tier.

<div style="display:flex;flex-wrap:wrap;gap:8px">
<a href="https://paystack.shop/pay/2ozjp-yftl"><button>$5 – Support LifeTrack & JOHN’S TECH</button></a>
<a href="https://paystack.shop/pay/snugzoo-nq"><button>$10 – Boost infrastructure & essential tools</button></a>
<a href="https://paystack.shop/pay/25ekg-up6u"><button>$25 – Help expand execution capacity</button></a>
<a href="https://paystack.shop/pay/taiyfonhtn"><button>$50 – Fuel scaling and consistent development</button></a>
<a href="https://paystack.shop/pay/bx0csbh9es"><button>$100 – Major contribution to LifeTrack & JOHN’S TECH platforms</button></a>
<a href="https://paystack.shop/pay/cqcju11i7c"><button>$150 – Strong support accelerating global execution</button></a>
<a href="https://paystack.shop/pay/36yj-lrq2c"><button>$250 – Foundational support for large-scale global growth</button></a>
<a href="https://paystack.shop/pay/hqbcrx6hfi"><button>$550 – Premium support for LifeTrack & JOHN’S TECH growth</button></a>
<a href="https://paystack.shop/pay/p-67lqptif"><button>$850 – Ultra support for LifeTrack & global impact</button></a>
<a href="https://paystack.shop/pay/t9vnqc35ui"><button>$1,000 💎 Visionary Supporter – Lead the way in scaling LifeTrack & JOHN’S TECH globally</button></a>
</div>

<p><small>⚠️ $1,000 is the highest safe donation for an individual Paystack account. Larger donations can be accepted once our business account is ready.
</small></p>

<h4>🇳🇬 NGN Donations (OPay tier 3 individual account)
🔁 You can support more than once via bank transfer if you want.</h4>
<p>₦5k – Support LifeTrack & JOHN’S TECH projects • ₦25k – Boost infrastructure & essential tools • ₦50k – Help expand execution capacity • ₦100k – Fuel scaling and consistent development • ₦500k – Major contribution to LifeTrack & JOHN’S TECH platforms • ₦1M – Strong support accelerating global execution • ₦5M – 💎 Visionary Supporter – Lead the way in scaling LifeTrack & JOHN’S TECH globally
 </p>

<p>Bank Details (NGN Donations):

<b>Account Name:</b> Adedeji Eyitayo Abass<br>
<b>Bank:</b> OPay Microfinance Bank<br>
<b>Account Number:</b> <span id="ngn">7054983769</span>
<button onclick="navigator.clipboard.writeText('7054983769')">Copy</button>
</p>
⚠️ Some transfers may be limited by daily bank thresholds. If a transfer fails, is declined, or returned, please try again the next day.
<p><small>
📌 IMPORTANT NOTICE

• All donations are non-refundable

• Funds are used strictly for product development and scaling

• JOHN’S TECH is CAC-registered, and our business account is in progress to securely handle higher-volume funding.

🙏 Your support is deeply and greatly appreciated.
You are directly contributing to building LifeTrack and over 150+ innovative solutions aimed at solving real-world problems globally.

💡Join us now by supporting us and be part of creating long-term global impact.
</small></p>

</div>

      <label class="muted small" style="display:block;margin-top:10px;">Your display name (Type now or after unlocking):</label>
      <input id="display-name" class="input" placeholder="Type your name..." />

    </section>

    <!-- DASHBOARD -->
    <section id="dashboard" class="card" style="display:none;">
      <div class="grid">
        <div>
          <div class="card">
            <div class="row-between">
              <div>
                <div id="greet-line" style="font-weight:800;font-size:1.05rem">Welcome</div>
                <div id="greet-sub" class="muted">Track your day — you got this.</div>
              </div>
              <div id="trial-badge" class="badge"></div>
            </div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Quick Shortcuts</strong>
              <button class="btn btn-outline" id="btn-new-task">+ Task</button>
            </div>

            <div class="quick-grid">
              <div class="quick" id="nav-habits">Habits</div>
              <div class="quick" id="nav-tasks">Tasks</div>
              <div class="quick" id="nav-notes">Notes</div>
            </div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Daily Progress</strong>
              <small class="muted">Today • <span id="today-date"></span></small>
            </div>

            <div class="progress-row">
              <div class="ring" id="progress-ring"><div id="progress-pct">0%</div></div>
              <div>
                <div class="muted">Habits Complete</div>
                <div id="progress-text" style="font-weight:800">0 of 0</div>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Motivational Quote</strong>
              <small class="muted">Tap to edit</small>
            </div>
            <div id="quote" contenteditable class="quote" aria-label="Motivational quote">You are building your future — one small habit at a time.</div>
          </div>

        </div>

        <aside>
          <div class="card">
            <strong>Calendar / Activity Log</strong>
            <div id="activity-log" class="scroll-list"></div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Health Snapshot</strong><small class="muted">Weekly</small>
            </div>
            <div id="health-summary" class="muted full-display">Water: 0 • Sleep: 0 • Steps: 0</div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Finance Quick View</strong>
              <small id="currency-label" class="muted">USD</small>
            </div>
            <div id="finance-summary" class="muted full-display">Expenses: 0 • Income: 0</div>
          </div>
        </aside>
      </div>

      <div class="card">
        <div class="row-between">
          <strong>Navigation</strong>
          <div>
            <button class="btn btn-outline" id="open-habits">Open Habits</button>
            <button class="btn btn-outline" id="open-health">Open Health</button>
            <button class="btn btn-outline" id="open-finance">Open Finance</button>
          </div>
        </div>
      </div>
    </section>

    <!-- HABITS -->
    <section id="habits" class="card" style="display:none;">
      <div class="row-between">
        <strong>Habit Tracker</strong>
        <button class="btn btn-primary" id="add-habit-btn">+ Add Habit</button>
      </div>
      <div id="habits-list" class="scroll-list"></div>
    </section>

    <!-- TASKS -->
    <section id="tasks" class="card" style="display:none;">
      <div class="row-between">
        <strong>Tasks</strong>
        <button class="btn btn-primary" id="add-task-btn">+ New Task</button>
      </div>
      <input id="task-search" class="input" placeholder="Search tasks..." />
      <div id="tasks-list" class="scroll-list"></div>
    </section>

    <!-- NOTES -->
    <section id="notes" class="card" style="display:none;">
      <div class="row-between">
        <strong>Notes</strong>
        <button class="btn btn-primary" id="add-note-btn">+ New Note</button>
      </div>
      <div id="notes-list" class="scroll-list"></div>
    </section>

    <!-- JOURNAL -->
    <section id="journal" class="card" style="display:none;">
      <div class="row-between">
        <strong>Journal / Diary</strong>
        <button class="btn btn-primary" id="add-entry-btn">+ New Entry</button>
      </div>
      <div id="journal-list" class="scroll-list"></div>
    </section>

    <!-- HEALTH -->
    <section id="health" class="card" style="display:none;">
      <strong>Health & Wellness</strong>
      <label>Water intake (cups)</label>
      <input id="water-input" class="input" type="number" min="0" />
      <label>Sleep hours</label>
      <input id="sleep-input" class="input" type="number" min="0" step="0.5" />
      <label>Steps (manual)</label>
      <input id="steps-input" class="input" type="number" min="0" />
      <label>Food intake (list today's meals)</label>
      <textarea id="food-input" class="input" placeholder="Write meals eaten today, one per line..."></textarea>
      <button class="btn btn-primary" id="save-health">Save</button>
    </section>

    <!-- FINANCE -->
    <section id="finance" class="card" style="display:none;">
      <div class="row-between">
        <strong>Finance & Expense Tracker</strong>
        <select id="currency-select" class="input small-select" aria-label="Select currency"></select>
      </div>
      <input id="fin-desc" class="input" placeholder="Description" />
      <input id="fin-amount" class="input" type="number" placeholder="Amount" />
      <select id="fin-type" class="input"><option value="expense">Expense</option><option value="income">Income</option></select>
      <select id="fin-cat" class="input"><option>Food</option><option>Transport</option><option>School</option><option>Personal</option><option>Business</option><option>Misc</option></select>
      <button class="btn btn-primary" id="add-fin">Add</button>

      <div class="card slim" id="fin-chart-wrap" style="margin-top:12px;">
        <canvas id="fin-chart" style="width:100%;height:160px"></canvas>
        <div id="fin-chart-fallback" class="muted" style="display:none"></div>
      </div>

      <div id="fin-list" class="scroll-list"></div>
      <div style="margin-top:8px" class="muted small">
        <button id="load-101" class="btn btn-outline small-btn">Load 101 currencies</button>
      </div>
    </section>

    <!-- TIMETABLE -->
    <section id="timetable" class="card" style="display:none;">
      <strong>Timetable / Daily Planner</strong>
      <input id="tt-name" class="input" placeholder="Subject or activity" />
      <input id="tt-day" class="input" placeholder="Days (e.g. Mon,Wed)" />
      <input id="tt-time" class="input" placeholder="Time (e.g. 10:00 - 11:00)" />
      <button class="btn btn-primary" id="add-tt">Add</button>
      <div id="tt-list" class="scroll-list"></div>
    </section>

    <!-- GOALS -->
    <section id="goals" class="card" style="display:none;">
      <div class="row-between">
        <strong>Life Goals</strong>
        <button class="btn btn-primary" id="add-goal-btn">+ Add Goal</button>
      </div>
      <div id="goals-list" class="scroll-list"></div>
    </section>

    <!-- SETTINGS -->
    <section id="settings" class="card" style="display:none;">
      <strong>Settings</strong>
      <label>Edit display name</label>
      <input id="settings-name" class="input" />
      <label>Theme / Mode</label>
      <select id="mode-select" class="input">
        <option value="default">AMOLED (default)</option>
        <option value="light">White Mode</option>
        <option value="amethyst">AMOLED Deep Light Purple</option>
        <option value="rose">AMOLED Deep Light Pink</option>
        <option value="brown">AMOLED Deep Light Brown</option>
        <option value="gold">AMOLED Deep Light Gold</option>
        <option value="green">AMOLED Deep Light Green</option>
        <option value="red">AMOLED Deep Light Red</option>
        <option value="blue">AMOLED Deep Light Blue</option>
        <option value="yellow">AMOLED Deep Light Yellow</option>
      </select>

      <div style="margin-top:12px" class="muted small">
        
      </div>

      <div style="margin-top:10px">
        <button class="btn btn-outline" id="export-data"></button>
        <button class="btn btn-outline" id="import-data"></button>
        <button class="btn btn-outline" id="reset-data">Reset all app data</button>
      </div>
    </section>

  </main>

  <!-- Footer: appears on all pages -->
  <footer class="footer">LifeTrack • Offline web app • Data stored locally • Built for 12+ • PG for 11 years below • Created by JOHN'S TECH Company</footer>
</div>

<!-- Back arrow -->
<div id="back-arrow" class="hidden" title="Back">← Back</div>
<button id="enter-lifetrack" style="
  position:fixed;right:14px;bottom:18px;z-index:9999;
  display:none;padding:12px 16px;border-radius:14px;
  border:0;font-weight:800;
  background:linear-gradient(90deg,var(--primary),var(--accent));
  color:var(--white);cursor:pointer;">
  Enter LifeTrack →
</button>

<button id="go-paywall" style="
  position:fixed;left:14px;top:50%;transform:translateY(-50%);
  z-index:9999;padding:10px 12px;border-radius:14px;
  border:1px solid rgba(255,255,255,0.2);
  background:rgba(0,0,0,0.45);color:var(--white);cursor:pointer;">
  ← Support us
</button>
<script>
/* Final LifeTrack app single-file v FINAL
   - Frontend-only
   - No live payment backend (safe placeholder only)
   - 101 currencies option
   - Creator unlock local-only (10s long-press)
   - Back navigation stack
   - Full-screen handling for long text/numbers
   - Activity deletions
   - 3x daily local messages via Notification API + fallback
*/

document.addEventListener('DOMContentLoaded', ()=>{
  const KEY = 'lifetrack_final_user';
  function load(){ try{ return JSON.parse(localStorage.getItem(KEY)||'{}') }catch(e){ return {}; } }
  function save(s){ localStorage.setItem(KEY, JSON.stringify(s)); }
  let state = load();
  if(!state || typeof state !== 'object') state = {};
  // defaults
  state.settings = state.settings || { name:'', theme:'default', currency:'USD', creator:false, quote:'You are building your future — one small habit at a time.' };
  state.pay = state.pay || { active:false, expiry:null, trialExpires:null, trialUsed:false, unlimited:false };
  state.habits = state.habits || [];
  state.tasks = state.tasks || [];
  state.notes = state.notes || [];
  state.journal = state.journal || [];
  state.finance = state.finance || { entries:[] };
  state.timetable = state.timetable || [];
  state.goals = state.goals || [];
  state.activity = state.activity || [];
  state.history = state.history || []; // navigation history stack
  state._creator_tool_visible = state._creator_tool_visible || false;
  state.notifications = state.notifications || { enabled:false, times: ['09:00','13:00','18:00'], lastShown: {} };

  const uid = (p='id') => `${p}_${Date.now()}_${Math.floor(Math.random()*9999)}`;
  const now = ()=> Date.now();
  const idxById = (arr,id) => arr.findIndex(x=>x.id===id);
  const $ = id => document.getElementById(id);

  /* ---------------- Theme / Mode applied to body (app base) ---------------- */
  function applyThemeMode(){
    // clear
    document.body.classList.remove('light-theme','mode-amethyst','mode-rose','mode-brown','mode-gold','mode-green','mode-red','mode-blue','mode-yellow');
    const mode = state.settings.theme || 'default';
    if(mode === 'light') document.body.classList.add('light-theme');
    else if(mode === 'amethyst') document.body.classList.add('mode-amethyst','light-theme');
    else if(mode === 'rose') document.body.classList.add('mode-rose','light-theme');
    else if(mode === 'brown') document.body.classList.add('mode-brown','light-theme');
    else if(mode === 'gold') document.body.classList.add('mode-gold','light-theme');
    else if(mode === 'green') document.body.classList.add('mode-green','light-theme');
    else if(mode === 'red') document.body.classList.add('mode-red','light-theme');
    else if(mode === 'blue') document.body.classList.add('mode-blue','light-theme');
    else if(mode === 'yellow') document.body.classList.add('mode-yellow','light-theme');
    $('mode-select').value = state.settings.theme || 'default';
  }
  $('mode-select').addEventListener('change', (e)=> { state.settings.theme = e.target.value; persist(); });

  /* ---------------- Save & render ---------------- */
  function persist(){ save(state); renderAll(); }

  function formatMoney(amount){
    try{ return new Intl.NumberFormat(undefined,{style:'currency',currency: state.settings.currency||'USD'}).format(amount); }catch(e){ return (state.settings.currency||'') + ' ' + Number(amount||0).toFixed(2); }
  }

  /* ---------------- Payment UI and countdown ---------------- */
  function updatePaymentUI(){
    const p = state.pay;
    const badge = $('trial-badge');
    const info = $('trial-info');
    // expired checks
    const nowT = now();
    let expired = false, trialExpired=false;
    if(p.expiry && !p.unlimited) expired = nowT > p.expiry;
    if(p.trialExpires) trialExpired = nowT > p.trialExpires;

    if(p.unlimited){
      badge.innerText = `Creator • Unlimited`;
      info.innerText = `Creator access — unlimited (device)`;
      return;
    }

    if(p.active && !expired){
      // show countdown timer with d:h:m:s:ms
      badge.innerText = `Active • counting...`;
      // info text will be dynamic via displayCountdown()
    } else {
      if(expired){ p.active=false; p.expiry=null; }
      badge.innerText = (p.trialExpires && !trialExpired) ? `Trial • counting...` : 'Locked';
      info.innerText = (p.trialExpires && !trialExpired) ? `Free trial until ${new Date(p.trialExpires).toLocaleString()}` : 'Locked — please pay to unlock for 31 days.';
    }
  }

  function displayCountdown(){
    const info = $('trial-info');
    const p = state.pay;
    const nowT = now();
    if(p.unlimited){
      info.innerText = 'Creator access — unlimited on this device';
      return;
    }
    if(p.active && p.expiry){
      const diff = p.expiry - nowT;
      if(diff <= 0){ p.active=false; p.expiry=null; persist(); return; }
      const d = Math.floor(diff/ (1000*60*60*24));
      const h = Math.floor((diff % (1000*60*60*24))/(1000*60*60));
      const m = Math.floor((diff % (1000*60*60))/(1000*60));
      const s = Math.floor((diff% (1000*60))/1000);
      const ms = diff % 1000;
      info.innerText = `Subscription active — ${d}d ${h}h ${m}m ${s}s ${ms}ms remaining`;
    } else if(p.trialExpires){
      const diff = p.trialExpires - nowT;
      if(diff <=0){ p.trialExpires=null; persist(); return; }
      const d = Math.floor(diff/ (1000*60*60*24));
      const h = Math.floor((diff % (1000*60*60*24))/(1000*60*60));
      const m = Math.floor((diff % (1000*60*60))/(1000*60));
      const s = Math.floor((diff% (1000*60))/1000);
      const ms = diff % 1000;
      info.innerText = `Free trial — ${d}d ${h}h ${m}m ${s}s ${ms}ms remaining`;
    } else {
      info.innerText = 'Locked — please pay to unlock for 31 days.';
    }
  }

  // 30 times per second to show ms
  setInterval(()=>{ displayCountdown(); updatePaymentUI(); }, 33);

  function simulatePaymentLocal(){
    if(!confirm('Simulate payment of $10 (local demo)?')) return alert('Payment cancelled');
    state.pay.active = true;
    state.pay.expiry = now() + 31*24*60*60*1000;
    state.pay.trialUsed = true;
    state.activity.push({ id: uid('act'), t: now(), text: 'Simulated payment $10 — 31 days access' });
    persist();
    alert('Simulated payment success. Subscription active locally for 31 days.');
  }

  function startTrialLocal(){
    if(state.pay.trialUsed) return alert('Trial already used on this device.');
    state.pay.trialExpires = now() + 3*24*60*60*1000;
    state.pay.trialUsed = true;
    state.activity.push({ id: uid('act'), t: now(), text: '3-Days Free Trial started' });
    persist();
    alert('3-Days Free Trial activated (local).');
  }

  /* ---------------- Render lists and UI ---------------- */
  function renderFinanceChart(){
    const canvas = $('fin-chart'), fallback = $('fin-chart-fallback');
    try{
      if(typeof Chart === 'undefined') throw new Error('Chart missing');
      const entries = state.finance.entries || [];
      const cats = {};
      entries.forEach(e=> cats[e.cat||'Other'] = (cats[e.cat||'Other']||0) + Number(e.amount||0));
      const labels = Object.keys(cats), data = Object.values(cats);
      if(window._ftChart) window._ftChart.destroy();
      window._ftChart = new Chart(canvas.getContext('2d'), { type:'pie', data:{ labels, datasets:[{data}] }, options:{plugins:{legend:{display:true}}} });
      canvas.style.display=''; fallback.style.display='none';
    }catch(err){
      canvas.style.display='none';
      const entries = state.finance.entries || [];
      const total = entries.reduce((s,e)=>s+Number(e.amount||0),0);
      fallback.style.display=''; fallback.innerText = `Finance: ${entries.length} entries • Total: ${formatMoney(total)} (chart unavailable)`;
    }
  }

  function renderAll(){
    // basic
    $('display-name').value = state.settings.name || '';
    $('settings-name').value = state.settings.name || '';
    $('today-date').innerText = new Date().toLocaleString();
    $('quote').innerText = state.settings.quote || '';

    // greeting
    const name = state.settings.name || 'Friend';
    $('greet-line').innerText = (state.pay.active || state.settings.creator || state.pay.unlimited) ? `Welcome ${name}` : `Welcome ${name} — please unlock`;
    updatePaymentUI();

    // progress
    const completed = state.habits.filter(h=>h.doneToday).length;
    const pct = state.habits.length ? Math.round(completed/state.habits.length*100) : 0;
    $('progress-pct').innerText = pct + '%';
    $('progress-ring').style.background = `conic-gradient(var(--primary) ${pct}%, rgba(255,255,255,0.06) ${pct}%)`;
    $('progress-text').innerText = `${completed} of ${state.habits.length}`;

    // activity log (reverse chrono) with Del button
    $('activity-log').innerHTML = (state.activity.slice().reverse().map(a=>{
      return `<div class="list-item"><div class="left"><strong style="font-size:0.9rem">${new Date(a.t).toLocaleString()}</strong><div class="muted">${a.text}</div></div><div><button class="btn btn-outline small-btn" data-action="del-activity" data-actid="${a.id}">Del</button></div></div>`;
    }).join('')) || '<div class="muted">No activity yet</div>';

    // health
    const h = state.health || {}; $('health-summary').innerText = `Water: ${h.water||0} • Sleep: ${h.sleep||0} • Steps: ${h.steps||0}${h.food? ' • Food: '+ (Array.isArray(h.food)? h.food.join(', '): h.food):''}`;

    // finance summary & list
    const entries = state.finance.entries || [];
    const expenses = entries.filter(e=>e.type==='expense').reduce((s,e)=>s+Number(e.amount||0),0);
    const income = entries.filter(e=>e.type==='income').reduce((s,e)=>s+Number(e.amount||0),0);
    $('currency-label').innerText = state.settings.currency || 'USD';
    $('finance-summary').innerText = `Expenses: ${formatMoney(expenses)} • Income: ${formatMoney(income)}`;
    $('fin-list').innerHTML = (entries.slice().reverse().map(e=>`<div class="list-item"><div class="left">${e.desc} • ${formatMoney(e.amount)} • ${e.type} • ${e.cat}</div><div><button class="btn btn-outline small-btn" data-action="del-fin" data-id="${e.id}">Del</button></div></div>`).join('')) || '<div class="muted">No finance entries</div>';
    renderFinanceChart();

    // habits
    $('habits-list').innerHTML = state.habits.length ? state.habits.map(h=>`<div class="list-item"><div class="left"><strong>${h.title}</strong><div class="muted">${h.freq||'Daily'} • Streak: ${h.streak||0}</div></div><div><button class="btn btn-primary small-btn" data-action="toggle-habit" data-id="${h.id}">${h.doneToday? 'Done':'Mark'}</button><button class="btn btn-outline small-btn" data-action="del-habit" data-id="${h.id}">Del</button></div></div>`).join('') : '<div class="muted">No habits yet</div>';

    // tasks
    if(!state.tasks.length) $('tasks-list').innerHTML = '<div class="muted">No tasks yet</div>';
    else {
      const sorted = state.tasks.slice().sort((a,b)=> { if(!a.due) return 1; if(!b.due) return -1; return new Date(a.due)-new Date(b.due); });
      $('tasks-list').innerHTML = sorted.map(t=>`<div class="list-item"><div class="left"><strong>${t.title} ${t.done?'<span style="color:limegreen">(Done)</span>':''}</strong><div class="muted">${t.priority||'Medium'} • ${t.category||'General'} ${t.due ? '• due '+t.due : ''}</div></div><div><button class="btn btn-primary small-btn" data-action="toggle-task" data-id="${t.id}">${t.done?'Undo':'Done'}</button><button class="btn btn-outline small-btn" data-action="del-task" data-id="${t.id}">Del</button></div></div>`).join('');
    }

    // notes
    $('notes-list').innerHTML = state.notes.length ? state.notes.map(n=>`<div class="list-item"><div class="left"><strong>${n.title||'Untitled'}</strong><div class="muted">${n.color||''} • ${new Date(n.updated||n.created).toLocaleString()}</div></div><div><button class="btn btn-outline small-btn" data-action="open-note" data-id="${n.id}">Open</button><button class="btn btn-outline small-btn" data-action="del-note" data-id="${n.id}">Del</button></div></div>`).join('') : '<div class="muted">No notes yet</div>';

    // journal
    $('journal-list').innerHTML = state.journal.length ? state.journal.map(j=>`<div class="list-item"><div class="left"><strong>${new Date(j.t).toLocaleString()}</strong><div class="muted">Mood: ${j.mood||'—'} • ${j.text? (String(j.text).slice(0,120)+'...') : 'No text'}</div></div><div><button class="btn btn-outline small-btn" data-action="open-journal" data-id="${j.id}">Open</button><button class="btn btn-outline small-btn" data-action="del-journal" data-id="${j.id}">Del</button></div></div>`).join('') : '<div class="muted">No entries yet</div>';

    // timetable
    $('tt-list').innerHTML = state.timetable.length ? state.timetable.map(t=>`<div class="list-item"><div class="left"><strong>${t.name}</strong><div class="muted">${t.day} • ${t.time}</div></div><div><button class="btn btn-outline small-btn" data-action="del-tt" data-id="${t.id}">Del</button></div></div>`).join('') : '<div class="muted">No timetable entries</div>';

    // goals
    $('goals-list').innerHTML = state.goals.length ? state.goals.map(g=>`<div class="list-item"><div class="left"><strong>${g.title}</strong><div class="muted">${g.progress||0}/${g.target||0} • ${Math.round(((g.progress||0)/(g.target||1))*100)}%</div></div><div><button class="btn btn-outline small-btn" data-action="inc-goal" data-id="${g.id}">+Step</button></div></div>`).join('') : '<div class="muted">No goals</div>';

    // creator button visibility
    $('creator-btn').style.display = state._creator_tool_visible ? 'inline-block' : 'none';

    // back arrow visibility: show if history stack exists and current page isn't paywall
    const back = $('back-arrow');
    if(state.history && state.history.length > 1 && currentPage() !== 'paywall'){ back.classList.remove('hidden'); } else back.classList.add('hidden');

    applyThemeMode();
  }

  /* ---------------- Delegated click handlers for list buttons ---------------- */
  document.body.addEventListener('click', (ev)=>{
    const btn = ev.target.closest('button');
    if(!btn) return;
    const action = btn.dataset.action;
    const id = btn.dataset.id;
    const actid = btn.dataset.actid;
    // activity deletion
    if(action === 'del-activity' && actid){
      state.activity = state.activity.filter(a => a.id !== actid);
      persist(); return;
    }

    switch(action){
      case 'toggle-habit': { const i = idxById(state.habits,id); if(i>-1){ state.habits[i].doneToday = !state.habits[i].doneToday; if(state.habits[i].doneToday) state.habits[i].streak = (state.habits[i].streak||0)+1; state.activity.push({ id: uid('act'), t: now(), text:`Habit: ${state.habits[i].title} ${state.habits[i].doneToday? 'completed':'unchecked'}` }); persist(); } break; }
      case 'del-habit': { const i = idxById(state.habits,id); if(i>-1){ state.habits.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted habit' }); persist(); } break; }
      case 'toggle-task': { const i = idxById(state.tasks,id); if(i>-1){ state.tasks[i].done = !state.tasks[i].done; state.activity.push({ id: uid('act'), t: now(), text:`Task: ${state.tasks[i].title} ${state.tasks[i].done ? 'completed':'marked undone'}` }); persist(); } break; }
      case 'del-task': { const i = idxById(state.tasks,id); if(i>-1){ state.tasks.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted task' }); persist(); } break; }
      case 'open-note': { const i = idxById(state.notes,id); if(i>-1){ const n = state.notes[i]; const nt = prompt('Edit note title', n.title); if(nt===null) break; const nc = prompt('Edit note content', n.content||''); if(nc===null) break; n.title = nt; n.content = nc; n.updated = now(); state.activity.push({ id: uid('act'), t: now(), text:`Updated note: ${n.title}` }); persist(); } break; }
      case 'del-note': { const i = idxById(state.notes,id); if(i>-1){ state.notes.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted note' }); persist(); } break; }
      case 'open-journal': { const i = idxById(state.journal,id); if(i>-1){ const j = state.journal[i]; const nt = prompt('Edit entry', j.text||''); if(nt===null) break; const mood = prompt('Mood', j.mood||''); if(mood===null) break; j.text = nt; j.mood = mood; state.activity.push({ id: uid('act'), t: now(), text:'Updated journal entry' }); persist(); } break; }
      case 'del-journal': { const i = idxById(state.journal,id); if(i>-1){ state.journal.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted journal entry' }); persist(); } break; }
      case 'del-fin': { const i = idxById(state.finance.entries,id); if(i>-1){ state.finance.entries.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted finance entry' }); persist(); } break; }
      case 'del-tt': { const i = idxById(state.timetable,id); if(i>-1){ state.timetable.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted timetable entry' }); persist(); } break; }
      case 'inc-goal': { const i = idxById(state.goals,id); if(i>-1){ state.goals[i].progress = (state.goals[i].progress||0)+1; if(state.goals[i].progress >= state.goals[i].target) state.activity.push({ id: uid('act'), t: now(), text:`Goal completed: ${state.goals[i].title}` }); persist(); } break; }
    }
  });

  /* ---------------- Static event bindings ---------------- */
  $('pay-btn').addEventListener('click', ()=> {
    // If you want your dad to integrate Paystack: implement server that verifies the transaction, then call client endpoint to set state.pay.active = true and state.pay.expiry = <server provided expiry>.
    // Placeholder local simulation below:
    simulatePaymentLocal();
  });
  $('trial-btn').addEventListener('click', startTrialLocal);
  $('creator-btn').addEventListener('click', ()=> { const code = prompt('Enter creator passcode (local-only):'); if(code === 'CREATOR-UNLOCK-2025'){ state.pay.unlimited = true; state.pay.active = true; state.pay.expiry = null; state.activity.push({ id: uid('act'), t: now(), text:'Creator unlock - unlimited access (device)'}); persist(); alert('Creator unlocked: unlimited access on this device.'); } else alert('Wrong passcode.'); });

  // long-press logo for 10s to reveal creator button ONLY on this device
  (function(){
    const logo = $('logo'); let timer=null;
    logo.addEventListener('touchstart', ()=> timer = setTimeout(()=>{ state._creator_tool_visible = true; persist(); alert('Creator button revealed on this device'); }, 10000));
    logo.addEventListener('touchend', ()=> { if(timer) clearTimeout(timer); });
    logo.addEventListener('mousedown', ()=> timer = setTimeout(()=>{ state._creator_tool_visible = true; persist(); alert('Creator button revealed on this device'); }, 10000));
    logo.addEventListener('mouseup', ()=> { if(timer) clearTimeout(timer); });
  })();

  // name & quote persistence
  $('display-name').addEventListener('blur', (e)=> { state.settings.name = e.target.value; state.activity.push({ id: uid('act'), t: now(), text:`Updated display name: ${state.settings.name}` }); persist(); });
  $('settings-name').addEventListener('change', (e)=> { state.settings.name = e.target.value; persist(); });
  $('quote').addEventListener('blur', (e)=> { state.settings.quote = e.target.innerText.trim(); state.activity.push({ id: uid('act'), t: now(), text:`Updated motivational quote` }); persist(); });

  /* Task / Habit / Note / Journal / Finance / Timetable / Goals handlers */
  $('btn-new-task').addEventListener('click', ()=> {
    const title = prompt('Task title'); if(!title) return;
    const due = prompt('Due date (YYYY-MM-DD)','');
    const priority = prompt('Priority (Low/Medium/High)','Medium');
    const category = prompt('Category','Personal');
    const t = { id: uid('tsk'), title, due, priority, category, done:false };
    state.tasks.push(t);
    state.activity.push({ id: uid('act'), t: now(), text: `Added task: ${title}${due? ' • due '+due: ''}` });
    persist(); pushHistory('tasks'); show('tasks');
  });

  $('add-habit-btn').addEventListener('click', ()=> {
    const title = prompt('Habit title'); if(!title) return;
    const h = { id: uid('hab'), title, freq:'Daily', streak:0, doneToday:false };
    state.habits.push(h);
    state.activity.push({ id: uid('act'), t: now(), text: `Added habit: ${title}` });
    persist(); pushHistory('habits'); show('habits');
  });

  $('add-note-btn').addEventListener('click', ()=> {
    const title = prompt('Note title'); if(!title) return;
    const content = prompt('Note content','');
    state.notes.push({ id: uid('note'), title, content, created: now(), updated: now(), color:'', pinned:false });
    state.activity.push({ id: uid('act'), t: now(), text: `Added note: ${title}` });
    persist(); pushHistory('notes'); show('notes');
  });

  $('add-entry-btn').addEventListener('click', ()=> {
    const text = prompt('Journal entry text'); if(!text) return;
    const mood = prompt('Mood','');
    state.journal.push({ id: uid('j'), t: now(), text, mood });
    state.activity.push({ id: uid('act'), t: now(), text: 'Added journal entry' });
    persist(); pushHistory('journal'); show('journal');
  });

  $('save-health').addEventListener('click', ()=> {
    const foodRaw = $('food-input').value || '';
    const foodList = foodRaw.split('\n').map(s=>s.trim()).filter(Boolean);
    state.health = { water: Number($('water-input').value||0), sleep: Number($('sleep-input').value||0), steps: Number($('steps-input').value||0), food: foodList };
    // Add each food item to activity log as one entry
    if(foodList.length) state.activity.push({ id: uid('act'), t: now(), text: `Food logged: ${foodList.join(', ')}` });
    state.activity.push({ id: uid('act'), t: now(), text: 'Updated health' });
    persist(); pushHistory('health'); show('dashboard');
  });

  $('add-fin').addEventListener('click', ()=> {
    const desc = $('fin-desc').value; const amount = Number($('fin-amount').value||0); const type = $('fin-type').value; const cat = $('fin-cat').value;
    if(!desc || !amount) return alert('Provide description and amount');
    state.finance.entries.push({ id: uid('fin'), desc, amount, type, cat, t: now() });
    state.activity.push({ id: uid('act'), t: now(), text: `Added finance: ${desc} • ${formatMoney(amount)}` });
    persist(); pushHistory('finance'); show('finance');
  });

  $('add-tt').addEventListener('click', ()=> {
    const name = $('tt-name').value; const day = $('tt-day').value; const time = $('tt-time').value;
    if(!name) return alert('Name required');
    state.timetable.push({ id: uid('tt'), name, day, time });
    state.activity.push({ id: uid('act'), t: now(), text: `Added timetable: ${name}` });
    persist(); pushHistory('timetable'); show('timetable');
  });

  $('add-goal-btn').addEventListener('click', ()=> {
    const title = prompt('Goal title'); if(!title) return;
    const target = Number(prompt('Target steps (number)','3') || 1);
    state.goals.push({ id: uid('g'), title, target, progress:0 });
    state.activity.push({ id: uid('act'), t: now(), text: `Added goal: ${title}` });
    persist(); pushHistory('goals'); show('goals');
  });

  // navigation - always inside app (except paywall)
  $('open-settings').addEventListener('click', ()=> { pushHistory('settings'); show('settings'); });
  $('open-habits').addEventListener('click', ()=> { pushHistory('habits'); show('habits'); });
  $('open-health').addEventListener('click', ()=> { pushHistory('health'); show('health'); });
  $('open-finance').addEventListener('click', ()=> { pushHistory('finance'); show('finance'); });
  $('nav-habits').addEventListener('click', ()=> { pushHistory('habits'); show('habits'); });
  $('nav-tasks').addEventListener('click', ()=> { pushHistory('tasks'); show('tasks'); });
  $('nav-notes').addEventListener('click', ()=> { pushHistory('notes'); show('notes'); });

  // export / import / reset
  $('export-data').addEventListener('click', ()=> {
    const json = JSON.stringify(state, null, 2);
    try{
      const blob = new Blob([json], {type:'application/json'}); const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'lifetrack-backup.json'; a.click(); URL.revokeObjectURL(url);
      state.activity.push({ id: uid('act'), t: now(), text: 'Exported data' });
      persist();
    }catch(e){ prompt('Copy backup JSON', json); }
  });
  $('import-data').addEventListener('click', ()=> {
    const txt = prompt('Paste JSON backup here');
    if(!txt) return;
    try{ const obj = JSON.parse(txt); state = obj; save(state); alert('Imported. App will reload.'); location.reload(); }catch(e){ alert('Invalid JSON'); }
  });
  $('reset-data').addEventListener('click', ()=> {
    if(!confirm('Reset all app data? This will erase everything on this device.')) return;
    localStorage.removeItem(KEY); alert('Reset done — app will reload'); location.reload();
  });

  // Load 101 currencies (mix of real and placeholder codes)
  $('load-101').addEventListener('click', ()=> {
    if(!confirm('Load 101 currencies (list)?')) return;
    const list = [
      "USD","EUR","NGN","GBP","JPY","AUD","CAD","CHF","CNY","INR","BRL","ZAR","KRW","AED","SAR","RUB","HKD","SGD","MYR","THB",
      "NZD","DKK","SEK","NOK","ILS","PLN","TRY","MXN","IDR","VND","PHP","EGP","NGN","KES","GHS","MAD","TWD","CLP","COP","ARS",
      "PEN","UAH","HKD","QAR","OMR","KWD","BHD","LKR","BDT","PKR","IRR","IQD","NOK1","DZD","ANG","AWG","BSD","BBD","BZD","BMD",
      // filler placeholder currency codes up to 101
      "CUR061","CUR062","CUR063","CUR064","CUR065","CUR066","CUR067","CUR068","CUR069","CUR070","CUR071","CUR072","CUR073","CUR074","CUR075",
      "CUR076","CUR077","CUR078","CUR079","CUR080","CUR081","CUR082","CUR083","CUR084","CUR085","CUR086","CUR087","CUR088","CUR089","CUR090",
      "CUR091","CUR092","CUR093","CUR094","CUR095","CUR096","CUR097","CUR098","CUR099","CUR100","CUR101"
    ];
    $('currency-select').innerHTML = list.map(c=>`<option value="${c}">${c}</option>`).join('');
    state.settings.currency = $('currency-select').value;
    persist();
    alert('101 currencies loaded.');
  });

  // currency init small set
  (function initCurrency(){
    const list = ["USD","NGN","EUR","GBP","JPY","AED","CAD","AUD","CNY","INR"];
    $('currency-select').innerHTML = list.map(c=>`<option value="${c}">${c}</option>`).join('');
    $('currency-select').value = state.settings.currency || 'USD';
    $('currency-select').addEventListener('change', ()=> { state.settings.currency = $('currency-select').value; persist(); });
  })();

  // show/hide sections inside app
  function show(id){
    const sections = Array.from(document.querySelectorAll('section'));
    sections.forEach(s => s.style.display = (s.id === id) ? '' : 'none');
    // update history
    // pushHistory called where navigation originates
    persist();
  }

  // navigation history stack helpers
  function pushHistory(pageId){
    state.history = state.history || [];
    const last = state.history[state.history.length-1];
    if(last !== pageId) state.history.push(pageId);
    persist();
  }
  function popHistory(){
    if(!state.history || state.history.length<=1) return null;
    // pop current
    state.history.pop();
    const prev = state.history[state.history.length-1];
    persist();
    return prev;
  }
  function currentPage(){
    return (state.history && state.history.length) ? state.history[state.history.length-1] : null;
  }
  // back arrow click
  $('back-arrow').addEventListener('click', ()=>{
    const prev = popHistory();
    if(prev) show(prev);
  });

  // bind back arrow to navigation stack update when pages are opened via pushHistory
  // initial entry page logic
  function boot(){
    // show paywall unless user has access or creator/unlimited
    const haveAccess = (state.pay.active && state.pay.expiry && now() < state.pay.expiry) || (state.pay.trialExpires && now() < state.pay.trialExpires) || state.pay.unlimited || state.settings.creator;
    if(haveAccess){
      state.history = ['dashboard'];
      show('dashboard');
    } else {
      state.history = ['paywall'];
      show('paywall');
    }
    persist();
    renderAll();
  }

  /* ---------------- Notifications: local scheduled 3x/day ---------------- */
  function askNotificationPermission(){
    if(!('Notification' in window)) return false;
    if(Notification.permission === 'granted') { state.notifications.enabled = true; persist(); return true; }
    if(Notification.permission !== 'denied'){
      Notification.requestPermission().then(perm => {
        state.notifications.enabled = (perm === 'granted');
        persist();
      });
    }
    return Notification.permission === 'granted';
  }

  function showLocalMessage(title, body){
    if('Notification' in window && Notification.permission === 'granted'){
      try{ new Notification(title, { body }); }catch(e){ alert(`${title}\n\n${body}`); }
    } else {
      try{ alert(`${title}\n\n${body}`); }catch(e){}
    }
    state.activity.push({ id: uid('act'), t: now(), text: `${title} — ${body}` });
    persist();
  }

  function scheduleChecker(){
    if(!state.notifications.enabled) return;
    const nowDate = new Date(); const hm = nowDate.toTimeString().slice(0,5);
    state.notifications.times.forEach(slot => {
      if(hm === slot){
        const last = state.notifications.lastShown[slot] || 0;
        const lastDay = new Date(last).toDateString();
        if(lastDay !== nowDate.toDateString()){
          showLocalMessage('Come to LifeTrack — Plan • Track • Grow', 'Open LifeTrack-web: Plan, Track, Grow daily.');
          state.notifications.lastShown[slot] = now();
          save(state);
        }
      }
    });
  }
  // check every 60 seconds
  setInterval(scheduleChecker, 60*1000);

  // The theme-toggle button will also request notification permission as a quick access
  $('theme-toggle').addEventListener('click', ()=> {
    askNotificationPermission();
    alert('Notification permission requested (if supported). Messages will try to appear 3×/day at configured times while the app runs or when allowed.');
    // toggle light/dark for quick preview
    state.settings.theme = (state.settings.theme === 'light') ? 'default' : 'light';
    persist();
  });

  // export state globally for debugging (optional)
  window.LifeTrackState = state;
const enterBtn = document.getElementById('enter-lifetrack');
const paywallBtn = document.getElementById('go-paywall');

function hasAccess(){
  const p = state.pay, t = now();
  return (p.active && p.expiry && t < p.expiry) ||
         (p.trialExpires && t < p.trialExpires) ||
         p.unlimited || state.settings.creator;
}

setInterval(()=>{
  enterBtn.style.display = hasAccess() ? 'block' : 'none';
}, 500);

enterBtn.onclick = ()=>{
  state.history = ['dashboard'];
  persist(); show('dashboard');
};

paywallBtn.onclick = ()=>{
  state.history = ['paywall'];
  persist(); show('paywall');
};
  boot();
}); /* DOMContentLoaded end */
</script>
</body>
</html><!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>LifeTrack — Plan • Track • Grow</title>

<!-- Chart.js for finance charts (optional) -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
:root{
  --bg:#05050b; --card:#0f0f16; --primary:#6f3cff; --accent:#b49bff; --white:#ffffff; --muted:rgba(255,255,255,0.78); --glass: rgba(255,255,255,0.03);
  --max-width:1180px;
}

/* white-mode base */
.light-theme {
  --bg:#f8f8fb; --card:#ffffff; --primary:#6f3cff; --accent:#caaaff; --white:#0b0b0b; --muted:rgba(0,0,0,0.7); --glass: rgba(0,0,0,0.03);
}

/* Additional AMOLED color modes applied to body for full-app theming */
.mode-amethyst { --primary: #7a4bff; --accent:#c7b0ff; }
.mode-rose { --primary: #ff6fb5; --accent:#ffb8e0; }
.mode-brown { --primary: #b6764c; --accent:#d9b79a; }
.mode-gold  { --primary: #d4a017; --accent:#f1d07b; }
.mode-green { --primary: #22c55e; --accent:#9ef4b4; }
.mode-red   { --primary: #ff4d6d; --accent:#ff9aa8; }
.mode-blue  { --primary: #2fb0ff; --accent:#9fe6ff; }
.mode-yellow{ --primary: #ffd24d; --accent:#ffe99a; }

*{box-sizing:border-box;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial;}
html,body{height:100%;margin:0;background:linear-gradient(180deg,var(--bg),#000);color:var(--white);padding:12px;display:flex;justify-content:center;}
.app{width:100%;max-width:var(--max-width);margin:0 auto;padding-bottom:40px;min-height:100vh;}

/* Header */
.header{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:12px;}
.logo{display:flex;align-items:center;gap:12px;padding:10px;border-radius:12px;background:linear-gradient(90deg,var(--primary),#2b0064);box-shadow:0 8px 30px rgba(0,0,0,0.35);cursor:pointer;user-select:none;flex:1;min-width:0}
.logo-left{display:flex;align-items:center;gap:10px;min-width:0}
.logo .logo-text{font-weight:800;color:var(--white);width:48px;height:48px;border-radius:10px;display:grid;place-items:center;flex:0 0 auto}
.logo .brand{min-width:0}
.logo .brand .title{font-weight:800;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.logo .brand .motto{font-size:0.86rem;margin-top:2px;color:var(--white);opacity:0.95}

/* Header right */
.header-right{display:flex;gap:10px;align-items:center;flex:0 0 auto}
.icon-btn{padding:8px;border-radius:10px;background:transparent;border:1px solid rgba(255,255,255,0.06);cursor:pointer}
.btn{padding:10px 14px;border-radius:10px;border:0;cursor:pointer;font-weight:700;white-space:nowrap}
.btn-primary{background:linear-gradient(90deg,var(--primary),var(--accent));color:var(--white)}
.btn-muted{background:rgba(255,255,255,0.04);color:var(--white)}
.btn-outline{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--white)}
.small-btn{padding:6px 8px;font-size:0.9rem}

/* Cards & grid */
.card{background:linear-gradient(180deg,var(--card),rgba(0,0,0,0.06));padding:12px;border-radius:14px;box-shadow:0 6px 20px rgba(0,0,0,0.45);margin-bottom:12px;width:100%}
.grid{display:grid;grid-template-columns:1fr 360px;gap:14px}
@media(max-width:1100px){ .grid{grid-template-columns:1fr 320px} }
@media(max-width:900px){ .grid{grid-template-columns:1fr} }

.muted{color:var(--muted)}
.row{display:flex;gap:8px;flex-wrap:wrap}
.row-between{display:flex;justify-content:space-between;align-items:center}
.quick-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:8px}
.quick{background:var(--glass);padding:14px;border-radius:10px;text-align:center;cursor:pointer}
.progress-row{display:flex;gap:12px;align-items:center;margin-top:12px;flex-wrap:wrap}
.ring{width:66px;height:66px;border-radius:999px;display:grid;place-items:center;background:conic-gradient(var(--primary) 0%, rgba(255,255,255,0.06) 0%);font-weight:800}
.quote{min-height:44px;padding:8px;margin-top:8px;border-radius:8px;background:rgba(255,255,255,0.02);outline:none;overflow:auto}
.scroll-list{max-height:420px;overflow:auto;margin-top:10px;display:flex;flex-direction:column;gap:8px}
.list-item{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:8px;background:var(--glass);align-items:flex-start}
.list-item .left{max-width:78%;overflow-wrap:anywhere;word-break:break-word;white-space:normal}
.badge{padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.04);font-weight:800;font-size:0.85rem}
.input,select,textarea{width:100%;padding:10px;border-radius:10px;border:0;background:rgba(255,255,255,0.03);color:var(--white);margin-top:8px}
.small-select{width:160px;padding:8px}
.footer{margin-top:14px;text-align:center;color:rgba(255,255,255,0.45);font-size:0.85rem;}

/* Back arrow fixed bottom-left */
#back-arrow{position:fixed;left:12px;bottom:18px;z-index:9999;border-radius:12px;padding:8px 10px;background:rgba(0,0,0,0.45);backdrop-filter:blur(6px);cursor:pointer}
#back-arrow.hidden{display:none}

/* ensure large numbers/text wrap vertically so full-screen view is used */
.full-display{width:100%;display:block;word-break:break-word;overflow-wrap:anywhere;white-space:normal}

/* adapt to extra wide screens */
@media(min-width:1400px){ :root{ --max-width:1400px } }

/* small touches */
button:active{transform:translateY(1px)}
</style>
</head>
<body>
<div class="app" id="app-root">
  <header class="header">
    <div class="logo" id="logo" aria-label="LifeTrack logo">
      <div class="logo-left">
        <div class="logo-text">LT</div>
        <div class="brand">
          <div class="title">LifeTrack</div>
          <div class="motto">Plan • Track • Grow</div>
        </div>
      </div>
    </div>

    <div class="header-right">
      <!-- replaced moon icon with 💪 -->
      <button id="theme-toggle" class="icon-btn" aria-label="Toggle theme">💪</button>
      <button id="open-settings" class="btn btn-outline small-btn">Settings</button>
    </div>
  </header>

  <main id="main-wrap">
    <!-- PAYWALL -->
    <section id="paywall" class="card">
      <h2>Welcome to LifeTrack</h2>
      <p id="pay-sub" class="muted">Organize habits, Tasks, Goals, Finance and Wellness--Offline web app • Age 12+ • PG for 11 years below.</p>

      <div id="trial-info" class="muted small"></div>

      <div class="row" style="margin-top:10px;">
        <button class="btn btn-primary" id="pay-btn">Free Full Access for 31 Days</button>
        <button class="btn btn-muted" id="trial-btn"></button>
        <button class="btn btn-outline" id="creator-btn" style="display:none">CREATOR UNLOCK</button>
      </div>

<div style="max-width:720px;margin:auto;font-family:Arial,sans-serif">

<h3>🌏 JOHN’S TECH – Global Support and Donations</h3>
Thank you for supporting JOHN’S TECH.
By contributing, you are not just donating — you are helping build LifeTrack to perfection and the foundation for 150+ apps, websites, and platforms designed to impact millions to billions of lives globally.

We are currently in an early-stage execution phase.

🔒 For safety, donate only via links posted on this web. Do not trust reposts with edited links.

Your support directly funds:

• Product development (LifeTrack & JOHN’S TECH projects)
• Infrastructure & tools
• Team expansion
• Scaling execution capacity.

Every contribution helps move this vision from execution into real global impact.

💳 HOW TO SUPPORT (SAFE & TRANSPARENT)

🌍 USD Donations – Paystack (Individual Account)

🔁 Each payment button can be pressed to donate and used multiple times. You can support more than once if you want.

Click a button to pay the fixed amount securely via Paystack. You do not need to enter any amount — it is pre-fixed per tier.

<div style="display:flex;flex-wrap:wrap;gap:8px">
<a href="https://paystack.shop/pay/2ozjp-yftl"><button>$5 – Support LifeTrack & JOHN’S TECH</button></a>
<a href="https://paystack.shop/pay/snugzoo-nq"><button>$10 – Boost infrastructure & essential tools</button></a>
<a href="https://paystack.shop/pay/25ekg-up6u"><button>$25 – Help expand execution capacity</button></a>
<a href="https://paystack.shop/pay/taiyfonhtn"><button>$50 – Fuel scaling and consistent development</button></a>
<a href="https://paystack.shop/pay/bx0csbh9es"><button>$100 – Major contribution to LifeTrack & JOHN’S TECH platforms</button></a>
<a href="https://paystack.shop/pay/cqcju11i7c"><button>$150 – Strong support accelerating global execution</button></a>
<a href="https://paystack.shop/pay/36yj-lrq2c"><button>$250 – Foundational support for large-scale global growth</button></a>
<a href="https://paystack.shop/pay/hqbcrx6hfi"><button>$550 – Premium support for LifeTrack & JOHN’S TECH growth</button></a>
<a href="https://paystack.shop/pay/p-67lqptif"><button>$850 – Ultra support for LifeTrack & global impact</button></a>
<a href="https://paystack.shop/pay/t9vnqc35ui"><button>$1,000 💎 Visionary Supporter – Lead the way in scaling LifeTrack & JOHN’S TECH globally</button></a>
</div>

<p><small>⚠️ $1,000 is the highest safe donation for an individual Paystack account. Larger donations can be accepted once our business account is ready.
</small></p>

<h4>🇳🇬 NGN Donations (OPay tier 3 individual account)
🔁 You can support more than once via bank transfer if you want.</h4>
<p>₦5k – Support LifeTrack & JOHN’S TECH projects • ₦25k – Boost infrastructure & essential tools • ₦50k – Help expand execution capacity • ₦100k – Fuel scaling and consistent development • ₦500k – Major contribution to LifeTrack & JOHN’S TECH platforms • ₦1M – Strong support accelerating global execution • ₦5M – 💎 Visionary Supporter – Lead the way in scaling LifeTrack & JOHN’S TECH globally
 </p>

<p>Bank Details (NGN Donations):

<b>Account Name:</b> Adedeji Eyitayo Abass<br>
<b>Bank:</b> OPay Microfinance Bank<br>
<b>Account Number:</b> <span id="ngn">7054983769</span>
<button onclick="navigator.clipboard.writeText('7054983769')">Copy</button>
</p>
⚠️ Some transfers may be limited by daily bank thresholds. If a transfer fails, is declined, or returned, please try again the next day.
<p><small>
📌 IMPORTANT NOTICE

• All donations are non-refundable

• Funds are used strictly for product development and scaling

• JOHN’S TECH is CAC-registered, and our business account is in progress to securely handle higher-volume funding.

🙏 Your support is deeply and greatly appreciated.
You are directly contributing to building LifeTrack and over 150+ innovative solutions aimed at solving real-world problems globally.

💡Join us now by supporting us and be part of creating long-term global impact.
</small></p>

</div>

      <label class="muted small" style="display:block;margin-top:10px;">Your display name (Type now or after unlocking):</label>
      <input id="display-name" class="input" placeholder="Type your name..." />

    </section>

    <!-- DASHBOARD -->
    <section id="dashboard" class="card" style="display:none;">
      <div class="grid">
        <div>
          <div class="card">
            <div class="row-between">
              <div>
                <div id="greet-line" style="font-weight:800;font-size:1.05rem">Welcome</div>
                <div id="greet-sub" class="muted">Track your day — you got this.</div>
              </div>
              <div id="trial-badge" class="badge"></div>
            </div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Quick Shortcuts</strong>
              <button class="btn btn-outline" id="btn-new-task">+ Task</button>
            </div>

            <div class="quick-grid">
              <div class="quick" id="nav-habits">Habits</div>
              <div class="quick" id="nav-tasks">Tasks</div>
              <div class="quick" id="nav-notes">Notes</div>
            </div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Daily Progress</strong>
              <small class="muted">Today • <span id="today-date"></span></small>
            </div>

            <div class="progress-row">
              <div class="ring" id="progress-ring"><div id="progress-pct">0%</div></div>
              <div>
                <div class="muted">Habits Complete</div>
                <div id="progress-text" style="font-weight:800">0 of 0</div>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Motivational Quote</strong>
              <small class="muted">Tap to edit</small>
            </div>
            <div id="quote" contenteditable class="quote" aria-label="Motivational quote">You are building your future — one small habit at a time.</div>
          </div>

        </div>

        <aside>
          <div class="card">
            <strong>Calendar / Activity Log</strong>
            <div id="activity-log" class="scroll-list"></div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Health Snapshot</strong><small class="muted">Weekly</small>
            </div>
            <div id="health-summary" class="muted full-display">Water: 0 • Sleep: 0 • Steps: 0</div>
          </div>

          <div class="card">
            <div class="row-between">
              <strong>Finance Quick View</strong>
              <small id="currency-label" class="muted">USD</small>
            </div>
            <div id="finance-summary" class="muted full-display">Expenses: 0 • Income: 0</div>
          </div>
        </aside>
      </div>

      <div class="card">
        <div class="row-between">
          <strong>Navigation</strong>
          <div>
            <button class="btn btn-outline" id="open-habits">Open Habits</button>
            <button class="btn btn-outline" id="open-health">Open Health</button>
            <button class="btn btn-outline" id="open-finance">Open Finance</button>
          </div>
        </div>
      </div>
    </section>

    <!-- HABITS -->
    <section id="habits" class="card" style="display:none;">
      <div class="row-between">
        <strong>Habit Tracker</strong>
        <button class="btn btn-primary" id="add-habit-btn">+ Add Habit</button>
      </div>
      <div id="habits-list" class="scroll-list"></div>
    </section>

    <!-- TASKS -->
    <section id="tasks" class="card" style="display:none;">
      <div class="row-between">
        <strong>Tasks</strong>
        <button class="btn btn-primary" id="add-task-btn">+ New Task</button>
      </div>
      <input id="task-search" class="input" placeholder="Search tasks..." />
      <div id="tasks-list" class="scroll-list"></div>
    </section>

    <!-- NOTES -->
    <section id="notes" class="card" style="display:none;">
      <div class="row-between">
        <strong>Notes</strong>
        <button class="btn btn-primary" id="add-note-btn">+ New Note</button>
      </div>
      <div id="notes-list" class="scroll-list"></div>
    </section>

    <!-- JOURNAL -->
    <section id="journal" class="card" style="display:none;">
      <div class="row-between">
        <strong>Journal / Diary</strong>
        <button class="btn btn-primary" id="add-entry-btn">+ New Entry</button>
      </div>
      <div id="journal-list" class="scroll-list"></div>
    </section>

    <!-- HEALTH -->
    <section id="health" class="card" style="display:none;">
      <strong>Health & Wellness</strong>
      <label>Water intake (cups)</label>
      <input id="water-input" class="input" type="number" min="0" />
      <label>Sleep hours</label>
      <input id="sleep-input" class="input" type="number" min="0" step="0.5" />
      <label>Steps (manual)</label>
      <input id="steps-input" class="input" type="number" min="0" />
      <label>Food intake (list today's meals)</label>
      <textarea id="food-input" class="input" placeholder="Write meals eaten today, one per line..."></textarea>
      <button class="btn btn-primary" id="save-health">Save</button>
    </section>

    <!-- FINANCE -->
    <section id="finance" class="card" style="display:none;">
      <div class="row-between">
        <strong>Finance & Expense Tracker</strong>
        <select id="currency-select" class="input small-select" aria-label="Select currency"></select>
      </div>
      <input id="fin-desc" class="input" placeholder="Description" />
      <input id="fin-amount" class="input" type="number" placeholder="Amount" />
      <select id="fin-type" class="input"><option value="expense">Expense</option><option value="income">Income</option></select>
      <select id="fin-cat" class="input"><option>Food</option><option>Transport</option><option>School</option><option>Personal</option><option>Business</option><option>Misc</option></select>
      <button class="btn btn-primary" id="add-fin">Add</button>

      <div class="card slim" id="fin-chart-wrap" style="margin-top:12px;">
        <canvas id="fin-chart" style="width:100%;height:160px"></canvas>
        <div id="fin-chart-fallback" class="muted" style="display:none"></div>
      </div>

      <div id="fin-list" class="scroll-list"></div>
      <div style="margin-top:8px" class="muted small">
        <button id="load-101" class="btn btn-outline small-btn">Load 101 currencies</button>
      </div>
    </section>

    <!-- TIMETABLE -->
    <section id="timetable" class="card" style="display:none;">
      <strong>Timetable / Daily Planner</strong>
      <input id="tt-name" class="input" placeholder="Subject or activity" />
      <input id="tt-day" class="input" placeholder="Days (e.g. Mon,Wed)" />
      <input id="tt-time" class="input" placeholder="Time (e.g. 10:00 - 11:00)" />
      <button class="btn btn-primary" id="add-tt">Add</button>
      <div id="tt-list" class="scroll-list"></div>
    </section>

    <!-- GOALS -->
    <section id="goals" class="card" style="display:none;">
      <div class="row-between">
        <strong>Life Goals</strong>
        <button class="btn btn-primary" id="add-goal-btn">+ Add Goal</button>
      </div>
      <div id="goals-list" class="scroll-list"></div>
    </section>

    <!-- SETTINGS -->
    <section id="settings" class="card" style="display:none;">
      <strong>Settings</strong>
      <label>Edit display name</label>
      <input id="settings-name" class="input" />
      <label>Theme / Mode</label>
      <select id="mode-select" class="input">
        <option value="default">AMOLED (default)</option>
        <option value="light">White Mode</option>
        <option value="amethyst">AMOLED Deep Light Purple</option>
        <option value="rose">AMOLED Deep Light Pink</option>
        <option value="brown">AMOLED Deep Light Brown</option>
        <option value="gold">AMOLED Deep Light Gold</option>
        <option value="green">AMOLED Deep Light Green</option>
        <option value="red">AMOLED Deep Light Red</option>
        <option value="blue">AMOLED Deep Light Blue</option>
        <option value="yellow">AMOLED Deep Light Yellow</option>
      </select>

      <div style="margin-top:12px" class="muted small">
        
      </div>

      <div style="margin-top:10px">
        <button class="btn btn-outline" id="export-data"></button>
        <button class="btn btn-outline" id="import-data"></button>
        <button class="btn btn-outline" id="reset-data">Reset all app data</button>
      </div>
    </section>

  </main>

  <!-- Footer: appears on all pages -->
  <footer class="footer">LifeTrack • Offline web app • Data stored locally • Built for 12+ • PG for 11 years below • Created by JOHN'S TECH Company</footer>
</div>

<!-- Back arrow -->
<div id="back-arrow" class="hidden" title="Back">← Back</div>
<button id="enter-lifetrack" style="
  position:fixed;right:14px;bottom:18px;z-index:9999;
  display:none;padding:12px 16px;border-radius:14px;
  border:0;font-weight:800;
  background:linear-gradient(90deg,var(--primary),var(--accent));
  color:var(--white);cursor:pointer;">
  Enter LifeTrack →
</button>

<button id="go-paywall" style="
  position:fixed;left:14px;top:50%;transform:translateY(-50%);
  z-index:9999;padding:10px 12px;border-radius:14px;
  border:1px solid rgba(255,255,255,0.2);
  background:rgba(0,0,0,0.45);color:var(--white);cursor:pointer;">
  ← Support us
</button>
<script>
/* Final LifeTrack app single-file v FINAL
   - Frontend-only
   - No live payment backend (safe placeholder only)
   - 101 currencies option
   - Creator unlock local-only (10s long-press)
   - Back navigation stack
   - Full-screen handling for long text/numbers
   - Activity deletions
   - 3x daily local messages via Notification API + fallback
*/

document.addEventListener('DOMContentLoaded', ()=>{
  const KEY = 'lifetrack_final_user';
  function load(){ try{ return JSON.parse(localStorage.getItem(KEY)||'{}') }catch(e){ return {}; } }
  function save(s){ localStorage.setItem(KEY, JSON.stringify(s)); }
  let state = load();
  if(!state || typeof state !== 'object') state = {};
  // defaults
  state.settings = state.settings || { name:'', theme:'default', currency:'USD', creator:false, quote:'You are building your future — one small habit at a time.' };
  state.pay = state.pay || { active:false, expiry:null, trialExpires:null, trialUsed:false, unlimited:false };
  state.habits = state.habits || [];
  state.tasks = state.tasks || [];
  state.notes = state.notes || [];
  state.journal = state.journal || [];
  state.finance = state.finance || { entries:[] };
  state.timetable = state.timetable || [];
  state.goals = state.goals || [];
  state.activity = state.activity || [];
  state.history = state.history || []; // navigation history stack
  state._creator_tool_visible = state._creator_tool_visible || false;
  state.notifications = state.notifications || { enabled:false, times: ['09:00','13:00','18:00'], lastShown: {} };

  const uid = (p='id') => `${p}_${Date.now()}_${Math.floor(Math.random()*9999)}`;
  const now = ()=> Date.now();
  const idxById = (arr,id) => arr.findIndex(x=>x.id===id);
  const $ = id => document.getElementById(id);

  /* ---------------- Theme / Mode applied to body (app base) ---------------- */
  function applyThemeMode(){
    // clear
    document.body.classList.remove('light-theme','mode-amethyst','mode-rose','mode-brown','mode-gold','mode-green','mode-red','mode-blue','mode-yellow');
    const mode = state.settings.theme || 'default';
    if(mode === 'light') document.body.classList.add('light-theme');
    else if(mode === 'amethyst') document.body.classList.add('mode-amethyst','light-theme');
    else if(mode === 'rose') document.body.classList.add('mode-rose','light-theme');
    else if(mode === 'brown') document.body.classList.add('mode-brown','light-theme');
    else if(mode === 'gold') document.body.classList.add('mode-gold','light-theme');
    else if(mode === 'green') document.body.classList.add('mode-green','light-theme');
    else if(mode === 'red') document.body.classList.add('mode-red','light-theme');
    else if(mode === 'blue') document.body.classList.add('mode-blue','light-theme');
    else if(mode === 'yellow') document.body.classList.add('mode-yellow','light-theme');
    $('mode-select').value = state.settings.theme || 'default';
  }
  $('mode-select').addEventListener('change', (e)=> { state.settings.theme = e.target.value; persist(); });

  /* ---------------- Save & render ---------------- */
  function persist(){ save(state); renderAll(); }

  function formatMoney(amount){
    try{ return new Intl.NumberFormat(undefined,{style:'currency',currency: state.settings.currency||'USD'}).format(amount); }catch(e){ return (state.settings.currency||'') + ' ' + Number(amount||0).toFixed(2); }
  }

  /* ---------------- Payment UI and countdown ---------------- */
  function updatePaymentUI(){
    const p = state.pay;
    const badge = $('trial-badge');
    const info = $('trial-info');
    // expired checks
    const nowT = now();
    let expired = false, trialExpired=false;
    if(p.expiry && !p.unlimited) expired = nowT > p.expiry;
    if(p.trialExpires) trialExpired = nowT > p.trialExpires;

    if(p.unlimited){
      badge.innerText = `Creator • Unlimited`;
      info.innerText = `Creator access — unlimited (device)`;
      return;
    }

    if(p.active && !expired){
      // show countdown timer with d:h:m:s:ms
      badge.innerText = `Active • counting...`;
      // info text will be dynamic via displayCountdown()
    } else {
      if(expired){ p.active=false; p.expiry=null; }
      badge.innerText = (p.trialExpires && !trialExpired) ? `Trial • counting...` : 'Locked';
      info.innerText = (p.trialExpires && !trialExpired) ? `Free trial until ${new Date(p.trialExpires).toLocaleString()}` : 'Locked — please pay to unlock for 31 days.';
    }
  }

  function displayCountdown(){
    const info = $('trial-info');
    const p = state.pay;
    const nowT = now();
    if(p.unlimited){
      info.innerText = 'Creator access — unlimited on this device';
      return;
    }
    if(p.active && p.expiry){
      const diff = p.expiry - nowT;
      if(diff <= 0){ p.active=false; p.expiry=null; persist(); return; }
      const d = Math.floor(diff/ (1000*60*60*24));
      const h = Math.floor((diff % (1000*60*60*24))/(1000*60*60));
      const m = Math.floor((diff % (1000*60*60))/(1000*60));
      const s = Math.floor((diff% (1000*60))/1000);
      const ms = diff % 1000;
      info.innerText = `Subscription active — ${d}d ${h}h ${m}m ${s}s ${ms}ms remaining`;
    } else if(p.trialExpires){
      const diff = p.trialExpires - nowT;
      if(diff <=0){ p.trialExpires=null; persist(); return; }
      const d = Math.floor(diff/ (1000*60*60*24));
      const h = Math.floor((diff % (1000*60*60*24))/(1000*60*60));
      const m = Math.floor((diff % (1000*60*60))/(1000*60));
      const s = Math.floor((diff% (1000*60))/1000);
      const ms = diff % 1000;
      info.innerText = `Free trial — ${d}d ${h}h ${m}m ${s}s ${ms}ms remaining`;
    } else {
      info.innerText = 'Locked — please pay to unlock for 31 days.';
    }
  }

  // 30 times per second to show ms
  setInterval(()=>{ displayCountdown(); updatePaymentUI(); }, 33);

  function simulatePaymentLocal(){
    if(!confirm('Simulate payment of $10 (local demo)?')) return alert('Payment cancelled');
    state.pay.active = true;
    state.pay.expiry = now() + 31*24*60*60*1000;
    state.pay.trialUsed = true;
    state.activity.push({ id: uid('act'), t: now(), text: 'Simulated payment $10 — 31 days access' });
    persist();
    alert('Simulated payment success. Subscription active locally for 31 days.');
  }

  function startTrialLocal(){
    if(state.pay.trialUsed) return alert('Trial already used on this device.');
    state.pay.trialExpires = now() + 3*24*60*60*1000;
    state.pay.trialUsed = true;
    state.activity.push({ id: uid('act'), t: now(), text: '3-Days Free Trial started' });
    persist();
    alert('3-Days Free Trial activated (local).');
  }

  /* ---------------- Render lists and UI ---------------- */
  function renderFinanceChart(){
    const canvas = $('fin-chart'), fallback = $('fin-chart-fallback');
    try{
      if(typeof Chart === 'undefined') throw new Error('Chart missing');
      const entries = state.finance.entries || [];
      const cats = {};
      entries.forEach(e=> cats[e.cat||'Other'] = (cats[e.cat||'Other']||0) + Number(e.amount||0));
      const labels = Object.keys(cats), data = Object.values(cats);
      if(window._ftChart) window._ftChart.destroy();
      window._ftChart = new Chart(canvas.getContext('2d'), { type:'pie', data:{ labels, datasets:[{data}] }, options:{plugins:{legend:{display:true}}} });
      canvas.style.display=''; fallback.style.display='none';
    }catch(err){
      canvas.style.display='none';
      const entries = state.finance.entries || [];
      const total = entries.reduce((s,e)=>s+Number(e.amount||0),0);
      fallback.style.display=''; fallback.innerText = `Finance: ${entries.length} entries • Total: ${formatMoney(total)} (chart unavailable)`;
    }
  }

  function renderAll(){
    // basic
    $('display-name').value = state.settings.name || '';
    $('settings-name').value = state.settings.name || '';
    $('today-date').innerText = new Date().toLocaleString();
    $('quote').innerText = state.settings.quote || '';

    // greeting
    const name = state.settings.name || 'Friend';
    $('greet-line').innerText = (state.pay.active || state.settings.creator || state.pay.unlimited) ? `Welcome ${name}` : `Welcome ${name} — please unlock`;
    updatePaymentUI();

    // progress
    const completed = state.habits.filter(h=>h.doneToday).length;
    const pct = state.habits.length ? Math.round(completed/state.habits.length*100) : 0;
    $('progress-pct').innerText = pct + '%';
    $('progress-ring').style.background = `conic-gradient(var(--primary) ${pct}%, rgba(255,255,255,0.06) ${pct}%)`;
    $('progress-text').innerText = `${completed} of ${state.habits.length}`;

    // activity log (reverse chrono) with Del button
    $('activity-log').innerHTML = (state.activity.slice().reverse().map(a=>{
      return `<div class="list-item"><div class="left"><strong style="font-size:0.9rem">${new Date(a.t).toLocaleString()}</strong><div class="muted">${a.text}</div></div><div><button class="btn btn-outline small-btn" data-action="del-activity" data-actid="${a.id}">Del</button></div></div>`;
    }).join('')) || '<div class="muted">No activity yet</div>';

    // health
    const h = state.health || {}; $('health-summary').innerText = `Water: ${h.water||0} • Sleep: ${h.sleep||0} • Steps: ${h.steps||0}${h.food? ' • Food: '+ (Array.isArray(h.food)? h.food.join(', '): h.food):''}`;

    // finance summary & list
    const entries = state.finance.entries || [];
    const expenses = entries.filter(e=>e.type==='expense').reduce((s,e)=>s+Number(e.amount||0),0);
    const income = entries.filter(e=>e.type==='income').reduce((s,e)=>s+Number(e.amount||0),0);
    $('currency-label').innerText = state.settings.currency || 'USD';
    $('finance-summary').innerText = `Expenses: ${formatMoney(expenses)} • Income: ${formatMoney(income)}`;
    $('fin-list').innerHTML = (entries.slice().reverse().map(e=>`<div class="list-item"><div class="left">${e.desc} • ${formatMoney(e.amount)} • ${e.type} • ${e.cat}</div><div><button class="btn btn-outline small-btn" data-action="del-fin" data-id="${e.id}">Del</button></div></div>`).join('')) || '<div class="muted">No finance entries</div>';
    renderFinanceChart();

    // habits
    $('habits-list').innerHTML = state.habits.length ? state.habits.map(h=>`<div class="list-item"><div class="left"><strong>${h.title}</strong><div class="muted">${h.freq||'Daily'} • Streak: ${h.streak||0}</div></div><div><button class="btn btn-primary small-btn" data-action="toggle-habit" data-id="${h.id}">${h.doneToday? 'Done':'Mark'}</button><button class="btn btn-outline small-btn" data-action="del-habit" data-id="${h.id}">Del</button></div></div>`).join('') : '<div class="muted">No habits yet</div>';

    // tasks
    if(!state.tasks.length) $('tasks-list').innerHTML = '<div class="muted">No tasks yet</div>';
    else {
      const sorted = state.tasks.slice().sort((a,b)=> { if(!a.due) return 1; if(!b.due) return -1; return new Date(a.due)-new Date(b.due); });
      $('tasks-list').innerHTML = sorted.map(t=>`<div class="list-item"><div class="left"><strong>${t.title} ${t.done?'<span style="color:limegreen">(Done)</span>':''}</strong><div class="muted">${t.priority||'Medium'} • ${t.category||'General'} ${t.due ? '• due '+t.due : ''}</div></div><div><button class="btn btn-primary small-btn" data-action="toggle-task" data-id="${t.id}">${t.done?'Undo':'Done'}</button><button class="btn btn-outline small-btn" data-action="del-task" data-id="${t.id}">Del</button></div></div>`).join('');
    }

    // notes
    $('notes-list').innerHTML = state.notes.length ? state.notes.map(n=>`<div class="list-item"><div class="left"><strong>${n.title||'Untitled'}</strong><div class="muted">${n.color||''} • ${new Date(n.updated||n.created).toLocaleString()}</div></div><div><button class="btn btn-outline small-btn" data-action="open-note" data-id="${n.id}">Open</button><button class="btn btn-outline small-btn" data-action="del-note" data-id="${n.id}">Del</button></div></div>`).join('') : '<div class="muted">No notes yet</div>';

    // journal
    $('journal-list').innerHTML = state.journal.length ? state.journal.map(j=>`<div class="list-item"><div class="left"><strong>${new Date(j.t).toLocaleString()}</strong><div class="muted">Mood: ${j.mood||'—'} • ${j.text? (String(j.text).slice(0,120)+'...') : 'No text'}</div></div><div><button class="btn btn-outline small-btn" data-action="open-journal" data-id="${j.id}">Open</button><button class="btn btn-outline small-btn" data-action="del-journal" data-id="${j.id}">Del</button></div></div>`).join('') : '<div class="muted">No entries yet</div>';

    // timetable
    $('tt-list').innerHTML = state.timetable.length ? state.timetable.map(t=>`<div class="list-item"><div class="left"><strong>${t.name}</strong><div class="muted">${t.day} • ${t.time}</div></div><div><button class="btn btn-outline small-btn" data-action="del-tt" data-id="${t.id}">Del</button></div></div>`).join('') : '<div class="muted">No timetable entries</div>';

    // goals
    $('goals-list').innerHTML = state.goals.length ? state.goals.map(g=>`<div class="list-item"><div class="left"><strong>${g.title}</strong><div class="muted">${g.progress||0}/${g.target||0} • ${Math.round(((g.progress||0)/(g.target||1))*100)}%</div></div><div><button class="btn btn-outline small-btn" data-action="inc-goal" data-id="${g.id}">+Step</button></div></div>`).join('') : '<div class="muted">No goals</div>';

    // creator button visibility
    $('creator-btn').style.display = state._creator_tool_visible ? 'inline-block' : 'none';

    // back arrow visibility: show if history stack exists and current page isn't paywall
    const back = $('back-arrow');
    if(state.history && state.history.length > 1 && currentPage() !== 'paywall'){ back.classList.remove('hidden'); } else back.classList.add('hidden');

    applyThemeMode();
  }

  /* ---------------- Delegated click handlers for list buttons ---------------- */
  document.body.addEventListener('click', (ev)=>{
    const btn = ev.target.closest('button');
    if(!btn) return;
    const action = btn.dataset.action;
    const id = btn.dataset.id;
    const actid = btn.dataset.actid;
    // activity deletion
    if(action === 'del-activity' && actid){
      state.activity = state.activity.filter(a => a.id !== actid);
      persist(); return;
    }

    switch(action){
      case 'toggle-habit': { const i = idxById(state.habits,id); if(i>-1){ state.habits[i].doneToday = !state.habits[i].doneToday; if(state.habits[i].doneToday) state.habits[i].streak = (state.habits[i].streak||0)+1; state.activity.push({ id: uid('act'), t: now(), text:`Habit: ${state.habits[i].title} ${state.habits[i].doneToday? 'completed':'unchecked'}` }); persist(); } break; }
      case 'del-habit': { const i = idxById(state.habits,id); if(i>-1){ state.habits.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted habit' }); persist(); } break; }
      case 'toggle-task': { const i = idxById(state.tasks,id); if(i>-1){ state.tasks[i].done = !state.tasks[i].done; state.activity.push({ id: uid('act'), t: now(), text:`Task: ${state.tasks[i].title} ${state.tasks[i].done ? 'completed':'marked undone'}` }); persist(); } break; }
      case 'del-task': { const i = idxById(state.tasks,id); if(i>-1){ state.tasks.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted task' }); persist(); } break; }
      case 'open-note': { const i = idxById(state.notes,id); if(i>-1){ const n = state.notes[i]; const nt = prompt('Edit note title', n.title); if(nt===null) break; const nc = prompt('Edit note content', n.content||''); if(nc===null) break; n.title = nt; n.content = nc; n.updated = now(); state.activity.push({ id: uid('act'), t: now(), text:`Updated note: ${n.title}` }); persist(); } break; }
      case 'del-note': { const i = idxById(state.notes,id); if(i>-1){ state.notes.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted note' }); persist(); } break; }
      case 'open-journal': { const i = idxById(state.journal,id); if(i>-1){ const j = state.journal[i]; const nt = prompt('Edit entry', j.text||''); if(nt===null) break; const mood = prompt('Mood', j.mood||''); if(mood===null) break; j.text = nt; j.mood = mood; state.activity.push({ id: uid('act'), t: now(), text:'Updated journal entry' }); persist(); } break; }
      case 'del-journal': { const i = idxById(state.journal,id); if(i>-1){ state.journal.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted journal entry' }); persist(); } break; }
      case 'del-fin': { const i = idxById(state.finance.entries,id); if(i>-1){ state.finance.entries.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted finance entry' }); persist(); } break; }
      case 'del-tt': { const i = idxById(state.timetable,id); if(i>-1){ state.timetable.splice(i,1); state.activity.push({ id: uid('act'), t: now(), text:'Deleted timetable entry' }); persist(); } break; }
      case 'inc-goal': { const i = idxById(state.goals,id); if(i>-1){ state.goals[i].progress = (state.goals[i].progress||0)+1; if(state.goals[i].progress >= state.goals[i].target) state.activity.push({ id: uid('act'), t: now(), text:`Goal completed: ${state.goals[i].title}` }); persist(); } break; }
    }
  });

  /* ---------------- Static event bindings ---------------- */
  $('pay-btn').addEventListener('click', ()=> {
    // If you want your dad to integrate Paystack: implement server that verifies the transaction, then call client endpoint to set state.pay.active = true and state.pay.expiry = <server provided expiry>.
    // Placeholder local simulation below:
    simulatePaymentLocal();
  });
  $('trial-btn').addEventListener('click', startTrialLocal);
  $('creator-btn').addEventListener('click', ()=> { const code = prompt('Enter creator passcode (local-only):'); if(code === 'CREATOR-UNLOCK-2025'){ state.pay.unlimited = true; state.pay.active = true; state.pay.expiry = null; state.activity.push({ id: uid('act'), t: now(), text:'Creator unlock - unlimited access (device)'}); persist(); alert('Creator unlocked: unlimited access on this device.'); } else alert('Wrong passcode.'); });

  // long-press logo for 10s to reveal creator button ONLY on this device
  (function(){
    const logo = $('logo'); let timer=null;
    logo.addEventListener('touchstart', ()=> timer = setTimeout(()=>{ state._creator_tool_visible = true; persist(); alert('Creator button revealed on this device'); }, 10000));
    logo.addEventListener('touchend', ()=> { if(timer) clearTimeout(timer); });
    logo.addEventListener('mousedown', ()=> timer = setTimeout(()=>{ state._creator_tool_visible = true; persist(); alert('Creator button revealed on this device'); }, 10000));
    logo.addEventListener('mouseup', ()=> { if(timer) clearTimeout(timer); });
  })();

  // name & quote persistence
  $('display-name').addEventListener('blur', (e)=> { state.settings.name = e.target.value; state.activity.push({ id: uid('act'), t: now(), text:`Updated display name: ${state.settings.name}` }); persist(); });
  $('settings-name').addEventListener('change', (e)=> { state.settings.name = e.target.value; persist(); });
  $('quote').addEventListener('blur', (e)=> { state.settings.quote = e.target.innerText.trim(); state.activity.push({ id: uid('act'), t: now(), text:`Updated motivational quote` }); persist(); });

  /* Task / Habit / Note / Journal / Finance / Timetable / Goals handlers */
  $('btn-new-task').addEventListener('click', ()=> {
    const title = prompt('Task title'); if(!title) return;
    const due = prompt('Due date (YYYY-MM-DD)','');
    const priority = prompt('Priority (Low/Medium/High)','Medium');
    const category = prompt('Category','Personal');
    const t = { id: uid('tsk'), title, due, priority, category, done:false };
    state.tasks.push(t);
    state.activity.push({ id: uid('act'), t: now(), text: `Added task: ${title}${due? ' • due '+due: ''}` });
    persist(); pushHistory('tasks'); show('tasks');
  });

  $('add-habit-btn').addEventListener('click', ()=> {
    const title = prompt('Habit title'); if(!title) return;
    const h = { id: uid('hab'), title, freq:'Daily', streak:0, doneToday:false };
    state.habits.push(h);
    state.activity.push({ id: uid('act'), t: now(), text: `Added habit: ${title}` });
    persist(); pushHistory('habits'); show('habits');
  });

  $('add-note-btn').addEventListener('click', ()=> {
    const title = prompt('Note title'); if(!title) return;
    const content = prompt('Note content','');
    state.notes.push({ id: uid('note'), title, content, created: now(), updated: now(), color:'', pinned:false });
    state.activity.push({ id: uid('act'), t: now(), text: `Added note: ${title}` });
    persist(); pushHistory('notes'); show('notes');
  });

  $('add-entry-btn').addEventListener('click', ()=> {
    const text = prompt('Journal entry text'); if(!text) return;
    const mood = prompt('Mood','');
    state.journal.push({ id: uid('j'), t: now(), text, mood });
    state.activity.push({ id: uid('act'), t: now(), text: 'Added journal entry' });
    persist(); pushHistory('journal'); show('journal');
  });

  $('save-health').addEventListener('click', ()=> {
    const foodRaw = $('food-input').value || '';
    const foodList = foodRaw.split('\n').map(s=>s.trim()).filter(Boolean);
    state.health = { water: Number($('water-input').value||0), sleep: Number($('sleep-input').value||0), steps: Number($('steps-input').value||0), food: foodList };
    // Add each food item to activity log as one entry
    if(foodList.length) state.activity.push({ id: uid('act'), t: now(), text: `Food logged: ${foodList.join(', ')}` });
    state.activity.push({ id: uid('act'), t: now(), text: 'Updated health' });
    persist(); pushHistory('health'); show('dashboard');
  });

  $('add-fin').addEventListener('click', ()=> {
    const desc = $('fin-desc').value; const amount = Number($('fin-amount').value||0); const type = $('fin-type').value; const cat = $('fin-cat').value;
    if(!desc || !amount) return alert('Provide description and amount');
    state.finance.entries.push({ id: uid('fin'), desc, amount, type, cat, t: now() });
    state.activity.push({ id: uid('act'), t: now(), text: `Added finance: ${desc} • ${formatMoney(amount)}` });
    persist(); pushHistory('finance'); show('finance');
  });

  $('add-tt').addEventListener('click', ()=> {
    const name = $('tt-name').value; const day = $('tt-day').value; const time = $('tt-time').value;
    if(!name) return alert('Name required');
    state.timetable.push({ id: uid('tt'), name, day, time });
    state.activity.push({ id: uid('act'), t: now(), text: `Added timetable: ${name}` });
    persist(); pushHistory('timetable'); show('timetable');
  });

  $('add-goal-btn').addEventListener('click', ()=> {
    const title = prompt('Goal title'); if(!title) return;
    const target = Number(prompt('Target steps (number)','3') || 1);
    state.goals.push({ id: uid('g'), title, target, progress:0 });
    state.activity.push({ id: uid('act'), t: now(), text: `Added goal: ${title}` });
    persist(); pushHistory('goals'); show('goals');
  });

  // navigation - always inside app (except paywall)
  $('open-settings').addEventListener('click', ()=> { pushHistory('settings'); show('settings'); });
  $('open-habits').addEventListener('click', ()=> { pushHistory('habits'); show('habits'); });
  $('open-health').addEventListener('click', ()=> { pushHistory('health'); show('health'); });
  $('open-finance').addEventListener('click', ()=> { pushHistory('finance'); show('finance'); });
  $('nav-habits').addEventListener('click', ()=> { pushHistory('habits'); show('habits'); });
  $('nav-tasks').addEventListener('click', ()=> { pushHistory('tasks'); show('tasks'); });
  $('nav-notes').addEventListener('click', ()=> { pushHistory('notes'); show('notes'); });

  // export / import / reset
  $('export-data').addEventListener('click', ()=> {
    const json = JSON.stringify(state, null, 2);
    try{
      const blob = new Blob([json], {type:'application/json'}); const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'lifetrack-backup.json'; a.click(); URL.revokeObjectURL(url);
      state.activity.push({ id: uid('act'), t: now(), text: 'Exported data' });
      persist();
    }catch(e){ prompt('Copy backup JSON', json); }
  });
  $('import-data').addEventListener('click', ()=> {
    const txt = prompt('Paste JSON backup here');
    if(!txt) return;
    try{ const obj = JSON.parse(txt); state = obj; save(state); alert('Imported. App will reload.'); location.reload(); }catch(e){ alert('Invalid JSON'); }
  });
  $('reset-data').addEventListener('click', ()=> {
    if(!confirm('Reset all app data? This will erase everything on this device.')) return;
    localStorage.removeItem(KEY); alert('Reset done — app will reload'); location.reload();
  });

  // Load 101 currencies (mix of real and placeholder codes)
  $('load-101').addEventListener('click', ()=> {
    if(!confirm('Load 101 currencies (list)?')) return;
    const list = [
      "USD","EUR","NGN","GBP","JPY","AUD","CAD","CHF","CNY","INR","BRL","ZAR","KRW","AED","SAR","RUB","HKD","SGD","MYR","THB",
      "NZD","DKK","SEK","NOK","ILS","PLN","TRY","MXN","IDR","VND","PHP","EGP","NGN","KES","GHS","MAD","TWD","CLP","COP","ARS",
      "PEN","UAH","HKD","QAR","OMR","KWD","BHD","LKR","BDT","PKR","IRR","IQD","NOK1","DZD","ANG","AWG","BSD","BBD","BZD","BMD",
      // filler placeholder currency codes up to 101
      "CUR061","CUR062","CUR063","CUR064","CUR065","CUR066","CUR067","CUR068","CUR069","CUR070","CUR071","CUR072","CUR073","CUR074","CUR075",
      "CUR076","CUR077","CUR078","CUR079","CUR080","CUR081","CUR082","CUR083","CUR084","CUR085","CUR086","CUR087","CUR088","CUR089","CUR090",
      "CUR091","CUR092","CUR093","CUR094","CUR095","CUR096","CUR097","CUR098","CUR099","CUR100","CUR101"
    ];
    $('currency-select').innerHTML = list.map(c=>`<option value="${c}">${c}</option>`).join('');
    state.settings.currency = $('currency-select').value;
    persist();
    alert('101 currencies loaded.');
  });

  // currency init small set
  (function initCurrency(){
    const list = ["USD","NGN","EUR","GBP","JPY","AED","CAD","AUD","CNY","INR"];
    $('currency-select').innerHTML = list.map(c=>`<option value="${c}">${c}</option>`).join('');
    $('currency-select').value = state.settings.currency || 'USD';
    $('currency-select').addEventListener('change', ()=> { state.settings.currency = $('currency-select').value; persist(); });
  })();

  // show/hide sections inside app
  function show(id){
    const sections = Array.from(document.querySelectorAll('section'));
    sections.forEach(s => s.style.display = (s.id === id) ? '' : 'none');
    // update history
    // pushHistory called where navigation originates
    persist();
  }

  // navigation history stack helpers
  function pushHistory(pageId){
    state.history = state.history || [];
    const last = state.history[state.history.length-1];
    if(last !== pageId) state.history.push(pageId);
    persist();
  }
  function popHistory(){
    if(!state.history || state.history.length<=1) return null;
    // pop current
    state.history.pop();
    const prev = state.history[state.history.length-1];
    persist();
    return prev;
  }
  function currentPage(){
    return (state.history && state.history.length) ? state.history[state.history.length-1] : null;
  }
  // back arrow click
  $('back-arrow').addEventListener('click', ()=>{
    const prev = popHistory();
    if(prev) show(prev);
  });

  // bind back arrow to navigation stack update when pages are opened via pushHistory
  // initial entry page logic
  function boot(){
    // show paywall unless user has access or creator/unlimited
    const haveAccess = (state.pay.active && state.pay.expiry && now() < state.pay.expiry) || (state.pay.trialExpires && now() < state.pay.trialExpires) || state.pay.unlimited || state.settings.creator;
    if(haveAccess){
      state.history = ['dashboard'];
      show('dashboard');
    } else {
      state.history = ['paywall'];
      show('paywall');
    }
    persist();
    renderAll();
  }

  /* ---------------- Notifications: local scheduled 3x/day ---------------- */
  function askNotificationPermission(){
    if(!('Notification' in window)) return false;
    if(Notification.permission === 'granted') { state.notifications.enabled = true; persist(); return true; }
    if(Notification.permission !== 'denied'){
      Notification.requestPermission().then(perm => {
        state.notifications.enabled = (perm === 'granted');
        persist();
      });
    }
    return Notification.permission === 'granted';
  }

  function showLocalMessage(title, body){
    if('Notification' in window && Notification.permission === 'granted'){
      try{ new Notification(title, { body }); }catch(e){ alert(`${title}\n\n${body}`); }
    } else {
      try{ alert(`${title}\n\n${body}`); }catch(e){}
    }
    state.activity.push({ id: uid('act'), t: now(), text: `${title} — ${body}` });
    persist();
  }

  function scheduleChecker(){
    if(!state.notifications.enabled) return;
    const nowDate = new Date(); const hm = nowDate.toTimeString().slice(0,5);
    state.notifications.times.forEach(slot => {
      if(hm === slot){
        const last = state.notifications.lastShown[slot] || 0;
        const lastDay = new Date(last).toDateString();
        if(lastDay !== nowDate.toDateString()){
          showLocalMessage('Come to LifeTrack — Plan • Track • Grow', 'Open LifeTrack-web: Plan, Track, Grow daily.');
          state.notifications.lastShown[slot] = now();
          save(state);
        }
      }
    });
  }
  // check every 60 seconds
  setInterval(scheduleChecker, 60*1000);

  // The theme-toggle button will also request notification permission as a quick access
  $('theme-toggle').addEventListener('click', ()=> {
    askNotificationPermission();
    alert('Notification permission requested (if supported). Messages will try to appear 3×/day at configured times while the app runs or when allowed.');
    // toggle light/dark for quick preview
    state.settings.theme = (state.settings.theme === 'light') ? 'default' : 'light';
    persist();
  });

  // export state globally for debugging (optional)
  window.LifeTrackState = state;
const enterBtn = document.getElementById('enter-lifetrack');
const paywallBtn = document.getElementById('go-paywall');

function hasAccess(){
  const p = state.pay, t = now();
  return (p.active && p.expiry && t < p.expiry) ||
         (p.trialExpires && t < p.trialExpires) ||
         p.unlimited || state.settings.creator;
}

setInterval(()=>{
  enterBtn.style.display = hasAccess() ? 'block' : 'none';
}, 500);

enterBtn.onclick = ()=>{
  state.history = ['dashboard'];
  persist(); show('dashboard');
};

paywallBtn.onclick = ()=>{
  state.history = ['paywall'];
  persist(); show('paywall');
};
  boot();
}); /* DOMContentLoaded end */
</script>
</body>
</html>