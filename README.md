<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b0b0b">
<title>Sandeep Barber | Premium Barber Shop</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

html{
  scroll-behavior:smooth;
}

body{
  background:#0b0b0b;
  color:#fff;
  line-height:1.6;
}

header{
  min-height:100vh;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  padding:30px 20px;
  background:
    radial-gradient(circle at top,#29200b 0%,#0b0b0b 45%);
}

.hero{
  max-width:850px;
}

.logo{
  font-size:18px;
  letter-spacing:4px;
  color:#d4af37;
  margin-bottom:20px;
  font-weight:bold;
}

h1{
  font-size:clamp(42px,10vw,78px);
  line-height:1.05;
  margin-bottom:18px;
}

.gold{
  color:#d4af37;
}

.hero p{
  color:#bbb;
  font-size:17px;
  max-width:600px;
  margin:0 auto 30px;
}

.btn{
  display:inline-block;
  padding:13px 25px;
  margin:6px;
  border-radius:30px;
  text-decoration:none;
  font-weight:bold;
  transition:.3s;
}

.btn-gold{
  background:#d4af37;
  color:#111;
}

.btn-dark{
  border:1px solid #d4af37;
  color:#d4af37;
}

.btn:hover{
  transform:translateY(-3px);
}

section{
  padding:75px 20px;
  max-width:1100px;
  margin:auto;
}

.title{
  text-align:center;
  margin-bottom:45px;
}

.title h2{
  font-size:36px;
  margin-bottom:8px;
}

.title p{
  color:#999;
}

.services{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:20px;
}

.service-card{
  background:#141414;
  border:1px solid #292929;
  padding:28px 20px;
  border-radius:18px;
  text-align:center;
  transition:.3s;
}

.service-card:hover{
  transform:translateY(-6px);
  border-color:#d4af37;
}

.service-icon{
  font-size:35px;
  margin-bottom:12px;
}

.service-card h3{
  color:#d4af37;
  margin-bottom:8px;
}

.service-card p{
  color:#aaa;
  font-size:14px;
}

.about{
  background:#111;
  border-radius:22px;
  padding:35px;
  text-align:center;
}

.about p{
  color:#bbb;
  max-width:750px;
  margin:auto;
}

.contact-box{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
  gap:20px;
}

.contact-card{
  background:#141414;
  padding:28px 20px;
  text-align:center;
  border-radius:18px;
  border:1px solid #292929;
}

.contact-card h3{
  color:#d4af37;
  margin-bottom:10px;
}

.contact-card p{
  color:#aaa;
}

footer{
  text-align:center;
  padding:30px 15px;
  border-top:1px solid #222;
  color:#777;
  font-size:14px;
}

@media(max-width:600px){
  section{
    padding:60px 15px;
  }

  .about{
    padding:25px 18px;
  }

  .title h2{
    font-size:30px;
  }
}
</style>
</head>

<body>

<header id="home">
  <div class="hero">

    <div class="logo">PREMIUM BARBER SHOP</div>

    <h1>
      SANDEEP<br>
      <span class="gold">BARBER</span>
    </h1>

    <p>
      आपके लुक को दें एक नया अंदाज़।
      Professional Haircut, Beard Styling और Premium Grooming
      के लिए आपका भरोसेमंद Barber.
    </p>

    <a href="tel:+917055085334" class="btn btn-gold">
      📞 Call Now
    </a>

    <a href="https://wa.me/917055085334" class="btn btn-dark">
      💬 WhatsApp
    </a>

  </div>
</header>


<section id="services">

  <div class="title">
    <h2>Our <span class="gold">Services</span></h2>
    <p>Professional grooming services</p>
  </div>

  <div class="services">

    <div class="service-card">
      <div class="service-icon">✂️</div>
      <h3>Haircut</h3>
      <p>
        आपके चेहरे और स्टाइल के अनुसार
        clean और professional haircut.
      </p>
    </div>

    <div class="service-card">
      <div class="service-icon">🧔</div>
      <h3>Beard Styling</h3>
      <p>
        Sharp beard trimming और stylish
        beard shaping.
      </p>
    </div>

    <div class="service-card">
      <div class="service-icon">💈</div>
      <h3>Hair Styling</h3>
      <p>
        Modern और classic hairstyles
        आपके personality के अनुसार.
      </p>
    </div>

    <div class="service-card">
      <div class="service-icon">✨</div>
      <h3>Premium Grooming</h3>
      <p>
        बेहतर look और fresh appearance
        के लिए professional grooming.
      </p>
    </div>

  </div>

</section>


<section>

  <div class="about">

    <div class="title">
      <h2>About <span class="gold">Us</span></h2>
    </div>

    <p>
      Sandeep Barber में हमारा लक्ष्य सिर्फ haircut करना नहीं,
      बल्कि आपको ऐसा look देना है जिसमें आप confident महसूस करें।
      Clean finishing, modern styles और personal attention
      हमारी प्राथमिकता है।
    </p>

  </div>

</section>


<section id="contact">

  <div class="title">
    <h2>Get In <span class="gold">Touch</span></h2>
    <p>Appointment या जानकारी के लिए संपर्क
