# Histórico de Mudanças (Changelog)

Todas as alterações notáveis deste projeto estão documentadas neste arquivo.

O formato segue as diretrizes do [Keep a Changelog 1.1.0](https://keepachangelog.com/pt-BR/1.1.0/) e o versionamento segue o [Semantic Versioning (SemVer)](https://semver.org/lang/pt-BR/).

---

## [Não Lançado] — Mudanças Planejadas

### Planejado para v1.4.0 (Melhorias de Gameplay)
- **Power-ups no campo espacial**:
  - *Escudo Defletor*: absorve 1 impacto de meteoro sem perder vida.
  - *Tiro Duplo / Turbo*: aumenta temporariamente a cadência ou largura dos disparos de laser.
  - *Ímã de Energia*: atrai esferas próximas para a nave por tempo limitado.
- **Sistema de Combo**: bônus progressivo ao coletar esferas em sequência sem sofrer danos.
- **Indicador de Recorde Pessoal vs. Global** na tela inicial e de fim de jogo.

### Planejado para v1.5.0 (Conteúdo, Offline e Qualidade)
- **Eventos de Chefe (Boss Waves)** a cada 5 fases com barra de vida e recompensa especial.
- **Suporte PWA (Progressive Web App)**:
  - Criação de `manifest.webmanifest` e `sw.js` (*Service Worker*) para instalação em celular Android/iOS e execução 100% offline.
- **Tabela `achievements` no SQLite**: medalhas desbloqueáveis (ex.: *Primeiro Meteoro Destruído*, *Fase 5 Alcançada*, *1.000 Pontos*).
- **Feedback Háptico e Gamepad**: vibração opcional (`navigator.vibrate`) em colisões/explosões no celular e suporte à `Gamepad API`.

### Planejado para v2.0.0 (Infraestrutura e Automação)
- **Ranking Global Online (Opcional)**: sincronização assíncrona com serviço em nuvem mantendo o SQLite local para uso offline.
- **Testes Automatizados E2E** com Playwright cobrindo fluxo completo de jogo, persistência SQLite, salvamento/retomada e responsividade mobile.
- **Pipeline CI/CD** com GitHub Actions para validação automática e publicação contínua no GitHub Pages.

---

## [1.3.0] - 2026-12-09

### Adicionado
- **Salvar Jogo em Andamento**:
  - Botão `💾 Salvar` (`#btnSaveGame`) no HUD superior com confirmação visual não bloqueante (`#saveToast`).
  - Nova tabela `saved_games` no arquivo `coletor_espacial.sqlite` e no schema do `dbManager` em `index.html`.
  - Banner **Partida Salva** (`#savedGameBanner`) na tela inicial com botões **▶ CONTINUAR JOGO SALVO** (`#btnResumeSaved`) e descarte (`#btnDeleteSaved`).
  - Serialização normalizada (coordenadas proporcionais à tela) da posição da nave e de todos os objetos em queda para restauração responsiva em qualquer resolução.
- **Sair / Abandonar Partida**:
  - Botão `🚪 Sair` (`#btnQuitGame`) no HUD e atalho `Esc` durante o jogo.
  - Modal de pausa `#quitModal` com estado `state.mode = 'paused'`, oferecendo **💾 Salvar e Sair**, **🚪 Abandonar Partida** e **▶ Continuar Jogando**.
- **Movimento para Frente**:
  - Botão **▲ FRENTE** (`#btnForward`) na barra inferior e suporte às teclas `▲` / `W` (além de `▼` / `S` para recuo).
  - Arrastar o dedo no Canvas agora controla a nave em 2D (eixos X e Y), respeitando os limites seguros da tela (`player.minY` até `player.baseY`).
  - Retorno suave automático para a linha de base ao soltar os controles e aumento visual da chama do propulsor durante a aceleração frontal.
- **Combate com Tiros contra Meteoros**:
  - Botão **🔥 ATIRAR** (`#btnShoot`) na barra inferior e suporte às teclas `Espaço`, `F` e `X` (toque único ou disparo contínuo com `LASER_COOLDOWN = 0.24s`).
  - Lasers estilizados por nave (`getLaserStyle()`) que destroem apenas meteoros (`POINTS_PER_METEOR_KILL = 5` pontos, explosão de partículas e som sintetizado `playSoundExplosion()`), atravessando esferas de energia sem danificá-las.

### Alterado
- HUD superior (`#hud`) reorganizado em duas linhas compactas para acomodar os controles de **Salvar**, **Sair** e **Som** sem poluir telas pequenas.
- Barra inferior (`#controlsBar`) expandida para grade 2×2 com os botões **▲ FRENTE**, **🔥 ATIRAR**, **◀ ESQUERDA** e **DIREITA ▶**.
- Partidas finalizadas em `triggerGameOver()` limpam automaticamente o slot `saved_games`.

---

## [1.2.0] - 2026-12-09

### Adicionado
- **Cadastro de Piloto na Tela Inicial**: campo obrigatório `#playerNameInput` com validação inline e carregamento automático do último piloto ativo.
- **Seleção de Avatar**: 6 avatares vetoriais inline (`astronauta`, `alien`, `robo`, `gato`, `comandante`, `estrela`) exibidos no HUD, Game Over e Ranking.
- **Seleção de Nave**: 5 naves distintas em SVG e renderização própria no Canvas (`falcao`, `fenix`, `esmeralda`, `nebulosa`, `ovni`).
- **Banco de Dados SQLite3 Integrado**:
  - Criação do arquivo `coletor_espacial.sqlite` com as tabelas `players`, `scores` e `app_state`.
  - Integração de `sql.js` (`1.12.0` WebAssembly) em `index.html` com persistência em `localStorage` via Base64 em blocos de 32 KB e fallback JSON offline.
  - Modal **🏆 Ranking & Banco SQLite** (`#rankingModal`) com Top 10 e ações **💾 Baixar `.sqlite`** e **📂 Carregar `.sqlite`**.

### Corrigido
- Bloqueio de atalhos de teclado (`ArrowLeft`, `ArrowRight`, `A`, `D`, `Espaço`) enquanto o foco está no campo de nome ou quando o modal de ranking está aberto.

---

## [1.1.0] - 2026-12-09

### Adicionado
- Card de créditos do desenvolvedor na tela inicial (`#startScreen`) com nome, telefone e e-mail clicáveis.

### Alterado
- Adicionado suporte a rolagem vertical (`overflow-y-auto`) na `#startScreen` para evitar cortes em telas de celular com menor altura.

---

## [1.0.0] - 2026-12-09

### Adicionado
- Versão inicial completa do **Coletor Espacial 2D** em arquivo único (`index.html`) com Tailwind CSS e HTML5 Canvas.
- Fundo espacial escuro com estrelas cintilantes em 3 camadas de paralaxe.
- Mecânica de coleta de **Esferas de Energia** (`+10` pontos) e colisão com **Meteoros** (`-1` vida, 3 vidas iniciais, `1.2s` de invulnerabilidade e tremor de tela).
- Progressão de fases (`Fase 1`, `Fase 2`, ...) a cada `100` pontos com aumento de velocidade e frequência.
- Telas de Início, HUD de Jogo e Fim de Jogo (*Game Over*) com recorde persistido em `localStorage`.
- Controles para PC (setas `◀ ▶`) e celular (arrastar o dedo ou botões grandes na base).
- Efeitos sonoros sintetizados com Web Audio API.
