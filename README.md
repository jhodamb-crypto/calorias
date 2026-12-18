 <!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#2f9e6e">
<title>Control de calorías</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,Arial,sans-serif;background:#f3f7f5;color:#1f2d27}
header{background:#2f9e6e;color:#fff;padding:18px;text-align:center}
header h1{margin:0;font-size:20px}
main{max-width:640px;margin:0 auto;padding:14px}
.card{background:#fff;border-radius:14px;padding:14px;margin-bottom:14px;box-shadow:0 1px 4px rgba(0,0,0,.08)}
.card h2{margin:0 0 10px;font-size:16px}
label{font-size:13px;color:#555}
input,select,button{width:100%;padding:10px;margin:4px 0 8px;border:1px solid #cfd8d3;border-radius:8px;font-size:15px}
button{background:#2f9e6e;color:#fff;border:none;font-weight:600;cursor:pointer}
button.del{background:#e5484d;width:auto;padding:4px 10px;margin:0;font-size:13px}
.bar{height:16px;background:#e1e9e5;border-radius:8px;overflow:hidden;margin:8px 0}
.bar div{height:100%;background:#2f9e6e;width:0;transition:width .3s}
.bar div.over{background:#e5484d}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:8px;font-size:14px}
.stats b{display:block;font-size:18px}
.row{display:flex;justify-content:space-between;align-items:center;padding:6px 0;border-bottom:1px solid #eef2ef;font-size:14px}
.day{font-weight:700;margin-top:10px;color:#2f9e6e}
</style>
</head>
<body>
<header><h1>Control de calorías semanal</h1></header>
<main>
<div class="card">
<h2>Meta de la semana</h2>
<label>Calorías netas permitidas por semana</label>
<input id="meta" type="number" value="14000">
<div class="bar"><div id="prog"></div></div>
<div class="stats">
<span>Comidas<b id="tc">0</b></span>
<span>Ejercicio<b id="te">0</b></span>
<span>Balance neto<b id="tn">0</b></span>
<span>Te quedan<b id="tr">0</b></span>
</div>
</div>

<div class="card">
<h2>Agregar comida</h2>
<select id="cd"></select>
<select id="ct"><option>Desayuno</option><option>Almuerzo</option><option>Cena</option><option>Snack</option></select>
<input id="cn" placeholder="Qué comiste">
<input id="cc" type="number" placeholder="Calorías">
<button onclick="addC()">Agregar comida</button>
</div>

<div class="card">
<h2>Agregar ejercicio</h2>
<select id="ed"></select>
<input id="en" placeholder="Ejercicio">
<input id="em" type="number" placeholder="Minutos">
<input id="ec" type="number" placeholder="Calorías quemadas">
<button onclick="addE()">Agregar ejercicio</button>
</div>

<div class="card"><h2>Registro de la semana</h2><div id="lista"></div></div>
<button onclick="if(confirm('¿Borrar toda la semana?')){D={c:[],e:[]};save()}" style="background:#888">Empezar semana nueva</button>
</main>
<script>
const dias=['Lunes','Martes','Miércoles','Jueves','Viernes','Sábado','Domingo'];
let D=JSON.parse(localStorage.getItem('cal')||'{"c":[],"e":[]}');
let M=localStorage.getItem('meta');if(M)meta.value=M;
['cd','ed'].forEach(id=>{document.getElementById(id).innerHTML=dias.map((d,i)=>'<option value="'+i+'">'+d+'</option>').join('')});
const hoy=(new Date().getDay()+6)%7;cd.value=hoy;ed.value=hoy;
meta.oninput=()=>{localStorage.setItem('meta',meta.value);render()};
function save(){localStorage.setItem('cal',JSON.stringify(D));render()}
function addC(){if(!cn.value||!cc.value)return;D.c.push({d:+cd.value,t:ct.value,n:cn.value,k:+cc.value});cn.value='';cc.value='';save()}
function addE(){if(!en.value||!ec.value)return;D.e.push({d:+ed.value,n:en.value,m:+em.value||0,k:+ec.value});en.value='';em.value='';ec.value='';save()}
function delC(i){D.c.splice(i,1);save()}
function delE(i){D.e.splice(i,1);save()}
function render(){
const tc_=D.c.reduce((a,x)=>a+x.k,0),te_=D.e.reduce((a,x)=>a+x.k,0),net=tc_-te_,m=+meta.value||0;
tc.textContent=tc_;te.textContent=te_;tn.textContent=net;tr.textContent=m-net;
const p=m?Math.min(100,Math.max(0,net/m*100)):0;prog.style.width=p+'%';prog.className=net>m?'over':'';
let h='';
dias.forEach((d,i)=>{
const cs=D.c.map((x,j)=>({...x,j})).filter(x=>x.d===i),es=D.e.map((x,j)=>({...x,j})).filter(x=>x.d===i);
if(!cs.length&&!es.length)return;
const dc=cs.reduce((a,x)=>a+x.k,0),de=es.reduce((a,x)=>a+x.k,0);
h+='<div class="day">'+d+' · comió '+dc+' · quemó '+de+' · neto '+(dc-de)+'</div>';
cs.forEach(x=>h+='<div class="row"><span>'+x.t+': '+x.n+' ('+x.k+')</span><button class="del" onclick="delC('+x.j+')">x</button></div>');
es.forEach(x=>h+='<div class="row"><span>Ejercicio: '+x.n+(x.m?' '+x.m+' min':'')+' (-'+x.k+')</span><button class="del" onclick="delE('+x.j+')">x</button></div>');
});
lista.innerHTML=h||'<small>Aún no hay registros.</small>';
}
render();
</script>
</body>
</html>

