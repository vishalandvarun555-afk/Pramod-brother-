<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pramod Brother - Business Website</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f9ff;
}

header {
  background: #4da6ff;
  color: white;
  padding: 15px;
  text-align: center;
}

.logo {
  width: 90px;
  height: auto;
  display: block;
  margin: auto;
  margin-bottom: 10px;
}

nav {
  background: white;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

nav a {
  padding: 12px 15px;
  text-decoration: none;
  color: #333;
  font-weight: bold;
  cursor: pointer;
}

nav a:hover {
  background: #e6f2ff;
}

.section {
  display: none;
  padding: 20px;
}

.active {
  display: block;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 15px;
}

.product-box {
  background: white;
  padding: 10px;
  border-radius: 8px;
  box-shadow: 0 0 5px rgba(0,0,0,0.1);
  text-align: center;
}

.product-box img {
  width: 100%;
  border-radius: 8px;
}

input, textarea, button {
  width: 100%;
  padding: 10px;
  margin-top: 10px;
}

button {
  background: #4da6ff;
  color: white;
  border: none;
  cursor: pointer;
}

button:hover {
  background: #3399ff;
}

footer {
  background: #4da6ff;
  color: white;
  text-align: center;
  padding: 10px;
  margin-top: 20px;
}

/* Login Box */
.login-box {
  max-width: 300px;
  margin: auto;
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.2);
}

/* Floating Buttons */
.call-btn, .whatsapp-btn {
  position: fixed;
  right: 15px;
  width: 55px;
  height: 55px;
  border-radius: 50%;
  text-align: center;
  line-height: 55px;
  font-size: 24px;
  color: white;
  text-decoration: none;
  z-index: 999;
}

.call-btn {
  bottom: 90px;
  background: #4da6ff;
}

.whatsapp-btn {
  bottom: 20px;
  background: #25D366;
}
</style>
</head>

<body>

<header>
  <img src="./logo.png" alt="Pramod Brother Logo" class="logo">
  <h1>PRAMOD BROTHER</h1>
  <p>Paints, Hardware & Sanitary Ware Business</p>
</header>

<nav>
  <a onclick="showPage('home')">Home</a>
  <a onclick="showPage('about')">About</a>
  <a onclick="showPage('products')">Products</a>
  <a onclick="showPage('gallery')">Gallery</a>
  <a onclick="showPage('order')">Order</a>
  <a onclick="showPage('contact')">Contact</a>
  <a onclick="showPage('email')">Email</a>
  <a onclick="showPage('login')">Login</a>
</nav>

<!-- HOME -->
<div id="home" class="section active">
  <h2>Welcome to Pramod Brother</h2>
  <p>We provide high-quality paints, hardware tools, and sanitary ware products at the best prices.</p>
  <p>Customer satisfaction is our first priority.</p>
</div>

<!-- ABOUT -->
<div id="about" class="section">
  <h2>About Us</h2>
  <p>Pramod Brother is a trusted business in paints, hardware, and sanitary ware. We believe in honest service, quality products, and long-term customer relationships.</p>
</div>

<!-- PRODUCTS -->
<div id="products" class="section">
  <h2>Our Products</h2>
  <div class="products">
    <div class="product-box">Paints</div>
    <div class="product-box">Pipes & Fittings</div>
    <div class="product-box">Sanitary Items</div>
    <div class="product-box">Hardware Tools</div>
    <div class="product-box">Bathroom Accessories</div>
  </div>
</div>

<!-- GALLERY -->
<div id="gallery" class="section">
  <h2>Product Gallery</h2>
  <div class="products">
    <div class="product-box"><img src="p1.jpg" alt="Product 1"></div>
    <div class="product-box"><img src="p2.jpg" alt="Product 2"></div>
    <div class="product-box"><img src="p3.jpg" alt="Product 3"></div>
    <div class="product-box"><img src="p4.jpg" alt="Product 4"></div>
  </div>
</div>

<!-- ORDER -->
<div id="order" class="section">
  <h2>Place Your Order</h2>
  <input id="custName" type="text" placeholder="Your Name">
  <input id="custPhone" type="text" placeholder="Your Phone Number">
  <textarea id="custOrder" placeholder="Write your order details"></textarea>
  <button onclick="sendOrder()">Send Order on WhatsApp</button>
</div>

<!-- CONTACT -->
<div id="contact" class="section">
  <h2>Contact Us</h2>
  <p><strong>Address:</strong> Raavan Teela Road, Jwalapuri, Aligarh, Uttar Pradesh 202001</p>

  <iframe 
    src="https://maps.google.com/maps?q=Raavan%20Teela%20Road,%20Jwalapuri,%20Aligarh,%20Uttar%20Pradesh%20202001&t=&z=15&ie=UTF8&iwloc=&output=embed"
    width="100%" 
    height="250" 
    style="border:0; border-radius:10px;"
    allowfullscreen="" 
    loading="lazy">
  </iframe>

  <input type="text" placeholder="Your Name">
  <input type="text" placeholder="Your Phone">
  <textarea placeholder="Your Message"></textarea>
  <button>Send Message</button>
</div>

<!-- EMAIL -->
<div id="email" class="section">
  <h2>Email Us</h2>
  <input type="email" placeholder="Your Email">
  <textarea placeholder="Your Message"></textarea>
  <button>Send Email</button>
</div>

<!-- LOGIN -->
<div id="login" class="section">
  <div class="login-box">
    <h2>Admin Login</h2>
    <input id="user" type="text" placeholder="Username">
    <input id="pass" type="password" placeholder="Password">
    <button onclick="login()">Login</button>
    <p id="loginMsg"></p>
  </div>
</div>

<!-- DASHBOARD -->
<div id="dashboard" class="section">
  <h2>Admin Dashboard</h2>
  <p>Welcome Admin 👋</p>
  <ul>
    <li>✔ Manage Orders from WhatsApp</li>
    <li>✔ Update Products</li>
    <li>✔ Change Business Info</li>
  </ul>
  <button onclick="showPage('home')">Logout</button>
</div>

<footer>
  <p>© 2026 Pramod Brother | All Rights Reserved</p>
</footer>

<!-- CALL & WHATSAPP BUTTONS -->
<a href="tel:+919412175896" class="call-btn">📞</a>
<a href="https://wa.me/919412175896" target="_blank" class="whatsapp-btn">💬</a>

<script>
function showPage(page) {
  let sections = document.querySelectorAll('.section');
  sections.forEach(sec => sec.classList.remove('active'));
  document.getElementById(page).classList.add('active');
}

function login() {
  let u = document.getElementById("user").value;
  let p = document.getElementById("pass").value;

  if (u === "admin" && p === "pramod123") {
    showPage("dashboard");
    document.getElementById("loginMsg").innerHTML = "";
  } else {
    document.getElementById("loginMsg").innerHTML = "Wrong Username or Password!";
  }
}

function sendOrder() {
  let name = document.getElementById("custName").value;
  let phone = document.getElementById("custPhone").value;
  let order = document.getElementById("custOrder").value;

  let msg = `New Order:%0AName: ${name}%0APhone: ${phone}%0AOrder: ${order}`;
  window.open("https://wa.me/919412175896?text=" + msg, "_blank");
}
</script>

</body>
</html>