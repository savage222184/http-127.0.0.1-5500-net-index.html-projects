<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Savage Dev | Web Developer & Designer</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Poppins", sans-serif;
    }

    body {
      background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
      color: #fff;
      overflow-x: hidden;
    }

    /* Navbar */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1.5rem 8%;
      position: fixed;
      width: 100%;
      top: 0;
      z-index: 100;
      background: rgba(0, 0, 0, 0.6);
      backdrop-filter: blur(10px);
    }

    .logo {
      font-size: 1.8rem;
      font-weight: 700;
      color: #ffcc70;
    }

    .nav-links {
      display: flex;
      gap: 2rem;
      list-style: none;
    }

    .nav-links a {
      color: #fff;
      text-decoration: none;
      transition: 0.3s;
      font-weight: 500;
    }

    .nav-links a:hover {
      color: #ffcc70;
    }

    /* Hero Section */
    .hero {
      height: 100vh;
      background: url('https://images.unsplash.com/photo-1581276879432-15ce6b3f2e94?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: #fff;
      padding: 0 2rem;
      position: relative;
    }

    .hero::after {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.5);
      z-index: 0;
    }

    .hero-content {
      z-index: 1;
      animation: fadeIn 2s ease;
    }

    .hero h2 {
      font-size: 3rem;
      margin-bottom: 1rem;
      background: linear-gradient(to right, #ffcc70, #ff8177);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero p {
      font-size: 1.3rem;
      margin-bottom: 1.5rem;
    }

    .btn {
      display: inline-block;
      background: linear-gradient(to right, #ff8177, #ffcc70);
      color: #000;
      padding: 10px 25px;
      border-radius: 30px;
      font-weight: bold;
      text-decoration: none;
      transition: 0.3s;
    }

    .btn:hover {
      transform: scale(1.1);
      background: linear-gradient(to right, #ffcc70, #ff8177);
    }

    /* About Section */
    .about {
      padding: 6rem 8%;
      text-align: center;
      background: #1b1b2f;
    }

    .about h2 {
      color: #ffcc70;
      font-size: 2.3rem;
      margin-bottom: 1rem;
    }

    .about p {
      max-width: 700px;
      margin: 0 auto;
      line-height: 1.8;
      color: #ddd;
    }

    /* Projects */
    .projects {
      padding: 6rem 8%;
      text-align: center;
      background: #16213e;
    }

    .projects h2 {
      color: #ff8177;
      margin-bottom: 2rem;
      font-size: 2.3rem;
    }

    .project-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 2rem;
    }

    .project-card {
      background: #1b1b2f;
      border-radius: 15px;
      overflow: hidden;
      transition: transform 0.3s, box-shadow 0.3s;
    }

    .project-card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .project-card h3 {
      color: #ffcc70;
      margin: 1rem 0 0.5rem;
    }

    .project-card p {
      padding: 0 1rem 1.5rem;
      color: #ccc;
    }

    .project-card:hover {
      transform: translateY(-10px);
      box-shadow: 0 10px 25px rgba(255, 129, 119, 0.4);
    }

    /* Contact */
    .contact {
      padding: 6rem 8%;
      background: linear-gradient(135deg, #ff8177, #ffcc70);
      text-align: center;
      color: #000;
    }

    .contact h2 {
      font-size: 2.3rem;
      margin-bottom: 1rem;
    }

    .contact p {
      margin-bottom: 2rem;
    }

    footer {
      background: #000;
      text-align: center;
      padding: 1.5rem 0;
      color: #aaa;
      font-size: 0.9rem;
    }

    /* Floating WhatsApp Button */
    .whatsapp-float {
      position: fixed;
      width: 60px;
      height: 60px;
      bottom: 30px;
      right: 30px;
      background-color: #25d366;
      color: #fff;
      border-radius: 50%;
      text-align: center;
      font-size: 30px;
      z-index: 100;
      box-shadow: 0 4px 15px rgba(0,0,0,0.3);
      transition: 0.3s;
    }

    .whatsapp-float:hover {
      transform: scale(1.1);
      background-color: #1ebe57;
    }

    .whatsapp-float i {
      margin-top: 15px;
    }

    /* Animations */
    @keyframes fadeIn {
      0% { opacity: 0; transform: translateY(20px); }
      100% { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 768px) {
      .hero h2 { font-size: 2rem; }
      .about, .projects, .contact { padding: 4rem 5%; }
    }
  </style>

  <!-- Font Awesome for WhatsApp Icon -->
  <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>

  <!-- Navbar -->
  <nav>
    <h1 class="logo">Savage Dev</h1>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- Hero -->
  <section class="hero">
    <div class="hero-content">
      <h2>Hey, I'm Savage</h2>
      <p>Creative <strong>Web Developer</strong> & <strong>Graphic Designer</strong></p>
      <a href="#projects" class="btn">See My Work</a>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="about">
    <h2>About Me</h2>
    <p>
      I’m a creative designer and developer passionate about crafting beautiful, functional, and user-friendly websites.  
      I combine my design eye and coding skill to deliver stunning digital experiences.  
      Tools I use include HTML, CSS, JavaScript, Figma, and Photoshop.
    </p>
  </section>

  <!-- Projects -->
  <section id="projects" class="projects">
    <h2>My Work</h2>
    <div class="project-grid">
      <div class="project-card">
        <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80" alt="Web Project">
        <h3>Business Website</h3>
        <p>Responsive business site with elegant animations and clean UI.</p>
      </div>

      <div class="project-card">
        <img src="https://images.unsplash.com/photo-1616627981373-d15f3b9dd1cb?auto=format&fit=crop&w=800&q=80" alt="Graphic Design">
        <h3>Brand Identity Design</h3>
        <p>Logo and branding design for startups using Photoshop and Illustrator.</p>
      </div>

      <div class="project-card">
        <img src="https://images.unsplash.com/photo-1600172454519-7454b598b5c1?auto=format&fit=crop&w=800&q=80" alt="UI Design">
        <h3>App UI Design</h3>
        <p>Figma-based UI design for mobile apps with a modern interface.</p>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="contact">
    <h2>Let's Work Together</h2>
    <p>Got a project or an idea? Let’s bring it to life! 💡</p>

    <!-- WhatsApp Button -->
    <a href="https://wa.me/2348148074614" class="btn" target="_blank">
      💬 Chat with Me on WhatsApp
    </a>
  </section>

  <!-- Floating WhatsApp Icon -->
  <a href="https://wa.me/2348148074614" class="whatsapp-float" target="_blank" title="Chat on WhatsApp">
    <i class="fab fa-whatsapp"></i>
  </a>

  <!-- Footer -->
  <footer>
    <p>© 2025 Savage Dev | Built with 💖 and creativity</p>
  </footer>

</body>
</html>
