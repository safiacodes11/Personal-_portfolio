# Personal-_portfolio
"My personal portfolio website created using HTML and CSS"🤍


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Safia | Portfolio 💙</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #f5f9ff;
      color: #333;
    }

    header {
      background: linear-gradient(to right, #4facfe, #00f2fe);
      color: white;
      text-align: center;
      padding: 60px 20px;
    }

    header h1 {
      font-size: 2.5rem;
      margin: 10px 0;
    }

    header p {
      font-size: 1.2rem;
    }

    section {
      padding: 50px 20px;
      max-width: 900px;
      margin: auto;
    }

    h2 {
      color: #4facfe;
      border-left: 5px solid #00f2fe;
      padding-left: 10px;
    }

    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
      padding: 20px;
      text-align: center;
      transition: transform 0.3s ease;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    footer {
      text-align: center;
      background: #4facfe;
      color: white;
      padding: 20px;
      margin-top: 40px;
    }

    a {
      color: #00c6ff;
      text-decoration: none;
    }
  </style>
</head>
<body>

  <header>
    <h1>Hi, I'm Safia 👋</h1>
    <p>💻 Aspiring Software Engineer | Frontend Developer | Tech Learner</p>
  </header>

  <section>
    <h2>About Me</h2>
    <p>I'm a 2nd-year student learning Software Engineering. I love creating beautiful, modern websites and exploring new coding technologies. My goal is to become a full-stack developer and inspire others to start coding! 💙</p>
  </section>

  <section>
    <h2>My Projects</h2>
    <div class="projects">
      <div class="card">
        <h3>🌈 Aesthetic Login Page</h3>
        <p>Designed a simple and beautiful login page using HTML and CSS.</p>
        <a href="#">View Project</a>
      </div>
      <div class="card">
        <h3>📖 Quote Generator</h3>
        <p>A fun page that shows random motivational quotes.</p>
        <a href="#">View Project</a>
      </div>
      <div class="card">
        <h3>🎨 Portfolio Website</h3>
        <p>This is my personal portfolio showcasing my work and skills.</p>
        <a href="#">View Project</a>
      </div>
    </div>
  </section>

  <section>
    <h2>Contact Me</h2>
    <p>📧 Email: <a href="mailto:safiacodes@gmail.com">safiacodes@gmail.com</a></p>
    <p>🌐 GitHub: <a href="https://github.com/safiacodes11">github.com/safiacodes11</a></p>
  </section>

  <footer>
    <p>Made with 💙 by Safia Codes | © 2025</p>
  </footer>

</body>
</html>
