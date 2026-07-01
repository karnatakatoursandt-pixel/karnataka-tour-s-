<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Karnataka Tours & Travels</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"/>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, sans-serif;
}

body{
background:#f5f7fb;
color:#222;
}

/* HEADER */

header{
background:#0b2a4a;
padding:15px 8%;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
z-index:1000;
}

.logo{
color:#fff;
font-size:28px;
font-weight:bold;
}

.logo span{
color:#ff7b00;
}

nav a{
color:#fff;
text-decoration:none;
margin-left:20px;
font-size:16px;
transition:.3s;
}

nav a:hover{
color:#ff7b00;
}

/* HERO */

.hero{
height:90vh;
background:
linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?q=80&w=1600');
background-size:cover;
background-position:center;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
padding:20px;
}

.hero-content h1{
font-size:55px;
color:#fff;
margin-bottom:15px;
}

.hero-content p{
color:#ddd;
font-size:20px;
margin-bottom:25px;
}

.hero-btns a{
display:inline-block;
padding:14px 28px;
margin:10px;
border-radius:50px;
text-decoration:none;
font-weight:bold;
transition:.3s;
}

.btn1{
background:#ff7b00;
color:#fff;
}

.btn2{
background:#25D366;
color:#fff;
}

.hero-btns a:hover{
transform:scale(1.05);
}

/* SECTION */

section{
padding:70px 8%;
}

.title{
text-align:center;
font-size:38px;
margin-bottom:40px;
color:#0b2a4a;
}

/* ABOUT */

.about{
display:grid;
grid-template-columns:1fr 1fr;
gap:40px;
align-items:center;
}

.about img{
width:100%;
border-radius:20px;
}

.about-text h3{
font-size:34px;
margin-bottom:20px;
color:#ff7b00;
}

.about-text p{
line-height:1.8;
font-size:17px;
}

/* SERVICES */

.service-box{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:#fff;
padding:30px;
border-radius:18px;
box-shadow:0 5px 20px rgba(0,0,0,.08);
transition:.3s;
text-align:center;
}

.card:hover{
transform:translateY(-10px);
}

.card i{
font-size:45px;
color:#ff7b00;
margin-bottom:20px;
}

.card h4{
margin-bottom:15px;
font-size:24px;
}

/* VEHICLES */

.vehicles{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.vehicle-card{
background:#fff;
border-radius:18px;
overflow:hidden;
box-shadow:0 5px 20px rgba(0,0,0,.08);
}

.vehicle-card img{
width:100%;
height:220px;
object-fit:cover;
}

.vehicle-card h3{
padding:15px;
text-align:center;
}

/* CONTACT */

.contact{
background:#0b2a4a;
color:#fff;
border-radius:20px;
padding:50px;
text-align:center;
}

.contact h2{
font-size:40px;
margin-bottom:20px;
}

.contact p{
margin:10px 0;
font-size:18px;
}

/* FOOTER */

footer{
background:#06192d;
color:#fff;
text-align:center;
padding:20px;
}

/* WHATSAPP */

.whatsapp{
position:fixed;
right:20px;
bottom:20px;
background:#25D366;
color:#fff;
width:60px;
height:60px;
border-radius:50%;
display:flex;
align-items:center;
justify-content:center;
font-size:30px;
text-decoration:none;
box-shadow:0 5px 15px rgba(0,0,0,.3);
}

/* RESPONSIVE */

@media(max-width:900px){

.hero-content h1{
font-size:38px;
}

.about{
grid-template-columns:1fr;
}

nav{
display:none;
}

}
</style>
</head>

<body>

<header>
<div class="logo">Karnataka <span>Tours</span></div>

<nav>
<a href="#">Home</a>
<a href="#">About</a>
<a href="#">Services</a>
<a href="#">Vehicles</a>
<a href="#">Contact</a>
</nav>
</header>

<!-- HERO -->

<section class="hero">

<div class="hero-content">

<h1>Premium Tours & Travels Service</h1>

<p>Airport Pickup • Outstation Trips • Family Tours • Karnataka Packages</p>

<div class="hero-btns">

<a href="tel:+919008216992" class="btn1">
Call Now
</a>

<a href="https://wa.me/919008216992" class="btn2">
WhatsApp Booking
</a>

</div>

</div>

</section>

<!-- ABOUT -->

<section>

<h2 class="title">About Us</h2>

<div class="about">

<img src="https://images.unsplash.com/photo-1521295121783-8a321d551ad2?q=80&w=1200">

<div class="about-text">

<h3>Karnataka Tours & Travels</h3>

<p>
We provide professional cab services for airport pickup, outstation trips, family tours and Karnataka tour packages. Safe driving, clean vehicles and customer satisfaction are our main priority.
</p>

</div>

</div>

</section>

<!-- SERVICES -->

<section>

<h2 class="title">Our Services</h2>

<div class="service-box">

<div class="card">
<i class="fa-solid fa-plane"></i>
<h4>Airport Pickup</h4>
<p>Fast and safe airport pickup & drop service.</p>
</div>

<div class="card">
<i class="fa-solid fa-road"></i>
<h4>Outstation Trips</h4>
<p>Comfortable outstation rides across Karnataka.</p>
</div>

<div class="card">
<i class="fa-solid fa-users"></i>
<h4>Family Tours</h4>
<p>Enjoy safe family tour packages with comfort.</p>
</div>

<div class="card">
<i class="fa-solid fa-map-location-dot"></i>
<h4>Tour Packages</h4>
<p>Explore beautiful tourist places in Karnataka.</p>
</div>

</div>

</section>

<!-- VEHICLES -->

<section>

<h2 class="title">Our Vehicles</h2>

<div class="vehicles">

<div class="vehicle-card">
<img src="https://images.unsplash.com/photo-1549399542-7e3f8b79c341?q=80&w=1200">
<h3>Ertiga</h3>
</div>

<div class="vehicle-card">
<img src="https://images.unsplash.com/photo-1494976388531-d1058494cdd8?q=80&w=1200">
<h3>Innova Crysta</h3>
</div>

<div class="vehicle-card">
<img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=1200">
<h3>Tempo Traveller</h3>
</div>

</div>

</section>

<!-- CONTACT -->

<section>

<div class="contact">

<h2>Contact Us</h2>

<p><i class="fa-solid fa-phone"></i> +91 90082 16992</p>

<p><i class="fa-solid fa-phone"></i> +91 96323 36853</p>

<p><i class="fa-solid fa-envelope"></i> sanjutoursandtravels15@gmail.com</p>

<p><i class="fa-solid fa-location-dot"></i> Karnataka, India</p>

</div>

</section>

<!-- FOOTER -->

<footer>

© 2026 Karnataka Tours & Travels | All Rights Reserved

</footer>

<!-- WHATSAPP -->

<a href="https://wa.me/919008216992" class="whatsapp">

<i class="fa-brands fa-whatsapp"></i>

</a>

</body>
</html>
