<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chez La Mama | Restaurant</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
}

body{
  font-family:"DM Sans",sans-serif;
  background:#f8f5ef;
  color:#211b17;
  line-height:1.6;
}

a{
  text-decoration:none;
  color:inherit;
}

/* NAVBAR */

nav{
  height:82px;
  background:#fffdf8;
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:0 7%;
  position:fixed;
  top:0;
  left:0;
  right:0;
  z-index:1000;
  border-bottom:1px solid #e8dfd4;
}

.logo{
  display:flex;
  align-items:center;
  gap:12px;
}

.logo-circle{
  width:42px;
  height:42px;
  background:#a94e2d;
  color:white;
  border-radius:50%;
  display:grid;
  place-items:center;
  font-family:"Playfair Display",serif;
  font-size:21px;
}

.logo-text{
  font-family:"Playfair Display",serif;
  font-size:18px;
  font-weight:700;
}

.logo-text small{
  display:block;
  font-family:"DM Sans",sans-serif;
  font-size:9px;
  color:#8a8178;
  letter-spacing:3px;
  text-transform:uppercase;
}

.nav-links{
  display:flex;
  gap:30px;
  align-items:center;
}

.nav-links a{
  font-size:13px;
  font-weight:600;
  transition:.3s;
}

.nav-links a:hover{
  color:#a94e2d;
}

.nav-btn{
  background:#211b17;
  color:white!important;
  padding:12px 20px;
  border-radius:30px;
}

.menu-btn{
  display:none;
  font-size:25px;
  cursor:pointer;
}

/* HERO */

.hero{
  height:100vh;
  min-height:650px;
  position:relative;
  display:flex;
  align-items:center;
  color:white;
  overflow:hidden;
}

.hero-bg{
  position:absolute;
  inset:0;

  background:
    linear-gradient(
      90deg,
      rgba(20,14,10,.85),
      rgba(20,14,10,.45),
      rgba(20,14,10,.65)
    ),
    url("https://lh3.googleusercontent.com/grass-cs/ACvplmOvWTByhbMxzpiCpz...=w426-h240-k-no")
    center/cover no-repeat;

  transform:scale(1.02);
}

.hero-content{
  position:relative;
  z-index:2;
  width:90%;
  max-width:1150px;
  margin:auto;
}

.eyebrow{
  color:#e1ae76;
  font-size:11px;
  letter-spacing:4px;
  font-weight:700;
}

.hero h1{
  font-family:"Playfair Display",serif;
  font-size:clamp(50px,7vw,88px);
  line-height:1.02;
  margin:20px 0;
  max-width:850px;
}

.hero h1 em{
  color:#dfad76;
}

.hero-description{
  max-width:600px;
  font-size:17px;
  color:#eee7df;
}

.hero-buttons{
  margin-top:30px;
  display:flex;
  gap:12px;
  flex-wrap:wrap;
}

.btn{
  display:inline-block;
  padding:14px 23px;
  border-radius:5px;
  font-size:13px;
  font-weight:700;
  transition:.3s;
}

.btn-primary{
  background:#a94e2d;
  color:white;
}

.btn-primary:hover{
  background:#873b21;
  transform:translateY(-2px);
}

.btn-outline{
  border:1px solid rgba(255,255,255,.6);
  color:white;
}

.btn-outline:hover{
  background:white;
  color:#211b17;
}

.rating{
  margin-top:25px;
  font-size:13px;
}

.stars{
  color:#e3ac5e;
  letter-spacing:3px;
}

/* SECTIONS */

section{
  padding:110px 7%;
}

.section-label{
  color:#a94e2d;
  font-size:10px;
  letter-spacing:4px;
  font-weight:700;
}

.section-title{
  font-family:"Playfair Display",serif;
  font-size:clamp(40px,5vw,62px);
  line-height:1.1;
  margin:10px 0 25px;
}

.section-title em{
  color:#b76b43;
}

.muted{
  color:#756e66;
}

/* ABOUT */

.about{
  max-width:1250px;
  margin:auto;
}

.about-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:90px;
  align-items:center;
}

.about-text p{
  max-width:600px;
  margin-bottom:20px;
}

