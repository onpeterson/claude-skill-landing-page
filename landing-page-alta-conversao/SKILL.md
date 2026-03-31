---
name: landing-page-alta-conversao
description: >
  Gera Landing Pages de Alta Conversão em HTML/CSS/JS puro, mobile-first, com copy baseada nas 16 Dobras do Evaldo Albuquerque. Use SEMPRE que o usuário mencionar: landing page, LP, página de vendas, página de captura, funil, carta de vendas ou site de lançamento.
author: https://instagram.com/eupeterson_
agency: https://meeple.digital
---

# Skill: Landing Page de Alta Conversão — Premium Edition

Esta skill conduz o usuário por **etapas de coleta** e gera uma Landing Page completa: HTML + CSS + JS autocontido, mobile-first, com animações avançadas, SVGs inline e seções extras de alta conversão.

---

## FLUXO OBRIGATÓRIO — Execute sempre nesta sequência

### ETAPA 1 — Identidade Visual e Preferências de Estilo

Solicite ao usuário **todos** os itens abaixo. Aceite que alguns sejam fornecidos gradualmente.

Peça:
- **Logotipo** (upload SVG, PNG ou JPG; ou descrição para gerar inicial/ícone SVG)
- **Paleta de cores** (códigos HEX, RGB ou estilo desejado: escuro/claro, vibrante/sóbrio)
- **Manual da marca / brandbook** (PDF ou descrição de tipografia, tom de voz, valores)
- **Nome da empresa / profissional**
- **Slogan** (se houver)
- **Estilo visual** (moderno/minimalista/bold/elegante/tech/quente)
- **Dark mode ou Light mode?** — Pergunta obrigatória. Define o esquema de cores base da página.
- **O usuário tem foto para usar na LP?** — Se sim, crie a estrutura para receber a foto de acordo com o nicho (ex: foto profissional hero para coach/consultor, foto de produto para e-commerce, foto "antes e depois" para nichos de saúde/estética). Instrua o usuário a substituir o placeholder pela imagem real.

> **FONTE OBRIGATÓRIA: Montserrat.** Sempre use `family=Montserrat:wght@400;500;600;700;800;900` via Google Fonts. Nunca substitua por outra fonte sem solicitação explícita do usuário.
> Se o usuário não tiver logotipo ou manual, a skill gera um logotipo SVG inline baseado nas iniciais da marca com a cor primária escolhida.

---

### ETAPA 2 — Nicho, Oferta e Promessa Central

Perguntas-base:

1. **Nicho de atuação** (ex.: coach de emagrecimento, dentista, consultora financeira, infoproduto)
2. **Produto ou serviço principal** que será vendido/promovido na LP
3. **Promessa central** — O que o cliente vai conquistar/alcançar? Seja específico: ex. "secar 5 kg em 10 dias", "dobrar o faturamento em 60 dias", "eliminar a dor lombar em 3 semanas"
4. **Preço ou faixa de preço** (ou se é isca gratuita/lead magnet)
5. **Diferenciais competitivos** — O que torna a oferta única?
6. **Resultados ou transformações entregadas** (números, provas, depoimentos)

---

### ETAPA 3 — Avatar, Persona e Psicologia de Vendas

Solicite ou construa junto com o usuário:

- **Público-alvo**:
  - Gênero (homem / mulher / ambos)
  - Faixa etária
  - Classe social (A/B, B/C, C/D, etc.)
  - Localização (nacional, regional, cidade)
- **Crenças limitantes** do avatar (ex.: "já tentei de tudo e não funciona", "não tenho tempo")
- **Principais dores** (o que tira o sono do avatar)
- **Desejos e sonhos** (o que ele quer alcançar de verdade)
- **Persona/Avatar** (nome fictício, rotina, contexto de vida)
- **Landing page de referência** (URL ou descrição estética)
- **Tom de voz da marca** (autoritário, empático, jovem, técnico, inspiracional)

---

### ETAPA 4 — Dados de Contato, Redes Sociais e Distribuição

Colete todos os dados que aparecerão na LP:

**Redes sociais:**
- Pergunte ao usuário **quais botões de rede social** ele deseja incluir (Instagram, TikTok, YouTube, Telegram, LinkedIn, Facebook, Pinterest, etc.)
- Para cada rede social escolhida, solicite o nome de usuário **sem @** (ex.: `eupeterson_` e não `@eupeterson_`). Informe: "Por favor, coloque sem o @, exemplo: eupeterson_"
- Trate via JS: adicione `@` ou monte a URL correta por rede (ex.: `https://instagram.com/` + nome)

**WhatsApp:**
- Se o usuário quiser botão de WhatsApp, solicite o número no formato `11999999999` (DDD + número, sem espaços ou caracteres especiais)
- Independente de como o usuário fornecer, **sempre formate para**: `https://wa.me/55` + número (ex.: `https://wa.me/5511999999999`)
- Solicite mensagem pré-definida para o link (ex.: "Olá, vim pelo site e quero saber mais!")

