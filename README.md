# Achados do Dia
Bem-vindo ao repositório **Achados do Dia**!    Este projeto contém um **site de achados e promoções**, ideal para divulgar produtos de afiliados, incluindo:   - Produtos de fitness, eletrónica, casa e moda   - Achados baratos do AliExpress e Temu   - Produtos premium da Amazon, Worten e Decathlon entre outras
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Achados do Dia</title>
  <style>
    body {
      font-family: Bodoni 72, sans-serif;
      margin: 0;
      padding: 0;
      background: #f9f9f9;
      color: #333;
    }
    header {
      background: #222;
      color: white;
      padding: 20px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background: #444;
      padding: 10px;
    }
    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }
    nav a:hover {
      color: #ff6600;
    }
    .section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }
    .section h2 {
      text-align: center;
      margin-bottom: 20px;
    }
    .about {
      text-align: center;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .product {
      background: white;
      border-radius: 10px;
      padding: 15px;
      text-align: center;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }
    .product img {
      max-width: 100%;
      border-radius: 10px;
    }
    .btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 15px;
      background: #ff6600;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      font-weight: bold;
    }
    .social {
      text-align: center;
    }
    .social a {
      margin: 0 10px;
      text-decoration: none;
      font-size: 20px;
      color: #444;
    }
    .social a:hover {
      color: #ff6600;
    }
    .contact {
      text-align: center;
    }
    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <!-- Cabeçalho -->
  <header>
    <h1>Achados do Dia</h1>
    <p>Ofertas incríveis, dicas e produtos selecionados para você!</p>
  </header>

  <!-- Menu -->
  <nav>
    <a href="#sobre">Sobre Mim</a>
    <a href="#produtos">Produtos</a>
    <a href="#redes">Redes Sociais</a>
    <a href="#contato">Contato</a>
  </nav>

  <!-- Sobre Mim -->
  <section id="sobre" class="section about">
    <h2>Sobre Mim</h2>
    <p>Olá! 👋 Eu sou o Bruno, apaixonado por encontrar os melhores achados na internet. 
       Aqui compartilho desde promoções acessíveis até produtos premium, sempre com links de afiliado 
       para você aproveitar descontos e praticidade. 🚀</p>
  </section>

  <!-- Produtos -->
  <section id="produtos" class="section">
    <h2>Produtos em Destaque</h2>
    <div class="products">
      <div class="product">
        <img src="https://picsum.photos/250/150?1" alt="Produto 1">
        <h3>Bicicleta Ergométrica</h3>
        <p>Ideal para treinar em casa e manter a forma.</p>
        <a href="#" class="btn">Ver na Loja</a>
      </div>
      <div class="product">
        <img src="https://picsum.photos/250/150?2" alt="Produto 2">
        <h3>Fones Bluetooth</h3>
        <p>Qualidade de som surpreendente por menos de 15€.</p>
        <a href="#" class="btn">Ver na Loja</a>
      </div>
      <div class="product">
        <img src="https://picsum.photos/250/150?3" alt="Produto 3">
        <h3>Mini Projetor</h3>
        <p>Transforma qualquer lugar em cinema.</p>
        <a href="#" class="btn">Ver na Loja</a>
      </div>
    </div>
  </section>
    <!-- Redes sociais -->
  <section id="redes" class="section social">
  <h2>Minhas Redes</h2>
  <p>Siga-me para mais dicas e achados exclusivos!</p>
  <a href="https://instagram.com/Saudavelem20dias" target="_blank">📸 Instagram</a>
  <a href="https://tiktok.com/@saudavelem20dias" target="_blank">🎵 TikTok</a>
  <a href="https://youtube.com/@teuperfil" target="_blank">▶️ YouTube</a>
</section>


  <!-- Contato -->
  <section id="contato" class="section contact">
    <h2>Contato</h2>
    <p>Tem alguma dúvida ou parceria? Entre em contato comigo!</p>
    <p>Email: <a href="mailto:bmc24102011@gmail.com">bmc24102011@gmail.com</a></p>
  </section>

  <!-- Link para WhatsApp -->
  <p>
    📱 <a href="https://wa.me/5535988897798" target="_blank">
      Enviar mensagem no WhatsApp
    </a>
  </p>
</section>

  <!-- Rodapé -->
  <footer>
    <p>© 2025 Achados do Dia | Criado com ❤️</p>
  </footer>

</body>
</html>
