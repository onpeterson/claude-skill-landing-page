# Estrutura HTML — Landing Page de Alta Conversão
## Referência técnica e checklist de qualidade

---

## Template Base de Estrutura HTML

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[DESCRIÇÃO-SEO-180-CHARS]">
  
  <!-- Open Graph -->
  <meta property="og:title" content="[HEADLINE-PRINCIPAL]">
  <meta property="og:description" content="[SUBHEADLINE]">
  <meta property="og:image" content="[URL-IMAGEM-1200x630]">
  <meta property="og:type" content="website">
  
  <title>[HEADLINE | NOME-DA-MARCA]</title>
  
  <!-- Google Fonts: máximo 2 fontes -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=[FONTE-DISPLAY]:wght@700;900&family=[FONTE-CORPO]:wght@400;500;600&display=swap" rel="stylesheet">
  
  <style>
    /* ===== DESIGN SYSTEM — CSS VARIABLES ===== */
    :root {
      --cor-primaria: #[HEX];
      --cor-secundaria: #[HEX];
      --cor-fundo: #[HEX];
      --cor-fundo-alt: #[HEX];
      --cor-texto: #[HEX];
      --cor-texto-suave: #[HEX];
      --cor-cta: #[HEX];
      --cor-cta-hover: #[HEX];
      --cor-destaque: #[HEX];
      
      --fonte-titulo: '[FONTE-DISPLAY]', serif;
      --fonte-corpo: '[FONTE-CORPO]', sans-serif;
      
      --raio-borda: 12px;
      --sombra-card: 0 4px 24px rgba(0,0,0,0.10);
      --sombra-forte: 0 8px 40px rgba(0,0,0,0.18);
      
      --max-width: 1100px;
      --padding-secao: 80px 20px;
      --padding-secao-mobile: 48px 20px;
    }
    
    /* ===== RESET MOBILE-FIRST ===== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: var(--fonte-corpo);
      background: var(--cor-fundo);
      color: var(--cor-texto);
      line-height: 1.6;
      overflow-x: hidden;
    }
    img, svg { max-width: 100%; display: block; }
    a { color: inherit; text-decoration: none; }
    
    /* ===== CONTAINER ===== */
    .container {
      width: 100%;
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 0 20px;
    }
    
    /* ===== BOTÕES ===== */
    .btn-cta {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: var(--cor-cta);
      color: #fff;
      font-family: var(--fonte-corpo);
      font-weight: 700;
      font-size: 1.1rem;
      padding: 18px 36px;
      border-radius: var(--raio-borda);
      border: none;
      cursor: pointer;
      transition: transform 0.2s, background 0.2s, box-shadow 0.2s;
      box-shadow: 0 4px 20px rgba(0,0,0,0.20);
      text-decoration: none;
    }
    .btn-cta:hover {
      background: var(--cor-cta-hover);
      transform: translateY(-2px);
      box-shadow: 0 8px 28px rgba(0,0,0,0.25);
    }
    .btn-cta.pulse {
      animation: pulse 2s infinite;
    }
    @keyframes pulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(var(--cor-cta-rgb), 0.4); }
      50% { box-shadow: 0 0 0 12px rgba(var(--cor-cta-rgb), 0); }
    }
    
    /* ===== ANIMAÇÕES DE ENTRADA ===== */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }
    .reveal-left {
      opacity: 0;
      transform: translateX(-30px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
    .reveal-left.visible { opacity: 1; transform: translateX(0); }
    .reveal-right {
      opacity: 0;
      transform: translateX(30px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
    .reveal-right.visible { opacity: 1; transform: translateX(0); }
    
    /* ===== HEADER / NAVBAR ===== */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--cor-fundo);
      border-bottom: 1px solid rgba(255,255,255,0.08);
      padding: 16px 20px;
    }
    .header-inner {
      max-width: var(--max-width);
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    
    /* ===== HERO (DOBRA 1) ===== */
    .hero {
      padding: var(--padding-secao-mobile);
      text-align: center;
      background: [GRADIENTE-OU-COR-HERO];
      position: relative;
      overflow: hidden;
    }
    .hero h1 {
      font-family: var(--fonte-titulo);
      font-size: clamp(2rem, 6vw, 3.5rem);
      font-weight: 900;
      line-height: 1.15;
      color: [COR-HEADLINE];
      margin-bottom: 20px;
    }
    .hero .subheadline {
      font-size: clamp(1rem, 2.5vw, 1.25rem);
      color: [COR-SUBHEADLINE];
      max-width: 640px;
      margin: 0 auto 32px;
    }
    
    /* ===== SEÇÕES GENÉRICAS ===== */
    section {
      padding: var(--padding-secao-mobile);
    }
    @media (min-width: 768px) {
      section { padding: var(--padding-secao); }
      .hero { padding: 100px 20px; }
    }
    
    /* ===== CARDS ===== */
    .card {
      background: var(--cor-fundo-alt);
      border-radius: var(--raio-borda);
      padding: 28px;
      box-shadow: var(--sombra-card);
    }
    
    /* ===== GRID DE CARDS ===== */
    .grid-cards {
      display: grid;
      grid-template-columns: 1fr;
      gap: 20px;
    }
    @media (min-width: 600px) {
      .grid-cards { grid-template-columns: repeat(2, 1fr); }
    }
    @media (min-width: 900px) {
      .grid-cards { grid-template-columns: repeat(3, 1fr); }
    }
    
    /* ===== DEPOIMENTOS ===== */
    .depoimento-card {
      background: var(--cor-fundo-alt);
      border-radius: var(--raio-borda);
      padding: 24px;
      border-left: 4px solid var(--cor-primaria);
    }
    .depoimento-autor {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-top: 16px;
    }
    .depoimento-autor img {
      width: 48px;
      height: 48px;
      border-radius: 50%;
      object-fit: cover;
    }
    
    /* ===== FAQ ACCORDION ===== */
    .faq-item { border-bottom: 1px solid rgba(255,255,255,0.10); }
    .faq-pergunta {
      width: 100%;
      background: none;
      border: none;
      color: var(--cor-texto);
      font-family: var(--fonte-corpo);
      font-size: 1rem;
      font-weight: 600;
      text-align: left;
      padding: 20px 0;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }
    .faq-resposta {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease, padding 0.4s ease;
      color: var(--cor-texto-suave);
      line-height: 1.7;
    }
    .faq-item.open .faq-resposta { max-height: 500px; padding-bottom: 20px; }
    .faq-item.open .faq-icon { transform: rotate(45deg); }
    .faq-icon { transition: transform 0.3s; font-size: 1.4rem; flex-shrink: 0; }
    
    /* ===== BADGE DE GARANTIA ===== */
    .garantia-box {
      border: 2px solid var(--cor-destaque);
      border-radius: var(--raio-borda);
      padding: 32px;
      text-align: center;
      max-width: 500px;
      margin: 0 auto;
    }
    
    /* ===== BLOCO DE PREÇO ===== */
    .preco-box {
      text-align: center;
      padding: 40px 20px;
    }
    .preco-de {
      font-size: 1.1rem;
      color: var(--cor-texto-suave);
      text-decoration: line-through;
    }
    .preco-por {
      font-family: var(--fonte-titulo);
      font-size: clamp(2.5rem, 8vw, 4.5rem);
      font-weight: 900;
      color: var(--cor-cta);
      line-height: 1;
      margin: 8px 0;
    }
    .preco-parcelas {
      font-size: 1rem;
      color: var(--cor-texto-suave);
    }
    
    /* ===== BOTÃO WHATSAPP FLUTUANTE ===== */
    .whatsapp-float {
      position: fixed;
      bottom: 24px;
      right: 24px;
      z-index: 999;
      width: 60px;
      height: 60px;
      background: #25D366;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 20px rgba(37,211,102,0.5);
      animation: float-pulse 2.5s infinite;
      transition: transform 0.2s;
    }
    .whatsapp-float:hover { transform: scale(1.1); }
    @keyframes float-pulse {
      0%, 100% { box-shadow: 0 4px 20px rgba(37,211,102,0.5); }
      50% { box-shadow: 0 4px 40px rgba(37,211,102,0.8); }
    }
    
    /* ===== FOOTER ===== */
    footer {
      background: var(--cor-fundo-alt);
      padding: 40px 20px;
      text-align: center;
      color: var(--cor-texto-suave);
      font-size: 0.85rem;
    }
    .social-links {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 20px;
      margin: 24px 0 16px;
    }
    .social-link {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: rgba(255,255,255,0.08);
      transition: background 0.2s, transform 0.2s;
    }
    .social-link:hover { background: var(--cor-primaria); transform: translateY(-2px); }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header>
    <div class="header-inner">
      <!-- LOGO: SVG inline ou <img> -->
      <div class="logo">[LOGO]</div>
      <a href="#cta" class="btn-cta" style="font-size:0.9rem; padding:12px 24px;">
        [TEXTO-CTA-HEADER]
      </a>
    </div>
  </header>

  <!-- DOBRA 1: HERO — Big Idea + Promessa -->
  <section class="hero" id="inicio">
    <!-- Elemento decorativo SVG de fundo opcional -->
    <div class="container">
      <h1 class="reveal">[HEADLINE-PRINCIPAL]</h1>
      <p class="subheadline reveal">[SUBHEADLINE — REFORÇO DA PROMESSA]</p>
      <a href="[LINK-CTA]" class="btn-cta pulse reveal">
        <svg>[ÍCONE-WHATSAPP-OU-SETA]</svg>
        [TEXTO-CTA-PRINCIPAL]
      </a>
      <p style="margin-top:12px; font-size:0.85rem; opacity:0.7;">[MICRO-COPY — ex.: Sem compromisso • Resposta em minutos]</p>
    </div>
  </section>

  <!-- DOBRA 2+3: DOR + AGITAÇÃO -->
  <section id="problema" style="background: var(--cor-fundo-alt);">
    <div class="container">
      <h2 class="reveal">[HEADLINE DA DOR]</h2>
      <div class="grid-cards">
        <!-- Repita para cada dor principal -->
        <div class="card reveal">
          <div class="card-icon"><!-- SVG inline --></div>
          <h3>[DOR 1]</h3>
          <p>[DESCRIÇÃO DA DOR]</p>
        </div>
      </div>
    </div>
  </section>

  <!-- DOBRA 4+5: SOLUÇÃO + MECANISMO ÚNICO -->
  <section id="solucao">
    <div class="container">
      <h2 class="reveal">[HEADLINE DA SOLUÇÃO]</h2>
      <p class="reveal">[APRESENTAÇÃO DO PRODUTO/SERVIÇO]</p>
      <!-- Steps / processo -->
      <div class="steps">
        <div class="step reveal">
          <span class="step-num">01</span>
          <div>
            <h3>[PASSO 1]</h3>
            <p>[DESCRIÇÃO]</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- DOBRA 6: AUTORIDADE -->
  <section id="sobre" style="background: var(--cor-fundo-alt);">
    <div class="container">
      <!-- Foto + Bio + números de impacto -->
    </div>
  </section>

  <!-- DOBRA 7: PROVA SOCIAL — DEPOIMENTOS -->
  <section id="depoimentos">
    <div class="container">
      <h2 class="reveal">[HEADLINE DEPOIMENTOS]</h2>
      <div class="grid-cards">
        <!-- Cards de depoimentos -->
      </div>
    </div>
  </section>

  <!-- DOBRA 8: O QUE VOCÊ RECEBE -->
  <section id="oferta" style="background: var(--cor-fundo-alt);">
    <div class="container">
      <h2 class="reveal">[HEADLINE OFERTA]</h2>
      <!-- Lista de entregáveis com checkmarks SVG -->
    </div>
  </section>

  <!-- DOBRA 9: GARANTIA -->
  <section id="garantia">
    <div class="container">
      <div class="garantia-box reveal">
        <!-- Ícone de escudo SVG -->
        <h3>Garantia de [X] dias</h3>
        <p>[COPY DE GARANTIA]</p>
      </div>
    </div>
  </section>

  <!-- DOBRA 10: BÔNUS (se houver) -->
  <!-- DOBRA 11: URGÊNCIA/ESCASSEZ (se aplicável) -->

  <!-- DOBRA 12+13: PREÇO + CTA -->
  <section id="cta" style="background: var(--cor-fundo-alt);">
    <div class="container">
      <div class="preco-box reveal">
        <p class="preco-de">De R$ [VALOR-CHEIO]</p>
        <p class="preco-por">R$ [VALOR-FINAL]</p>
        <p class="preco-parcelas">ou [X]x de R$ [PARCELA]</p>
      </div>
      <div style="text-align:center;">
        <a href="[LINK-CTA]" class="btn-cta pulse">
          <svg>[ÍCONE]</svg>
          [TEXTO-CTA-PRINCIPAL]
        </a>
        <p style="margin-top:12px; font-size:0.85rem; opacity:0.7;">[MICRO-COPY]</p>
      </div>
    </div>
  </section>

  <!-- DOBRA 14: FAQ -->
  <section id="faq">
    <div class="container">
      <h2 class="reveal">Perguntas Frequentes</h2>
      <div class="faq-list">
        <div class="faq-item">
          <button class="faq-pergunta">
            [PERGUNTA 1]
            <span class="faq-icon">+</span>
          </button>
          <div class="faq-resposta"><p>[RESPOSTA]</p></div>
        </div>
      </div>
    </div>
  </section>

  <!-- DOBRA 15: PARA QUEM É / NÃO É -->
  <section id="para-quem" style="background: var(--cor-fundo-alt);">
    <div class="container">
      <!-- Duas colunas: Para quem é ✓ / Para quem não é × -->
    </div>
  </section>

  <!-- DOBRA 16: FECHAMENTO + CTA FINAL -->
  <section id="fechamento" style="background: [COR-IMPACTANTE];">
    <div class="container" style="text-align:center;">
      <h2 class="reveal">[HEADLINE DE FECHAMENTO]</h2>
      <p class="reveal">[RESUMO DA TRANSFORMAÇÃO]</p>
      <a href="[LINK-CTA]" class="btn-cta pulse reveal">[TEXTO-CTA-FINAL]</a>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="container">
      <div class="social-links">
        <!-- Ícones SVG inline para cada rede social -->
      </div>
      <p>[NOME-EMPRESA] • [CIDADE/ESTADO] • [EMAIL]</p>
      <p style="margin-top:8px;">[CNPJ se houver] • Política de Privacidade</p>
    </div>
  </footer>

  <!-- BOTÃO WHATSAPP FLUTUANTE -->
  <a href="https://wa.me/[NUMERO]?text=[MENSAGEM-ENCODED]" 
     class="whatsapp-float" 
     target="_blank"
     aria-label="Falar no WhatsApp">
    <svg width="30" height="30" viewBox="0 0 24 24" fill="white">
      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
    </svg>
  </a>

  <script>
    // ===== INTERSECTION OBSERVER — SCROLL REVEAL =====
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.15 });
    
    document.querySelectorAll('.reveal, .reveal-left, .reveal-right')
      .forEach(el => observer.observe(el));

    // ===== FAQ ACCORDION =====
    document.querySelectorAll('.faq-pergunta').forEach(btn => {
      btn.addEventListener('click', () => {
        const item = btn.closest('.faq-item');
        const isOpen = item.classList.contains('open');
        document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
        if (!isOpen) item.classList.add('open');
      });
    });

    // ===== COUNTDOWN TIMER (opcional — remover se não necessário) =====
    function initCountdown(targetDate) {
      const timer = document.getElementById('countdown');
      if (!timer) return;
      
      function update() {
        const diff = new Date(targetDate) - new Date();
        if (diff <= 0) { timer.textContent = 'Oferta encerrada'; return; }
        const h = Math.floor(diff / 3600000);
        const m = Math.floor((diff % 3600000) / 60000);
        const s = Math.floor((diff % 60000) / 1000);
        timer.textContent = `${String(h).padStart(2,'0')}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
      }
      update();
      setInterval(update, 1000);
    }
    // initCountdown('2025-12-31T23:59:59'); // Descomente e ajuste a data
  </script>
</body>
</html>
```

---

## Checklist de Qualidade — Antes de Entregar

### Copy e Conteúdo
- [ ] Headline principal contém a transformação desejada pelo avatar
- [ ] Subheadline reforça e especifica a headline
- [ ] As 16 dobras estão presentes (mesmo que algumas estejam mescladas)
- [ ] CTA aparece pelo menos 3 vezes na página
- [ ] Texto do CTA usa verbo de ação na 1ª pessoa
- [ ] FAQ responde as principais objeções do avatar
- [ ] Dados de contato estão corretos e visíveis

### Design e Visual
- [ ] Design system definido com CSS variables
- [ ] Máximo 2 famílias de fontes
- [ ] Paleta de cores coesa com a marca
- [ ] Mobile-first: testado em 375px mínimo
- [ ] Hierarquia visual clara em todas as seções
- [ ] Espaçamento generoso entre seções (padding mínimo 48px mobile)

### Performance e Técnica
- [ ] Sem dependências externas desnecessárias (CDNs de ícones, etc.)
- [ ] Ícones em SVG inline
- [ ] Imagens com lazy loading se necessário
- [ ] CSS crítico no `<head>`
- [ ] Open Graph meta tags preenchidas
- [ ] Meta description preenchida (até 160 caracteres)
- [ ] Atributos `alt` em todas as imagens
- [ ] Links de redes sociais abrem em nova aba (target="_blank" rel="noopener")
- [ ] Botão WhatsApp flutuante funcional

### Conversão
- [ ] Botão WhatsApp flutuante visível em todo o scroll
- [ ] Header sticky com CTA
- [ ] Urgência/escassez presente se aplicável
- [ ] Garantia destacada visualmente
- [ ] Pelo menos 3 depoimentos ou provas sociais
- [ ] Seção "para quem é / não é" presente

---

## Boas Práticas de SVG Inline

Para ícones, use sempre SVG inline. Exemplos de ícones comuns:

**Check (✓):**
```svg
<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
  <polyline points="20 6 9 17 4 12"/>
</svg>
```

**X (✗):**
```svg
<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
  <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
</svg>
```

**Seta direita:**
```svg
<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>
</svg>
```

**Estrela:**
```svg
<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
  <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
</svg>
```

**Escudo (garantia):**
```svg
<svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
  <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
</svg>
```
