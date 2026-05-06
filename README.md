# rowing-log<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Row Log">
<title>Stroke by Stroke</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<style>
  :root {
    --bg: #080810;
    --surface: #0f0f1a;
    --border: #1a1a2e;
    --gold: #c9a84c;
    --gold-dim: #7a6030;
    --water: #4a9ebb;
    --land: #bb6b4a;
    --other: #7a9b6a;
    --intensity: #a06abf;
    --text: #e8e4d8;
    --muted: #6a6a80;
    --dim: #3a3a50;
    --safe-top: env(safe-area-inset-top, 0px);
    --safe-bottom: env(safe-area-inset-bottom, 0px);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  body {
    background: var(--bg); color: var(--text);
    font-family: Georgia, 'Times New Roman', serif;
    min-height: 100vh; min-height: 100dvh;
    overscroll-behavior: none;
  }
  /* Header */
  #header {
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    padding: calc(var(--safe-top) + 16px) 16px 0;
    position: sticky; top: 0; z-index: 100;
  }
  #header-top { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 14px; }
  #header-label { font-size: 10px; letter-spacing: 4px; color: var(--gold); text-transform: uppercase; margin-bottom: 3px; }
  #header-title { font-size: 21px; font-weight: 700; color: var(--text); letter-spacing: -0.5px; }
  #header-btns { display: flex; gap: 7px; }
  .hbtn {
    padding: 6px 11px; border-radius: 6px; border: 1px solid;
    font-family: Georgia, serif; font-size: 11px; cursor: pointer;
    background: transparent; transition: opacity .15s;
  }
  .hbtn:active { opacity: .6; }
  #nav { display: flex; gap: 2px; }
  .nav-btn {
    padding: 8px 16px; border: none; background: transparent;
    font-family: Georgia, serif; font-size: 12px; letter-spacing: 1px;
    cursor: pointer; color: var(--muted);
    border-bottom: 2px solid transparent; transition: all .2s;
  }
  .nav-btn.active { color: var(--gold); border-bottom-color: var(--gold); }

/* Content */
#content { padding: 18px 16px calc(var(–safe-bottom) + 24px); max-width: 540px; margin: 0 auto; }

/* Form elements */
.label {
font-size: 10px; letter-spacing: 2px; text-transform: uppercase;
color: var(–muted); margin-bottom: 6px; display: block;
}
.label.auto { color: var(–gold); }
.label .auto-tag { font-size: 8px; }
input[type=text], input[type=number], input[type=date], textarea {
width: 100%; padding: 10px 12px;
background: var(–surface); border: 1px solid var(–border);
border-radius: 6px; color: var(–text);
font-size: 14px; font-family: Georgia, serif;
outline: none; appearance: none; -webkit-appearance: none;
transition: border-color .2s;
}
input[type=text]:focus, input[type=number]:focus, input[type=date]:focus, textarea:focus {
border-color: var(–gold);
}
input.auto-filled { border-color: rgba(201,168,76,.5); color: var(–gold); }
textarea { height: 88px; resize: vertical; }
input[type=date]::-webkit-calendar-picker-indicator { filter: invert(.5); }

.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.grid3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; }
.mb { margin-bottom: 16px; }
.mb-sm { margin-bottom: 10px; }

/* Type buttons */
.type-btn {
flex: 1; padding: 12px 6px; border: 1px solid var(–border);
border-radius: 8px; background: transparent; color: var(–muted);
font-size: 13px; font-family: Georgia, serif; cursor: pointer;
transition: all .15s;
}
.type-btn:active { opacity: .7; }

/* Pill buttons */
.pill {
padding: 7px 13px; border: 1px solid var(–border);
border-radius: 20px; background: transparent; color: var(–muted);
font-size: 12px; font-family: Georgia, serif; cursor: pointer;
transition: all .15s;
}
.pill:active { opacity: .7; }
.pills { display: flex; flex-wrap: wrap; gap: 6px; }

/* Slider */
.slider-wrap { }
.slider-header { display: flex; justify-content: space-between; margin-bottom: 5px; }
.slider-val { font-size: 14px; font-weight: 700; }
input[type=range] { width: 100%; cursor: pointer; height: 4px; border-radius: 2px; border: none; padding: 0; background: var(–dim); }
input[type=range]::-webkit-slider-thumb { -webkit-appearance: none; width: 20px; height: 20px; border-radius: 50%; cursor: pointer; }
.slider-ends { display: flex; justify-content: space-between; font-size: 9px; color: var(–dim); margin-top: 3px; }
input[type=range] { background: linear-gradient(to right, var(–slider-color, var(–dim)) 0%, var(–slider-color, var(–dim)) var(–slider-pct, 0%), var(–dim) var(–slider-pct, 0%), var(–dim) 100%) !important; }
.slider-touched input[type=range] { background: linear-gradient(to right, var(–slider-color) 0%, var(–slider-color) var(–slider-pct), var(–dim) var(–slider-pct), var(–dim) 100%) !important; }

