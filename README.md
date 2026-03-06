<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<title>Babu wa Powers Enterprises</title>

<style>

/* GLOBAL */

body{
margin:0;
font-family:Arial, Helvetica, sans-serif;
background:black;
color:white;
overflow-x:hidden;
}

/* STORM BACKGROUND */

body::before{
content:"";
position:fixed;
width:100%;
height:100%;
background:linear-gradient(120deg,#000,#140000,#000);
animation:storm 6s infinite;
z-index:-1;
}

@keyframes storm{
0%{filter:brightness(1)}
50%{filter:brightness(1.6)}
100%{filter:brightness(1)}
}

/* HEADER */

header{
text-align:center;
padding:40px;
border-bottom:3px solid crimson;
}

header h1{
font-size:48px;
color:crimson;
text-shadow:0 0 10px red;
}

header p{
color:gold;
}

/* DASHBOARD */

.dashboard{
padding:50px;
background:#050505;
border-bottom:2px solid crimson;
}

.dash-title{
text-align:center;
color:crimson;
font-size:32px;
margin-bottom:40px;
letter-spacing:2px;
text-shadow:0 0 10px red;
}

.dash-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:25px;
}

.dash-card{
background:linear-gradient(145deg,#0a0a0a,#000);
border:1px solid crimson;
padding:25px;
border-radius:12px;
text-align:center;
box-shadow:0 0 15px rgba(255,0,0,0.4);
transition:0.3s;
position:relative;
overflow:hidden;
}

.dash-card:hover{
transform:translateY(-6px);
box-shadow:0 0 25px crimson;
}

.dash-card::before{
content:"";
position:absolute;
top:-50%;
left:-50%;
width:200%;
height:200%;
background:radial-gradient(circle, rgba(255,0,0,0.15), transparent);
animation:ghost 6s linear infinite;
}

@keyframes ghost{
0%{transform:rotate(0deg)}
100%{transform:rotate(360deg)}
}

.dash-card h3{
color:gold;
}

.dash-card p{
font-size:28px;
color:lime;
font-weight:bold;
margin:10px 0;
}

.dash-card span{
font-size:12px;
color:#aaa;
}

/* MARKETPLACE */

.market{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
padding:40px;
}

.card{
background:#0b0b0b;
border:2px solid crimson;
padding:20px;
border-radius:10px;
box-shadow:0 0 10px crimson;
transition:0.3s;
}

.card:hover{
transform:scale(1.05);
box-shadow:0 0 20px red;
}

.card h3{
color:gold;
}

.price{
color:lime;
font-size:22px;
margin:10px 0;
}

button{
background:crimson;
border:none;
padding:10px 15px;
color:white;
cursor:pointer;
border-radius:5px;
font-weight:bold;
}

button:hover{
background:red;
}

/* MIRACLE GENERATOR */

.miracle{
text-align:center;
padding:40px;
background:#050505;
border-top:2px solid crimson;
}

/* GOAT UPLOAD */

.upload{
text-align:center;
padding:40px;
}

/* HOTLINE */

.hotline{
background:darkred;
text-align:center;
padding:30px;
font-size:22px;
letter-spacing:1px;
}

/* FOOTER */

footer{
text-align:center;
padding:20px;
border-top:3px solid crimson;
background:black;
}

</style>

</head>


<body>

<header>

<h1>🧙‍♂️ Babu wa Powers Enterprises</h1>
<p>Ancient Solutions Powered by Spiritual Technology</p>

</header>


<!-- DASHBOARD -->

<section class="dashboard">

<h2 class="dash-title">🧿 Spiritual Monitoring Dashboard</h2>

<div class="dash-grid">

<div class="dash-card">
<h3>📿 Ancestor Energy</h3>
<p id="energy">72%</p>
<span>Spirit Realm Signal</span>
</div>

<div class="dash-card">
<h3>🐐 Goats Submitted</h3>
<p id="goats">14</p>
<span>Ritual Supplies</span>
</div>

<div class="dash-card">
<h3>🔮 Rituals Today</h3>
<p id="rituals">32</p>
<span>Active Spells</span>
</div>

<div class="dash-card">
<h3>👁 Enemy Monitoring</h3>
<p id="enemies">3</p>
<span>Enemies Detected</span>
</div>

<div class="dash-card">
<h3>💰 Spiritual Revenue</h3>
<p>KSh 2.4M</p>
<span>Offerings Collected</span>
</div>

<div class="dash-card">
<h3>🌙 Curse Queue</h3>
<p id="curses">7</p>
<span>Pending Dark Work</span>
</div>

</div>

</section>


<!-- SERVICES -->

<section class="market">

<div class="card">
<h3>Increase Libido Potion</h3>
<div class="price">KSh 500</div>
<button onclick="pay('Libido Potion')">Pay via M-Pesa</button>
</div>

<div class="card">
<h3>Financial Breakthrough Ritual</h3>
<div class="price">KSh 5,000</div>
<button onclick="pay('Financial Breakthrough')">Pay via M-Pesa</button>
</div>

<div class="card">
<h3>Bring Back Lost Lover</h3>
<div class="price">KSh 3,000</div>
<button onclick="pay('Lost Lover')">Pay via M-Pesa</button>
</div>

<div class="card">
<h3>Exam Passing Blessing</h3>
<div class="price">KSh 700</div>
<button onclick="pay('Exam Blessing')">Pay via M-Pesa</button>
</div>

<div class="card">
<h3>Curse Your Enemy</h3>
<div class="price">KSh 50,000</div>
<button onclick="pay('Enemy Curse')">Pay via M-Pesa</button>
</div>

<div class="card">
<h3>Government Tender Luck</h3>
<div class="price">KSh 10,000</div>
<button onclick="pay('Tender Luck')">Pay via M-Pesa</button>
</div>

<div class="card">
<h3>Remove Bad Boss</h3>
<div class="price">KSh 20,000</div>
<button onclick="pay('Remove Boss')">Pay via M-Pesa</button>
</div>

<div class="card">
<h3>Ultimate Billionaire Ritual</h3>
<div class="price">KSh 500,000</div>
<button onclick="pay('Billionaire Ritual')">Pay via M-Pesa</button>
</div>

</section>


<!-- MIRACLE GENERATOR -->

<section class="miracle">

<h2>🎰 Random Miracle Generator</h2>

<button onclick="miracle()">Generate Miracle</button>

<p id="miracleResult"></p>

</section>


<!-- GOAT UPLOAD -->

<section class="upload">

<h2>🐐 Upload Goat for Ritual Verification</h2>

<input type="file">

</section>


<!-- HOTLINE -->

<section class="hotline">

☎ SPIRITUAL EMERGENCY HOTLINE  
<br>
Call Immediately: **0700-BABU-POWER**

</section>


<footer>

<p>© 2026 Babu wa Powers Enterprises</p>
<p>Results may vary depending on ancestor cooperation.</p>

</footer>


<script>

/* fake mpesa */

function pay(service){

alert(
"M-PESA REQUEST SENT\n\nService: "
+ service +
"\n\nTill Number: 666999\n\nPrepare goat and candles."
)

}

/* miracle generator */

function miracle(){

let miracles=[

"You will receive unexpected money soon.",
"Your enemy WiFi will mysteriously stop working.",
"Your crush will text you tonight.",
"You will pass exams without studying.",
"A goat will appear in your destiny.",
"Your biashara will suddenly boom."

]

let random=miracles[Math.floor(Math.random()*miracles.length)]

document.getElementById("miracleResult").innerText=random

}

/* animated dashboard numbers */

setInterval(function(){

document.getElementById("energy").innerText =
Math.floor(Math.random()*100)+"%"

document.getElementById("goats").innerText =
Math.floor(Math.random()*40)

document.getElementById("rituals").innerText =
Math.floor(Math.random()*90)

document.getElementById("enemies").innerText =
Math.floor(Math.random()*10)

document.getElementById("curses").innerText =
Math.floor(Math.random()*15)

},4000)

</script>

</body>

</html>
