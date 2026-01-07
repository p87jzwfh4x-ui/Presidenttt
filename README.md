<!DOCTYPE html>
<html lang="bs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PresiDent | Medicinske uniforme</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Segoe UI', Tahoma, sans-serif;
    background: #f5f9fc;
    color: #333;
    line-height: 1.6;
}

header {
    background: #0d6efd;
    color: white;
    padding: 20px 50px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    display: flex;
    align-items: center;
    gap: 15px;
}

.logo svg {
    width: 55px;
    fill: white;
}

nav a {
    color: white;
    margin-left: 25px;
    text-decoration: none;
    font-weight: 600;
}

.hero {
    background: linear-gradient(rgba(13,110,253,0.85), rgba(13,110,253,0.85)),
    url('https://images.unsplash.com/photo-1588776814546-1ffcf47267a5') center/cover;
    color: white;
    text-align: center;
    padding: 120px 20px;
}

.hero h1 {
    font-size: 48px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 20px;
    max-width: 700px;
    margin: auto;
}

.btn {
    display: inline-block;
    margin-top: 30px;
    background: white;
    color: #0d6efd;
    padding: 14px 35px;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
}

.section {
    padding: 80px 50px;
    max-width: 1200px;
    margin: auto;
}

.section h2 {
    text-align: center;
    font-size: 36px;
    margin-bottom: 50px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 30px;
}

.card {
    background: white;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.08);
    text-align: center;
}

.card h3 {
    margin-bottom: 15px;
    color: #0d6efd;
}

.products img {
    width: 100%;
    border-radius: 10px;
    margin-bottom: 15px;
}

.about {
    background: white;
    border-radius: 12px;
    padding: 50px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.08);
}

.contact {
    text-align: center;
}

.contact p {
    font-size: 18px;
    margin-bottom: 10px;
}

footer {
    background: #0d6efd;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 80px;
}

@media(max-width: 768px) {
    header {
        flex-direction: column;
        gap: 15px;
    }
    .hero h1 {
        font-size: 36px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">
        <svg viewBox="0 0 64 64">
            <path d="M32 2C20 2 10 10 10 22c0 10 6 18 6 28 0 6 4 10 8 10 4 0 6-4 6-8 0-4 2-6 2-6s2 2 2 6c0 4 2 8 6 8 4 0 8-4 8-10 0-10 6-18 6-28C54 10 44 2 32 2z"/>
        </svg>
        <h2>PresiDent</h2>
    </div>
    <nav>
        <a href="#ponuda">Ponuda</a>
        <a href="#onama">O nama</a>
        <a href="#kontakt">Kontakt</a>
    </nav>
</header>

<section class="hero">
    <h1>Profesionalne medicinske uniforme</h1>
    <p>
        Specijalizovani za stomatologe, doktore i medicinsko osoblje.
        Kvalitet, udobnost i moderan izgled – PresiDent.
    </p>
    <a href="#ponuda" class="btn">Pogledaj uniforme</a>
</section>

<section id="ponuda" class="section">
    <h2>Naša ponuda</h2>
    <div class="grid products">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1600959907703-125ba1374a12">
            <h3>Dentalna uniforma</h3>
            <p>Idealna za stomatologe i asistente.</p>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1580281657521-7b35a9a8e7cb">
            <h3>Medicinski scrubs</h3>
            <p>Udobni, prozračni i moderni.</p>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1584515933487-779824d29309">
            <h3>Premium linija</h3>
            <p>Za klinike koje žele vrhunski izgled.</p>
        </div>
    </div>
</section>

<section class="section">
    <h2>Zašto PresiDent?</h2>
    <div class="grid">
        <div class="card">
            <h3>Vrhunski materijali</h3>
            <p>Otporni na pranje, ugodni za nošenje.</p>
        </div>
        <div class="card">
            <h3>Moderan dizajn</h3>
            <p>Profesionalan izgled za savremene ordinacije.</p>
        </div>
        <div class="card">
            <h3>Dentalni fokus</h3>
            <p>Brend posvećen stomatološkoj profesiji.</p>
        </div>
    </div>
</section>

<section id="onama" class="section">
    <h2>O nama</h2>
    <div class="about">
        <p>
            PresiDent je brend medicinskih uniformi fokusiran na kvalitet,
            funkcionalnost i estetiku. Naše uniforme su dizajnirane da
            zadovolje potrebe stomatologa i medicinskog osoblja u svakodnevnom radu.
        </p>
    </div>
</section>

<section id="kontakt" class="section contact">
    <h2>Kontakt</h2>
    <p>📧 info@president-uniforme.com</p>
    <p>📞 +387 61 000 000</p>
    <p>📍 Bosna i Hercegovina</p>
</section>

<footer>
    <p>&copy; 2026 PresiDent – Medicinske uniforme</p>
</footer>

</body>
</html>
