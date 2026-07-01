<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Akari Official Store</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <img src="logo.png" class="logo">
    <h1>AKARI OFFICIAL STORE</h1>
    <p>Fast • Safe • Trusted Game Recharge</p>
</header>

<section class="games">

<div class="card">
<h2>Mobile Legends</h2>
<p>Weekly Pass - ₹149</p>
<p>86 Diamonds - ₹99</p>
<button onclick="order('Mobile Legends')">Order Now</button>
</div>

<div class="card">
<h2>Free Fire</h2>
<p>100 Diamonds - ₹80</p>
<p>310 Diamonds - ₹240</p>
<button onclick="order('Free Fire')">Order Now</button>
</div>

<div class="card">
<h2>BGMI</h2>
<p>60 UC - ₹75</p>
<p>325 UC - ₹380</p>
<button onclick="order('BGMI')">Order Now</button>
</div>

<div class="card">
<h2>Clash of Clans</h2>
<p>Gold Pass</p>
<button onclick="order('Clash of Clans')">Order Now</button>
</div>

</section>

<section class="payment">
<h2>Scan to Pay</h2>
<img src="qr.png" width="220">
</section>

<script>
function order(game){
window.open("https://wa.me/91YOURNUMBER?text=I want to recharge "+game);
}
</script>

</body>
</html>
body{
margin:0;
font-family:Arial;
background:#0f172a;
color:white;
text-align:center;
}

header{
padding:30px;
background:#111827;
}

.logo{
width:120px;
border-radius:50%;
}

.games{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
padding:20px;
}

.card{
background:#1e293b;
padding:20px;
border-radius:15px;
box-shadow:0 0 15px cyan;
}

button{
background:#00e5ff;
color:black;
border:none;
padding:12px 20px;
border-radius:10px;
font-weight:bold;
cursor:pointer;
}

button:hover{
background:#00bcd4;
}

.payment{
padding:30px;
}
