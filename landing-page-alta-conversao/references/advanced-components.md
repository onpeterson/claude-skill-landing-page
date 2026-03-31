# Componentes Avançados — Landing Page Premium
## Animações, Efeitos e Seções Extras

---

## 1. CSS ANIMATIONS LIBRARY

Inclua este bloco no `<style>` do `<head>`:

```css
/* ===== ANIMAÇÕES AVANÇADAS ===== */

/* Float — para ícones e elementos decorativos */
@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-12px); }
}
.float { animation: float 3s ease-in-out infinite; }
.float-slow { animation: float 5s ease-in-out infinite; }
.float-delay { animation: float 3s ease-in-out 1s infinite; }

/* Shimmer — para botões CTA e badges */
@keyframes shimmer {
  0% { background-position: -200% center; }
  100% { background-position: 200% center; }
}
.btn-shimmer {
  background: linear-gradient(90deg,
    var(--cor-cta) 0%,
    color-mix(in srgb, var(--cor-cta) 70%, white) 50%,
    var(--cor-cta) 100%
  );
  background-size: 200% auto;
  animation: shimmer 2.5s linear infinite;
}

/* Gradient Shift — para hero background */
@keyframes gradientShift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
.gradient-animated {
  background-size: 300% 300%;
  animation: gradientShift 8s ease infinite;
}

/* Typewriter — para headline hero */
@keyframes typing {
  from { width: 0; }
  to { width: 100%; }
}
@keyframes blink-caret {
  from, to { border-color: transparent; }
  50% { border-color: var(--cor-primaria); }
}
.typewriter {
  overflow: hidden;
  white-space: nowrap;
  border-right: 3px solid var(--cor-primaria);
  animation: typing 2.5s steps(30, end), blink-caret 0.75s step-end infinite;
}
/* IMPORTANTE: typewriter só funciona bem em texto curto (< 40 chars).
   Para headlines longas, prefira o fade-in com slide. */

/* Pulse CTA */
@keyframes ctaPulse {
  0%, 100% { box-shadow: 0 0 0 0 color-mix(in srgb, var(--cor-cta) 60%, transparent); }
  50% { box-shadow: 0 0 0 16px color-mix(in srgb, var(--cor-cta) 0%, transparent); }
}
.pulse { animation: ctaPulse 2s ease-in-out infinite; }

/* Número counter — animar números subindo */
.counter { transition: all 1s ease-out; }

/* Stagger reveal — filhos revelados em cascata */
.stagger > * {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.5s ease, transform 0.5s ease;
}
.stagger > *.visible { opacity: 1; transform: translateY(0); }
.stagger > *:nth-child(1) { transition-delay: 0.1s; }
.stagger > *:nth-child(2) { transition-delay: 0.2s; }
.stagger > *:nth-child(3) { transition-delay: 0.3s; }
.stagger > *:nth-child(4) { transition-delay: 0.4s; }
.stagger > *:nth-child(5) { transition-delay: 0.5s; }
.stagger > *:nth-child(6) { transition-delay: 0.6s; }

/* Scale reveal — para cards e imagens */
.reveal-scale {
  opacity: 0;
  transform: scale(0.92);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.reveal-scale.visible { opacity: 1; transform: scale(1); }

/* Blob decorativo animado */
@keyframes blobMove {
  0%, 100% { border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%; }
  25% { border-radius: 30% 60% 70% 40% / 50% 60% 30% 60%; }
  50% { border-radius: 50% 60% 30% 60% / 30% 60% 70% 40%; }
  75% { border-radius: 40% 60% 60% 40% / 60% 40% 60% 40%; }
}
.blob {
  animation: blobMove 8s ease-in-out infinite;
}
```

---

## 2. GLASSMORPHISM CARDS

```css
/* ===== GLASSMORPHISM ===== */
.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: var(--raio-borda);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}

/* Para fundo claro (light mode) */
.glass-card-light {
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
}

/* Efeito de borda gradiente */
.gradient-border {
  position: relative;
  background: var(--cor-fundo-alt);
  border-radius: var(--raio-borda);
}
.gradient-border::before {
  content: '';
  position: absolute;
  inset: -1px;
  border-radius: calc(var(--raio-borda) + 1px);
  background: linear-gradient(135deg, var(--cor-primaria), var(--cor-secundaria));
  z-index: -1;
}
```

---

## 3. BLOBS SVG DECORATIVOS DE FUNDO

Cole no hero ou seções como elemento decorativo absoluto (pointer-events: none):

