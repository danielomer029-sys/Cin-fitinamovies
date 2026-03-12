<!DOCTYPE html><html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ciné Fitina Movies</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#0b0b0b;color:white}
header{display:flex;justify-content:space-between;align-items:center;padding:15px 40px;background:#000;position:sticky;top:0;z-index:1000}
header img{height:50px}
nav a{color:white;margin:0 15px;text-decoration:none;font-weight:bold}
nav a:hover{color:#e50914}
.hero{height:80vh;background:linear-gradient(to bottom,rgba(0,0,0,0.3),rgba(0,0,0,0.95)),url('https://images.unsplash.com/photo-1489599849927-2ee91cede3ba');background-size:cover;background-position:center;display:flex;flex-direction:column;justify-content:center;padding:60px}
.hero h2{font-size:48px;margin-bottom:10px}
.hero p{max-width:500px;color:#ddd}
.hero button{margin-top:20px;padding:12px 25px;border:none;background:#e50914;color:white;font-size:16px;border-radius:5px;cursor:pointer}
.section{padding:50px}
.section h2{margin-bottom:25px}
.movies{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:20px}
.card{background:#1b1b1b;border-radius:10px;overflow:hidden;transition:transform 0.3s}
.card:hover{transform:scale(1.05)}
.card img{width:100%;height:250px;object-fit:cover}
.card p{text-align:center;padding:10px}
.gallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:15px}
.gallery img{width:100%;border-radius:10px}
.team{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:20px}
.member{background:#1b1b1b;padding:20px;border-radius:10px;text-align:center}
.member img{width:100%;border-radius:10px}
.member h3{margin:10px 0 5px}
.member p{color:#bbb}
.contact{max-width:500px;margin:auto}
input,textarea{width:100%;padding:12px;margin:10px 0;border:none;border-radius:6px}
button.send{padding:12px 25px;background:#e50914;color:white;border:none;border-radius:6px;cursor:pointer}
footer{text-align:center;padding:25px;background:black;margin-top:50px;color:#aaa}
.modal{display:none;position:fixed;z-index:2000;left:0;top:0;width:100%;height:100%;background:rgba(0,0,0,0.9);justify-content:center;align-items:center}
.modal-content{background:#111;padding:20px;border-radius:10px;max-width:800px;width:90%}
.close{float:right;font-size:28px;cursor:pointer}
iframe{width:100%;height:400px;border:none}
.whatsapp{position:fixed;bottom:20px;right:20px;background:#25D366;color:white;padding:14px 18px;border-radius:50px;text-decoration:none;font-weight:bold}
</style>
</head>
<body><header>
<img src="logo.png" alt="Ciné Fitina Movies Logo">
<nav>
<a href="#films">Films</a>
<a href="#photos">Photos</a>
<a href="#equipe">Équipe</a>
<a href="#contact">Contact</a>
</nav>
</header><section class="hero">
<h2>Ciné Fitina Movies</h2>
<p>Découvrez les créations et projets à venir de Ciné Fitina Movies. Nos films arrivent bientôt !</p>
<button onclick="openTrailer()">Voir la bande-annonce</button>
</section><section id="films" class="section">
<h2>Projets en cours</h2>
<div class="movies">
<div class="card"><img src="https://images.unsplash.com/photo-1505685296765-3a2736de412f"><p>Film 1 (Bientôt)</p></div>
<div class="card"><img src="https://images.unsplash.com/photo-1517602302552-471fe67acf66"><p>Film 2 (Bientôt)</p></div>
</div>
</section><section id="photos" class="section">
<h2>Galerie</h2>
<div class="gallery">
<img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee">
<img src="https://images.unsplash.com/photo-1492724441997-5dc865305da7">
</div>
</section><section id="equipe" class="section">
<h2>Recrutement</h2>
<p>Nous recherchons actuellement : Acteurs, Réalisateurs, Monteurs et Scénaristes. Rejoignez notre équipe !</p>
</section><section id="contact" class="section">
<h2>Contact</h2>
<div class="contact">
<input type="text" placeholder="Votre nom">
<input type="email" placeholder="Votre email">
<textarea rows="5" placeholder="Votre message"></textarea>
<button class="send">Envoyer</button>
</div>
</section><footer>
<p>© 2026 Ciné Fitina Movies - Tous droits réservés</p>
</footer><div id="trailerModal" class="modal">
<div class="modal-content">
<span class="close" onclick="closeTrailer()">&times;</span>
<iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ"></iframe>
</div>
</div><a class="whatsapp" href="https://wa.me/">WhatsApp</a>

<script>
function openTrailer(){
 document.getElementById('trailerModal').style.display='flex';
}
function closeTrailer(){
 document.getElementById('trailerModal').style.display='none';
}
</script></body>
</html><img width="1024" height="1024" alt="1000487497" src="https://github.com/user-attachments/assets/01728e3e-ccb5-42d5-82bf-2baeff7091fa" />
<img width="1024" height="1024" alt="1000487497" src="https://github.com/user-attachments/assets/d8633c30-3abe-4820-84d8-40f47ac0c7c6" />
