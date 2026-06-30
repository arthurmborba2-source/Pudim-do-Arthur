<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pudim do Arthur · Artesanal &amp; Individual</title>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=Lato:wght@300;400;700&display=swap" rel="stylesheet" />

  <style>
    /* ── RESET & BASE ── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --caramel:      #C8762A;
      --caramel-dark: #8B4513;
      --caramel-light:#F0A84B;
      --cream:        #FFF8EE;
      --cream-dark:   #F5E6CC;
      --brown:        #3E1F00;
      --text:         #2C1A0E;
      --white:        #FFFFFF;
      --whatsapp:     #25D366;
      --whatsapp-dark:#1DA851;
      --shadow:       rgba(62,31,0,.18);
    }

    body, html {
      height: 100%;
      width: 100%;
      font-family: 'Lato', sans-serif;
      background: var(--cream);
      color: var(--text);
      overflow: hidden;
    }

    /* ── HERO SECTION ── */
    .hero-section {
      height: 100vh;
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
      padding: 2rem;
      background: linear-gradient(135deg, var(--caramel-dark) 0%, var(--caramel) 60%, var(--caramel-light) 100%);
      text-align: center;
    }

    /* Background Image Overlay */
    .hero-bg {
      position: absolute;
      inset: 0;
      background: url('/static/img/pudim4.jpg') center/cover no-repeat;
      opacity: 0.25;
      z-index: 1;
    }

    .hero-content {
      position: relative;
      z-index: 2;
      max-width: 800px;
      width: 100%;
    }

    .badge {
      display: inline-block;
      background: var(--cream);
      color: var(--caramel-dark);
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 2px;
      text-transform: uppercase;
      padding: 0.5rem 1.5rem;
      border-radius: 50px;
      margin-bottom: 2rem;
      box-shadow: 0 4px 15px rgba(0,0,0,0.15);
    }

    .hero-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.2rem, 8vw, 4.8rem);
      font-weight: 900;
      color: var(--white);
      line-height: 1.1;
      margin-bottom: 1.5rem;
      text-shadow: 0 4px 20px rgba(0,0,0,0.4);
    }

    .hero-title em {
      font-style: italic;
      color: var(--cream-dark);
    }

    .hero-sub {
      font-size: clamp(1.1rem, 3vw, 1.5rem);
      color: rgba(255,255,255,0.95);
      line-height: 1.6;
      margin-bottom: 3rem;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
      font-weight: 400;
    }

    /* ── CTA BUTTON ── */
    .btn-whatsapp {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.8rem;
      background: var(--whatsapp);
      color: var(--white);
      font-size: 1.3rem;
      font-weight: 700;
      text-decoration: none;
      padding: 1.3rem 3rem;
      border-radius: 60px;
      box-shadow: 0 10px 35px rgba(37,211,102,0.5);
      transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      letter-spacing: 0.5px;
    }

    .btn-whatsapp:hover {
      background: var(--whatsapp-dark);
      transform: translateY(-5px) scale(1.03);
      box-shadow: 0 15px 45px rgba(37,211,102,0.6);
    }

    .btn-whatsapp svg { 
      width: 30px; 
      height: 30px;
      fill: currentColor;
    }

    /* ── ANIMATION ── */
    .fade-in {
      animation: fadeInUp 1.2s ease-out forwards;
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(40px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ── MOBILE ADJUSTMENTS ── */
    @media (max-width: 768px) {
      .hero-section { padding: 1.5rem; }
      .badge { margin-bottom: 1.5rem; }
      .hero-sub { margin-bottom: 2.5rem; }
    }
  </style>
</head>
<body>

  <main class="hero-section">
    <div class="hero-bg"></div>
    
    <div class="hero-content fade-in">
      <span class="badge">🍮 Pudim Artesanal do Arthur</span>
      
      <h1 class="hero-title">
        O pudim que <em>cabe na sua vontade</em><br>
        — e no seu dia.
      </h1>
      
      <p class="hero-sub">
        Pequeno, individual e irresistível. Feito artesanalmente com receita exclusiva do Arthur, 
        nosso pudim é o mimo perfeito para adoçar qualquer momento 
        <strong>sem exagero e sem desperdício.</strong>
      </p>
      
      <a href="https://wa.me/5534996677783?text=Ol%C3%A1%21+Quero+pedir+meu+Pudim+do+Arthur+%F0%9F%8D%AE" 
         target="_blank" rel="noopener" class="btn-whatsapp">
        <svg viewBox="0 0 24 24">
          <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
        </svg>
        Quero meu pudim agora!
      </a>
    </div>
  </main>

</body>
</html>
"""

@app.route("/")
def index():
    return render_template_string(HTML_TEMPLATE)

if __name__ == "__main__":
    app.run(debug=True, host="0.0.0.0", port=5000)
