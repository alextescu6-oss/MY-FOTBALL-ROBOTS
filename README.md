# MY-FOTBALL-ROBOTS
ANALIZĂ AUTOMATA FOTBAL 
<!DOCTYPE html>

<html lang="ro">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>MY FOOTBALL ROBOTS V2.2</title>

<style>

*{box-sizing:border-box}

body{margin:0;background:#08111f;color:#f4f7ff;font-family:Arial,sans-serif}

header{background:#10233b;padding:22px 15px;text-align:center;border-bottom:2px solid #20d68b}

h1{font-size:23px;margin:0;color:#20d68b}

header p{color:#b9c9dc;font-size:12px}

main{padding:15px;max-width:750px;margin:auto}

.card{background:#14243a;border:1px solid #29415e;border-radius:13px;padding:15px;margin-bottom:14px}

h2{font-size:17px;color:#20d68b;margin-top:0}

label{display:block;font-size:13px;margin:12px 0 6px;color:#c5d4e7}

input,select{width:100%;padding:12px;border-radius:8px;border:1px solid #45617d;background:#091729;color:white;font-size:15px}

button{background:#16bd7b;color:#061a14;border:0;border-radius:9px;padding:13px;font-weight:bold;width:100%;margin-top:12px;font-size:15px}

button:disabled{opacity:.5}

.match{padding:12px;border-bottom:1px solid #34465d;font-size:14px}

.small{font-size:12px;color:#9eb2c9}

.result{line-height:1.8;font-size:14px}

.green{color:#20d68b}

.warning{color:#ffcb69}

.robot{padding:10px;background:#0b192b;border-radius:8px;margin:8px 0}

footer{text-align:center;color:#71869f;font-size:11px;padding:20px}

</style>

</head>

<body>

<header>

<h1>⚽ MY FOOTBALL ROBOTS</h1>

<p>INTELLIGENT FOOTBALL ANALYSIS · VERSION 2.2</p>

</header>

<main>

<div class="card">

<h2>⚙️ Configurare</h2>

<label>Campionat</label>

<select id="league">

<option value="ENG_1_premier-league">Premier League</option>

<option value="ESP_1_la-liga">La Liga</option>

<option value="GER_1_bundesliga">Bundesliga</option>

<option value="ITA_1_serie-a">Serie A</option>

<option value="FRA_1_ligue-1">Ligue 1</option>

<option value="NED_1_eredivisie">Eredivisie</option>

<option value="POR_1_primeira-liga">Portugalia</option>

<option value="UEFA_1_champions-league">Champions League</option>

<option value="GRE_1_super-league">Grecia</option>

</select>

<button onclick="loadData()">🔄 ACTUALIZEAZĂ DATELE</button>

<p id="status" class="small">Aștept conectarea la sursa de date...</p>

</div>

<div class="card">

<h2>📅 Meciuri programate</h2>

<input id="search" placeholder="Caută echipa..." oninput="showFixtures()">

<div id="fixtures">Apasă actualizare pentru meciuri.</div>

</div>

<div class="card">

<h2>🤖 Analiză meci</h2>

<label>Echipa gazdă</label>

<input id="home" placeholder="Ex: Arsenal">

<label>Echipa oaspete</label>

<input id="away" placeholder="Ex: Liverpool">

<button onclick="analyze()">ANALIZEAZĂ MECIUL</button>

<div id="analysis" class="result"></div>

</div>

<div class="card">

<h2>📊 Istoric analize</h2>

<div id="history"></div>

<button onclick="clearHistory()" style="background:#d85b5b;color:white">ȘTERGE ISTORICUL</button>

</div>

<div class="card">

<h2>🧠 Roboții activi</h2>

<div class="robot">⚽ Robot 1 – Analiză generală</div>

<div class="robot">🎯 Robot 2 – 1X2</div>

<div class="robot">🚩 Robot 3 – Cornere</div>

<div class="robot">🟨 Robot 4 – Cartonașe</div>

<div class="robot">🥅 Robot 5 – Șuturi</div>

<div class="robot">📈 Robot 6 – Goluri</div>

</div>

<div class="card">

<h2>ℹ️ Surse și precizie</h2>

<p class="small">Sursa: Open Matchday, date CSV publice.</p>

<p class="small">Datele se actualizează zilnic, nu în timp real. Statisticile lipsă nu sunt considerate zero. Accidentări, cote și știri nu sunt furnizate de această sursă.</p>

</div>

</main>

<footer>MY FOOTBALL ROBOTS V2.2 · PERSONAL PROJECT</footer>

<script>

const BASE="https://raw.githubusercontent.com/oladeeayo/open-matchday/master/data/";

const SEASON="2627";

let results=[];

let fixtures=[];

function parseCSV(text){

 const lines=text.trim().split(/\r?\n/);

 if(lines.length<2)return [];

 const headers=lines[0].split(",").map(x=>x.trim());

 return lines.slice(1).map(line=>{

  const cells=[];

  let value="",quoted=false;

  for(let i=0;i<line.length;i++){

   const c=line[i];

   if(c==='"'){

    if(quoted&&line[i+1]==='"'){value+='"';i++}

    else quoted=!quoted;

   }else if(c===","&&!quoted){cells.push(value);value=""}

   else value+=c;

  }

  cells.push(value);

  return Object.fromEntries(headers.map((h,i)=>[h,(cells[i]||"").trim()]));

 });

}

async function loadData(){

 const league=document.getElementById("league").value;

 const status=document.getElementById("status");

 status.textContent="Se descarcă datele...";

 try{

  const [r,f]=await Promise.all([

   fetch(BASE+league+"/results_"+SEASON+".csv"),

   fetch(BASE+league+"/fixtures_"+SEASON+".csv")

  ]);

  if(!r.ok||!f.ok)throw Error("Fișiere indisponibile pentru acest campionat.");

  results=parseCSV(await r.text());

  fixtures=parseCSV(await f.text());

  status.textContent="Date încărcate: "+results.length+" rezultate și "+fixtures.length+" programări. Sursa nu este live.";

  showFixtures();

 }catch(e){

  status.textContent="Eroare: "+e.message;

  results=[];fixtures=[];

  document.getElementById("fixtures").textContent="Nu s-au putut încărca datele.";

 }

}

function showFixtures(){

 const q=document.getElementById("search").value.toLowerCase();

 const today=new Date().toISOString().slice(0,10);

 const list=fixtures.filter(m=>

  (!q||(m.home+" "+m.away).toLowerCase().includes(q))

  &&m.date>=today

 ).sort((a,b)=>a.date.localeCompare(b.date)).slice(0,40);

 document.getElementById("fixtures").innerHTML=list.length?

 list.map(m=>`<div class="match">

 <b>${m.home} – ${m.away}</b><br>

 <span class="small">${m.date} ${m.time||""}</span>

 <button onclick="selectMatch('${encodeURIComponent(m.home)}','${encodeURIComponent(m.away)}')">ANALIZEAZĂ</button>

 </div>`).join("")

 :"Nu există meciuri viitoare găsite.";

}

function selectMatch(h,a){

 document.getElementById("home").value=decodeURIComponent(h);

 document.getElementById("away").value=decodeURIComponent(a);

 analyze();

}

function number(v){

 if(v===undefined||v===null||v==="")return null;

 const n=Number(v);

 return Number.isFinite(n)?n:null;

}

function teamMatches(team){

 return results.filter(m=>

  (m.home||"").toLowerCase()===team.toLowerCase()||

  (m.away||"").toLowerCase()===team.toLowerCase()

 ).filter(m=>number(m.ft_home)!==null&&number(m.ft_away)!==null)

 .sort((a,b)=>b.date.localeCompare(a.date)).slice(0,5);

}

function stats(team){

 const games=teamMatches(team);

 const values={played:games.length,wins:0,draws:0,losses:0,goals:0,conceded:0,corners:[],shots:[],cards:[]};

 games.forEach(m=>{

  const home=m.home.toLowerCase()===team.toLowerCase();

  const gf=number(home?m.ft_home:m.ft_away);

  const ga=number(home?m.ft_away:m.ft_home);

  values.goals+=gf;

  values.conceded+=ga;

  if(gf>ga)values.wins++;

  else if(gf===ga)values.draws++;

  else values.losses++;

  const c=number(m[home?"home_corners":"away_corners"]);

  if(c!==null)values.corners.push(c);

  const s=number(m[home?"home_shots":"away_shots"]);

  if(s!==null)values.shots.push(s);

  const y=number(m[home?"home_yellow":"away_yellow"]);

  const red=number(m[home?"home_red":"away_red"]);

  if(y!==null||red!==null)values.cards.push((y||0)+(red||0));

 });

 return values;

}

function avg(arr){

 return arr.length?(arr.reduce((a,b)=>a+b,0)/arr.length).toFixed(1):null;

}

function analyze(){

 const h=document.getElementById("home").value.trim();

 const a=document.getElementById("away").value.trim();

 const out=document.getElementById("analysis");

 if(!h||!a){out.textContent="Introdu ambele echipe.";return}

 if(!results.length){out.textContent="Încarcă mai întâi datele.";return}

 const H=stats(h),A=stats(a);

 if(!H.played||!A.played){

  out.textContent="Nu există suficiente rezultate pentru una sau ambele echipe în campionatul selectat.";

  return;

 }

 const total=H.wins+H.draws+H.losses+A.wins+A.draws+A.losses;

 const homeScore=H.wins+H.draws/2;

 const awayScore=A.wins+A.draws/2;

 const p1=100*homeScore/(H.played+A.played);

 const p2=100*awayScore/(H.played+A.played);

 const px=Math.max(0,100-p1-p2);

 const cornerH=avg(H.corners),cornerA=avg(A.corners);

 const shotsH=avg(H.shots),shotsA=avg(A.shots);

 const cardsH=avg(H.cards),cardsA=avg(A.cards);

 const goalH=H.goals/H.played,goalA=A.goals/A.played;

 const goalAvg=(goalH+goalA)/2;

 const pct=n=>Math.round(n)+"%";

 const date=new Date().toLocaleString("ro-RO");

 let html=`

 <h3 class="green">${h} – ${a}</h3>

 <p><b>Analiză pe ultimele maximum 5 meciuri:</b></p>

 <div class="robot">🤖 Robot 1 – Formă: ${H.wins} victorii gazde / ${A.wins} victorii oaspeți.</div>

 <div class="robot">🤖 Robot 2 – Indicator orientativ 1X2: 1 ${pct(p1)} · X ${pct(px)} · 2 ${pct(p2)}. Nu reprezintă probabilități calibrate.</div>

 <div class="robot">🤖 Robot 3 – Cornere medii: ${cornerH??"date lipsă"} / ${cornerA??"date lipsă"}. </div>

 <div class="robot">🤖 Robot 4 – Cartonașe medii: ${cardsH??"date lipsă"} / ${cardsA??"date lipsă"}.</div>

 <div class="robot">🤖 Robot 5 – Șuturi medii: ${shotsH??"date lipsă"} / ${shotsA??"date lipsă"}.</div>

 <div class="robot">🤖 Robot 6 – Goluri marcate mediu: ${goalH.toFixed(1)} / ${goalA.toFixed(1)}.</div>

 <p class="warning">⚠️ Date istorice, nu predicții garantate. Lipsa statisticilor nu înseamnă zero.</p>

 <p class="small">Meciuri analizate: ${H.played} + ${A.played}. Generat: ${date}</p>`;

 out.innerHTML=html;

 saveHistory(h,a,html);

}

function saveHistory(h,a,html){

 let data=JSON.parse(localStorage.getItem("mfr22")||"[]");

 data.unshift({h,a,date:new Date().toLocaleString("ro-RO")});

 localStorage.setItem("mfr22",JSON.stringify(data.slice(0,30)));

 showHistory();

}

function showHistory(){

 const data=JSON.parse(localStorage.getItem("mfr22")||"[]");

 document.getElementById("history").innerHTML=data.length?

 data.map(x=>`<div class="match"><b>${x.h} – ${x.a}</b><br><span class="small">${x.date}</span></div>`).join("")

 :"Nu există analize salvate.";

}

function clearHistory(){

 if(confirm("Ștergi istoricul?")){

 localStorage.removeItem("mfr22");
oveItem

 showHistory();

 }

}

showHistory();

</script>

</body>

</