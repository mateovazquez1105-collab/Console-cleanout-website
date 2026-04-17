<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Mateo’s Console Clean Out & Repair – Chicago, IL</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --primary: #1e88e5;
      --accent: #00c853;
      --dark: #0b1020;
      --light: #f5f7fb;
      --text: #111827;
      --danger: #ff5252;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #1e293b 0, #020617 55%, #000 100%);
      color: #e5e7eb;
      line-height: 1.6;
    }

    header {
      padding: 2.5rem 1.5rem 3.5rem;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    header::before {
      content: "";
      position: absolute;
      inset: -40%;
      background:
        radial-gradient(circle at 10% 0, rgba(56,189,248,0.25), transparent 55%),
        radial-gradient(circle at 90% 0, rgba(129,140,248,0.25), transparent 55%);
      opacity: 0.9;
      z-index: -1;
    }

    .badge {
      display: inline-block;
      padding: 0.25rem 0.75rem;
      border-radius: 999px;
      background: rgba(15,23,42,0.8);
      border: 1px solid rgba(148,163,184,0.5);
      font-size: 0.8rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 0.75rem;
    }

    h1 {
      font-size: clamp(2.1rem, 4vw, 2.8rem);
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 0.5rem;
    }

    h1 span {
      color: #38bdf8;
    }

    .subhead {
      font-size: 1rem;
      max-width: 32rem;
      margin: 0.5rem auto 1.5rem;
      color: #cbd5f5;
    }

    .highlight-strip {
      display: inline-flex;
      align-items: center;
      gap: 0.75rem;
      padding: 0.6rem 1.1rem;
      border-radius: 999px;
      background: rgba(15,23,42,0.9);
      border: 1px solid rgba(56,189,248,0.5);
      color: #e0f2fe;
      font-size: 0.9rem;
      margin-bottom: 1.75rem;
    }

    .highlight-strip strong {
      color: #22c55e;
    }

    .cta-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.75rem;
      margin-bottom: 1.5rem;
    }

    .btn-primary,
    .btn-ghost {
      border-radius: 999px;
      padding: 0.7rem 1.4rem;
      font-size: 0.95rem;
      font-weight: 600;
      border: 1px solid transparent;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
    }

    .btn-primary {
      background: linear-gradient(135deg, #22c55e, #16a34a);
      color: #022c22;
      box-shadow: 0 12px 30px rgba(34,197,94,0.35);
    }

    .btn-ghost {
      background: rgba(15,23,42,0.9);
      border-color: rgba(148,163,184,0.7);
      color: #e5e7eb;
    }

    .phone-tag {
      font-size: 0.9rem;
      color: #cbd5f5;
    }

    .phone-tag strong {
      color: #facc15;
    }

    main {
      max-width: 1100px;
      margin: 0 auto 3rem;
      padding: 0 1.5rem 3rem;
    }

    section {
      background: rgba(15,23,42,0.96);
      border-radius: 1.25rem;
      border: 1px solid rgba(148,163,184,0.35);
      padding: 1.75rem 1.5rem;
      margin-bottom: 1.5rem;
      box-shadow: 0 18px 40px rgba(15,23,42,0.7);
    }

    section h2 {
      font-size: 1.3rem;
      margin-bottom: 0.75rem;
      color: #e5e7eb;
    }

    section h2 span {
      color: #38bdf8;
    }

    .section-sub {
      font-size: 0.95rem;
      color: #9ca3af;
      margin-bottom: 1.25rem;
    }

    .grid {
      display: grid;
      gap: 1rem;
    }

    @media (min-width: 768px) {
      .grid-2 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .grid-3 {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }
    }

    .card {
      background: radial-gradient(circle at top left, rgba(56,189,248,0.12), transparent 55%);
      border-radius: 1rem;
      border: 1px solid rgba(55,65,81,0.9);
      padding: 1rem;
    }

    .card h3 {
      font-size: 1rem;
      margin-bottom: 0.4rem;
      color: #e5e7eb;
    }

    .pill {
      display: inline-block;
      padding: 0.15rem 0.55rem;
      border-radius: 999px;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      border: 1px solid rgba(148,163,184,0.7);
      color: #9ca3af;
      margin-bottom: 0.4rem;
    }

    .price-tag {
      font-size: 1.4rem;
      font-weight: 800;
      color: #facc15;
      margin-bottom: 0.25rem;
    }

    .price-note {
      font-size: 0.85rem;
      color: #9ca3af;
    }

    ul {
      list-style: none;
      margin-top: 0.5rem;
      font-size: 0.9rem;
      color: #d1d5db;
    }

    li {
      display: flex;
      align-items: flex-start;
      gap: 0.4rem;
      margin-bottom: 0.25rem;
    }

    li::before {
      content: "•";
      color: #38bdf8;
      margin-top: 0.1rem;
    }

    .why-list li::before {
      color: #22c55e;
    }

    .alert {
      border-radius: 0.9rem;
      padding: 0.75rem 0.9rem;
      font-size: 0.85rem;
      margin-top: 0.75rem;
      background: rgba(248,250,252,0.02);
      border: 1px dashed rgba(148,163,184,0.7);
      color: #e5e7eb;
    }

    .alert span {
      color: #f97316;
      font-weight: 600;
    }

    .payments {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin-top: 0.5rem;
      font-size: 0.85rem;
    }

    .payments span {
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
      border: 1px solid rgba(148,163,184,0.7);
      background: rgba(15,23,42,0.9);
    }

    .contact-block {
      display: grid;
      gap: 0.75rem;
      font-size: 0.95rem;
    }

    .contact-line strong {
      color: #e5e7eb;
    }

    footer {
      text-align: center;
      padding: 1.5rem 1rem 2.5rem;
      font-size: 0.8rem;
      color: #6b7280;
    }

    a {
      color: inherit;
    }

    a.phone-link {
      text-decoration: none;
    }

    a.phone-link:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>
  <header>
    <div class="badge">Chicago • Modern & Retro Systems</div>
    <h1><span>Mateo’s</span> Console Clean Out & Repair</h1>
    <p class="subhead">
      Professional cleaning and repair for your favorite gaming systems—get your console working like new and keep it that way.
    </p>

    <div class="highlight-strip">
      <span>🎮 Deep Clean • 🛠 Repair • ⚡ Performance</span>
      <strong>Fast, honest, detail‑oriented work.</strong>
    </div>

    <div class="cta-row">
      <a class="btn-primary phone-link" href="tel:17739965319">
        📞 Call Mateo: 773‑996‑5319
      </a>
      <a class="btn-ghost" href="#services">
        View services & pricing
      </a>
    </div>

    <div class="phone-tag">
      Serving <strong>Chicago, IL</strong> • Modern & retro consoles
    </div>
  </header>

  <main>
    <!-- Clean Out Services -->
    <section id="clean-out">
      <h2>Video Game Console <span>Clean Out</span></h2>
      <p class="section-sub">
        Get your system working like new with a full internal clean. Remove dust, refresh thermal paste,
        and help prevent overheating and performance issues.
      </p>

      <div class="grid grid-2">
        <div class="card">
          <div class="pill">Flat pricing</div>
          <h3>Clean Out Pricing</h3>
          <div class="price-tag">$64</div>
          <div class="price-note">Modern consoles</div>
          <ul>
            <li>PlayStation 5 / PS4</li>
            <li>Xbox Series X|S / Xbox One</li>
            <li>Nintendo Switch & similar modern systems</li>
          </ul>
        </div>

        <div class="card">
          <div class="pill">Flat pricing</div>
          <h3>Retro Console Clean Out</h3>
          <div class="price-tag">$84</div>
          <div class="price-note">Retro consoles</div>
          <ul>
            <li>Classic Nintendo, Sega, PlayStation, and other retro systems</li>
            <li>Careful handling of older hardware and plastics</li>
          </ul>
        </div>
      </div>

      <div class="grid grid-3" style="margin-top: 1.25rem;">
        <div class="card">
          <h3>Dust Removal</h3>
          <ul>
            <li>Remove built‑up dust from fans, vents, and internal components</li>
            <li>Improve airflow and reduce fan noise</li>
          </ul>
        </div>
        <div class="card">
          <h3>Thermal Paste Replacement</h3>
          <ul>
            <li>Careful removal of old thermal paste</li>
            <li>Fresh, quality thermal paste applied to the processor</li>
          </ul>
        </div>
        <div class="card">
          <h3>Deep Internal Cleaning</h3>
          <ul>
            <li>Internal inspection and cleaning of key components</li>
            <li>Helps improve performance and prevent overheating</li>
          </ul>
        </div>
      </div>

      <div class="alert">
        <span>Note:</span> Clean‑out pricing is for cleaning and maintenance only. Repair work is priced separately based on the issue and parts required.
      </div>
    </section>

    <!-- Repair Services -->
    <section id="services">
      <h2>Game Console <span>Repair Services</span></h2>
      <p class="section-sub">
        Fast, reliable, and affordable repairs for modern and retro systems. Every job starts with a free diagnostic so you know what’s wrong before any work begins.
      </p>

      <div class="grid grid-2">
        <div class="card">
          <div class="pill">Repairs offered</div>
          <h3>Common Repair Services</h3>
          <ul>
            <li>HDMI port repair</li>
            <li>Overheating & fan issues</li>
            <li>Power failures / no‑boot problems</li>
            <li>Controller drift & button fixes</li>
            <li>Hard‑drive upgrades & replacements</li>
            <li>Software troubleshooting</li>
            <li>Deep cleaning & maintenance</li>
          </ul>
        </div>

        <div class="card">
          <div class="pill">Pricing & diagnostic</div>
          <h3>Repair Pricing</h3>
          <p style="font-size:0.95rem; color:#d1d5db; margin-bottom:0.5rem;">
            Charges vary by issue and parts required.
          </p>
          <ul>
            <li>Free diagnostic before any work begins</li>
            <li>Clear explanation of the problem and options</li>
            <li>No surprise charges—everything is discussed first</li>
          </ul>
          <div class="alert" style="margin-top:0.9rem;">
            <span>Free Diagnostic:</span> Bring your console in, get it checked, and decide if you want to proceed—no pressure.
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose & Payments -->
    <section id="why">
      <h2>Why Choose <span>Mateo’s Service</span></h2>
      <p class="section-sub">
        You’re trusting your favorite console with someone—so the work should be careful, honest, and done right.
      </p>

      <div class="grid grid-2">
        <div class="card">
          <div class="pill">Service values</div>
          <h3>What You Can Expect</h3>
          <ul class="why-list">
            <li>Fast turnaround</li>
            <li>Honest diagnostic</li>
            <li>Clear pricing</li>
            <li>Quality parts</li>
            <li>Skilled, detail‑oriented work</li>
          </ul>
        </div>

        <div class="card">
          <div class="pill">Payments</div>
          <h3>Payment Options</h3>
          <p style="font-size:0.95rem; color:#d1d5db;">
            Choose the payment method that works best for you:
          </p>
          <div class="payments">
            <span>Cash</span>
            <span>Cash App</span>
            <span>Zelle</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <h2>Contact <span>Mateo</span></h2>
      <p class="section-sub">
        Ready to schedule a clean‑out or repair, or just want to ask a question? Reach out anytime.
      </p>

      <div class="contact-block">
        <div class="contact-line">
          <strong>Name:</strong> Mateo – Console Repair Technician
        </div>
        <div class="contact-line">
          <strong>Location:</strong> Chicago, IL
        </div>
        <div class="contact-line">
          <strong>Phone:</strong>
          <a class="phone-link" href="tel:17739965319">773‑996‑5319</a>
        </div>
        <div class="alert">
          Call or text to discuss your console, describe the issue, and set up a time for drop‑off.
        </div>
      </div>
    </section>
  </main>

  <footer>
    © <span id="year"></span> Mateo’s Console Clean Out & Repair – Chicago, IL
  </footer>

  <script>
    // Set current year in footer
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
