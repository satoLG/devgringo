---
name: system-design-me
description: Abre o system_design_me, um simulador de entrevista de system design com trilha de questões rápidas (PT e EN). Use quando a pessoa quiser treinar ou simular uma entrevista de system design, praticar arquitetura de sistemas, ou pedir o system_design_me pelo nome. Opens system_design_me, a system design interview simulator; use it when someone wants to practice system design interviews.
---

# system_design_me

O system_design_me é uma página interativa num único arquivo HTML: um entrevistador animado conduz uma entrevista de system design, a pessoa desenha a arquitetura num quadro, responde perguntas e recebe um parecer. Também tem a Trilha, com lições curtas de questões rápidas e revisão diária.

Esta skill segue o formato aberto de Agent Skills e funciona em qualquer modelo ou ferramenta que leia `SKILL.md` (Claude, Codex, Gemini CLI, Cursor, Copilot, OpenCode e outras).

## O que fazer

A página fica fora deste plugin, no repositório público do system_design_me, numa versão fixa que não muda depois de publicada:

- Arquivo: https://raw.githubusercontent.com/satoLG/system-design-me/c2f7700f59036c84d25d423ee109c5fcdb255974/system-design-me.html
- Commit fixo: `c2f7700f59036c84d25d423ee109c5fcdb255974`
- SHA-256 esperado: `27fc489a28502d73187fa9af0ddf5a5cbbd4c5608f352cf6cc1cfb17ad8ca7a7`
- Repositório: https://github.com/satoLG/system-design-me

Antes de usar, confira o SHA-256 do arquivo baixado. Se for diferente do esperado, não use o arquivo: avise a pessoa e passe o link do repositório. Nunca troque esse endereço por outro commit ou pela branch.

A página já traz todo o visual e a lógica. Use o arquivo exatamente como veio: nunca reescreva, resuma ou gere a página de novo, porque qualquer mudança quebra o visual. Se puder, baixe, confira e grave o arquivo com um pequeno comando em vez de copiá-lo à mão.

1. Se esta sessão tiver uma ferramenta que publica páginas ou artefatos (por exemplo, os artefatos do Claude):
   - pegue o arquivo pelo endereço acima e publique o conteúdo como `index.html`;
   - se a ferramenta permitir declarar capacidades, declare `sample` (`{"sample": {}}`) depois de publicar, para a página gerar perguntas e avaliar a entrevista com o modelo;
   - dê o link numa frase curta, por exemplo: "Seu system_design_me está pronto. O entrevistador te recebe lá."
2. Se não houver essa ferramenta, salve o arquivo como `system-design-me.html` na pasta de trabalho da pessoa, abra no navegador padrão se puder e diga o caminho do arquivo.
3. Se não conseguir pegar o arquivo, passe o link do repositório e diga que basta baixar o `system-design-me.html` e abrir no navegador.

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
