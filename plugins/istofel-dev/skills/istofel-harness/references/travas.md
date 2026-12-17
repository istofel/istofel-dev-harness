# Travas do istofel-harness — o que cada camada garante

| Regra do contrato | Trava | Onde |
|---|---|---|
| Não encerrar com verificação falhando | Hook `Stop` roda os comandos; falha → agente continua | plugin `hooks/hooks.json` |
| Escalar após falhas repetidas | Estado em `.harness/state/`; edição bloqueada até o usuário responder | hooks `Stop` + `PreToolUse` + `UserPromptSubmit` |
| Testes existentes intocáveis | Guard nega Edit/Write em arquivo da baseline + checagem de hash a cada encerramento e no CI | `hook-guard`, `baseline.json`, CI |
| Arquivos do harness protegidos | Guard + `permissions.deny Edit(...)` + sandbox `denyWrite` | hook + `.claude/settings.json` |
| Sem comandos destrutivos | Guard (rm -rf, push --force, reset --hard, clean -f, sudo, --no-verify, curl\|sh) + deny no settings | hook + settings |
| Dependências só com aprovação | Guard retorna `ask` para instalar pacotes ou editar manifestos | hook |
| Um passo por vez | Sem escopo, edição bloqueada; com escopo, só os arquivos da tarefa (Edit/Write e escritas via Bash) | hook + `.harness/scope.txt` (só o usuário define) |
| Uma conversa por passo | Após passo verificado, "sim/continue" é barrado; escopo novo na mesma conversa é barrado; `/clear` libera | hooks `UserPromptSubmit` + `SessionStart` + `Stop` |
| Arquivo íntegro logo após escrever | Sintaxe do arquivo escrito checada no ato (`.py`, `.json`, `.js` ou comando por extensão); erro volta ao agente na hora | hook `PostToolUse` (`postcheck`) |
| Medir as travas | Cada bloqueio é registrado em `.harness/state/events.jsonl`; `harness.py stats` mostra contagem e travas que nunca dispararam | todos os hooks |
| Retomada fiel após /clear | SessionStart injeta o estado real (tarefa, arquivos alterados, última verificação) e a nota do `/istofel-dev:handoff`, apagada quando um novo `scope` é definido | hook `SessionStart` + skill `handoff` |
| Passo pequeno | Máx. 5 arquivos alterados por tarefa (contados pelo Git desde o `scope`) e 200 linhas por escrita | hook (`step` no config) |
| Verificação fora da máquina do agente | GitHub Actions roda `harness.py verify --ci` | `.github/workflows/harness.yml` |
| Contrato lido em toda sessão | `@HARNESS.md` no CLAUDE.md (bloco de 2 linhas) + resumo injetado no `SessionStart` | init + hook |
| Aprender com falhas | Falhou e depois passou → hook grava a evidência em `docs/lessons.md` e pede 1 lição; as últimas são injetadas no `SessionStart`; recorrentes viram `NUNCA` no CLAUDE.md | hook `Stop` + `SessionStart` + `audit` |

## Limites conhecidos (por isso existem várias camadas)

- O guard de Bash é heurístico: um script indireto (`cd tests && ...`, programa compilado)
  pode escapar dele. A checagem de hash no encerramento e no CI pega a alteração mesmo assim,
  e o sandbox (`--sandbox`) bloqueia no nível do SO.
- Testes fracos passam. A evidência de qualidade vem dos critérios de aceitação + revisão
  humana dos testes novos antes do `approve-tests` + subagente `harness-reviewer`.
- Hooks e permissões valem no Claude Code. No chat do claude.ai, o HARNESS.md é só texto.
- O sandbox exige macOS, Linux (com `bubblewrap`) ou WSL2.
- Com sandbox + modo append-only, comandos via Bash não escrevem em pastas de teste
  (ex.: snapshots novos do Vitest). Testes novos devem ser criados com a ferramenta Write.
- `HARNESS_DISABLE=1` desliga os hooks na sessão: uso exclusivo do usuário para manutenção.
- A lição é escrita pelo agente; o hook só garante a evidência e pede uma vez (sem loop).
  A qualidade da lição depende de revisão humana ao promovê-la ao CLAUDE.md.
- O orçamento de arquivos depende do Git; sem Git, só o escopo e o limite de linhas valem.
- O limite de linhas por escrita mede o texto novo (Write, Edit, MultiEdit), não o tamanho final do arquivo.
