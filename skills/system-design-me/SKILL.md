---
name: system-design-me
description: Abre o system_design_me, um simulador de entrevista de system design. Use quando a pessoa quiser treinar ou simular uma entrevista de system design, praticar arquitetura de sistemas para entrevistas, ou pedir o system_design_me pelo nome.
---

# system_design_me

O system_design_me é uma página interativa: um entrevistador animado conduz uma entrevista de system design, a pessoa desenha a arquitetura num quadro de diagramas, responde perguntas de múltipla escolha e, no fim, recebe um parecer com nota e nível de contratação.

## O que fazer

1. Leia `references/pagina.md`, ao lado deste SKILL.md. Ele traz a página completa dentro de um bloco cercado por `~~~~html` e `~~~~`.
2. Salve exatamente o conteúdo desse bloco, sem as linhas das cercas, como `index.html`. Não reescreva, não resuma e não mude nada: a página já tem todo o visual, a lógica e as chamadas ao Claude.
3. Publique esse `index.html` como uma página ou artefato com a sua ferramenta de artefatos.
4. Se a ferramenta de artefatos permitir declarar capacidades, declare na página a capacidade `sample` (`{"sample": {}}`), depois de publicar. É ela que deixa a página fazer perguntas ao Claude e avaliar a entrevista.
5. Dê à pessoa o link da página numa frase curta, por exemplo: "Seu system_design_me está pronto. O entrevistador te recebe lá."
6. Se não houver ferramenta de artefatos nesta sessão, entregue o `index.html` para a pessoa abrir no navegador e avise que, fora de um artefato do Claude, a avaliação pelo Claude não funciona e a página mostra só o resumo local.

## Base de conhecimento

`references/base/` guarda o material de system design que sustenta o treino. Comece pelo `references/base/README.md`.

- Quando a pessoa pedir avaliação, correção ou explicação de uma solução no chat (por exemplo, depois de usar "Copiar para o chat"), leia o `README.md` da base, o arquivo do desafio em `references/base/desafios/` e as seções que ele cita.
- Avalie só com o que está na base e cite o ID de cada seção usada. O que não estiver na base fica de fora ou é dito como "fora da base".
- Os livros listados no `README.md` são só leitura recomendada para a pessoa, nunca fonte da avaliação.

## Observações

- XP, dias seguidos e melhor nota valem só durante a visita; a página não grava nada no aparelho da pessoa.
- As perguntas geradas e a avaliação final usam o Claude da pessoa que abriu a página, pela integração de artefatos (`window.claude`). Sem ela, a página usa perguntas prontas e mostra só o resumo local.
- Não altere o conteúdo da página a menos que a pessoa peça uma mudança.
