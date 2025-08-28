<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Coelho Auto Peças - Auto Elétrica</title>
  <style>
    :root {
      --azul: #004AAD;
      --amarelo: #FFD700;
      --cinza: #f4f4f4;
      --preto: #222;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: var(--cinza);
      color: var(--preto);
      line-height: 1.6;
    }

    header {
      background: var(--azul);
      color: #fff;
      padding: 25px 20px;
      text-align: center;
      border-bottom: 5px solid var(--amarelo);
    }
    header h1 {
      margin-bottom: 5px;
      font-size: 2.2rem;
    }
    nav ul {
      list-style: none;
      display: flex;
      justify-content: center;
      gap: 25px;
      margin-top: 15px;
    }
    nav a {
      color: var(--amarelo);
      text-decoration: none;
      font-weight: bold;
      transition: color .3s;
    }
    nav a:hover {
      color: #fff;
    }

    .hero {
      background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.6)),
                  url("https://images.unsplash.com/photo-1601933470116-8b36aa0f53c9?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80") no-repeat center/cover;
      color: #fff;
      text-align: center;
      padding: 120px 20px;
    }
    .hero h2 {
      font-size: 2.5rem;
      margin-bottom: 10px;
      color: var(--amarelo);
    }
    .hero p {
      font-size: 1.3rem;
    }

    section {
      padding: 50px 20px;
      max-width: 1100px;
      margin: auto;
    }
    section h2 {
      text-align: center;
      margin-bottom: 25px;
      font-size: 2rem;
      color: var(--azul);
      border-bottom: 3px solid var(--amarelo);
      display: inline-block;
      padding-bottom: 5px;
    }

    #sobre p {
      max-width: 800px;
      margin: auto;
      text-align: center;
      font-size: 1.1rem;
    }

    .services, .pecas {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }
    .card {
      background: #fff;
      border-radius: 8px;
      padding: 25px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      text-align: center;
      border-top: 5px solid var(--amarelo);
      transition: transform .3s;
    }
    .card:hover {
      transform: translateY(-5px);
    }
    .card h3 {
      margin-bottom: 10px;
      color: var(--azul);
    }

    #contato p {
      text-align: center;
      font-size: 1.1rem;
      margin: 10px 0;
    }

    footer {
      background: var(--azul);
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 20px;
      border-top: 5px solid var(--amarelo);
    }

    /* Botões flutuantes */
    .social-buttons {
      position: fixed;
      bottom: 20px;
      right: 20px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .social-buttons a {
      background: var(--amarelo);
      color: var(--azul);
      padding: 12px 16px;
      border-radius: 50%;
      font-weight: bold;
      text-align: center;
      text-decoration: none;
      font-size: 1.2rem;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
      transition: transform .3s, background .3s;
    }
    .social-buttons a:hover {
      background: var(--azul);
      color: #fff;
      transform: scale(1.1);
    }
  </style>
</head>
<body>
  <header>
    <h1>Coelho Auto Peças</h1>
    <p>Especialista em Auto Elétrica e Peças Automotivas</p>
    <nav>
      <ul>
        <li><a href="#sobre">Sobre</a></li>
        <li><a href="#servicos">Serviços</a></li>
        <li><a href="#pecas">Peças</a></li>
        <li><a href="#contato">Contato</a></li>
      </ul>
    </nav>
  </header>

  <section class="hero">
    <h2>Energia e Confiança para o seu veículo</h2>
    <p>Mais de 10 anos de experiência em auto elétrica e peças automotivas.</p>
  </section>

  <section id="sobre">
    <h2>Sobre Nós</h2>
    <p>
      A <strong>Coelho Auto Peças</strong> é referência em <em>auto elétrica e peças automotivas</em> na região.
      Trabalhamos com diagnóstico avançado, peças de qualidade e atendimento especializado.
      Nosso objetivo é garantir a segurança e o bom desempenho do seu veículo, sempre com transparência
      e confiança.
    </p>
  </section>

  <section id="servicos">
    <h2>Nossos Serviços</h2>
    <div class="services">
      <div class="card">
        <h3>Auto Elétrica</h3>
        <p>Reparo e manutenção de alternadores, motores de partida, injeção eletrônica, sistema de iluminação e muito mais.</p>
      </div>
      <div class="card">
        <h3>Venda de Peças</h3>
        <p>Peças originais e paralelas de alta qualidade, com garantia e procedência. Temos baterias, cabos, lâmpadas e acessórios.</p>
      </div>
      <div class="card">
        <h3>Instalações</h3>
        <p>Instalação de alarmes, som automotivo, rastreadores, iluminação especial e outros equipamentos eletrônicos.</p>
      </div>
      <div class="card">
        <h3>Atendimento Rápido</h3>
        <p>Equipe treinada para resolver problemas elétricos de forma ágil e eficiente, sem deixar você na mão.</p>
      </div>
    </div>
  </section>

  <section id="pecas">
    <h2>Peças de Auto Elétrica</h2>
    <div class="pecas">
      <div class="card"><h3>Induzidos</h3><p>Induzidos para motores de partida de veículos nacionais e importados.</p></div>
      <div class="card"><h3>Baterias</h3><p>Ampla variedade para carros de passeio, utilitários, caminhonetes e SUVs.</p></div>
      <div class="card"><h3>Porta Escovas</h3><p>Modelos para alternadores e motores de partida de diferentes anos e marcas.</p></div>
      <div class="card"><h3>Alternadores</h3><p>Compatíveis com carros populares, utilitários e caminhonetes.</p></div>
      <div class="card"><h3>Motores de Partida</h3><p>Peças para veículos nacionais e importados.</p></div>
      <div class="card"><h3>Lâmpadas Automotivas</h3><p>Faróis, lanternas, luz interna e kits LED.</p></div>
      <div class="card"><h3>Módulos de Injeção</h3><p>Unidades eletrônicas para veículos de diversos anos.</p></div>
      <div class="card"><h3>Cabos e Chicotes</h3><p>Cabos de vela, chicotes elétricos e conectores.</p></div>
      <div class="card"><h3>Relés e Fusíveis</h3><p>Reposição para veículos de todos os anos.</p></div>
      <div class="card"><h3>Carros Antigos</h3><p>Peças especiais para veículos clássicos e colecionáveis.</p></div>
    </div>
  </section>

  <section id="contato">
    <h2>Fale Conosco</h2>
    <p>📍 Endereço: Estrada de São Vicente - Araruama/RJ</p>
    <p>📞 Telefones: (22) 99215-6200 | (22) 99830-0026</p>
    <p>✉️ Email: kayquemendes58@gmail.com</p>
    <p>🕒 Horário: Seg a Sex - 08h às 18h | Sáb - 08h às 13h</p>
    <p style="text-align:center; margin-top:15px;">
      <a href="https://wa.me/5522992156200?text=Olá,+gostaria+de+um+orçamento+para+meu+veículo." 
         style="background: #25D366; color:#fff; padding:12px 20px; border-radius:5px; text-decoration:none; font-weight:bold;">
         💬 Pedir Orçamento no WhatsApp
      </a>
    </p>
  </section>

  <footer>
    <p>&copy; 2025 Coelho Auto Peças - Todos os direitos reservados</p>
  </footer>

  <!-- Botões flutuantes -->
  <div class="social-buttons">
    <a href="https://wa.me/5522992156200?text=Olá,+gostaria+de+um+orçamento+para+meu+veículo." target="_blank">📱</a>
    <a href="https://instagram.com/seuinsta" target="_blank">📷</a>
  </div>
</body>
</html>
