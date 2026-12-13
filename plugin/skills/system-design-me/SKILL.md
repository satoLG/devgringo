---
name: system-design-me
description: Abre o system_design_me, um simulador de entrevista de system design com trilha de questões rápidas (PT e EN). Use quando a pessoa quiser treinar ou simular uma entrevista de system design, praticar arquitetura de sistemas, ou pedir o system_design_me pelo nome. Opens system_design_me, a system design interview simulator; use it when someone wants to practice system design interviews.
---

# system_design_me

O system_design_me é uma página interativa num único arquivo HTML: um entrevistador animado conduz uma entrevista de system design, a pessoa desenha a arquitetura num quadro, responde perguntas e recebe um parecer. Também tem a Trilha, com lições curtas de questões rápidas e revisão diária.

Esta skill segue o formato aberto de Agent Skills e funciona em qualquer modelo ou ferramenta que leia `SKILL.md` (Claude, Codex, Gemini CLI, Cursor, Copilot, OpenCode e outras).

## O que fazer

A página completa está dividida em duas partes, `references/pagina-1.txt` e `references/pagina-2.txt`, ao lado deste SKILL.md. Em cada parte, o conteúdo fica entre a linha ````html e a linha ````. Para montar a página, junte o conteúdo da parte 1 e o da parte 2, nessa ordem, separados por uma quebra de linha, sem as linhas das cercas. Ela já traz todo o visual e a lógica. Entregue esse conteúdo exatamente como está: nunca reescreva, resuma ou gere a página de novo, porque qualquer mudança quebra o visual. Se puder, monte o arquivo com um pequeno script em vez de digitá-lo.

1. Se esta sessão tiver uma ferramenta que publica páginas ou artefatos (por exemplo, os artefatos do Claude):
   - publique o conteúdo como `index.html`;
   - se a ferramenta permitir declarar capacidades, declare `sample` (`{"sample": {}}`) depois de publicar, para a página gerar perguntas e avaliar a entrevista com o modelo;
   - dê o link numa frase curta, por exemplo: "Seu system_design_me está pronto. O entrevistador te recebe lá."
2. Se não houver essa ferramenta, salve o conteúdo como `system-design-me.html` na pasta de trabalho da pessoa, abra no navegador padrão se puder e diga o caminho do arquivo.
3. Se não puder salvar arquivos, avise a pessoa que a página também está pronta no repositório do system_design_me, no arquivo `system-design-me.html`.

## Fora dos artefatos do Claude

- A página funciona sozinha em qualquer navegador moderno, inclusive no celular, sem servidor e sem chave de API.
- Sem a integração de artefatos (`window.claude`), ela usa perguntas prontas e mostra o resumo local da entrevista. A Trilha funciona igual.
- O progresso (XP, dias seguidos, trilha) fica salvo no navegador quando a página roda como arquivo. Dentro de um artefato, vale só durante a visita.
- Para uma avaliação completa, a pessoa usa "Copiar para o chat" no fim e cola aqui. Aí avalie como diz a seção abaixo.

## Base de conhecimento

`references/base/` guarda o material de system design que sustenta o treino. Comece pelo `references/base/README.md`.

- Quando a pessoa pedir avaliação, correção ou explicação de uma solução no chat (por exemplo, depois de usar "Copiar para o chat"), leia o `README.md` da base, o arquivo do desafio em `references/base/desafios/` e as seções que ele cita.
- Avalie só com o que está na base e cite o ID de cada seção usada. O que não estiver na base fica de fora ou é dito como "fora da base".
- Os livros listados no `README.md` são só leitura recomendada para a pessoa, nunca fonte da avaliação.
- Responda no idioma em que a pessoa escreveu.

## Observações

- Não altere o conteúdo da página a menos que a pessoa peça uma mudança.
