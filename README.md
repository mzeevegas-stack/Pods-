
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PODS| Luxury Restaurant</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: Arial, sans-serif;
  background: #111;
  color: #f7f1e5;
}

:root {
  --gold: #d6ad60;
  --black: #111;
  --cream: #f7f1e5;
}

header {
  background: #080808;
  padding: 20px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #4a3b20;
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  font-size: 30px;
  color: var(--gold);
  font-weight: bold;
  letter-spacing: 5px;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 20px;
  font-size: 14px;
}

nav a:hover {
  color: var(--gold);
}

.hero {
  min-height: 520px;
  background:
  linear-gradient(#0009,#000b),
  url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1600");
  background-position: center;
  background-size: cover;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 40px 20px;
}

.hero h1 {
  font-size: clamp(42px, 8vw, 75px);
  color: var(--gold);
  letter-spacing: 8px;
}

.hero p {
  margin: 20px 0;
  font-size: 18px;
}

.btn {
  display: inline-block;
  background: var(--gold);
  color: #111;
  padding: 13px 28px;
  text-decoration: none;
  border: none;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
}

.btn:hover {
  background: white;
}

section {
  padding: 70px 7%;
}

.section-title {
  text-align: center;
  color: var(--gold);
  font-size: 32px;
  margin-bottom: 35px;
}

.about {
  text-align: center;
  max-width: 850px;
  margin: auto;
  line-height: 1.9;
}

.menu {
  background: #191919;
}

.food-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 25px;
}

.food-card {
  background: #242424;
  border: 1px solid #443821;
  border-radius: 8px;
  overflow: hidden;
}

.food-card img {
  width: 100%;
  height: 190px;
  object-fit: cover;
}

.food-info {
  padding: 20px;
}

.food-info h3 {
  color: var(--gold);
  margin-bottom: 10px;
}

.food-info p {
  color: #ccc;
  margin-bottom: 12px;
  font-size: 14px;
}

.price {
  font-weight: bold;
  margin-bottom: 15px;
}

.order-btn {
  background: var(--gold);
  border: none;
  padding: 10px 15px;
  cursor: pointer;
  font-weight: bold;
  border-radius: 4px;
}

.cart {
  background: #222;
  padding: 25px;
  margin-top: 35px;
  border: 1px solid #66502b;
  border-radius: 8px;
}

.cart h3 {
  color: var(--gold);
  margin-bottom: 15px;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 9px 0;
  border-bottom: 1px solid #444;
}

.cart-total {
  font-size: 20px;
  color: var(--gold);
  margin: 18px 0;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 20px;
  text-align: center;
}

.info-card {
  background: #222;
  padding: 30px;
  border: 1px solid #554326;
  border-radius: 8px;
}

.info-card h3 {
  color: var(--gold);
  margin-bottom: 12px;
}

.info-card p {
  color: #ddd;
  line-height: 1.7;
}

footer {
  background: #080808;
  text-align: center;
  padding: 30px;
  color: #aaa;
  border-top: 1px solid #493b22;
}

footer span {
  color: var(--gold);
}

