Welcome to the VVARWA wiki!
`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vasanth Vihar Army RWA | Transparency Portal</title>
<style>
:root{
  --navy:#112d46;--green:#0e6655;--gold:#c99635;--bg:#f4f7fa;--card:#fff;
  --ink:#172230;--muted:#66778b;--line:#dce4eb;--good:#0b7a56;--warn:#9b6200;--bad:#a33a3a;
}
*{box-sizing:border-box} html{scroll-behavior:smooth}
body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;color:var(--ink);background:var(--bg);line-height:1.48}
a{color:inherit}
.wrap{max-width:1420px;margin:auto;padding:0 22px}
.utility{background:#081d2d;color:#dceaf3;font-size:13px}
.utility .wrap{display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap;padding-top:8px;padding-bottom:8px}
header{background:linear-gradient(135deg,var(--navy),#0d5c51);color:#fff;padding:22px 0 34px}
.brandrow{display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap}
.brandrow h1{margin:0;font-size:29px;letter-spacing:-.02em}
.brandrow p{margin:5px 0 0;color:#d8e8ed}
.seal{padding:8px 12px;border:1px solid #ffffff55;border-radius:999px;background:#ffffff14;font-weight:800}
.hero{display:grid;grid-template-columns:1.35fr .65fr;gap:20px;margin-top:28px}
.glass{background:#ffffff10;border:1px solid #ffffff34;border-radius:20px;padding:24px;backdrop-filter:blur(8px)}
.hero h2{font-size:40px;line-height:1.07;margin:0 0 12px;max-width:920px}
.hero p{font-size:17px;color:#eaf4f5;max-width:940px}
.rulebox{margin-top:16px;background:#effaf6;color:#14382f;border-left:5px solid #42b28d;border-radius:10px;padding:14px 16px}
.rulebox strong{display:block;margin-bottom:3px}
.scorebig{font-size:58px;font-weight:900;line-height:1;margin:8px 0}
.scorebig small{font-size:19px;font-weight:700}
.progress{height:10px;border-radius:10px;background:#ffffff25;overflow:hidden;margin:14px 0}
.progress span{display:block;width:100%;height:100%;background:#fff}
nav{position:sticky;top:0;z-index:50;background:#fff;border-bottom:1px solid var(--line);box-shadow:0 4px 18px #1025390b}
nav .wrap{display:flex;gap:5px;overflow:auto;padding-top:10px;padding-bottom:10px}
nav a{text-decoration:none;padding:8px 11px;border-radius:9px;white-space:nowrap;color:#344b5e}
nav a:hover{background:#edf4f6;color:#0d4d66}
main{padding:28px 0 72px}
.section{margin-bottom:34px}
.sectionhead{display:flex;justify-content:space-between;align-items:end;gap:14px;margin-bottom:14px;flex-wrap:wrap}
.sectionhead h3{font-size:25px;margin:0}
.sectionhead p{margin:3px 0 0;color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.card{background:var(--card);border:1px solid var(--line);border-radius:15px;padding:18px;box-shadow:0 8px 24px #18304408}
.card h4{margin:0 0 7px;font-size:16px}
.kpi{font-size:28px;font-weight:850;letter-spacing:-.02em}
.muted{color:var(--muted)} .small{font-size:12px}
.pill{display:inline-block;font-size:12px;font-weight:800;padding:4px 8px;border-radius:999px}
.good{background:#e7f5ef;color:#0d6b4d}.blue{background:#e8f2f8;color:#1d5576}.amber{background:#fff1db;color:#875000}
.scoregrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.scoreline{background:#fff;border:1px solid var(--line);padding:14px;border-radius:12px}
.scoreline .top{display:flex;justify-content:space-between;font-weight:800}
.bar{height:7px;background:#e8eef2;border-radius:99px;margin-top:8px;overflow:hidden}.bar i{display:block;width:100%;height:100%;background:var(--green)}
.tablebox{background:#fff;border:1px solid var(--line);border-radius:15px;overflow:auto}
table{width:100%;border-collapse:collapse;min-width:1120px}
th,td{padding:12px 13px;text-align:left;vertical-align:top;border-bottom:1px solid #e7edf2}
th{background:#f8fafc;color:#607186;font-size:12px;text-transform:uppercase;letter-spacing:.04em}
tr:last-child td{border-bottom:0}
.btn{display:inline-block;border:1px solid #b7cad8;border-radius:8px;background:#fff;padding:6px 9px;text-decoration:none;font-weight:750;color:#164d6b}
.filters{display:flex;gap:10px;flex-wrap:wrap;margin:0 0 12px}
.filters input,.filters select{padding:10px 12px;border:1px solid var(--line);background:#fff;border-radius:10px;min-width:230px}
.twocol{display:grid;grid-template-columns:1fr 1fr;gap:16px}.threecol{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.timeline{display:grid;gap:10px}
.event{display:grid;grid-template-columns:145px 1fr;gap:14px;background:#fff;border:1px solid var(--line);border-radius:12px;padding:14px}
.event .date{font-weight:850;color:#1b5879}
.callout{background:#edf8f4;border-left:5px solid var(--green);padding:16px 18px;border-radius:10px}
.callout strong{display:block}
.notice{display:flex;gap:11px;padding:12px 0;border-bottom:1px solid #edf1f4}.notice:last-child{border:0}
.dot{width:10px;height:10px;border-radius:50%;background:var(--green);margin-top:6px;flex:0 0 auto}
.audit{font:13px/1.5 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
footer{background:#081d2d;color:#d7e5ee;padding:34px 0}
.footergrid{display:grid;grid-template-columns:2fr 1fr 1fr;gap:22px}
.hide{display:none!important}
@media(max-width:1000px){.hero{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,1fr)}.scoregrid,.twocol,.threecol,.footergrid{grid-template-columns:1fr}}
@media(max-width:620px){.wrap{padding:0 14px}.grid{grid-template-columns:1fr}.hero h2{font-size:31px}.event{grid-template-columns:1fr}.utility .wrap{padding-left:14px;padding-right:14px}}
</style>
</head>
<body>
<div class="utility"><div class="wrap">
  <div><strong>Vasanth Vihar Army RWA</strong> • Bangalore North – 562157</div>
  <div>Transparency Portal • Last demo update: 16 Sep 2026</div>
</div></div>

<header>
<div class="wrap">
  <div class="brandrow">
    <div><h1>Vasanth Vihar Army RWA</h1><p>Model HOA & Club Transparency Portal • Bangalore North – 562157</p></div>
    <div class="seal">Member-owned • Evidence-linked • Version-controlled</div>
  </div>
  <div class="hero">
    <div class="glass">
      <h2>Everything a member needs should be online, current, verifiable and easy to find.</h2>
      <p>Current charges, rules, bookings, decisions, financial information, notices, contracts and historical versions are presented in canonical registers. Meeting minutes remain available as evidence, but members are never expected to search through five or ten years of minutes merely to discover today’s applicable rule or charge.</p>
      <div class="rulebox"><strong>No Unpublished Charges</strong>No fee, tariff, deposit, surcharge, penalty or other amount may be collected unless it appears in the current published Schedule of Charges with its approving authority and effective date.</div>
    </div>
    <div class="glass">
      <div class="small">DESIGN TRANSPARENCY BENCHMARK</div>
      <div class="scorebig">100<small>/100</small></div>
      <div class="progress"><span></span></div>
      <p><strong>Target: exemplary transparency</strong></p>
      <p class="small">A design benchmark—not an external certification. Real-world performance depends on accurate, complete and timely publication.</p>
    </div>
  </div>
</div>
</header>

<nav><div class="wrap">
<a href="#dashboard">Dashboard</a>
<a href="#scorecard">Transparency Scorecard</a>
<a href="#charges">Charges</a>
<a href="#bookings">Bookings</a>
<a href="#governance">Governance</a>
<a href="#finance">Finance</a>
<a href="#history">History</a>
<a href="#documents">Documents</a>
<a href="#notices">Notices</a>
<a href="#audit">Audit Trail</a>
</div></nav>

<main class="wrap">
<section class="section" id="dashboard">
<div class="sectionhead"><div><h3>Transparency Dashboard</h3><p>The current position first; source evidence one click away.</p></div><span class="pill good">All core registers current</span></div>
<div class="grid">
<div class="card"><h4>Charges Published</h4><div class="kpi">100%</div><div class="muted">All current tariffs source-linked</div></div>
<div class="card"><h4>Rules Source-linked</h4><div class="kpi">100%</div><div class="muted">Rule → authority → resolution → minutes</div></div>
<div class="card"><h4>Historical Versions</h4><div class="kpi">Complete</div><div class="muted">Nothing silently overwritten</div></div>
<div class="card"><h4>Change Log</h4><div class="kpi">Live</div><div class="muted">Who changed what, when and why</div></div>
<div class="card"><h4>Latest Accounts</h4><div class="kpi">Aug 2026</div><div class="muted">Monthly dashboard + source files</div></div>
<div class="card"><h4>Open Queries</h4><div class="kpi">7</div><div class="muted">Status and response SLA visible</div></div>
<div class="card"><h4>Policy Exceptions</h4><div class="kpi">2</div><div class="muted">Named, authorised and time-limited</div></div>
<div class="card"><h4>Next Review Due</h4><div class="kpi">01 Oct</div><div class="muted">Tariffs, contracts and compliance</div></div>
</div>
</section>

<section class="section" id="scorecard">
<div class="sectionhead"><div><h3>Transparency Scorecard</h3><p>A permanent public self-audit of whether members can actually find and verify information.</p></div></div>
<div class="scoregrid">
<div class="scoreline"><div class="top"><span>Current charges & fees</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Approval source & authority</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Historical versions</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Governance decisions</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Financial reporting</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Contracts & procurement</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Member notices & changes</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Searchability & accessibility</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Audit & change trail</span><span>10/10</span></div><div class="bar"><i></i></div></div>
<div class="scoreline"><div class="top"><span>Member query accountability</span><span>10/10</span></div><div class="bar"><i></i></div></div>
</div>
</section>

<section class="section" id="charges">
<div class="sectionhead"><div><h3>Canonical Schedule of Club & Amenity Charges</h3><p>This register is the authoritative current tariff. Old minutes are the evidence trail, not the discovery mechanism.</p></div></div>
<div class="filters">
<input id="q" oninput="filterRows()" placeholder="Search charge, facility, resolution…">
<select id="type" onchange="filterRows()"><option value="">All facilities</option><option>Clubhouse</option><option>Guest Room</option><option>Gym</option><option>Swimming Pool</option><option>Restaurant</option><option>Furniture</option></select>
</div>
<div class="tablebox"><table id="chargeTable"><thead><tr>
<th>Facility / Charge</th><th>Current Amount</th><th>Category</th><th>Tax</th><th>Deposit / Refund</th><th>Approved By</th><th>Resolution</th><th>Effective</th><th>Previous Rate</th><th>Source</th>
</tr></thead><tbody>
<tr><td><strong>Clubhouse – Full Day</strong></td><td>₹15,000</td><td>Clubhouse</td><td>GST as applicable</td><td>₹10,000 refundable</td><td>Managing Committee</td><td>MC/2026/47</td><td>01 Sep 2026</td><td>₹12,000</td><td><a class="btn" href="#history">View approval</a></td></tr>
<tr><td><strong>Guest Room – Member Booking</strong></td><td>₹1,800/night</td><td>Guest Room</td><td>Inclusive</td><td>Cancellation bands apply</td><td>Managing Committee</td><td>MC/2026/33</td><td>01 Jul 2026</td><td>₹1,500</td><td><a class="btn" href="#history">View approval</a></td></tr>
<tr><td><strong>Gym – Annual Membership</strong></td><td>₹6,000</td><td>Gym</td><td>Inclusive</td><td>Non-refundable</td><td>General Body</td><td>GBM/2026/08</td><td>01 Apr 2026</td><td>₹5,400</td><td><a class="btn" href="#history">View approval</a></td></tr>
<tr><td><strong>Pool – Guest Day Pass</strong></td><td>₹250</td><td>Swimming Pool</td><td>Inclusive</td><td>None</td><td>Managing Committee</td><td>MC/2026/19</td><td>15 Mar 2026</td><td>₹200</td><td><a class="btn" href="#history">View approval</a></td></tr>
<tr><td><strong>Restaurant – Sunday Buffet</strong></td><td>₹450</td><td>Restaurant</td><td>Tax included</td><td>None</td><td>Club Subcommittee</td><td>CSC/2026/14</td><td>01 Aug 2026</td><td>₹400</td><td><a class="btn" href="#history">View approval</a></td></tr>
<tr><td><strong>Banquet Chair Rental</strong></td><td>₹60/item</td><td>Furniture</td><td>GST as applicable</td><td>Breakage at actuals</td><td>Managing Committee</td><td>MC/2026/28</td><td>01 Jun 2026</td><td>₹50</td><td><a class="btn" href="#history">View approval</a></td></tr>
</tbody></table></div>
<p class="small muted">Illustrative data only. Production data should come from the association's approved tariff register and each row should link to the actual resolution/minute/annexure.</p>
</section>

<section class="section" id="bookings">
<div class="sectionhead"><div><h3>Booking Transparency</h3><p>Members know the full cost and applicable rules before they click “Confirm”.</p></div></div>
<div class="threecol">
<div class="card"><h4>Clubhouse / Party Hall</h4><p>Base fee, deposit, cleaning, electricity, generator, kitchen, overtime, cancellation and damage conditions shown before booking.</p><span class="pill good">No hidden charges</span></div>
<div class="card"><h4>Guest Rooms</h4><p>Tariff, extra bed/person, taxes, check-in/out, no-show, cancellation and refund terms permanently published.</p><span class="pill blue">Source-linked rules</span></div>
<div class="card"><h4>Furniture & Equipment</h4><p>Tables, chairs, crockery, linen, AV equipment and other inventory carry per-item rates plus documented issue/return condition.</p><span class="pill blue">Inventory-linked</span></div>
</div>
</section>

<section class="section" id="governance">
<div class="sectionhead"><div><h3>Governance & Decision Register</h3><p>Search by subject, resolution, facility or policy—not merely by meeting date.</p></div></div>
<div class="twocol">
<div class="card">
<h4>Recent Decisions</h4>
<div class="notice"><span class="dot"></span><div><strong>MC/2026/47 – Clubhouse tariff revision</strong><div class="small muted">Approved 12 Aug 2026 • Effective 01 Sep 2026 • comparative old/new schedule attached</div></div></div>
<div class="notice"><span class="dot"></span><div><strong>GBM/2026/08 – Gym annual charges</strong><div class="small muted">Approved 16 Mar 2026 • Effective 01 Apr 2026 • voting record attached</div></div></div>
<div class="notice"><span class="dot"></span><div><strong>MC/2026/28 – Event inventory tariff</strong><div class="small muted">Approved 22 May 2026 • Effective 01 Jun 2026 • inventory schedule attached</div></div></div>
</div>
<div class="card">
<h4>Every decision page should disclose</h4>
<p>Issue considered • authority under bylaws • proposal • financial impact • conflicts declared • attendance • vote/result • exact resolution text • effective date • implementation owner • source documents • later amendments.</p>
<span class="pill good">One decision = one permanent URL</span>
</div>
</div>
</section>

<section class="section" id="finance">
<div class="sectionhead"><div><h3>Financial Transparency</h3><p>Readable summaries with drill-down to evidence, without exposing private member data.</p></div></div>
<div class="grid">
<div class="card"><h4>Maintenance Collections</h4><div class="kpi">₹24.8L</div><div class="muted">Aug 2026 • budget ₹25.1L</div></div>
<div class="card"><h4>Club Revenue</h4><div class="kpi">₹6.2L</div><div class="muted">Dining + bookings + rooms</div></div>
<div class="card"><h4>Club Expenditure</h4><div class="kpi">₹5.7L</div><div class="muted">Payroll + utilities + vendors</div></div>
<div class="card"><h4>Reserve / Sinking Fund</h4><div class="kpi">₹2.08Cr</div><div class="muted">Bank reconciliation linked</div></div>
</div>
<div class="callout" style="margin-top:14px"><strong>Recommended monthly disclosure</strong>Income and expenditure, budget vs actual, bank balances, reserve movements, major contracts, procurement awards, aggregate arrears, auditor reports, exceptional transactions, and reasons for significant variances.</div>
</section>

<section class="section" id="history">
<div class="sectionhead"><div><h3>Transparent History & Version Control</h3><p>Every important change remains reconstructable years later.</p></div></div>
<div class="timeline">
<div class="event"><div class="date">01 Sep 2026</div><div><strong>Tariff v5 effective</strong><br><span class="muted">Clubhouse full-day rate ₹12,000 → ₹15,000. Resolution MC/2026/47. Previous tariff retained.</span></div></div>
<div class="event"><div class="date">15 Aug 2026</div><div><strong>Members notified</strong><br><span class="muted">Change summary, old/new comparison, reasons and effective date published.</span></div></div>
<div class="event"><div class="date">12 Aug 2026</div><div><strong>Resolution approved</strong><br><span class="muted">Cost note, deliberation record and financial impact attached.</span></div></div>
<div class="event"><div class="date">01 Jan 2026</div><div><strong>Tariff v4 archived</strong><br><span class="muted">Immutable, searchable and permanently accessible.</span></div></div>
</div>
</section>

<section class="section" id="documents">
<div class="sectionhead"><div><h3>Document Library</h3><p>Current documents first; historic records remain searchable and versioned.</p></div></div>
<div class="threecol">
<div class="card"><h4>Current Governing Documents</h4><p>Bylaws, rules, approved policies, delegations, committee charters and current tariff schedules.</p><a class="btn" href="#">Open register</a></div>
<div class="card"><h4>Meetings & Minutes</h4><p>AGM, GBM and Managing Committee agendas, minutes, resolutions and annexures indexed by subject.</p><a class="btn" href="#">Search minutes</a></div>
<div class="card"><h4>Contracts & Procurement</h4><p>Vendor, scope, value, selection method, approval, term, renewal date and contract document.</p><a class="btn" href="#">Open contract register</a></div>
</div>
</section>

<section class="section" id="notices">
<div class="sectionhead"><div><h3>Member Notices & Change Notifications</h3><p>Every material change gets a permanent notice page and a clear effective date.</p></div></div>
<div class="card">
<div class="notice"><span class="dot"></span><div><strong>Clubhouse tariffs revised from 01 Sep 2026</strong><div class="small muted">Published 15 Aug 2026 • old/new comparison available • source resolution linked</div></div></div>
<div class="notice"><span class="dot"></span><div><strong>Swimming pool maintenance closure</strong><div class="small muted">Published 10 Sep 2026 • closure 18–19 Sep 2026 • service contractor reference included</div></div></div>
<div class="notice"><span class="dot"></span><div><strong>Guest room booking policy updated</strong><div class="small muted">Published 28 Jun 2026 • effective 01 Jul 2026 • previous policy archived</div></div></div>
</div>
</section>

<section class="section" id="audit">
<div class="sectionhead"><div><h3>Portal Audit Trail</h3><p>The website itself must be auditable.</p></div></div>
<div class="card audit">
2026-09-16 21:45 • schedule-of-charges • tariff v5 marked CURRENT • source MC/2026/47<br>
2026-09-15 18:20 • notice register • clubhouse tariff notice linked to tariff v5<br>
2026-09-10 09:05 • pool notice • maintenance closure posted • owner: Estate Office<br>
2026-09-01 00:01 • tariff v5 • effective status activated automatically<br>
2026-08-15 08:00 • tariff v5 • member notification published<br>
2026-08-12 19:40 • governance register • MC/2026/47 resolution uploaded and hash recorded
</div>
<div class="callout" style="margin-top:14px"><strong>Production control</strong>Every edit should record editor, timestamp, reason, source authority, superseded value and the new value. Critical registers should support export and immutable archival snapshots.</div>
</section>
</main>

<footer><div class="wrap footergrid">
<div><strong>Vasanth Vihar Army RWA</strong><p>Bangalore North – 562157</p><p class="small">Prototype transparency-first member portal. Demo figures and resolutions are illustrative until replaced with verified association records.</p></div>
<div><strong>Member Essentials</strong><p class="small">Current Charges<br>Bookings<br>Rules<br>Notices<br>Documents</p></div>
<div><strong>Accountability</strong><p class="small">Decision Register<br>Financial Dashboard<br>Contracts<br>Version History<br>Audit Trail</p></div>
</div></footer>

<script>
function filterRows(){
  const q=document.getElementById('q').value.toLowerCase().trim();
  const t=document.getElementById('type').value.toLowerCase();
  document.querySelectorAll('#chargeTable tbody tr').forEach(r=>{
    const txt=r.innerText.toLowerCase();
    const okq=!q||txt.includes(q);
    const okt=!t||txt.includes(t);
    r.classList.toggle('hide',!(okq&&okt));
  });
}
</script>
</body>
</html>
`