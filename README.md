<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mugabe Junior | Portfolio</title>
  <style>
    /* -------------------
       GLOBAL STYLES
    ------------------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
      font-family: "Poppins", sans-serif;
    }

    body {
      background-color: #0e0e10;
      color: #e6e6e6;
      line-height: 1.6;
    }

    a {
      color: #1db954;
      text-decoration: none;
      transition: 0.3s;
    }

    a:hover {
      color: #1aff66;
    }

    h1, h2, h3 {
      color: #ffffff;
    }

    section {
      padding: 80px 12%;
    }

    /* -------------------
       HEADER
    ------------------- */
    header {
      background-color: rgba(15, 15, 15, 0.9);
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 12%;
      z-index: 100;
      backdrop-filter: blur(6px);
    }

    header h1 {
      color: #1db954;
      font-size: 1.6rem;
      letter-spacing: 2px;
    }

    nav a {
      margin-left: 20px;
      font-size: 1rem;
      font-weight: 500;
    }

    nav a:hover {
      color: #1aff66;
    }

    /* -------------------
       HERO SECTION
    ------------------- */
    .hero {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      text-align: center;
      background: linear-gradient(135deg, #101820, #1a1f1f);
    }

    .hero h1 {
      font-size: 3rem;
      margin-bottom: 15px;
    }

    .hero h2 {
      font-weight: 400;
      color: #bbbbbb;
      font-size: 1.2rem;
      margin-bottom: 25px;
    }

    .hero p {
      max-width: 600px;
      margin: 0 auto 30px auto;
      font-size: 1rem;
    }

    .hero a {
      display: inline-block;
      padding: 12px 30px;
      background-color: #1db954;
      color: #000;
      border-radius: 25px;
      font-weight: bold;
      transition: 0.3s;
    }

    .hero a:hover {
      background-color: #17a94e;
    }

    /* -------------------
       ABOUT SECTION
    ------------------- */
    .about {
      background-color: #151515;
    }

    .about h2 {
      margin-bottom: 20px;
      font-size: 2rem;
    }

    .about p {
      max-width: 800px;
      margin-bottom: 20px;
    }

    /* -------------------
       SKILLS SECTION
    ------------------- */
    .skills {
      background-color: #101010;
    }

    .skills h2 {
      margin-bottom: 30px;
      text-align: center;
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 25px;
      text-align: center;
    }

    .skill-box {
      background-color: #1a1a1a;
      padding: 20px;
      border-radius: 10px;
      transition: 0.3s;
    }

    .skill-box:hover {
      background-color: #1db954;
      color: #000;
      transform: translateY(-5px);
    }

    /* -------------------
       PROJECTS SECTION
    ------------------- */
    .projects h2 {
      text-align: center;
      margin-bottom: 40px;
    }

    .project-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }

    .project {
      background-color: #161616;
      border-radius: 10px;
      padding: 20px;
      transition: 0.3s;
    }

    .project:hover {
      transform: scale(1.03);
      background-color: #1db954;
      color: #000;
    }

    .project h3 {
      margin-bottom: 10px;
    }

    /* -------------------
       CONTACT SECTION
    ------------------- */
    .contact {
      background-color: #0f0f0f;
      text-align: center;
    }

    .contact h2 {
      margin-bottom: 20px;
    }

    .contact p {
      margin-bottom: 10px;
    }

    .contact a {
      display: inline-block;
      margin-top: 15px;
      background-color: #1db954;
      color: #000;
      padding: 10px 25px;
      border-radius: 25px;
      transition: 0.3s;
    }

    .contact a:hover {
      background-color: #17a94e;
    }

    /* -------------------
       FOOTER
    ------------------- */
    footer {
      text-align: center;
      background-color: #0a0a0a;
      padding: 20px;
      color: #888;
      font-size: 0.9rem;
    }

    /* -------------------
       RESPONSIVE
    ------------------- */
    @media (max-width: 768px) {
      header h1 {
        font-size: 1.2rem;
      }
      .hero h1 {
        font-size: 2.2rem;
      }
    }
  </style>
</head>
<body>
  <!-- HEADER -->
  <header>
    <h1>Mugabe Junior</h1>
    <nav>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- HERO -->
  <section class="hero" id="home">
    <h1>Hi, I'm Mugabe Junior 👋</h1>
    <h2>Creative Visionary | Software Developer | Digital Innovator</h2>
    <p>Passionate about transforming ideas into impactful digital experiences. I build websites, apps, and solutions that inspire and empower communities.</p>
    <a href="#contact">Let's Connect</a>
  </section>

  <!-- ABOUT -->
  <section class="about" id="about">
    <h2>About Me</h2>
    <p>
      I'm Mugabe Junior, a dedicated software developer and creative problem solver who thrives at the intersection of technology and design. My goal is to create efficient, scalable, and user-friendly solutions that help individuals and organizations achieve their goals.
    </p>
    <p>
      I specialize in full-stack web development, UI/UX design, and cloud technologies. Every project I take on is an opportunity to grow, innovate, and make a difference in the digital landscape.
    </p>
  </section>

  <!-- SKILLS -->
  <section class="skills" id="skills">
    <h2>Technical Skills</h2>
    <div class="skills-grid">
      <div class="skill-box">Python</div>
      <div class="skill-box">JavaScript</div>
      <div class="skill-box">React</div>
      <div class="skill-box">Node.js</div>
      <div class="skill-box">Django</div>
      <div class="skill-box">HTML & CSS</div>
      <div class="skill-box">MySQL</div>
      <div class="skill-box">Figma</div>
      <div class="skill-box">Git & GitHub</div>
      <div class="skill-box">AWS / GCP</div>
    </div>
  </section>

  <!-- PROJECTS -->
  <section class="projects" id="projects">
    <h2>Projects & Highlights</h2>
    <div class="project-grid">
      <div class="project">
        <h3>SmartHealth Tracker</h3>
        <p>A health monitoring app using AI predictions and real-time wearable data.</p>
        <p><strong>Tech:</strong> React Native, Flask, MongoDB</p>
      </div>
      <div class="project">
        <h3>EduLink Learning Portal</h3>
        <p>A learning management system that connects teachers and students seamlessly.</p>
        <p><strong>Tech:</strong> Django, React, PostgreSQL</p>
      </div>
      <div class="project">
        <h3>MyPortfolio v2.0</h3>
        <p>Fully custom personal portfolio with animations and modern UI.</p>
        <p><strong>Tech:</strong> HTML, CSS, JS, GSAP</p>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section class="contact" id="contact">
    <h2>Contact Me</h2>
    <p>Email: <a href="mailto:mugabejunior@example.com">mugabejunior@example.com</a></p>
    <p>LinkedIn: <a href="#">linkedin.com/in/mugabejunior</a></p>
    <p>GitHub: <a href="#">github.com/mugabejunior</a></p>
    <a href="mailto:mugabejunior@example.com">Send a Message</a>
  </section>

  <!-- FOOTER -->
  <footer>
    &copy; 2025 Mugabe Junior. All rights reserved.
  </footer>
</body>
</html>
