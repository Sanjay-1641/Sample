
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Royal Time - Luxury Watches</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #111;
    color: white;
}

header {
    background: #000;
    padding: 22px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 2px solid gold;
}

header h1 {
    color: gold;
    letter-spacing: 3px;
}

header span {
    color: white;
    font-size: 16px;
}

.hero {
    text-align: center;
    padding: 65px 20px;
    background: linear-gradient(90deg, #080808, #292015);
}

.hero h2 {
    color: gold;
    font-size: 38px;
    margin-bottom: 15px;
}

.hero p {
    color: #ddd;
    font-size: 17px;
}

.products {
    padding: 40px 7%;
}

.products h2 {
    text-align: center;
    color: gold;
    margin-bottom: 35px;
    font-size: 30px;
}

.watch-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 25px;
}

.card {
    background: #222;
    border: 1px solid #8b7131;
    border-radius: 10px;
    overflow: hidden;
    text-align: center;
    padding-bottom: 20px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 5px 20px #9c802d;
}

.card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
    background: #333;
}

.card h3 {
    color: gold;
    margin: 15px;
}

.price {
    color: white;
    font-size: 21px;
    font-weight: bold;
    margin: 12px;
}

button {
    background: gold;
    color: black;
    border: none;
    padding: 12px 22px;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
}

button:hover {
    background: white;
}

.cart {
    background: #222;
    margin: 35px 7%;
    padding: 25px;
    border: 1px solid gold;
    border-radius: 10px;
}

.cart h2 {
    color: gold;
    margin-bottom: 15px;
}

.cart p {
    margin: 10px 0;
}

footer {
    background: black;
    text-align: center;
    padding: 20px;
    color: gold;
    margin-top: 40px;
}

@media(max-width:600px) {
    header h1 {
        font-size: 20px;
    }

    .hero h2 {
        font-size: 27px;
    }
}
</style>
</head>

<body>

<header>
    <h1>ROYAL TIME</h1>
    <span>Luxury Watches | Cart: <b id="count">0</b></span>
</header>

<section class="hero">
    <h2>TIME IS YOUR LUXURY</h2>
    <p>Discover Our Exclusive Luxury Watch Collection</p>
</section>

<section class="products">
    <h2>OUR WATCH COLLECTION</h2>

    <div class="watch-container">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1523170335258-f5ed11844a49?w=600"
            alt="Luxury gold watch">
            <h3>Royal Gold</h3>
            <p class="price">₹45,000</p>
            <button onclick="addCart('Royal Gold',45000)">
                Add to Cart
            </button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1524805444758-089113d48a6d?w=600"
            alt="Silver luxury watch">
            <h3>Classic Silver</h3>
            <p class="price">₹35,000</p>
            <button onclick="addCart('Classic Silver',35000)">
                Add to Cart
            </button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1524592094714-0f0654e20314?w=600"
            alt="Black luxury watch">
            <h3>Black Diamond</h3>
            <p class="price">₹65,000</p>
            <button onclick="addCart('Black Diamond',65000)">
                Add to Cart
            </button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1508685096489-7aacd43bd3b1?w=600"
            alt="Premium wristwatch">
            <h3>Premium Leather</h3>
            <p class="price">₹28,000</p>
            <button onclick="addCart('Premium Leather',28000)">
                Add to Cart
            </button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1547996160-81dfa63595aa?w=600"
            alt="Golden chronograph">
            <h3>Golden Chronograph</h3>
            <p class="price">₹55,000</p>
            <button onclick="addCart('Golden Chronograph',55000)">
                Add to Cart
            </button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1614164185128-e4ec99c436d7?w=600"
            alt="Luxury edition watch">
            <h3>Royal Edition</h3>
            <p class="price">₹85,000</p>
            <button onclick="addCart('Royal Edition',85000)">
                Add to Cart
            </button>
        </div>

    </div>
</section>

<section class="cart">
    <h2>🛒 Shopping Cart</h2>
    <div id="cartItems">No items added yet.</div>
    <p><b>Total Amount: ₹<span id="total">0</span></b></p>
    <button onclick="clearCart()">Clear Cart</button>
</section>

<footer>
    <p>© 2026 ROYAL TIME | Luxury Watches Collection</p>
    <p>Designed with HTML, CSS and JavaScript</p>
</footer>

<script>
let total = 0;
let count = 0;

function addCart(name, price) {
    const cart = document.getElementById("cartItems");

    if (count === 0) {
        cart.innerHTML = "";
    }

    const item = document.createElement("p");
    item.textContent = name + " - ₹" +
        price.toLocaleString("en-IN");

    cart.appendChild(item);

    total += price;
    count++;

    document.getElementById("total").textContent =
        total.toLocaleString("en-IN");

    document.getElementById("count").textContent = count;
}

function clearCart() {
    total = 0;
    count = 0;

    document.getElementById("total").textContent = "0";
    document.getElementById("count").textContent = "0";
    document.getElementById("cartItems").textContent =
        "No items added yet.";
}
</script>

</body>
</html>
