<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Prime Car Locadora</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/feather-icons/dist/feather.min.js"></script>
  <style>
    /* Reset básico */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Montserrat', sans-serif;
      background-color: #f9fafb;
      color: #333;
      line-height: 1.6;
    }
    /* Variáveis de cor */
    :root {
      --primary: #1e3a8a;
      --secondary: #2563eb;
      --accent: #ef4444;
      --gray-light: #f3f4f6;
      --gray-medium: #6b7280;
      --gray-dark: #374151;
      --white: #ffffff;
    }
    /* Container */
    .container { max-width: 1200px; margin: 0 auto; padding: 0 1rem; }
    img { max-width: 100%; height: auto; }
    a { text-decoration: none; color: inherit; }
    /* Header */
    header {
      background: var(--white);
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      position: sticky;
      top: 0;
      z-index: 1000;
      padding: 1rem 0;
    }
    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .logo {
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--primary);
      letter-spacing: 2px;
    }
    nav ul {
      list-style: none;
      display: flex;
      gap: 1.5rem;
    }
    nav a {
      font-weight: 600;
      color: var(--gray-dark);
      padding: 0.5rem 1rem;
      border-radius: 4px;
      transition: background 0.3s, color 0.3s;
    }
    nav a:hover, nav a:focus {
      background: var(--secondary);
      color: var(--white);
    }
    .btn-reserve {
      background: var(--secondary);
      color: var(--white);
      padding: 0.5rem 1.5rem;
      border: none;
      border-radius: 25px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.3s;
    }
    .btn-reserve:hover, .btn-reserve:focus {
      background: var(--primary);
    }
    /* Menu Mobile */
    .menu-toggle {
      display: none;
      flex-direction: column;
      cursor: pointer;
    }
    .menu-toggle span {
      height: 3px;
      width: 25px;
      background: var(--primary);
      margin: 3px 0;
      border-radius: 2px;
      transition: 0.3s;
    }
    @media (max-width: 768px) {
      nav ul { flex-direction: column; position: absolute; background: var(--white); top: 100%; right: 0; width: 200px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); display: none; }
      nav ul.open { display: flex; }
      nav a { padding: 0.75rem 1rem; }
      .menu-toggle { display: flex; }
      .nav-container { position: relative; }
      .menu-toggle.open span:nth-child(1) { transform: rotate(-45deg) translate(-5px, 5px); }
      .menu-toggle.open span:nth-child(2) { opacity: 0; }
      .menu-toggle.open span:nth-child(3) { transform: rotate(45deg) translate(-5px, -5px); }
    }
    /* Hero */
    .hero {
      position: relative;
      height: 80vh;
      display: flex;
      align-items: center;
      background: url('https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/3037e2e6-69fe-4c5f-ac92-72ab6dade302.png') center/cover no-repeat;
      color: var(--white);
      text-shadow: 0 2px 8px rgba(0,0,0,0.7);
    }
    .hero::after {
      content: '';
      position: absolute;
      inset: 0;
      background: rgba(30, 58, 138, 0.5);
    }
    .hero-content {
      position: relative;
      z-index: 1;
      max-width: 600px;
      text-align: center;
    }
    .hero-content h1 { font-size: 3rem; font-weight: 700; margin-bottom: 1rem; }
    .hero-content p { font-size: 1.2rem; margin-bottom: 2rem; }
    .hero-content .cta-btn {
      background: var(--secondary);
      color: var(--white);
      padding: 0.8rem 2rem;
      border: none;
      border-radius: 30px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.3s;
    }
    .hero-content .cta-btn:hover, .hero-content .cta-btn:focus { background: var(--primary); }
    /* About */
    #about { padding: 4rem 0; background: var(--white); }
    #about .content { display: flex; flex-wrap: wrap; gap: 2rem; align-items: center; }
    #about .text { flex: 1 1 400px; }
    #about .text h2 { font-size: 2.5rem; color: var(--primary); margin-bottom: 1rem; }
    #about .text p { font-size: 1.1rem; color: var(--gray-dark); }
    #about .image { flex: 1 1 400px; }
    #about .image img { border-radius: 10px; box-shadow: 0 8px 20px rgba(0,0,0,0.1); }
    /* Vehicles */
    #vehicles { padding: 4rem 0; background: var(--gray-light); }
    #vehicles h2 { text-align: center; font-size: 2.5rem; color: var(--primary); margin-bottom: 2rem; }
    .filters { display: flex; justify-content: center; gap: 1rem; margin-bottom: 2rem; flex-wrap: wrap; }
    .filters button {
      background: var(--white);
      border: 2px solid var(--secondary);
      color: var(--secondary);
      padding: 0.5rem 1rem;
      border-radius: 25px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.3s;
    }
    .filters button.active, .filters button:hover { background: var(--secondary); color: var(--white); }
    .vehicle-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem; }
    .vehicle-card {
      background: var(--white);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 6px 15px rgba(0,0,0,0.1);
      transition: transform 0.3s, box-shadow 0.3s;
      cursor: pointer;
    }
    .vehicle-card:hover { transform: translateY(-5px); box-shadow: 0 10px 25px rgba(0,0,0,0.15); }
    .vehicle-card img { height: 200px; object-fit: cover; }
    .vehicle-info { padding: 1rem; }
    .vehicle-info h3 { color: var(--primary); margin-bottom: 0.5rem; }
    .vehicle-info p { color: var(--gray-medium); margin-bottom: 1rem; }
    .vehicle-info .features { display: flex; gap: 0.5rem; margin-bottom: 1rem; }
    .vehicle-info .features i { color: var(--secondary); }
    .vehicle-info .price { font-weight: 700; color: var(--accent); margin-bottom: 1rem; }
    .vehicle-info button { background: var(--secondary); color: var(--white); border: none; padding: 0.5rem 1rem; border-radius: 25px; font-weight: 600; cursor: pointer; transition: background 0.3s; }
    .vehicle-info button:hover { background: var(--primary); }
    /* Services */
    #services { padding: 4rem 0; background: var(--white); }
    #services h2 { text-align: center; font-size: 2.5rem; color: var(--primary); margin-bottom: 2rem; }
    .services-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; }
    .service-item { background: var(--gray-light); border-radius: 12px; padding: 2rem; text-align: center; box-shadow: 0 6px 15px rgba(0,0,0,0.05); transition: background 0.3s; }
    .service-item:hover { background: var(--secondary); color: var(--white); }
    .service-item i { font-size: 2.5rem; color: var(--secondary); margin-bottom: 1rem; }
    .service-item:hover i { color: var(--white); }
    .service-item h3 { margin-bottom: 0.5rem; }
    .service-item p { }
    /* Testimonials */
    #testimonials { padding: 4rem 0; background: var(--gray-light); }
    #testimonials h2 { text-align: center; font-size: 2.5rem; color: var(--primary); margin-bottom: 2rem; }
    .testimonial-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem; }
    .testimonial-card { background: var(--white); border-radius: 12px; padding: 2rem; box-shadow: 0 6px 15px rgba(0,0,0,0.1); }
    .testimonial-card q { position: relative; font-style: italic; color: var(--gray-dark); margin-bottom: 1rem; }
    .testimonial-card .author { font-weight: 700; color: var(--primary); text-align: right; }
    /* Contact */
    #contact { padding: 4rem 0; background: var(--white); }
    #contact h2 { text-align: center; font-size: 2.5rem; color: var(--primary); margin-bottom: 2rem; }
    .contact-content { display: flex; flex-wrap: wrap; gap: 2rem; justify-content: center; }
    .contact-info { flex: 1 1 300px; max-width: 400px; }
    .contact-info h3 { color: var(--secondary); margin-bottom: 1rem; }
    .contact-info .info-item { display: flex; align-items: center; gap: 0.5rem; margin-bottom: 1rem; }
    .contact-info i { color: var(--secondary); }
    .contact-form { flex: 1 1 300px; max-width: 450px; background: var(--gray-light); padding: 2rem; border-radius: 12px; box-shadow: 0 6px 15px rgba(0,0,0,0.05); }
    .contact-form label { display: block; margin-bottom: 0.5rem; font-weight: 600; color: var(--primary); }
    .contact-form input, .contact-form textarea { width: 100%; padding: 0.8rem; margin-bottom: 1rem; border: 2px solid var(--gray-medium); border-radius: 6px; font-family: inherit; transition: border 0.3s; }
    .contact-form input:focus, .contact-form textarea:focus { border-color: var(--secondary); }
    .contact-form textarea { resize: vertical; min-height: 120px; }
    .contact-form button { background: var(--secondary); color: var(--white); border: none; padding: 0.8rem 2rem; border-radius: 30px; font-weight: 600; cursor: pointer; transition: background 0.3s; }
    .contact-form button:hover { background: var(--primary); }
    #map { width: 100%; height: 300px; border: none; border-radius: 12px; box-shadow: 0 6px 15px rgba(0,0,0,0.1); margin-top: 2rem; }
    /* Footer */
    footer { background: var(--primary); color: var(--white); padding: 2rem 0; }
    footer .content { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 1rem; }
    footer .logo { font-size: 1.5rem; font-weight: 700; letter-spacing: 2px; }
    footer nav ul { display: flex; gap: 1.5rem; }
    footer a { color: var(--white); font-weight: 600; transition: color 0.3s; }
    footer a:hover, footer a:focus { color: var(--accent); }
    .social-icons { display: flex; gap: 1rem; }
    footer .copyright { margin-top: 1rem; text-align: center; font-size: 0.9rem; color: #d1d5db; }
  </style>
</head>
<body>
  <header id="navbar">
    <div class="container nav-container">
      <div class="logo">Prime Car</div>
      <nav>
        <ul id="nav-links">
          <li><a href="#about">Sobre Nós</a></li>
          <li><a href="#vehicles">Veículos</a></li>
          <li><a href="#services">Serviços</a></li>
          <li><a href="#contact">Contato</a></li>
        </ul>
        <button class="btn-reserve" onclick="scrollToSection('#contact')">Reservar Agora</button>
      </nav>
      <div class="menu-toggle" onclick="toggleMenu()">
        <span></span>
        <span></span>
        <span></span>
      </div>
    </div>
  </header>

  <section class="hero" id="home">
    <div class="container hero-content">
      <h1>Alugue o Carro Perfeito para Sua Jornada</h1>
      <p>Descubra uma locadora confiável com veículos de ponta e serviço excepcional.</p>
      <button class="cta-btn" onclick="scrollToSection('#vehicles')">Ver Veículos</button>
    </div>
  </section>

  <section id="about">
    <div class="container content">
      <div class="text">
        <h2>Sobre Nós</h2>
        <p>Somos a Prime Car Locadora, dedicados a proporcionar experiências de locação de veículos memoráveis. Com sede em uma cidade vibrante, oferecemos uma frota diversificada, desde econômicos até luxuosos, com foco em segurança, conforto e sustentabilidade. Nossa equipe é apaixonada por viagens e comprometida em atender cada cliente com personalizado e eficiência.</p>
      </div>
      <div class="image">
        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/ddb33062-855c-4548-92a4-c53292721289.png" alt="Equipe da Prime Car trabalhando em um escritório moderno com carros estacionados ao fundo, em uma atmosfera profissional e acolhedora" />
      </div>
    </div>
  </section>

  <section id="vehicles">
    <div class="container">
      <h2>Nossos Veículos</h2>
      <div class="filters">
        <button class="active" data-filter="all">Todos</button>
        <button data-filter="economico">Econômico</button>
        <button data-filter="suv">SUV</button>
        <button data-filter="luxo">Luxo</button>
      </div>
      <div class="vehicle-cards" id="vehicle-cards">
        <div class="vehicle-card" data-category="economico">
          <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/1528acbf-7f5d-42b9-a7fb-98c65fc76bbf.png" alt="Carro sedan compacto azul em uma estrada urbana ensolarada, com detalhes aerodinâmicos e faróis modernos" />
          <div class="vehicle-info">
            <h3>Toyota Corolla</h3>
            <p>Carro econômico, perfeito para viagens curtas com eficiência de combustível.</p>
            <div class="features">
              <i data-feather="users"></i> 5 passageiros
              <i data-feather="settings"></i> Automático
              <i data-feather="droplet"></i> Ar Condicionado
            </div>
            <div class="price">R$ 80/dia</div>
            <button onclick="alert('Reserva solicitada!')">Reservar</button>
          </div>
        </div>
        <div class="vehicle-card" data-category="suv">
          <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/07e20d63-b9e8-455e-81b2-37e3a40a2371.png" alt="SUV branco todo-terreno estacionado em uma trilha de montanha com capacidade para aventuras off-road" />
          <div class="vehicle-info">
            <h3>Jeep Renegade</h3>
            <p>Ideal para aventuras, com tração 4x4 e espaço para família.</p>
            <div class="features">
              <i data-feather="users"></i> 5 passageiros
              <i data-feather="settings"></i> Manual
              <i data-feather="droplet"></i> Ar Condicionado
            </div>
            <div class="price">R$ 120/dia</div>
            <button onclick="alert('Reserva solicitada!')">Reservar</button>
          </div>
        </div>
        <div class="vehicle-card" data-category="luxo">
          <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/5017f4c1-9419-4a15-a5e5-398d5adb96e4.png" alt="Carro de luxo preto esportivo com linhas elegantes e janelas tintadas, em uma garagem sofisticada" />
          <div class="vehicle-info">
            <h3>BMW 3 Series</h3>
            <p>Para momentos especiais, com conforto premium e tecnologia avançada.</p>
            <div class="features">
              <i data-feather="users"></i> 5 passageiros
              <i data-feather="settings"></i> Automático
              <i data-feather="droplet"></i> Ar Condicionado
              <i data-feather="wifi"></i> Wi-Fi
            </div>
            <div class="price">R$ 200/dia</div>
            <button onclick="alert('Reserva solicitada!')">Reservar</button>
          </div>
        </div>
        <!-- Adicionar mais cards similares para mais opções -->
      </div>
    </div>
  </section>

  <section id="services">
    <div class="container">
      <h2>Nossos Serviços</h2>
      <div class="services-list">
        <div class="service-item">
          <i data-feather="truck"></i>
          <h3>Entrega em Domicílio</h3>
          <p>Pedimos o veículo diretamente em sua porta, sem preocupações.</p>
        </div>
        <div class="service-item">
          <i data-feather="shield"></i>
          <h3>Seguro Completo</h3>
          <p>Proteção total para você e o veículo durante a locação.</p>
        </div>
        <div class="service-item">
          <i data-feather="clock"></i>
          <h3>Atendimento 24/7</h3>
          <p>Suporte disponível a qualquer hora, para emergências e dúvidas.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="testimonials">
    <div class="container">
      <h2>Depoimentos</h2>
      <div class="testimonial-cards">
        <div class="testimonial-card">
          <q>Excelente serviço! O carro estava impecável e o atendimento foi incrível.</q>
          <div class="author">- João Silva</div>
        </div>
        <div class="testimonial-card">
          <q>Recomendo a todos. Preços justos e sem burocracias.</q>
          <div class="author">- Maria Oliveira</div>
        </div>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="container">
      <h2>Entre em Contato</h2>
      <div class="contact-content">
        <div class="contact-info">
          <h3>Informações</h3>
          <div class="info-item">
            <i data-feather="phone"></i>
            <span>(62) 9 9981-0559</span>
          </div>
          <div class="info-item">
            <i data-feather="mail"></i>
            <span>contato@primecar.com</span>
          </div>
          <div class="info-item">
            <i data-feather="map-pin"></i>
            <span>av dario vieira, 370, Goiania, go</span>
          </div>
          <iframe id="map" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3657.0!2d-46.6333!3d-23.5500!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMjPCsDMzJzAwLjAiUyA0NsKwMzcnNTguMCJX!5e0!3m2!1sen!2sbr!4v0!5m2!1sen!2sbr" allowfullscreen="" loading="lazy"></iframe>
        </div>
        <form class="contact-form" onsubmit="handleFormSubmission(event)">
          <label for="name">Nome</label>
          <input type="text" id="name" required>
          <label for="email">E-mail</label>
          <input type="email" id="email" required>
          <label for="message">Mensagem</label>
          <textarea id="message" required></textarea>
          <button type="submit">Enviar</button>
        </form>
      </div>
    </div>
  </section>

  <footer>
    <div class="container content">
      <div class="logo">alves Car</div>
      <nav>
        <ul>
          <li><a href="#about">Sobre Nós</a></li>
          <li><a href="#vehicles">Veículos</a></li>
          <li><a href="#contact">Contato</a></li>
        </ul>
      </nav>
      <div class="social-icons">
        <a href="#"><i data-feather="facebook"></i></a>
        <a href="#"><i data-feather="instagram"></i></a>
        <a href="#"><i data-feather="twitter"></i></a>
      </div>
      <div class="copyright">©  @yfgalves. Todos os direitos reservados.</div>
    </div>
  </footer>

  <script>
    // Initialize Feather Icons
    feather.replace();

    // Toggle mobile menu
    function toggleMenu() {
      const menu = document.querySelector('nav ul');
      menu.classList.toggle('open');
      document.querySelector('.menu-toggle').classList.toggle('open');
    }

    // Smooth scroll to section
    function scrollToSection(sectionId) {
      document.querySelector(sectionId).scrollIntoView({ behavior: 'smooth' });
    }

    // Vehicle filter
    const filters = document.querySelectorAll('.filters button');
    const cards = document.querySelectorAll('.vehicle-card');
    filters.forEach(filter => {
      filter.addEventListener('click', () => {
        filters.forEach(btn => btn.classList.remove('active'));
        filter.classList.add('active');
        const category = filter.dataset.filter;
        cards.forEach(card => {
          if (category === 'all' || card.dataset.category === category) {
            card.style.display = 'block';
          } else {
            card.style.display = 'none';
          }
        });
      });
    });

    // Handle form submission
    function handleFormSubmission(event) {
      event.preventDefault();
      alert('Obrigado por entrar em contato! Sua mensagem foi enviada.');
      event.target.reset();
    }
  </script>
</body>
</html>
</content>
</create_file>
