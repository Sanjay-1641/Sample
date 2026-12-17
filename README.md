

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ROYAL TIME - Watch Store</title>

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
            background: #000;
            padding: 20px 7%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        header h1 {
            color: gold;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
        }

        nav a:hover {
            color: gold;
        }

        .hero {
            min-height: 450px;
            display: flex;
            justify-content: space-around;
            align-items: center;
            padding: 40px;
            flex-wrap: wrap;
            background: linear-gradient(120deg, #111, #292014);
        }

        .hero h2 {
            font-size: 45px;
            color: gold;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 25px;
        }

        .hero img {
            width: 280px;
            border-radius: 15px;
            animation: floating 3s infinite ease-in-out;
        }

        @keyframes floating {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-18px);
            }
        }

        .btn {
            display: inline-block;
            background: gold;
            color: black;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }

        section {
            padding: 50px 7%;
            text-align: center;
        }

        section h2 {
            color: gold;
            margin-bottom: 30px;
            font-size: 30px;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
        }

        .card {
            background: #222;
            padding: 20px;
            border-radius: 12px;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 5px 20px #aa8800;
        }

        .card img {
            width: 100%;
            height: 190px;
            object-fit: cover;
            border-radius: 10px;
        }

        .card h3 {
            margin: 15px 0;
        }

        .price {
            color: gold;
            font-size: 20px;
            margin: 10px;
        }

        button {
            background: gold;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            border-radius: 5px;
            font-weight: bold;
        }

        button:hover {
            background: orange;
        }

        #cart-items {
            margin: 15px;
            line-height: 2;
        }

        .review {
            background: #222;
            padding: 20px;
            margin: 15px auto;
            max-width: 600px;
            border-radius: 10px;
        }

        .review p {
            margin-top: 10px;
        }

        .contact input,
        .contact textarea {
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

        @media(max-width: 650px) {
            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 5px;
                display: inline-block;
            }

            .hero h2 {
                font-size: 32px;
            }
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

<!-- HOME -->
<section class="hero" id="home">
    <div>
        <h2>Luxury Watches</h2>
        <p>Discover Your Perfect Style With ROYAL TIME</p>
        <a href="#watches" class="btn">Shop Now</a>
    </div>

    <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600"
         alt="Luxury Watch">
</section>

<!-- WATCHES -->
<section id="watches">
    <h2>Our Collection</h2>

    <div class="products">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500" alt="Classic Watch">
            <h3>Classic Watch</h3>
            <p class="price">₹2,500</p>
            <button onclick="addCart('Classic Watch', 2500)">Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1524805444758-089113d48a6d?w=500" alt="Luxury Watch">
            <h3>Luxury Watch</h3>
            <p class="price">₹4,500</p>
            <button onclick="addCart('Luxury Watch', 4500)">Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1533139502658-0198f920d8e8?w=500" alt="Sport Watch">
            <h3>Sport Watch</h3>
            <p class="price">₹3,000</p>
            <button onclick="addCart('Sport Watch', 3000)">Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1508685096489-7aacd43bd3b1?w=500" alt="Smart Watch">
            <h3>Smart Watch</h3>
            <p class="price">₹5,000</p>
            <button onclick="addCart('Smart Watch', 5000)">Add to Cart</button>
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
        <p>Excellent quality and beautiful design!</p>
    </div>

    <div class="review">
        <h3>⭐⭐⭐⭐⭐</h3>
        <p>Best watches at affordable prices.</p>
    </div>

    <div class="review">
        <h3>⭐⭐⭐⭐</h3>
        <p>Very stylish and comfortable watches.</p>
    </div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact">
    <h2>Contact Us</h2>

    <form onsubmit="sendMessage(event)">
        <input type="text" placeholder="Enter Your Name" required>
        <br>

        <input type="email" placeholder="Enter Your Email" required>
        <br>

        <textarea rows="5" placeholder="Enter Your Message" required></textarea>
        <br>

        <button type="submit">Send Message</button>
    </form>
</section>

<footer>
    <p>© 2026 ROYAL TIME | All Rights Reserved</p>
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
                      " - ₹" + item.price + "<br>";
        });

        document.getElementById("cart-items").innerHTML =
            output || "Your cart is empty.";

        document.getElementById("total").innerText = total;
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
