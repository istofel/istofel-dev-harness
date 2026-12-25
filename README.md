<p align="center">
    <img src="docs/banner/istofel-dev-v1.1.png" width="900px">
</p>

<hr/>

# Istofel Dev. Harness

Plugin para o **Claude Code** que leva um projeto da ideia ao código verificado.
O agente de IA trabalha sozinho, mas sob um **contrato com travas reais**: ele não consegue
declarar sucesso com testes falhando, apagar o que não deve nem "consertar" testes para que passem.

## O que o plugin faz

| Componente | Função |
|---|---|
| `istofel-project-plan` | Gera MVP Scope → PRD → SPEC → CLAUDE.md, um documento por vez |
| `istofel-harness` | Cria o contrato `HARNESS.md` e instala as travas no projeto |
| Hooks automáticos | Bloqueiam ações perigosas e rodam os testes quando o agente diz "terminei" |
| `harness-reviewer` | Revisor independente e cético, sem permissão para editar |
| `/istofel-dev:handoff` | Nota de retomada (3 linhas) quando um passo fica pela metade |

**Na prática:**
1. Comandos destrutivos (`rm -rf`, `git push --force`, `git reset --hard`, `sudo`) são bloqueados.
2. Testes existentes não podem ser alterados nem apagados. Testes novos são permitidos.
3. Instalar dependências exige a sua aprovação.
4. **Um passo por vez:** o agente só edita depois que você define a tarefa (`scope`), e só os
   arquivos dela. Por tarefa, no máximo 5 arquivos alterados e 200 linhas por escrita, o que evita
   arquivos truncados e turnos gigantes.
5. **Uma conversa por passo:** depois de um passo verificado, responder só "sim" é barrado até você
   rodar `/clear`. Isso evita o efeito bola de neve da compactação em janelas pequenas.
6. **Checagem logo após escrever:** cada arquivo `.py`, `.json` ou `.js` escrito tem a sintaxe
   checada na hora. Um arquivo truncado é apontado ao agente imediatamente, sem esperar o fim.
7. Ao encerrar, os testes rodam sozinhos. Se falharem, o agente é obrigado a continuar.
8. Se o mesmo erro se repetir 2 vezes, ou após 4 tentativas, o agente para, mostra o erro e espera você.
9. **Aprende com os erros:** quando uma verificação falha e depois passa, a evidência vai para
   `docs/lessons.md`, o agente escreve a lição e as lições recentes entram nas próximas sessões.
10. **Retomada sem perder o fio:** depois de um `/clear`, a sessão nova já começa sabendo a tarefa,
    os arquivos alterados e o resultado da última verificação. Os dados vêm do estado real, não de
    um resumo escrito pelo agente.
11. O GitHub Actions repete a verificação fora da máquina do agente.

**Contexto enxuto:** o `CLAUDE.md` e o `HARNESS.md` são lidos em toda sessão, então só contêm o que
o agente não consegue descobrir no código. Nada de árvore de diretórios, stack ou comandos padrão,
como recomenda o estudo da ETH Zürich ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988)).

