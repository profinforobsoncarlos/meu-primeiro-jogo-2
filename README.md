# 🚀 Coletor Espacial 2D

![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas%202D-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQLite3](https://img.shields.io/badge/SQLite3-sql.js%201.12.0-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-22C55E?style=flat-square)

**Coletor Espacial 2D** é um jogo arcade espacial 2D responsivo para navegador (Desktop e Mobile), desenvolvido em arquitetura *single-file* (`index.html`) com banco de dados relacional **SQLite3** integrado no cliente via WebAssembly (`sql.js`). O jogador personaliza seu piloto, escolhe avatar e nave espacial, coleta esferas de energia, avança de fase a cada 100 pontos, enfrenta meteoros com disparos de laser e pode salvar/retomar partidas a qualquer momento.

---

## 📋 Índice

1. [Funcionalidades Principais](#-funcionalidades-principais)
2. [Tecnologias e Arquitetura](#-tecnologias-e-arquitetura)
3. [Estrutura do Projeto](#-estrutura-do-projeto)
4. [Como Executar](#-como-executar)
5. [Controles (PC e Celular)](#-controles-pc-e-celular)
6. [Regras e Balanceamento](#-regras-e-balanceamento)
7. [Banco de Dados SQLite3](#-banco-de-dados-sqlite3)
8. [Qualidade, Segurança e Performance](#-qualidade-segurança-e-performance)
9. [Roadmap — Mudanças Planejadas](#-roadmap--mudanças-planejadas)
10. [Histórico de Mudanças](#-histórico-de-mudanças)
11. [Contribuição, Licença e Contato](#-contribuição-licença-e-contato)

---

## ✨ Funcionalidades Principais

- **Personalização de Piloto**:
  - Nome obrigatório do jogador (`#playerNameInput`, até 20 caracteres), restaurado automaticamente a partir do último perfil salvo.
  - **6 Avatares em SVG**: *Astronauta*, *Alienígena*, *Robô Cyber*, *Gato Espacial*, *Comandante* e *Guardião*.
  - **5 Naves Jogáveis** (prévia em SVG + renderização 2D própria no Canvas): *Falcão Azul*, *Fênix Solar*, *Viper Esmeralda*, *Cruzeiro Nebulosa* e *Disco Órbita*.
- **Jogabilidade Arcade 2D**:
  - Campo estelar em 3 camadas de paralaxe com efeito de cintilação e nebulosas.
  - Movimentação lateral e avanço frontal (`▲ FRENTE`) para se antecipar na coleta ou desvio.
  - Sistema de disparo de lasers (`🔥 ATIRAR`) personalizado por nave para destruir meteoros antes da colisão.
  - Progressão dinâmica de fases (`Fase 1`, `Fase 2`, `Fase 3`...) a cada `100` pontos.
- **Gestão de Partida**:
  - **Salvar em Andamento (`💾 Salvar`)**: grava estado completo da partida na tabela `saved_games` do SQLite e permite retomar depois pelo banner **Partida Salva** na tela inicial.
  - **Pausa e Saída (`🚪 Sair`)**: modal de confirmação (`#quitModal`) com opções *Salvar e Sair*, *Abandonar Partida* e *Continuar Jogando*.
- **Persistência SQLite3 & Ranking**:
  - Ranking **Top 10** (`#rankingModal`) armazenado em banco **SQLite3** real.
  - Botões para **baixar (`💾 Baixar .sqlite`)** e **carregar (`📂 Carregar .sqlite`)** o arquivo `coletor_espacial.sqlite`.
- **Áudio Sintetizado sem Assets Externos**:
  - Efeitos sonoros gerados em tempo real via **Web Audio API** (coleta, disparo de laser, explosão, dano, subida de fase e *Game Over*), com botão para silenciar no HUD.

---

## 🛠 Tecnologias e Arquitetura

| Camada | Tecnologia | Papel no Projeto |
| :--- | :--- | :--- |
| **Interface e Layout** | HTML5 + Tailwind CSS (CDN) | Telas responsivas, HUD, modais e controles *touch-friendly* |
| **Motor Gráfico** | HTML5 Canvas 2D | Renderização 60 FPS com escalonamento HiDPI (`devicePixelRatio`) |
| **Lógica do Jogo** | JavaScript Vanilla (`ES6+`, `'use strict'`) | Máquina de estados, física, colisões, partículas e controles |
| **Banco de Dados** | SQLite3 + `sql.js` (`1.12.0` WASM) | Persistência relacional no navegador compatível com `coletor_espacial.sqlite` |
| **Armazenamento Local** | Web Storage (`localStorage`) | Persistência binária Base64 do banco SQLite + fallback offline |
| **Áudio** | Web Audio API | Síntese procedural de efeitos sonoros sem arquivos MP3/WAV |

Para detalhes técnicos, diagramas Mermaid (arquitetura, máquina de estados e DER), fórmulas de física e especificações futuras, consulte [`docs/ARQUITETURA.md`](./docs/ARQUITETURA.md).

---

## 📁 Estrutura do Projeto

```text
meu-primeiro-jogo/
├── index.html               # Aplicação completa do jogo (UI, Canvas, Lógica, Web Audio e sql.js)
├── coletor_espacial.sqlite  # Banco de dados SQLite3 inicial com o schema oficial
├── README.md                # Documentação principal do projeto
├── CHANGELOG.md             # Registro completo de versões implementadas e mudanças planejadas
├── CONTRIBUTING.md          # Guia de contribuição, padrões de código e checklist de QA
├── LICENSE                  # Licença MIT
└── docs/
    └── ARQUITETURA.md       # Documentação técnica detalhada, diagramas e modelo de dados
```

---

## ▶ Como Executar

### 1. Execução Direta (Zero Configuração)
1. Faça o download ou clone este repositório.
2. Abra o arquivo `index.html` diretamente no navegador (Chrome, Edge, Firefox ou Safari, no PC ou celular).

> **Nota sobre compartilhamento:** Ao enviar apenas o `index.html` para outra pessoa, o jogo funciona normalmente e cria o banco SQLite no navegador dela. Caso deseje compartilhar seu ranking já preenchido, exporte o arquivo `.sqlite` pelo modal **Ranking / DB** e peça para o destinatário importá-lo.

### 2. Execução via Servidor Local (Recomendado para carregar `coletor_espacial.sqlite` inicial via `fetch`)
Com PHP instalado:
```bash
php -S localhost:8000
```
Ou com Node.js:
```bash
npx serve .
```
Depois acesse `http://localhost:8000` (ou a porta exibida no terminal).

### 3. Deploy em Produção (Hospedagem Estática)
Como o projeto é 100% estático no cliente, basta publicar a raiz do repositório em:
- **GitHub Pages**
- **Vercel**
- **Netlify**
- **Cloudflare Pages**

---

## 🎮 Controles (PC e Celular)

| Ação | Computador (Teclado) | Celular / Mouse (Tela) |
| :--- | :--- | :--- |
| **Mover para Esquerda** | `◀` ou `A` | Botão **◀ ESQUERDA** ou arrastar o dedo |
| **Mover para Direita** | `▶` ou `D` | Botão **DIREITA ▶** ou arrastar o dedo |
| **Avançar para Frente** | `▲` ou `W` | Botão **▲ FRENTE** ou arrastar o dedo para cima |
| **Recuar para Base** | `▼` ou `S` | Soltar botão **▲ FRENTE** (retorno suave automático) |
| **Atirar nos Meteoros** | `Espaço`, `F` ou `X` | Botão **🔥 ATIRAR** (toque ou segure) |
| **Pausar / Sair** | `Esc` | Botão **🚪 Sair** no HUD |
| **Iniciar / Reiniciar** | `Enter` ou `Espaço` (nas telas de menu) | Botão **JOGAR AGORA** / **JOGAR DE NOVO** |

---

## 🎯 Regras e Balanceamento

| Elemento / Evento | Efeito | Parâmetro no Código |
| :--- | :--- | :--- |
| **Esfera de Energia** (Verde/Azul) | Soma **+10 pontos** | `POINTS_PER_ORB = 10` |
| **Meteoro destruído por Laser** | Soma **+5 pontos** | `POINTS_PER_METEOR_KILL = 5` |
| **Colisão com Meteoro** | Perde **1 vida** + `1.2s` de invulnerabilidade | `INITIAL_LIVES = 3` |
| **Cadência de Tiro** | Intervalo mínimo de `0.24s` entre disparos | `LASER_COOLDOWN = 0.24` |
| **Passagem de Fase** | Sobe de fase a cada **100 pontos** e acelera objetos | `POINTS_PER_LEVEL = 100` |

*Lasers atravessam esferas de energia sem destruí-las, atingindo exclusivamente meteoros.*

---

## 🗄 Banco de Dados SQLite3

O banco `coletor_espacial.sqlite` utiliza 4 tabelas principais:

- `players`: Cadastro único por nome (case-insensitive), avatar selecionado, nave preferida, melhor pontuação e total de partidas.
- `scores`: Histórico completo de partidas finalizadas para composição do **Ranking Top 10**.
- `saved_games`: Slot persistente (`id = 1`) com snapshot JSON normalizado da partida em andamento (posição relativa da nave, vidas, pontos, fase e objetos na tela).
- `app_state`: Metadados de sessão (ex.: `last_player_name`).

Em ambientes sem internet onde o WebAssembly `sql.js` não possa ser carregado, o `dbManager` ativa automaticamente o modo de fallback em `localStorage` para manter o jogo totalmente funcional.

---

## 🛡 Qualidade, Segurança e Performance

- **Consultas SQL Parametrizadas**: Todas as operações no `dbManager` utilizam placeholders `?` com `stmt.bind(params)` e `db.run(sql, params)`, prevenindo injeção de SQL por nomes de usuário ou arquivos importados.
- **Validação na Importação**: O carregamento de `.sqlite` verifica a assinatura mágica binária `SQLite format 3` nos primeiros 15 bytes e garante o schema com `CREATE TABLE IF NOT EXISTS`.
- **Serialização Segura**: Conversão binário-para-Base64 em blocos de 32 KB (`0x8000`), evitando estouro de pilha (*call stack overflow*) em bancos maiores.
- **Renderização Estável**: Loop com `requestAnimationFrame`, limitação de delta-time (`dt <= 0.05s`) contra saltos após troca de aba e escala HiDPI limitada a `dpr <= 2`.
- **Isolamento de Atalhos**: Atalhos de movimento e disparo são suspensos automaticamente enquanto o usuário digita no campo de nome ou interage com modais.

---

## 🗺 Roadmap — Mudanças Planejadas

### Curto Prazo (v1.4.0)
- **Power-ups Coletáveis**: Escudo temporário de energia, imã de esferas e tiro duplo/triplo temporário.
- **Combo de Coleta**: Multiplicador de pontuação ao coletar esferas consecutivas sem perder vidas.
- **Indicador de Recorde Pessoal no HUD**: Diferenciar recorde individual do piloto e recorde global do banco.

### Médio Prazo (v1.5.0)
- **Chefões (Boss Waves)** a cada 5 fases com barra de vida e padrões especiais de ataque.
- **Modo PWA & 100% Offline**: Inclusão de `manifest.webmanifest`, `Service Worker` e empacotamento local opcional de Tailwind/WASM para jogar sem conexão.
- **Sistema de Conquistas (Achievements)** persistido em nova tabela `achievements` no SQLite.
- **Suporte a Gamepad (Joystick USB/Bluetooth)** via `Gamepad API` e opção de vibração tátil (`navigator.vibrate`) no celular.

### Longo Prazo (v2.0.0)
- **Ranking Global na Nuvem (Opcional)**: Sincronização opcional com backend serverless (ex.: Supabase/Firebase) mantendo o SQLite local para modo offline.
- **Suíte Automatizada de Testes E2E** com Playwright (cobertura de fluxo de início, coleta, tiro, pausa, salvamento e exportação SQLite) e pipeline CI/CD no GitHub Actions.

---

## 📝 Histórico de Mudanças

- **v1.3.0 (2026-12-09)**: Salvamento e retomada de partida em andamento (`saved_games`), modal de pausa/abandono (`🚪 Sair`), movimento para frente (`▲ FRENTE` / drag 2D) e disparos de laser contra meteoros (`🔥 ATIRAR`).
- **v1.2.0 (2026-12-09)**: Cadastro de piloto, 6 avatares SVG, 5 naves customizadas, integração SQLite3 (`sql.js` + `coletor_espacial.sqlite`), ranking Top 10 e exportar/carregar `.sqlite`.
- **v1.1.0 (2026-12-09)**: Adição do card de créditos do desenvolvedor na tela inicial.
- **v1.0.0 (2026-12-09)**: Versão inicial do jogo 2D em arquivo único com estrelas paralaxe, esferas, meteoros, fases e controles PC/mobile.

Veja o detalhamento completo em [`CHANGELOG.md`](./CHANGELOG.md).

---

## 🤝 Contribuição, Licença e Contato

- **Como contribuir**: Leia [`CONTRIBUTING.md`](./CONTRIBUTING.md) antes de abrir Pull Requests.
- **Licença**: Distribuído sob a licença **MIT** — veja [`LICENSE`](./LICENSE) (`Copyright (c) 2026 ROBSON CARLOS CORREA DA SILVA`).
- **Desenvolvedor**:
  - **Nome**: Robson Carlos
  - **Telefone / WhatsApp**: `(92)98597-3518`
  - **E-mail**: `profrobosncarlos2024@gmail.com`
