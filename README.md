
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ShoeVerse | Premium Shoes</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f5f5f5;
    color: #171717;
}

header {
    background: #111;
    color: white;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #ff4d00;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 12px;
}

.cart-btn {
    background: #ff4d00;
    border: none;
    padding: 11px 18px;
    color: white;
    cursor: pointer;
    border-radius: 5px;
}

.hero {
    min-height: 440px;
    background: linear-gradient(90deg,#111,#333);
    color: white;
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 50px 8%;
    flex-wrap: wrap;
}

.hero h1 {
    font-size: 55px;
    margin-bottom: 20px;
}

.hero p {
    color: #ccc;
    font-size: 18px;
    margin-bottom: 25px;
}

.hero img {
    width: 340px;
    max-width: 90%;
    border-radius: 15px;
}

.shop-btn {
    background: #ff4d00;
    color: white;
    padding: 14px 28px;
    text-decoration: none;
    border-radius: 5px;
    display: inline-block;
}

section {
    padding: 55px 7%;
}

.heading {
    text-align: center;
    font-size: 32px;
    margin-bottom: 30px;
}

.filters {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 30px;
}

.filters button {
    padding: 10px 20px;
    border: 1px solid #222;
    background: white;
    cursor: pointer;
    border-radius: 20px;
}

.filters button:hover {
    background: #111;
    color: white;
}

.search {
    display: block;
    width: 100%;
    max-width: 400px;
    margin: 0 auto 30px;
    padding: 13px;
    border: 1px solid #ccc;
    border-radius: 7px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 25px;
}

.card {
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 15px #0001;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-7px);
}

.card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    background: #eee;
}

.details {
    padding: 18px;
}

.details h3 {
    margin-bottom: 10px;
}

.price {
    color: #ff4d00;
    font-size: 21px;
    font-weight: bold;
    margin-bottom: 15px;
}

.details button {
    width: 100%;
    background: #111;
    color: white;
    border: none;
    padding: 12px;
    cursor: pointer;
    border-radius: 5px;
}

.details button:hover {
    background: #ff4d00;
}

.cart {
    background: white;
    padding: 25px;
    border-radius: 10px;
}

.cart-item {
    padding: 12px 0;
    border-bottom: 1px solid #ddd;
    display: flex;
    justify-content: space-between;
    gap: 10px;
}

.remove {
    color: red;
    border: none;
    background: none;
    cursor: pointer;
}

.checkout {
    background: #ff4d00;
    color: white;
    border: none;
    padding: 14px 25px;
    margin-top: 20px;
    cursor: pointer;
    border-radius: 5px;
}

footer {
    text-align: center;
    padding: 30px;
    background: #111;
    color: white;
}

@media(max-width:600px) {
    header {
        flex-wrap: wrap;
        gap: 15px;
    }

    nav {
        display: none;
    }

    .hero h1 {
        font-size: 38px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">SHOEVERSE.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#collection">Collection</a>
        <a href="#cart">Cart</a>
    </nav>

    <button class="cart-btn" onclick="goCart()">
        🛒 Cart (<span id="count">0</span>)
    </button>
</header>

<div class="hero" id="home">
    <div>
        <h1>STEP INTO<br>YOUR STYLE.</h1>
        <p>Discover your next favourite sneakers.</p>
        <a href="#collection" class="shop-btn">SHOP NOW →</a>
    </div>

    <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=700"
         alt="Red sneaker">
</div>

<section id="collection">

    <h2 class="heading">OUR SHOE COLLECTION</h2>

    <input class="search" id="search"
    placeholder="🔍 Search your favourite shoes..."
    oninput="renderProducts()">

    <div class="filters">
        <button onclick="filter('All')">All Shoes</button>
        <button onclick="filter('Men')">Men</button>
        <button onclick="filter('Women')">Women</button>
        <button onclick="filter('Sports')">Sports</button>
    </div>

    <div class="products" id="products"></div>

</section>

<section id="cart">

    <h2 class="heading">YOUR SHOPPING CART</h2>

    <div class="cart">
        <div id="cartItems">Your cart is empty.</div>

        <h2 style="margin-top:20px">
            Total: ₹<span id="total">0</span>
        </h2>

        <button class="checkout" onclick="checkout()">
            PLACE ORDER →
        </button>
    </div>

</section>

<footer>
    <h2>SHOEVERSE.</h2>
    <p>Find Your Style. Walk With Confidence.</p>
    <p>© 2026 ShoeVerse Store</p>
</footer>

<script>

const shoes = [
 {
  name:"Air Red Sneakers",
  category:"Men",
  price:2999,
  image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"
 },
 {
  name:"Classic White Shoes",
  category:"Women",
  price:2499,
  image:"https://images.unsplash.com/photo-1549298916-b41d501d3772?w=500"
 },
 {
  name:"Running Sports Shoes",
  category:"Sports",
  price:3499,
  image:"https://images.unsplash.com/photo-1552346154-21d32810aba3?w=500"
 },
 {
  name:"Street Style Sneakers",
  category:"Men",
  price:1999,
  image:"https://images.unsplash.com/photo-1525966222134-fcfa99b8ae77?w=500"
 },
 {
  name:"Premium Casual Shoes",
  category:"Women",
  price:2799,
  image:"https://images.unsplash.com/photo-1514989940723-e8e51635b782?w=500"
 },
 {
  name:"Training Shoes",
  category:"Sports",
  price:3299,
  image:"https://images.unsplash.com/photo-1460353581641-37baddab0fa2?w=500"
 }
];

let selected = "All";
let cart = [];

function renderProducts() {
    let search = document.getElementById("search")
        .value.toLowerCase();

    let filtered = shoes.filter(s =>
        (selected === "All" || s.category === selected) &&
        s.name.toLowerCase().includes(search)
    );

    document.getElementById("products").innerHTML =
    filtered.map((s) => `
        <div class="card">
            <img src="${s.image}" alt="${s.name}">
            <div class="details">
                <h3>${s.name}</h3>
                <p>${s.category} Collection</p>
                <p class="price">₹${s.price}</p>
                <button onclick="addCart('${s.name}')">
                    ADD TO CART +
                </button>
            </div>
        </div>
    `).join("") || "<p>No shoes found.</p>";
}

function filter(category) {
    selected = category;
    renderProducts();
}

function addCart(name) {
    let shoe = shoes.find(s => s.name === name);
    cart.push(shoe);
    updateCart();
    alert(name + " added to cart!");
}

function removeCart(index) {
    cart.splice(index,1);
    updateCart();
}

function updateCart() {
    document.getElementById("count").innerText = cart.length;

    let total = cart.reduce((sum,s) => sum+s.price,0);

    document.getElementById("total").innerText = total;

    document.getElementById("cartItems").innerHTML =
    cart.length ? cart.map((s,i) => `
        <div class="cart-item">
            <span>${s.name} - ₹${s.price}</span>
            <button class="remove"
            onclick="removeCart(${i})">Remove</button>
        </div>
    `).join("") : "Your cart is empty.";
}

function goCart() {
    document.getElementById("cart").scrollIntoView({
        behavior:"smooth"
    });
}

function checkout() {
    if(cart.length === 0) {
        alert("Please add shoes to your cart first!");
        return;
    }

    let total = cart.reduce((sum,s)=>sum+s.price,0);

    alert("Order placed successfully! Total: ₹"+total+
          "\nDemo website only. No real payment was made.");

    cart = [];
    updateCart();
}

renderProducts();

</script>

</body>
</html>
