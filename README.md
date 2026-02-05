<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy 18 🎂</title>

<style>
body{
  margin:0;
  font-family:'Poppins',sans-serif;
  background:linear-gradient(135deg,#ff758c,#ff7eb3);
  text-align:center;
  color:#fff;
  overflow-x:hidden;
}

h1{margin-top:20px;font-size:36px;}
h2{font-weight:400;}

#balloons{
  margin-top:30px;
}

.balloon{
  width:70px;
  height:90px;
  background:radial-gradient(circle at 30% 30%,#fff,#ff4d6d);
  border-radius:50%;
  display:inline-block;
  margin:10px;
  animation:float 4s ease-in-out infinite;
  cursor:pointer;
}

.balloon::after{
  content:"";
  width:2px;
  height:40px;
  background:#555;
  display:block;
  margin:auto;
}

@keyframes float{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-20px)}
}

.pop{
  animation:pop 0.3s forwards;
}
@keyframes pop{
  to{transform:scale(0);opacity:0}
}

#wishBox{
  font-size:20px;
  margin-top:20px;
  min-height:40px;
}

.hidden{display:none;}

#cake{
  margin-top:30px;
}

.candle{
  width:10px;
  height:30px;
  background:white;
  display:inline-block;
  margin:3px;
  position:relative;
}
.flame{
  width:10px;
  height:10px;
  background:orange;
  border-radius:50%;
  position:absolute;
  top:-10px;
  animation:flicker 0.5s infinite;
}

@keyframes flicker{
  0%,100%{opacity:1}
  50%{opacity:0.6}
}

button{
  padding:12px 25px;
  border:none;
  border-radius:20px;
  background:#fff;
  color:#ff4d6d;
  font-size:16px;
  cursor:pointer;
}

#photos img{
  width:85%;
  max-width:260px;
  margin:15px;
  border-radius:15px;
  animation:fade 1s;
}

@keyframes fade{
  from{opacity:0}
  to{opacity:1}
}

.grid{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:10px;
  padding:20px;
}
</style>
</head>

<body>

<audio autoplay loop>
 <source src="music.mp3" type="audio/mpeg">
</audio>

<h1>🎉 14 / 02 🎉</h1>
<h2>18 Years of You 🤍</h2>

<div id="balloons"></div>
<div id="wishBox"></div>

<div id="cake" class="hidden">
  <h2>🎂 Make a Wish 🎂</h2>
  <div id="candles"></div><br><br>
  <button onclick="blow()">FUUU 💨</button>
</div>

<div id="photos" class="hidden"></div>

<h2 id="finalWish" class="hidden">
Tor birthday shudhu celebration na,  
eta amar kache ekta special din 🤍  

<br><br>
Exam ta মন দিয়ে দে,  
Tui পারবি — আমি জানি 💪✨
</h2>

<script>
let wishes=[
"Aj theke tor life er new chapter ❤️",
"Tor হাসিটা priceless 😌",
"Life e সব স্বপ্ন পূরণ হোক ✨",
"Ami সবসময় tor পাশে 🤍",
"Never stop believing 💪",
"Tui strong 🫂",
"Friendship forever 🤝",
"Tui inspired করিস 🥹",
"Best memories আসবে 📸",
"Success তোকে খুঁজছে 🚀",
"Stress নিস না 😄",
"নিজেকে বিশ্বাস কর 🌟",
"Ajker দিনটা tor 🎉",
"Smile always 😊",
"Positive থাক 💫",
"Tor journey সুন্দর হবে 🌈",
"Always proud of you 🫶",
"Happy 18 🎂"
];

let count=0;

for(let i=0;i<18;i++){
 let b=document.createElement("div");
 b.className="balloon";
 b.onclick=function(){
  b.classList.add("pop");
  document.getElementById("wishBox").innerText=wishes[count];
  count++;
  if(count===18){
    setTimeout(showCake,1000);
  }
 }
 document.getElementById("balloons").appendChild(b);
}

function showCake(){
 document.getElementById("cake").classList.remove("hidden");
 for(let i=0;i<18;i++){
  let c=document.createElement("div");
  c.className="candle";
  let f=document.createElement("div");
  f.className="flame";
  c.appendChild(f);
  document.getElementById("candles").appendChild(c);
 }
}

function blow(){
 document.querySelectorAll(".flame").forEach(f=>f.style.display="none");
 setTimeout(showPhotos,1000);
}

let p=1;
function showPhotos(){
 document.getElementById("photos").classList.remove("hidden");
 let interval=setInterval(()=>{
  if(p<=6){
    let img=document.createElement("img");
    img.src="photo"+p+".jpg";
    document.getElementById("photos").appendChild(img);
    p++;
  }else{
    clearInterval(interval);
    showGrid();
  }
 },1200);
}

function showGrid(){
 document.getElementById("photos").innerHTML="";
 document.getElementById("photos").className="grid";
 for(let i=1;i<=6;i++){
  let img=document.createElement("img");
  img.src="photo"+i+".jpg";
  document.getElementById("photos").appendChild(img);
 }
 document.getElementById("finalWish").classList.remove("hidden");
}
</script>

</body>
</html>
