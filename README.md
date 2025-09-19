# Jogo da Cobrinha (Snake) – HTML5 + Canvas + Tailwind

Um clone moderno do clássico **Snake**, feito em HTML5 Canvas com estilização via Tailwind e tipografia retrô (Press Start 2P). Inclui painel de configurações, dificuldade para inimigos e obstáculos, seleção de cor da cobra e sistema de recorde local (localStorage).

**Jogue agora (GitHub Pages):** https://micdog22.github.io/Jogo-Snake/


## Demonstração local

1. Faça o download do ZIP deste repositório (ou clone).
2. Abra o arquivo `index.html` diretamente no navegador **ou** sirva via HTTP (recomendado):
   - Python 3: `python -m http.server 8080` e acesse <http://localhost:8080>
   - Node (http-server): `npx http-server . -p 8080` e acesse <http://localhost:8080>

> Dica: servir via HTTP evita bloqueios do navegador a certas APIs em arquivos abertos via `file://`.

## Controles

- **W / A / S / D** ou **Setas**: mover
- **P**: pausar
- **Barra de espaço**: continuar quando pausado
- **Botão “Iniciar jogo”**: inicia com as opções selecionadas
- **Botão “Reiniciar”** (somente quando o jogo termina)

## Opções disponíveis

- **Grade (tamanho do tabuleiro)**: 15 a 40.
- **Ativar inimigos**: inimigos seguem a cobra conforme a dificuldade.
  - *Fácil*: poucos inimigos, movimentos menos frequentes e menos inteligentes.
  - *Normal*: comportamento intermediário.
  - *Difícil*: mais inimigos, movimentação mais frequente e com maior “inteligência”.
- **Ativar obstáculos**: gera obstáculos aleatórios com base na dificuldade.
  - *Fácil / Normal / Difícil*: quantidade crescente de obstáculos.
- **Cor da cobra**: escolha livre via *color picker* (o corpo é automaticamente escurecido 20% para dar contraste com a cabeça).

## Como funciona (resumo técnico)

- **Canvas responsivo**: o tamanho do canvas se ajusta ao contêiner do jogo (até 600×600).
- **Loop de jogo**: usa `setInterval`, cuja cadência é levemente ajustada ao tamanho da grade.
- **Estados**: `isPaused`, `isGameOver`, pontuação, recorde em `localStorage` (chave `snakeHighScore`).
- **Geração**:
  - **Comida**: posicionada em célula livre.
  - **Obstáculos**: quantidade proporcional à dificuldade, evitando a área inicial da cobra.
  - **Inimigos**: gerados em posições livres; a IA alterna entre passos “inteligentes” e passos aleatórios cardeais (sem diagonais), com chance influenciada pela dificuldade.
- **Colisões**: tratadas para bordas, próprio corpo, obstáculos e inimigos.

## Estrutura do projeto

```
/
├── index.html   # jogo completo (HTML, CSS e JS em um arquivo)
├── README.md
└── LICENSE
```

## Personalização rápida

- **Velocidade**: altere a linha `gameLoop = setInterval(mainLoop, 150 - (gridSize * 1.5));`
- **Densidade de obstáculos**: ajuste o mapa `{ easy, normal, hard }` em `generateObstacles()`.
- **IA/quantidade de inimigos**: altere `moveChance`, `intelligence` e `enemyCount` em `moveEnemies()`/`generateEnemies()`.
- **Paleta/estilo**: a UI utiliza Tailwind direto da CDN; ajuste classes utilitárias no HTML conforme desejar.

## Compatibilidade

- Testado em navegadores modernos baseados em Chromium, Firefox e Safari. Não há dependências além de Tailwind (CDN) e Google Fonts.
- Recomendado rodar via HTTP local para melhor compatibilidade com APIs do navegador.

## Publicação no GitHub Pages

1. Faça o push destes arquivos para um repositório público.
2. Em **Settings → Pages**, selecione a branch (por exemplo, `main`) e o diretório `/` (root).
3. Aguarde a publicação e acesse a URL gerada do GitHub Pages.

## Contribuição

Sinta-se à vontade para abrir *issues* e *pull requests* com melhorias (animações, sprites de inimigos, sons, etc.).

## Licença

Projeto sob licença MIT. Veja `LICENSE` para detalhes.
