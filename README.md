<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>All-Star Card Exchange</title>

<style>
body{font-family:Arial;margin:0;background:#f0f2f5}
header{
 background:#0b3d91;color:white;padding:15px;
 display:flex;align-items:center;justify-content:center;
 gap:20px;
}
header img{height:70px}

.topbar{
 background:#222;color:white;padding:10px;text-align:center;
}

.container{padding:20px;text-align:center}

.controls input,select{
 padding:8px;margin:5px;
}

.grid{
 display:flex;flex-wrap:wrap;justify-content:center;
}

.card{
 background:white;width:220px;margin:12px;padding:12px;
 border-radius:10px;box-shadow:0 0 10px rgba(0,0,0,.2);
}

img{width:100%;border-radius:6px}

.cart{
 position:fixed;top:10px;right:10px;
 background:#ffd700;padding:12px;border-radius:10px;
 font-weight:bold;
}

button{
 padding:8px 12px;background:#0b3d91;color:white;
 border:none;border-radius:6px;cursor:pointer;
}
</style>
</head>

<body>

<header>
<img src="logo.png">
<h1>All-Star Card Exchange</h1>
</header>

<div class="cart">🛒 Cart: <span id="cart">0</span></div>

<div class="topbar">
<input id="search" placeholder="Search cards..." onkeyup="filter()">
<select id="category" onchange="filter()">
<option value="">All Categories</option>
<option value="rookie">Rookie</option>
<option value="vintage">Vintage</option>
<option value="auto">Autograph</option>
</select>
</div>

<div class="container">

<h2>Marketplace</h2>

<div class="grid" id="grid">

<div class="card" data-name="rookie" data-cat="rookie">
<img src="https://i.imgur.com/VaX0H3G.jpg">
<h3>Rookie Card</h3>
<p>$25</p>
<button onclick="add()">Add to Cart</button>
</div>

<div class="card" data-name="1970 vintage" data-cat="vintage">
<img src="https://i.imgur.com/vt4sZ8P.jpg">
<h3>1970 Vintage</h3>
<p>$40</p>
<button onclick="add()">Add to Cart</button>
</div>

<div class="card" data-name="autograph signed" data-cat="auto">
<img src="https://i.imgur.com/5b3nC9G.jpg">
<h3>Signed Auto</h3>
<p>$85</p>
<button onclick="add()">Add to Cart</button>
</div>

</div>

<h2>Sell Your Card</h2>

<input id="title" placeholder="Card name">
<input id="price" placeholder="Price">
<select id="sellcat">
<option value="rookie">Rookie</option>
<option value="vintage">Vintage</option>
<option value="auto">Autograph</option>
</select>

<br><br>
<button onclick="sell()">Create Listing</button>

</div>

<script>
let cart=0;

function add(){
 cart++;
 document.getElementById("cart").innerText=cart;
}

function filter(){
 let text=document.getElementById("search").value.toLowerCase();
 let cat=document.getElementById("category").value;
 let cards=document.querySelectorAll(".card");

 cards.forEach(card=>{
  let name=card.dataset.name;
  let c=card.dataset.cat;
  let show=name.includes(text)&&(cat==""||cat==c);
  card.style.display=show?"block":"none";
 });
}

function sell(){
 let name=document.getElementById("title").value;
 let price=document.getElementById("price").value;
 let cat=document.getElementById("sellcat").value;

 if(!name||!price)return alert("Fill all fields!");

 let div=document.createElement("div");
 div.className="card";
 div.dataset.name=name.toLowerCase();
 div.dataset.cat=cat;

 div.innerHTML=`
 <img src="https://via.placeholder.com/200x260?text=New+Card">
 <h3>${name}</h3>
 <p>$${price}</p>
 <button onclick="add()">Add to Cart</button>
 `;

 document.getElementById("grid").appendChild(div);
}
</script>

</body>
</html>
