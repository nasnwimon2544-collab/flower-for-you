<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>สำหรับเธอ 🌸</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#000;overflow:hidden;font-family:sans-serif;color:#fff}
canvas{display:block;position:fixed;top:0;left:0}
#cover{position:fixed;inset:0;background:radial-gradient(circle,#2a1a3a,#05030d);
  display:flex;flex-direction:column;justify-content:center;align-items:center;
  z-index:100;cursor:pointer;transition:opacity 1s}
#cover.hide{opacity:0;pointer-events:none}
#cover h1{font-size:2rem;color:#ffb3d9;text-align:center;margin-bottom:20px}
#cover p{font-size:1.1rem;opacity:.7;animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:.4}50%{opacity:1}}
#yt{position:fixed;bottom:10px;left:10px;z-index:50;border-radius:10px;overflow:hidden;
  box-shadow:0 0 20px rgba(0,0,0,.8);display:none}
</style>
</head>
<body>
<div id="cover">
  <h1>💌<br>สำหรับเธอคนเดียว 🌸</h1>
  <p>แตะเพื่อเปิด</p>
</div>
<canvas id="c"></canvas>
<div id="yt"></div>

<script>
const cv=document.getElementById('c'),g=cv.getContext('2d');
let W,H,pts=[],fc=0,stars=[];
const PAL={red:['#c8102e','#ff6b6b'],pink:['#d63384','#ffb3d9'],purple:['#7b2cbf','#e0aaff'],
  yellow:['#d9a400','#ffe89b'],white:['#c9b8a3','#fff8ee'],orange:['#e05a00','#ffb380'],
  magenta:['#a4133c','#ff8fab'],leaf:['#1b5e20','#7cc47f'],stem:['#2e7d32','#9ccc65']};
const hex=c=>[parseInt(c.slice(1,3),16),parseInt(c.slice(3,5),16),parseInt(c.slice(5,7),16)];
const mix=(a,b,t)=>`rgb(${a.map((v,i)=>Math.round(v+(b[i]-v)*t)).join(',')})`;
const ease=t=>1-Math.pow(1-Math.min(1,Math.max(0,t)),3);

function petal(cx,cy,ang,len,wid,bend,n,cols,sp){
  const ca=Math.cos(ang),sa=Math.sin(ang);
  for(let i=0;i<n;i++){
    const t=Math.random();
    const hw=wid*Math.sin(Math.PI*Math.pow(t,.72))*(1-.22*t);
    const u=(Math.random()*2-1)*hw;
    const x=u+bend*t*t*len,y=-t*len;
    const px=cx+x*ca-y*sa,py=cy+x*sa+y*ca;
    let c=mix(hex(cols[0]),hex(cols[1]),Math.min
