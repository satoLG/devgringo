# system_design_me

Treino de entrevista de system design que funciona no Claude, em outros modelos e ferramentas de agente, ou direto no navegador.

Um entrevistador animado te recebe, combina com você o modo (entrevista guiada com tempo ou treino livre), o desafio e a duração. Durante a entrevista ele conta o problema aos poucos, em cinco rodadas: escopo, escala e APIs, primeira versão e dois cenários novos que obrigam você a adaptar o desenho. Você pergunta o que precisa saber, escolhe o que entra na primeira versão e o que fica para depois, avisa quando terminou cada rodada, ele confere e faz perguntas de múltipla escolha. Só no fim o Claude avalia a solução com uma rubrica presa à base de conhecimento, com nota, nível e pontos a melhorar.

Tem também a Trilha, um modo de aprendizado com lições curtas de quatro questões rápidas sobre fundamentos, dados, cache, mensageria, falhas e estimativas. Cada questão mostra primeiro o problema animado, com servidores, bancos e filas; quando a resposta está certa, o desenho se transforma na solução e o Rafa explica por quê. Os temas do começo voltam mais difíceis em unidades "a fundo" ao longo da trilha, e quem termina ganha uma revisão diária com as questões que mais errou.

## Desafios

Encurtador de URL, feed de notícias, chat em tempo real, rate limiter distribuído, pareamento de corridas, plataforma de vídeo, autocomplete de busca e web crawler.

## Como usar

Depois de instalar, peça ao seu agente algo como "quero treinar system design" ou "abre o system_design_me". Ele entrega a página e a entrevista começa por lá.

A página é um único arquivo, `system-design-me.html`, na raiz do repositório. Dá para abrir esse arquivo direto no navegador, sem instalar nada.

## Instalação

No Claude Code:

```
/plugin marketplace add satoLG/system-design-me
/plugin install system-design-me@system-design-me
```

Em outras ferramentas que leem Agent Skills (Codex, Gemini CLI, Cursor, GitHub Copilot, OpenCode, Cline e outras):

```
npx skills add satoLG/system-design-me
```

Ou copie a pasta `plugin/skills/system-design-me` para a pasta de skills da sua ferramenta, como `.agents/skills/` no projeto ou `~/.claude/skills/`. Ferramentas que leem só `AGENTS.md` encontram a skill pelo `AGENTS.md` deste repositório.

## Com e sem o Claude

Todo mundo vê o mesmo visual e a mesma estrutura: entrevista em cinco rodadas, quadro de diagramas, Trilha e revisão diária.

- Num artefato do Claude, as perguntas extras e a avaliação final usam o Claude da sua conta.
- Fora dele, a página usa perguntas prontas e mostra o resumo local. Para a avaliação completa, use "Copiar para o chat" no fim e cole no seu agente, que avalia com a base de conhecimento da skill.

## Organização do repositório

O plugin fica na pasta `plugin` e só tem texto: a skill, a base de conhecimento e o ícone. A página fica na raiz, em `system-design-me.html`, e a skill a pega daqui do repositório. Na raiz também ficam as soluções extras do Primer em `extras/`, o `AGENTS.md` para outras ferramentas e o catálogo do plugin em `.claude-plugin/marketplace.json`.

## Privacidade

A página roda no seu navegador. Aberta como arquivo, ela guarda o progresso (XP, dias seguidos, trilha) só no seu navegador. Num artefato do Claude, o progresso vale só durante a visita, e as perguntas geradas e a avaliação usam o Claude da sua própria conta. A página carrega a fonte Nunito do Google Fonts.

## Licença

MIT