```html
<!-- Blob superior direito -->
<div style="position:absolute;top:-100px;right:-100px;width:500px;height:500px;opacity:0.15;pointer-events:none;z-index:0;">
  <svg viewBox="0 0 500 500" xmlns="http://www.w3.org/2000/svg">
    <path class="blob" fill="var(--cor-primaria)"
      d="M421,303Q389,356,344,388Q299,420,247,422Q195,424,148,396Q101,368,74,318Q47,268,48,213Q49,158,83,113Q117,68,168,45Q219,22,272,34Q325,46,368,82Q411,118,432,184Q453,250,421,303Z"/>
  </svg>
</div>

<!-- Blob inferior esquerdo -->
<div style="position:absolute;bottom:-80px;left:-80px;width:400px;height:400px;opacity:0.10;pointer-events:none;z-index:0;">
  <svg viewBox="0 0 500 500" xmlns="http://www.w3.org/2000/svg">
    <path class="blob float-slow" fill="var(--cor-secundaria)"
      d="M430,290Q390,330,355,370Q320,410,265,425Q210,440,160,412Q110,384,80,338Q50,292,45,237Q40,182,70,137Q100,92,148,62Q196,32,252,28Q308,24,358,57Q408,90,438,145Q468,200,430,290Z"/>
  </svg>
</div>

<!-- Onda separadora entre seções -->
<div style="overflow:hidden;line-height:0;margin-top:-2px;">
  <svg viewBox="0 0 1440 80" preserveAspectRatio="none" style="display:block;width:100%;height:60px;">
    <path fill="var(--cor-fundo-alt)" d="M0,40 C360,80 1080,0 1440,40 L1440,80 L0,80 Z"/>
  </svg>
</div>
```

---

## 4. STICKY CTA BAR

Adicione logo após `<body>`:

```html
<!-- STICKY CTA BAR (oculta inicialmente) -->
<div id="sticky-bar" style="
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 200;
  background: var(--cor-primaria);
  padding: 10px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  transform: translateY(-100%);
  transition: transform 0.4s ease;
  box-shadow: 0 4px 20px rgba(0,0,0,0.25);
">
  <span style="color:#fff;font-weight:600;font-size:0.9rem;flex:1;">[MINI-HEADLINE-CTA]</span>
  <a href="[LINK-CTA]" style="
    background: #fff;
    color: var(--cor-primaria);
    font-weight: 700;
    font-size: 0.85rem;
    padding: 8px 20px;
    border-radius: 50px;
    white-space: nowrap;
    text-decoration: none;
  ">[TEXTO-CTA-CURTO]</a>
</div>
```

JS para ativar:
```javascript
// STICKY CTA BAR
const stickyBar = document.getElementById('sticky-bar');
window.addEventListener('scroll', () => {
  if (window.scrollY > 300) {
    stickyBar.style.transform = 'translateY(0)';
  } else {
    stickyBar.style.transform = 'translateY(-100%)';
  }
});
```

---

## 5. COUNTDOWN TIMER

```html
<!-- COUNTDOWN URGÊNCIA -->
<div class="countdown-wrapper" style="
  display: flex;
  gap: 12px;
  justify-content: center;
  margin: 24px 0;
">
  <div class="countdown-box" id="cd-hours">
    <span class="cd-num">00</span>
    <span class="cd-label">Horas</span>
  </div>
  <div class="cd-sep">:</div>
  <div class="countdown-box" id="cd-minutes">
    <span class="cd-num">00</span>
    <span class="cd-label">Minutos</span>
  </div>
  <div class="cd-sep">:</div>
  <div class="countdown-box" id="cd-seconds">
    <span class="cd-num">00</span>
    <span class="cd-label">Segundos</span>
  </div>
</div>
```

CSS:
```css
.countdown-wrapper { display: flex; gap: 8px; justify-content: center; align-items: center; flex-wrap: wrap; }
.countdown-box {
  background: var(--cor-fundo-alt);
  border: 1px solid rgba(255,255,255,0.15);
  border-radius: 10px;
  padding: 12px 16px;
  text-align: center;
  min-width: 70px;
}
.cd-num {
  display: block;
  font-size: clamp(1.8rem, 5vw, 2.5rem);
  font-weight: 900;
  font-family: var(--fonte-titulo);
  color: var(--cor-primaria);
  line-height: 1;
}
.cd-label { display: block; font-size: 0.7rem; opacity: 0.7; margin-top: 4px; text-transform: uppercase; letter-spacing: 1px; }
.cd-sep { font-size: 2rem; font-weight: 900; color: var(--cor-primaria); align-self: flex-start; padding-top: 10px; }
```

