# 🏗 Arquitetura Técnica — Coletor Espacial 2D

Este documento descreve a arquitetura de software, o fluxo de estados, a modelagem de dados SQLite3, os parâmetros de física/jogabilidade, os controles de segurança e o plano técnico de evolução do **Coletor Espacial 2D**.

---

## 1. Visão Arquitetural

O projeto adota o padrão **Zero-Build Single-File Web App** (`index.html`) acoplado a um banco relacional portátil (`coletor_espacial.sqlite`). Toda a lógica roda no cliente (*client-side*), permitindo abertura direta via `file://`, hospedagem estática em qualquer CDN ou execução com servidor HTTP local.

```mermaid
flowchart TD
    UI["Camada de UI & Overlays (HTML + Tailwind CSS)"]
    Input["Gerenciador de Entradas (Teclado, Pointer 2D, Botões Touch)"]
    Loop["Game Loop (requestAnimationFrame + Delta Time)"]
    Physics["Física, Spawner, Colisões e Progressão"]
    Renderer["Renderizador Canvas 2D HiDPI"]
    Audio["Motor de Áudio (Web Audio API Synth)"]
    DB["dbManager (sql.js 1.12.0 WASM)"]
    LS["Web Storage (localStorage Base64 / Fallback JSON)"]
    FileDB["coletor_espacial.sqlite (Fetch / Export / Import)"]

    UI --> Loop
    Input --> Physics
    Loop --> Physics
    Physics --> Renderer
    Physics --> Audio
    UI <--> DB
    Physics --> DB
    DB <--> LS
    DB <--> FileDB
```

---

## 2. Máquina de Estados do Jogo

O ciclo de vida da aplicação é controlado por `state.mode` com 4 estados explícitos:

```mermaid
stateDiagram-v2
    [*] --> start : boot()
    start --> playing : JOGAR AGORA / CONTINUAR JOGO SALVO
    playing --> paused : Botão Sair ou Tecla Esc
    paused --> playing : Continuar Jogando / Esc
    paused --> start : Salvar e Sair / Abandonar Partida
    playing --> gameover : lives == 0
    gameover --> playing : JOGAR DE NOVO
    gameover --> start : Trocar Piloto / Nave
```

- **`start`**: Exibe `#startScreen` (nome, avatar, nave, banner `#savedGameBanner` quando há partida salva e créditos) enquanto o fundo estelar continua animando em segundo plano.
- **`playing`**: Ativa `#hud`, spawner de objetos, física do jogador, disparos de laser e detecção de colisões.
- **`paused`**: Congela atualização de física, lasers, spawner e estrelas de gameplay; exibe `#quitModal`.
- **`gameover`**: Limpa `saved_games`, persiste partida em `scores` e atualiza `players`, exibindo `#gameOverScreen`.

---

## 3. Modelagem do Banco de Dados (SQLite3)

O schema é mantido em sincronia entre o arquivo físico [`coletor_espacial.sqlite`](../coletor_espacial.sqlite) e o método `dbManager.ensureSchema()` dentro de [`index.html`](../index.html).

```mermaid
erDiagram
    PLAYERS ||--o{ SCORES : "registra"
    PLAYERS {
        INTEGER id PK
        TEXT name UK
        TEXT avatar
        TEXT ship
        INTEGER best_score
        INTEGER games_played
        TEXT updated_at
    }
    SCORES {
        INTEGER id PK
        INTEGER player_id FK
        TEXT player_name
        TEXT avatar
        TEXT ship
        INTEGER score
        INTEGER level
        TEXT played_at
    }
    SAVED_GAMES {
        INTEGER id PK
        TEXT player_name
        TEXT avatar
        TEXT ship
        INTEGER score
        INTEGER level
        INTEGER lives
        TEXT state_json
        TEXT saved_at
    }
    APP_STATE {
        TEXT key PK
        TEXT value
    }
```

### DDL Oficial

```sql
CREATE TABLE IF NOT EXISTS players (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL UNIQUE COLLATE NOCASE,
  avatar TEXT NOT NULL DEFAULT 'astronauta',
  ship TEXT NOT NULL DEFAULT 'falcao',
  best_score INTEGER NOT NULL DEFAULT 0,
  games_played INTEGER NOT NULL DEFAULT 0,
  updated_at TEXT NOT NULL DEFAULT (datetime('now', 'localtime'))
);

CREATE TABLE IF NOT EXISTS scores (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  player_id INTEGER,
  player_name TEXT NOT NULL,
  avatar TEXT NOT NULL,
  ship TEXT NOT NULL,
  score INTEGER NOT NULL,
  level INTEGER NOT NULL,
  played_at TEXT NOT NULL DEFAULT (datetime('now', 'localtime')),
  FOREIGN KEY (player_id) REFERENCES players(id)
);

CREATE TABLE IF NOT EXISTS app_state (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS saved_games (
  id INTEGER PRIMARY KEY CHECK (id = 1),
  player_name TEXT NOT NULL,
  avatar TEXT NOT NULL,
  ship TEXT NOT NULL,
  score INTEGER NOT NULL,
  level INTEGER NOT NULL,
  lives INTEGER NOT NULL,
  state_json TEXT NOT NULL,
  saved_at TEXT NOT NULL DEFAULT (datetime('now', 'localtime'))
);
```