.about-photo{
  min-height:450px;
  background:
    url("https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Qv0KuAnBWr-V1EmJYYJH_bH1auKgigBpyt7ngX9g0T4PoAIjva6FJLyfkaVDuzPuDvRJWh6smWQ7MBUuwPf0fa-zzpV6gP-s0pq93pjj63Y417wCjWtFKk72f0VoM9xCeJqzdPCNT96Es=w529-h298-k-no")
    center/cover;
}

/* STATS */

.stats{
  display:flex;
  gap:50px;
  margin-top:40px;
}

.stat strong{
  display:block;
  font-family:"Playfair Display",serif;
  font-size:30px;
}

.stat span{
  color:#817970;
  font-size:10px;
  text-transform:uppercase;
  letter-spacing:1px;
}

/* MENU */

.menu-section{
  background:#eee6db;
}

.menu-container{
  max-width:1100px;
  margin:auto;
}

.menu-intro{
  max-width:600px;
  color:#756e66;
}

.menu-grid{
  margin-top:45px;
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:2px;
  background:#ddd2c4;
}

.menu-item{
  background:#fffdf8;
  padding:28px;
  display:flex;
  justify-content:space-between;
  gap:25px;
}

.menu-item h3{
  font-family:"Playfair Display",serif;
  font-size:21px;
}

.menu-item p{
  color:#817970;
  font-size:12px;
  margin-top:5px;
}

.price{
  color:#a94e2d;
  font-weight:700;
  white-space:nowrap;
}

/* GALLERY */

.gallery{
  max-width:1200px;
  margin:auto;
}

.gallery-grid{
  margin-top:40px;
  display:grid;
  grid-template-columns:2fr 1fr 1fr;
  grid-template-rows:230px 230px;
  gap:12px;
}

.gallery-item{
  overflow:hidden;
}

.gallery-item:first-child{
  grid-row:span 2;
}

.gallery-item img{
  width:100%;
  height:100%;
  object-fit:cover;
  transition:.5s;
}

.gallery-item:hover img{
  transform:scale(1.06);
}

/* REVIEWS */

.reviews{
  background:#fffdf8;
  text-align:center;
}

