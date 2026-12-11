---
name: devgringo
description: Abre o devgringo, um simulador de entrevista de system design. Use quando a pessoa quiser treinar ou simular uma entrevista de system design, praticar arquitetura de sistemas para entrevistas, ou pedir o devgringo pelo nome.
---

# devgringo

O devgringo é uma página interativa: um entrevistador animado conduz uma entrevista de system design, a pessoa desenha a arquitetura num quadro de diagramas, responde perguntas de múltipla escolha e, no fim, recebe um parecer com nota e nível de contratação.

## O que fazer

1. Publique o arquivo `assets/index.html`, que está ao lado deste SKILL.md, como uma página ou artefato com a sua ferramenta de artefatos. Publique o arquivo exatamente como está, sem reescrever nem resumir: ele já tem todo o visual, a lógica e as chamadas ao Claude.
2. Dê à pessoa o link da página numa frase curta, por exemplo: "Seu devgringo está pronto. O entrevistador te recebe lá."
3. Se não houver ferramenta de artefatos nesta sessão, entregue o arquivo `assets/index.html` para a pessoa abrir no navegador e avise que, fora de um artefato do Claude, a avaliação pelo Claude não funciona e a página mostra só o resumo local.

## Observações

- A página guarda XP, dias seguidos e melhor nota no navegador da própria pessoa.
- As perguntas geradas e a avaliação final usam o Claude da pessoa que abriu a página, pela integração de artefatos (`window.claude`). Sem ela, a página usa perguntas prontas e mostra só o resumo local.
- Não altere o conteúdo da página a menos que a pessoa peça uma mudança.
