<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Захар Босс — мини-игры</title>
<style>
:root{--bg:#f4f1ff;--card:#fff;--tx:#1d1b2e;--mu:#6b6785;--ac:#6d4aff;--ac2:#ff4a8d;--bd:#e3dfff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14121f;--card:#1f1c30;--tx:#f1eeff;--mu:#9a95b8;--bd:#2f2b47;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#14121f;--card:#1f1c30;--tx:#f1eeff;--mu:#9a95b8;--bd:#2f2b47;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.4}
.wrap{max-width:760px;margin:0 auto;padding:16px}
header{display:flex;justify-content:space-between;align-items:center;gap:8px}
.logo{font-size:22px;font-weight:800;background:linear-gradient(90deg,var(--ac),var(--ac2));-webkit-background-clip:text;background-clip:text;color:transparent}
.me{display:flex;align-items:center;gap:8px;background:var(--card);border:1px solid var(--bd);border-radius:99px;padding:6px 12px;font-size:14px}
.hero{margin:16px 0;padding:20px;border-radius:20px;background:linear-gradient(135deg,var(--ac),var(--ac2));color:#fff}
.hero h1{margin:0 0 6px;font-size:24px}.hero p{margin:0 0 14px;opacity:.9}
button{font:inherit;cursor:pointer;border:0;border-radius:12px;padding:10px 14px;background:var(--ac);color:#fff;font-weight:600}
button.ghost{background:transparent;color:var(--tx);border:1px solid var(--bd)}
button.white{background:#fff;color:#4a2fd0}
button:disabled{opacity:.4;cursor:default}
h2{font-size:18px;margin:24px 0 10px}
.panel{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:12px}
.row{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:8px 4px;border-bottom:1px solid var(--bd)}
.row:last-child{border:0}
.row small{color:var(--mu)}
.dot{display:inline-block;width:9px;height:9px;border-radius:50%;background:#2ecc71;margin-right:6px}.dot.off{background:#aaa}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
@media(min-width:560px){.grid{grid-template-columns:repeat(3,1fr)}}
.game{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:16px;text-align:center;cursor:pointer;color:var(--tx)}
.game .em{font-size:38px}.game b{display:block;margin-top:6px}.game small{color:var(--mu)}
.game.soon{opacity:.6}
.add{display:flex;gap:8px;margin-top:8px}
input{flex:1;font:inherit;padding:10px;border-radius:12px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);min-width:0}
.ov{position:fixed;inset:0;background:rgba(10,8,25,.6);display:none;align-items:flex-end;justify-content:center;z-index:20}
.ov.on{display:flex}
.sheet{background:var(--bg);width:100%;max-width:560px;max-height:88%;overflow:auto;border-radius:20px 20px 0 0;padding:16px 16px calc(16px + env(safe-area-inset-bottom,0px))}
.sheet h3{margin:0 0 12px}
.mode{display:block;width:100%;text-align:left;margin-bottom:8px;background:var(--card);color:var(--tx);border:1px solid var(--bd)}
.tabs{display:flex;gap:6px;margin-bottom:10px}.tabs button{flex:1}
.tabs .sel{background:var(--ac);color:#fff}
#game{position:fixed;inset:0;background:var(--bg);z-index:30;display:none;padding:calc(12px + env(safe-area-inset-top,0px)) 16px 16px;overflow:auto}
#game.on{display:block}
.gtop{display:flex;justify-content:space-between;align-items:center;max-width:420px;margin:0 auto 12px}
#stage{max-width:420px;margin:0 auto;text-align:center}
.board{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:12px auto}
.cell{aspect-ratio:1;font-size:48px;background:var(--card);color:var(--tx);border:1px solid var(--bd);border-radius:14px;padding:0}
.cell.x{color:var(--ac)}.cell.o{color:var(--ac2)}
canvas{width:100%;max-width:340px;border-radius:14px;background:var(--card);border:1px solid var(--bd);touch-action:none}
.pad{display:grid;grid-template-columns:repeat(3,64px);gap:6px;justify-content:center;margin-top:10px}
.pad button{height:54px;font-size:22px}
.status{font-weight:700;min-height:24px}
</style>
</head>
<body>
<div class="wrap">
  <header><div class="logo">Захар Босс</div><div class="me">🙂 <span id="nick"></span> <button class="ghost" id="rename" style="padding:2px 8px">✎</button></div></header>

  <section class="hero">
    <h1>Лобби</h1>
    <p>Играй с ботом, с друзьями или заходи в публичные комнаты.</p>
    <button class="white" onclick="document.getElementById('games').scrollIntoView({behavior:'smooth'})">Выбрать игру ↓</button>
  </section>

  <h2>Друзья</h2>
  <div class="panel"><div id="friends"></div>
    <div class="add"><input id="fin" placeholder="Ник друга" maxlength="16"><button onclick="addFriend()">Добавить</button></div>
  </div>

  <h2>Публичные лобби</h2>
  <div class="panel"><div id="lobbies"></div>
    <div class="add"><input id="lname" placeholder="Название своего лобби" maxlength="24"><button onclick="createLobby()">Создать</button></div>
  </div>

  <h2 id="games">Мини-игры</h2>
  <div class="grid" id="grid"></div>
  <p style="color:var(--mu);font-size:13px;margin-top:20px">Демо-версия: друзья и лобби пока имитируются в браузере. Для настоящего онлайна нужен сервер (WebSocket).</p>
</div>

<div class="ov" id="ov"><div class="sheet" id="sheet"></div></div>
<div id="game"><div class="gtop"><b id="gtitle"></b><button class="ghost" onclick="closeGame()">← Выйти</button></div><div id="stage"></div></div>

<script>
var GAMES=[
 {id:'ttt',n:'Крестики-нолики',e:'❌',ok:{bot:1,online:1,solo:0}},
 {id:'snake',n:'Змейка',e:'🐍',ok:{bot:0,online:0,solo:1}},
 {id:'checkers',n:'Шашки',e:'⚫',ok:{}}
];
var S={nick:'Игрок'+Math.floor(Math.random()*900+100),friends:['Макс','Лина'],lobbies:[]};
try{var raw=localStorage.getItem('zb');if(raw)S=Object.assign(S,JSON.parse(raw))}catch(e){}
if(!S.lobbies.length)S.lobbies=[{n:'Быстрая партия',g:'ttt',h:'Тима',p:1},{n:'Для новичков',g:'ttt',h:'Соня',p:1},{n:'Змейка-рекорд',g:'snake',h:'Рома',p:1}];
function save(){try{localStorage.setItem('zb',JSON.stringify(S))}catch(e){}}
function $(i){return document.getElementById(i)}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function gname(id){return GAMES.filter(function(g){return g.id==id})[0].n}

function render(){
 $('nick').textContent=S.nick;
 $('friends').innerHTML=S.friends.map(function(f,i){return '<div class="row"><span><span class="dot'+(i%3==2?' off':'')+'"></span>'+esc(f)+'</span><button class="ghost" onclick="rmFriend('+i+')">Убрать</button></div>'}).join('')||'<small>Пока никого. Добавь друга по нику.</small>';
 $('lobbies').innerHTML=S.lobbies.map(function(l,i){return '<div class="row"><span><b>'+esc(l.n)+'</b><br><small>'+gname(l.g)+' · хост '+esc(l.h)+' · '+l.p+'/2</small></span><button onclick="joinLobby('+i+')">Войти</button></div>'}).join('');
 $('grid').innerHTML=GAMES.map(function(g){var soon=!Object.keys(g.ok).length;return '<button class="game'+(soon?' soon':'')+'" onclick="openGame(\''+g.id+'\')"><div class="em">'+g.e+'</div><b>'+g.n+'</b><small>'+(soon?'скоро':'играть')+'</small></button>'}).join('');
}
function addFriend(){var v=$('fin').value.trim();if(!v)return;S.friends.push(v);$('fin').value='';save();render()}
function rmFriend(i){S.friends.splice(i,1);save();render()}
$('rename').onclick=function(){sheet('<h3>Твой ник</h3><div class="add"><input id="nn" maxlength="16" value="'+esc(S.nick)+'"><button onclick="var v=$(\'nn\').value.trim();if(v){S.nick=v;save();render()}closeSheet()">Ок</button></div>')};
function createLobby(){var v=$('lname').value.trim();if(!v)return;S.lobbies.unshift({n:v,g:'ttt',h:S.nick,p:1});$('lname').value='';save();render()}
function joinLobby(i){var l=S.lobbies[i];startGame(l.g,'online',l.h)}

function sheet(html){$('sheet').innerHTML=html;$('ov').classList.add('on')}
function closeSheet(){$('ov').classList.remove('on')}
$('ov').onclick=function(e){if(e.target==this)closeSheet()};

function openGame(id){
 var g=GAMES.filter(function(x){return x.id==id})[0];
 if(!Object.keys(g.ok).length){sheet('<h3>'+g.n+'</h3><p>Эта игра появится в следующей версии.</p><button onclick="closeSheet()">Ок</button>');return}
 var m=[['bot','🤖 С ботом'],['online','🌐 Онлайн'],['solo','🎯 Одиночная']];
 sheet('<h3>'+g.e+' '+g.n+'</h3>'+m.map(function(x){return '<button class="mode" '+(g.ok[x[0]]?'':'disabled')+' onclick="pickMode(\''+id+'\',\''+x[0]+'\')">'+x[1]+(g.ok[x[0]]?'':' — недоступно')+'</button>'}).join(''));
}
function pickMode(id,m){
 if(m!='online'){closeSheet();startGame(id,m);return}
 online(id,'friends');
}
function online(id,tab){
 var h='<h3>Онлайн: '+gname(id)+'</h3><div class="tabs"><button class="'+(tab=='friends'?'sel':'ghost')+'" onclick="online(\''+id+'\',\'friends\')">Друзья</button><button class="'+(tab=='pub'?'sel':'ghost')+'" onclick="online(\''+id+'\',\'pub\')">Публичные</button></div>';
 if(tab=='friends')h+=S.friends.map(function(f){return '<div class="row"><span>'+esc(f)+'</span><button onclick="closeSheet();startGame(\''+id+'\',\'online\',\''+esc(f)+'\')">Пригласить</button></div>'}).join('')||'<small>Добавь друзей в лобби.</small>';
 else h+=S.lobbies.map(function(l,i){return l.g!=id?'':'<div class="row"><span>'+esc(l.n)+'<br><small>хост '+esc(l.h)+'</small></span><button onclick="closeSheet();joinLobby('+i+')">Войти</button></div>'}).join('')+'<div class="row"><span>Создать своё лобби</span><button onclick="closeSheet();S.lobbies.unshift({n:\'Лобби '+esc(S.nick)+'\',g:\''+id+'\',h:\''+esc(S.nick)+'\',p:1});save();render()">Создать</button></di
