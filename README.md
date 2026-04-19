<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Website</title>
  <style>
    /* Reset + base */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    body {
      font-family: system-ui, -apple-system, sans-serif;
      line-height: 1.6;
      color: #222;
      background: #f7f7f8;
    }

    /* Layout */
    header, main, footer {
      max-width: 800px;
      margin: 0 auto;
      padding: 20px;
    }

    header {
      background: #4f46e5;
      color: white;
      text-align: center;
      border-radius: 0 0 12px 12px;
    }

    header h1 {
      margin-bottom: 12px;
      font-size: 1.8rem;
    }

    nav a {
      color: #e0e7ff;
      text-decoration: none;
      margin: 0 8px;
      font-weight: 500;
    }
    
    nav a:hover {
      text-decoration: underline;
    }

    main {
      background: white;
      margin-top: 20px;
      border-radius: 12px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }

    section {
      margin-bottom: 32px;
    }
    
    section:last-child {
      margin-bottom: 0;
    }

    h2 {
      color: #4f46e5;
      margin-bottom: 12px;
      font-size: 1.4rem;
    }

    img {
      max-width: 100%;
      height: auto;
      border-radius: 8px;
      margin: 12px 0;
    }

    ul {
      padding-left: 20px;
    }
    
    li {
      margin-bottom: 6px;
    }

    footer {
      text-align: center;
      color: #666;
      font-size: 0.9rem;
      margin-top: 20px;
    }

    /* Mobile tweaks */
    @media (max-width: 600px) {
      header, main, footer {
        padding: 16px;
      }
      header h1 {
        font-size: 1.5rem;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Welcome to My Website</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section id="home">
      <h2>Home</h2>
      <p>This is a simple website built with HTML + CSS. It’s responsive and works on your phone.</p>
      <img src="https://via.placeholder.com/600x300" alt="Placeholder image">
    </section>

    <section id="about">
      <h2>About</h2>
      <p>I’m learning to build websites. This version adds CSS for layout, color, and mobile styling.</p>
      <ul>
        <li>Clean, modern look</li>
        <li>Mobile friendly</li>
        <li>All in one file</li>
      </ul>
    </section>

    <section id="contact">
      <h2>Contact</h2>
      <p>Email me at: <a href="mailto:you@example.com">you@example.com</a></p>
      <p>Based in Dhaka, Bangladesh</p>
    </section>
  </main>

  <footer>
    <p>© 2026 My Website. Built with HTML + CSS.</p>
  </footer>
</body>
</html>
