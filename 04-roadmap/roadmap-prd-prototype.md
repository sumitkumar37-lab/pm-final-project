# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** Delivery driver
- **Primary metric:** Driver-originated in-app delivery completion rate – percentage of independently verified completed deliveries that drivers successfully record directly in RouteLogic.
- **Moment of misery:** Marking a delivery as completed requires three taps across three screens. This is slow and cumbersome, particularly when drivers are working in difficult conditions, prompting some to bypass RouteLogic and text their dispatcher instead.
- **Guardrail:** Core dispatch feature adoption – Live Dispatch Board usage (88% driver DAU) and Route Optimizer usage (72% driver DAU) should not meaningfully decline. Delivery-status accuracy must also not deteriorate.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 4 | 2 | Quick Win | Now |  |
| B2 Smart Daily Report Auto-Fill | 2 | 2 | Fill-In | Later |  |
| B3 Shift Handoff Wizard | 2 | 2 | Fill-In | Later |  |
| B4 Mobile-First Coordinator Dashboard | 2 | 5 | Time Sinker | Cut |  |
| B5 Step Progress Indicator | 3 | 2 | Fill-In | Next |  |
| B6 Driver Alert Notifications | 5 | 2 | Quick Win | Now |  |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut |  |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut |  |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Next |  |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Next |  |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist**, _rationale_
- **B6 Driver Alert Notifications**, _rationale_

### NEXT, GA Release (weeks 5-8)
- **B5 Step Progress Indicator**, _rationale_
- **B9 Compliance Audit Trail Export**, _rationale_
- **B10 In-App Coordinator Training**, _rationale_

### LATER, backlog
- **B2 Smart Daily Report Auto-Fill**, _rationale_
- **B3 Shift Handoff Wizard**, _rationale_