.review-grid{
  max-width:1100px;
  margin:45px auto 0;
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.review{
  border:1px solid #e7ded2;
  padding:35px;
  text-align:left;
  background:white;
}

.review .stars{
  margin-bottom:15px;
}

.review p{
  font-family:"Playfair Display",serif;
  font-size:19px;
  min-height:85px;
}

.review strong{
  display:block;
}

.review small{
  color:#888;
}

/* CONTACT */

.contact{
  background:#211b17;
  color:white;
}

.contact-container{
  max-width:1100px;
  margin:auto;
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:70px;
}

.contact .section-label{
  color:#dba875;
}

.contact h2{
  color:white;
}

.contact-info{
  margin-top:35px;
  display:grid;
  gap:18px;
}

.contact-card{
  background:#2d2520;
  padding:20px;
  border:1px solid #493b32;
}

.contact-card span{
  display:block;
  color:#9d9085;
  font-size:10px;
  text-transform:uppercase;
  letter-spacing:2px;
}

.contact-card strong{
  display:block;
  margin-top:5px;
}

/* FOOTER */

footer{
  background:#17120f;
  color:#aaa;
  text-align:center;
  padding:30px;
  font-size:12px;
}

footer a{
  color:#d9a46e;
}

/* WHATSAPP */

.whatsapp{
  position:fixed;
  right:25px;
  bottom:25px;
  width:58px;
  height:58px;
  background:#159957;
  color:white;
  border-radius:50%;
  display:grid;
  place-items:center;
  font-size:25px;
  z-index:999;
  box-shadow:0 10px 30px rgba(0,0,0,.25);
}

/* MOBILE */

@media(max-width:800px){

  nav{
    height:70px;
  }

  .nav-links{
    display:none;
    position:absolute;
    top:70px;
    left:0;
    right:0;
    background:#fffdf8;
    flex-direction:column;
    align-items:flex-start;
    padding:25px 7%;
    border-bottom:1px solid #ddd;
  }

  .nav-links.active{
    display:flex;
  }

  .menu-btn{
    display:block;
  }

  .hero{
    min-height:700px;
  }

  .hero h1{
    font-size:52px;
  }

  section{
    padding:75px 6%;
  }

  .about-grid,
  .contact-container{
    grid-template-columns:1fr;
    gap:45px;
  }

  .stats{
    gap:25px;
  }

  .menu-grid{
    grid-template-columns:1fr;
  }

  .gallery-grid{
    grid-template-columns:1fr 1fr;
    grid-template-rows:200px 200px;
  }

  .gallery-item:first-child{
    grid-column:span 2;
    grid-row:span 1;
  }

  .review-grid{
    grid-template-columns:1fr;
  }

}

@media(max-width:500px){

  .hero h1{
    font-size:45px;
  }

  .gallery-grid{
    grid-template-columns:1fr;
    grid-template-rows:auto;
  }

  .gallery-item:first-child{
    grid-column:auto;
  }

  .gallery-item{
    height:230px;
  }

  .stats{
    flex-wrap:wrap;
  }

}
</style>
</head>

<body>

<!-- NAVIGATION -->

<nav>

  <a href="#" class="logo">
    <span class="logo-circle">M</span>

    <span class="logo-text">
      Chez La Mama
      <small>Restaurant</small>
    </span>
  </a>

  <div class="nav-links" id="navLinks">
    <a href="#about">À propos</a>
    <a href="#menu">Menu</a>
    <a href="#gallery">Galerie</a>
    <a href="#reviews">Avis</a>
    <a href="#contact">Contact</a>
    <a class="nav-btn" href="#contact">Réserver</a>
  </div>

  <div class="menu-btn" onclick="toggleMenu()">☰</div>

</nav>


<!-- HERO -->

<section class="hero" id="home">

  <div class="hero-bg"></div>

  <div class="hero-content">

    <div class="eyebrow">
      CUISINE · FAMILLE · CONVIVIALITÉ
    </div>

    <h1>
      Le goût de la maison,
      <br>
      <em>servi avec amour.</em>
    </h1>

    <p class="hero-description">
      Une adresse chaleureuse à Menzel Abderrahmane
      pour partager une cuisine généreuse et de bons moments.
    </p>

    <div class="hero-buttons">

      <a href="#menu" class="btn btn-primary">
        Découvrir le menu
      </a>

      <a href="tel:+21624377292" class="btn btn-outline">
        ☎ 24 377 292
      </a>

    </div>

    <div class="rating">
      <span class="stars">★★★★★</span>
      <b>4.1</b> · 8 avis Google
    </div>

  </div>

</section>


<!-- ABOUT -->

<section id="about" class="about">

  <div class="about-grid">

    <div class="about-text">

      <div class="section-label">
        NOTRE MAISON
      </div>

      <h2 class="section-title">
        Simplement bon.
        <br>
        <em>Simplement Mama.</em>
      </h2>

      <p>
        Chez La Mama, on vient pour manger,
        mais on reste pour l'ambiance.
      </p>

      <p class="muted">
        Un restaurant de quartier pensé pour les repas
        sans chichi : des plats savoureux, une atmosphère
        accueillante et cette sensation agréable d'être
        reçu comme à la maison.
      </p>

      <div class="stats">

        <div class="stat">
          <strong>4.1</strong>
          <span>Note Google</span>
        </div>

        <div class="stat">
          <strong>8+</strong>
          <span>Avis clients</span>
        </div>

        <div class="stat">
          <strong>1–10 DT</strong>
          <span>Budget indicatif</span>
        </div>

      </div>

    </div>

    <div class="about-photo"></div>

  </div>

</section>


<!-- MENU -->

<section class="menu-section" id="menu">

  <div class="menu-container">

    <div class="section-label">
      À TABLE
    </div>

    <h2 class="section-title">
      Notre <em>carte</em>
    </h2>

    <p class="menu-intro">
      Découvrez quelques catégories proposées par
      Chez La Mama. Les plats et prix peuvent être
      remplacés par votre vraie carte.
    </p>

    <div class="menu-grid">

      <div class="menu-item">

        <div>
          <h3>Plats de la maison</h3>
          <p>
            Spécialités préparées avec soin.
          </p>
        </div>

        <div class="price">—</div>

      </div>


      <div class="menu-item">

        <div>
          <h3>Spécialité du jour</h3>
          <p>
            Le plat du jour selon les produits disponibles.
          </p>
        </div>

        <div class="price">—</div>

      </div>


      <div class="menu-item">

        <div>
          <h3>Accompagnements</h3>
          <p>
            Ajoutez ici les accompagnements.
          </p>
        </div>

        <div class="price">—</div>

      </div>


      <div class="menu-item">

        <div>
          <h3>Boissons</h3>
          <p>
            Ajoutez ici les boissons disponibles.
          </p>
        </div>

        <div class="price">—</div>

      </div>

    </div>

  </div>

</section>


<!-- GALLERY -->

<section class="gallery" id="gallery">

  <div class="section-label">
    EN IMAGES
  </div>

  <h2 class="section-title">
    L'univers <em>La Mama</em>
  </h2>

  <div class="gallery-grid">

    <div class="gallery-item">
      <img src="https://lh3.googleusercontent.com/grass-cs/ACvplmOvWTByhbMxzpiCpz...=w426-h240-k-no">
    </div>

    <div class="gallery-item">
      <img src="https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Qv0KuAnBWr-V1EmJYYJH_bH1auKgigBpyt7ngX9g0T4PoAIjva6FJLyfkaVDuzPuDvRJWh6smWQ7MBUuwPf0fa-zzpV6gP-s0pq93pjj63Y417wCjWtFKk72f0VoM9xCeJqzdPCNT96Es=w529-h298-k-no">
    </div>

    <div class="gallery-item">
      <img src="https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SkXMBaJWnAVx5lNHk5FFxpya0OaMDnkeJ8qzq6Cl4UH3ALzoyUBMsOhtU2f_l3FvD_ddVh3rbCy1kD5b3cBw2tDWWeT3W1Q_fXLt8DprqMAHxpdq6Y-N75r-e1y6DP8anSEi8qZCuWOZb-=w529-h298-k-no">
    </div>

  </div>

</section>


<!-- REVIEWS -->

<section class="reviews" id="reviews">

  <div class="section-label">
    ILS EN PARLENT
  </div>

  <h2 class="section-title">
    Ce que disent <em>nos clients</em>
  </h2>

  <div class="review-grid">

    <article class="review">

      <div class="stars">★★★★★</div>

      <p>
        “Plats savoureux et accueil chaleureux
        je recommande”
      </p>

      <strong>
        Firas Ferchichi
      </strong>

      <small>
        Client
      </small>

    </article>


    <article class="review">

      <div class="stars">★★★★★</div>

      <p>
        “Good !”
      </p>

      <strong>
        Baraket Amen
      </strong>

      <small>
        Client
      </small>

    </article>


    <article class="review">

      <div class="stars">★★★★★</div>

      <p>
        “Bonne bouffe 👌”
      </p>

      <strong>
        Sourour Ammar
      </strong>

      <small>
        Client
      </small>

    </article>

  </div>

</section>


<!-- CONTACT -->

<section class="contact" id="contact">

  <div class="contact-container">

    <div>

      <div class="section-label">
        NOUS TROUVER
      </div>

      <h2 class="section-title">
        On vous garde
        <br>
        une <em>place.</em>
      </h2>

      <p class="muted">
        Pour une question, une réservation ou simplement
        pour découvrir le restaurant, contactez-nous.
      </p>

      <div class="hero-buttons">

        <a
          class="btn btn-primary"
          href="https://www.google.com/maps/search/?api=1&query=Restaurant%20Chez%20La%20Mama%2C%206VP7%2B67P%2C%20Menzel%20Abderrahmane%2C%20Tunisia"
          target="_blank"
        >
          📍 Google Maps
        </a>

      </div>

    </div>


    <div class="contact-info">

      <a
        href="tel:+21624377292"
        class="contact-card"
      >

        <span>
          Téléphone
        </span>

        <strong>
          24 377 292
        </strong>

      </a>


      <a
        href="https://wa.me/21624377292"
        target="_blank"
        class="contact-card"
      >

        <span>
          WhatsApp
        </span>

        <strong>
          Écrire sur WhatsApp →
        </strong>

      </a>


      <div class="contact-card">

        <span>
          Adresse
        </span>

        <strong>
          6VP7+67P, Menzel Abderrahmane
        </strong>

      </div>

    </div>

  </div>

</section>


<!-- FOOTER -->

<footer>

  © 2026 Chez La Mama ·
  <a href="#home">
    Restaurant Menzel Abderrahmane
  </a>

</footer>


<!-- WHATSAPP -->

<a
  href="https://wa.me/21624377292"
  target="_blank"
  class="whatsapp"
>
  ◉
</a>


<script>

function toggleMenu(){

  document
    .getElementById("navLinks")
    .classList
    .toggle("active");

}

</script>

</body>
</html>
