<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AMON Games</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Segoe UI,Tahoma,sans-serif;
}

body{
    background:linear-gradient(135deg,#0f172a,#1e293b,#020617);
    color:white;
}

header{
    text-align:center;
    padding:30px;
    background:rgba(255,255,255,0.05);
    backdrop-filter:blur(10px);
    box-shadow:0 0 20px rgba(0,0,0,.4);
}

.logo{
    font-size:55px;
    font-weight:bold;
    letter-spacing:5px;
    background:linear-gradient(90deg,#00e5ff,#00ff88);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
}

.subtitle{
    margin-top:10px;
    color:#cbd5e1;
}

.games{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:25px;
    padding:40px;
}

.card{
    background:rgba(255,255,255,0.08);
    border-radius:20px;
    overflow:hidden;
    transition:.4s;
    backdrop-filter:blur(10px);
    box-shadow:0 0 15px rgba(0,0,0,.3);
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 0 25px #00e5ff;
}

.card img{
    width:100%;
    height:180px;
    object-fit:cover;
}

.card-content{
    padding:20px;
}

.card h2{
    margin-bottom:10px;
}

.card p{
    color:#cbd5e1;
    margin-bottom:15px;
}

.play-btn{
    display:inline-block;
    text-decoration:none;
    background:linear-gradient(90deg,#00e5ff,#00ff88);
    color:black;
    font-weight:bold;
    padding:12px 20px;
    border-radius:10px;
}

footer{
    text-align:center;
    padding:25px;
    background:rgba(255,255,255,.05);
    margin-top:20px;
}
</style>

</head>
<body>

<header>
    <div class="logo">AMON</div>
    <p class="subtitle">أفضل منصة ألعاب ويب مجانية</p>
</header>

<section class="games">

<div class="card">
<img src="https://images.unsplash.com/photo-1542751371-adc38448a05e">
<div class="card-content">
<h2>Subway Surfers</h2>
<p>استمتع بالجري والقفز وتجاوز العقبات.</p>
<a class="play-btn" href="https://poki.com" target="_blank">العب الآن</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1511512578047-dfb367046420">
<div class="card-content">
<h2>Minecraft Classic</h2>
<p>ابنِ عالمك الخاص مباشرة من المتصفح.</p>
<a class="play-btn" href="https://classic.minecraft.net" target="_blank">العب الآن</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1493711662062-fa541adb3fc8">
<div class="card-content">
<h2>Stickman Games</h2>
<p>مجموعة ألعاب ستيك مان الممتعة.</p>
<a class="play-btn" href="https://www.crazygames.com" target="_blank">العب الآن</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1511882150382-421056c89033">
<div class="card-content">
<h2>Car Racing</h2>
<p>سباقات سيارات سريعة ومثيرة.</p>
<a class="play-btn" href="https://www.crazygames.com/t/car" target="_blank">العب الآن</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1560253023-3ec5d502959f">
<div class="card-content">
<h2>Football Games</h2>
<p>العب مباريات كرة قدم أونلاين.</p>
<a class="play-btn" href="https://poki.com/en/sports-games" target="_blank">العب الآن</a>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1511882150382-421056c89033">
<div class="card-content">
<h2>Action Games</h2>
<p>مغامرات وأكشن بدون تحميل.</p>
<a class="play-btn" href="https://www.crazygames.com/c/action" target="_blank">العب الآن</a>
</div>
</div>

</section>

<footer>
    © 2026 AMON Games - جميع الحقوق محفوظة
</footer>

</body>
</html><!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AMON Games</title>

<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Tahoma;
}

body{
background:#0f172a;
color:white;
}

nav{
background:#020617;
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 40px;
position:sticky;
top:0;
z-index:999;
}

.logo{
font-size:35px;
font-weight:bold;
color:#00e5ff;
}

nav ul{
display:flex;
gap:25px;
list-style:none;
}

nav a{
color:white;
text-decoration:none;
}

.search{
padding:10px;
width:250px;
border:none;
border-radius:10px;
}

.hero{
height:450px;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
background:linear-gradient(135deg,#00e5ff,#00ff88);
color:black;
text-align:center;
}

.hero h1{
font-size:60px;
margin-bottom:20px;
}

.hero button{
padding:15px 30px;
border:none;
border-radius:10px;
font-size:18px;
cursor:pointer;
}

.section-title{
text-align:center;
font-size:35px;
margin:50px 0;
}

.games{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
padding:20px;
}

.card{
background:#1e293b;
border-radius:15px;
overflow:hidden;
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
box-shadow:0 0 20px #00e5ff;
}

.card img{
width:100%;
height:180px;
object-fit:cover;
}

.card-content{
padding:15px;
}

.card button{
width:100%;
padding:10px;
border:none;
background:#00e5ff;
font-weight:bold;
cursor:pointer;
border-radius:8px;
}

.about,
.contact{
padding:50px;
text-align:center;
}

.contact form{
max-width:500px;
margin:auto;
}

.contact input,
.contact textarea{
width:100%;
padding:12px;
margin:10px 0;
border:none;
border-radius:8px;
}

.contact button{
padding:12px 25px;
background:#00e5ff;
border:none;
border-radius:8px;
cursor:pointer;
}

footer{
background:#020617;
padding:30px;
text-align:center;
margin-top:50px;
}
</style>
</head>

<body>

<nav>
<div class="logo">AMON</div>

<ul>
<li><a href="#">الرئيسية</a></li>
<li><a href="#">الألعاب</a></li>
<li><a href="#">الأكثر لعبًا</a></li>
<li><a href="#">الجديدة</a></li>
<li><a href="#about">من نحن</a></li>
<li><a href="#contact">تواصل معنا</a></li>
</ul>

<input class="search" placeholder="ابحث عن لعبة...">
</nav>

<section class="hero">
<h1>AMON GAMES</h1>
<p>أفضل منصة ألعاب مجانية على الويب</p>
<br>
<button>ابدأ اللعب</button>
</section>

<h2 class="section-title">الألعاب المميزة</h2>

<div class="games">

<div class="card">
<img src="https://picsum.photos/400/200?1">
<div class="card-content">
<h3>Subway Surfers</h3>
<p>لعبة الجري الشهيرة.</p>
<button>العب الآن</button>
</div>
</div>

<div class="card">
<img src="https://picsum.photos/400/200?2">
<div class="card-content">
<h3>Minecraft</h3>
<p>ابن عالمك الخاص.</p>
<button>العب الآن</button>
</div>
</div>

<div class="card">
<img src="https://picsum.photos/400/200?3">
<div class="card-content">
<h3>Geometry Dash</h3>
<p>تحديات سريعة وممتعة.</p>
<button>العب الآن</button>
</div>
</div>

<div class="card">
<img src="https://picsum.photos/400/200?4">
<div class="card-content">
<h3>Football Legends</h3>
<p>مباريات كرة قدم حماسية.</p>
<button>العب الآن</button>
</div>
</div>

<div class="card">
<img src="https://picsum.photos/400/200?5">
<div class="card-content">
<h3>Krunker</h3>
<p>تصويب أونلاين.</p>
<button>العب الآن</button>
</div>
</div>

<div class="card">
<img src="https://picsum.photos/400/200?6">
<div class="card-content">
<h3>Moto X3M</h3>
<p>سباقات دراجات نارية.</p>
<button>العب الآن</button>
</div>
</div>

</div>

<section id="about" class="about">
<h2>من نحن</h2>
<br>
<p>
AMON منصة ألعاب ويب حديثة توفر ألعابًا مجانية
وممتعة لجميع الأعمار.
</p>
</section>

<section id="contact" class="contact">
<h2>تواصل معنا</h2>

<form>
<input type="text" placeholder="الاسم">
<input type="email" placeholder="البريد الإلكتروني">
<textarea rows="5" placeholder="رسالتك"></textarea>
<button>إرسال</button>
</form>
</section>

<footer>
<p>© 2026 AMON Games</p>
<br>
<i class="fab fa-youtube"></i>
<i class="fab fa-discord"></i>
<i class="fab fa-facebook"></i>
<i class="fab fa-instagram"></i>
</footer>

</body>
</html><div class="welcome">
<h2>مرحباً بك في AMON Games</h2>
<p>استمتع بأفضل ألعاب الويب مجاناً.</p>
</div><!-- عداد زوار -->
<div id="visitors">الزوار: 12548</div>

<!-- الساعة -->
<div id="clock"></div>

<script>
setInterval(() => {
const now = new Date();
document.getElementById("clock").innerHTML =
now.toLocaleTimeString();
},1000);
</script><section class="stats">
<div>🎮 500+ لعبة</div>
<div>👥 50K لاعب</div>
<div>🏆 100 بطولة</div>
<div>⭐ 4.9 تقييم</div>
</section><section class="categories">
<button>أكشن</button>
<button>سباقات</button>
<button>رياضة</button>
<button>رعب</button>
<button>ألغاز</button>
<button>أطفال</button>
</section><button onclick="darkMode()">🌙</button>

<script>
function darkMode(){
document.body.classList.toggle("dark");
}
</script><section class="recommended">
<h2>مقترحة لك</h2>
<div class="game">Minecraft</div>
<div class="game">Geometry Dash</div>
<div class="game">Subway Surfers</div>
</section><section class="daily-reward">
<h2>🎁 الجائزة اليومية</h2>
<button>استلام الجائزة</button>
</section><div id="loader">AMON</div>

<script>
window.onload=function(){
document.getElementById("loader").style.display="none";
}
</script><!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>AMON Games</title>
<style>
body{
    background:#111;
    color:white;
    text-align:center;
    font-family:Arial;
}
canvas{
    background:black;
    border:3px solid cyan;
    margin-top:20px;
}
</style>
</head>
<body>

<h1>AMON GAMES</h1>
<h2>لعبة الثعبان</h2>

<canvas id="game" width="400" height="400"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let snake = [{x:200,y:200}];
let food = {x:100,y:100};
let dx = 20;
let dy = 0;

document.addEventListener("keydown", e=>{
if(e.key==="ArrowUp"){dx=0;dy=-20;}
if(e.key==="ArrowDown"){dx=0;dy=20;}
if(e.key==="ArrowLeft"){dx=-20;dy=0;}
if(e.key==="ArrowRight"){dx=20;dy=0;}
});

function draw(){
ctx.clearRect(0,0,400,400);

ctx.fillStyle="red";
ctx.fillRect(food.x,food.y,20,20);

ctx.fillStyle="lime";
snake.forEach(s=>ctx.fillRect(s.x,s.y,20,20));

let head={x:snake[0].x+dx,y:snake[0].y+dy};

snake.unshift(head);

if(head.x===food.x && head.y===food.y){
food={
x:Math.floor(Math.random()*20)*20,
y:Math.floor(Math.random()*20)*20
};
}else{
snake.pop();
}

if(head.x<0||head.y<0||head.x>=400||head.y>=400){
alert("انتهت اللعبة");
location.reload();
}
}

setInterval(draw,100);
</script>

</body>
</html>
