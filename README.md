<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Clean Cutz Barbers</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;600&family=Inter:wght@300;400&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;}
body{background:#000;color:#fff;font-family:'Inter',sans-serif;}

/* HEADER */
header{
  display:flex;justify-content:space-between;
  padding:20px 50px;
  position:fixed;width:100%;
  background:rgba(0,0,0,0.7);
  z-index:1000;
}
nav a{margin-left:20px;color:#fff;text-decoration:none;}
nav a:hover{color:#facc15;}

/* HERO VIDEO */
.hero{
  height:100vh;
  position:relative;
  overflow:hidden;
}
.hero video{
  position:absolute;
  width:100%;height:100%;
  object-fit:cover;
  filter:brightness(0.4);
}
.hero-content{
  position:relative;
  z-index:2;
  height:100%;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
}
.hero h2{
  font-size:55px;
  background:linear-gradient(to right,#facc15,#fff);
  -webkit-background-clip:text;
  color:transparent;
}

/* BUTTONS */
.btn{
  margin-top:15px;
  padding:12px 25px;
  border:none;
  cursor:pointer;
  font-weight:bold;
}
.whatsapp{
  background:#25D366;color:#000;
}
.whatsapp:hover{opacity:0.8;}

/* SECTIONS */
section{padding:70px 50px;text-align:center;}

/* INSTAGRAM FEED */
.insta{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:10px;
}
.insta img{
  width:100%;height:250px;object-fit:cover;
}

/* REVIEWS */
.review{
  margin:20px auto;
  max-width:500px;
  background:#111;
  padding:20px;
  border-radius:10px;
}

/* BOOKING */
.booking iframe{
  width:100%;
  height:600px;
  border:none;
}

/* FOOTER */
footer{text-align:center;padding:20px;background:#000;}
</style>
</head>

<body>

<header>
  <h1>Clean Cutz</h1>
  <nav>
    <a href="#insta">Styles</a>
    <a href="#reviews">Reviews</a>
    <a href="#booking">Book</a>
  </nav>
</header>

<!-- HERO VIDEO -->
<section class="hero">
  <video autoplay muted loop>
    <source src="https://cdn.coverr.co/videos/coverr-barber-cutting-hair-5176/1080p.mp4" type="video/mp4">
  </video>

  <div class="hero-content">
    <h2>Sharp Cuts. Clean Finish.</h2>
    <a href="https://wa.me/447000000000">
      <button class="btn whatsapp">Book via WhatsApp</button>
    </a>
  </div>
</section>

<!-- INSTAGRAM FEED -->
<section id="insta">
  <h2>Latest Cuts</h2>
  <div class="insta">
    <img src="https://images.unsplash.com/photo-1593702288056-f7c1b6c5c2d0">
    <img src="https://images.unsplash.com/photo-1605497788044-5a32c7078486">
    <img src="https://images.unsplash.com/photo-1599351431202-1e0f0137899a">
    <img src="https://images.unsplash.com/photo-1622288432450-277d0fef5ed6">
  </div>
</section>

<!-- GOOGLE REVIEWS -->
<section id="reviews">
  <h2>לקוחות Reviews</h2>

  <div class="review">
    ⭐⭐⭐⭐⭐  
    <p>"Best fade in Birmingham. Proper attention to detail."</p>
  </div>

  <div class="review">
    ⭐⭐⭐⭐⭐  
    <p>"Booked through WhatsApp, quick and easy. Top service."</p>
  </div>

</section>

<!-- BOOKING SYSTEM -->
<section id="booking">
  <h2>Book Appointment</h2>

  <!-- Replace with Fresha embed -->
  <div class="booking">
    <iframe src="https://www.fresha.com"></iframe>
  </div>
</section>

<footer>
  <p>© 2026 Clean Cutz Barbers | Birmingham</p>
</footer>

</body>
</html>
