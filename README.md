# ak.github.io
for sample 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Royal Pharmacy Tollgate</title>
  <meta name="description" content="Royal Pharmacy Tollgate – Trusted pharmacy in Tiruchirappalli. Open till 11 PM. Delivery available." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #0f766e;
      --secondary: #ecfeff;
      --dark: #0f172a;
      --gray: #475569;
      --light: #f8fafc;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Inter', sans-serif;
    }

    body {
      background: var(--light);
      color: var(--dark);
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, var(--primary), #14b8a6);
      color: white;
      padding: 3rem 1.5rem;
      text-align: center;
    }

    header h1 {
      font-size: 2.2rem;
      margin-bottom: 0.5rem;
    }

    header p {
      font-size: 1.1rem;
      opacity: 0.95;
    }

    section {
      padding: 3rem 1.5rem;
      max-width: 1100px;
      margin: auto;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 2rem;
    }

    .card {
      background: white;
      padding: 2rem;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
    }

    .card h3 {
      margin-bottom: 0.75rem;
      color: var(--primary);
    }

    .badge {
      display: inline-block;
      background: #dcfce7;
      color: #166534;
      padding: 0.3rem 0.7rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
    }

    .btn {
      display: inline-block;
      margin-top: 1rem;
      padding: 0.75rem 1.4rem;
      background: var(--primary);
      color: white;
      border-radius: 999px;
      text-decoration: none;
      font-weight: 600;
    }

    .btn.secondary {
      background: white;
      color: var(--primary);
      border: 2px solid var(--primary);
    }

    footer {
      background: #020617;
      color: #cbd5f5;
      text-align: center;
      padding: 2rem 1.5rem;
    }

    footer p {
      font-size: 0.9rem;
    }

    iframe {
      width: 100%;
      height: 300px;
      border: 0;
      border-radius: 16px;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 1.8rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <span class="badge">⭐ 4.7 Google Rating</span>
    <h1>Royal Pharmacy Tollgate</h1>
    <p>Your trusted neighborhood pharmacy in Tiruchirappalli</p>
    <a class="btn" href="tel:04314504414">Call Now</a>
    <a class="btn secondary" href="https://maps.google.com/?q=Royal+Pharmacy+Tollgate" target="_blank">Get Directions</a>
  </header>

  <section>
    <div class="grid">
      <div class="card">
        <h3>🕒 Working Hours</h3>
        <p><strong>Open Daily</strong></p>
        <p>⏰ 8:00 AM – 11:00 PM</p>
        <p>🚚 Delivery available till 9:00 PM</p>
      </div>
      <div class="card">
        <h3>📍 Address</h3>
        <p>Menaka Towers, 1, Complex</p>
        <p>Lalgudi Rd, No 1 Tollgate</p>
        <p>Tiruchirappalli, Tamil Nadu 621126</p>
      </div>
      <div class="card">
        <h3>💊 Our Services</h3>
        <ul style="padding-left: 1.2rem;">
          <li>Prescription Medicines</li>
          <li>Over-the-Counter Drugs</li>
          <li>Health & Wellness Products</li>
          <li>Home Delivery</li>
        </ul>
      </div>
    </div>
  </section>

  <section>
    <div class="card">
      <h3>📌 Find Us on Map</h3>
      <iframe 
        src="https://www.google.com/maps?q=Royal+Pharmacy+Tollgate&output=embed" 
        loading="lazy">
      </iframe>
    </div>
  </section>

  <footer>
    <p>© 2025 Royal Pharmacy Tollgate</p>
    <p>Phone: 0431 450 4414</p>
  </footer>

</body>
</html>
