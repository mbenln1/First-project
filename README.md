<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Photography Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <nav>
        <h1>My Photography</h1>
        <ul>
            <li><a href="#gallery">Gallery</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<section class="hero">
    <h2>Capture Every Moment</h2>
    <p>Photography Portfolio Website</p>
</section>

<section id="gallery" class="gallery">
    <h2>Gallery</h2>

    <div class="grid">
        <img src="images/photo1.jpg" alt="Photo 1">
        <img src="images/photo2.jpg" alt="Photo 2">
        <img src="images/photo3.jpg" alt="Photo 3">
        <img src="images/photo1.jpg" alt="Photo 4">
        <img src="images/photo2.jpg" alt="Photo 5">
        <img src="images/photo3.jpg" alt="Photo 6">
    </div>
</section>

<section id="about" class="about">
    <h2>About Me</h2>
    <p>
        Saya seorang fotografer yang fokus pada landscape,
        portrait, dan street photography.
    </p>
</section>

<section id="contact" class="contact">
    <h2>Contact</h2>

    <form>
        <input type="text" placeholder="Nama" required>
        <input type="email" placeholder="Email" required>
        <textarea placeholder="Pesan"></textarea>
        <button type="submit">Kirim</button>
    </form>
</section>

<div id="lightbox" class="lightbox">
    <span id="close">&times;</span>
    <img id="lightbox-img">
</div>

<script src="script.js"></script>

</body>
</html>