@media(max-width:650px) {
  header {
    flex-direction: column;
    gap: 15px;
  }

  nav a {
    margin: 0 6px;
    font-size: 12px;
  }

  .hero {
    min-height: 430px;
  }

  section {
    padding: 50px 5%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">KOBE</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#menu">Menu</a>
    <a href="#accounts">Account</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>KOBE</h1>
  <p>Exceptional Taste. Unforgettable Experience.</p>
  <a href="#menu" class="btn">EXPLORE OUR MENU</a>
</div>

<section id="about">
  <h2 class="section-title">ABOUT KOBE</h2>
  <div class="about">
    <p>
      Welcome to KOBE, where great food meets elegance.
      We are passionate about serving delicious meals
      and creating memorable dining experiences.
      Discover quality, flavour and excellent hospitality
      every time you visit us.
    </p>
  </div>
</section>

<section class="menu" id="menu">
  <h2 class="section-title">OUR MENU</h2>

  <div class="food-grid">

    <div class="food-card">
      <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=700"
      alt="Grilled meat">
      <div class="food-info">
        <h3>Grilled Special</h3>
        <p>Deliciously prepared grilled meal.</p>
        <div class="price">KSh 1,200</div>
        <button class="order-btn"
        onclick="addItem('Grilled Special',1200)">
        Add to Order</button>
      </div>
    </div>

    <div class="food-card">
      <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=700"
      alt="Pizza">
      <div class="food-info">
        <h3>Special Pizza</h3>
        <p>Freshly prepared pizza with rich toppings.</p>
        <div class="price">KSh 950</div>
        <button class="order-btn"
        onclick="addItem('Special Pizza',950)">
        Add to Order</button>
      </div>
    </div>

    <div class="food-card">
      <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=700"
      alt="Barbecue">
      <div class="food-info">
        <h3>BBQ Platter</h3>
        <p>A tasty barbecue experience.</p>
        <div class="price">KSh 1,500</div>
        <button class="order-btn"
        onclick="addItem('BBQ Platter',1500)">
        Add to Order</button>
      </div>
    </div>

    <div class="food-card">
      <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=700"
      alt="Fresh salad">
      <div class="food-info">
        <h3>Fresh Salad</h3>
        <p>Fresh ingredients and delicious flavour.</p>
        <div class="price">KSh 550</div>
        <button class="order-btn"
        onclick="addItem('Fresh Salad',550)">
        Add to Order</button>
      </div>
    </div>

  </div>

  <div class="cart">
    <h3>Your Order</h3>
    <div id="cartItems">Your order is empty.</div>
    <div class="cart-total" id="total">Total: KSh 0</div>
    <button class="btn" onclick="checkout()">
      ORDER VIA WHATSAPP
    </button>
    <button class="order-btn" onclick="clearCart()">
      Clear Order
    </button>
  </div>
</section>

<section id="accounts">
  <h2 class="section-title">CUSTOMER ACCOUNT</h2>

  <div class="info-grid">
    <div class="info-card">
      <h3>Register</h3>
      <p>Create an account to enjoy a more convenient
      customer experience.</p>
      <p>Customer registration is coming soon.</p>
    </div>

    <div class="info-card">
      <h3>Login</h3>
      <p>Existing customers will be able to access
      their accounts here.</p>
      <p>Secure login is coming soon.</p>
    </div>

    <div class="info-card">
      <h3>Online Payments</h3>
      <p>Secure online checkout will be available
      after payment integration.</p>
      <p>Online payments are coming soon.</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2 class="section-title">CONTACT KOBE</h2>

  <div class="info-grid">
    <div class="info-card">
      <h3>Phone</h3>
      <p>+254 0185933453</p>
    </div>

    <div class="info-card">
      <h3>Email</h3>
      <p>mzeevegas@gmail.com</p>
    </div>

    <div class="info-card">
      <h3>Location</h3>
      <p>Kenya-kisii-</p>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 <span>KOBE</span> Restaurant. All Rights Reserved.</p>
  <p>Exceptional Taste. Unforgettable Experience.</p>
</footer>

<script>
let cart = [];

function addItem(name, price) {
  cart.push({name, price});
  updateCart();
}

function updateCart() {
  let container = document.getElementById("cartItems");
  let total = 0;

  container.innerHTML = "";

  if (cart.length === 0) {
    container.innerText = "Your order is empty.";
  }

  cart.forEach((item, index) => {
    total += item.price;

    let line = document.createElement("div");
    line.className = "cart-item";

    let name = document.createElement("span");
    name.textContent = item.name + " - KSh " + item.price;

    let remove = document.createElement("button");
    remove.textContent = "Remove";
    remove.className = "order-btn";
    remove.onclick = function() {
      cart.splice(index, 1);
      updateCart();
    };

    line.append(name, remove);
    container.appendChild(line);
  });

  document.getElementById("total").innerText =
    "Total: KSh " + total.toLocaleString("en-KE");
}

function clearCart() {
  cart = [];
  updateCart();
}

function checkout() {
  if (cart.length === 0) {
    alert("Please add food to your order first.");
    return;
  }

  let message = "Hello PODS! I would like to order:\n\n";
  let total = 0;

  cart.forEach(item => {
    message += item.name + " - KSh " + item.price + "\n";
    total += item.price;
  });

  message += "\nTotal: KSh " + total;

  // Replace with your actual WhatsApp number.
  let phone = "2540185933453";

  window.open(
    "https://wa.me/" + phone +
    "?text=" + encodeURIComponent(message),
    "_blank"
  );
}

updateCart();
</script>

</body>
</html>
# Pods-
