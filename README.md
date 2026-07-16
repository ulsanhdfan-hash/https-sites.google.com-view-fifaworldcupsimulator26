<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>2026 World Cup — Bracket</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Anton&family=Oswald:wght@400;500;600;700&family=Inter:wght@400;500;600;700&display=swap');

  :root{
    --pitch-dark:#0B3D2E;
    --pitch:#12523D;
    --turf-line:#2E8B63;
    --chalk:#F3F1E7;
    --gold:#D4AF37;
    --gold-soft:#E9CE7A;
    --ink:#0E1712;
    --muted:#7FA491;
    --card:#0F4536;
    --card-border:#1E6B4E;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:
      radial-gradient(circle at 20% 0%, #114a37 0%, transparent 45%),
      radial-gradient(circle at 90% 10%, #0d3f2f 0%, transparent 40%),
      var(--pitch-dark);
    color:var(--chalk);
    font-family:'Inter', sans-serif;
    min-height:100vh;
    padding-bottom:60px;
  }
  .stripes{
    position:fixed; inset:0; z-index:0; pointer-events:none; opacity:0.05;
    background: repeating-linear-gradient(90deg, #fff 0 2px, transparent 2px 90px);
  }
  header{
    position:relative; z-index:2;
    padding:28px 20px 18px;
    text-align:center;
    border-bottom:1px solid var(--card-border);
  }
  .langToggle{
    position:fixed; top:14px; right:14px; z-index:50;
    display:flex; background:rgba(0,0,0,0.35); border:1px solid var(--card-border);
    border-radius:999px; overflow:hidden; backdrop-filter:blur(6px);
  }
  .langToggle button{
    border:none; background:transparent; color:var(--muted);
    font-family:'Oswald',sans-serif; font-size:12px; letter-spacing:0.08em;
    padding:8px 14px; cursor:pointer; font-weight:600;
  }
  .langToggle button.active{ background:var(--gold); color:#1b1408; }

  .eyebrow{
    font-family:'Oswald',sans-serif; font-size:12px; letter-spacing:0.25em;
    text-transform:uppercase; color:var(--gold-soft); margin-bottom:8px;
  }
  h1{
    font-family:'Anton',sans-serif; font-weight:400;
    font-size:clamp(28px,7vw,46px); letter-spacing:0.02em;
    margin:0 0 8px; text-transform:uppercase;
    text-shadow:0 2px 0 rgba(0,0,0,0.3);
  }
  .subline{ color:var(--muted); font-size:13px; }
  .subline b{ color:var(--chalk); }

  main{ position:relative; z-index:2; max-width:720px; margin:0 auto; padding:0 16px; }

  .sectionTitle{
    font-family:'Oswald',sans-serif; text-transform:uppercase; letter-spacing:0.14em;
    font-size:13px; color:var(--gold-soft); margin:34px 0 12px;
    display:flex; align-items:center; gap:10px;
  }
  .sectionTitle::after{ content:""; flex:1; height:1px; background:var(--card-border); }

  /* Groups */
  .groupGrid{
    display:grid; grid-template-columns:repeat(auto-fill,minmax(150px,1fr));
    gap:10px;
  }
  .groupCard{
    background:var(--card); border:1px solid var(--card-border); border-radius:10px;
    padding:10px 12px;
  }
  .groupCard .gLabel{
    font-family:'Oswald',sans-serif; font-size:11px; letter-spacing:0.1em;
    color:var(--muted); text-transform:uppercase; margin-bottom:6px;
  }
  .teamRow{ display:flex; justify-content:space-between; font-size:13px; padding:2px 0; }
  .teamRow.q1{ color:var(--gold-soft); font-weight:600; }
  .teamRow.q2{ color:var(--chalk); font-weight:500; }
  .teamRow.q3{ color:var(--turf-line); font-weight:500; }
  .teamRow.q4{ color:var(--muted); }
  .teamRow .tag{ font-size:9px; opacity:0.8; }

  .legend{ font-size:11px; color:var(--muted); margin-top:8px; line-height:1.6;}
  .legend span{ display:inline-block; margin-right:14px; }
  .dot{ width:8px; height:8px; border-radius:50%; display:inline-block; margin-right:5px; }

  /* Round list */
  .roundBlock{ margin-bottom:6px; }
  .roundHead{
    font-family:'Oswald',sans-serif; font-size:14px; font-weight:600;
    letter-spacing:0.06em; color:var(--chalk); margin:18px 0 8px;
    display:flex; justify-content:space-between; align-items:baseline;
  }
  .roundHead small{ color:var(--muted); font-weight:400; font-size:11px; }

  .match{
    background:var(--card); border:1px solid var(--card-border);
    border-radius:10px; padding:10px 14px; margin-bottom:8px;
    display:flex; align-items:center; justify-content:space-between; gap:10px;
    font-size:14px;
  }
  .match .teams{ display:flex; flex-direction:column; gap:3px; flex:1; }
  .match .team{ display:flex; justify-content:space-between; gap:8px; }
  .match .team.winner .name{ color:var(--gold-soft); font-weight:700; }
  .match .team.loser .name{ color:var(--muted); }
  .match .score{ font-family:'Oswald',sans-serif; font-weight:600; min-width:18px; text-align:right; }
  .match .meta{
    font-size:10px; color:var(--muted); text-align:right; white-space:nowrap;
    border-left:1px solid var(--card-border); padding-left:10px; line-height:1.5;
  }
  .pens{ font-size:10px; color:var(--gold-soft); }

  .tbdCard{
    background:linear-gradient(135deg, rgba(212,175,55,0.12), rgba(212,175,55,0.03));
    border:1px dashed var(--gold);
    border-radius:12px; padding:16px; margin-bottom:10px;
  }
  .tbdCard .label{
    font-family:'Oswald',sans-serif; font-size:11px; letter-spacing:0.12em;
    color:var(--gold-soft); text-transform:uppercase; margin-bottom:8px;
  }
  .tbdCard .vs{
    font-family:'Anton',sans-serif; font-size:22px; text-transform:uppercase;
    display:flex; justify-content:space-between; align-items:center;
  }
  .tbdCard .vsdivider{ color:var(--gold); font-size:14px; font-family:'Oswald',sans-serif; }
  .tbdCard .when{ margin-top:8px; font-size:12px; color:var(--muted); }

  footer{
    text-align:center; color:var(--muted); font-size:11px; margin-top:40px; padding:0 20px;
    line-height:1.7;
  }

  [data-kr]{ display:none; }
  body.kr [data-en]{ display:none; }
  body.kr [data-kr]{ display:inline; }
  body.kr [data-kr].block{ display:block; }
</style>
</head>
<body>
<div class="stripes"></div>

<div class="langToggle">
  <button id="btnEn" class="active">EN</button>
  <button id="btnKr">한국어</button>
</div>

<header>
  <div class="eyebrow" data-en>Real Draw · Real Results</div>
  <div class="eyebrow" data-kr>실제 조편성 · 실제 결과</div>
  <h1 data-en>FIFA World Cup 2026</h1>
  <h1 data-kr>2026 북중미 월드컵</h1>
  <div class="subline">
    <span data-en">Host: <b>USA · Canada · Mexico</b> &nbsp;|&nbsp; Jun 11 – Jul 19, 2026</span>
    <span data-en>Host: <b>USA · Canada · Mexico</b> &nbsp;|&nbsp; Jun 11 – Jul 19, 2026</span>
    <span data-kr>개최국: <b>미국 · 캐나다 · 멕시코</b> &nbsp;|&nbsp; 2026.6.11 – 7.19</span>
  </div>
</header>

<main>

  <div class="sectionTitle"><span data-en>Group Stage — Final Standings</span><span data-kr>조별리그 — 최종 순위</span></div>
  <div class="groupGrid" id="groupGrid"></div>
  <div class="legend">
    <span><span class="dot" style="background:var(--gold-soft)"></span><span data-en>1st (advanced)</span><span data-kr>1위(진출)</span></span>
    <span><span class="dot" style="background:var(--chalk)"></span><span data-en>2nd (advanced)</span><span data-kr>2위(진출)</span></span>
    <span><span class="dot" style="background:var(--turf-line)"></span><span data-en>3rd (best-8 → advanced)</span><span data-kr>3위(상위 8팀 진출)</span></span>
    <span><span class="dot" style="background:var(--muted)"></span><span data-en>Eliminated</span><span data-kr>탈락</span></span>
  </div>

  <div id="rounds"></div>

  <div class="sectionTitle"><span data-en>Still to Come</span><span data-kr>남은 경기</span></div>
  <div class="tbdCard">
    <div class="label" data-en>3rd Place Playoff — Sat, Jul 18</div>
    <div class="label" data-kr>3·4위전 — 7월 18일(토)</div>
    <div class="vs"><span>France</span><span class="vsdivider">VS</span><span>England</span></div>
    <div class="when" data-en>Hard Rock Stadium, Miami</div>
    <div class="when" data-kr>하드록 스타디움, 마이애미</div>
  </div>
  <div class="tbdCard">
    <div class="label" data-en>FINAL — Sun, Jul 19</div>
    <div class="label" data-kr>결승전 — 7월 19일(일)</div>
    <div class="vs"><span>Spain</span><span class="vsdivider">VS</span><span>Argentina</span></div>
    <div class="when" data-en>MetLife Stadium, New York/New Jersey</div>
    <div class="when" data-kr>메트라이프 스타디움, 뉴욕/뉴저지</div>
  </div>

  <footer>
    <span data-en>Spain enter the final unbeaten; Argentina are chasing back-to-back titles behind Lionel Messi's tournament goal record. All three host nations (USA, Mexico, Canada) were eliminated in the Round of 16.</span>
    <span data-kr>스페인은 이번 대회 무패로 결승에 올랐고, 아르헨티나는 메시의 득점 행진과 함께 대회 2연패에 도전합니다. 개최국 3팀(미국·멕시코·캐나다)은 모두 16강에서 탈락했습니다.</span>
  </footer>

</main>

<script>
const groups = [
 {g:"A", teams:[["Mexico","멕시코",1],["South Africa","남아공",2],["South Korea","대한민국",4],["Czechia","체코",4]]},
 {g:"B", teams:[["Switzerland","스위스",1],["Canada","캐나다",2],["Bosnia & Herz.","보스니아",3],["Qatar","카타르",4]]},
 {g:"C", teams:[["Brazil","브라질",1],["Morocco","모로코",2],["Haiti","아이티",4],["Scotland","스코틀랜드",4]]},
 {g:"D", teams:[["United States","미국",1],["Australia","호주",2],["Paraguay","파라과이",3],["Türkiye","튀르키예",4]]},
 {g:"E", teams:[["Germany","독일",1],["Ivory Coast","코트디부아르",2],["Ecuador","에콰도르",3],["Curaçao","퀴라소",4]]},
 {g:"F", teams:[["Netherlands","네덜란드",1],["Japan","일본",2],["Sweden","스웨덴",3],["Tunisia","튀니지",4]]},
 {g:"G", teams:[["Belgium","벨기에",1],["Egypt","이집트",2],["Iran","이란",4],["New Zealand","뉴질랜드",4]]},
 {g:"H", teams:[["Spain","스페인",1],["Cape Verde","카보베르데",2],["Saudi Arabia","사우디아라비아",4],["Uruguay","우루과이",4]]},
 {g:"I", teams:[["France","프랑스",1],["Norway","노르웨이",2],["Senegal","세네갈",3],["Iraq","이라크",4]]},
 {g:"J", teams:[["Argentina","아르헨티나",1],["Austria","오스트리아",2],["Algeria","알제리",3],["Jordan","요르단",4]]},
 {g:"K", teams:[["Colombia","콜롬비아",1],["Portugal","포르투갈",2],["DR Congo","콩고민주공화국",3],["Uzbekistan","우즈베키스탄",4]]},
 {g:"L", teams:[["England","잉글랜드",1],["Croatia","크로아티아",2],["Ghana","가나",3],["Panama","파나마",4]]},
];

const rounds = [
 { key:"r32", en:"Round of 32", kr:"32강", sub_en:"Jun 28 – Jul 3", sub_kr:"6.28 – 7.3",
   matches:[
    ["South Africa","남아공",0,"Canada","캐나다",1,"","6/28"],
    ["Brazil","브라질",2,"Japan","일본",1,"","6/29"],
    ["Germany","독일",1,"Paraguay","파라과이",1,"pens 3–4","6/29"],
    ["Netherlands","네덜란드",1,"Morocco","모로코",1,"pens 2–3","6/29"],
    ["Ivory Coast","코트디부아르",1,"Norway","노르웨이",2,"","6/30"],
    ["France","프랑스",3,"Sweden","스웨덴",0,"","6/30"],
    ["Mexico","멕시코",2,"Ecuador","에콰도르",0,"","6/30"],
    ["England","잉글랜드",2,"DR Congo","콩고민주공화국",1,"","7/1"],
    ["Belgium","벨기에",3,"Senegal","세네갈",2,"aet","7/1"],
    ["United States","미국",2,"Bosnia & Herz.","보스니아",0,"","7/1"],
    ["Spain","스페인",3,"Austria","오스트리아",0,"","7/2"],
    ["Portugal","포르투갈",2,"Croatia","크로아티아",1,"","7/2"],
    ["Switzerland","스위스",2,"Algeria","알제리",0,"","7/2"],
    ["Australia","호주",1,"Egypt","이집트",1,"pens 2–4","7/3"],
    ["Argentina","아르헨티나",3,"Cape Verde","카보베르데",2,"aet","7/3"],
    ["Colombia","콜롬비아",1,"Ghana","가나",0,"","7/3"],
   ]},
 { key:"r16", en:"Round of 16", kr:"16강", sub_en:"Jul 4 – 7", sub_kr:"7.4 – 7.7",
   matches:[
    ["Canada","캐나다",0,"Morocco","모로코",3,"","7/4"],
    ["Paraguay","파라과이",0,"France","프랑스",1,"","7/4"],
    ["Brazil","브라질",1,"Norway","노르웨이",2,"","7/5"],
    ["Mexico","멕시코",2,"England","잉글랜드",3,"","7/5"],
    ["Portugal","포르투갈",0,"Spain","스페인",1,"","7/6"],
    ["United States","미국",1,"Belgium","벨기에",4,"","7/6"],
    ["Argentina","아르헨티나",3,"Egypt","이집트",2,"","7/7"],
    ["Switzerland","스위스",0,"Colombia","콜롬비아",0,"pens 3–4","7/7"],
   ]},
 { key:"qf", en:"Quarterfinals", kr:"8강", sub_en:"Jul 9 – 11", sub_kr:"7.9 – 7.11",
   matches:[
    ["France","프랑스",2,"Morocco","모로코",0,"","7/9"],
    ["Spain","스페인",2,"Belgium","벨기에",1,"","7/10"],
    ["England","잉글랜드",2,"Norway","노르웨이",1,"aet","7/11"],
    ["Argentina","아르헨티나",3,"Switzerland","스위스",1,"aet","7/11"],
   ]},
 { key:"sf", en:"Semifinals", kr:"4강", sub_en:"Jul 14 – 15", sub_kr:"7.14 – 7.15",
   matches:[
    ["Spain","스페인",2,"France","프랑스",0,"","7/14"],
    ["Argentina","아르헨티나",2,"England","잉글랜드",1,"","7/15"],
   ]},
];

function buildGroups(){
  const grid = document.getElementById('groupGrid');
  groups.forEach(gr=>{
    const card = document.createElement('div');
    card.className = 'groupCard';
    const label = document.createElement('div');
    label.className = 'gLabel';
    label.innerHTML = `<span data-en>Group ${gr.g}</span><span data-kr>${gr.g}조</span>`;
    card.appendChild(label);
    gr.teams.forEach(([en,kr,pos])=>{
      const row = document.createElement('div');
      row.className = 'teamRow q'+pos;
      row.innerHTML = `<span><span data-en>${en}</span><span data-kr>${kr}</span></span>`;
      card.appendChild(row);
    });
    grid.appendChild(card);
  });
}

function buildRounds(){
  const wrap = document.getElementById('rounds');
  rounds.forEach(r=>{
    const block = document.createElement('div');
    block.className = 'roundBlock';
    const head = document.createElement('div');
    head.className = 'roundHead';
    head.innerHTML = `<span><span data-en>${r.en}</span><span data-kr>${r.kr}</span></span><small><span data-en>${r.sub_en}</span><span data-kr>${r.sub_kr}</span></small>`;
    block.appendChild(head);
    r.matches.forEach(m=>{
      const [aEn,aKr,aScore,bEn,bKr,bScore,note,date] = m;
      const aWin = aScore > bScore || (aScore===bScore && note.includes('4–3') ) ;
      const aWinner = aScore > bScore;
      const bWinner = bScore > aScore;
      const div = document.createElement('div');
      div.className = 'match';
      div.innerHTML = `
        <div class="teams">
          <div class="team ${aWinner?'winner':'loser'}">
            <span class="name"><span data-en>${aEn}</span><span data-kr>${aKr}</span></span>
            <span class="score">${aScore}</span>
          </div>
          <div class="team ${bWinner?'winner':'loser'}">
            <span class="name"><span data-en>${bEn}</span><span data-kr>${bKr}</span></span>
            <span class="score">${bScore}</span>
          </div>
        </div>
        <div class="meta">${date}${note?`<br><span class="pens">${note}</span>`:''}</div>
      `;
      block.appendChild(div);
    });
    wrap.appendChild(block);
  });
}

buildGroups();
buildRounds();

document.getElementById('btnEn').addEventListener('click', ()=>{
  document.body.classList.remove('kr');
  document.getElementById('btnEn').classList.add('active');
  document.getElementById('btnKr').classList.remove('active');
});
document.getElementById('btnKr').addEventListener('click', ()=>{
  document.body.classList.add('kr');
  document.getElementById('btnKr').classList.add('active');
  document.getElementById('btnEn').classList.remove('active');
});
</script>
</body>
</html>
