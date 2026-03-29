<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Worship Pad Pro Online</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {
  margin:0;
  background:#05070d;
  color:white;
  font-family:Arial;
  text-align:center;
}

h1 {
  margin:10px;
}

.grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:10px;
  padding:10px;
}

button {
  padding:22px;
  font-size:20px;
  border:none;
  border-radius:14px;
  background:#1e90ff;
  color:white;
}

button:active {
  background:#00c853;
}

.top {
  margin:10px;
}

.slider {
  width:80%;
}
</style>
</head>
<body>

<h1>🎹 Worship Pad PRO</h1>

<div class="top">
<button onclick="toggle()">▶️ ON / OFF</button>
<button onclick="mode='major'">MAIOR</button>
<button onclick="mode='minor'">MENOR</button>
</div>

<div class="grid">
<button onclick="play('C')">C</button>
<button onclick="play('C#')">C#</button>
<button onclick="play('D')">D</button>
<button onclick="play('D#')">D#</button>
<button onclick="play('E')">E</button>
<button onclick="play('F')">F</button>
<button onclick="play('F#')">F#</button>
<button onclick="play('G')">G</button>
<button onclick="play('G#')">G#</button>
<button onclick="play('A')">A</button>
<button onclick="play('A#')">A#</button>
<button onclick="play('B')">B</button>
</div>

<br>

<label>Sub Grave</label><br>
<input type="range" id="sub" min="0" max="1" step="0.01" value="0.7" class="slider">

<br>

<label>Filtro</label><br>
<input type="range" id="filter" min="100" max="1000" value="300" class="slider">

<script>
let ctx = new (window.AudioContext||window.webkitAudioContext)();
let oscList=[];
let gain, playing=false, mode="major";

const notes={
"C":261.63,"C#":277.18,"D":293.66,"D#":311.13,
"E":329.63,"F":349.23,"F#":369.99,
"G":392,"G#":415.3,"A":440,"A#":466.16,"B":493.88
};

function toggle(){
 if(!playing){
  gain=ctx.createGain();
  gain.gain.setValueAtTime(0,ctx.currentTime);
  gain.connect(ctx.destination);
  gain.gain.linearRampToValueAtTime(0.4,ctx.currentTime+2);
  playing=true;
 }else{
  gain.gain.linearRampToValueAtTime(0,ctx.currentTime+2);
  setTimeout(stopAll,2000);
  playing=false;
 }
}

function chord(f){
 return mode==="major"
 ? [f,f*1.25,f*1.5]
 : [f,f*1.2,f*1.5];
}

function play(n){
 if(!playing)return;

 stopAll();

 let freqs=chord(notes[n]);

 freqs.forEach(f=>{
  let o=ctx.createOscillator();
  let filter=ctx.createBiquadFilter();

  o.type="sawtooth";
  o.frequency.value=f;

  filter.type="lowpass";
  filter.frequency.value=document.getElementById("filter").value;

  o.connect(filter);
  filter.connect(gain);

  o.start();
  oscList.push(o);
 });

 let sub=ctx.createOscillator();
 let subGain=ctx.createGain();

 sub.type="sine";
 sub.frequency.value=notes[n]/2;
 subGain.gain.value=document.getElementById("sub").value;

 sub.connect(subGain);
 subGain.connect(gain);

 sub.start();
 oscList.push(sub);
}

function stopAll(){
 oscList.forEach(o=>o.stop());
 oscList=[];
}
</script>

</body>
</html>
