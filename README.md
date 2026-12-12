# system_design_me

Treino de entrevista de system design dentro do Claude.

Um entrevistador animado te recebe, combina com você o modo (entrevista guiada com tempo ou treino livre), o desafio e a duração. Durante a entrevista ele conta o problema aos poucos, em cinco rodadas: escopo, escala e APIs, primeira versão e dois cenários novos que obrigam você a adaptar o desenho. Você pergunta o que precisa saber, escolhe o que entra na primeira versão e o que fica para depois, avisa quando terminou cada rodada, ele confere e faz perguntas de múltipla escolha. Só no fim o Claude avalia a solução com uma rubrica presa à base de conhecimento, com nota, nível e pontos a melhorar.

Tem também a Trilha, um modo de aprendizado com lições curtas de quatro questões rápidas sobre fundamentos, dados, cache, mensageria, falhas e estimativas. Cada questão mostra primeiro o problema animado, com servidores, bancos e filas; quando a resposta está certa, o desenho se transforma na solução e o Rafa explica por quê. Os temas do começo voltam mais difíceis em unidades "a fundo" ao longo da trilha, e quem termina ganha uma revisão diária com as questões que mais errou.

## Desafios

Encurtador de URL, feed de notícias, chat em tempo real, rate limiter distribuído, pareamento de corridas, plataforma de vídeo, autocomplete de busca e web crawler.

## Como usar

Depois de instalar o plugin, peça ao Claude algo como "quero treinar system design" ou "abre o system_design_me". O Claude publica a página do system_design_me na sua sessão e a entrevista começa por lá.

## Instalação pelo Claude Code

```
/plugin marketplace add satoLG/devgringo
/plugin install system-design-me@system-design-me
```

## Privacidade

A página roda no seu navegador. O progresso (XP, dias seguidos e melhor nota) vale só durante a visita, e nada é gravado no seu aparelho. As perguntas geradas e a avaliação usam o Claude da sua própria conta. A página carrega a fonte Nunito do Google Fonts.

## Licença

MIT
