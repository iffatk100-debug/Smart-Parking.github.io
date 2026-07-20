<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ParkPilot — Smart Parking Lot Management</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.4/dist/chart.umd.min.js"></script>
<style>
  :root{
    --bg:#060B14;
    --bg2:#0A121F;
    --panel:rgba(18,29,50,0.62);
    --panel-solid:#101B30;
    --border:rgba(120,150,220,0.16);
    --border-strong:rgba(0,217,255,0.35);
    --accent:#00D9FF;
    --accent2:#5B6EF5;
    --accent-soft:rgba(0,217,255,0.12);
    --text:#E9F1FB;
    --text-dim:#8CA0C4;
    --text-faint:#5C6D8C;
    --empty:#34D399;
    --occupied:#F87171;
    --reserved:#60A5FA;
    --ev:#FBBF24;
    --handicap:#C084FC;
    --radius:18px;
    --page-bg:#060B14;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:
      radial-gradient(1100px 600px at 85% -10%, rgba(91,110,245,0.20), transparent 60%),
      radial-gradient(900px 500px at -5% 10%, rgba(0,217,255,0.12), transparent 55%),
      var(--bg);
    color:var(--text);
    font-family:'Inter',sans-serif;
    min-height:100vh;
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3,h4,.display{font-family:'Space Grotesk',sans-serif; letter-spacing:-0.01em;}
  .mono{font-family:'JetBrains Mono',monospace;}
  a{color:inherit;}
  ::selection{background:var(--accent-soft);}
  button{font-family:inherit; cursor:pointer;}
  input,select,textarea{font-family:inherit;}
  .hidden{display:none !important;}

  /* ---------- layout shells ---------- */
  #topnav{
    position:sticky; top:0; z-index:40;
    display:flex; align-items:center; justify-content:space-between;
    padding:16px 32px;
    background:rgba(6,11,20,0.72);
    backdrop-filter:blur(14px);
    border-bottom:1px solid var(--border);
  }
  .brand{display:flex; align-items:center; gap:10px; font-weight:700; font-size:19px;}
  .brand .dot{width:11px;height:11px;border-radius:3px; background:linear-gradient(135deg,var(--accent),var(--accent2)); box-shadow:0 0 14px rgba(0,217,255,0.7); transform:rotate(45deg);}
  .navlinks{display:flex; gap:6px; align-items:center;}
  .navlinks button{
    background:transparent; border:1px solid transparent; color:var(--text-dim);
    padding:9px 15px; border-radius:10px; font-size:14px; font-weight:500; transition:.15s;
  }
  .navlinks button:hover{color:var(--text); background:rgba(255,255,255,0.04);}
  .navlinks button.active{color:var(--accent); background:var(--accent-soft); border-color:var(--border-strong);}
  .nav-cta{
    background:linear-gradient(135deg,var(--accent),var(--accent2)); color:#04101c; font-weight:700;
    padding:9px 18px; border-radius:10px; border:none; font-size:14px;
  }

  main{max-width:1180px; margin:0 auto; padding:44px 28px 90px;}
  .section-eyebrow{color:var(--accent); font-family:'JetBrains Mono',monospace; font-size:12.5px; letter-spacing:.14em; text-transform:uppercase; margin-bottom:10px; display:flex; align-items:center; gap:8px;}
  .section-eyebrow::before{content:''; width:22px; height:1px; background:var(--accent);}

  .card{
    background:var(--panel); border:1px solid var(--border); border-radius:var(--radius);
    backdrop-filter:blur(10px);
  }
  .btn{
    display:inline-flex; align-items:center; gap:8px; justify-content:center;
    padding:12px 22px; border-radius:11px; font-weight:600; font-size:14.5px; border:1px solid transparent; transition:.15s;
  }
  .btn-primary{background:linear-gradient(135deg,var(--accent),var(--accent2)); color:#04101c; box-shadow:0 8px 24px -8px rgba(0,217,255,0.5);}
  .btn-primary:hover{filter:brightness(1.08); transform:translateY(-1px);}
  .btn-ghost{background:rgba(255,255,255,0.03); color:var(--text); border-color:var(--border);}
  .btn-ghost:hover{background:rgba(255,255,255,0.07);}
  .btn-danger{background:rgba(248,113,113,0.12); color:#FCA5A5; border-color:rgba(248,113,113,0.3);}
  .btn:disabled{opacity:.45; cursor:not-allowed; transform:none;}

  input[type=text],input[type=tel],input[type=number],input[type=password],select{
    width:100%; padding:11px 13px; border-radius:10px; border:1px solid var(--border);
    background:rgba(255,255,255,0.03); color:var(--text); font-size:14px; outline:none; transition:.15s;
  }
  input:focus,select:focus{border-color:var(--border-strong); box-shadow:0 0 0 3px rgba(0,217,255,0.12);}
  label{font-size:12.5px; color:var(--text-dim); font-weight:600; display:block; margin:0 0 6px 2px; text-transform:uppercase; letter-spacing:.04em;}
  .field{margin-bottom:16px;}

  /* ---------- landing ---------- */
  .hero{display:grid; grid-template-columns:1.1fr .9fr; gap:50px; align-items:center; padding:34px 0 60px;}
  @media(max-width:900px){.hero{grid-template-columns:1fr;}}
  .hero h1{font-size:clamp(34px,4.6vw,54px); line-height:1.04; margin:14px 0 18px; font-weight:700;}
  .hero p{color:var(--text-dim); font-size:16.5px; line-height:1.65; max-width:480px; margin-bottom:28px;}
  .hero-actions{display:flex; gap:12px; flex-wrap:wrap; margin-bottom:36px;}
  .stat-row{display:grid; grid-template-columns:repeat(3,1fr); gap:12px; max-width:520px;}
  .stat-box{padding:16px; border-radius:14px;}
  .stat-num{font-family:'Space Grotesk'; font-size:26px; font-weight:700; color:var(--accent);}
  .stat-lbl{font-size:11.5px; color:var(--text-faint); margin-top:2px; text-transform:uppercase; letter-spacing:.05em;}

  .lot-visual{position:relative; height:420px; border-radius:22px; overflow:hidden;
    background:linear-gradient(160deg,#0C1830,#060B14 70%); border:1px solid var(--border);}
  .lot-grid-bg{position:absolute; inset:0; background-image:linear-gradient(rgba(0,217,255,0.06) 1px,transparent 1px),linear-gradient(90deg,rgba(0,217,255,0.06) 1px,transparent 1px); background-size:34px 34px;}
  .lot-visual .spotmini{position:absolute; width:34px; height:52px; border-radius:6px; opacity:.9; animation:float 5s ease-in-out infinite;}
  @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
  .lot-visual .beam{position:absolute; width:2px; background:linear-gradient(var(--accent),transparent); opacity:.5; animation:beam 2.6s linear infinite;}
  @keyframes beam{0%{transform:translateY(-100%)} 100%{transform:translateY(400%)}}

  .feature-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:14px; margin-top:14px;}
  @media(max-width:900px){.feature-grid{grid-template-columns:repeat(2,1fr);}}
  .feature-card{padding:20px; transition:.2s;}
  .feature-card:hover{border-color:var(--border-strong); transform:translateY(-2px);}
  .feature-card .ic{font-size:22px; margin-bottom:10px;}
  .feature-card h4{font-size:15px; margin:0 0 6px;}
  .feature-card p{font-size:12.8px; color:var(--text-dim); margin:0; line-height:1.5;}

  /* ---------- legend / spot grid ---------- */
  .legend{display:flex; gap:16px; flex-wrap:wrap; margin:18px 0 26px;}
  .legend-item{display:flex; align-items:center; gap:7px; font-size:12.5px; color:var(--text-dim);}
  .swatch{width:13px; height:13px; border-radius:4px;}
  .floor-block{margin-bottom:34px;}
  .floor-head{display:flex; align-items:center; justify-content:space-between; margin-bottom:14px;}
  .floor-head h3{font-size:18px; margin:0;}
  .floor-occ{font-size:12.5px; color:var(--text-dim);}
  .spot-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(58px,1fr)); gap:9px;}
  .spot{
    aspect-ratio:1/1; border-radius:9px; display:flex; align-items:center; justify-content:center;
    font-family:'JetBrains Mono',monospace; font-size:11px; font-weight:700; color:#04101c;
    border:1px solid rgba(255,255,255,0.15); transition:.12s; position:relative;
  }
  .spot:hover{transform:scale(1.08); z-index:2; box-shadow:0 6px 18px -4px rgba(0,0,0,0.5);}
  .spot.empty{background:var(--empty);}
  .spot.occupied{background:var(--occupied); color:#2b0b0b;}
  .spot.reserved{background:var(--reserved); color:#08213f;}
  .spot.ev{outline:2px solid var(--ev); outline-offset:2px;}
  .spot.handicap{outline:2px solid var(--handicap); outline-offset:2px;}

  /* ---------- modal ---------- */
  .modal-overlay{
    position:fixed; inset:0; background:rgba(3,6,12,0.72); backdrop-filter:blur(4px);
    display:flex; align-items:center; justify-content:center; z-index:100; padding:20px;
  }
  .modal-box{width:100%; max-width:440px; padding:26px; position:relative;}
  .modal-close{position:absolute; top:14px; right:14px; background:none; border:none; color:var(--text-dim); font-size:20px;}
  .kv{display:flex; justify-content:space-between; padding:9px 0; border-bottom:1px dashed var(--border); font-size:13.5px;}
  .kv span:first-child{color:var(--text-dim);}
  .kv:last-child{border-bottom:none;}

  /* ---------- booking / form pages ---------- */
  .page-head{margin-bottom:28px;}
  .page-head h2{font-size:28px; margin:0 0 8px;}
  .page-head p{color:var(--text-dim); font-size:14.5px; margin:0;}
  .grid-2{display:grid; grid-template-columns:1fr 1fr; gap:16px;}
  @media(max-width:640px){.grid-2{grid-template-columns:1fr;}}
  .form-card{padding:30px; max-width:640px;}

  /* ---------- ticket stub ---------- */
  .ticket-wrap{max-width:420px; margin:0 auto;}
  .ticket{
    background:linear-gradient(165deg,#0F1D34,#0A1526);
    border:1px solid var(--border-strong); border-radius:20px; overflow:hidden;
    box-shadow:0 30px 60px -20px rgba(0,217,255,0.18);
  }
  .ticket-top{padding:24px 24px 18px;}
  .ticket-brand{display:flex; align-items:center; justify-content:space-between; margin-bottom:18px;}
  .ticket-brand .tb-name{font-family:'Space Grotesk'; font-weight:700; font-size:16px;}
  .ticket-status{font-size:10.5px; padding:4px 10px; border-radius:20px; font-weight:700; text-transform:uppercase; letter-spacing:.05em;}
  .ticket-status.active{background:rgba(52,211,153,0.15); color:var(--empty);}
  .ticket-status.completed{background:rgba(140,160,196,0.15); color:var(--text-dim);}
  .ticket-status.cancelled{background:rgba(248,113,113,0.15); color:var(--occupied);}
  .ticket-plate{
    font-family:'JetBrains Mono'; font-size:24px; font-weight:700; letter-spacing:.06em;
    background:rgba(0,217,255,0.08); border:1px dashed var(--border-strong); border-radius:10px;
    padding:10px 14px; text-align:center; margin-bottom:16px;
  }
  .ticket-grid{display:grid; grid-template-columns:1fr 1fr; gap:12px 16px; margin-bottom:6px;}
  .ticket-grid .tl{font-size:10.5px; color:var(--text-faint); text-transform:uppercase; letter-spacing:.05em; margin-bottom:3px;}
  .ticket-grid .tv{font-size:13.5px; font-weight:600;}
  .ticket-divider{position:relative; height:1px; border-top:2px dashed rgba(255,255,255,0.18); margin:4px 0;}
  .ticket-divider::before,.ticket-divider::after{content:''; position:absolute; top:-11px; width:22px; height:22px; border-radius:50%; background:var(--page-bg);}
  .ticket-divider::before{left:-33px;} .ticket-divider::after{right:-33px;}
  .ticket-bottom{padding:20px 24px 26px; display:flex; align-items:center; gap:18px;}
  .ticket-qr{width:104px; height:104px; border-radius:10px; background:#fff; padding:6px; flex-shrink:0;}
  .ticket-qr img{width:100%; height:100%; display:block; border-radius:4px;}
  .ticket-id{font-size:10px; color:var(--text-faint); margin-top:8px; letter-spacing:.08em;}
  .ticket-fine{font-size:11.5px; color:var(--text-dim); line-height:1.5;}
  .ticket-actions{display:flex; gap:10px; margin-top:22px;}

  /* ---------- admin ---------- */
  .admin-shell{display:grid; grid-template-columns:220px 1fr; gap:0; min-height:70vh;}
  @media(max-width:800px){.admin-shell{grid-template-columns:1fr;}}
  .admin-side{padding:20px 12px; border-right:1px solid var(--border);}
  .admin-side .who{padding:10px 12px 18px; font-size:12.5px; color:var(--text-dim); border-bottom:1px solid var(--border); margin-bottom:12px;}
  .admin-side button{
    display:flex; align-items:center; gap:10px; width:100%; text-align:left; background:none; border:none;
    color:var(--text-dim); padding:11px 12px; border-radius:10px; font-size:14px; font-weight:500; margin-bottom:2px;
  }
  .admin-side button:hover{background:rgba(255,255,255,0.04); color:var(--text);}
  .admin-side button.active{background:var(--accent-soft); color:var(--accent);}
  .admin-main{padding:26px 30px;}
  .cards-row{display:grid; grid-template-columns:repeat(4,1fr); gap:14px; margin-bottom:28px;}
  @media(max-width:900px){.cards-row{grid-template-columns:repeat(2,1fr);}}
  .metric-card{padding:18px;}
  .metric-card .m-lbl{font-size:11.5px; color:var(--text-faint); text-transform:uppercase; letter-spacing:.05em;}
  .metric-card .m-val{font-family:'Space Grotesk'; font-size:25px; font-weight:700; margin-top:6px;}
  table{width:100%; border-collapse:collapse; font-size:13.5px;}
  th{text-align:left; color:var(--text-faint); font-weight:600; font-size:11.5px; text-transform:uppercase; letter-spacing:.04em; padding:10px 12px; border-bottom:1px solid var(--border);}
  td{padding:11px 12px; border-bottom:1px solid var(--border);}
  tr:last-child td{border-bottom:none;}
  .tag{padding:3px 9px; border-radius:20px; font-size:11px; font-weight:700;}
  .tag.empty{background:rgba(52,211,153,0.14); color:var(--empty);}
  .tag.occupied{background:rgba(248,113,113,0.14); color:var(--occupied);}
  .tag.reserved{background:rgba(96,165,250,0.14); color:var(--reserved);}
  .charts-row{display:grid; grid-template-columns:1fr 1fr; gap:20px;}
  @media(max-width:800px){.charts-row{grid-template-columns:1fr;}}
  .chart-card{padding:20px; height:290px;}

  .login-shell{display:flex; align-items:center; justify-content:center; min-height:70vh;}
  .login-card{width:100%; max-width:380px; padding:34px;}
  .lock-msg{font-size:12.5px; color:var(--occupied); margin-top:10px;}
  .hint{font-size:11.5px; color:var(--text-faint); margin-top:16px; text-align:center;}

  /* ---------- chatbot ---------- */
  #chat-fab{
    position:fixed; bottom:24px; right:24px; z-index:60; width:58px; height:58px; border-radius:50%;
    background:linear-gradient(135deg,var(--accent),var(--accent2)); border:none; font-size:24px;
    box-shadow:0 12px 28px -8px rgba(0,217,255,0.55); display:flex; align-items:center; justify-content:center;
  }
  #chat-panel{
    position:fixed; bottom:92px; right:24px; z-index:60; width:340px; max-width:88vw; height:440px;
    display:flex; flex-direction:column; overflow:hidden;
  }
  .chat-head{padding:14px 16px; border-bottom:1px solid var(--border); display:flex; justify-content:space-between; align-items:center;}
  .chat-head b{font-size:14px;} .chat-head span{font-size:11px; color:var(--empty);}
  .chat-body{flex:1; overflow-y:auto; padding:14px 16px; display:flex; flex-direction:column; gap:10px;}
  .msg{max-width:85%; padding:9px 12px; border-radius:12px; font-size:13px; line-height:1.45;}
  .msg.bot{background:rgba(255,255,255,0.05); align-self:flex-start; border-bottom-left-radius:3px;}
  .msg.user{background:var(--accent-soft); align-self:flex-end; border-bottom-right-radius:3px; color:var(--accent);}
  .chat-quick{display:flex; gap:6px; flex-wrap:wrap; padding:0 16px 10px;}
  .chip{font-size:11px; padding:6px 10px; border-radius:20px; background:rgba(255,255,255,0.05); border:1px solid var(--border); color:var(--text-dim);}
  .chip:hover{border-color:var(--border-strong); color:var(--text);}
  .chat-input{display:flex; gap:8px; padding:12px; border-top:1px solid var(--border);}
  .chat-input input{flex:1;}
  .toast-wrap{position:fixed; top:20px; right:20px; z-index:200; display:flex; flex-direction:column; gap:10px;}
  .toast{padding:13px 18px; border-radius:12px; font-size:13.5px; min-width:220px; animation:slidein .25s ease;}
  @keyframes slidein{from{opacity:0; transform:translateX(30px);} to{opacity:1; transform:translateX(0);}}
  footer{border-top:1px solid var(--border); padding:30px 32px; text-align:center; color:var(--text-faint); font-size:12.5px;}
</style>
</head>
<body>

<nav id="topnav">
  <div class="brand"><span class="dot"></span> ParkPilot</div>
  <div class="navlinks" id="navlinks">
    <button data-go="landing">Home</button>
    <button data-go="live">Live Parking</button>
    <button data-go="book">Book</button>
    <button data-go="history">My Tickets</button>
    <button data-go="attendant">Attendant</button>
  </div>
  <button class="nav-cta" data-go="adminlogin">Admin</button>
</nav>

<main id="main"></main>

<footer>ParkPilot — a demo Smart Parking Lot Management System · sample data, no real payments processed</footer>

<button id="chat-fab" title="Ask the parking assistant">💬</button>
<div id="chat-panel" class="card hidden"></div>
<div id="toast-wrap" class="toast-wrap"></div>

<script>
/* ========================= STATE ========================= */
const RATE = { first:40, second:30, third:30, extra:25 };
const TYPES = ['normal','normal','normal','ev','handicap','reserved'];
const FLOOR_NAMES = ['Ground Floor','Floor 1','Floor 2'];

function makeFloor(floorIdx, count){
  const spots = [];
  for(let i=1;i<=count;i++){
    let type='normal';
    if(i%9===0) type='ev';
    else if(i%11===0) type='handicap';
    else if(i%13===0) type='reserved';
    const roll = Math.random();
    let status = 'empty';
    if(type!=='reserved' && roll<0.42) status='occupied';
    spots.push({
      id:`F${floorIdx}-${String(i).padStart(2,'0')}`,
      floor:floorIdx, num:i, type, status,
      vehicle: status==='occupied' ? sampleVehicle() : null
    });
  }
  return spots;
}
function sampleVehicle(){
  const plates=['TS09EF3321','KA05MX7712','AP31BQ9081','MH12CT4456','TS10AZ2290','DL8CAF6543'];
  const names=['R. Sharma','A. Reddy','S. Khan','P. Iyer','M. Rao','K. Verma'];
  const vt=['Car','Car','SUV','Bike','Car'];
  const hrsAgo = Math.floor(Math.random()*180)+5;
  return {
    number: plates[Math.floor(Math.random()*plates.length)],
    type: vt[Math.floor(Math.random()*vt.length)],
    owner: names[Math.floor(Math.random()*names.length)],
    phone:'98'+Math.floor(10000000+Math.random()*89999999),
    entryTime: new Date(Date.now()-hrsAgo*60000)
  };
}

const state = {
  screen:'landing',
  floors:[makeFloor(0,20), makeFloor(1,20), makeFloor(2,20)],
  bookings:[],      // {id, plate, vtype, owner, phone, floorIdx, spotId, entryTime, exitTime, status, amount, paidVia}
  customerName:null,
  admin:{ loggedIn:false, user:'admin', pass:'Parking@2026', failCount:0, lockUntil:0 },
  adminScreen:'dashboard',
  chatOpen:false,
  chatLog:[{who:'bot', text:"Hi! I'm the ParkPilot assistant. Ask me things like “nearest available spot”, “any EV spots free?”, or “what's my parking fee for 3 hours?”"}],
  ticketCounter: 1000,
  paymentsLog:[] // completed transactions
};

function allSpots(){ return state.floors.flat(); }
function findSpot(id){ return allSpots().find(s=>s.id===id); }

/* ========================= UTIL ========================= */
function fmtTime(d){ return d.toLocaleTimeString('en-IN',{hour:'2-digit',minute:'2-digit'}); }
function fmtDate(d){ return d.toLocaleDateString('en-IN',{day:'2-digit',month:'short',year:'numeric'}); }
function fmtMoney(n){ return '₹'+n.toLocaleString('en-IN'); }
function genId(){ state.ticketCounter++; return 'PP'+state.ticketCounter; }
function toast(msg, kind){
  const el = document.createElement('div');
  el.className='toast card';
  el.style.borderColor = kind==='error' ? 'rgba(248,113,113,0.4)' : 'var(--border-strong)';
  el.style.color = kind==='error' ? '#FCA5A5' : 'var(--text)';
  el.textContent = msg;
  document.getElementById('toast-wrap').appendChild(el);
  setTimeout(()=>{ el.style.transition='.3s'; el.style.opacity='0'; setTimeout(()=>el.remove(),300); }, 3200);
}
function calcFee(mins){
  const hours = Math.max(1, Math.ceil(mins/60));
  let fee=0;
  if(hours>=1) fee+=RATE.first;
  if(hours>=2) fee+=RATE.second;
  if(hours>=3) fee+=RATE.third;
  if(hours>3) fee += (hours-3)*RATE.extra;
  return {hours, fee};
}
function go(screen){ state.screen=screen; render(); window.scrollTo({top:0,behavior:'smooth'}); }

/* ========================= NAV ========================= */
document.getElementById('navlinks').addEventListener('click', e=>{
  const b=e.target.closest('button[data-go]'); if(!b) return; go(b.dataset.go);
});
document.querySelector('.nav-cta').addEventListener('click', ()=> go(state.admin.loggedIn?'admin':'adminlogin'));

/* ========================= RENDER ROOT ========================= */
function render(){
  document.querySelectorAll('#navlinks button').forEach(b=>b.classList.toggle('active', b.dataset.go===state.screen));
  const main = document.getElementById('main');
  const renderers = {
    landing: renderLanding, live: renderLive, book: renderBook, ticket: renderTicket,
    history: renderHistory, attendant: renderAttendant, adminlogin: renderAdminLogin, admin: renderAdmin
  };
  main.innerHTML = '';
  (renderers[state.screen]||renderLanding)(main);
  renderChat();
}

/* ========================= LANDING ========================= */
function renderLanding(main){
  const total = allSpots().length;
  const occ = allSpots().filter(s=>s.status==='occupied').length;
  const evFree = allSpots().filter(s=>s.type==='ev' && s.status==='empty').length;
  const revenueToday = state.paymentsLog.reduce((a,p)=>a+p.amount,0);

  main.innerHTML = `
  <section class="hero">
    <div>
      <div class="section-eyebrow">Smart Parking, Live</div>
      <h1>Find. Book. Park.<br>No more circling the lot.</h1>
      <p>ParkPilot tracks every spot across the lot in real time, hands out QR tickets in seconds, and calculates your bill automatically the moment you drive out.</p>
      <div class="hero-actions">
        <button class="btn btn-primary" data-nav="book">Book Parking</button>
        <button class="btn btn-ghost" data-nav="live">View Live Parking</button>
        <button class="btn btn-ghost" data-nav="adminlogin">Admin Login</button>
      </div>
      <div class="stat-row">
        <div class="card stat-box"><div class="stat-num">${total-occ}</div><div class="stat-lbl">Spots Free</div></div>
        <div class="card stat-box"><div class="stat-num">${occ}</div><div class="stat-lbl">Occupied</div></div>
        <div class="card stat-box"><div class="stat-num">${fmtMoney(revenueToday)}</div><div class="stat-lbl">Revenue Today</div></div>
        <div class="card stat-box"><div class="stat-num">${evFree}</div><div class="stat-lbl">EV Slots Free</div></div>
        <div class="card stat-box"><div class="stat-num">${state.bookings.length}</div><div class="stat-lbl">Vehicles Logged</div></div>
        <div class="card stat-box"><div class="stat-num">${state.floors.length}</div><div class="stat-lbl">Floors</div></div>
      </div>
    </div>
    <div class="lot-visual" id="lotVisual"></div>
  </section>

  <div class="section-eyebrow">What ParkPilot Does</div>
  <div class="feature-grid">
    <div class="card feature-card"><div class="ic">🎫</div><h4>Instant QR Ticket</h4><p>Book a spot and get a scannable ticket stub with your vehicle and slot details.</p></div>
    <div class="card feature-card"><div class="ic">🟩</div><h4>Live Floor View</h4><p>See every spot's real status — free, occupied, reserved, EV or accessible.</p></div>
    <div class="card feature-card"><div class="ic">🤖</div><h4>Parking Assistant</h4><p>Ask where the nearest free spot is, or check EV availability, in plain language.</p></div>
    <div class="card feature-card"><div class="ic">🔒</div><h4>Secure Admin Access</h4><p>Lot management is locked behind a guarded, attempt-limited admin login.</p></div>
  </div>`;

  main.querySelectorAll('[data-nav]').forEach(b=>b.addEventListener('click',()=>go(b.dataset.nav)));
  drawLotVisual();
}
function drawLotVisual(){
  const box = document.getElementById('lotVisual'); if(!box) return;
  box.innerHTML = '<div class="lot-grid-bg"></div>';
  const colors = {empty:'var(--empty)', occupied:'var(--occupied)', reserved:'var(--reserved)'};
  for(let i=0;i<26;i++){
    const s = document.createElement('div');
    s.className='spotmini';
    const st = ['empty','empty','occupied','occupied','reserved'][Math.floor(Math.random()*5)];
    s.style.background = colors[st];
    s.style.left = (6+Math.random()*88)+'%';
    s.style.top = (6+Math.random()*80)+'%';
    s.style.animationDelay = (Math.random()*4)+'s';
    box.appendChild(s);
  }
  for(let i=0;i<3;i++){
    const b=document.createElement('div'); b.className='beam';
    b.style.left=(15+i*35)+'%'; b.style.height='140px'; b.style.animationDelay=(i*.8)+'s';
    box.appendChild(b);
  }
}

/* ========================= LIVE PARKING ========================= */
function renderLive(main){
  main.innerHTML = `
    <div class="page-head">
      <div class="section-eyebrow">Real-Time Status</div>
      <h2>Live Parking Map</h2>
      <p>Tap any spot to see its details, or find a free one to book instantly.</p>
    </div>
    <div class="legend">
      <div class="legend-item"><span class="swatch" style="background:var(--empty)"></span>Available</div>
      <div class="legend-item"><span class="swatch" style="background:var(--occupied)"></span>Occupied</div>
      <div class="legend-item"><span class="swatch" style="background:var(--reserved)"></span>Reserved</div>
      <div class="legend-item"><span class="swatch" style="border:2px solid var(--ev); background:transparent"></span>EV Charging</div>
      <div class="legend-item"><span class="swatch" style="border:2px solid var(--handicap); background:transparent"></span>Accessible</div>
    </div>
    <div id="floorsWrap"></div>
  `;
  const wrap = main.querySelector('#floorsWrap');
  state.floors.forEach((floor, idx)=>{
    const free = floor.filter(s=>s.status==='empty').length;
    const block = document.createElement('div'); block.className='floor-block';
    block.innerHTML = `
      <div class="floor-head"><h3>${FLOOR_NAMES[idx]}</h3><span class="floor-occ">${free}/${floor.length} free</span></div>
      <div class="spot-grid">${floor.map(s=>`
        <div class="spot ${s.status} ${s.type==='ev'?'ev':''} ${s.type==='handicap'?'handicap':''}" data-id="${s.id}" title="${s.id}">${s.num}</div>
      `).join('')}</div>`;
    wrap.appendChild(block);
  });
  wrap.querySelectorAll('.spot').forEach(el=>el.addEventListener('click',()=>openSpotModal(el.dataset.id)));
}

function openSpotModal(id){
  const s = findSpot(id);
  const overlay = document.createElement('div'); overlay.className='modal-overlay';
  let body;
  if(s.status==='empty'){
    body = `<div class="kv"><span>Spot</span><span class="mono">${s.id}</span></div>
            <div class="kv"><span>Floor</span><span>${FLOOR_NAMES[s.floor]}</span></div>
            <div class="kv"><span>Type</span><span style="text-transform:capitalize">${s.type}</span></div>
            <div class="kv"><span>Status</span><span style="color:var(--empty)">Available</span></div>
            <button class="btn btn-primary" style="width:100%;margin-top:18px" id="bookThis">Book This Spot</button>`;
  } else {
    const v = s.vehicle;
    const mins = v ? Math.floor((Date.now()-v.entryTime)/60000) : 0;
    body = `<div class="kv"><span>Spot</span><span class="mono">${s.id}</span></div>
            <div class="kv"><span>Vehicle No.</span><span class="mono">${v?v.number:'—'}</span></div>
            <div class="kv"><span>Vehicle Type</span><span>${v?v.type:'—'}</span></div>
            <div class="kv"><span>Entry Time</span><span>${v?fmtTime(v.entryTime):'—'}</span></div>
            <div class="kv"><span>Duration</span><span>${v?Math.floor(mins/60)+'h '+(mins%60)+'m':'—'}</span></div>
            <div class="kv"><span>Payment Status</span><span style="color:${s.status==='reserved'?'var(--reserved)':'var(--occupied)'}">${s.status==='reserved'?'Reserved · Pending Entry':'In Progress'}</span></div>`;
  }
  overlay.innerHTML = `<div class="card modal-box">
      <button class="modal-close">✕</button>
      <h3 style="margin-top:0">Spot ${s.id}</h3>
      ${body}
    </div>`;
  document.body.appendChild(overlay);
  overlay.addEventListener('click', e=>{ if(e.target===overlay) overlay.remove(); });
  overlay.querySelector('.modal-close').addEventListener('click',()=>overlay.remove());
  const bookBtn = overlay.querySelector('#bookThis');
  if(bookBtn) bookBtn.addEventListener('click',()=>{ overlay.remove(); go('book'); prefillSpot(s); });
}
let prefillSpotId=null;
function prefillSpot(s){ prefillSpotId = s.id; }

/* ========================= BOOKING ========================= */
function renderBook(main){
  main.innerHTML = `
    <div class="page-head">
      <div class="section-eyebrow">Reserve a Spot</div>
      <h2>Book Your Parking</h2>
      <p>Fill in your vehicle details — we'll assign the nearest free spot automatically and hand you a ticket.</p>
    </div>
    <div class="card form-card">
      <div class="field"><label>Owner Name</label><input type="text" id="bOwner" placeholder="e.g. Anjali Rao"></div>
      <div class="grid-2">
        <div class="field"><label>Vehicle Number</label><input type="text" id="bPlate" placeholder="TS09AB1234" style="text-transform:uppercase"></div>
        <div class="field"><label>Phone Number</label><input type="tel" id="bPhone" placeholder="98XXXXXXXX"></div>
      </div>
      <div class="grid-2">
        <div class="field"><label>Vehicle Type</label>
          <select id="bVtype"><option>Car</option><option>SUV</option><option>Bike</option><option value="EV">Electric Vehicle</option><option value="Accessible">Accessible / Handicap</option></select>
        </div>
        <div class="field"><label>Preferred Floor</label>
          <select id="bFloor"><option value="-1">Auto — nearest available</option>${FLOOR_NAMES.map((n,i)=>`<option value="${i}">${n}</option>`).join('')}</select>
        </div>
      </div>
      <div id="bookMsg" style="font-size:12.5px;color:var(--text-dim);margin-bottom:8px;"></div>
      <button class="btn btn-primary" id="submitBooking" style="width:100%">Reserve &amp; Generate Ticket</button>
    </div>
  `;
  const floorSel = main.querySelector('#bFloor');
  if(prefillSpotId){
    const sp = findSpot(prefillSpotId);
    if(sp && sp.status==='empty') floorSel.value = sp.floor;
  }
  main.querySelector('#submitBooking').addEventListener('click', ()=>{
    const owner = main.querySelector('#bOwner').value.trim();
    const plate = main.querySelector('#bPlate').value.trim().toUpperCase();
    const phone = main.querySelector('#bPhone').value.trim();
    const vtype = main.querySelector('#bVtype').value;
    const floorPref = parseInt(main.querySelector('#bFloor').value);
    const msg = main.querySelector('#bookMsg');
    if(!owner || !plate || phone.length<7){ msg.style.color='var(--occupied)'; msg.textContent='Please fill in owner name, a valid vehicle number, and phone number.'; return; }

    let neededType = vtype==='EV' ? 'ev' : (vtype==='Accessible' ? 'handicap' : 'normal');
    let candidateSpot = null;
    const floorOrder = floorPref>=0 ? [floorPref] : [0,1,2];
    for(const fIdx of floorOrder){
      candidateSpot = state.floors[fIdx].find(s=>s.status==='empty' && (s.type===neededType || (neededType==='normal' && s.type==='reserved'===false && s.type!=='ev' && s.type!=='handicap')));
      if(candidateSpot) break;
    }
    // fallback: any empty spot at all
    if(!candidateSpot){
      for(const fIdx of floorOrder){ candidateSpot = state.floors[fIdx].find(s=>s.status==='empty'); if(candidateSpot) break; }
    }
    if(!candidateSpot){ msg.style.color='var(--occupied)'; msg.textContent='Sorry — the lot is completely full right now. Try again shortly.'; return; }

    candidateSpot.status='reserved';
    candidateSpot.vehicle = { number:plate, type:vtype, owner, phone, entryTime:null };
    const ticket = {
      id: genId(), plate, vtype, owner, phone,
      floorIdx: candidateSpot.floor, spotId: candidateSpot.id,
      bookedAt: new Date(), entryTime:null, exitTime:null,
      status:'active', amount:0, paidVia:null
    };
    state.bookings.unshift(ticket);
    state.customerName = owner;
    lastTicketId = ticket.id;
    toast(`Spot ${candidateSpot.id} reserved for ${plate}`);
    go('ticket');
  });
}

/* ========================= TICKET STUB ========================= */
let lastTicketId=null;
function renderTicket(main){
  const t = state.bookings.find(b=>b.id===lastTicketId) || state.bookings[0];
  if(!t){ main.innerHTML = `<div class="page-head"><h2>No ticket yet</h2><p>Book a spot to generate your parking ticket.</p></div>
    <button class="btn btn-primary" id="goBook">Book Parking</button>`;
    main.querySelector('#goBook').addEventListener('click',()=>go('book')); return; }

  const qrData = encodeURIComponent(`ParkPilot|Ticket:${t.id}|Plate:${t.plate}|Spot:${t.spotId}`);
  main.innerHTML = `
    <div class="page-head" style="text-align:center">
      <div class="section-eyebrow" style="justify-content:center">Your Ticket</div>
      <h2>You're All Set, ${t.owner.split(' ')[0]}</h2>
      <p>Show this ticket stub at entry — the attendant will scan the QR code to log you in.</p>
    </div>
    <div class="ticket-wrap">
      <div class="ticket">
        <div class="ticket-top">
          <div class="ticket-brand">
            <span class="tb-name">🎟️ ParkPilot Ticket</span>
            <span class="ticket-status ${t.status}">${t.status}</span>
          </div>
          <div class="ticket-plate">${t.plate}</div>
          <div class="ticket-grid">
            <div><div class="tl">Spot</div><div class="tv mono">${t.spotId}</div></div>
            <div><div class="tl">Floor</div><div class="tv">${FLOOR_NAMES[t.floorIdx]}</div></div>
            <div><div class="tl">Vehicle Type</div><div class="tv">${t.vtype}</div></div>
            <div><div class="tl">Owner</div><div class="tv">${t.owner}</div></div>
            <div><div class="tl">Booked At</div><div class="tv">${fmtTime(t.bookedAt)} · ${fmtDate(t.bookedAt)}</div></div>
            <div><div class="tl">Rate</div><div class="tv">₹40/hr onward</div></div>
          </div>
        </div>
        <div class="ticket-divider"></div>
        <div class="ticket-bottom">
          <div class="ticket-qr"><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=${qrData}" alt="QR ticket code" onerror="this.parentNode.innerHTML='<div class=mono style=font-size:10px;padding:6px;color:#111>${t.id}</div>'"></div>
          <div>
            <div class="ticket-fine">Present this stub at the barrier. Lost tickets are charged the full-day maximum rate.</div>
            <div class="ticket-id mono">TICKET ID ${t.id}</div>
          </div>
        </div>
      </div>
      <div class="ticket-actions">
        <button class="btn btn-ghost" id="printTicket" style="flex:1">🖨️ Print / Save</button>
        <button class="btn btn-primary" id="viewHistory" style="flex:1">View My Tickets</button>
      </div>
    </div>
  `;
  main.querySelector('#printTicket').addEventListener('click', ()=>window.print());
  main.querySelector('#viewHistory').addEventListener('click', ()=>go('history'));
}

/* ========================= HISTORY ========================= */
function renderHistory(main){
  main.innerHTML = `
    <div class="page-head"><div class="section-eyebrow">Bookings</div><h2>My Tickets</h2><p>Every ticket you've generated this session.</p></div>
    <div id="histList"></div>
  `;
  const list = main.querySelector('#histList');
  if(!state.bookings.length){ list.innerHTML = `<div class="card" style="padding:30px;text-align:center;color:var(--text-dim)">No tickets yet — book a spot to get started.</div>`; return; }
  list.innerHTML = state.bookings.map(t=>`
    <div class="card" style="padding:18px 22px;display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;flex-wrap:wrap;gap:10px">
      <div>
        <div style="font-weight:700;font-family:'JetBrains Mono'">${t.plate} <span style="color:var(--text-faint);font-weight:400">· ${t.spotId}</span></div>
        <div style="font-size:12.5px;color:var(--text-dim);margin-top:3px">${t.owner} · ${fmtDate(t.bookedAt)} ${t.amount?'· '+fmtMoney(t.amount)+' paid':''}</div>
      </div>
      <div style="display:flex;align-items:center;gap:10px">
        <span class="tag ${t.status==='active'?'reserved':t.status==='completed'?'empty':'occupied'}">${t.status}</span>
        <button class="btn btn-ghost" data-view="${t.id}" style="padding:8px 14px">View</button>
      </div>
    </div>
  `).join('');
  list.querySelectorAll('[data-view]').forEach(b=>b.addEventListener('click',()=>{ lastTicketId=b.dataset.view; go('ticket'); }));
}

/* ========================= ATTENDANT ========================= */
function renderAttendant(main){
  const active = state.bookings.filter(b=>b.status==='active');
  main.innerHTML = `
    <div class="page-head"><div class="section-eyebrow">Attendant Console</div><h2>Vehicle Entry &amp; Exit</h2><p>Look up a ticket by ID or vehicle number to check in or check out a vehicle.</p></div>
    <div class="card form-card" style="max-width:100%;margin-bottom:26px">
      <div class="grid-2" style="align-items:end">
        <div class="field" style="margin-bottom:0"><label>Ticket ID or Vehicle Number</label><input type="text" id="attSearch" placeholder="PP1001 or TS09AB1234"></div>
        <button class="btn btn-primary" id="attFind">Find Ticket</button>
      </div>
      <div id="attResult" style="margin-top:18px"></div>
    </div>
    <div class="section-eyebrow">Currently Parked (Active Tickets)</div>
    <div class="card" style="padding:0;overflow-x:auto">
      <table>
        <thead><tr><th>Ticket</th><th>Vehicle</th><th>Spot</th><th>Status</th><th></th></tr></thead>
        <tbody>${active.map(t=>{
          const sp = findSpot(t.spotId);
          return `<tr><td class="mono">${t.id}</td><td class="mono">${t.plate}</td><td>${t.spotId}</td>
          <td><span class="tag ${sp.status==='reserved'?'reserved':'occupied'}">${sp.status==='reserved'?'awaiting entry':'parked'}</span></td>
          <td><button class="btn btn-ghost" data-quick="${t.id}" style="padding:6px 12px;font-size:12.5px">Open</button></td></tr>`;
        }).join('') || '<tr><td colspan="5" style="color:var(--text-dim)">No active vehicles right now.</td></tr>'}</tbody>
      </table>
    </div>
  `;
  main.querySelector('#attFind').addEventListener('click', ()=>{
    const q = main.querySelector('#attSearch').value.trim().toUpperCase();
    const t = state.bookings.find(b=>b.id.toUpperCase()===q || b.plate.toUpperCase()===q);
    showAttendantResult(main, t);
  });
  main.querySelectorAll('[data-quick]').forEach(b=>b.addEventListener('click',()=>{
    main.querySelector('#attSearch').value = b.dataset.quick;
    const t = state.bookings.find(x=>x.id===b.dataset.quick);
    showAttendantResult(main, t);
  }));
}
function showAttendantResult(main, t){
  const box = main.querySelector('#attResult');
  if(!t){ box.innerHTML = `<div style="color:var(--occupied);font-size:13.5px">No matching ticket found.</div>`; return; }
  const sp = findSpot(t.spotId);
  if(t.status==='active' && sp.status==='reserved'){
    box.innerHTML = `
      <div class="kv"><span>Ticket</span><span class="mono">${t.id}</span></div>
      <div class="kv"><span>Vehicle</span><span class="mono">${t.plate}</span></div>
      <div class="kv"><span>Spot</span><span>${t.spotId}</span></div>
      <div class="kv"><span>Status</span><span style="color:var(--reserved)">Reserved — awaiting entry</span></div>
      <button class="btn btn-primary" id="doEntry" style="width:100%;margin-top:14px">Register Vehicle Entry</button>`;
    box.querySelector('#doEntry').addEventListener('click',()=>{
      sp.status='occupied'; sp.vehicle.entryTime = new Date(); t.entryTime = sp.vehicle.entryTime;
      toast(`Entry logged for ${t.plate} at ${t.spotId}`); showAttendantResult(main,t);
    });
  } else if(t.status==='active' && sp.status==='occupied'){
    const mins = Math.floor((Date.now()-t.entryTime)/60000);
    const {hours, fee} = calcFee(mins);
    box.innerHTML = `
      <div class="kv"><span>Ticket</span><span class="mono">${t.id}</span></div>
      <div class="kv"><span>Vehicle</span><span class="mono">${t.plate}</span></div>
      <div class="kv"><span>Entry Time</span><span>${fmtTime(t.entryTime)}</span></div>
      <div class="kv"><span>Duration</span><span>${Math.floor(mins/60)}h ${mins%60}m (billed ${hours}h)</span></div>
      <div class="kv"><span>Amount Due</span><span style="color:var(--accent);font-weight:700">${fmtMoney(fee)}</span></div>
      <div class="field" style="margin-top:14px"><label>Payment Method</label>
        <select id="payMethod"><option>Cash</option><option>Credit Card</option><option>UPI</option></select>
      </div>
      <button class="btn btn-primary" id="doExit" style="width:100%">Confirm Payment &amp; Register Exit</button>`;
    box.querySelector('#doExit').addEventListener('click',()=>{
      const method = box.querySelector('#payMethod').value;
      t.exitTime = new Date(); t.amount = fee; t.paidVia = method; t.status='completed';
      state.paymentsLog.push({ticket:t.id, plate:t.plate, amount:fee, method, time:new Date()});
      sp.status='empty'; sp.vehicle=null;
      toast(`Payment of ${fmtMoney(fee)} received via ${method}. Spot ${t.spotId} freed.`);
      showAttendantResult(main,t);
    });
  } else {
    box.innerHTML = `<div class="kv"><span>Ticket</span><span class="mono">${t.id}</span></div>
      <div class="kv"><span>Status</span><span style="color:var(--text-dim)">Completed — ${fmtMoney(t.amount)} paid via ${t.paidVia}</span></div>`;
  }
}

/* ========================= ADMIN LOGIN (secured) ========================= */
function renderAdminLogin(main){
  if(state.admin.loggedIn){ go('admin'); return; }
  const now = Date.now();
  const locked = now < state.admin.lockUntil;
  main.innerHTML = `
    <div class="login-shell">
      <div class="card login-card">
        <div class="section-eyebrow">🔒 Restricted Access</div>
        <h2 style="margin:0 0 6px">Admin Sign In</h2>
        <p style="color:var(--text-dim);font-size:13px;margin:0 0 22px">Lot management is limited to authorized administrators.</p>
        <div class="field"><label>Username</label><input type="text" id="aUser" ${locked?'disabled':''}></div>
        <div class="field"><label>Password</label><input type="password" id="aPass" ${locked?'disabled':''}></div>
        <button class="btn btn-primary" id="aSubmit" style="width:100%" ${locked?'disabled':''}>Sign In Securely</button>
        <div id="aMsg" class="lock-msg"></div>
        <div class="hint">Demo credentials — admin / Parking@2026<br>Account locks for 30s after 3 failed attempts.</div>
      </div>
    </div>`;
  const msg = main.querySelector('#aMsg');
  if(locked){
    const secs = Math.ceil((state.admin.lockUntil-now)/1000);
    msg.textContent = `Too many failed attempts. Try again in ${secs}s.`;
    setTimeout(()=>{ if(state.screen==='adminlogin') renderAdminLogin(main); }, 1000);
    return;
  }
  main.querySelector('#aSubmit').addEventListener('click', ()=>{
    const u = main.querySelector('#aUser').value.trim();
    const p = main.querySelector('#aPass').value;
    if(u===state.admin.user && p===state.admin.pass){
      state.admin.loggedIn = true; state.admin.failCount = 0;
      toast('Welcome back, admin.');
      go('admin');
    } else {
      state.admin.failCount++;
      const left = 3 - state.admin.failCount;
      if(left<=0){ state.admin.lockUntil = Date.now()+30000; state.admin.failCount=0; renderAdminLogin(main); }
      else { msg.textContent = `Incorrect username or password. ${left} attempt${left===1?'':'s'} left.`; }
    }
  });
}

/* ========================= ADMIN PORTAL (no system design module) ========================= */
const ADMIN_NAV = [
  {id:'dashboard', label:'Dashboard', icon:'📊'},
  {id:'floors', label:'Parking Floors', icon:'🏢'},
  {id:'vehicles', label:'Vehicles', icon:'🚗'},
  {id:'customers', label:'Customers', icon:'👤'},
  {id:'payments', label:'Payments', icon:'💳'},
  {id:'analytics', label:'Analytics', icon:'📈'},
  {id:'settings', label:'Settings', icon:'⚙️'},
];
function renderAdmin(main){
  if(!state.admin.loggedIn){ go('adminlogin'); return; }
  main.innerHTML = `
    <div class="admin-shell card">
      <div class="admin-side">
        <div class="who">Signed in as<br><b style="color:var(--text)">admin</b></div>
        ${ADMIN_NAV.map(n=>`<button data-a="${n.id}" class="${state.adminScreen===n.id?'active':''}">${n.icon} ${n.label}</button>`).join('')}
        <button data-a="logout" style="color:var(--occupied);margin-top:14px">↩ Log Out</button>
      </div>
      <div class="admin-main" id="adminMain"></div>
    </div>`;
  main.querySelectorAll('[data-a]').forEach(b=>b.addEventListener('click',()=>{
    if(b.dataset.a==='logout'){ state.admin.loggedIn=false; toast('Logged out.'); go('landing'); return; }
    state.adminScreen = b.dataset.a; renderAdmin(main);
  }));
  const adminMain = main.querySelector('#adminMain');
  ({
    dashboard: adminDashboard, floors: adminFloors, vehicles: adminVehicles,
    customers: adminCustomers, payments: adminPayments, analytics: adminAnalytics, settings: adminSettings
  }[state.adminScreen])(adminMain);
}
function adminDashboard(el){
  const spots = allSpots();
  const occ = spots.filter(s=>s.status==='occupied').length;
  const free = spots.filter(s=>s.status==='empty').length;
  const ev = spots.filter(s=>s.type==='ev' && s.status==='empty').length;
  const revenue = state.paymentsLog.reduce((a,p)=>a+p.amount,0);
  el.innerHTML = `
    <h2 style="margin-top:0">Dashboard</h2>
    <div class="cards-row">
      <div class="card metric-card"><div class="m-lbl">Today's Revenue</div><div class="m-val">${fmtMoney(revenue)}</div></div>
      <div class="card metric-card"><div class="m-lbl">Vehicles Logged</div><div class="m-val">${state.bookings.length}</div></div>
      <div class="card metric-card"><div class="m-lbl">Available Spots</div><div class="m-val">${free}</div></div>
      <div class="card metric-card"><div class="m-lbl">Occupied Spots</div><div class="m-val">${occ}</div></div>
      <div class="card metric-card"><div class="m-lbl">EV Slots Free</div><div class="m-val">${ev}</div></div>
      <div class="card metric-card"><div class="m-lbl">Total Capacity</div><div class="m-val">${spots.length}</div></div>
      <div class="card metric-card"><div class="m-lbl">Active Tickets</div><div class="m-val">${state.bookings.filter(b=>b.status==='active').length}</div></div>
      <div class="card metric-card"><div class="m-lbl">Floors</div><div class="m-val">${state.floors.length}</div></div>
    </div>
    <div class="section-eyebrow">Recent Tickets</div>
    <div class="card" style="padding:0;overflow-x:auto">
      <table><thead><tr><th>Ticket</th><th>Vehicle</th><th>Spot</th><th>Status</th></tr></thead>
      <tbody>${state.bookings.slice(0,6).map(t=>`<tr><td class="mono">${t.id}</td><td class="mono">${t.plate}</td><td>${t.spotId}</td><td><span class="tag ${t.status==='active'?'reserved':'empty'}">${t.status}</span></td></tr>`).join('') || '<tr><td colspan="4" style="color:var(--text-dim)">No tickets yet.</td></tr>'}</tbody></table>
    </div>`;
}
function adminFloors(el){
  el.innerHTML = `<h2 style="margin-top:0">Parking Floors &amp; Spots</h2>
    <p style="color:var(--text-dim);font-size:13.5px;margin-top:-10px">Toggle a spot's status manually, e.g. to block it for maintenance.</p>
    <div id="floorsAdmin"></div>`;
  const wrap = el.querySelector('#floorsAdmin');
  state.floors.forEach((floor, idx)=>{
    const block = document.createElement('div'); block.className='floor-block';
    block.innerHTML = `<div class="floor-head"><h3>${FLOOR_NAMES[idx]}</h3><span class="floor-occ">${floor.filter(s=>s.status==='empty').length}/${floor.length} free</span></div>
      <div class="spot-grid">${floor.map(s=>`<div class="spot ${s.status} ${s.type==='ev'?'ev':''} ${s.type==='handicap'?'handicap':''}" data-id="${s.id}" style="cursor:pointer" title="Click to cycle status">${s.num}</div>`).join('')}</div>`;
    wrap.appendChild(block);
  });
  wrap.querySelectorAll('.spot').forEach(elx=>elx.addEventListener('click',()=>{
    const s = findSpot(elx.dataset.id);
    if(s.status==='empty'){ s.status='occupied'; s.vehicle = sampleVehicle(); }
    else if(s.status==='occupied'){ s.status='empty'; s.vehicle=null; }
    else if(s.status==='reserved'){ s.status='empty'; s.vehicle=null; }
    adminFloors(el);
  }));
}
function adminVehicles(el){
  const parked = allSpots().filter(s=>s.status==='occupied' && s.vehicle);
  el.innerHTML = `<h2 style="margin-top:0">Vehicles Currently Parked</h2>
    <div class="card" style="padding:0;overflow-x:auto"><table>
      <thead><tr><th>Vehicle No.</th><th>Type</th><th>Spot</th><th>Entry</th><th>Owner</th></tr></thead>
      <tbody>${parked.map(s=>`<tr><td class="mono">${s.vehicle.number}</td><td>${s.vehicle.type}</td><td>${s.id}</td><td>${fmtTime(new Date(s.vehicle.entryTime))}</td><td>${s.vehicle.owner}</td></tr>`).join('') || '<tr><td colspan="5" style="color:var(--text-dim)">No vehicles parked.</td></tr>'}</tbody>
    </table></div>`;
}
function adminCustomers(el){
  el.innerHTML = `<h2 style="margin-top:0">Customers</h2>
    <div class="card" style="padding:0;overflow-x:auto"><table>
      <thead><tr><th>Name</th><th>Phone</th><th>Vehicle</th><th>Ticket</th></tr></thead>
      <tbody>${state.bookings.map(t=>`<tr><td>${t.owner}</td><td class="mono">${t.phone}</td><td class="mono">${t.plate}</td><td class="mono">${t.id}</td></tr>`).join('') || '<tr><td colspan="4" style="color:var(--text-dim)">No customers yet.</td></tr>'}</tbody>
    </table></div>`;
}
function adminPayments(el){
  el.innerHTML = `<h2 style="margin-top:0">Payments</h2>
    <div class="card" style="padding:0;overflow-x:auto"><table>
      <thead><tr><th>Ticket</th><th>Vehicle</th><th>Amount</th><th>Method</th><th>Time</th></tr></thead>
      <tbody>${state.paymentsLog.slice().reverse().map(p=>`<tr><td class="mono">${p.ticket}</td><td class="mono">${p.plate}</td><td>${fmtMoney(p.amount)}</td><td>${p.method}</td><td>${fmtTime(p.time)}</td></tr>`).join('') || '<tr><td colspan="5" style="color:var(--text-dim)">No payments recorded yet.</td></tr>'}</tbody>
    </table></div>`;
}
let chartsInit=false, chart1, chart2;
function adminAnalytics(el){
  const spots = allSpots();
  const byType = {normal:0,ev:0,handicap:0,reserved:0};
  spots.forEach(s=>byType[s.type]++);
  const occ = spots.filter(s=>s.status==='occupied').length;
  const free = spots.filter(s=>s.status==='empty').length;
  const res = spots.filter(s=>s.status==='reserved').length;
  el.innerHTML = `<h2 style="margin-top:0">Analytics</h2>
    <div class="charts-row">
      <div class="card chart-card"><canvas id="chartOcc"></canvas></div>
      <div class="card chart-card"><canvas id="chartType"></canvas></div>
    </div>`;
  const ctx1 = el.querySelector('#chartOcc').getContext('2d');
  new Chart(ctx1, {type:'doughnut', data:{labels:['Occupied','Free','Reserved'], datasets:[{data:[occ,free,res], backgroundColor:['#F87171','#34D399','#60A5FA'], borderWidth:0}]},
    options:{plugins:{legend:{labels:{color:'#E9F1FB'}}, title:{display:true,text:'Live Occupancy',color:'#E9F1FB'}}}});
  const ctx2 = el.querySelector('#chartType').getContext('2d');
  new Chart(ctx2, {type:'bar', data:{labels:['Normal','EV','Accessible','Reserved'], datasets:[{label:'Spots', data:[byType.normal,byType.ev,byType.handicap,byType.reserved], backgroundColor:'#00D9FF'}]},
    options:{plugins:{legend:{display:false}, title:{display:true,text:'Spot Type Distribution',color:'#E9F1FB'}}, scales:{x:{ticks:{color:'#8CA0C4'},grid:{color:'rgba(255,255,255,0.05)'}},y:{ticks:{color:'#8CA0C4'},grid:{color:'rgba(255,255,255,0.05)'}}}}});
}
function adminSettings(el){
  el.innerHTML = `<h2 style="margin-top:0">Settings</h2>
    <div class="card form-card" style="max-width:520px">
      <div class="section-eyebrow">Hourly Rates</div>
      <div class="grid-2">
        <div class="field"><label>First Hour (₹)</label><input type="number" id="rFirst" value="${RATE.first}"></div>
        <div class="field"><label>Second Hour (₹)</label><input type="number" id="rSecond" value="${RATE.second}"></div>
        <div class="field"><label>Third Hour (₹)</label><input type="number" id="rThird" value="${RATE.third}"></div>
        <div class="field"><label>Each Extra Hour (₹)</label><input type="number" id="rExtra" value="${RATE.extra}"></div>
      </div>
      <button class="btn btn-primary" id="saveRates">Save Rates</button>
    </div>`;
  el.querySelector('#saveRates').addEventListener('click',()=>{
    RATE.first = +el.querySelector('#rFirst').value || RATE.first;
    RATE.second = +el.querySelector('#rSecond').value || RATE.second;
    RATE.third = +el.querySelector('#rThird').value || RATE.third;
    RATE.extra = +el.querySelector('#rExtra').value || RATE.extra;
    toast('Rates updated.');
  });
}

/* ========================= AI PARKING ASSISTANT ========================= */
document.getElementById('chat-fab').addEventListener('click', ()=>{
  state.chatOpen = !state.chatOpen;
  document.getElementById('chat-panel').classList.toggle('hidden', !state.chatOpen);
  renderChat();
});
function renderChat(){
  const panel = document.getElementById('chat-panel');
  if(!state.chatOpen) return;
  panel.innerHTML = `
    <div class="chat-head"><div><b>Parking Assistant</b><br><span>● live availability</span></div><button id="chatClose" style="background:none;border:none;color:var(--text-dim);font-size:16px">✕</button></div>
    <div class="chat-body" id="chatBody"></div>
    <div class="chat-quick">
      <button class="chip" data-q="Nearest available spot?">Nearest spot?</button>
      <button class="chip" data-q="Any EV spots free?">EV free?</button>
      <button class="chip" data-q="Fee for 3 hours?">Fee for 3h?</button>
      <button class="chip" data-q="Is the lot full?">Lot full?</button>
    </div>
    <div class="chat-input"><input type="text" id="chatInput" placeholder="Ask about parking..."><button class="btn btn-primary" id="chatSend" style="padding:10px 16px">➤</button></div>
  `;
  const body = panel.querySelector('#chatBody');
  body.innerHTML = state.chatLog.map(m=>`<div class="msg ${m.who}">${m.text}</div>`).join('');
  body.scrollTop = body.scrollHeight;
  panel.querySelector('#chatClose').addEventListener('click', ()=>{ state.chatOpen=false; panel.classList.add('hidden'); });
  panel.querySelectorAll('.chip').forEach(c=>c.addEventListener('click',()=>sendChat(c.dataset.q)));
  panel.querySelector('#chatSend').addEventListener('click', ()=>{
    const inp = panel.querySelector('#chatInput'); if(!inp.value.trim()) return;
    sendChat(inp.value.trim()); inp.value='';
  });
  panel.querySelector('#chatInput').addEventListener('keydown', e=>{ if(e.key==='Enter'){ e.preventDefault(); panel.querySelector('#chatSend').click(); }});
}
function sendChat(text){
  state.chatLog.push({who:'user', text});
  const reply = answerParkingQuery(text);
  state.chatLog.push({who:'bot', text:reply});
  renderChat();
}
function answerParkingQuery(raw){
  const q = raw.toLowerCase();
  const spots = allSpots();

  // fee calculation query
  const hourMatch = q.match(/(\d+)\s*(hour|hr|hrs|hours)/);
  if(q.includes('fee') || q.includes('cost') || q.includes('price') || q.includes('charge') || hourMatch){
    const hrs = hourMatch ? parseInt(hourMatch[1]) : 1;
    const {fee} = calcFee(hrs*60);
    return `For ${hrs} hour${hrs===1?'':'s'} of parking, the fee comes to <b>${fmtMoney(fee)}</b> (₹${RATE.first} first hour, ₹${RATE.second} second, ₹${RATE.third} third, ₹${RATE.extra}/hr after that).`;
  }

  // full lot check
  if(q.includes('full')){
    const freeTotal = spots.filter(s=>s.status==='empty').length;
    if(freeTotal===0) return `Yes — the lot is completely full right now across all ${state.floors.length} floors.`;
    return `Not yet — there ${freeTotal===1?'is':'are'} still <b>${freeTotal}</b> free spot${freeTotal===1?'':'s'} across the lot.`;
  }

  // EV query
  if(q.includes('ev') || q.includes('electric') || q.includes('charg')){
    const evFree = spots.filter(s=>s.type==='ev' && s.status==='empty');
    if(!evFree.length) return `All EV charging spots are occupied right now. I'll let you know as soon as one frees up.`;
    const s = evFree[0];
    return `Yes — <b>${evFree.length}</b> EV spot${evFree.length===1?'':'s'} free. The closest is <b>${s.id}</b> on ${FLOOR_NAMES[s.floor]}.`;
  }

  // handicap / accessible
  if(q.includes('handicap') || q.includes('accessible') || q.includes('disab')){
    const hFree = spots.filter(s=>s.type==='handicap' && s.status==='empty');
    if(!hFree.length) return `No accessible spots are free at the moment.`;
    const s = hFree[0];
    return `<b>${hFree.length}</b> accessible spot${hFree.length===1?'':'s'} free — nearest is <b>${s.id}</b> on ${FLOOR_NAMES[s.floor]}.`;
  }

  // floor-specific
  const floorMatch = q.match(/floor\s*(\d+)|ground floor/);
  if(floorMatch){
    const fIdx = q.includes('ground') ? 0 : Math.min(parseInt(floorMatch[1]), state.floors.length-1);
    const free = state.floors[fIdx].filter(s=>s.status==='empty');
    if(!free.length) return `${FLOOR_NAMES[fIdx]} is completely full right now.`;
    return `${FLOOR_NAMES[fIdx]} has <b>${free.length}</b> free spot${free.length===1?'':'s'}, e.g. <b>${free[0].id}</b>.`;
  }

  // nearest / available / where
  if(q.includes('nearest') || q.includes('available') || q.includes('free') || q.includes('where') || q.includes('spot')){
    const free = spots.filter(s=>s.status==='empty').sort((a,b)=> a.floor-b.floor || a.num-b.num);
    if(!free.length) return `Sorry, the lot is completely full right now. I'll notify you when a spot opens up.`;
    const s = free[0];
    return `The nearest available spot is <b>${s.id}</b> on ${FLOOR_NAMES[s.floor]}${s.type!=='normal'?` (${s.type} spot)`:''}. Want me to take you to booking?`;
  }

  return `I can help with live availability — try asking "nearest available spot", "any EV spots free", "is the lot full", or "fee for 2 hours".`;
}

/* ========================= INIT ========================= */
render();
</script>
</body>
</html>
