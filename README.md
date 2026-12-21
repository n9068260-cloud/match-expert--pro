# match-expert--pro
Professionol Football Analysis
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>MATCH EXPERT PRO</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101827;color:white;font-family:Arial;padding:18px}
header{text-align:center;padding:15px;color:#37e6a0}
h1{font-size:25px}
.card{background:#1d293b;padding:17px;border-radius:15px;margin:15px 0}
input{width:100%;padding:13px;margin:8px 0;border:0;border-radius:8px;background:#344258;color:white;font-size:16px}
button{width:100%;padding:14px;background:#10b981;color:white;border:0;border-radius:9px;font-weight:bold;font-size:16px}
.result{line-height:2;color:#46e9ae}
small{color:#aab7c8}
</style>
</head>
<body>
<header>
<h1>⚽ MATCH EXPERT PRO</h1>
<p>Professional Football Analysis</p>
</header>
<div class="card">
<h3>Jamoalar statistikasi</h3>
<input id="a" placeholder="1-jamoa nomi">
<input id="b" placeholder="2-jamoa nomi">
<input id="x" type="number" step="0.01" placeholder="1-jamoa xG">
<input id="y" type="number" step="0.01" placeholder="2-jamoa xG">
<button onclick="analyse()">TAHLIL QILISH</button>
</div>
<div class="card">
<h3>📊 Natijalar</h3>
<div id="out" class="result">Ma'lumotlarni kiriting.</div>
</div>
<script>
function analyse(){
let a=document.getElementById('a').value||'1-jamoa';
let b=document.getElementById('b').value||'2-jamoa';
let x=Number(document.getElementById('x').value);
let y=Number(document.getElementById('y').value);
if(!document.getElementById('x').value||!document.getElementById('y').value||x<0||y<0){
alert("Ikkala xG qiymatini kiriting");return;
}
let t=x+y;
let p1=100*(1-Math.exp(-x));
let p2=100*(1-Math.exp(-y));
let both=100*(1-Math.exp(-x))*(1-Math.exp(-y));
let over25=100*(1-Math.exp(-t)*(1+t+t*t/2));
document.getElementById('out').innerHTML=
`<b>${a} — ${b}</b><br>
${a} gol urishi: ${p1.toFixed(1)}%<br>
${b} gol urishi: ${p2.toFixed(1)}%<br>
Ikkala jamoa gol uradi: ${both.toFixed(1)}%<br>
Total 2.5 Over: ${over25.toFixed(1)}%<br>
Total 2.5 Under: ${(100-over25).toFixed(1)}%<br>
Jami xG: ${t.toFixed(2)}<br>
<small>Bu matematik model bahosi, kafolatlangan prognoz emas.</small>`;
}
</script>
</body>
</html>