**Outros dados:**
- Localização (cidade/estado ou endereço completo) — se negócio local/presencial
- E-mail de contato
- **CTA principal** (abrir WhatsApp / checkout / formulário)
- **Urgência real** (vagas limitadas? prazo? desconto temporário?)

---

## ETAPA 5 — Análise de Nicho antes de Gerar

Antes de codificar, analise o nicho e tome decisões de design:

### 5.1 — Prova Social de Antes e Depois

**Nichos que EXIGEM antes/depois:** saúde, emagrecimento, estética, nutrição, dermatologia, fisioterapia, odontologia, academia, personal trainer, psicologia, terapias alternativas.

Nesses nichos:
- Inclua seção dedicada de "Antes e Depois" com estrutura de cards lado a lado
- Crie placeholders claros para imagens antes/depois com instruções ao usuário
- Priorize depoimentos com resultados mensuráveis e fotos

**Nichos que NÃO precisam de antes/depois:** consultoria financeira, advocacia, tecnologia, infoprodutos de produtividade, agências, B2B em geral.

### 5.2 — Google Maps para Negócios Locais

Se o negócio for presencial (clínica, salão, estúdio, loja, restaurante, etc.):
- Inclua seção "Como nos encontrar" com Google Maps embed simples (sem API key)
- Use o iframe embed do Google Maps: `https://maps.google.com/maps?q=[ENDEREÇO]&output=embed`
- Instrua o usuário a pegar o link embed direto do Google Maps (Compartilhar → Incorporar)

### 5.3 — Variação de Layout por Nicho

**NUNCA replique a mesma estrutura de seções em todas as LPs.** Varie o layout conforme o nicho:

| Nicho | Layout Hero | Grid de benefícios | Depoimentos |
|---|---|---|---|
| Saúde/Estética | Split (texto esquerda + foto direita) | Cards com ícone + número resultado | Slider com foto antes/depois |
| Coach/Mentor | Fullwidth centralizado com foto circular | Timeline horizontal | Vídeo embed + texto |
| Produto físico | Produto em destaque lateral | Lista comparativa | Grade de avaliações com estrelas |
| Serviço local | Mapa + endereço no hero | Processo em steps numerados | Google Reviews style |
| Infoproduto | Mockup digital animado | Checklist do que aprende | Print de resultados/alunos |
| B2B/Consultoria | Institucional clean | Logos de clientes parceiros | Cases com números e métricas |

Adapte também: ordem das seções, estilos de cards, tipos de CTA, quantidade de dobras prioritárias.

### 5.4 — FAQ Gerada por Nicho

Gere a FAQ automaticamente com base no nicho e nas dores/crenças do avatar. As perguntas devem responder as principais objeções. Exemplos por nicho:

- **Saúde/Emagrecimento**: "Funciona para quem tem hipotireoidismo?", "Preciso fazer dieta restritiva?", "Em quanto tempo vejo resultado?"
- **Infoproduto**: "Tenho quanto tempo para acessar?", "Funciona para iniciantes?", "E se eu não gostar?"
- **Serviço local**: "Qual o horário de funcionamento?", "Vocês atendem por plano de saúde?", "Preciso agendar?"
- **Consultoria/Mentoria**: "Como funciona o suporte?", "Quanto tempo dura o programa?", "É individual ou em grupo?"

Gere entre 5 e 8 perguntas relevantes ao nicho. Nunca use FAQs genéricas.

---

## ETAPA 6 — Geração da Landing Page

### 6.1 — Construção da Copy

Estruture a copy seguindo as **16 Dobras da Carta de Vendas do Evaldo Albuquerque**.
Consulte `references/16-palavras.md` para a estrutura completa.

A promessa central fornecida pelo usuário deve aparecer na headline do hero com destaque máximo.

### 6.2 — Design System Avançado

Monte o design system com base na identidade visual e modo (dark/light) escolhidos:

- **Paleta**: cor primária, secundária, fundo, fundo-alt, texto, destaque-CTA, gradiente hero
- **Tipografia**: **Montserrat obrigatório** para toda a página — títulos em 800/900, corpo em 400/500/600
- **Modo Dark**: fundos escuros (#0d0d0d, #111, #1a1a2e, #0f172a ou similar), textos claros
- **Modo Light**: fundos claros (#fff, #f8f9fa, #fafafa ou similar), textos escuros
- **Efeitos visuais**: glassmorphism em cards, gradientes radiais no hero, blobs SVG decorativos de fundo

### 6.3 — Regras Obrigatórias de Codificação

Consulte `references/html-structure.md` para template base, design system e biblioteca SVG.
Consulte `references/advanced-components.md` para animações avançadas, sticky bar, popup, countdown.

**Regras de fonte:**
- Sempre importar: `family=Montserrat:ital,wght@0,400;0,500;0,600;0,700;0,800;0,900;1,400&display=swap`
- CSS: `--fonte-titulo: 'Montserrat', sans-serif; --fonte-corpo: 'Montserrat', sans-serif;`

**Regras de botão — CRÍTICO para evitar layout quebrado:**
- Textos de botão: **máximo 4-5 palavras** (ex: "Quero Começar Agora" ✓, "Clique aqui para acessar o programa completo com desconto" ✗)
- Sempre use `display: inline-flex; white-space: nowrap; width: fit-content;` nos botões
- Em mobile, botão CTA pode ser `width: 100%` mas com `max-width: 360px; margin: 0 auto; display: flex;`
- **Nunca** deixar texto de botão quebrar em duas linhas — se o texto for longo, reduza-o

**Regras de animação de scroll — fluida e leve:**
- Use `scroll-behavior: smooth` no `html`
- Implemente scroll reveal com `IntersectionObserver`, `threshold: 0.12` e `transition: opacity 0.65s cubic-bezier(0.16, 1, 0.3, 1), transform 0.65s cubic-bezier(0.16, 1, 0.3, 1)`
- Adicione `will-change: transform, opacity` nos elementos `.reveal` para melhor performance
- Nada de animações bruscas, saltitantes ou pesadas — leve e elegante

**Demais regras:**
- **Mobile-first**: base 375px, tablet 600px, desktop 768px+
- **HTML5 semântico** mapeado às dobras
- **CSS custom properties** para todo o design system
- **SVG inline** para TODOS os ícones e elementos decorativos
- **Sem frameworks externos** — HTML/CSS/JS puro
- **Sticky CTA bar** após scroll de 300px
- **Botão WhatsApp flutuante** com pulso animado (sempre com link `https://wa.me/55...`)
- **Pop-up exit intent** se houver isca/oferta especial
- **Countdown** se houver urgência real com data
- **Open Graph meta tags** completas

### 6.4 — Redes Sociais no Footer e Header

Para cada rede social que o usuário escolheu:
- Gere ícone SVG inline correspondente
- Monte a URL via JS: `const nomeUsuario = 'eupeterson_'; const urlInsta = 'https://instagram.com/' + nomeUsuario;`
- Abrir em `target="_blank" rel="noopener noreferrer"`

### 6.5 — Seções Extras (incluir conforme dados do usuário)

| Seção | Quando incluir |
|---|---|
| Sticky CTA Bar | Sempre |
| Countdown Timer | Quando há urgência real com data |
| Pop-up Exit Intent | Quando há isca gratuita ou oferta especial |
| Antes e Depois | Nichos de saúde, estética, transformação física/financeira |
| Carrossel de Logos | Quando há parceiros/clientes corporativos |
| Google Maps embed | Quando o negócio é presencial/local |
| Vídeo Embed | Quando há link YouTube/Vimeo |
| Formulário de Captura | Quando o CTA for captura de lead |
| Foto do profissional/produto | Sempre que o usuário confirmar que tem foto |

### 6.6 — Entrega

Entregue o arquivo HTML completo e autocontido (CSS no `<head>`, JS antes de `</body>`).

Após entregar, pergunte se o usuário quer ajustes em:
- Copy (texto e headlines)
- Cores, tipografia ou estilo visual
- Estrutura de seções / layout
- Adição de depoimentos, FAQ ou formulário
- Substituição de placeholders por conteúdo real (fotos, antes/depois, mapa)

---

## Referências desta skill

- `references/16-palavras.md` — Estrutura completa das 16 dobras de copy persuasiva
- `references/html-structure.md` — Template base HTML, design system e biblioteca SVG inline
- `references/advanced-components.md` — Componentes avançados: animações, sticky bar, popup, countdown, glassmorphism

---

## Dicas de qualidade

- **Nunca** use templates genéricos. Cada LP deve ser única para o nicho e persona.
- Use **prova social** sempre que o usuário fornecer — e para nichos de saúde, priorize antes/depois com métricas.
- O **CTA** deve aparecer em pelo menos 3 pontos diferentes da página.
- A **headline principal** deve conter a transformação desejada (promessa central), não o produto.
- **SVG decorativos** (blobs, ondas, gradientes) elevam o visual sem peso de imagens.
- Mantenha o **carregamento rápido**: SVG inline, CSS crítico no `<head>`, lazy loading em imagens.
- **Glassmorphism** em cards eleva a percepção de qualidade.
- Use **`clamp()`** para tamanhos de fonte responsivos.
- Em mobile, garanta que botões CTA tenham **mínimo de 48px de altura** (tap target acessível).
- **Textos de botão** devem ser curtos e com verbo de ação — nunca deixe quebrar linha dentro do botão.
- **Montserrat** é a única fonte autorizada — não substitua por Inter, Poppins ou qualquer outra.
- A **animação de scroll** deve ser fluida e leve — cubic-bezier suave, nada brusco ou saltitante.
- **Dark/Light mode** impacta todo o design system — ajuste fundos, textos, bordas, sombras e glassmorphism de acordo.
- **WhatsApp**: sempre formate o número para `https://wa.me/55` + DDD + número, independente do formato enviado.
- **Redes sociais**: trate o @ via JS, nunca peça ao usuário para incluir manualmente na URL.