/* Submit btn */
#submit-btn {
width: 100%; padding: 15px; border: none; border-radius: 8px;
background: linear-gradient(135deg, var(–gold), var(–gold-dim));
color: var(–bg); font-size: 13px; font-weight: 700;
font-family: Georgia, serif; letter-spacing: 1px; cursor: pointer;
transition: all .3s; margin-top: 6px;
}
#submit-btn.saved { background: #2a4a2a; color: #80c080; }
#submit-btn:active { opacity: .8; }

/* History cards */
.entry-card {
background: var(–surface); border: 1px solid var(–border);
border-radius: 8px; padding: 14px; margin-bottom: 10px;
border-left-width: 3px;
}
.entry-top { display: flex; justify-content: space-between; align-items: flex-start; }
.entry-date { font-size: 12px; color: var(–gold); font-weight: 700; }
.tag {
font-size: 10px; padding: 2px 7px; border-radius: 4px;
display: inline-block; margin-left: 6px;
}
.entry-metrics { font-size: 12px; color: var(–muted); display: flex; flex-wrap: wrap; gap: 10px; margin-top: 4px; }
.entry-scores { font-size: 12px; display: flex; gap: 10px; flex-wrap: wrap; margin-top: 4px; }
.entry-note { font-size: 12px; color: #a09880; margin-top: 7px; font-style: italic; line-height: 1.5; }
.del-btn {
background: transparent; border: none; color: var(–dim);
font-size: 20px; cursor: pointer; padding: 0 0 0 10px; line-height: 1;
}
.del-btn:active { color: #bb4a4a; }

/* Charts */
.chart-card {
background: var(–surface); border: 1px solid var(–border);
border-radius: 10px; padding: 14px; margin-bottom: 14px;
}
.chart-title { font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(–muted); margin-bottom: 12px; }
.chart-hint { font-size: 10px; color: var(–muted); font-style: italic; margin-bottom: 8px; }
canvas { max-width: 100%; }

/* Stat bars */
.stat-section { margin-bottom: 12px; }
.stat-label-row { display: flex; justify-content: space-between; margin-bottom: 4px; font-size: 11px; }
.stat-bars { display: flex; gap: 8px; }
.stat-bar-wrap { flex: 1; }
.stat-bar-header { display: flex; justify-content: space-between; font-size: 11px; color: var(–muted); margin-bottom: 3px; }
.stat-bar-val { font-weight: 700; }
.stat-bar-bg { height: 5px; background: var(–border); border-radius: 3px; }
.stat-bar-fill { height: 100%; border-radius: 3px; transition: width .5s; }

/* Filter tabs */
.filter-tabs { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 18px; }
.ftab {
padding: 6px 12px; border-radius: 6px; border: 1px solid var(–border);
background: transparent; color: var(–muted);
font-size: 11px; font-family: Georgia, serif; cursor: pointer;
transition: all .15s;
}
.ftab:active { opacity: .7; }

/* Empty state */
.empty { text-align: center; padding: 60px 20px; color: var(–dim); font-style: italic; font-size: 13px; }

/* Section metric label */
.metric-label { font-size: 10px; letter-spacing: 2px; text-transform: uppercase; margin-bottom: 6px; }
</style>

</head>
<body>

<div id="header">
  <div id="header-top">
    <div>
      <div id="header-label">M1X · Training Log</div>
      <div id="header-title">Stroke by Stroke</div>
    </div>
    <div id="header-btns">
      <button class="hbtn" style="border-color:rgba(201,168,76,.3);color:var(--gold)" onclick="exportCSV()">↓ Export</button>
      <button class="hbtn" style="border-color:rgba(58,58,80,.5);color:var(--muted)" onclick="document.getElementById('importFile').click()">↑ Import</button>
      <input type="file" id="importFile" accept=".csv" style="display:none" onchange="importCSV(event)">
    </div>
  </div>
  <div id="nav">
    <button class="nav-btn active" onclick="showView('log')">LOG</button>
    <button class="nav-btn" onclick="showView('graphs')">GRAPHS</button>
    <button class="nav-btn" onclick="showView('history')">HISTORY</button>
  </div>
</div>

<div id="content"></div>

<script>
// ── State ─────────────────────────────────────────────────────────
const KEY = 'rowing-log-v3';
let entries = [];
let currentView = 'log';
let filterType = 'All';
let charts = {};

const SUBCATS = {
  Water: ['Single','Double','Quad'],
  Land: ['Erg','Weights','Static Bike'],
  Other: ['Run','Physio','Stretching','Body Workout']
};
const TYPE_COLOR = { Water:'#4a9ebb', Land:'#bb6b4a', Other:'#7a9b6a' };
const TYPE_EMOJI = { Water:'🌊', Land:'🏋️', Other:'🔄' };

let form = freshForm();
let autoCalc = { split: false, duration: false, distance: false };

function freshForm() {
  return {
    date: today(), type:'', subcat:'',
    distance:'', duration:'', durMin:'', durSec:'', split:'',
    feel:'', performance:'', intensity:'',
    description:''
  };
}
function today() { return new Date().toISOString().split('T')[0]; }

// Combine min+sec fields into decimal minutes for maths
function combineDuration(min, sec) {
  const m = parseFloat(min)||0, s = parseFloat(sec)||0;
  if (min==='' && sec==='') return '';
  return ((m * 60 + s) / 60).toFixed(4);
}

// Split decimal minutes back into {min, sec} for display
function splitDuration(decMin) {
  if (!decMin) return { min:'', sec:'' };
  const totalSec = Math.round(parseFloat(decMin) * 60);
  return { min: String(Math.floor(totalSec/60)), sec: String(totalSec%60) };
}

function handleDuration() {
  const min = document.getElementById('f-dur-min')?.value ?? '';
  const sec = document.getElementById('f-dur-sec')?.value ?? '';
  form.durMin = min; form.durSec = sec;
  const combined = combineDuration(min, sec);
  if (autoCalc.split) form.split='';
  if (autoCalc.distance) form.distance='';
  updateField('duration', combined);
}

// ── Persistence ───────────────────────────────────────────────────
function load() {
  try { entries = JSON.parse(localStorage.getItem(KEY) || '[]'); } catch { entries = []; }
}
function save() {
  try { localStorage.setItem(KEY, JSON.stringify(entries)); } catch {}
}

// ── Math helpers ──────────────────────────────────────────────────
function splitToSec(s) {
  if (!s) return null;
  const p = String(s).split(':');
  if (p.length === 2) {
    const m = parseInt(p[0]), sec = parseFloat(p[1]);
    if (!isNaN(m) && !isNaN(sec)) return m * 60 + sec;
  }
  const n = parseFloat(s); return isNaN(n) ? null : n;
}
function secToSplit(s) {
  const m = Math.floor(s / 60);
  const sec = Math.round(s % 60).toString().padStart(2,'0');
  return m + ':' + sec;
}
function calcSplit(dist, dur) {
  if (!dist || !dur) return null;
  const totalSec = parseFloat(dur) * 60;
  const segs = (parseFloat(dist) * 1000) / 500;
  return secToSplit(totalSec / segs);
}
function calcDuration(dist, splitStr) {
  const ss = splitToSec(splitStr);
  if (!dist || !ss) return null;
  const segs = (parseFloat(dist) * 1000) / 500;
  return (segs * ss / 60).toFixed(1);
}
function calcDistance(splitStr, dur) {
  const ss = splitToSec(splitStr);
  if (!ss || !dur) return null;
  const totalSec = parseFloat(dur) * 60;
  return ((totalSec / ss) * 500 / 1000).toFixed(2);
}
function avg(arr) {
  const v = arr.filter(x => x != null && !isNaN(x)).map(Number);
  return v.length ? v.reduce((a,b)=>a+b,0)/v.length : null;
}

// ── Auto-calc ─────────────────────────────────────────────────────
function updateField(key, val) {
  form[key] = val;
  autoCalc = { split:false, duration:false, distance:false };
  const hd = form.distance !== '', ht = form.duration !== '', hs = form.split !== '';
  if (hd && ht && !hs) { const s = calcSplit(form.distance, form.duration); if(s){ form.split=s; autoCalc.split=true; } }
  else if (hd && hs && !ht) {
    const d = calcDuration(form.distance, form.split);
    if(d){ form.duration=d; autoCalc.duration=true;
      const ds = splitDuration(d); form.durMin=ds.min; form.durSec=ds.sec; }
  }
  else if (hs && ht && !hd) { const dist = calcDistance(form.split, form.duration); if(dist){ form.distance=dist; autoCalc.distance=true; } }
  patchAutoCalc();
}

function patchAutoCalc() {
  const focused = document.activeElement;
  const distEl = document.getElementById('f-distance');
  if (distEl && distEl !== focused) { distEl.value = form.distance; distEl.classList.toggle('auto-filled', !!autoCalc.distance); }
  const splitEl = document.getElementById('f-split');
  if (splitEl && splitEl !== focused) { splitEl.value = form.split; splitEl.classList.toggle('auto-filled', !!autoCalc.split); }
  const durMin = document.getElementById('f-dur-min');
  const durSec = document.getElementById('f-dur-sec');
  if (durMin && durSec && durMin !== focused && durSec !== focused) {
    durMin.value = form.durMin || ''; durSec.value = form.durSec || '';
    durMin.classList.toggle('auto-filled', !!autoCalc.duration);
    durSec.classList.toggle('auto-filled', !!autoCalc.duration);
  }
  ['distance','duration','split'].forEach(k => {
    const lbl = document.getElementById('lbl-'+k);
    if (!lbl) return;
    lbl.className = 'label' + (autoCalc[k] ? ' auto' : '');
    let tag = lbl.querySelector('.auto-tag');
    if (autoCalc[k] && !tag) { tag = document.createElement('span'); tag.className='auto-tag'; tag.textContent=' \u25CF AUTO'; lbl.appendChild(tag); }
    else if (!autoCalc[k] && tag) tag.remove();
  });
}

// ── Views ─────────────────────────────────────────────────────────
function showView(v) {
  currentView = v;
  document.querySelectorAll('.nav-btn').forEach((b,i) => {
    b.classList.toggle('active', ['log','graphs','history'][i] === v);
  });
  destroyCharts();
  render();
}

function render() {
  if (currentView === 'log') renderLog();
  else if (currentView === 'graphs') renderGraphs();
  else renderHistory();
}

// ── LOG VIEW ──────────────────────────────────────────────────────
function renderLog() {
  const c = document.getElementById('content');
  c.innerHTML = `
    <!-- Date -->
    <div class="mb">
      <label class="label">Date</label>
      <input type="date" id="f-date" value="${form.date}">
    </div>

    <!-- Type -->
    <div class="mb">
      <label class="label">Session Type</label>
      <div style="display:flex;gap:8px">
        ${['Water','Land','Other'].map(t => `
          <button class="type-btn" id="type-${t}" onclick="selectType('${t}')"
            style="${form.type===t ? `border-color:${TYPE_COLOR[t]};background:${TYPE_COLOR[t]}18;color:${TYPE_COLOR[t]}` : ''}">
            ${TYPE_EMOJI[t]} ${t}
          </button>`).join('')}
      </div>
    </div>

    <!-- Subcategory -->
    ${form.type ? `
    <div class="mb">
      <label class="label">${form.type==='Water' ? 'Boat Type' : 'Activity'}</label>
      <div class="pills">
        ${SUBCATS[form.type].map(s => `
          <button class="pill" onclick="selectSubcat('${s}')"
            style="${form.subcat===s ? `border-color:${TYPE_COLOR[form.type]};background:${TYPE_COLOR[form.type]}18;color:${TYPE_COLOR[form.type]}` : ''}">
            ${s}
          </button>`).join('')}
      </div>
    </div>` : ''}

    <!-- Performance data -->
    <div class="mb">
      <label class="label">Performance Data <span style="color:var(--dim);font-size:9px;letter-spacing:1px">(any two auto-fills the third)</span></label>
      <div class="grid3">
        <!-- Distance -->
        <div>
          <label id="lbl-distance" class="label ${autoCalc.distance?'auto':''}">Distance (km)${autoCalc.distance?'<span class="auto-tag"> ● AUTO</span>':''}</label>
          <input type="text" inputmode="decimal" id="f-distance" placeholder="3.5"
            value="${form.distance}"
            class="${autoCalc.distance?'auto-filled':''}"
            oninput="handleField('distance', this.value)">
        </div>
        <!-- Duration: min + sec -->
        <div>
          <label id="lbl-duration" class="label ${autoCalc.duration?'auto':''}">Duration${autoCalc.duration?'<span class="auto-tag"> ● AUTO</span>':''}</label>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:4px">
            <div style="position:relative">
              <input type="number" id="f-dur-min" placeholder="17" step="1" min="0"
                value="${form.durMin||''}"
                class="${autoCalc.duration?'auto-filled':''}"
                style="padding-right:28px"
                oninput="handleDuration()">
              <span style="position:absolute;right:7px;top:50%;transform:translateY(-50%);font-size:9px;color:var(--muted);pointer-events:none">min</span>
            </div>
            <div style="position:relative">
              <input type="number" id="f-dur-sec" placeholder="30" step="1" min="0" max="59"
                value="${form.durSec||''}"
                class="${autoCalc.duration?'auto-filled':''}"
                style="padding-right:28px"
                oninput="handleDuration()">
              <span style="position:absolute;right:7px;top:50%;transform:translateY(-50%);font-size:9px;color:var(--muted);pointer-events:none">sec</span>
            </div>
          </div>
        </div>
        <!-- Split -->
        <div>
          <label id="lbl-split" class="label ${autoCalc.split?'auto':''}">Split /500m${autoCalc.split?'<span class="auto-tag"> ● AUTO</span>':''}</label>
          <input type="text" id="f-split" placeholder="1:52"
            value="${form.split}"
            class="${autoCalc.split?'auto-filled':''}"
            oninput="handleField('split', this.value)">
        </div>
      </div>
    </div>

    <!-- Sliders -->
    <div class="grid3 mb">
      ${sliderHTML('feel','Energy','var(--water)')}
      ${sliderHTML('performance','Performance','var(--gold)')}
      ${sliderHTML('intensity','Intensity','var(--intensity)')}
    </div>

    <!-- Description -->
    <div class="mb">
      <label class="label">Notes / Description</label>
      <textarea id="f-desc" placeholder="Why did you perform the way you did? Weather, sleep, fatigue, what clicked...">${form.description}</textarea>

```
</div>

<button id="submit-btn" onclick="submitForm()">LOG SESSION →</button>
```

`;

// Bind date
document.getElementById(‘f-date’).addEventListener(‘change’, e => { form.date = e.target.value; });
document.getElementById(‘f-desc’).addEventListener(‘input’, e => { form.description = e.target.value; });

// Init sliders
[‘feel’,‘performance’,‘intensity’].forEach(k => initSlider(k));
}

function sliderHTML(key, label, color) {
const val = form[key];
const pct = val ? ((parseInt(val)-1)/9*100).toFixed(0)+’%’ : ‘44%’;
const trackColor = val ? color : ‘var(–dim)’;
return ` <div class="slider-wrap slider-touched" style="--slider-color:${trackColor};--slider-pct:${pct}"> <div class="slider-header"> <label class="label" style="margin-bottom:0">${label}</label> <span class="slider-val" id="sv-${key}" style="color:${val?color:'var(--dim)'}">${val||'—'}</span> </div> <input type="range" min="1" max="10" id="sl-${key}" value="${val||5}" style="accent-color:${color}"> <div class="slider-ends"><span>1</span><span>10</span></div> </div>`;
}

function initSlider(key) {
const sl = document.getElementById(‘sl-’+key);
const sv = document.getElementById(‘sv-’+key);
if (!sl) return;
const color = key===‘feel’?‘var(–water)’:key===‘performance’?‘var(–gold)’:‘var(–intensity)’;

function activate() {
if (!form[key]) {
form[key] = sl.value;
sv.textContent = sl.value;
sv.style.color = color;
const pct = ((parseInt(sl.value)-1)/9*100).toFixed(0)+’%’;
sl.closest(’.slider-wrap’).classList.add(‘slider-touched’);
sl.closest(’.slider-wrap’).style.setProperty(’–slider-pct’, pct);
}
}

sl.addEventListener(‘input’, () => {
form[key] = sl.value;
sv.textContent = sl.value;
sv.style.color = color;
const pct = ((parseInt(sl.value)-1)/9*100).toFixed(0)+’%’;
sl.closest(’.slider-wrap’).classList.add(‘slider-touched’);
sl.closest(’.slider-wrap’).style.setProperty(’–slider-pct’, pct);
});
// Only register value on deliberate interaction
sl.addEventListener(‘mousedown’, activate);
sl.addEventListener(‘touchstart’, activate, {passive:true});
}

function handleField(key, val) {
// Clear stale auto-fills before recalculating
if (key===‘distance’) { if(autoCalc.split) form.split=’’; if(autoCalc.duration){ form.duration=’’; form.durMin=’’; form.durSec=’’; } }
if (key===‘duration’) { if(autoCalc.split) form.split=’’; if(autoCalc.distance) form.distance=’’; }
if (key===‘split’)    { if(autoCalc.duration){ form.duration=’’; form.durMin=’’; form.durSec=’’; } if(autoCalc.distance) form.distance=’’; }
updateField(key, val);
}

function selectType(t) {
form.type = t; form.subcat = ‘’;
renderLog();
}
function selectSubcat(s) {
form.subcat = form.subcat === s ? ‘’ : s;
renderLog();
}

function submitForm() {
if (!form.type || !form.date) {
alert(‘Please select a session type and date.’); return;
}
entries.unshift({ …form, id: Date.now() });
save();
form = freshForm();
autoCalc = { split:false, duration:false, distance:false };
const btn = document.getElementById(‘submit-btn’);
btn.textContent = ‘✓ LOGGED’; btn.classList.add(‘saved’);
setTimeout(() => renderLog(), 1500);
}

// ── GRAPHS VIEW ───────────────────────────────────────────────────
function destroyCharts() {
Object.values(charts).forEach(c => { try { c.destroy(); } catch {} });
charts = {};
}

function renderGraphs() {
const c = document.getElementById(‘content’);
if (entries.length < 2) {
c.innerHTML = ‘<div class="empty">Log at least 2 sessions to see graphs.</div>’; return;
}

const filtered = filterType===‘All’ ? entries : entries.filter(e=>e.type===filterType);
const sorted = […filtered].sort((a,b)=>a.date.localeCompare(b.date));
const waterAll = […entries].filter(e=>e.type===‘Water’).sort((a,b)=>a.date.localeCompare(b.date));
const landAll  = […entries].filter(e=>e.type===‘Land’).sort((a,b)=>a.date.localeCompare(b.date));

c.innerHTML = ` <div class="filter-tabs"> ${['All','Water','Land','Other'].map(t=>`
<button class="ftab" onclick="setFilter('${t}')"
style="${filterType===t?`border-color:${TYPE_COLOR[t]||'var(--gold)'};background:${TYPE_COLOR[t]||'var(--gold)'}15;color:${TYPE_COLOR[t]||'var(--gold)'}`:''}">${t}</button>
`).join(’’)}
</div>

```
<!-- Feel/Perf/Intensity over time -->
<div class="chart-card">
  <div class="chart-title">Feel, Performance & Intensity Over Time</div>
  <canvas id="ch-time" height="180"></canvas>
</div>

<!-- Feel vs Performance scatter -->
<div class="chart-card">
  <div class="chart-title">Feel vs Performance</div>
  <div class="chart-hint">Each dot = one session. Top-right = high feel → high performance.</div>
  <canvas id="ch-fp" height="200"></canvas>
</div>

<!-- Intensity vs Performance scatter -->
<div class="chart-card">
  <div class="chart-title">Intensity vs Performance</div>
  <div class="chart-hint">Does going harder produce better results for you?</div>
  <canvas id="ch-ip" height="200"></canvas>
</div>

${waterAll.filter(e=>splitToSec(e.split)).length>=2 ? `
<div class="chart-card">
  <div class="chart-title">Water Split Over Time (/500m)</div>
  <div class="chart-hint">Y-axis inverted — lower = faster.</div>
  <canvas id="ch-split" height="160"></canvas>
</div>` : ''}

${waterAll.length>0 && landAll.length>0 ? `
<div class="chart-card">
  <div class="chart-title">Water vs Land — Average Scores</div>
  ${['feel','performance','intensity'].map(m=>`
    <div class="stat-section">
      <div class="metric-label" style="color:${m==='feel'?'var(--water)':m==='performance'?'var(--gold)':'var(--intensity)'}">${m}</div>
      <div class="stat-bars">
        ${statBarHTML('🌊 Water', avg(waterAll.map(e=>parseFloat(e[m])||null)), m==='feel'?'#4a9ebb':m==='performance'?'#c9a84c':'#a06abf')}
        ${statBarHTML('🏋️ Land',  avg(landAll.map(e=>parseFloat(e[m])||null)),  m==='feel'?'#4a9ebb':m==='performance'?'#c9a84c':'#a06abf')}
      </div>
    </div>`).join('')}
</div>` : ''}
```

`;

// Shared chart defaults
Chart.defaults.color = ‘#6a6a80’;
Chart.defaults.font.family = ‘Georgia, serif’;

const gridColor = ‘#1a1a2e’;
const tooltipOpts = {
backgroundColor: ‘#0f0f1a’,
borderColor: ‘#1a1a2e’,
borderWidth: 1,
titleColor: ‘#c9a84c’,
bodyColor: ‘#e8e4d8’,
padding: 10,
};

// 1. Over time
const labels = sorted.map(e=>e.date.slice(5));
charts.time = new Chart(document.getElementById(‘ch-time’), {
type: ‘line’,
data: {
labels,
datasets: [
{ label:‘Feel’, data: sorted.map(e=>parseFloat(e.feel)||null), borderColor:’#4a9ebb’, backgroundColor:’#4a9ebb22’, borderWidth:2, pointRadius:3, tension:.3, spanGaps:true },
{ label:‘Performance’, data: sorted.map(e=>parseFloat(e.performance)||null), borderColor:’#c9a84c’, backgroundColor:’#c9a84c22’, borderWidth:2, pointRadius:3, tension:.3, spanGaps:true },
{ label:‘Intensity’, data: sorted.map(e=>parseFloat(e.intensity)||null), borderColor:’#a06abf’, backgroundColor:’#a06abf11’, borderWidth:2, pointRadius:3, tension:.3, spanGaps:true, borderDash:[5,3] },
]
},
options: {
responsive:true, maintainAspectRatio:true,
plugins: { legend:{ labels:{boxWidth:10,font:{size:11}} }, tooltip: tooltipOpts },
scales: {
x: { grid:{color:gridColor}, ticks:{font:{size:9}} },
y: { min:0, max:10, grid:{color:gridColor}, ticks:{font:{size:10}} }
}
}
});

// 2. Feel vs Performance scatter
const fpDatasets = [‘Water’,‘Land’,‘Other’].map(t=>({
label: t,
data: entries.filter(e=>e.type===t&&e.feel&&e.performance).map(e=>({x:parseFloat(e.feel),y:parseFloat(e.performance)})),
backgroundColor: TYPE_COLOR[t]+‘cc’, pointRadius:6, pointHoverRadius:8,
}));
charts.fp = new Chart(document.getElementById(‘ch-fp’), {
type: ‘scatter’,
data: { datasets: fpDatasets },
options: {
responsive:true, maintainAspectRatio:true,
plugins: { legend:{ labels:{boxWidth:10,font:{size:11}} }, tooltip:{ …tooltipOpts, callbacks:{ label: ctx=>`${ctx.dataset.label}: Feel ${ctx.parsed.x} · Perf ${ctx.parsed.y}` } } },
scales: {
x: { min:0, max:10, title:{display:true,text:‘Energy’,font:{size:10}}, grid:{color:gridColor}, ticks:{font:{size:10}} },
y: { min:0, max:10, title:{display:true,text:‘Performance’,font:{size:10}}, grid:{color:gridColor}, ticks:{font:{size:10}} }
}
}
});

// 3. Intensity vs Performance scatter
const ipDatasets = [‘Water’,‘Land’,‘Other’].map(t=>({
label: t,
data: entries.filter(e=>e.type===t&&e.intensity&&e.performance).map(e=>({x:parseFloat(e.intensity),y:parseFloat(e.performance)})),
backgroundColor: TYPE_COLOR[t]+‘cc’, pointRadius:6, pointHoverRadius:8,
}));
charts.ip = new Chart(document.getElementById(‘ch-ip’), {
type: ‘scatter’,
data: { datasets: ipDatasets },
options: {
responsive:true, maintainAspectRatio:true,
plugins: { legend:{ labels:{boxWidth:10,font:{size:11}} }, tooltip:{ …tooltipOpts, callbacks:{ label: ctx=>`${ctx.dataset.label}: Int ${ctx.parsed.x} · Perf ${ctx.parsed.y}` } } },
scales: {
x: { min:0, max:10, title:{display:true,text:‘Intensity’,font:{size:10}}, grid:{color:gridColor}, ticks:{font:{size:10}} },
y: { min:0, max:10, title:{display:true,text:‘Performance’,font:{size:10}}, grid:{color:gridColor}, ticks:{font:{size:10}} }
}
}
});

// 4. Split over time (water, inverted)
const splitEl = document.getElementById(‘ch-split’);
if (splitEl) {
const splitData = waterAll.filter(e=>splitToSec(e.split)).map(e=>({ x:e.date.slice(5), y:splitToSec(e.split) }));
charts.split = new Chart(splitEl, {
type: ‘line’,
data: {
labels: splitData.map(d=>d.x),
datasets: [{ label:‘Split’, data:splitData.map(d=>d.y), borderColor:’#4a9ebb’, backgroundColor:’#4a9ebb22’, borderWidth:2, pointRadius:3, tension:.3, spanGaps:true }]
},
options: {
responsive:true, maintainAspectRatio:true,
plugins: { legend:{display:false}, tooltip:{ …tooltipOpts, callbacks:{ label: ctx=>’Split: ’+secToSplit(ctx.parsed.y) } } },
scales: {
x: { grid:{color:gridColor}, ticks:{font:{size:9}} },
y: { reverse:true, grid:{color:gridColor}, ticks:{ font:{size:10}, callback: v=>secToSplit(v) } }
}
}
});
}
}

function statBarHTML(label, val, color) {
const pct = val ? ((val/10)*100).toFixed(0) : 0;
const display = val != null ? val.toFixed(1) : ‘—’;
return ` <div class="stat-bar-wrap"> <div class="stat-bar-header"> <span>${label}</span> <span class="stat-bar-val" style="color:${color}">${display}</span> </div> <div class="stat-bar-bg"> <div class="stat-bar-fill" style="width:${pct}%;background:${color}"></div> </div> </div>`;
}

function setFilter(t) {
filterType = t;
destroyCharts();
renderGraphs();
}

// ── HISTORY VIEW ──────────────────────────────────────────────────
function renderHistory() {
const c = document.getElementById(‘content’);
if (!entries.length) { c.innerHTML=’<div class="empty">No sessions logged yet.</div>’; return; }
c.innerHTML = entries.map(e=>` <div class="entry-card" style="border-left-color:${TYPE_COLOR[e.type]||'var(--dim)'}"> <div class="entry-top"> <div style="flex:1"> <div> <span class="entry-date">${e.date}</span> <span class="tag" style="background:${TYPE_COLOR[e.type]||'var(--dim)'}20;color:${TYPE_COLOR[e.type]||'var(--muted)'}">${TYPE_EMOJI[e.type]||''} ${e.type}</span> ${e.subcat?`<span class="tag" style="background:var(--border);color:var(--muted)">${e.subcat}</span>`:''} </div> <div class="entry-metrics"> ${e.distance?`<span>📏 ${e.distance}km</span>`:''} ${e.duration?`<span>⏱ ${(()=>{const ds=splitDuration(e.duration);return ds.sec!==‘0’&&ds.sec!==’’?ds.min+‘min ‘+ds.sec+‘s’:ds.min+‘min’;})()}</span>`:''} ${e.split?`<span>⚡ ${e.split}/500m</span>`:''} </div> <div class="entry-scores"> ${e.feel?`<span style="color:var(--water)">Feel ${e.feel}/10</span>`:''} ${e.performance?`<span style="color:var(--gold)">Perf ${e.performance}/10</span>`:''} ${e.intensity?`<span style="color:var(--intensity)">Int ${e.intensity}/10</span>`:''} </div> ${e.description?`<div class="entry-note">”${e.description}”</div>`:''} </div> <button class="del-btn" onclick="deleteEntry(${e.id})">×</button> </div> </div>`).join(’’);
}

function deleteEntry(id) {
if (!confirm(‘Delete this session?’)) return;
entries = entries.filter(e=>e.id!==id);
save(); renderHistory();
}

// ── CSV ───────────────────────────────────────────────────────────
function exportCSV() {
if (!entries.length) { alert(‘No sessions to export yet.’); return; }
const header = ‘Date,Type,Subcat,Distance(km),Duration(min),Split(/500m),Feel,Performance,Intensity,Description’;
const rows = entries.map(e=>[
e.date,e.type,e.subcat||’’,e.distance,e.duration,e.split,
e.feel,e.performance,e.intensity,
‘”’+(e.description||’’).replace(/”/g,”’”)+’”’
].join(’,’));
const blob = new Blob([[header,…rows].join(’\n’)],{type:‘text/csv’});
const a = document.createElement(‘a’);
a.href = URL.createObjectURL(blob);
a.download = ‘rowing-log-’+today()+’.csv’;
a.click();
}

function importCSV(event) {
const file = event.target.files[0]; if(!file) return;
const reader = new FileReader();
reader.onload = ev => {
const lines = ev.target.result.split(’\n’).slice(1).filter(Boolean);
const imported = lines.map((l,i)=>{
const p = l.match(/(”.*?”|[^,]+)/g)||[];
return {
id: Date.now()+i,
date:p[0]||’’,type:p[1]||’’,subcat:p[2]||’’,
distance:p[3]||’’,duration:p[4]||’’,split:p[5]||’’,
feel:p[6]||’’,performance:p[7]||’’,intensity:p[8]||’’,
description:(p[9]||’’).replace(/^”|”$/g,’’)
};
});
entries = […imported,…entries];
save(); alert(‘Imported ‘+imported.length+’ sessions.’); render();
};
reader.readAsText(file);
event.target.value=’’;
}

// ── Boot ──────────────────────────────────────────────────────────
load();
render();
</script>

</body>
</html>
