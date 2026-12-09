# 🤝 Guia de Contribuição

Obrigado pelo interesse em contribuir com o **Coletor Espacial 2D**! Este documento define o fluxo de trabalho, os padrões de código e os critérios de verificação esperados no projeto.

---

## 1. Fluxo de Contribuição

1. Faça um **Fork** do repositório.
2. Crie uma branch descritiva a partir de `main`:
   - Nova funcionalidade: `feat/nome-da-funcionalidade`
   - Correção de bug: `fix/descricao-do-bug`
   - Documentação: `docs/escopo-da-alteracao`
3. Faça commits claros seguindo o padrão **Conventional Commits**:
   - `feat: adicionar power-up de escudo temporário`
   - `fix: corrigir colisão de laser em telas estreitas`
   - `docs: atualizar arquitetura com nova tabela achievements`
4. Abra um **Pull Request** descrevendo o problema resolvido, as alterações realizadas e os testes executados.

---

## 2. Padrões Técnicos do Projeto

### Código (`index.html`)
- Manter JavaScript em modo estrito (`'use strict'`) e encapsulado em IIFE sem poluir o escopo global (`window`).
- Priorizar compatibilidade em navegadores modernos de **Desktop e Mobile** (testar toques `pointerdown`/`pointermove` e botões com `touch-none select-none`).
- Sempre atualizar a UI utilizando `textContent` para dados vindos do usuário ou do banco de dados (nunca interpolar strings de usuário em `innerHTML`).
- Preservar os atalhos de teclado sem bloquear digitação em campos de formulário (`isTypingInField()`).

### Banco de Dados (`coletor_espacial.sqlite` e `dbManager`)
- Toda consulta SQL deve usar **placeholders parametrizados (`?`)**. Nunca concatenar strings em queries SQL.
- Qualquer alteração de schema deve:
  1. Ser idempotente em `dbManager.ensureSchema()` usando `CREATE TABLE IF NOT EXISTS` (ou migração segura de colunas).
  2. Ser replicada no arquivo inicial `coletor_espacial.sqlite`.
  3. Ser documentada em `docs/ARQUITETURA.md` e `CHANGELOG.md`.

### Documentação
- Toda nova funcionalidade, correção relevante ou mudança de regra deve ser registrada na seção correspondente de `CHANGELOG.md` e refletida em `README.md` quando aplicável.

---

## 3. Checklist de Qualidade (QA) antes do Pull Request

- [ ] A tela inicial valida nome obrigatório e permite selecionar avatar e nave.
- [ ] Controles de **PC** (`◀ ▶ ▲ ▼`, `W A S D`, `Espaço/F/X`, `Esc`) funcionam sem erros no Console.
- [ ] Controles de **Celular** (botões `▲ FRENTE`, `🔥 ATIRAR`, `◀ ESQUERDA`, `DIREITA ▶` e arrastar o dedo em 2D no Canvas) respondem sem travamentos ou rolagem indesejada da página.
- [ ] Disparos destroem meteoros (`+5 pts`) e não destroem esferas de energia (`+10 pts`).
- [ ] Botão **💾 Salvar** persiste a partida na tabela `saved_games` e **▶ CONTINUAR JOGO SALVO** restaura corretamente estado, pontos, vidas e fase.
- [ ] Botão **🚪 Sair** pausa o jogo e permite *Salvar e Sair*, *Abandonar Partida* ou *Continuar Jogando*.
- [ ] Exportar e importar `coletor_espacial.sqlite` funciona sem perda de dados.
- [ ] `CHANGELOG.md` e `README.md` atualizados com as mudanças.
