<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Liquorama Blue Bottle Liquors</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css"/>
<style>
:root{--primary:#0057ff;--secondary:#07111f;--accent:#ff3b3b;--light:#ffffff;--glass:rgba(255,255,255,0.08);--border:rgba(255,255,255,0.12);--shadow:0 20px 50px rgba(0,0,0,0.4);--transition:all .35s ease;}*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth;}body{font-family:'Poppins',sans-serif;background:#040b15;color:white;overflow-x:hidden;line-height:1.6;}img{width:100%;display:block;}a{text-decoration:none;color:inherit;}ul{list-style:none;}section{padding:90px 7%;position:relative;}.section-title{text-align:center;margin-bottom:60px;}.section-title h2{font-size:clamp(2rem,5vw,3.5rem);font-family:'Montserrat',sans-serif;font-weight:800;margin-bottom:15px;background:linear-gradient(to right,#fff,#6bb7ff);-webkit-background-clip:text;-webkit-text-fill-color:transparent;}.section-title p{max-width:750px;margin:auto;color:rgba(255,255,255,0.7);}.glass{background:var(--glass);backdrop-filter:blur(18px);border:1px solid var(--border);box-shadow:var(--shadow);border-radius:28px;}#loader{position:fixed;inset:0;background:#040b15;display:flex;justify-content:center;align-items:center;z-index:99999;transition:.7s;}#loader.hidden{opacity:0;visibility:hidden;}.loader-ring{width:90px;height:90px;border-radius:50%;border:4px solid rgba(255,255,255,0.1);border-top:4px solid var(--primary);animation:spin 1s linear infinite;}@keyframes spin{to{transform:rotate(360deg);}}header{position:fixed;top:0;left:0;width:100%;z-index:1000;transition:var(--transition);}header.scrolled{background:rgba(5,12,22,0.9);backdrop-filter:blur(12px);box-shadow:0 10px 40px rgba(0,0,0,0.4);}nav{display:flex;justify-content:space-between;align-items:center;padding:18px 7%;}.logo{font-family:'Montserrat',sans-serif;font-weight:800;font-size:1.3rem;line-height:1.2;}.logo span{color:#5ea7ff;}.nav-links{display:flex;gap:30px;}.nav-links a{position:relative;font-size:.95rem;}.nav-links a::after{content:'';position:absolute;left:0;bottom:-6px;width:0;height:2px;background:var(--primary);transition:.3s;}.nav-links a:hover::after,.nav-links a.active::after{width:100%;}.hamburger{display:none;font-size:1.7rem;cursor:pointer;}.hero{min-height:100vh;display:flex;align-items:center;background:url('images/banner.jpg') center/cover no-repeat;position:relative;overflow:hidden;}.hero::before{content:'';position:absolute;inset:0;background:linear-gradient(to bottom,rgba(4,10,20,0.85),rgba(5,12,22,0.93)),linear-gradient(to right,rgba(0,87,255,0.25),rgba(0,0,0,0.5));}.hero-bg{position:absolute;inset:0;background:url('images/banner.jpg') center/cover no-repeat;animation:zoom 18s ease-in-out infinite alternate;}@keyframes zoom{from{transform:scale(1.08);}to{transform:scale(1.18);}}.hero-content{position:relative;z-index:2;max-width:760px;animation:fadeUp 1.2s ease;}@keyframes fadeUp{from{opacity:0;transform:translateY(40px);}to{opacity:1;transform:translateY(0);}}.hero-badge{display:inline-flex;align-items:center;gap:10px;padding:10px 20px;border-radius:50px;margin-bottom:25px;font-size:.9rem;}.hero h1{font-size:clamp(3rem,8vw,6rem);font-family:'Montserrat',sans-serif;font-weight:800;line-height:1.05;margin-bottom:20px;}.hero p{font-size:1.2rem;margin-bottom:35px;color:rgba(255,255,255,0.8);}.hero-buttons{display:flex;gap:18px;flex-wrap:wrap;}.btn{display:inline-flex;align-items:center;justify-content:center;gap:10px;padding:16px 30px;border-radius:60px;font-weight:600;transition:var(--transition);cursor:pointer;}.btn-primary{background:linear-gradient(135deg,var(--primary),#6bb7ff);box-shadow:0 15px 40px rgba(0,87,255,0.4);}.btn-secondary{background:rgba(255,255,255,0.08);border:1px solid rgba(255,255,255,0.12);backdrop-filter:blur(10px);}.btn:hover{transform:translateY(-5px) scale(1.02);}footer{background:#030914;padding:70px 7% 30px;}.copyright{text-align:center;padding-top:20px;border-top:1px solid rgba(255,255,255,0.08);color:rgba(255,255,255,0.6);font-size:.9rem;}@media(max-width:980px){.nav-links{position:absolute;top:100%;left:0;width:100%;background:rgba(5,12,22,0.98);backdrop-filter:blur(15px);flex-direction:column;padding:25px 7%;opacity:0;visibility:hidden;transform:translateY(-30px);transition:.4s;}.nav-links.active{opacity:1;visibility:visible;transform:translateY(0);}.hamburger{display:block;}.hero{text-align:center;}.hero-buttons{justify-content:center;}}@media(max-width:600px){section{padding:75px 6%;}.hero h1{font-size:3rem;}.btn{width:100%;}}
</style>
</head>
<body>
<div id="loader"><div class="loader-ring"></div></div>
<header id="header">
<nav>
<a href="#" class="logo">Liquorama <span>Blue Bottle</span><br>Liquors</a>
<ul class="nav-links" id="navLinks">
<li><a href="#home" class="active">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#specials">Specials</a></li>
<li><a href="#catalog">Catalog</a></li>
<li><a href="#gallery">Gallery</a></li>
<li><a href="#location">Location</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
<div class="hamburger" id="hamburger"><i class="fas fa-bars"></i></div>
</nav>
</header>
<section class="hero" id="home">
<div class="hero-bg"></div>
<div class="hero-content">
<div class="hero-badge glass"><i class="fas fa-wine-bottle"></i>Premium Liquor Retailer • Zeerust</div>
<h1>Liquorama Blue Bottle Liquors</h1>
<p>Huge Variety • Great Value</p>
<div class="hero-buttons">
<a href="#specials" class="btn btn-primary"><i class="fas fa-tags"></i>View Specials</a>
<a href="https://www.google.com/maps/dir/?api=1&destination=Voortrekker+St,+Zeerust,+2865,+South+Africa" target="_blank" class="btn btn-secondary"><i class="fas fa-location-dot"></i>Get Directions</a>
<a href="#contact" class="btn btn-secondary"><i class="fas fa-phone"></i>Contact Us</a>
</div>
</div>
</section>
<footer>
<div class="copyright">© 2026 Liquorama Blue Bottle Liquors. All Rights Reserved.</div>
</footer>
<script>
window.addEventListener('load',()=>{document.getElementById('loader').classList.add('hidden');});
const hamburger=document.getElementById('hamburger');
const navLinks=document.getElementById('navLinks');
hamburger.addEventListener('click',()=>{navLinks.classList.toggle('active');});
window.addEventListener('scroll',()=>{const header=document.getElementById('header');if(window.scrollY>50){header.classList.add('scrolled');}else{header.classList.remove('scrolled');}});
</script>
</body>
</html>
