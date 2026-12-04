<title>Tuition Desk</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,600;12..96,700&family=Figtree:wght@400;500;600;700&display=swap">
<style>
/* Layout: app shell — sidebar on wide screens, bottom tab bar on phones; white ground with sunflower-yellow highlights (light only, by request) */
:root{
  --bg:#FFFFFF; --surface:#FFFFFF; --sunk:#FFF8DC; --ink:#211C0F; --muted:#6E6650; --line:#F0E6C8;
  --accent:#FFC915; --accent-ink:#211C0F; --accent-soft:#FFF3C4; --accent-strong:#8C6800; --mari:#F08C1A; --mari-soft:#FFE9D1;
  --good:#25844F; --good-soft:#DFF3E6; --warn:#A85A00; --warn-soft:#FFE9D1; --bad:#C23B2E; --bad-soft:#FBE0DC;
  --shadow:0 1px 2px rgba(80,60,0,.06),0 6px 20px rgba(80,60,0,.07);
  --f-display:"Bricolage Grotesque","Segoe UI",system-ui,sans-serif;
  --f-body:"Figtree",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  --r:12px;
}
*{box-sizing:border-box}
html,body{height:100%}
body{background:var(--bg);color:var(--ink);font-family:var(--f-body);font-size:15px;line-height:1.5;-webkit-font-smoothing:antialiased}
h1,h2,h3{font-family:var(--f-display);margin:0;text-wrap:balance;letter-spacing:-.01em}
h1{font-size:1.45rem} h2{font-size:1.15rem} h3{font-size:1rem}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:2px solid var(--accent-strong);outline-offset:2px}
.num{font-variant-numeric:tabular-nums}
.muted{color:var(--muted)}
.small{font-size:.85rem}
.label{font-size:.72rem;font-weight:600;letter-spacing:.07em;text-transform:uppercase;color:var(--muted)}

