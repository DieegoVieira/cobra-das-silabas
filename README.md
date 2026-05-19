# 🐍 Cobra das Sílabas — Versão Web

**Cobra das Sílabas** é um jogo educativo que combina a mecânica clássica do jogo da cobrinha com exercícios de consciência fonológica e silábica. Foi desenvolvido em **Godot 4.6** e exportado para **HTML5**, podendo ser jogado diretamente no navegador.

> 🎯 Projetado especialmente para apoiar a alfabetização de crianças — incluindo crianças com necessidades especiais de aprendizagem.

---

## 🎮 Objetivo do Jogo

O jogador controla uma cobrinha em um cenário de grade. A cada rodada, uma **palavra** é apresentada junto com uma imagem ilustrativa, e esferas com sílabas aparecem espalhadas pelo campo. O objetivo é guiar a cobra até a **sílaba correta** que completa a palavra, evitando as sílabas erradas.

- ✅ **Acertou?** A cobra cresce, confetes explodem e uma nova rodada começa.
- ❌ **Errou?** A cobra encolhe, perde uma vida e uma tela de correção mostra a sílaba certa.

### Níveis de Dificuldade

| Característica         | 🟢 Fácil       | 🟡 Médio        | 🔴 Difícil      |
|------------------------|----------------|-----------------|-----------------|
| Velocidade             | Lenta (0.5s)   | Moderada (0.4s) | Rápida (0.3s)   |
| Vidas                  | 5              | 4               | 3               |
| Sílabas na grade       | 3              | 4               | 4               |
| Atravessa paredes      | Sim            | Sim             | Não             |
| Auto-colisão           | Não            | Sim             | Sim             |
| Mecânica               | 1ª sílaba      | 1ª sílaba       | Todas em ordem  |

---

## 🗂 Estrutura dos Arquivos

Este repositório contém a **exportação HTML5** do jogo, pronta para hospedagem em qualquer servidor web estático (GitHub Pages, Netlify, Vercel, etc).

```
cobra-das-silabas/
├── index.html                       # Página principal do jogo
├── index.js                         # Engine Godot compilada (JavaScript)
├── index.wasm                       # Engine Godot compilada (WebAssembly)
├── index.pck                        # Pacote de recursos do jogo (cenas, scripts, imagens, áudios)
├── index.png                        # Splash screen de carregamento
├── index.icon.png                   # Favicon do jogo
├── index.apple-touch-icon.png       # Ícone para dispositivos Apple
├── index.audio.worklet.js           # Web Audio worklet (processamento de áudio)
├── index.audio.position.worklet.js  # Web Audio worklet (posição espacial)
└── README.md                        # Este arquivo
```

### Explicação dos Componentes

| Arquivo | Tipo | Descrição |
|---------|------|-----------|
| `index.html` | HTML | Ponto de entrada da aplicação. Configura o canvas WebGL, exibe a splash screen durante o carregamento e inicializa a engine Godot. |
| `index.js` | JavaScript (~273 KB) | Engine Godot 4.6 compilada para web via Emscripten. Gerencia o ciclo de vida do jogo, input, renderização e áudio. |
| `index.wasm` | WebAssembly (~34 MB) | Binário compilado da engine Godot. Contém toda a lógica de renderização, física e execução de GDScript em formato nativo para o navegador. |
| `index.pck` | Godot Pack (~46 MB) | Pacote com todos os recursos do jogo: scripts GDScript, cenas (.tscn), imagens das palavras (28 ilustrações), sprites da cobra mascote, background, efeitos sonoros (WAV) e músicas de fundo (OGG). |
| `index.audio.*.js` | JavaScript | Web Workers para processamento de áudio em thread separada, garantindo reprodução suave sem travar o jogo. |

---

## 🚀 Como Executar

### Opção 1 — GitHub Pages

1. Ative o GitHub Pages nas configurações do repositório
2. Selecione a branch `main` e a pasta `/` (root)
3. Acesse pelo link gerado: `https://dieegovieira.github.io/cobra-das-silabas/`

### Opção 2 — Servidor Local

Como o jogo usa WebAssembly e SharedArrayBuffer, é necessário um servidor HTTP com os headers corretos. Você pode usar:

```bash
# Python
python -m http.server 8000

# Node.js (npx)
npx serve .
```

Depois acesse `http://localhost:8000` no navegador.

> ⚠️ **Nota:** Abrir o `index.html` diretamente no navegador (via `file://`) **não funciona** devido a restrições de segurança (CORS) com arquivos `.wasm` e `.pck`.

---

## 🛠 Tecnologias

| Tecnologia | Uso |
|---|---|
| **Godot 4.6** | Engine de jogo (desenvolvimento original) |
| **GDScript** | Linguagem de programação do jogo |
| **HTML5 + Canvas** | Renderização no navegador via WebGL |
| **WebAssembly** | Execução nativa da engine no navegador |
| **Web Audio API** | Sistema de áudio com worklets dedicados |
| **Emscripten** | Compilação C++ → WebAssembly |

---

## 🧠 Contribuição Educacional

O jogo trabalha competências essenciais da alfabetização alinhadas à **BNCC**:

- **Consciência Fonológica** — Identificação e discriminação de sílabas
- **Associação Imagem-Palavra** — Conexão entre significante e significado
- **Progressão Gradual** — Três níveis com complexidade crescente
- **Feedback Construtivo** — Tela de correção transforma erros em aprendizagem
- **Engajamento Multissensorial** — Estímulos visuais, auditivos e motores

---

## 📜 Licença

Este projeto foi desenvolvido com fins educacionais.

---

<p align="center">
  Desenvolvido com 💚 para a educação inclusiva brasileira
</p>
