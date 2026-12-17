---
name: handoff
description: Grava a nota de retomada do passo atual antes de um /clear, quando o passo ficou pela metade (contexto cheio). Uso manual: /istofel-dev:handoff.
disable-model-invocation: true
---

# Handoff do passo atual

O harness já injeta na próxima sessão o estado real: escopo, arquivos alterados e resultado da
última verificação. Esta nota registra apenas o que não está em arquivo nenhum.

1. Não editar código agora. Não resumir o que o `git diff` ou a SPEC já mostram.
2. Gravar com a ferramenta **Write** o arquivo `.harness/state/handoff.md` com exatamente
   3 linhas, no máximo 800 caracteres (o harness recusa nota maior):
   ```
   Por quê: <decisão ou abordagem escolhida e o motivo, se não óbvia>
   Falta: <o que ainda falta neste passo, concreto>
   Próximo: <a próxima ação exata, ex.: "implementar validar_cpf em src/cpf.py e rodar pytest tests/test_cpf.py">
   ```
3. Escrever só o que foi verificado nesta conversa. Se a verificação não passou, não dizer que
   algo está concluído.
4. Responder ao usuário em uma linha: "Nota gravada. Rode /clear e peça: continue o passo atual."

A nota é apagada sozinha quando um novo `scope` é definido (próxima tarefa). Testes passando não
encerram o passo, então a nota sobrevive à verificação.
Decisões que valem para o projeto inteiro vão para os ADRs da SPEC ou para `NUNCA` no CLAUDE.md.
