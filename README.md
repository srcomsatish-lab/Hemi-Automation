<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HEMI Automation | Premium Smart Automation</title>
  <meta name="description" content="Premium home and office automation solutions – smart locks, lighting, security & IoT by HEMI Automation." />

  <style>
    :root {
      --brand-primary: #1e40af;      /* Premium blue */
      --brand-secondary: #22c55e;    /* Accent green */
      --brand-dark: #020617;         /* Deep black */
      --brand-light: #f8fafc;        /* Soft white */
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Inter, system-ui, sans-serif;
    }

    body {
      background: var(--brand-light);
      color: #020617;
      line-height: 1.6;
    }

    /* HEADER */
    header {
      background: radial-gradient(circle at top, #1e3a8a, var(--brand-dark));
      color: #fff;
    }

    .container {
      max-width: 1200px;
      margin: auto;
      padding: 28px 24px;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .logo img {
      height: 48px;
    }

    nav a {
      color: #e5e7eb;
      text-decoration: none;
      margin-left: 22px;
      font-weight: 500;
      transition: 0.3s;
    }

    nav a:hover {
      color: #fff;
    }

    /* HERO */
    .hero {
      padding: 110px 24px 130px;
      text-align: center;
    }

    .hero h1 {
      font-size: 52px;
      font-weight: 700;
      margin-bottom: 16px;
    }

    .hero p {
      font-size: 20px;
      opacity: 0.9;
      max-width: 700px;
      margin: auto;
    }

    .btn {
      display: inline-block;
      margin-top: 34px;
      padding: 16px 38px;
      background: linear-gradient(135deg, var(--brand-secondary), #16a34a);
      color: #fff;
      border-radius: 40px;
      text-decoration: none;
      font-weight: 600;
      box-shadow: 0 20px 40px rgba(34,197,94,0.35);
      transition: transform 0.3s;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    /* SECTION */
    section {
      padding: 90px 24px;
    }

    section h2 {
      text-align: center;
      font-size: 38px;
      margin-bottom: 60px;
    }

    /* SERVICES */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 30px;
    }

    .card {
      background: #fff;
      border-radius: 24px;
      padding: 36px 30px;
      box-shadow: 0 30px 60px rgba(2,6,23,0.08);
      transition: 0.4s;
    }

    .card:hover {
      transform: translateY(-6px);
      box-shadow: 0 40px 80px rgba(2,6,23,0.12);
    }

    .card h3 {
      margin-bottom: 12px;
      color: var(--brand-primary);
      font-size: 22px;
    }

    /* ABOUT */
    .about {
      background: linear-gradient(180deg, #ffffff, #eef2ff);
      text-align: center;
    }

    .about p {
      max-width: 820px;
      margin: auto;
      font-size: 18px;
      color: #334155;
    }

    /* CONTACT */
    .contact {
      background: var(--brand-dark);
      color: #e5e7eb;
      text-align: center;
    }

    .contact p {
      margin-top: 12px;
      font-size: 17px;
    }

    footer {
      background: #000000;
      color: #94a3b8;
      text-align: center;
      padding: 22px;
      font-size: 14px;
    }

    @media (max-width: 640px) {
      .hero h1 { font-size: 36px; }
      section h2 { font-size: 30px; }
    }
  </style>
</head>
<body>

<header>
  <div class="container">
    <nav>
      <div class="logo">
        <img src="logo.png" alt="HEMI Automation Logo" />
        <h2>HEMI Automation</h2>
      </div>
      <div>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </div>

  <div class="hero">
    <h1>Home & Industrial Automation</h1>
    <p>Premium automation solutions for smart homes, factories, offices, and commercial spaces.</p>
    <a href="#contact" class="btn">Request Free Site Visit</a>
  </div>
</header>

<section id="services">
  <div class="container">
    <h2>Our Expertise</h2>
    <div class="grid">
      <div class="card">
        <h3>Home Automation</h3>
        <p>Smart lighting, door locks, curtains, climate control & voice automation.</p>
      </div>
      <div class="card">
        <h3>Industrial Automation</h3>
        <p>PLC, sensors, relays, control panels & process automation systems.</p>
      </div>
      <div class="card">
        <h3>Security & Surveillance</h3>
        <p>CCTV, access control, attendance systems & perimeter security.</p>
      </div>
      <div class="card">
        <h3>Commercial Automation</h3>
        <p>Office, showroom & hotel automation for energy efficiency.</p>
      </div>
    </div>
  </div>
</section>

<section id="about" class="about">
  <div class="container">
    <h2>Why HEMI Automation</h2>
    <p>
      HEMI Automation delivers enterprise-grade automation for homes and industries.
      From luxury residences to factories, our solutions improve efficiency, safety, and control.
      Backed by expert installation and long-term support across Tamil Nadu.
    </p>
  </div>
</section>

<section id="contact" class="contact">
  <div class="container">
    <h2>Get in Touch</h2>
    <p>📞 +91 98944 71021</p>
    <p>📍 Tamil Nadu, India</p>
    <p>✉️ hemi.automation@email.com</p>
    <p style="margin-top:20px; opacity:0.8;">Free demo • Free consultation • Premium service</p>
  </div>
</section>

<footer>
  © 2026 HEMI Automation. Premium Smart Living Solutions.
</footer>

</body>
</html>
