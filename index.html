<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>오늘 뭐 먹지? | 저녁 메뉴 룰렛</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:25px 15px;font-family:"Malgun Gothic",Arial,sans-serif;background:linear-gradient(135deg,#eef2ff,#fdf2f8);color:#1e293b;min-height:100vh}
.container{max-width:650px;margin:auto}
header{text-align:center;margin-bottom:25px}
header h1{font-size:32px;margin-bottom:10px}
header p{color:#64748b;font-size:15px}
.card{background:white;border-radius:24px;padding:25px;margin-bottom:20px;box-shadow:0 10px 35px #00000012}
h2{font-size:19px;margin-top:0}
.categories{display:flex;flex-wrap:wrap;gap:8px;margin-top:15px}
.category-btn{border:1px solid #e2e8f0;background:#f8fafc;color:#334155;padding:10px 15px;border-radius:30px;cursor:pointer;font-size:14px;font-weight:bold}
.category-btn.active{background:#4f46e5;color:white;border-color:#4f46e5}
.wheel-info{display:flex;justify-content:space-between;margin-bottom:20px;font-size:14px;color:#64748b}
.wheel-container{position:relative;width:100%;max-width:420px;margin:auto}
canvas{display:block;width:100%;height:auto}
.pointer{position:absolute;top:-4px;left:50%;transform:translateX(-50%);width:0;height:0;border-left:15px solid transparent;border-right:15px solid transparent;border-top:30px solid #1e293b;z-index:2}
.spin-btn{display:block;width:100%;margin-top:25px;padding:18px;background:linear-gradient(135deg,#6366f1,#8b5cf6);border:0;border-radius:16px;color:white;font-size:19px;font-weight:bold;cursor:pointer}
.spin-btn:hover{filter:brightness(1.08)}
.result{margin-top:20px;padding:20px;border-radius:16px;background:#eef2ff;text-align:center;color:#4338ca;font-size:21px;font-weight:bold;overflow-wrap:anywhere}
.menu-form{display:flex;gap:10px;margin:15px 0}
.menu-input{flex:1;min-width:0;padding:13px;border:1px solid #cbd5e1;border-radius:10px;font-size:15px}
.add-btn{background:#1e293b;color:white;border:0;padding:12px 18px;border-radius:10px;cursor:pointer;font-weight:bold}
.menu-list{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin-top:20px}
.menu-item{display:flex;align-items:center;justify-content:space-between;gap:5px;padding:11px;border:1px solid #e2e8f0;border-radius:10px;font-size:14px;min-width:0}
.menu-item span{overflow-wrap:anywhere;min-width:0}
.delete-btn{border:0;background:transparent;color:#ef4444;font-size:19px;cursor:pointer;flex-shrink:0}
.reset-btn{margin-top:20px;background:transparent;border:0;color:#4f46e5;cursor:pointer;text-decoration:underline}
.history-list{list-style:none;padding:0;margin:15px 0}
.history-list li{background:#f8fafc;border:1px solid #e2e8f0;border-radius:12px;padding:13px 15px;margin-bottom:9px;font-size:15px;font-weight:600;color:#334155}
.history-list li:first-child{background:#eef2ff;border-color:#c7d2fe;color:#4338ca}
.history-list .history-empty{color:#64748b;font-weight:normal;text-align:center}
button:disabled{opacity:.5;cursor:not-allowed}
button:focus-visible,input:focus-visible{outline:3px solid #818cf8;outline-offset:2px}
footer{text-align:center;color:#94a3b8;font-size:12px;padding:20px}
@media(max-width:480px){.card{padding:17px}header h1{font-size:27px}}
</style>
</head>
<body>
<div class="container">
<header>
<h1>🍽️ 오늘 뭐 먹지?</h1>
<p>저녁 메뉴 고민은 이제 그만! 룰렛에게 맡겨보세요.</p>
</header>

<section class="card">
<h2>🍱 음식 종류 선택</h2>
<div class="categories" id="categories"></div>
</section>

<section class="card">
<div class="wheel-info">
<strong>🎯 저녁 메뉴 룰렛</strong>
<span id="menuCount">0개 메뉴</span>
</div>
<div class="wheel-container">
<div class="pointer"></div>
<canvas id="wheel" width="600" height="600" role="img" aria-label="저녁 메뉴 선택 룰렛"></canvas>
</div>
<button class="spin-btn" id="spinBtn" type="button">🎡 룰렛 돌리기!</button>
<div class="result" id="result" role="status" aria-live="polite">오늘의 저녁 메뉴는?</div>
</section>

<section class="card" id="historySection">
<h2>🕒 최근 추천 메뉴</h2>
<p style="color:#64748b;font-size:14px">최근 5번의 룰렛 결과를 확인할 수 있습니다.</p>
<ol id="historyList" class="history-list"></ol>
<button id="clearHistoryBtn" class="reset-btn" type="button">🗑️ 기록 전체 삭제</button>
</section>

<section class="card">
<h2>📋 후보 메뉴 관리</h2>
<p style="color:#64748b;font-size:14px">원하는 메뉴를 추가하거나 먹고 싶지 않은 메뉴를 제외하세요.</p>
<form class="menu-form" id="menuForm">
<input type="text" class="menu-input" id="menuInput" placeholder="메뉴 입력 (예: 치킨)" maxlength="30" aria-label="추가할 메뉴" required>
<button class="add-btn" type="submit">추가</button>
</form>
<div class="menu-list" id="menuList"></div>
<button class="reset-btn" id="resetBtn" type="button">🔄 전체 메뉴 초기화</button>
</section>

<footer>오늘 뭐 먹지? © 2026 | Dinner Roulette</footer>
</div>

<script>
"use strict";

const defaultMenus = {
 "한식":["김치찌개","된장찌개","제육볶음","삼겹살","불고기","비빔밥","순두부찌개","국밥","갈비탕","닭갈비","찜닭","감자탕"],
 "중식":["짜장면","짬뽕","탕수육","마라탕","볶음밥","마파두부","양꼬치","꿔바로우","유린기","고추잡채","울면","마라샹궈"],
 "일식":["초밥","라멘","돈카츠","우동","규동","가츠동","오코노미야키","카레라이스","사케동","텐동","소바","야키소바"],
 "양식":["파스타","피자","스테이크","햄버거","리조또","샐러드","그라탱","샌드위치","필라프","라자냐","바비큐","오믈렛"],
 "분식":["떡볶이","김밥","라볶이","순대","튀김","쫄면","어묵","돈가스김밥","치즈떡볶이","비빔국수","잔치국수","만두"],
 "아시안":["쌀국수","팟타이","나시고렝","분짜","똠얌꿍","반미","푸팟퐁커리","월남쌈","카오팟","인도커리","탄두리치킨","미고렝"]
};

const STORAGE_KEY = "dinnerRouletteMenusV1";
const HISTORY_KEY = "dinnerRouletteHistoryV1";
const TAU = Math.PI * 2;
const $ = id => document.getElementById(id);

function cloneDefaults(){
 return JSON.parse(JSON.stringify(defaultMenus));
}

function loadMenus(){
 try{
  const saved = localStorage.getItem(STORAGE_KEY);
  if(!saved)return cloneDefaults();
  const parsed = JSON.parse(saved);
  const result = {};
  for(const category of Object.keys(defaultMenus)){
   if(!Array.isArray(parsed[category]))return cloneDefaults();
   result[category] = parsed[category]
    .filter(x=>typeof x==="string"&&x.trim()&&x.length<=30)
    .slice(0,100);
  }
  return result;
 }catch(e){return cloneDefaults();}
}

function loadHistory(){
 try{
  const parsed=JSON.parse(localStorage.getItem(HISTORY_KEY)||"[]");
  return Array.isArray(parsed)
   ? parsed.filter(x=>typeof x==="string"&&x.length<=30).slice(0,5)
   : [];
 }catch(e){return [];}
}

function save(key,value){
 try{localStorage.setItem(key,JSON.stringify(value));}
 catch(e){console.warn("브라우저 저장이 제한되었습니다.");}
}

let menus=loadMenus();
let history=loadHistory();
let selectedCategory="전체";
let rotation=0;
let spinning=false;

const canvas=$("wheel");
const ctx=canvas.getContext("2d");
const colors=["#6366f1","#f97316","#06b6d4","#e11d48","#10b981","#8b5cf6","#eab308","#2563eb","#db2777","#14b8a6"];

function getMenus(){
 return selectedCategory==="전체"
  ? Object.values(menus).flat()
  : menus[selectedCategory]||[];
}

function renderCategories(){
 const box=$("categories");
 box.replaceChildren();
 ["전체",...Object.keys(defaultMenus)].forEach(category=>{
  const button=document.createElement("button");
  button.type="button";
  button.className="category-btn";
  button.textContent=category==="전체"?"🎲 전체":category;
  button.classList.toggle("active",selectedCategory===category);
  button.setAttribute("aria-pressed",String(selectedCategory===category));
  button.disabled=spinning;
  button.addEventListener("click",()=>{
   if(spinning)return;
   selectedCategory=category;
   rotation=0;
   $("result").textContent="오늘의 저녁 메뉴는?";
   render();
  });
  box.appendChild(button);
 });
}

function drawWheel(){
 const list=getMenus();
 const count=list.length;
 const center=300;
 const radius=285;
 ctx.clearRect(0,0,600,600);

 if(count===0){
  ctx.beginPath();
  ctx.arc(center,center,radius,0,TAU);
  ctx.fillStyle="#e2e8f0";
  ctx.fill();
  ctx.fillStyle="#475569";
  ctx.font="bold 25px Arial";
  ctx.textAlign="center";
  ctx.textBaseline="middle";
  ctx.fillText("메뉴를 추가해 주세요",center,center);
  return;
 }

 const slice=TAU/count;
 list.forEach((menu,index)=>{
  const start=-Math.PI/2+rotation+index*slice;
  ctx.beginPath();
  ctx.moveTo(center,center);
  ctx.arc(center,center,radius,start,start+slice);
  ctx.closePath();
  ctx.fillStyle=colors[index%colors.length];
  ctx.fill();
  ctx.strokeStyle="#ffffff";
  ctx.lineWidth=count>40?.5:2;
  ctx.stroke();

  const label=count>24?String(index+1):menu;
  ctx.save();
  ctx.translate(center,center);
  ctx.rotate(start+slice/2);
  ctx.textAlign="right";
  ctx.textBaseline="middle";
  ctx.fillStyle="#ffffff";
  const fontSize=count>48?10:count>24?12:count>12?15:21;
  ctx.font=`bold ${fontSize}px Arial`;
  ctx.fillText(label,radius-18,0,radius-75);
  ctx.restore();
 });

 ctx.beginPath();
 ctx.arc(center,center,31,0,TAU);
 ctx.fillStyle="#ffffff";
 ctx.fill();
 ctx.fillStyle="#4f46e5";
 ctx.font="bold 23px Arial";
 ctx.textAlign="center";
 ctx.textBaseline="middle";
 ctx.fillText("GO",center,center);
}

function renderHistory(){
 const box=$("historyList");
 box.replaceChildren();

 if(history.length===0){
  const empty=document.createElement("li");
  empty.className="history-empty";
  empty.textContent="아직 추천 기록이 없습니다.";
  box.appendChild(empty);
 }else{
  history.forEach((menu,index)=>{
   const item=document.createElement("li");
   item.textContent=`${index+1}. 🍽️ ${menu}`;
   box.appendChild(item);
  });
 }
 $("clearHistoryBtn").disabled=spinning||history.length===0;
}

function renderMenuList(){
 const box=$("menuList");
 box.replaceChildren();
 const list=getMenus();

 if(list.length===0){
  const empty=document.createElement("p");
  empty.textContent="등록된 메뉴가 없습니다.";
  box.appendChild(empty);
  return;
 }

 list.forEach(menu=>{
  const item=document.createElement("div");
  item.className="menu-item";
  const name=document.createElement("span");
  name.textContent=menu;
  const button=document.createElement("button");
  button.type="button";
  button.className="delete-btn";
  button.textContent="×";
  button.disabled=spinning;
  button.setAttribute("aria-label",menu+" 삭제");

  button.addEventListener("click",()=>{
   if(spinning)return;
   const categories=selectedCategory==="전체"
    ?Object.keys(menus):[selectedCategory];

   for(const category of categories){
    const index=menus[category].indexOf(menu);
    if(index!==-1){
     menus[category].splice(index,1);
     break;
    }
   }
   save(STORAGE_KEY,menus);
   $("result").textContent="오늘의 저녁 메뉴는?";
   render();
  });

  item.append(name,button);
  box.appendChild(item);
 });
}

function render(){
 renderCategories();
 renderMenuList();
 drawWheel();
 renderHistory();
 $("menuCount").textContent=getMenus().length+"개 메뉴";
 $("spinBtn").disabled=spinning||getMenus().length===0;
 $("menuInput").disabled=spinning;
 document.querySelector(".add-btn").disabled=spinning;
 $("resetBtn").disabled=spinning;
}

function spin(){
 if(spinning)return;
 const list=getMenus();
 const count=list.length;
 if(!count){
  $("result").textContent="먼저 메뉴를 추가해 주세요!";
  return;
 }

 spinning=true;
 render();
 $("spinBtn").textContent="🎡 룰렛 돌아가는 중...";
 $("result").textContent="오늘의 저녁을 고르는 중...";

 const selected=Math.floor(Math.random()*count);
 const slice=TAU/count;
 const startRotation=rotation;
 const targetRotation=-(selected+.5)*slice;
 const extra=((targetRotation-startRotation)%TAU+TAU)%TAU;
 const endRotation=startRotation+TAU*6+extra;
 const duration=4200;
 const startTime=performance.now();

 function animate(now){
  const progress=Math.min((now-startTime)/duration,1);
  const eased=1-Math.pow(1-progress,4);
  rotation=startRotation+(endRotation-startRotation)*eased;
  drawWheel();

  if(progress<1){
   requestAnimationFrame(animate);
  }else{
   rotation%=TAU;
   spinning=false;
   $("spinBtn").textContent="🔄 다시 돌리기";
   $("result").textContent="🎉 오늘의 저녁은 "+list[selected]+"!";

   history.unshift(list[selected]);
   history=history.slice(0,5);
   save(HISTORY_KEY,history);
   render();
  }
 }
 requestAnimationFrame(animate);
}

$("menuForm").addEventListener("submit",event=>{
 event.preventDefault();
 if(spinning)return;
 const name=$("menuInput").value.trim();
 if(!name)return;

 const category=selectedCategory==="전체"?"한식":selectedCategory;
 if(menus[category].includes(name)){
  $("result").textContent="이미 등록된 메뉴입니다.";
  return;
 }
 if(menus[category].length>=100){
  $("result").textContent="카테고리당 최대 100개까지 등록할 수 있습니다.";
  return;
 }

 menus[category].push(name);
 $("menuInput").value="";
 save(STORAGE_KEY,menus);
 $("result").textContent="메뉴가 추가되었습니다!";
 render();
});

$("resetBtn").addEventListener("click",()=>{
 if(spinning)return;
 if(!confirm("추가하거나 삭제한 메뉴를 모두 초기화하시겠습니까?"))return;
 menus=cloneDefaults();
 rotation=0;
 save(STORAGE_KEY,menus);
 $("result").textContent="메뉴가 초기화되었습니다!";
 $("spinBtn").textContent="🎡 룰렛 돌리기!";
 render();
});

$("clearHistoryBtn").addEventListener("click",()=>{
 if(spinning||history.length===0)return;
 if(!confirm("최근 추천 기록을 모두 삭제하시겠습니까?"))return;
 history=[];
 save(HISTORY_KEY,history);
 renderHistory();
});

$("spinBtn").addEventListener("click",spin);
render();
</script>
</body>
</html>
