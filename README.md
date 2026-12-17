

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ROYAL TIME - Luxury Watches</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #111;
    color: white;
}

header {
    background: black;
    padding: 20px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 100;
}

header h1 { color: gold; }

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
}

nav a:hover { color: gold; }

.hero {
    min-height: 430px;
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 40px;
    flex-wrap: wrap;
    background: linear-gradient(120deg, #111, #392b13);
}

.hero h2 {
    font-size: 45px;
    color: gold;
    margin-bottom: 15px;
}

.hero img {
    width: 280px;
    border-radius: 15px;
    animation: floating 3s infinite ease-in-out;
}

@keyframes floating {
    0%,100% { transform: translateY(0); }
    50% { transform: translateY(-18px); }
}

.btn, button {
    background: gold;
    color: black;
    padding: 12px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
    text-decoration: none;
}

section {
    padding: 50px 6%;
    text-align: center;
}

section h2 {
    color: gold;
    margin-bottom: 30px;
    font-size: 30px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 25px;
}

.card {
    background: #222;
    padding: 18px;
    border-radius: 12px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-10px);
    box-shadow: 0 5px 20px #aa8800;
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 10px;
}

.card h3 { margin: 15px 0; }

.price {
    color: gold;
    font-size: 21px;
    margin: 12px;
    font-weight: bold;
}

button:hover, .btn:hover {
    background: orange;
}

#cart-items {
    margin: 20px;
    line-height: 2;
}

.review {
    background: #222;
    padding: 20px;
    margin: 15px auto;
    max-width: 600px;
    border-radius: 10px;
}

.contact input, .contact textarea {
    width: 90%;
    max-width: 500px;
    padding: 12px;
    margin: 10px;
    border: none;
    border-radius: 5px;
}

footer {
    background: black;
    padding: 20px;
    text-align: center;
    color: gold;
}

@media(max-width:650px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        display: inline-block;
        margin: 5px;
    }

    .hero h2 { font-size: 32px; }
}
</style>
</head>

<body>

<header>
    <h1>⌚ ROYAL TIME</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#watches">Watches</a>
        <a href="#cart">Cart</a>
        <a href="#reviews">Reviews</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero" id="home">
    <div>
        <h2>Premium Luxury Watches</h2>
        <p>Experience Royal Style and Timeless Elegance.</p>
        <br><br>
        <a href="#watches" class="btn">Explore Collection</a>
    </div>

    <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600"
         alt="Luxury Watch">
</section>

<!-- WATCH COLLECTION -->
<section id="watches">
<h2>Our Exclusive Luxury Collection</h2>

<div class="products">

<div class="card">
<img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500" alt="Classic Gold Watch">
<h3>Classic Gold Watch</h3>
<p class="price">₹1,25,000</p>
<button onclick="addCart('Classic Gold Watch',125000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1524805444758-089113d48a6d?w=500" alt="Royal Silver Watch">
<h3>Royal Silver Watch</h3>
<p class="price">₹1,50,000</p>
<button onclick="addCart('Royal Silver Watch',150000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1533139502658-0198f920d8e8?w=500" alt="Sport Luxury Watch">
<h3>Sport Luxury Watch</h3>
<p class="price">₹1,75,000</p>
<button onclick="addCart('Sport Luxury Watch',175000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1508685096489-7aacd43bd3b1?w=500" alt="Diamond Watch">
<h3>Diamond Watch</h3>
<p class="price">₹2,00,000</p>
<button onclick="addCart('Diamond Watch',200000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1523170335258-f5ed11844a49?w=500" alt="Premium Black Watch">
<h3>Premium Black Watch</h3>
<p class="price">₹2,25,000</p>
<button onclick="addCart('Premium Black Watch',225000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1547996160-81dfa63595aa?w=500" alt="Golden Classic Watch">
<h3>Golden Classic Watch</h3>
<p class="price">₹2,50,000</p>
<button onclick="addCart('Golden Classic Watch',250000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1614164185128-e4ec99c436d7?w=500" alt="Luxury Leather Watch">
<h3>Luxury Leather Watch</h3>
<p class="price">₹3,00,000</p>
<button onclick="addCart('Luxury Leather Watch',300000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1434056886845-dac89ffe9b56?w=500" alt="Royal Edition Watch">
<h3>Royal Edition Watch</h3>
<p class="price">₹3,50,000</p>
<button onclick="addCart('Royal Edition Watch',350000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1524592094714-0f0654e20314?w=500" alt="Elite Silver Watch">
<h3>Elite Silver Watch</h3>
<p class="price">₹4,00,000</p>
<button onclick="addCart('Elite Silver Watch',400000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1548171915-e79a380a2a4b?w=500" alt="Platinum Watch">
<h3>Platinum Watch</h3>
<p class="price">₹5,00,000</p>
<button onclick="addCart('Platinum Watch',500000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=500" alt="Executive Watch">
<h3>Executive Watch</h3>
<p class="price">₹6,50,000</p>
<button onclick="addCart('Executive Watch',650000)">Add to Cart</button>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1506193095-80bc749473f2?w=500" alt="Royal Premium Watch">
<h3>Royal Premium Watch</h3>
<p class="price">₹10,00,000</p>
<button onclick="addCart('Royal Premium Watch',1000000)">Add to Cart</button>
</div>

</div>
</section>

<!-- CART -->
<section id="cart">
<h2>Shopping Cart</h2>
<div id="cart-items">Your cart is empty.</div>
<h3>Total: ₹<span id="total">0</span></h3>
<br>
<button onclick="clearCart()">Clear Cart</button>
</section>

<!-- REVIEWS -->
<section id="reviews">
<h2>Customer Reviews</h2>

<div class="review">
<h3>⭐⭐⭐⭐⭐</h3>
<p>Excellent luxury watches and premium designs!</p>
</div>

<div class="review">
<h3>⭐⭐⭐⭐⭐</h3>
<p>Very stylish watches with amazing quality.</p>
</div>

<div class="review">
<h3>⭐⭐⭐⭐</h3>
<p>Beautiful collection and excellent shopping experience.</p>
</div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact">
<h2>Contact Us</h2>

<form onsubmit="sendMessage(event)">
<input type="text" placeholder="Enter Your Name" required><br>
<input type="email" placeholder="Enter Your Email" required><br>
<textarea rows="5" placeholder="Enter Your Message" required></textarea><br>
<button type="submit">Send Message</button>
</form>
</section>

<footer>
<p>© 2026 ROYAL TIME | All Rights Reserved</p>
<p>Luxury Watches | Premium Collection</p>
</footer>

<script>
let cart = [];
let total = 0;

function addCart(name, price) {
    cart.push({name, price});
    total += price;
    displayCart();
}

function displayCart() {
    let output = "";

    cart.forEach(function(item, index) {
        output += (index + 1) + ". " + item.name +
                  " - ₹" + item.price.toLocaleString("en-IN") + "<br>";
    });

    document.getElementById("cart-items").innerHTML =
        output || "Your cart is empty.";

    document.getElementById("total").innerText =
        total.toLocaleString("en-IN");
}

function clearCart() {
    cart = [];
    total = 0;
    displayCart();
}

function sendMessage(event) {
    event.preventDefault();
    alert("Thank you! Your message has been received.");
    event.target.reset();
}
</script>

</body>
</html>