JS:
```javascript
// COUNTDOWN — ajuste targetDate
function initCountdown(targetDate) {
  function update() {
    const diff = new Date(targetDate) - new Date();
    if (diff <= 0) {
      document.querySelector('.countdown-wrapper').innerHTML = '<p style="color:var(--cor-cta);font-weight:700;">Oferta encerrada!</p>';
      return;
    }
    const days = Math.floor(diff / 86400000);
    const hours = Math.floor((diff % 86400000) / 3600000);
    const mins = Math.floor((diff % 3600000) / 60000);
    const secs = Math.floor((diff % 60000) / 1000);
    
    const pad = n => String(n).padStart(2, '0');
    document.querySelector('#cd-hours .cd-num').textContent = pad(days * 24 + hours);
    document.querySelector('#cd-minutes .cd-num').textContent = pad(mins);
    document.querySelector('#cd-seconds .cd-num').textContent = pad(secs);
  }
  update();
  setInterval(update, 1000);
}
initCountdown('2025-12-31T23:59:59'); // ← Ajuste para a data real
```

---

## 6. POP-UP EXIT INTENT

```html
<!-- POP-UP EXIT INTENT -->
<div id="exit-popup" style="
  display: none;
  position: fixed;
  inset: 0;
  z-index: 999;
  background: rgba(0,0,0,0.75);
  backdrop-filter: blur(4px);
  align-items: center;
  justify-content: center;
  padding: 20px;
">
  <div style="
    background: var(--cor-fundo);
    border-radius: 20px;
    padding: 40px 32px;
    max-width: 480px;
    width: 100%;
    text-align: center;
    position: relative;
    border: 1px solid rgba(255,255,255,0.1);
    box-shadow: 0 20px 60px rgba(0,0,0,0.5);
  ">
    <button onclick="closePopup()" style="
      position:absolute;top:16px;right:16px;
      background:none;border:none;cursor:pointer;
      color:var(--cor-texto);opacity:0.5;font-size:1.5rem;
    ">✕</button>
    <div style="font-size:3rem;margin-bottom:16px;">🎁</div>
    <h3 style="font-family:var(--fonte-titulo);font-size:1.6rem;margin-bottom:12px;">[HEADLINE-POPUP]</h3>
    <p style="opacity:0.8;margin-bottom:24px;">[DESCRICAO-OFERTA-POPUP]</p>
    <a href="[LINK-CTA]" class="btn-cta pulse" style="width:100%;justify-content:center;">[TEXTO-CTA-POPUP]</a>
    <p style="margin-top:12px;font-size:0.8rem;opacity:0.5;cursor:pointer;" onclick="closePopup()">Não, obrigado. Prefiro perder essa oportunidade.</p>
  </div>
</div>
```

JS:
```javascript
// EXIT INTENT POPUP
let popupShown = false;
function closePopup() {
  document.getElementById('exit-popup').style.display = 'none';
  sessionStorage.setItem('popup-closed', '1');
}
document.addEventListener('mouseleave', (e) => {
  if (e.clientY < 10 && !popupShown && !sessionStorage.getItem('popup-closed')) {
    popupShown = true;
    document.getElementById('exit-popup').style.display = 'flex';
  }
});
// Mobile: mostrar após 40s sem ação
setTimeout(() => {
  if (!popupShown && !sessionStorage.getItem('popup-closed')) {
    popupShown = true;
    document.getElementById('exit-popup').style.display = 'flex';
  }
}, 40000);
```

---

## 7. ANIMATED COUNTER (Números de impacto)

```html
<!-- Contador animado — usar em seção de autoridade/resultados -->
<div class="stats-grid" style="display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:20px;text-align:center;">
  <div class="stat-item reveal">
    <span class="stat-num" data-target="1200" style="font-size:2.5rem;font-weight:900;color:var(--cor-primaria);display:block;">0</span>
    <span style="font-size:0.9rem;opacity:0.8;">Alunos formados</span>
  </div>
  <div class="stat-item reveal">
    <span class="stat-num" data-target="98" style="font-size:2.5rem;font-weight:900;color:var(--cor-primaria);display:block;">0</span>
    <span style="font-size:0.9rem;opacity:0.8;">% de aprovação</span>
  </div>
  <div class="stat-item reveal">
    <span class="stat-num" data-target="5" style="font-size:2.5rem;font-weight:900;color:var(--cor-primaria);display:block;">0</span>
    <span style="font-size:0.9rem;opacity:0.8;">Anos de experiência</span>
  </div>
</div>
```

