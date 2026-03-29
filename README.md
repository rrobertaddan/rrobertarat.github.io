# rrobertarat.github.io
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EIS CAFE DOLOMITI</title>
  <style>
    /* RESET CSS */
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }

    body { background: #fefcf9; color: #333; line-height: 1.6; }

    header { background: #f2c94c; padding: 20px; text-align: center; }
    header h1 { font-size: 2rem; }

    nav ul { list-style: none; display: flex; justify-content: center; gap: 20px; }
    nav a { text-decoration: none; color: #333; font-weight: bold; }
    nav a:hover { color: #d35400; }

    .hero { background: #ffe6b3; padding: 60px 20px; text-align: center; }
    .hero h2 { font-size: 2rem; margin-bottom: 20px; }

    .section { padding: 40px 20px; max-width: 1200px; margin: auto; }

    .products { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }
    .product-card { background: #fff8f0; padding: 20px; border-radius: 10px; text-align: center; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }

    .product-card img { width: 100%; border-radius: 10px; margin-bottom: 15px; }
    .product-card h3 { margin-bottom: 10px; }
    .product-card p { font-size: 0.9rem; color: #555; }

    footer { background: #f2c94c; padding: 20px; text-align: center; margin-top: 40px; }

    /* Responsive */
    @media(max-width: 600px){
      nav ul { flex-direction: column; gap: 10px; }
      .hero h2 { font-size: 1.5rem; }
    }
  </style>
</head>
<body>

<header>
  <h1>EIS CAFE DOLOMITI</h1>
  <nav>
    <ul>
      <li><a href="#about">Chi Siamo</a></li>
      <li><a href="#products">Gelato</a></li>
      <li><a href="#contact">Contatti</a></li>
    </ul>
  </nav>
</header>

<section class="hero">
  <h2>Il miglior gelato artigianale delle Dolomiti</h2>
  <p>Gusto autentico, ingredienti freschi e amore per la tradizione.</p>
</section>

<section id="about" class="section">
  <h2>Chi Siamo</h2>
  <p>EIS CAFE DOLOMITI nasce dalla passione per il gelato artigianale. Usiamo solo ingredienti freschi e locali per garantire qualità e sapore in ogni cucchiaio.</p>
</section>

<section id="products" class="section">
  <h2>Il Nostro Gelato</h2>
  <div class="products">
    <div class="product-card">
      <img src="https://via.placeholder.com/300x200.png?text=Gelato+1" alt="Gelato 1">
      <h3>Vaniglia delle Dolomiti</h3>
      <p>Classico e cremoso, con vaniglia naturale.</p>
    </div>
    <div class="product-card">
      <img src="https://via.placeholder.com/300x200.png?text=Gelato+2" alt="Gelato 2">
      <h3>Cioccolato Fondente</h3>
      <p>Gusto intenso e irresistibile per i veri amanti del cioccolato.</p>
    </div>
    <div class="product-card">
      <img src="https://via.placeholder.com/300x200.png?text=Gelato+3" alt="Gelato 3">
      <h3>Frutti di Bosco</h3>
      <p>Fresco e fruttato, preparato con frutta di stagione.</p>
    </div>
  </div>
</section>

<section id="contact" class="section">
  <h2>Contattaci</h2>
  <p>Email: info@eiscafedolomiti.it | Telefono: +39 123 456789</p>
</section>

<footer>
  <p>© 2026 EIS CAFE DOLOMITI. Tutti i diritti riservati.</p>
</footer>

<script>
  // Script per scroll dolce
  document.querySelectorAll('nav a').forEach(link => {
    link.addEventListener('click', function(e){
      e.preventDefault();
      document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
    });
  });
</script>

</body>
</html>
