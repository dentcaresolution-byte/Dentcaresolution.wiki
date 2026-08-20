from PIL import Image
from pathlib import Path
import shutil, zipfile

base = Path("/mnt/data/dentcare-solutions-website")
assets = base / "assets"
assets.mkdir(parents=True, exist_ok=True)

# Create a clean logo asset from the uploaded profile image.
src = Image.open("/mnt/data/93580.png")
crop = src.crop((70, 470, 665, 1170))
crop.save(assets / "dentcare-logo.png")

html = r'''<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Dentcare Solutions - Dental equipment, supplies and technical support in Kenya.">
  <title>Dentcare Solutions | Dental Equipment & Supplies</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="topbar">
    <span>Trusted Dental Equipment & Supplies Partner in Kenya</span>
    <div class="top-links">
      <a href="tel:+254705386720">📞 0705386720</a>
      <a href="mailto:dentcaresolution@gmail.com">✉ dentcaresolution@gmail.com</a>
      <span>📍 Nairobi, Kenya</span>
    </div>
  </div>

  <header>
    <a class="brand" href="#home">
      <img src="assets/dentcare-logo.png" alt="Dentcare Solutions logo">
      <span><strong>DentCare</strong><small>SOLUTIONS</small></span>
    </a>
    <button class="menu-btn" id="menuBtn" aria-label="Open menu">☰</button>
    <nav id="nav">
      <a href="#home">Home</a>
      <a href="#about">About Us</a>
      <a href="#products">Shop</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main id="home">
    <section class="hero">
      <div class="hero-content">
        <p class="eyebrow">DENTAL EQUIPMENT • SUPPLIES • SUPPORT</p>
        <h1>Your Trusted Partner in <span>Dental Equipment & Supplies</span></h1>
        <p class="hero-text">Quality dental equipment, instruments, materials and reliable technical support for modern dental practices.</p>
        <div class="hero-buttons">
          <a class="btn primary" href="#products">🛒 Shop Now</a>
          <a class="btn secondary" target="_blank" href="https://wa.me/254705386720?text=Hello%20Dentcare%20Solutions%2C%20I%20would%20like%20to%20make%20an%20inquiry.">💬 Chat on WhatsApp</a>
        </div>
        <div class="trust">
          <div><b>✓ Quality Guaranteed</b><span>Reliable products</span></div>
          <div><b>🚚 Fast Delivery</b><span>Across Kenya</span></div>
          <div><b>⚙ Technical Support</b><span>Installation & maintenance</span></div>
        </div>
      </div>
      <div class="hero-visual">
        <div class="tooth">🦷</div>
        <div class="equipment-card">
          <span>PROFESSIONAL</span>
          <h2>Dental Equipment</h2>
          <p>For clinics, hospitals and dental professionals.</p>
        </div>
      </div>
    </section>

    <section id="products" class="section">
      <p class="eyebrow center">OUR PRODUCTS</p>
      <h2 class="section-title">Shop By Category</h2>
      <div class="grid products">
        <article class="card"><div class="icon">🪑</div><h3>Dental Units</h3><p>Complete dental chairs and accessories.</p><a href="#contact">Request Quote →</a></article>
        <article class="card"><div class="icon">♨️</div><h3>Sterilization</h3><p>Autoclaves and infection-control equipment.</p><a href="#contact">Request Quote →</a></article>
        <article class="card"><div class="icon">🩻</div><h3>Imaging</h3><p>Dental X-ray machines and imaging accessories.</p><a href="#contact">Request Quote →</a></article>
        <article class="card"><div class="icon">🦷</div><h3>Instruments</h3><p>High-quality instruments for daily procedures.</p><a href="#contact">Request Quote →</a></article>
        <article class="card"><div class="icon">🧤</div><h3>Consumables</h3><p>Materials, disposables and dental essentials.</p><a href="#contact">Request Quote →</a></article>
        <article class="card"><div class="icon">⚙️</div><h3>Equipment & Parts</h3><p>Compressors, spare parts and accessories.</p><a href="#contact">Request Quote →</a></article>
      </div>
    </section>

    <section id="services" class="section alt">
      <p class="eyebrow center">OUR SERVICES</p>
      <h2 class="section-title">We Provide The Best Services</h2>
      <div class="grid services">
        <article><div class="service-icon">🔧</div><h3>Equipment Installation</h3><p>Professional installation by experienced technicians.</p></article>
        <article><div class="service-icon">🛠️</div><h3>Repair & Maintenance</h3><p>Reliable maintenance to keep your equipment running smoothly.</p></article>
        <article><div class="service-icon">💡</div><h3>Technical Consultation</h3><p>Expert advice on choosing suitable equipment for your practice.</p></article>
        <article><div class="service-icon">🤝</div><h3>After Sales Support</h3><p>Continued support for your peace of mind after purchase.</p></article>
      </div>
    </section>

    <section id="about" class="why">
      <img src="assets/dentcare-logo.png" alt="Dentcare Solutions">
      <div>
        <p class="eyebrow">WHY CHOOSE US</p>
        <h2>Why Choose Dentcare Solutions?</h2>
        <ul>
          <li>✓ Genuine and high-quality products</li>
          <li>✓ Affordable prices</li>
          <li>✓ Fast delivery across Kenya</li>
          <li>✓ Professional technical support</li>
          <li>✓ Installation, repair and maintenance services</li>
        </ul>
      </div>
      <div class="help">
        <p>Need Help? We are here!</p>
        <h2>0705386720</h2>
        <a class="btn primary" target="_blank" href="https://wa.me/254705386720?text=Hello%20Dentcare%20Solutions%2C%20I%20need%20help.">Chat on WhatsApp</a>
      </div>
    </section>

    <section id="contact" class="section contact">
      <p class="eyebrow center">CONTACT US</p>
      <h2 class="section-title">Request a Quote or Make an Inquiry</h2>
      <div class="contact-wrap">
        <div>
          <h3>Dentcare Solutions</h3>
          <p>📞 <a href="tel:+254705386720">0705386720</a></p>
          <p>✉ <a href="mailto:dentcaresolution@gmail.com">dentcaresolution@gmail.com</a></p>
          <p>📍 Nairobi, Kenya</p>
        </div>
        <form id="quoteForm">
          <input id="name" type="text" placeholder="Your name" required>
          <input id="phone" type="tel" placeholder="Your phone number" required>
          <select id="product">
            <option>Dental equipment inquiry</option>
            <option>Dental Units</option>
            <option>Sterilization / Autoclaves</option>
            <option>Dental Imaging / X-Ray</option>
            <option>Instruments</option>
            <option>Consumables</option>
            <option>Repair / Maintenance</option>
          </select>
          <textarea id="message" placeholder="Tell us what you need" required></textarea>
          <button class="btn primary" type="submit">Send Inquiry on WhatsApp</button>
        </form>
      </div>
    </section>
  </main>

  <a class="floating-whatsapp" target="_blank" href="https://wa.me/254705386720?text=Hello%20Dentcare%20Solutions%2C%20I%20would%20like%20to%20make%20an%20inquiry." aria-label="Chat on WhatsApp">💬</a>

  <footer>
    <div>
      <a class="brand footer-brand" href="#home"><img src="assets/dentcare-logo.png" alt="Dentcare Solutions logo"><span><strong>DentCare</strong><small>SOLUTIONS</small></span></a>
      <p>Your trusted partner in dental equipment, instruments and supplies in Kenya.</p>
    </div>
    <div><h4>Quick Links</h4><a href="#about">About Us</a><a href="#products">Shop</a><a href="#services">Services</a><a href="#contact">Contact</a></div>
    <div><h4>Customer Service</h4><a href="#contact">Request a Quote</a><a href="#contact">Shipping & Delivery</a><a href="#contact">Returns & Support</a></div>
    <div><h4>Contact Us</h4><p>📞 0705386720</p><p>✉ dentcaresolution@gmail.com</p><p>📍 Nairobi, Kenya</p></div>
  </footer>
  <div class="copyright">© 2026 Dentcare Solutions. All Rights Reserved.</div>
  <script src="script.js"></script>
</body>
</html>'''

