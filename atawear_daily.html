<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ATAWEAR — בוקר טוב</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#f5f4f0;--surface:#fff;--border:#e4e1db;
  --text:#181714;--text2:#6b6760;--text3:#a8a49e;
  --green:#1a5c35;--green-bg:#d4edda;
  --red:#8b1a1a;--red-bg:#fde8e6;
  --amber:#7d4e00;--amber-bg:#fff3cd;
  --mono:'DM Mono',monospace;--sans:'DM Sans',sans-serif;
}
body{font-family:var(--sans);background:var(--bg);color:var(--text);min-height:100vh;font-size:14px}

.header{padding:28px 32px 0;display:flex;align-items:flex-start;justify-content:space-between;flex-wrap:wrap;gap:12px}
.header h1{font-size:13px;font-family:var(--mono);color:var(--text3);letter-spacing:.08em;margin-bottom:4px}
.header .date{font-size:28px;font-weight:500}
.header .info{font-size:11px;color:var(--text3);margin-top:3px}
.btn-row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.btn{display:inline-flex;align-items:center;gap:6px;padding:9px 16px;border-radius:8px;font-size:13px;font-family:var(--sans);cursor:pointer;transition:opacity .15s;border:none}
.btn-primary{background:var(--text);color:#fff}
.btn-primary:hover{opacity:.85}
.btn-secondary{background:none;border:1px solid var(--border);color:var(--text2)}
.btn-secondary:hover{background:var(--surface)}
.btn input{display:none}

.signal-bar{margin:18px 32px 0;padding:14px 20px;border-radius:10px;font-size:13px;font-weight:500;display:flex;align-items:center;gap:10px}
.signal-bar.green{background:var(--green-bg);color:var(--green)}
.signal-bar.red{background:var(--red-bg);color:var(--red)}
.signal-bar.amber{background:var(--amber-bg);color:var(--amber)}
.signal-bar.neutral{background:var(--surface);color:var(--text2);border:1px solid var(--border)}
.sig-action{font-size:12px;opacity:.8;margin-top:2px}

.big3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:16px 32px 0}
.metric{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:20px 22px;position:relative;overflow:hidden}
.metric .lbl{font-size:11px;color:var(--text3);text-transform:uppercase;letter-spacing:.06em;margin-bottom:8px}
.metric .val{font-size:36px;font-weight:500;font-family:var(--mono);line-height:1}
.metric .vs{font-size:12px;color:var(--text3);margin-top:6px}
.up{color:var(--green)!important}.down{color:var(--red)!important}.flat{color:var(--text3)!important}
.bar-bg{position:absolute;bottom:0;left:0;right:0;height:3px;background:var(--border)}
.bar-fill{position:absolute;bottom:0;left:0;height:3px;border-radius:0 2px 2px 0;transition:width .6s}

.chart-section{margin:16px 32px 0;background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:20px 22px}
.chart-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;flex-wrap:wrap;gap:8px}
.chart-header h3{font-size:12px;font-weight:500;color:var(--text2);text-transform:uppercase;letter-spacing:.05em}
.chart-tabs{display:flex;gap:2px;background:var(--bg);border-radius:6px;padding:3px}
.chart-tab{padding:4px 12px;font-size:12px;border:none;background:none;cursor:pointer;border-radius:4px;color:var(--text2);font-family:var(--sans);transition:all .15s}
.chart-tab.active{background:var(--surface);color:var(--text);font-weight:500;box-shadow:0 1px 3px rgba(0,0,0,.08)}
.chart-wrap{position:relative;height:200px}
.legend{display:flex;gap:14px;font-size:11px;color:var(--text2);margin-bottom:10px;flex-wrap:wrap}
.legend span{display:flex;align-items:center;gap:5px}
.ld{width:8px;height:8px;border-radius:2px;display:inline-block}

