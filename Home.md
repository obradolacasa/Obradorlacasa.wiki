<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Obrador La Casa – Dulces Navideños</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background-color: #fffaf4;
      color: #4b2e05;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #d4a373;
      color: white;
      text-align: center;
      padding: 25px 10px;
      font-size: 2em;
      letter-spacing: 1px;
    }
    section {
      max-width: 1100px;
      margin: 40px auto;
      padding: 20px;
      background: #fff;
      border-radius: 15px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    h2 {
      color: #8b4513;
      border-bottom: 2px solid #e6b17e;
      padding-bottom: 8px;
    }
    .productos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 25px;
      margin-top: 25px;
    }
    .producto {
      background: #fff8f0;
      border-radius: 12px;
      padding: 15px;
      text-align: center;
      transition: transform 0.3s ease;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    .producto:hover {
      transform: translateY(-5px);
    }
    .producto img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 10px;
    }
    .precio {
      font-weight: bold;
      color: #b5651d;
      margin-top: 8px;
    }
    .mosaico {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 5px;
    }
    footer {
      background-color: #d4a373;
      color: white;
      text-align: center;
      padding: 20px;
      font-size: 0.9em;
    }
    .contacto {
      text-align: center;
      margin-top: 40px;
      font-size: 1.1em;
      background: #fff8f0;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .contacto a {
      color: #8b4513;
      font-weight: bold;
      text-decoration: none;
    }
    .contacto a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>
  <header>🍪 Obrador La Casa – Dulces Navideños 🍪</header>

  <section>
    <h2>Dulces Tradicionales</h2>
    <div class="productos">
      <div class="producto">
        <img src="https://newluxbrand.com/recetas/wp-content/uploads/2022/12/Diciembre22_V1400_polvorones_03.jpg" alt="Polvorones Mata Nado">
        <h3>Polvorones Mata Nado</h3>
        <p>Caja 6u – <span class="precio">5,50 €</span><br>Caja 12u – <span class="precio">10,00 €</span></p>
      </div>
      <div class="producto">
        <img src="https://www.javirecetas.com/wp-content/uploads/2021/12/mantecados-de-almendra-600x900.jpg" alt="Mantecados">
        <h3>Mantecados</h3>
        <p>Caja 6u – <span class="precio">5,00 €</span><br>Caja 12u – <span class="precio">9,50 €</span></p>
      </div>
      <div class="producto">
        <img src="https://imag.bonviveur.com/nevaditos.jpg" alt="Nevaditos">
        <h3>Nevaditos</h3>
        <p>Caja 6u – <span class="precio">6,00 €</span><br>Caja 12u – <span class="precio">11,50 €</span></p>
      </div>
      <div class="producto">
        <img src="https://www.aromasdemedina.com/wp-content/uploads/2020/08/Marquesas.jpg" alt="Marquesas">
        <h3>Marquesas</h3>
        <p>Caja 4u – <span class="precio">5,50 €</span><br>Caja 8u – <span class="precio">10,00 €</span></p>
      </div>
    </div>
  </section>

  <section>
    <h2>Packs Especiales</h2>
    <div class="productos">
      <div class="producto">
        <div class="mosaico">
          <img src="https://newluxbrand.com/recetas/wp-content/uploads/2022/12/Diciembre22_V1400_polvorones_03.jpg" alt="Polvorones">
          <img src="https://www.javirecetas.com/wp-content/uploads/2021/12/mantecados-de-almendra-600x900.jpg" alt="Mantecados">
          <img src="https://imag.bonviveur.com/nevaditos.jpg" alt="Nevaditos">
        </div>
        <h3>Pack Dulce Navidad</h3>
        <p>6 Polvorones + 6 Mantecados + 4 Nevaditos</p>
        <p class="precio">15,00 €</p>
      </div>

      <div class="producto">
        <div class="mosaico">
          <img src="https://newluxbrand.com/recetas/wp-content/uploads/2022/12/Diciembre22_V1400_polvorones_03.jpg" alt="Polvorones">
          <img src="https://www.javirecetas.com/wp-content/uploads/2021/12/mantecados-de-almendra-600x900.jpg" alt="Mantecados">
          <img src="https://imag.bonviveur.com/nevaditos.jpg" alt="Nevaditos">
          <img src="https://www.aromasdemedina.com/wp-content/uploads/2020/08/Marquesas.jpg" alt="Marquesas">
        </div>
        <h3>Pack Premium La Casa</h3>
        <p>Caja surtida con 24 unidades variadas: polvorones, mantecados, nevaditos y marquesas</p>
        <p class="precio">30,00 €</p>
      </div>
    </div>
  </section>

  <section class="contacto">
    <h2>📩 Pedidos y Contacto</h2>
    <p>Para pedidos o consultas, escribe a <a href="mailto:obradorlacasa@gmail.com">obradorlacasa@gmail.com</a></p>
    <p>Te responderemos con todo el cariño de <strong>Obrador La Casa</strong> 💛</p>
  </section>

  <footer>© 2025 Obrador La Casa · Elaboración artesanal con cariño desde Valencia 🎄</footer>
</body>
</html>