css = r''':root{--navy:#08253e;--blue:#11577a;--teal:#16a9b8;--light:#f5f9fb;--text:#183044;--white:#fff}*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Arial,sans-serif;color:var(--text);background:#fff;line-height:1.6}.topbar{background:var(--navy);color:#dce9ef;padding:10px 6%;display:flex;justify-content:space-between;gap:20px;font-size:14px}.top-links{display:flex;gap:24px;flex-wrap:wrap}.topbar a{color:inherit;text-decoration:none}header{position:sticky;top:0;z-index:10;background:#fff;display:flex;align-items:center;justify-content:space-between;padding:10px 6%;box-shadow:0 2px 14px #00000012}.brand{display:flex;align-items:center;gap:8px;color:var(--blue);text-decoration:none}.brand img{width:76px;height:76px;object-fit:contain}.brand strong{font-size:34px}.brand small{display:block;letter-spacing:5px;font-size:10px;text-align:center;color:#345}nav{display:flex;gap:28px}nav a{color:var(--text);text-decoration:none;font-weight:bold}nav a:hover,.card a{color:var(--teal)}.menu-btn{display:none;border:0;background:none;font-size:28px}.hero{min-height:560px;display:grid;grid-template-columns:1.05fr .95fr;background:linear-gradient(100deg,#071e34 48%,#0f6e80);color:white}.hero-content{padding:80px 9%}.eyebrow{letter-spacing:2px;color:var(--teal);font-weight:bold;font-size:13px}.hero h1{font-size:58px;line-height:1.08;margin:12px 0 20px}.hero h1 span{color:#39d0dc}.hero-text{font-size:18px;max-width:600px;color:#e2eef2}.hero-buttons{display:flex;gap:14px;margin:30px 0}.btn{display:inline-block;padding:14px 22px;border-radius:8px;text-decoration:none;border:1px solid transparent;font-weight:bold;cursor:pointer}.primary{background:var(--teal);color:#fff}.secondary{border-color:#fff;color:#fff}.trust{display:flex;gap:24px;margin-top:45px}.trust div{border-left:1px solid #ffffff40;padding-left:14px}.trust b,.trust span{display:block;font-size:13px}.trust span{color:#b9cbd2}.hero-visual{position:relative;overflow:hidden;display:flex;align-items:center;justify-content:center;background:radial-gradient(circle at center,#47c9d355,transparent 60%)}.tooth{font-size:220px;filter:drop-shadow(0 20px 30px #00172566)}.equipment-card{position:absolute;bottom:65px;right:10%;background:#ffffffdf;color:var(--text);padding:20px;border-radius:14px;max-width:270px;box-shadow:0 15px 40px #0005}.equipment-card h2{margin:5px 0}.section{padding:75px 6%}.alt{background:linear-gradient(#f7fbfc,#eaf4f7)}.center{text-align:center}.section-title{text-align:center;font-size:34px;margin:5px 0 35px}.grid{display:grid;gap:18px}.products{grid-template-columns:repeat(6,1fr)}.card{background:#fff;border:1px solid #dce7eb;border-radius:12px;padding:22px;text-align:center;box-shadow:0 5px 18px #1232 0px}.icon{font-size:42px}.card h3{margin:10px 0 5px}.card p{font-size:14px;min-height:45px}.card a{text-decoration:none;font-weight:bold;font-size:14px}.services{grid-template-columns:repeat(4,1fr);text-align:center}.service-icon{font-size:44px}.services article{padding:10px}.why{margin:40px 6%;padding:30px 5%;border-radius:16px;background:linear-gradient(110deg,var(--navy),#0e5167);color:white;display:grid;grid-template-columns:190px 1fr 280px;gap:35px;align-items:center}.why>img{width:170px;height:170px;object-fit:contain}.why h2{margin:5px 0}.why ul{list-style:none;padding:0}.why li{margin:6px 0;color:#d7edf1}.help{background:linear-gradient(135deg,#197f8d,#19b5bf);padding:24px;border-radius:12px}.help p{margin:0}.contact-wrap{max-width:950px;margin:auto;display:grid;grid-template-columns:1fr 1.2fr;gap:40px;background:var(--light);padding:30px;border-radius:14px}.contact-wrap a{color:var(--blue)}form{display:grid;gap:12px}input,select,textarea{padding:14px;border:1px solid #ccdbe0;border-radius:8px;font:inherit}textarea{min-height:120px}footer{background:var(--navy);color:#dbe7ec;padding:45px 6%;display:grid;grid-template-columns:1.4fr 1fr 1fr 1fr;gap:35px}footer h4{color:#fff}footer a{display:block;color:#c8dce4;text-decoration:none;margin:7px 0}.footer-brand{color:white}.footer-brand strong{font-size:26px}.copyright{background:#063143;color:#d8edf2;padding:12px 6%;font-size:13px}.floating-whatsapp{position:fixed;right:22px;bottom:22px;width:58px;height:58px;border-radius:50%;background:#1fb96a;color:#fff;display:grid;place-items:center;font-size:28px;text-decoration:none;box-shadow:0 8px 24px #0005;z-index:9}@media(max-width:1000px){.products{grid-template-columns:repeat(3,1fr)}.hero h1{font-size:45px}.why{grid-template-columns:130px 1fr}.help{grid-column:1/-1}.services{grid-template-columns:repeat(2,1fr)}}@media(max-width:700px){.topbar{display:none}.menu-btn{display:block}nav{display:none;position:absolute;top:100%;left:0;right:0;background:#fff;padding:20px;box-shadow:0 10px 20px #0002;flex-direction:column}nav.open{display:flex}.hero{grid-template-columns:1fr}.hero-content{padding:60px 7%}.hero h1{font-size:40px}.hero-visual{min-height:330px}.tooth{font-size:150px}.trust{flex-direction:column;gap:10px}.products{grid-template-columns:repeat(2,1fr)}.services{grid-template-columns:1fr}.why{grid-template-columns:1fr;text-align:center}.why>img{margin:auto}.contact-wrap{grid-template-columns:1fr}footer{grid-template-columns:1fr 1fr}.brand img{width:58px;height:58px}.brand strong{font-size:27px}}@media(max-width:430px){.products,footer{grid-template-columns:1fr}.hero-buttons{flex-direction:column}.equipment-card{right:7%;bottom:25px}}'''

js = r'''const menuBtn=document.getElementById("menuBtn"),nav=document.getElementById("nav");
menuBtn.addEventListener("click",()=>nav.classList.toggle("open"));
document.querySelectorAll("nav a").forEach(a=>a.addEventListener("click",()=>nav.classList.remove("open")));
document.getElementById("quoteForm").addEventListener("submit",function(e){
  e.preventDefault();
  const name=document.getElementById("name").value.trim();
  const phone=document.getElementById("phone").value.trim();
  const product=document.getElementById("product").value;
  const message=document.getElementById("message").value.trim();
  const text=`Hello Dentcare Solutions,%0A%0AName: ${encodeURIComponent(name)}%0APhone: ${encodeURIComponent(phone)}%0AInquiry: ${encodeURIComponent(product)}%0AMessage: ${encodeURIComponent(message)}`;
  window.open(`https://wa.me/254705386720?text=${text}`,"_blank");
});'''

(base / "index.html").write_text(html, encoding="utf-8")
(base / "styles.css").write_text(css, encoding="utf-8")
(base / "script.js").write_text(js, encoding="utf-8")

zip_path = Path("/mnt/data/dentcare-solutions-website.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in base.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(base.parent))

print(f"Created: {zip_path}")