/* shell */
.app{display:grid;grid-template-columns:1fr;min-height:100%}
.side{display:none}
.main{min-width:0;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));padding-block:12px calc(88px + env(safe-area-inset-bottom,0px))}
.wrap{max-width:880px;margin:0 auto;display:flex;flex-direction:column;gap:16px}
.topbar{display:flex;align-items:center;gap:12px;justify-content:space-between;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:10px;min-width:0}
.mark{width:38px;height:38px;border-radius:10px;background:var(--accent);color:var(--accent-ink);display:grid;place-items:center;font-family:var(--f-display);font-weight:700;font-size:1.1rem;flex:none}
.brand-t{min-width:0}
.brand-t b{display:block;font-family:var(--f-display);font-size:1.05rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.brand-t span{font-size:.8rem;color:var(--muted)}
.tabbar{position:fixed;left:0;right:0;bottom:0;z-index:20;background:var(--surface);border-top:1px solid var(--line);display:grid;grid-template-columns:repeat(5,1fr);padding:6px max(8px,env(safe-area-inset-right,0px)) calc(6px + env(safe-area-inset-bottom,0px)) max(8px,env(safe-area-inset-left,0px))}
.tab{background:none;border:0;display:flex;flex-direction:column;align-items:center;gap:2px;padding:6px 2px;border-radius:10px;color:var(--muted);font-size:.72rem;font-weight:600}
.tab svg{width:22px;height:22px}
.tab[aria-current="page"]{color:var(--accent-strong)}
.tab[aria-current="page"] svg{stroke-width:2.3}
@media (min-width:900px){
  .app{grid-template-columns:232px 1fr}
  .side{display:flex;flex-direction:column;gap:4px;position:sticky;top:0;height:100vh;padding:20px 14px;border-right:1px solid var(--line);background:var(--surface)}
  .side .brand{padding:0 6px 18px}
  .side .tab{flex-direction:row;gap:12px;font-size:.92rem;padding:10px 12px;justify-content:flex-start}
  .side .tab[aria-current="page"]{background:var(--accent-soft)}
  .tabbar{display:none}
  .topbar .brand{display:none}
  .main{padding-block:24px 40px}
}

/* components */
.card{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);padding:16px;min-width:0}
.card.flush{padding:0;overflow:hidden}
.row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.between{justify-content:space-between}
.grow{flex:1;min-width:0}
.stack{display:flex;flex-direction:column;gap:12px}
.stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
@media (min-width:640px){.stats{grid-template-columns:repeat(4,minmax(0,1fr))}}
.stat{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);padding:14px;display:flex;flex-direction:column;gap:4px;min-width:0}
.stat .v{font-family:var(--f-display);font-size:1.5rem;font-weight:700;font-variant-numeric:tabular-nums;line-height:1.1}
.stat .s{font-size:.8rem;color:var(--muted)}
.stat.hl{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.stat.hl .label,.stat.hl .s{color:inherit;opacity:.82}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;border:1px solid var(--line);background:var(--surface);border-radius:10px;padding:9px 14px;font-weight:600;font-size:.9rem;white-space:nowrap}
.btn:hover{border-color:var(--accent-strong)}
.btn.pri{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn.ghost{background:transparent;border-color:transparent;color:var(--accent-strong);padding-inline:8px}
.btn.danger{color:var(--bad);border-color:var(--bad-soft)}
.btn.danger.armed{background:var(--bad);color:var(--surface);border-color:var(--bad)}
.btn.sm{padding:6px 10px;font-size:.82rem}
.btn svg{width:16px;height:16px}
.seg{display:flex;gap:4px;background:var(--sunk);padding:4px;border-radius:11px;overflow-x:auto;scrollbar-width:none}
.seg button{border:0;background:transparent;padding:7px 12px;border-radius:8px;font-weight:600;font-size:.86rem;color:var(--muted);white-space:nowrap}
.seg button[aria-pressed="true"]{background:var(--surface);color:var(--ink);box-shadow:var(--shadow)}
.pill{display:inline-flex;align-items:center;gap:4px;border-radius:999px;padding:2px 9px;font-size:.75rem;font-weight:600;white-space:nowrap}
.pill.good{background:var(--good-soft);color:var(--good)}
.pill.warn{background:var(--warn-soft);color:var(--warn)}
.pill.bad{background:var(--bad-soft);color:var(--bad)}
.pill.info{background:var(--accent-soft);color:var(--accent-strong)}
.pill.mari{background:var(--mari-soft);color:var(--warn)}
.list{display:flex;flex-direction:column}
.item{display:flex;align-items:center;gap:12px;padding:12px 16px;border-top:1px solid var(--line);min-width:0;background:none;border-left:0;border-right:0;border-bottom:0;text-align:left;width:100%}
.item:first-child{border-top:0}
button.item:hover{background:var(--sunk)}
.av{width:38px;height:38px;border-radius:50%;display:grid;place-items:center;font-weight:700;font-size:.85rem;flex:none;background:var(--accent-soft);color:var(--accent-strong)}
.av.lg{width:56px;height:56px;font-size:1.1rem}
.it-t{font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.it-s{font-size:.82rem;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.field{display:flex;flex-direction:column;gap:5px;min-width:0}
.field>span{font-size:.8rem;font-weight:600;color:var(--muted)}
.input,select.input,textarea.input{width:100%;border:1px solid var(--line);background:var(--surface);border-radius:10px;padding:9px 11px;min-width:0}
textarea.input{resize:vertical;min-height:84px}
.grid2{display:grid;grid-template-columns:1fr;gap:12px}
@media (min-width:560px){.grid2{grid-template-columns:1fr 1fr}}
.days{display:flex;gap:6px;flex-wrap:wrap}
.days label{display:inline-flex}
.days input{position:absolute;opacity:0;pointer-events:none}
.days span{border:1px solid var(--line);border-radius:8px;padding:6px 9px;font-size:.82rem;font-weight:600;cursor:pointer}
.days input:checked+span{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.days input:focus-visible+span{outline:2px solid var(--accent-strong);outline-offset:2px}
.pa{display:flex;gap:6px;flex:none}
.pa button{width:38px;height:34px;border-radius:9px;border:1px solid var(--line);background:var(--surface);font-weight:700;font-size:.85rem;color:var(--muted)}
.pa button.on.p{background:var(--good);border-color:var(--good);color:var(--surface)}
.pa button.on.a{background:var(--bad);border-color:var(--bad);color:var(--surface)}
.btn[disabled]{opacity:.5;cursor:not-allowed}
.post{display:flex;gap:12px;padding:14px 16px;border-top:1px solid var(--line)}
.post:first-child{border-top:0}
.post-ic{align-self:flex-start;width:36px;height:36px;border-radius:10px;display:grid;place-items:center;flex:none}
.post-ic svg{width:18px;height:18px}
.post-ic.notice{background:var(--accent-soft);color:var(--accent-strong)}
.post-ic.homework{background:var(--mari-soft);color:var(--warn)}
.post-ic.event{background:var(--good-soft);color:var(--good)}
.post-b{min-width:0;flex:1}
.post-b p{margin:4px 0 0;white-space:pre-wrap;overflow-wrap:anywhere}
.datebox{width:46px;flex:none;align-self:flex-start;text-align:center;border-radius:10px;background:var(--mari-soft);color:var(--warn);padding:5px 0;line-height:1.1}
.datebox b{display:block;font-family:var(--f-display);font-size:1.15rem}
.datebox span{font-size:.68rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em}
.bar{height:8px;border-radius:99px;background:var(--sunk);overflow:hidden}
.bar i{display:block;height:100%;background:var(--good);border-radius:99px}
.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center;font-size:.78rem}
.cal .h{color:var(--muted);font-weight:600;font-size:.7rem}
.cal .d{aspect-ratio:1;max-width:100%;border-radius:8px;display:grid;place-items:center;background:var(--sunk);color:var(--muted)}
.cal .d.p{background:var(--good-soft);color:var(--good);font-weight:700}
.cal .d.a{background:var(--bad-soft);color:var(--bad);font-weight:700}
.cal .d.t{outline:2px solid var(--accent-strong)}
.tt{overflow-x:auto}
.tt table{border-collapse:collapse;width:100%;min-width:560px;font-size:.84rem}
.tt th,.tt td{border:1px solid var(--line);padding:8px;text-align:left;vertical-align:top}
.tt th{background:var(--sunk);font-weight:600}
.tt .slot{background:var(--accent-soft);color:var(--accent-strong);border-radius:8px;padding:6px 8px;margin-bottom:4px}
.tt .slot b{display:block;font-size:.82rem}
.empty{text-align:center;padding:28px 16px;color:var(--muted);display:flex;flex-direction:column;align-items:center;gap:10px}
.empty svg{width:40px;height:40px;color:var(--accent-strong);opacity:.7}
.empty b{color:var(--ink);font-family:var(--f-display);font-size:1.05rem}
.banner{display:flex;gap:10px;align-items:center;flex-wrap:wrap;padding:12px 14px;border-radius:var(--r);background:var(--mari-soft);color:var(--ink);font-size:.88rem}
.banner.info{background:var(--accent-soft)}
.banner .grow{min-width:200px}
.marks td input{width:76px}
.tbl{overflow-x:auto}
.tbl table{border-collapse:collapse;width:100%;font-size:.88rem}
.tbl th,.tbl td{padding:9px 12px;border-top:1px solid var(--line);text-align:left;white-space:nowrap}
.tbl th{font-size:.72rem;letter-spacing:.06em;text-transform:uppercase;color:var(--muted);border-top:0}
.tbl td.r,.tbl th.r{text-align:right}
/* sheet */
.scrim{position:fixed;inset:0;z-index:40;background:rgba(8,18,15,.45);display:flex;align-items:flex-end;justify-content:center}
.sheet{background:var(--surface);width:100%;max-width:560px;max-height:92%;overflow:auto;border-radius:18px 18px 0 0;padding:18px max(18px,env(safe-area-inset-right,0px)) calc(18px + env(safe-area-inset-bottom,0px)) max(18px,env(safe-area-inset-left,0px));display:flex;flex-direction:column;gap:14px}
@media (min-width:640px){.scrim{align-items:center}.sheet{border-radius:18px;max-height:88%}}
.sheet-h{display:flex;align-items:center;justify-content:space-between;gap:10px}
.x{border:0;background:var(--sunk);width:34px;height:34px;border-radius:50%;display:grid;place-items:center;flex:none}
.x svg{width:18px;height:18px}
.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(84px + env(safe-area-inset-bottom,0px));z-index:60;background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:10px;font-weight:600;font-size:.88rem;box-shadow:var(--shadow);max-width:calc(100% - 32px)}
@media (min-width:900px){.toast{bottom:24px}}
.fab-row{display:flex;gap:8px;flex-wrap:wrap}
.child{display:flex;gap:14px;align-items:center;background:var(--accent);color:var(--accent-ink);border-radius:var(--r);padding:16px}
.child .av{background:rgba(255,255,255,.5);color:inherit}
.child .muted{color:inherit;opacity:.8}
@media (prefers-reduced-motion:no-preference){.sheet{animation:up .18s ease-out}@keyframes up{from{transform:translateY(16px);opacity:.6}}}
</style>

<div class="app">
  <nav class="side" id="side" aria-label="Sections"></nav>
  <main class="main"><div class="wrap" id="view"></div></main>
</div>
<nav class="tabbar" id="tabbar" aria-label="Sections"></nav>
<div id="sheetRoot"></div>
<div id="toastRoot"></div>

<script>
/* ---------- icons ---------- */
const I = (d) => `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">${d}</svg>`;
const IC = {
  home: I('<path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V21h14V9.5"/><path d="M10 21v-6h4v6"/>'),
  users: I('<circle cx="9" cy="8" r="3.5"/><path d="M2.5 20c.6-3.6 3.3-5.5 6.5-5.5s5.9 1.9 6.5 5.5"/><circle cx="17" cy="9" r="2.6"/><path d="M17.5 14.6c2.3.3 3.7 2 4 4.4"/>'),
  check: I('<rect x="3" y="4" width="18" height="17" rx="2.5"/><path d="M3 9h18M8 2.5v3M16 2.5v3"/><path d="m8.5 14.5 2.3 2.3 4.7-4.6"/>'),
  rupee: I('<path d="M6 4h12M6 8.5h12M9 4c4.5 0 6 2.3 6 4.5S13 13 9 13H7.5l7 7.5"/>'),
  board: I('<rect x="3" y="4" width="18" height="13" rx="2"/><path d="M8 21h8M12 17v4M7 9h6M7 12.5h9"/>'),
  plus: I('<path d="M12 5v14M5 12h14"/>'),
  x: I('<path d="M6 6l12 12M18 6 6 18"/>'),
  megaphone: I('<path d="M3 11v2a1 1 0 0 0 1 1h3l6 4V6L7 10H4a1 1 0 0 0-1 1Z"/><path d="M17 8.5a5 5 0 0 1 0 7"/>'),
  book: I('<path d="M4 5.5A2.5 2.5 0 0 1 6.5 3H20v15H6.5A2.5 2.5 0 0 0 4 20.5v-15Z"/><path d="M4 20.5A2.5 2.5 0 0 0 6.5 23H20v-5"/>'),
  star: I('<path d="m12 3 2.7 5.6 6.1.9-4.4 4.3 1 6.1L12 17l-5.4 2.9 1-6.1L3.2 9.5l6.1-.9Z"/>'),
  clock: I('<circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>'),
  eye: I('<path d="M2 12s3.6-7 10-7 10 7 10 7-3.6 7-10 7S2 12 2 12Z"/><circle cx="12" cy="12" r="3"/>'),
  gear: I('<circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.7 1.7 0 0 0 .3 1.8l.1.1a2 2 0 1 1-2.8 2.8l-.1-.1a1.7 1.7 0 0 0-1.8-.3 1.7 1.7 0 0 0-1 1.5V21a2 2 0 1 1-4 0v-.1a1.7 1.7 0 0 0-1.1-1.5 1.7 1.7 0 0 0-1.8.3l-.1.1a2 2 0 1 1-2.8-2.8l.1-.1a1.7 1.7 0 0 0 .3-1.8 1.7 1.7 0 0 0-1.5-1H3a2 2 0 1 1 0-4h.1a1.7 1.7 0 0 0 1.5-1.1 1.7 1.7 0 0 0-.3-1.8l-.1-.1a2 2 0 1 1 2.8-2.8l.1.1a1.7 1.7 0 0 0 1.8.3H9a1.7 1.7 0 0 0 1-1.5V3a2 2 0 1 1 4 0v.1a1.7 1.7 0 0 0 1 1.5 1.7 1.7 0 0 0 1.8-.3l.1-.1a2 2 0 1 1 2.8 2.8l-.1.1a1.7 1.7 0 0 0-.3 1.8V9a1.7 1.7 0 0 0 1.5 1H21a2 2 0 1 1 0 4h-.1a1.7 1.7 0 0 0-1.5 1Z"/>'),
  chat: I('<path d="M21 12a8.5 8.5 0 0 1-12.6 7.4L3 21l1.6-5.2A8.5 8.5 0 1 1 21 12Z"/>'),
  copy: I('<rect x="9" y="9" width="12" height="12" rx="2"/><path d="M5 15V5a2 2 0 0 1 2-2h10"/>'),
  trophy: I('<path d="M8 21h8M12 17v4M7 4h10v5a5 5 0 0 1-10 0V4Z"/><path d="M17 5h3v2a3 3 0 0 1-3 3M7 5H4v2a3 3 0 0 0 3 3"/>'),
  grid: I('<rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M3 15h18M9 3v18M15 3v18"/>'),
  back: I('<path d="M15 18l-6-6 6-6"/>'),
};

/* ---------- utilities ---------- */
const esc = (v) => String(v ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
const pad = n => String(n).padStart(2, '0');
const isoDate = d => `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
const today = () => isoDate(new Date());
const monthKey = d => `${d.getFullYear()}-${pad(d.getMonth()+1)}`;
const MONTHS = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
const DAYS = ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'];
const parseD = s => { const [y,m,d] = String(s||'').split('-').map(Number); return new Date(y, (m||1)-1, d||1); };
const fmtDate = s => { if (!s) return ''; const d = parseD(s); return `${d.getDate()} ${MONTHS[d.getMonth()]} ${d.getFullYear()}`; };
const fmtShort = s => { if (!s) return ''; const d = parseD(s); return `${d.getDate()} ${MONTHS[d.getMonth()]}`; };
const fmtMonth = k => { const [y,m] = k.split('-').map(Number); return `${['January','February','March','April','May','June','July','August','September','October','November','December'][m-1]} ${y}`; };
const dayName = s => DAYS[(parseD(s).getDay()+6)%7];
const fmtTime = t => { if (!t) return ''; let [h,m] = t.split(':').map(Number); const ap = h>=12?'PM':'AM'; h = h%12||12; return `${h}:${pad(m)} ${ap}`; };
const inr = n => '₹' + Math.round(Number(n)||0).toLocaleString('en-IN');
const initials = n => String(n||'?').trim().split(/\s+/).slice(0,2).map(w=>w[0]).join('').toUpperCase();
const digits = s => String(s||'').replace(/\D/g,'');
const waLink = (phone, text) => { let p = digits(phone); if (p.length === 10) p = '91' + p; return `https://wa.me/${p}?text=${encodeURIComponent(text)}`; };

/* ---------- state ---------- */
const COLS = ['students','batches','attendance','fees','board','exams','settings'];
const S = { students:[], batches:[], attendance:[], fees:[], board:[], exams:[], settings:[] };
const UI = {
  tab: 'home', boardTab: 'notice', stuQ: '', stuBatch: '',
  attBatch: '', attDate: today(), attDraft: null,
  feeMonth: monthKey(new Date()), feeFilter: 'all',
  parentMode: false, parentStudent: '',
};
let db = null, user = null, isAdmin = true, mode = 'loading', loadedCols = new Set(), loadTimer = null, slowNote = false, writeBlocked = false;

const byId = (col, id) => S[col].find(x => x.id === id);
const batchName = id => byId('batches', id)?.name || 'No batch';
const settings = () => S.settings.find(x => x.id === 'app') || {};
const instName = () => settings().name || 'My Tuition Classes';
const hasSample = () => COLS.some(c => S[c].some(x => x.sample));
</script>

<script>
/* ---------- data layer ---------- */
function setCol(col, docs) {
  const order = { students:'name', batches:'start', board:'date', exams:'date', fees:'date', attendance:'date' }[col];
  docs.sort((a,b) => String(a[order]||'').localeCompare(String(b[order]||''), 'en', {numeric:true}));
  if (['board','exams','fees'].includes(col)) docs.reverse();
  S[col] = docs;
}
async function save(col, id, data) {
  const body = JSON.parse(JSON.stringify(data)); delete body.id;
  if (mode !== 'db') {
    const list = S[col].filter(x => x.id !== id); list.push({ id, ...body }); setCol(col, list); render(); return true;
  }
  try { await db.collection(col).doc(id).set(body); return true; }
  catch (e) { return writeFail(e); }
}
async function remove(col, id) {
  if (mode !== 'db') { setCol(col, S[col].filter(x => x.id !== id)); render(); return true; }
  try { await db.collection(col).doc(id).delete(); return true; }
  catch (e) { return writeFail(e); }
}
function writeFail(e) {
  if (e && e.code === 'invalid_argument') { writeBlocked = true; isAdmin = false; toast('You can view this page but not change it.'); render(); }
  else if (e && e.code === 'quota_exceeded') toast('Storage is full. Delete old records to add new ones.');
  else toast("Couldn't save. Check your connection and try again.");
  return false;
}

async function boot() {
  render();
  try { db = await claude.use('db'); } catch (_) { db = null; }
  try { user = await claude.use('user'); } catch (_) { user = null; }
  if (user) { try { isAdmin = !!(await user.canEdit()); } catch (_) {} }
  if (!db) { mode = 'local'; isAdmin = true; render(); return; }
  mode = 'db';
  if (!isAdmin) UI.parentMode = true;
  loadTimer = setTimeout(() => { slowNote = true; render(); }, 10000);
  COLS.forEach(col => {
    db.collection(col).onSnapshot(snap => {
      setCol(col, snap.docs.map(d => ({ id: d.id, ...d.data
