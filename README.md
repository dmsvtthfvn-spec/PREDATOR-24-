<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>PREDATORS 24 ULTIMATE CARD</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<script src="https://html2canvas.hertzen.com/dist/html2canvas.min.js"></script>

<style>
body{
margin:0;
font-family:Arial;
background: radial-gradient(circle at top,#02030a,#000);
color:white;
overflow-x:hidden;
}

/* FLOATING PARTICLES */
.particle{
position:absolute;
width:4px;
height:4px;
background:#00e5ff;
border-radius:50%;
opacity:0.5;
animation:floatUp 6s linear infinite;
}

@keyframes floatUp{
0%{transform:translateY(100vh);opacity:0;}
50%{opacity:1;}
100%{transform:translateY(-10vh);opacity:0;}
}

/* TITLE */
h1{
text-align:center;
margin-top:20px;
text-shadow:0 0 25px #00e5ff,0 0 50px #ff00cc;
}

/* FORM */
.container{
display:flex;
justify-content:center;
margin-top:20px;
}

.box{
background:rgba(255,255,255,0.06);
padding:20px;
border-radius:16px;
backdrop-filter:blur(14px);
box-shadow:0 0 40px rgba(0,229,255,0.3);
}

input,select{
display:block;
width:260px;
margin:10px 0;
padding:10px;
border:none;
border-radius:8px;
outline:none;
}

/* BUTTON */
button{
width:100%;
padding:10px;
background:linear-gradient(90deg,#00e5ff,#ff00cc,#00ff99);
border:none;
border-radius:10px;
cursor:pointer;
font-weight:bold;
background-size:300% 300%;
animation:btnMove 4s infinite linear;
}

@keyframes btnMove{
0%{background-position:0%;}
100%{background-position:300%;}
}

/* CARD WRAPPER */
.card-wrapper{
display:flex;
justify-content:center;
margin-top:50px;
perspective:1600px;
}

/* CARD */
.card{
width:440px;
height:280px;
border-radius:22px;
position:relative;
overflow:hidden;
transform-style:preserve-3d;
transition:0.15s ease;

/* neon glow */
box-shadow:0 0 30px #00e5ff,0 0 80px rgba(255,0,204,0.3);
}

/* animated gradient border */
.card::before{
content:"";
position:absolute;
inset:-3px;
background:linear-gradient(120deg,#00e5ff,#ff00cc,#00ff99,#ffd700,#00e5ff);
background-size:400% 400%;
animation:move 6s linear infinite;
z-index:-1;
border-radius:25px;
}

@keyframes move{
0%{background-position:0% 50%;}
50%{background-position:100% 50%;}
100%{background-position:0% 50%;}
}

/* holographic shine */
.card::after{
content:"";
position:absolute;
top:-60%;
left:-60%;
width:60%;
height:200%;
background:linear-gradient(120deg,transparent,rgba(255,255,255,0.4),transparent);
transform:rotate(25deg);
animation:shine 3s infinite;
}

@keyframes shine{
0%{left:-80%;}
100%{left:140%;}
}

/* FLOAT ANIMATION */
.card{
animation:float 4s ease-in-out infinite;
}

@keyframes float{
0%,100%{transform:translateY(0);}
50%{transform:translateY(-10px);}
}

/* TITLE */
.title{
position:absolute;
top:10px;
left:50%;
transform:translateX(-50%);
font-size:18px;
letter-spacing:4px;
color:#00e5ff;
text-shadow:0 0 20px #00e5ff;
}

/* NAME */
.name{
position:absolute;
top:45px;
left:20px;
font-size:22px;
font-weight:bold;
text-shadow:0 0 15px #ff00cc;
}

/* PHOTO */
.photo{
position:absolute;
top:85px;
left:20px;
width:110px;
height:110px;
border-radius:16px;
object-fit:cover;
border:2px solid #00e5ff;
box-shadow:0 0 25px #00e5ff;
}

/* LOGO */
.logo{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
width:160px;
opacity:0.12;
}

/* DETAILS */
.details{
position:absolute;
top:85px;
right:15px;
width:210px;
padding:12px;
background:rgba(0,0,0,0.35);
border:1px solid rgba(0,255,255,0.3);
border-radius:14px;
font-size:12px;
line-height:1.8;
text-transform:uppercase;
}

/* FOOTER */
.bottom{
position:absolute;
bottom:10px;
left:15px;
font-size:11px;
color:#00ffcc;
}

/* DOWNLOAD */
.download-btn{
display:block;
margin:20px auto;
padding:10px 20px;
background:gold;
border:none;
border-radius:10px;
font-weight:bold;
cursor:pointer;
}

/* glow pulse */
.card-wrapper:hover .card{
box-shadow:0 0 50px #00e5ff,0 0 120px #ff00cc;
}

</style>
</head>

<body>

<h1>🏆 PREDATOR 24 ULTIMATE CARD</h1>

<div class="container">
<div class="box">

<input type="text" id="name" placeholder="Player Name">
<input type="date" id="dob">
<input type="text" id="phone" placeholder="Phone">
<input type="text" id="address" placeholder="Address">

<select id="blood">
<option>A+</option><option>A-</option>
<option>B+</option><option>B-</option>
<option>O+</option><option>O-</option>
<option>AB+</option><option>AB-</option>
</select>

<label>Player Photo</label>
<input type="file" id="img">

<label>Team Logo</label>
<input type="file" id="logo">

<button onclick="generate()">Generate Card</button>

</div>
</div>

<div class="card-wrapper" id="cardWrapper"></div>

<button class="download-btn" onclick="downloadCard()">Download Card</button>

<script>

/* PARTICLES */
for(let i=0;i<25;i++){
let p=document.createElement("div");
p.className="particle";
p.style.left=Math.random()*100+"vw";
p.style.animationDuration=(3+Math.random()*5)+"s";
document.body.appendChild(p);
}

/* MOUSE 3D */
document.addEventListener("mousemove",(e)=>{
let card=document.querySelector(".card");
if(!card) return;

let x=(window.innerWidth/2 - e.pageX)/30;
let y=(window.innerHeight/2 - e.pageY)/30;

card.style.transform=`rotateY(${x}deg) rotateX(${y}deg)`;
});

/* GENERATE */
function generate(){

let name=document.getElementById("name").value;
let dob=document.getElementById("dob").value;
let phone=document.getElementById("phone").value;
let address=document.getElementById("address").value;
let blood=document.getElementById("blood").value;

let imgFile=document.getElementById("img").files[0];
let logoFile=document.getElementById("logo").files[0];

if(!name||!dob){
alert("Name & DOB required!");
return;
}

let imgPromise=new Promise(r=>{
if(imgFile){
let fr=new FileReader();
fr.onload=e=>r(e.target.result);
fr.readAsDataURL(imgFile);
}else r("https://via.placeholder.com/110");
});

let logoPromise=new Promise(r=>{
if(logoFile){
let fr=new FileReader();
fr.onload=e=>r(e.target.result);
fr.readAsDataURL(logoFile);
}else r("https://via.placeholder.com/150");
});

Promise.all([imgPromise,logoPromise]).then(([img,logo])=>{

document.getElementById("cardWrapper").innerHTML=`

<div class="card" id="card">

<div class="title">PREDATORS 24</div>
<div class="name">${name.toUpperCase()}</div>

<img class="logo" src="${logo}">
<img class="photo" src="${img}">

<div class="details">
DOB: ${dob}<br>
PHONE: ${phone}<br>
ADDRESS: ${address}<br>
BLOOD: ${blood}
</div>

<div class="bottom">KEEP FIGHTING UNTIL YOU WIN</div>

</div>

`;

});
}

/* DOWNLOAD */
function downloadCard(){
let card=document.getElementById("card");
if(!card){
alert("Generate card first!");
return;
}

html2canvas(card).then(canvas=>{
let a=document.createElement("a");
a.download="predator24-neon-card.png";
a.href=canvas.toDataURL("image/png");
a.click();
});
}

</script>

</body>
</html>
