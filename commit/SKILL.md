---
name: commit
description: Gera mensagem de commit no padrão FINTAG e commita as mudanças staged
---

Gere a mensagem de commit das mudanças staged (`git diff --cached`).

Formato obrigatório: `<TICKET> <tipo>: <descrição>`
- TICKET: extraído do nome da branch atual (ex.: feature/FINTAG-688 → FINTAG-688).
- tipo: feat, fix, refactor, chore, test, docs ou style.
- descrição: sempre em português, imperativo, curta, sem ponto final.
- Corpo opcional (em português) só se a mudança precisar de contexto.

Exemplo: `FINTAG-688 feat: adiciona diretiva para bloquear campos só com espaço`

Mostre a mensagem e só faça o commit depois que eu confirmar.
