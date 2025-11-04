<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Receitas saudáveis e dicas de bem-estar para uma vida mais equilibrada. Blog natural e acolhedor.">
  <title>Receitas & Bem-Estar</title>
  <style>
    /* RESET E ESTILO BÁSICO */
    * {margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif;}
    body {background-color: #f9f7f1; color: #333; scroll-behavior: smooth;}
    a {text-decoration: none; color: inherit;}

    /* CABEÇALHO */
    header {background-color: #a3cfa8; padding: 2rem; text-align: center; color: #fff; position: sticky; top: 0; z-index: 100;}
    header h1 {font-size: 2.5rem; margin-bottom: 0.5rem;}
    header p {font-size: 1.2rem;}

    /* MENU FIXO */
    nav {background-color: #cde1d1; display: flex; justify-content: center; gap: 2rem; padding: 1rem; position: sticky; top: 80px; z-index: 99;}
    nav a {font-weight: bold; color: #2f4f2f; transition: color 0.3s;}
    nav a:hover {color: #fff;}

    /* BOTÃO VOLTAR AO TOPO */
    #topBtn {
      display: none;
      position: fixed;
      bottom: 30px;
      right: 30px;
      z-index: 100;
      background-color: #a3cfa8;
      color: #fff;
      border: none;
      padding: 0.8rem 1rem;
      border-radius: 50px;
      cursor: pointer;
      font-size: 1.2rem;
      box-shadow: 0 4px 6px rgba(0,0,0,0.2);
      transition: background-color 0.3s;
    }
    #topBtn:hover {background-color: #8ab98a;}

    /* SEÇÕES */
    section {padding: 3rem 1rem; max-width: 1200px; margin: 0 auto;}
    h2 {text-align: center; margin-bottom: 2rem; color: #2f4f2f;}

    /* GRID DE POSTS */
    .posts {display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem;}
    .post {background-color: #fff; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 8px rgba(0,0,0,0.1); transition: transform 0.3s;}
    .post:hover {transform: translateY(-5px);}
    .post img {width: 100%; height: 200px; object-fit: cover;}
    .post-content {padding: 1rem;}
    .post-content h3 {margin-bottom: 0.5rem; color: #3f6b3f;}
    .post-content p {font-size: 0.95rem; line-height: 1.5; color: #555;}
    .read-more {display: inline-block; margin-top: 0.5rem; color: #a3cfa8; font-weight: bold;}

    /* RECEITA EM DESTAQUE */
    .highlight {display: flex; flex-direction: column; gap: 1rem; margin-bottom: 3rem; background-color: #e7f3e7; padding: 2rem; border-radius: 12px;}
    .highlight img {border-radius: 12px; height: 300px; object-fit: cover;}
    .highlight h3 {color: #2f4f2f;}

    /* RODAPÉ */
    footer {background-color: #cde1d1; text-align: center; padding: 2rem; margin-top: 3rem; color: #2f4f2f;}
    footer p {font-size: 0.9rem;}

    /* ESPAÇO PARA ANÚNCIOS */
    .ad {background-color: #e0f0df; color: #2f4f2f; text-align: center; padding: 1rem; margin: 2rem 0; border-radius: 8px;}

    /* RESPONSIVO */
    @media(max-width:768px){
      .highlight {flex-direction: column;}
      nav {flex-direction: column; gap: 1rem;}
    }
  </style>
</head>
<body>

  <!-- CABEÇALHO -->
  <header>
    <h1>Receitas & Bem-Estar</h1>
    <p>Dicas saudáveis e receitas deliciosas para o seu dia a dia</p>
  </header>

  <!-- MENU -->
  <nav>
    <a href="#highlight">Destaque</a>
    <a href="#receitas">Receitas</a>
    <a href="#bemestar">Bem-Estar</a>
    <a href="#contato">Contato</a>
  </nav>

  <!-- BOTÃO VOLTAR AO TOPO -->
  <button onclick="topFunction()" id="topBtn" title="Voltar ao topo">↑</button>

  <!-- RECEITA EM DESTAQUE -->
  <section id="highlight">
    <h2>Receita em Destaque</h2>
    <div class="highlight">
      <img src="https://images.unsplash.com/photo-1510626176961-4b77d23c3a62?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&q=80&w=800" alt="Salada colorida">
      <h3>Salada Colorida com Quinoa</h3>
      <p>Uma receita leve e nutritiva com quinoa, legumes frescos e molho cítrico. Perfeita para manter energia e bem-estar ao longo do dia.</p>
      <a class="read-more" href="#">Ler mais</a>
    </div>
    <div class="ad">Seu anúncio aqui (Google AdSense)</div>
  </section>

  <!-- SEÇÃO DE RECEITAS -->
  <section id="receitas">
    <h2>Receitas Saudáveis</h2>
    <div class="posts">
      <div class="post">
        <img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&q=80&w=400" alt="Smoothie verde">
        <div class="post-content">
          <h3>Smoothie Verde Detox</h3>
          <p>Refrescante e cheio de vitaminas, ideal para começar o dia com energia.</p>
          <a class="read-more" href="#">Ler mais</a>
        </div>
      </div>
      <div class="post">
        <img src="https://images.unsplash.com/photo-1523983302384-1b9c83ecbd63?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&q=80&w=400" alt="Tigela de frutas">
        <div class="post-content">
          <h3>Tigela de Frutas Energética</h3>
          <p>Uma combinação deliciosa de frutas, granola e mel para o café da manhã.</p>
          <a class="read-more" href="#">Ler mais</a>
        </div>
      </div>
    </div>
    <div class="ad">Seu anúncio aqui (Google AdSense)</div>
  </section>

  <!-- SEÇÃO DE BEM-ESTAR -->
  <section id="bemestar">
    <h2>Dicas de Bem-Estar</h2>
    <div class="posts">
      <div class="post">
        <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&q=80&w=400" alt="Meditação ao ar livre">
        <div class="post-content">
          <h3>Meditação Diária</h3>
          <p>Como a prática diária de meditação pode reduzir o estresse e aumentar sua energia.</p>
          <a class="read-more" href="#">Ler mais</a>
        </div>
      </div>
      <div class="post">
        <img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&q=80&w=400" alt="Yoga matinal">
        <div class="post-content">
          <h3>Yoga Matinal</h3>
          <p>Rotina simples de yoga para começar o dia com disposição e equilíbrio.</p>
          <a class="read-more" href="#">Ler mais</a>
        </div>
      </div>
    </div>
    <div class="ad">Seu anúncio aqui (Google AdSense)</div>
  </section>

  <!-- RODAPÉ -->
  <footer id="contato">
    <p>&copy; 2025 Receitas & Bem-Estar | Todos os direitos reservados</p>
  </footer>

  <script>
    // Botão voltar ao topo
    let topBtn = document.getElementById("topBtn");
    window.onscroll = function() {scrollFunction()};
    function scrollFunction() {
      if (document.body.scrollTop > 200 || document.documentElement.scrollTop > 200) {
        topBtn.style.display = "block";
      } else {
        topBtn.style.display = "none";
      }
    }
    function topFunction() {
      document.body.scrollTop = 0;
      document.documentElement.scrollTop = 0;
    }
  </script>
</body>
</html>
