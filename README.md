# Mj-website-
<!DOCTYPE html>
<html>
<head>
    <title>Michael Jordan | GOAT Legacy</title>

    <style>
        html {
            scroll-behavior: smooth;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #0a0a0a;
            color: white;
        }

        /* HERO */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.9)),
            url("https://upload.wikimedia.org/wikipedia/commons/a/ae/Michael_Jordan_in_2014.jpg");
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .hero h1 {
            font-size: 60px;
            margin: 0;
            animation: fadeIn 2s ease-in-out;
        }

        .hero p {
            font-size: 20px;
            opacity: 0.8;
        }

        .btn {
            margin-top: 20px;
            padding: 12px 20px;
            background: red;
            color: white;
            text-decoration: none;
            font-weight: bold;
            border-radius: 8px;
        }

        /* NAV */
        nav {
            position: sticky;
            top: 0;
            background: black;
            padding: 10px;
            text-align: center;
            border-bottom: 1px solid #222;
        }

        nav a {
            color: white;
            margin: 10px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: red;
        }

        section {
            padding: 60px 20px;
        }

        h2 {
            color: red;
            font-size: 32px;
        }

        .grid {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }

        img {
            width: 300px;
            height: 200px;
            object-fit: cover;
            border-radius: 12px;
            transition: 0.3s;
            border: 2px solid #222;
        }

        img:hover {
            transform: scale(1.05);
        }

        ul {
            line-height: 1.8;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>

<body>

<!-- HERO -->
<div class="hero" id="home">
    <h1>MICHAEL JORDAN 🐐</h1>
    <p>The Greatest Basketball Player of All Time</p>

    <a class="btn" href="#career">Explore Career ↓</a>

    <p style="margin-top:15px;">
         [oai_citation:0‡youtube.com](https://www.youtube.com/results?search_query=michael+jordan+highlights&utm_source=chatgpt.com)
    </p>
</div>

<!-- NAV -->
<nav>
    <a href="#career">Career</a>
    <a href="#dunks">Dunks</a>
    <a href="#jordans">Air Jordans</a>
    <a href="#achievements">Achievements</a>
    <a href="#gallery">Gallery</a>
</nav>

<!-- CAREER -->
<section id="career">
    <h2>🏆 Career</h2>
    <p>
        Michael Jordan dominated the NBA with the Chicago Bulls, winning 6 championships
        and becoming the face of global basketball culture.
    </p>

    <div class="grid">
        <img src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Michael_Jordan_in_1997.jpg">
        <img src="https://upload.wikimedia.org/wikipedia/commons/8/88/Michael_Jordan_1987.jpg">
    </div>
</section>

<!-- DUNKS -->
<section id="dunks">
    <h2>🔥 Iconic Dunks</h2>
    <p>
        Jordan was known for insane hang-time, clutch finishes, and legendary highlight plays.
    </p>

    <div class="grid">
        <img src="https://upload.wikimedia.org/wikipedia/commons/8/88/Michael_Jordan_1987.jpg">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6f/Michael_Jordan_wizards.jpg">
    </div>
</section>

<!-- AIR JORDAN -->
<section id="jordans">
    <h2>👟 Air Jordan Legacy</h2>
    <p>
        The Air Jordan sneaker line became one of the biggest fashion and sports brands in history.
    </p>

    <div class="grid">
        <img src="https://upload.wikimedia.org/wikipedia/commons/3/3e/Air_Jordan_1.jpg">
        <img src="https://upload.wikimedia.org/wikipedia/commons/5/5c/Air_Jordan_11.jpg">
    </div>
</section>

<!-- ACHIEVEMENTS -->
<section id="achievements">
    <h2>🏅 Achievements</h2>
    <ul>
        <li>6× NBA Champion</li>
        <li>5× NBA MVP</li>
        <li>14× All-Star</li>
        <li>10× Scoring Champion</li>
        <li>NBA Hall of Fame</li>
    </ul>
</section>

<!-- GALLERY -->
<section id="gallery">
    <h2>📸 Gallery</h2>

    <div class="grid">
        <img src="https://upload.wikimedia.org/wikipedia/commons/a/ae/Michael_Jordan_in_2014.jpg">
        <img src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Michael_Jordan_in_1997.jpg">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6f/Michael_Jordan_wizards.jpg">
        <img src="https://upload.wikimedia.org/wikipedia/commons/3/3e/Air_Jordan_1.jpg">
    </div>
</section>

</body>
</html>