JS:
```javascript
// ANIMATED COUNTERS
function animateCounter(el) {
  const target = parseInt(el.dataset.target);
  const duration = 1500;
  const start = performance.now();
  function update(now) {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    const ease = 1 - Math.pow(1 - progress, 3); // ease-out cubic
    el.textContent = Math.floor(ease * target).toLocaleString('pt-BR');
    if (progress < 1) requestAnimationFrame(update);
  }
  requestAnimationFrame(update);
}

// Disparar ao entrar na viewport
const counterObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.querySelectorAll('.stat-num').forEach(animateCounter);
      counterObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.5 });
document.querySelectorAll('.stats-grid').forEach(el => counterObserver.observe(el));
```

---

## 8. LOGOTIPO SVG INLINE (quando usuário não tem arquivo)

Gere com base nas iniciais da marca:

```html
<!-- Logo SVG inline — substitua as iniciais, cor e fonte -->
<svg width="140" height="40" viewBox="0 0 140 40" xmlns="http://www.w3.org/2000/svg" aria-label="[NOME-MARCA]">
  <!-- Ícone circular com inicial -->
  <circle cx="20" cy="20" r="18" fill="var(--cor-primaria)"/>
  <text x="20" y="26" text-anchor="middle" font-family="var(--fonte-titulo)" font-size="18" font-weight="900" fill="white">[INICIAL]</text>
  <!-- Nome da marca -->
  <text x="46" y="26" font-family="var(--fonte-titulo)" font-size="18" font-weight="700" fill="var(--cor-texto)">[NOME]</text>
</svg>
```

---

## 9. ÍCONES SVG INLINE — BIBLIOTECA EXPANDIDA

### Redes Sociais

**Instagram:**
```svg
<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
```

**WhatsApp:**
```svg
<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
```

**YouTube:**
```svg
<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M23.495 6.205a3.007 3.007 0 0 0-2.088-2.088c-1.87-.501-9.396-.501-9.396-.501s-7.507-.01-9.396.501A3.007 3.007 0 0 0 .527 6.205a31.247 31.247 0 0 0-.522 5.805 31.247 31.247 0 0 0 .522 5.783 3.007 3.007 0 0 0 2.088 2.088c1.868.502 9.396.502 9.396.502s7.506 0 9.396-.502a3.007 3.007 0 0 0 2.088-2.088 31.247 31.247 0 0 0 .5-5.783 31.247 31.247 0 0 0-.5-5.805zM9.609 15.601V8.408l6.264 3.602z"/></svg>
```

**TikTok:**
```svg
<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M19.59 6.69a4.83 4.83 0 01-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 01-2.88 2.5 2.89 2.89 0 01-2.89-2.89 2.89 2.89 0 012.89-2.89c.28 0 .54.04.79.1V9.01a6.33 6.33 0 00-.79-.05 6.34 6.34 0 00-6.34 6.34 6.34 6.34 0 006.34 6.34 6.34 6.34 0 006.33-6.34V8.69a8.22 8.22 0 004.81 1.55V6.79a4.85 4.85 0 01-1.04-.1z"/></svg>
```

**LinkedIn:**
```svg
<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
```

### Ícones de Feature/Benefício

**Raio (velocidade):**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
```

**Coração:**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
```

**Troféu:**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="8 21 12 17 16 21"/><line x1="12" y1="17" x2="12" y2="11"/><path d="M7 4H2v3a5 5 0 0 0 5 5m10-8h5v3a5 5 0 0 1-5 5"/><path d="M7 4h10v6a5 5 0 0 1-10 0V4z"/></svg>
```

**Relógio:**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
```

**Celular:**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="2" width="14" height="20" rx="2" ry="2"/><line x1="12" y1="18" x2="12.01" y2="18"/></svg>
```

**Cadeado:**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
```

**Foguete:**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z"/><path d="m12 15-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z"/><path d="M9 12H4s.55-3.03 2-4c1.62-1.08 5 0 5 0"/><path d="M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5"/></svg>
```

**Diamante:**
```svg
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 3h12l4 6-10 13L2 9z"/><path d="M11 3 8 9l4 13 4-13-3-6"/><path d="M2 9h20"/></svg>
```

---

## 10. INTERSECTION OBSERVER COMPLETO (JS)

```javascript
// ===== OBSERVERS UNIFICADOS =====
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });

// Stagger: observar o container pai
const staggerObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.querySelectorAll(':scope > *').forEach(child => {
        child.classList.add('visible');
      });
      staggerObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.1 });

// Aplicar
document.querySelectorAll('.reveal, .reveal-left, .reveal-right, .reveal-scale')
  .forEach(el => revealObserver.observe(el));
document.querySelectorAll('.stagger')
  .forEach(el => staggerObserver.observe(el));
```
