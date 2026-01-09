<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BLOC 216 | Streetwear</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
  font-family:Poppins, sans-serif;
  background:#0d0d0d;
  color:#fff;
}
a{text-decoration:none;color:inherit}
header{
  position:fixed;top:0;width:100%;
  background:#0d0d0df0;
  padding:15px 40px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  z-index:100;
}
.logo{font-size:24px;font-weight:700;letter-spacing:3px}
.cart{font-size:14px}
.hero{
  height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
}
.hero h1{font-size:60px;margin-bottom:20px}
.hero span{color:#f59e0b}
.hero p{color:#aaa;margin-bottom:30px}
.btn{
  background:#f59e0b;
  color:#000;
  padding:14px 30px;
  font-weight:600;
}
section{padding:100px 40px}
.products{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:30px;
}
.card{
  background:#141414;
  border-radius:8px;
  overflow:hidden;
}
.card img{
  width:100%;
  height:300px;
  object-fit:cover;
}
.card .info{padding:20px}
.card h3{margin-bottom:10px}
.price{font-weight:700;font-size:18px}
.card button{
  margin-top:15px;
  width:100%;
  padding:12px;
  background:none;
  border:1px solid #fff;
  color:#fff;
  cursor:pointer;
}
footer{
  border-top:1px solid #222;
  padding:40px;
  text-align:center;
  color:#aaa;
}
@media(max-width:600px){
  .hero h1{font-size:38px}
}
</style>
</head>

<body>

<header>
  <div class="logo">BLOC 216</div>
  <div class="cart">🛒 CART (<span id="cart">0</span>)</div>
</header>

<div class="hero">
  <h1>Streetwear <span>Tunisien</span></h1>
  <p>Hoodies premium – Style & confort</p>
  <a href="#shop" class="btn">SHOP NOW</a>
</div>

<section id="shop">
<h2 style="text-align:center;margin-bottom:50px;">🔥 Best Sellers</h2>

<div class="products">

<div class="card">
<img src="https://images.unsplash.com/photo-1520975916090-3105956dac38">
<div class="info">
<h3>Black Hoodie</h3>
<p class="price">129 DT</p>
<button onclick="add('Black Hoodie')">ADD TO CART</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1602810318383-e386cc2a3ccf">
<div class="info">
<h3>Grey Oversized Hoodie</h3>
<p class="price">149 DT</p>
<button onclick="add('Grey Hoodie')">ADD TO CART</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1618354691321-4b9b9c6b1d7a">
<div class="info">
<h3>Sand Hoodie</h3>
<p class="price">169 DT</p>
<button onclick="add('Sand Hoodie')">ADD TO CART</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1593032465175-481ac7f40168">
<div class="info">
<h3>Navy Hoodie</h3>
<p class="price">129 DT</p>
<button onclick="add('Navy Hoodie')">ADD TO CART</button>
</div>
</div>

</div>
</section>

<footer>
© 2026 BLOC 216 – Tunisian Streetwear 🇹🇳
</footer>

<script>
let cart=0;
function add(name){
  cart++;
  document.getElementById("cart").innerText=cart;
  alert(name+" added to cart 🛒");
}
</script>

</body>
</html># Bloc-
