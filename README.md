<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Elegant Jewellery Shop</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #fff8f5;
        }

        header {
            background-color: #b76e79;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: #333;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 10px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: #b76e79;
        }

        .hero {
            text-align: center;
            padding: 30px;
        }

        .hero img {
            width: 80%;
            max-width: 600px;
            border-radius: 10px;
        }

        .products {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            padding: 20px;
        }

        .card {
            background-color: white;
            width: 250px;
            margin: 15px;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            text-align: center;
        }

        .card img {
            width: 100%;
            border-radius: 10px;
        }

        .card h3 {
            margin: 10px 0;
        }

        footer {
            background-color: #b76e79;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>Elegant Jewellery</h1>
    <p>Shine with Style ✨</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Collection</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</nav>

<section class="hero">
    <h2>Our Latest Collection</h2>
    <img src="https://images.unsplash.com/photo-1617038220319-276d3cfab638" alt="Jewellery">
</section>

<section class="products">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1585386959984-a4155223f88b" alt="Necklace">
        <h3>Gold Necklace</h3>
        <p>₹5,999</p>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1600185365483-26d7a4cc7519" alt="Ring">
        <h3>Diamond Ring</h3>
        <p>₹9,999</p>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f" alt="Earrings">
        <h3>Elegant Earrings</h3>
        <p>₹2,499</p>
    </div>

</section>

<footer>
    <p>© 2026 Elegant Jewellery Shop | Designed by You 💖</p>
</footer>

</body>
</html>