### Estratégia de Carregamento e Persistência (`dbManager.init`)
1. **LocalStorage (`coletor_espacial_sqlite_b64`)**: Priorizado na inicialização para preservar o progresso local do usuário entre recarregamentos.
2. **Fetch de `coletor_espacial.sqlite`**: Caso não exista banco salvo no `localStorage` e a página esteja servida via `http:` ou `https:`, o jogo busca `./coletor_espacial.sqlite`.
3. **Banco em Memória**: Se aberto via `file://` sem histórico prévio, cria um banco SQLite3 limpo com `new SQL.Database()` e executa `ensureSchema()`.
4. **Fallback Offline (`coletor_espacial_fallback_json`)**: Caso o script `sql-wasm.js` ou o binário `.wasm` não estejam acessíveis (ex.: sem conexão na primeira visita), o `dbManager` opera com armazenamento JSON equivalente no `localStorage`.
5. **Exportação e Importação**:
   - Exportação: `db.export()` gera um `Blob` `application/x-sqlite3` baixado como `coletor_espacial.sqlite`.
   - Importação: valida o cabeçalho mágico `SQLite format 3` nos 15 primeiros bytes antes de substituir a instância ativa e executar `ensureSchema()`.

---

## 4. Parâmetros de Gameplay e Física

| Constante / Fórmula | Valor / Regra | Descrição |
| :--- | :--- | :--- |
| `INITIAL_LIVES` | `3` | Vidas iniciais por partida |
| `POINTS_PER_ORB` | `10` | Pontos por esfera de energia coletada |
| `POINTS_PER_METEOR_KILL` | `5` | Pontos por meteoro destruído com laser |
| `POINTS_PER_LEVEL` | `100` | Pontuação necessária para avançar cada fase |
| `LASER_COOLDOWN` | `0.24s` | Tempo mínimo entre disparos consecutivos |
| Progressão de Fase | `Math.floor(score / 100) + 1` | Cálculo determinístico da fase atual |
| Intervalo de Spawn | `Math.max(0.26, 0.86 - (level - 1) * 0.068)` | Redução progressiva do intervalo de queda |
| Chance de Meteoro | `Math.min(0.56, 0.34 + (level - 1) * 0.03)` | Aumento gradual da proporção de meteoros |
| Limite Vertical (`minY`) | `Math.max(68, height * 0.24)` | Altura máxima ao avançar com `▲ FRENTE` |
| Retorno Automático | `185 px/s` | Deslize suave de volta para `player.baseY` ao soltar |
| Velocidade do Laser | `620 px/s` | Velocidade ascendente dos disparos |
| Invulnerabilidade | `1.2s` (`0.9s` ao retomar salvo) | Proteção temporária piscante após dano ou retomada |

### Normalização do Save em Andamento (`state_json`)
Para garantir que uma partida salva no computador possa ser retomada no celular (ou após redimensionamento da janela), `saveCurrentGameSnapshot()` armazena as coordenadas da nave (`playerRx`, `playerRy`) e de cada entidade (`rx`, `ry`) de forma normalizada (`0.0` a `1.0` relativos à largura e altura do Canvas).

---

## 5. Segurança, Acessibilidade e Performance

- **Prevenção de SQL Injection**: 100% das consultas parametrizadas via `stmt.bind([...])` e `db.run(sql, [...])`.
- **Sanitização de UI**: Nomes de piloto no ranking e HUD são inseridos via `textContent` (nunca `innerHTML` com entrada de usuário), evitando XSS mesmo ao importar arquivos `.sqlite` externos.
- **Limitação de Delta Time**: `dt = Math.min((now - lastTimestamp) / 1000, 0.05)` evita saltos físicos bruscos quando o navegador alterna abas.
- **Escalonamento HiDPI**: `dpr = Math.min(window.devicePixelRatio || 1, 2)` garante nitidez em telas Retina sem sobrecarregar GPUs móveis.
- **Prevenção de Conflitos de Entrada**: `isTypingInField()` bloqueia captura de atalhos de jogo durante digitação em `<input>`; `blur` do `window` zera todos os flags de movimento/tiro.

---

## 6. Plano Técnico de Evoluções Futuras

1. **Empacotamento PWA Offline**:
   - Criar `manifest.webmanifest` e `sw.js` em cache-first para `index.html`, `coletor_espacial.sqlite`, Tailwind CSS e `sql-wasm.wasm` locais (pasta `vendor/`), eliminando dependência de CDN após a primeira visita.
2. **Backend Opcional para Ranking Global**:
   - Adicionar adaptador assíncrono em `dbManager` para sincronizar `scores` com uma API REST/Edge (ex.: Supabase Postgres com Row Level Security), mantendo o SQLite local como cache offline.
3. **Suíte de Testes E2E e CI/CD**:
   - Configurar Playwright para validar renderização do Canvas, disparo contra meteoros, persistência de `saved_games`, exportação/importação `.sqlite` e responsividade em viewports `360x740` e `1280x800`.
   - Workflow `.github/workflows/deploy.yml` para validação automática e publicação no GitHub Pages.