### ✂ Cut List
- **B4 Mobile-First Coordinator Dashboard**, _rationale_
- **B7 Contextual AI ETA Display**, _rationale_
- **B8 Fleet Analytics Manager View**, _rationale_
[routelogic_velocity_roadmap (2).html](https://github.com/user-attachments/files/35790897/routelogic_velocity_roadmap.2.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#14283f">
<title>RouteLogic Velocity | Product Roadmap</title>
<style>
:root{--navy:#14283f;--navy2:#203b57;--blue:#2878c8;--green:#16845b;--purple:#7654b5;--amber:#a76c16;--red:#b94242;--bg:#f4f6f9;--text:#192633;--muted:#697887;--line:#e2e8ee}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;line-height:1.45}
header{background:linear-gradient(115deg,var(--navy),var(--navy2));color:#fff;padding:30px clamp(20px,5vw,68px) 26px}.header-inner,main{max-width:1450px;margin:auto}.brand{display:flex;align-items:center;gap:13px}.logo{width:43px;height:43px;border-radius:12px;background:#3287d5;display:grid;place-items:center;font-size:21px;font-weight:850}h1{font-size:24px;letter-spacing:-.6px;margin:0}.tagline{font-size:13px;color:#c5d4e2;margin-top:3px}.meta{display:flex;flex-wrap:wrap;gap:9px;margin-top:22px}.meta span{border:1px solid #53687d;background:#233e58;color:#e4edf5;border-radius:7px;padding:7px 10px;font-size:11px;font-weight:600}
main{padding:30px clamp(16px,4vw,48px) 48px}.intro{display:flex;justify-content:space-between;align-items:end;flex-wrap:wrap;gap:16px;margin-bottom:22px}.intro h2{font-size:20px;margin:0 0 5px}.intro p{font-size:13px;color:var(--muted);margin:0}.toolbar{display:flex;gap:8px;align-items:center;flex-wrap:wrap}.search{width:210px;max-width:100%;padding:9px 11px;border:1px solid var(--line);border-radius:8px;background:white;font:inherit;font-size:12px}.button{border:1px solid var(--line);background:white;color:var(--text);border-radius:8px;padding:9px 12px;font-size:12px;font-weight:650;cursor:pointer}.button:hover{background:#f8fafc}
.summary{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:11px;margin-bottom:22px}.summary-item{background:white;border:1px solid var(--line);border-radius:10px;padding:13px 15px}.summary-number{font-size:22px;font-weight:800}.summary-label{font-size:11px;color:var(--muted);margin-top:2px}
.lanes{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:15px;align-items:start}.lane{background:#edf1f5;border:1px solid #e1e7ed;border-radius:13px;padding:14px;min-height:290px}.lane-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px}.lane-name{display:flex;align-items:center;gap:9px;font-size:14px;font-weight:850;letter-spacing:.55px}.lane-dot{width:9px;height:9px;border-radius:50%}.now .lane-dot{background:var(--green)}.next .lane-dot{background:var(--blue)}.later .lane-dot{background:var(--purple)}.lane-count{border:1px solid var(--line);background:white;color:var(--muted);border-radius:20px;padding:3px 8px;font-size:10px;font-weight:650}.lane-subtitle{font-size:11px;color:var(--muted);margin-bottom:14px}.cards{display:grid;gap:10px}.card{background:white;border:1px solid var(--line);border-radius:10px;padding:13px;box-shadow:0 3px 12px rgba(20,40,63,.055);transition:transform .15s,box-shadow .15s}.card:hover{transform:translateY(-1px);box-shadow:0 6px 17px rgba(20,40,63,.09)}.card-top{display:flex;align-items:flex-start;justify-content:space-between;gap:9px}.card-id{display:inline-block;color:#718091;font-size:10px;font-weight:800;letter-spacing:.45px;margin-bottom:4px}.card-title{font-size:13px;font-weight:760;line-height:1.4}.quadrant{flex-shrink:0;border-radius:20px;padding:5px 8px;font-size:9px;font-weight:800;white-space:nowrap}.quick{background:#e3f5ec;color:#126a48}.major{background:#e8f2ff;color:#245c9b}.fill{background:#fff2d9;color:#855b16}.sinker{background:#fdeaea;color:#a63c3c}.rationale{font-size:11.5px;line-height:1.55;color:#667585;margin:10px 0 0}.card-bottom{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-top:11px;padding-top:9px;border-top:1px solid #eef1f4}.card-context{font-size:10px;color:#8793a0}.expand{background:transparent;border:0;color:var(--blue);cursor:pointer;font-size:10px;font-weight:750;padding:3px}.detail{display:none;margin-top:10px;padding:10px;border-radius:7px;background:#f6f8fa;color:#586879;font-size:11px;line-height:1.55}.card.open .detail{display:block}
.cut-section{margin-top:23px;background:white;border:1px solid var(--line);border-radius:13px;overflow:hidden}.cut-header{width:100%;display:flex;justify-content:space-between;align-items:center;text-align:left;background:white;border:0;padding:16px 18px;cursor:pointer;color:var(--text)}.cut-title{display:flex;align-items:center;gap:9px;font-size:14px;font-weight:850}.cut-dot{width:9px;height:9px;background:var(--red);border-radius:50%}.cut-subtitle{font-size:11px;color:var(--muted);margin-top:3px}.cut-content{padding:0 18px 17px}.cut-content.closed{display:none}.cut-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}.cut-card{background:#fbf8f8;border:1px solid #f0dddd;box-shadow:none}.cut-card .rationale{color:#7b6d6d}.cut-card .card-bottom{border-color:#f0e4e4}.footer{margin-top:22px;display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;color:var(--muted);font-size:10px}.footer strong{color:#4b5b69}
@media(max-width:950px){.lanes{grid-template-columns:1fr}.lane{min-height:180px}.cut-grid{grid-template-columns:1fr}}@media(max-width:560px){.summary{grid-template-columns:repeat(2,minmax(0,1fr))}.search{width:100%}.toolbar{width:100%}.intro{align-items:flex-start}h1{font-size:21px}}@media print{body{background:white}header{padding:18px 24px}main{padding:20px 24px}.toolbar,.expand{display:none}.lanes{gap:8px}.lane{background:#f5f6f8;break-inside:avoid}.card{box-shadow:none;break-inside:avoid}.detail{display:block}.cut-content.closed{display:block}}
</style>
</head>
<body>
<header><div class="header-inner"><div class="brand"><div class="logo">V</div><div><h1>RouteLogic Velocity</h1><div class="tagline">Product roadmap · Simpler workflows for frontline operations</div></div></div><div class="meta"><span>TEAM · 2 ENGINEERS</span><span>1 DESIGNER</span><span>1 CS LEAD</span><span>PILOT · 4 WEEKS / 3 ACCOUNTS</span></div></div></header>
<main>
<section class="intro"><div><h2>Product roadmap</h2><p>Prioritised around frontline usability, driver workflows and operational reliability.</p></div><div class="toolbar"><input class="search" id="search" type="search" placeholder="Search roadmap features…" aria-label="Search roadmap features"><button class="button" onclick="toggleAllDetails()">Expand details</button><button class="button" onclick="window.print()">Print roadmap</button></div></section>
<section class="summary"><div class="summary-item"><div class="summary-number">10</div><div class="summary-label">Total prioritised items</div></div><div class="summary-item"><div class="summary-number">2</div><div class="summary-label">NOW · Pilot priorities</div></div><div class="summary-item"><div class="summary-number">3</div><div class="summary-label">NEXT · GA priorities</div></div><div class="summary-item"><div class="summary-number">3</div><div class="summary-label">CUT · Excluded items</div></div></section>
<section class="lanes">
<div class="lane now"><div class="lane-head"><div class="lane-name"><span class="lane-dot"></span> NOW</div><span class="lane-count">2 FEATURES</span></div><div class="lane-subtitle">Pilot · Weeks 1–4 · 3 accounts</div><div class="cards">
<article class="card searchable"><div class="card-top"><div><span class="card-id">B1 · FRONTLINE WORKFLOW</span><div class="card-title">One-Click Compliance Checklist</div></div><span class="quadrant quick">QUICK WIN</span></div><p class="rationale">Simplifies compliance tasks on the driver's mobile workflow through a pre-filled, one-click checklist, reducing unnecessary input and friction in the field.</p><div class="card-bottom"><span class="card-context">Value 4/5 · Effort 2/5</span><button class="expand" onclick="toggleDetail(this)">More detail +</button></div><div class="detail">Pilot validation: confirm which compliance checks drivers actually complete, measure task time and completion success, and ensure the streamlined flow does not compromise required compliance data.</div></article>
<article class="card searchable"><div class="card-top"><div><span class="card-id">B6 · DRIVER COMMUNICATION</span><div class="card-title">Driver Alert Notifications</div></div><span class="quadrant quick">QUICK WIN</span></div><p class="rationale">Pushes important route changes and compliance alerts directly to drivers, reducing missed updates and dependence on dispatcher calls or external messaging.</p><div class="card-bottom"><span class="card-context">Value 5/5 · Effort 2/5</span><button class="expand" onclick="toggleDetail(this)">More detail +</button></div><div class="detail">Pilot validation: measure notification delivery, acknowledgement and time to driver awareness after a route change. Avoid excessive alerts that distract drivers or create notification fatigue.</div></article>
</div></div>
<div class="lane next"><div class="lane-head"><div class="lane-name"><span class="lane-dot"></span> NEXT</div><span class="lane-count">3 FEATURES</span></div><div class="lane-subtitle">GA Release · Weeks 5–8</div><div class="cards">
<article class="card searchable"><div class="card-top"><div><span class="card-id">B5 · WORKFLOW USABILITY</span><div class="card-title">Step Progress Indicator</div></div><span class="quadrant quick">QUICK WIN</span></div><p class="rationale">Makes the next action and current workflow stage easier to understand, helping users navigate operational tasks with less uncertainty.</p><div class="card-bottom"><span class="card-context">Value 3/5 · Effort 2/5</span><button class="expand" onclick="toggleDetail(this)">More detail +</button></div><div class="detail">GA consideration: validate which driver tasks benefit from progress guidance. A progress indicator should clarify the workflow, not add another step or substitute for simplifying the underlying task.</div></article>
<article class="card searchable"><div class="card-top"><div><span class="card-id">B9 · COMPLIANCE</span><div class="card-title">Compliance Audit Trail Export</div></div><span class="quadrant fill">FILL-IN</span></div><p class="rationale">Makes compliance records easier to retrieve and share, supporting audit readiness without adding more manual work to frontline delivery tasks.</p><div class="card-bottom"><span class="card-context">Value 1/5 · Effort 2/5</span><button class="expand" onclick="toggleDetail(this)">More detail +</button></div><div class="detail">GA consideration: prioritise only if pilot accounts confirm a meaningful audit or compliance need. This is an adjacent operational benefit, not a direct driver-completion metric improvement.</div></article>
<article class="card searchable"><div class="card-top"><div><span class="card-id">B10 · ENABLEMENT</span><div class="card-title">In-App Coordinator Training</div></div><span class="quadrant fill">FILL-IN</span></div><p class="rationale">Helps coordinators learn key workflows and support drivers more consistently, reducing reliance on informal training and manual guidance.</p><div class="card-bottom"><span class="card-context">Value 1/5 · Effort 2/5</span><button class="expand" onclick="toggleDetail(this)">More detail +</button></div><div class="detail">GA consideration: use coordinator feedback from the pilot to identify specific training gaps. Keep training contextual and lightweight rather than introducing another large onboarding module.</div></article>
</div></div>
<div class="lane later"><div class="lane-head"><div class="lane-name"><span class="lane-dot"></span> LATER</div><span class="lane-count">2 FEATURES</span></div><div class="lane-subtitle">Backlog · Future opportunities</div><div class="cards">
<article class="card searchable"><div class="card-top"><div><span class="card-id">B2 · REPORTING AUTOMATION</span><div class="card-title">Smart Daily Report Auto-Fill</div></div><span class="quadrant sinker">TIME SINKER</span></div><p class="rationale">Automates coordinator reporting, but has limited direct impact on driver-originated delivery completion and is not a priority for the current Velocity pilot.</p><div class="card-bottom"><span class="card-context">Value 1/5 · Effort 4/5</span><button class="expand" onclick="toggleDetail(this)">More detail +</button></div><div class="detail">Revisit if customer discovery identifies reporting automation as a high-value operational problem after the frontline experience has improved.</div></article>
<article class="card searchable"><div class="card-top"><div><span class="card-id">B3 · SHIFT OPERATIONS</span><div class="card-title">Shift Handoff Wizard</div></div><span class="quadrant fill">FILL-IN</span></div><p class="rationale">Could reduce coordinator handoff time, but addresses a separate operational workflow rather than the driver's immediate delivery-completion friction.</p><div class="card-bottom"><span class="card-context">Value 1/5 · Effort 3/5</span><button class="expand" onclick="toggleDetail(this)">More detail +</button></div><div class="detail">Revisit when the team has capacity to improve adjacent coordinator workflows and has validated the handoff problem with users.</div></article>
</div></div>
</section>
<section class="cut-section"><button class="cut-header" onclick="toggleCutList()" aria-expanded="true" id="cut-toggle"><div><div class="cut-title"><span class="cut-dot"></span> CUT LIST <span class="lane-count">3 ITEMS</span></div><div class="cut-subtitle">Deliberately excluded from the current Velocity roadmap.</div></div><span id="cut-chevron">⌄</span></button><div class="cut-content" id="cut-content"><div class="cut-grid">
<article class="card cut-card searchable"><div class="card-top"><div><span class="card-id">B4 · COORDINATOR EXPERIENCE</span><div class="card-title">Mobile-First Coordinator Dashboard</div></div><span class="quadrant sinker">TIME SINKER</span></div><p class="rationale">A substantial coordinator dashboard redesign with limited direct impact on the delivery driver's core workflow; too broad for the current team and pilot scope.</p><div class="card-bottom"><span class="card-context">Value 2/5 · Effort 5/5</span></div></article>
<article class="card cut-card searchable"><div class="card-top"><div><span class="card-id">B7 · PREDICTIVE TECHNOLOGY</span><div class="card-title">Contextual AI ETA Display</div></div><span class="quadrant fill">FILL-IN</span></div><p class="rationale">Current driver adoption is only 11%, and surfacing another feature risks adding interface clutter without addressing delivery-completion friction.</p><div class="card-bottom"><span class="card-context">Value 1/5 · Effort 3/5</span></div></article>
<article class="card cut-card searchable"><div class="card-top"><div><span class="card-id">B8 · MANAGEMENT ANALYTICS</span><div class="card-title">Fleet Analytics Manager View</div></div><span class="quadrant sinker">TIME SINKER</span></div><p class="rationale">Primarily benefits management visibility rather than driver workflow efficiency; outside the immediate frontline simplification objective.</p><div class="card-bottom"><span class="card-context">Value 1/5 · Effort 4/5</span></div></article>
</div></div></section>
<footer class="footer"><span><strong>Strategic anchor:</strong> Improve driver-originated in-app delivery completion rate.</span><span>Guardrails: core dispatch adoption and delivery-status accuracy.</span></footer>
</main>
<script>
function toggleDetail(button){const card=button.closest(".card");card.classList.toggle("open");button.textContent=card.classList.contains("open")?"Less detail −":"More detail +"}
function toggleAllDetails(){const cards=[...document.querySelectorAll(".lanes .card")];const open=cards.some(card=>!card.classList.contains("open"));cards.forEach(card=>{card.classList.toggle("open",open);const b=card.querySelector(".expand");if(b)b.textContent=open?"Less detail −":"More detail +"})}
function toggleCutList(){const content=document.getElementById("cut-content"),button=document.getElementById("cut-toggle");const closed=content.classList.toggle("closed");button.setAttribute("aria-expanded",String(!closed));document.getElementById("cut-chevron").textContent=closed?"›":"⌄"}
document.getElementById("search").addEventListener("input",e=>{const q=e.target.value.trim().toLowerCase();document.querySelectorAll(".searchable").forEach(card=>card.style.display=card.textContent.toLowerCase().includes(q)?"":"none")});
</script>
</body>
</html>
