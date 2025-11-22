# Protótipo Low-Fidelity — AR Cap Try-On

Data: 22/11/2025

## 1. Conceito da aplicação

Nome: AR Cap Try-On

Resumo: Aplicativo de Realidade Aumentada que permite ao usuário experimentar virtualmente um boné (cap) sobre a própria cabeça usando um marcador físico ou detecção de superfície. Resolve o problema de compras online de acessórios sem prova física, oferecendo uma pré-visualização rápida da aparência e do caimento.

Público-alvo: compradores de moda online, lojas e quiosques de demonstração.

Problema que resolve: reduz devoluções por incompatibilidade estética e melhora confiança na compra online de bonés.

Experiência oferecida: colocar um boné virtual sobre a própria cabeça, ajustar escala com press-and-hold, alternar variantes (cores) com tap e salvar uma foto para compartilhar/comprar.

## 2. Método Low-fi escolhido

Escolhi: Storyboards Espaciais (6 painéis). Motivo: comunica claramente sequência de interações no espaço físico e permite validar fluxo sem precisar montar recortes físicos; além disso já existe um modelo 3D (`Cap.glb`) no projeto para futura digitalização.

## 3. Storyboard — 6 painéis

Cada painel abaixo ilustra a cena, ação do usuário e resposta do sistema. Os desenhos são deliberadamente simples (low-fidelity) e servem como guia para montar um protótipo PapAR posteriormente.

### Painel 1 — Abertura / Onboarding
<svg width="720" height="180" xmlns="http://www.w3.org/2000/svg">
  <rect width="720" height="180" fill="#fff" stroke="#000"/>
  <text x="20" y="30" font-size="18" font-family="Arial">1) Abrir app e apontar para o marcador</text>
  <rect x="20" y="45" width="200" height="110" fill="#eee" stroke="#000"/>
  <text x="40" y="95" font-size="14" font-family="Arial">Visor da câmera</text>
  <rect x="260" y="60" width="120" height="120" fill="#000"/>
  <text x="260" y="200" font-size="12" font-family="Arial">(marcador impresso)</text>
</svg>

Descrição: o usuário liga a câmera e vê instruções "Aponte para o marcador". Ao localizar o marcador, o modelo virtual será ancorado.

---

### Painel 2 — Boné aparece sobre o marcador
<svg width="720" height="180" xmlns="http://www.w3.org/2000/svg">
  <rect width="720" height="180" fill="#fff" stroke="#000"/>
  <text x="20" y="30" font-size="18" font-family="Arial">2) Boné 3D surge alinhado ao marcador</text>
  <circle cx="120" cy="110" r="36" fill="#222"/>
  <rect x="80" y="60" width="80" height="20" fill="#222"/>
  <text x="220" y="90" font-size="14">Ícones: Hold to resize • Tap to change color</text>
</svg>

Descrição: o modelo virtual aparece posicionado; há dicas visuais para as interações disponíveis.

---

### Painel 3 — Press-and-hold para aumentar escala
<svg width="720" height="180" xmlns="http://www.w3.org/2000/svg">
  <rect width="720" height="180" fill="#fff" stroke="#000"/>
  <text x="20" y="30" font-size="18" font-family="Arial">3) Press-and-hold (segurar) para aumentar escala</text>
  <g>
    <circle cx="140" cy="110" r="24" fill="#444"/>
    <circle cx="200" cy="110" r="30" fill="#444" opacity="0.8"/>
    <circle cx="260" cy="110" r="36" fill="#444" opacity="0.6"/>
  </g>
  <rect x="50" y="140" width="220" height="12" fill="#ddd" stroke="#000"/>
  <rect x="50" y="140" width="120" height="12" fill="#3a86ff"/>
  <text x="280" y="152" font-size="12">Barra de progresso</text>
</svg>

Descrição: enquanto o usuário segura, o boné cresce; barra mostra nível de escala.

---

### Painel 4 — Tap para alternar cor / pulse
<svg width="720" height="180" xmlns="http://www.w3.org/2000/svg">
  <rect width="720" height="180" fill="#fff" stroke="#000"/>
  <text x="20" y="30" font-size="18" font-family="Arial">4) Tap: muda variante (cor) ou executa pulso</text>
  <g>
    <rect x="80" y="60" width="120" height="40" rx="12" fill="#e63946"/>
    <rect x="220" y="60" width="120" height="40" rx="12" fill="#2a9d8f"/>
  </g>
  <text x="360" y="90" font-size="14">Antes → Depois</text>
</svg>

Descrição: toque curto alterna cor; um pulso rápido destaca o objeto.

---

### Painel 5 — Ajustes finos e confirmação
<svg width="720" height="180" xmlns="http://www.w3.org/2000/svg">
  <rect width="720" height="180" fill="#fff" stroke="#000"/>
  <text x="20" y="30" font-size="18" font-family="Arial">5) Ajuste fino (botões +/−) e confirmar</text>
  <rect x="60" y="60" width="160" height="80" fill="#f1f1f1" stroke="#000"/>
  <text x="80" y="100" font-size="14">Botões +  −  para subir/baixar</text>
  <rect x="280" y="110" width="120" height="30" rx="6" fill="#3a86ff"/>
  <text x="310" y="130" font-size="14" fill="#fff">Confirmar</text>
</svg>

Descrição: controle de posição vertical e botão de confirmação.

---

### Painel 6 — Final / salvar / reset
<svg width="720" height="180" xmlns="http://www.w3.org/2000/svg">
  <rect width="720" height="180" fill="#fff" stroke="#000"/>
  <text x="20" y="30" font-size="18" font-family="Arial">6) Salvar foto / Comprar • Reset quando marcador perdido</text>
  <rect x="60" y="60" width="120" height="80" rx="8" fill="#2a9d8f"/>
  <text x="70" y="100" font-size="14" fill="#fff">Salvar foto</text>
  <rect x="210" y="60" width="120" height="80" rx="8" fill="#e76f51"/>
  <text x="230" y="100" font-size="14" fill="#fff">Comprar</text>
  <text x="380" y="110" font-size="12">Se marcador removido → fade out + reset</text>
</svg>

Descrição: opções finais e comportamento de reset quando o marcador não é detectado.