.bottom-row{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:16px 32px 28px}
@media(max-width:700px){.bottom-row{grid-template-columns:1fr}}
.card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:20px 22px}
.card h3{font-size:11px;color:var(--text3);text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px}
.stat-row{display:flex;align-items:center;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border);font-size:13px}
.stat-row:last-child{border-bottom:none}
.stat-label{color:var(--text2)}
.stat-val{font-family:var(--mono);font-weight:500}
.item-row{display:flex;align-items:center;gap:10px;padding:7px 0;border-bottom:1px solid var(--border);font-size:12px}
.item-row:last-child{border-bottom:none}
.item-name{flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.item-units{font-family:var(--mono);color:var(--text2);min-width:28px;text-align:center}
.item-disc{font-size:11px;padding:2px 7px;border-radius:3px;font-weight:500;font-family:var(--mono)}
.d-low{background:#d4edda;color:#1a5c35}
.d-mid{background:#fff3cd;color:#7d4e00}
.d-high{background:#fde8e6;color:#8b1a1a}

.loading{text-align:center;padding:16px;font-size:12px;color:var(--text3)}
.sync-status{font-size:11px;color:var(--text3);font-family:var(--mono)}
.sync-status.ok{color:var(--green)}
.sync-status.err{color:var(--red)}

@media(max-width:600px){
  .header,.signal-bar,.big3,.chart-section,.bottom-row{margin-left:14px;margin-right:14px}
  .header{padding:18px 14px 0}
  .big3{grid-template-columns:1fr}
}
</style>
</head>
<body>

<div class="header">
  <div>
    <h1>ATAWEAR / יומן תמחור</h1>
    <div class="date" id="today-date">—</div>
    <div class="info" id="data-info">טוען נתונים...</div>
  </div>
  <div class="btn-row">
    <label class="btn btn-primary">
      ↑ הוסיפי יום חדש
      <input type="file" accept=".csv" onchange="handleFile(this)">
    </label>
    <span class="sync-status" id="sync-status"></span>
  </div>
</div>

<div class="signal-bar neutral" id="signal-bar">
  <div>
    <div id="sig-text">טוען נתונים מ-Google Sheets...</div>
    <div class="sig-action" id="sig-action"></div>
  </div>
</div>

<div class="big3">
  <div class="metric">
    <div class="lbl">יחידות — יום אחרון</div>
    <div class="val" id="m-units">—</div>
    <div class="vs" id="m-units-vs">—</div>
    <div class="bar-bg"></div><div class="bar-fill" id="bar-units" style="width:0%;background:#52b788"></div>
  </div>
  <div class="metric">
    <div class="lbl">תזרים — יום אחרון</div>
    <div class="val" id="m-cash">—</div>
    <div class="vs" id="m-cash-vs">—</div>
    <div class="bar-bg"></div><div class="bar-fill" id="bar-cash" style="width:0%;background:#3266ad"></div>
  </div>
  <div class="metric">
    <div class="lbl">הנחה ממוצעת — יום אחרון</div>
    <div class="val" id="m-disc">—</div>
    <div class="vs" id="m-disc-vs">—</div>
    <div class="bar-bg"></div><div class="bar-fill" id="bar-disc" style="width:0%;background:#e9c46a"></div>
  </div>
</div>

<div class="chart-section">
  <div class="chart-header">
    <div>
      <h3 id="chart-title">כל הנתונים</h3>
    </div>
    <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap">
      <div class="legend">
        <span><span class="ld" style="background:#52b788"></span>הנחה נמוכה</span>
        <span><span class="ld" style="background:#e9c46a"></span>בינונית</span>
        <span><span class="ld" style="background:#e76f51"></span>גבוהה</span>
        <span><span class="ld" style="background:#1a1916"></span>יום אחרון</span>
      </div>
      <div class="chart-tabs">
        <button class="chart-tab active" onclick="switchMetric('cash',this)">תזרים</button>
        <button class="chart-tab" onclick="switchMetric('units',this)">יחידות</button>
        <button class="chart-tab" onclick="switchMetric('disc',this)">הנחה %</button>
      </div>
    </div>
  </div>
  <div class="chart-wrap">
    <canvas id="main-chart" role="img" aria-label="גרף יומי של תזרים והנחה ממוצעת"></canvas>
  </div>
</div>

<div class="bottom-row">
  <div class="card">
    <h3>סיכום תקופה</h3>
    <div id="summary-rows"><div class="loading">טוען...</div></div>
  </div>
  <div class="card">
    <h3>פריטים מובילים — יום אחרון</h3>
    <div id="items-list"><div class="loading">טוען...</div></div>
  </div>
</div>

<script>
const API = 'https://script.google.com/macros/s/AKfycbyUYoMROyM9nha9Vr38oRw6o3v9PZ5UP5xvf3wWUg_Cx0XyIm9fCQfzNpPuu01TXPKO/exec';

let DB = {}; // day -> {units, net, discPct, items}
let chartInst = null;
let currentMetric = 'cash';

document.getElementById('today-date').textContent =
  new Date().toLocaleDateString('he-IL',{weekday:'long',day:'numeric',month:'long'});

// ── LOAD FROM SHEETS ──
async function loadFromSheets() {
  setSyncStatus('טוען...','');
  try {
    const res = await fetch(API);
    const rows = await res.json();
    DB = {};
    rows.forEach(r => { if(r.day) DB[r.day] = r; });
    setSyncStatus('✓ מסונכרן','ok');
    render();
  } catch(e) {
    setSyncStatus('שגיאת חיבור','err');
    document.getElementById('sig-text').textContent = 'לא ניתן לטעון נתונים מ-Google Sheets';
    document.getElementById('data-info').textContent = 'בעיית חיבור';
  }
}

// ── SAVE DAY TO SHEETS ──
async function saveDay(dayData) {
  setSyncStatus('שומר...','');
  try {
    await fetch(API, {
      method:'POST',
      body: JSON.stringify(dayData)
    });
    setSyncStatus('✓ נשמר','ok');
  } catch(e) {
    setSyncStatus('שגיאה בשמירה','err');
  }
}

function setSyncStatus(txt, cls) {
  const el = document.getElementById('sync-status');
  el.textContent = txt;
  el.className = 'sync-status' + (cls ? ' '+cls : '');
}

// ── CSV PARSING ──
function splitLine(l){
  const r=[];let c='';let q=false;
  for(let i=0;i<l.length;i++){
    if(l[i]==='"'){q=!q}else if(l[i]===','&&!q){r.push(c);c=''}else{c+=l[i]}
  }
  r.push(c);return r;
}

async function handleFile(input) {
  const file = input.files[0]; if(!file) return;
  const reader = new FileReader();
  reader.onload = async e => {
    const days = parseCSV(e.target.result);
    if(!days.length){ alert('לא נמצאו נתונים בקובץ.'); return; }

    setSyncStatus('מעלה '+days.length+' ימים...','');
    for(const d of days) {
      DB[d.day] = d;
      await saveDay(d);
    }
    render();
    input.value='';
  };
  reader.readAsText(file,'UTF-8');
}

function parseCSV(text) {
  const lines = text.split('\n'); if(!lines.length) return [];
  const hdrs = splitLine(lines[0]).map(h=>h.replace(/"/g,'').trim());
  const ci = n => hdrs.findIndex(h=>h.toLowerCase()===n.toLowerCase());
  const iDay=ci('Day'), iUnits=ci('Net items sold');
  const iGross=ci('Gross sales'), iDisc=ci('Discounts'), iNet=ci('Net sales');
  if(iDay<0||iGross<0) { alert('עמודות חסרות. ודאי שזה Discount by product עם עמודת Day.'); return []; }

  const temp = {};
  for(let i=1;i<lines.length;i++){
    const l=lines[i].trim(); if(!l) continue;
    const c=splitLine(l);
    const day=(c[iDay]||'').replace(/"/g,'').trim().split('T')[0];
    if(!day||day.length<8) continue;
    const title=(c[0]||'').replace(/"/g,'').trim();
    try{
      const units=Math.max(parseInt(c[iUnits])||0,0);
      if(units===0) continue;
      const gross=parseFloat(c[iGross])||0;
      const disc=Math.abs(parseFloat(c[iDisc])||0);
      const net=iNet>=0?parseFloat(c[iNet])||0:gross-disc;
      if(!temp[day]) temp[day]={day,units:0,net:0,gross:0,disc:0,items:{}};
      temp[day].units+=units; temp[day].net+=net;
      temp[day].gross+=gross; temp[day].disc+=disc;
      if(title&&title!=='שובר מתנה'){
        if(!temp[day].items[title]) temp[day].items[title]={units:0,net:0,disc:0,gross:0};
        temp[day].items[title].units+=units;
        temp[day].items[title].net+=net;
        temp[day].items[title].disc+=disc;
        temp[day].items[title].gross+=gross;
      }
    }catch(e){}
  }

  return Object.values(temp).map(d=>({
    day:d.day,
    units:d.units,
    net:Math.round(d.net),
    discPct:d.gross>0?Math.round(d.disc/d.gross*100):0,
    items:Object.entries(d.items)
      .map(([t,v])=>({title:t,units:v.units,net:Math.round(v.net),
        discPct:v.gross>0?Math.round(v.disc/v.gross*100):0}))
      .sort((a,b)=>b.units-a.units)
  }));
}

// ── RENDER ──
function getDays(){ return Object.keys(DB).sort(); }

function render(){
  const days = getDays();
  if(!days.length){
    document.getElementById('data-info').textContent='אין נתונים — העלי קובץ ראשון';
    document.getElementById('sig-text').textContent='העלי CSV מ-Shopify Analytics → Sales by product (לפי יום)';
    document.getElementById('sig-action').textContent='כל בוקר יום חדש — הנתונים נשמרים ב-Google Sheets שלך';
    return;
  }

  const lastDay=days[days.length-1];
  const prevDay=days[days.length-2];
  const lastD=DB[lastDay];
  const prevD=prevDay?DB[prevDay]:null;

  document.getElementById('data-info').textContent=
    `${days.length} ימים שמורים · ${days[0]} → ${lastDay}`;
  document.getElementById('chart-title').textContent=`${days.length} ימים`;

  const last7=days.slice(-8,-1).map(d=>DB[d]).filter(Boolean);
  const avg7u=last7.length?last7.reduce((s,d)=>s+d.units,0)/last7.length:lastD.units;
  const avg7c=last7.length?last7.reduce((s,d)=>s+d.net,0)/last7.length:lastD.net;
  const avg7d=last7.length?
    last7.reduce((s,d)=>s+(d.discPct*d.units),0)/Math.max(last7.reduce((s,d)=>s+d.units,0),1):
    lastD.discPct;

  updateSignal(lastD,avg7u,avg7c,avg7d,lastDay);
  setMetric('m-units',lastD.units,prevD?.units,avg7u,'bar-units',false);
  setMetric('m-cash',lastD.net,prevD?.net,avg7c,'bar-cash',true);
  setDiscMetric(lastD.discPct,avg7d);
  drawChart(days);
  renderSummary(days);
  renderItems(lastD.items||[]);
}

function setMetric(id,val,prev,avgVal,barId,isCash){
  document.getElementById(id).textContent=isCash?'₪'+val.toLocaleString():val;
  const chg=prev!=null&&prev>0?Math.round((val-prev)/prev*100):null;
  const cls=chg==null?'flat':chg>5?'up':chg<-5?'down':'flat';
  document.getElementById(id+'-vs').innerHTML=
    chg!=null?`<span class="${cls}">${chg>0?'+':''}${chg}% מאתמול</span> · ממוצע 7י: ${isCash?'₪'+Math.round(avgVal).toLocaleString():Math.round(avgVal)}`
    :'יום ראשון';
  const bar=document.getElementById(barId);
  if(bar) bar.style.width=Math.min(val/Math.max(avgVal*1.5,1)*100,100)+'%';
}

function setDiscMetric(disc,avg7){
  document.getElementById('m-disc').textContent=disc+'%';
  const chg=Math.round(disc-avg7);
  const cls=chg>3?'down':chg<-3?'up':'flat';
  const txt=chg>0?`+${chg}% מממוצע`:chg<0?`${chg}% מממוצע`:'זהה לממוצע';
  document.getElementById('m-disc-vs').innerHTML=`<span class="${cls}">${txt}</span> · ממוצע 7י: ${Math.round(avg7)}%`;
  const bar=document.getElementById('bar-disc');
  if(bar){bar.style.width=Math.min(disc/60*100,100)+'%';bar.style.background=disc<25?'#52b788':disc<40?'#e9c46a':'#e76f51';}
}

function updateSignal(d,avgU,avgC,avgD,day){
  const bar=document.getElementById('signal-bar');
  let cls,icon,text,action;
  const unitsDrop=d.units<avgU*0.7;
  const noDisc=d.discPct<10;
  const highDisc=d.discPct>=40;
  const good=d.units>=avgU*0.9&&d.discPct<=25;

  if(unitsDrop&&noDisc){
    cls='red';icon='⚠️';
    text=`${day}: ${d.units} יחידות — ${Math.round((1-d.units/avgU)*100)}% מתחת לממוצע, בלי הנחה`;
    action='שקלי הנחה של 15–20% על הקולקציה החדשה';
  } else if(good){
    cls='green';icon='✓';
    text=`${day}: ${d.units} יחידות, הנחה ${d.discPct}% — יום תקין`;
    action='המשיכי כך';
  } else if(highDisc&&unitsDrop){
    cls='amber';icon='💡';
    text=`${day}: הנחה ${d.discPct}% — אבל רק ${d.units} יחידות`;
    action='הנחה עמוקה לא מספיקה. בדקי תנועה לאתר';
  } else if(unitsDrop){
    cls='amber';icon='↓';
    text=`${day}: ${d.units} יחידות — ${Math.round((1-d.units/avgU)*100)}% מתחת לממוצע`;
    action='עקבי עוד 2–3 ימים לפני שינוי';
  } else {
    cls='neutral';icon='📊';
    text=`${day}: ${d.units} יחידות · ₪${d.net.toLocaleString()} תזרים · הנחה ${d.discPct}%`;
    action=`ממוצע 7 ימים: ${Math.round(avgU)} יחידות · ₪${Math.round(avgC).toLocaleString()}`;
  }

  bar.className='signal-bar '+cls;
  bar.innerHTML=`<span style="font-size:18px">${icon}</span><div><div id="sig-text">${text}</div><div class="sig-action" id="sig-action">${action}</div></div>`;
}

function renderSummary(days){
  const allU=days.reduce((s,d)=>s+DB[d].units,0);
  const allN=days.reduce((s,d)=>s+DB[d].net,0);
  const allDW=days.reduce((s,d)=>s+(DB[d].discPct*DB[d].units),0);
  const avgD=allU>0?Math.round(allDW/allU):0;
  const best=days.reduce((b,d)=>DB[d].net>DB[b].net?d:b,days[0]);

  // Sweet spot
  const tiers={};
  days.forEach(d=>{
    const t=Math.floor(DB[d].discPct/10)*10;
    if(!tiers[t]) tiers[t]={net:0,days:0};
    tiers[t].net+=DB[d].net; tiers[t].days++;
  });
  let bestT=0,bestA=0;
  Object.entries(tiers).forEach(([t,v])=>{
    if(v.days>=3&&v.net/v.days>bestA){bestA=v.net/v.days;bestT=parseInt(t);}
  });
  const sweet=bestT+'–'+(bestT+9)+'%';

  document.getElementById('summary-rows').innerHTML=`
    <div class="stat-row"><span class="stat-label">סה"כ תזרים</span><span class="stat-val">₪${allN.toLocaleString()}</span></div>
    <div class="stat-row"><span class="stat-label">סה"כ יחידות</span><span class="stat-val">${allU.toLocaleString()}</span></div>
    <div class="stat-row"><span class="stat-label">הנחה ממוצעת</span><span class="stat-val">${avgD}%</span></div>
    <div class="stat-row"><span class="stat-label">היום הכי טוב</span><span class="stat-val">${best} · ₪${DB[best].net.toLocaleString()}</span></div>
    <div class="stat-row"><span class="stat-label">הנחה ביום הכי טוב</span><span class="stat-val">${DB[best].discPct}%</span></div>
    <div class="stat-row"><span class="stat-label">Sweet spot</span><span class="stat-val" style="color:var(--green)">${sweet} הנחה</span></div>
  `;
}

function renderItems(items){
  document.getElementById('items-list').innerHTML=items.slice(0,8).map(i=>{
    const dc=i.discPct<20?'d-low':i.discPct<40?'d-mid':'d-high';
    return `<div class="item-row">
      <span class="item-name" title="${i.title}">${i.title}</span>
      <span class="item-units">${i.units}u</span>
      <span class="item-disc ${dc}">${i.discPct}%</span>
    </div>`;
  }).join('') || '<div style="color:var(--text3);font-size:13px;padding:8px 0">אין פריטים</div>';
}

function switchMetric(m,btn){
  currentMetric=m;
  document.querySelectorAll('.chart-tab').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  const days=getDays();
  if(days.length) drawChart(days);
}

function drawChart(days){
  if(chartInst){chartInst.destroy();chartInst=null;}
  const last=days[days.length-1];
  const labels=days.map(d=>d.slice(5).replace('-','/'));

  let mainData,yFmt;
  if(currentMetric==='cash'){mainData=days.map(d=>DB[d].net);yFmt=v=>'₪'+v.toLocaleString();}
  else if(currentMetric==='units'){mainData=days.map(d=>DB[d].units);yFmt=v=>v;}
  else{mainData=days.map(d=>DB[d].discPct);yFmt=v=>v+'%';}

  const barColors=days.map(d=>{
    if(d===last) return '#1a1916';
    const dp=DB[d].discPct;
    return dp<20?'#52b788':dp<35?'#e9c46a':'#e76f51';
  });
  const discData=days.map(d=>DB[d].discPct);

  const ctx=document.getElementById('main-chart');
  chartInst=new Chart(ctx,{
    type:'bar',
    data:{labels,datasets:[
      {label:'ערך',data:mainData,backgroundColor:barColors,borderRadius:2,yAxisID:'y'},
      {label:'הנחה %',data:discData,type:'line',borderColor:'rgba(26,25,22,0.35)',
       backgroundColor:'transparent',tension:.3,borderDash:[3,2],pointRadius:0,yAxisID:'y1'}
    ]},
    options:{
      responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{callbacks:{
        title:items=>days[items[0].dataIndex],
        afterBody:items=>[`הנחה: ${discData[items[0].dataIndex]}%`,`יחידות: ${DB[days[items[0].dataIndex]]?.units}`]
      }}},
      scales:{
        x:{ticks:{maxTicksLimit:20,font:{size:10}},grid:{display:false}},
        y:{position:'right',ticks:{callback:yFmt,font:{size:10}},grid:{color:'rgba(0,0,0,0.04)'}},
        y1:{position:'left',min:0,max:65,grid:{drawOnChartArea:false},ticks:{callback:v=>v+'%',font:{size:10}}}
      }
    }
  });
}

// ── START ──
loadFromSheets();
</script>
</body>
</html>