## Requisitos

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) instalado e logado
- [Git](https://git-scm.com/downloads). No Windows, o Git for Windows inclui o Git Bash, usado pelos hooks.
- [Python 3.8+](https://www.python.org/downloads/). No Windows, marque **"Add python.exe to PATH"** na instalação.

## Instalação

> Este repositório é privado. Antes de instalar, a sua máquina precisa conseguir clonar repositórios
> privados do GitHub, usando `gh auth login` ou uma chave SSH.

### Windows (PowerShell)

```powershell
git --version
python --version
claude plugin marketplace add istofel/istofel-dev-harness
claude plugin install istofel-dev@istofel
```

### Linux / macOS (terminal)

```bash
git --version
python3 --version
claude plugin marketplace add istofel/istofel-dev-harness
claude plugin install istofel-dev@istofel
```

Confira com `claude plugin list`. O item `istofel-dev@istofel` deve aparecer como *enabled*.

**Atualizar:** `claude plugin marketplace update istofel`. Em projetos configurados antes da v1.5,
rode também `python .harness/harness.py upgrade` uma vez, para liberar a nota de handoff.
**Remover:** `claude plugin uninstall istofel-dev@istofel`

## Como usar

1. **Planejar.** Dentro do Claude Code, digite `/istofel-dev:istofel-project-plan` ou apenas descreva a sua ideia.
2. **Configurar o harness.** Na pasta do projeto (um repositório Git), digite `/istofel-dev:istofel-harness`.
   A skill faz até 3 perguntas, escreve o `HARNESS.md` e instala as travas.
3. **Salvar a configuração.**
   ```bash
   git add HARNESS.md CLAUDE.md .harness .claude/settings.json .github docs
   git commit -m "harness"
   ```
4. **Reiniciar o Claude Code.**
5. **Trabalhar um passo por vez.** Para cada passo da sequência de build da SPEC:
   ```bash
   python .harness/harness.py scope "src/modulo/**" "tests/modulo/**"
   ```
   Depois peça ao agente: *"Implemente apenas o Passo N da SPEC e pare no checkpoint."*
   Nunca peça só "inicie a codificação". Ao terminar o passo: `/clear` e repita para o próximo.
6. **Antes de entregar,** peça: *"faça uma revisão independente"*.
7. **Se o contexto encher no meio de um passo:** rode `/istofel-dev:handoff`, depois `/clear`, e
   peça *"continue o passo atual"*.
8. **De tempos em tempos,** rode o `audit`. Quando ele apontar uma falha recorrente em
   `docs/lessons.md`, transforme a lição numa linha `NUNCA` do `CLAUDE.md`.

### Comandos úteis (na raiz do projeto)

No Windows use `python`; no Linux e macOS, `python3`.

| Comando | Para quê |
|---|---|
| `python .harness/harness.py status` | Ver o estado (verificação, tentativas, escalação) |
| `python .harness/harness.py verify` | Rodar a verificação manualmente |
| `python .harness/harness.py audit` | Auditar o harness do projeto |
| `python .harness/harness.py approve-tests` | Aprovar testes novos, depois de revisá-los |
| `python .harness/harness.py scope "src/auth/**"` | Definir a tarefa atual e seus arquivos (`--clear` encerra) |
| `python .harness/harness.py reset` | Zerar tentativas e escalação |
| `python .harness/harness.py stats` | Ver quais travas dispararam, quantas vezes, e quais nunca dispararam |
| `python .harness/harness.py scope "src/x/**" --step "Passo 3"` | Definir a tarefa com o rótulo do passo da SPEC |
| `python .harness/harness.py upgrade` | Atualizar as permissões de um projeto criado por versão anterior |

Os comandos `approve-tests`, `scope` e `reset` são só seus: o agente é bloqueado se tentar usá-los.

**Ajustar a trava de passo:** os limites ficam em `step`, no `.harness/config.json`
(`require_scope`, `max_files_per_task`, `max_lines_per_write`, `require_clear_between_tasks`).
O valor `0` (ou `false`) desliga um limite.

**Checagem pós-escrita:** fica em `postcheck` no `.harness/config.json`. Para outras linguagens,
adicione um comando por extensão, como `"commands": {".ts": "npx tsc --noEmit {file}"}`.
Desligue com `"enabled": false`.

### Modelos locais (llama.cpp, Ollama) com janela pequena

Defina estas variáveis no ambiente que abre o Claude Code:

| Variável | Valor sugerido | Por quê |
|---|---|---|
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | a janela real (ex.: `32768`) | o Claude Code não conhece o modelo local |
| `DISABLE_AUTO_COMPACT` | `1` | contexto cheio vira erro → `/clear`, sem bola de neve |
| `MAX_THINKING_TOKENS` | `1024` a `2048` | igual ao `reasoning-budget` do servidor |
| `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS` | `6000` a `12000` | o padrão (25000) lota uma janela de 32k |

No planejamento, o `istofel-project-plan` retoma a partir de `docs/`: depois de cada documento,
rode `/clear` e peça *"continue o istofel-project-plan"*.

**Editar o contrato:** o `HARNESS.md` é protegido. Para alterá-lo com ajuda do agente, abra uma
sessão sem as travas:
- Linux/macOS: `HARNESS_DISABLE=1 claude`
- Windows (PowerShell): `$env:HARNESS_DISABLE=1; claude`

Depois feche essa sessão. No Windows, rode também `Remove-Item Env:HARNESS_DISABLE`.

### Coletar dados para pesquisa

Cada bloqueio e cada verificação são registrados com data, trava, sessão, modelo, passo, escopo,
um rótulo de condição experimental que você define e a **versão do contrato**: um hash de
`HARNESS.md`, `CLAUDE.md` e `.harness/config.json`, mais a versão do harness. Assim dá para provar
que execuções comparadas usaram exatamente o mesmo contrato.

```bash
python .harness/harness.py condition B              # ex.: A = sem harness, B = CLAUDE.md enxuto, C = com harness
python .harness/harness.py scope "src/x/**" --step "Passo 3"
python .harness/harness.py stats --csv > eventos.csv   # para R, Python ou planilha
```

O log fica em `.harness/state/events.jsonl`, fora do Git. Com `temp > 0`, repita cada condição de
3 a 5 vezes antes de comparar resultados.

## Limites

- As travas valem no **Claude Code**. No chat do claude.ai, o `HARNESS.md` é só texto.
- Testes fracos também passam. Revise os testes novos antes de aprovar.
- O sandbox opcional do sistema operacional funciona no macOS, no Linux (com `bubblewrap`) e no WSL2.
- Nenhuma ferramenta elimina 100% do risco. Use junto com Git, CI e a sua revisão.

Detalhes técnicos: [`plugins/istofel-dev/skills/istofel-harness/references/travas.md`](plugins/istofel-dev/skills/istofel-harness/references/travas.md)

## Licença

[Apache-2.0](LICENSE) © Vinícius Istofel Oliveira
