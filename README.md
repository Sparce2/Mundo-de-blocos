# Mundo de Blocos 🧱

Jogo 3D de blocos estilo Minecraft, feito para o Adão, jogável no navegador
do PC e do celular. Mundo infinito gerado por chunks de 16×16, biomas,
vilas com aldeões, cavernas, água e lava com física de fluidos, inventário
completo, ferramentas e armaduras, mesa de trabalho 3×3, fornalha, baú,
cama, redstone funcional e mais de 1.000 blocos e itens.

## Como jogar

- **Online (GitHub Pages):** depois de ativar em *Settings → Pages →
  Branch: main / (root)*, o jogo abre em
  `https://sparce2.github.io/Mundo-de-blocos/`
- **No PC, arquivo local:** baixe o `index.html` e abra no navegador.
  Se algo não carregar, sirva a pasta com um servidor simples:
  `python3 -m http.server 8000` e abra `http://localhost:8000`
- **Continuar de onde parou:** o jogo salva sozinho no navegador
  (inventário + só os blocos que você alterou) e mostra o botão
  **Continuar mundo salvo** no menu. Também dá para exportar/importar
  o mundo em arquivo pelo menu de pausa.

## Controles

- **PC:** WASD andar · mouse olhar (clique para travar) · clique esquerdo
  segurado quebra · clique direito coloca/usa · 1–9 barra rápida ·
  E inventário · F voar (criativo) · M mapa · **F3** tela de debug
  (FPS, XYZ, chunk) · ESC pausa
- **Celular:** joystick virtual, arrastar para olhar e botões de
  pular / quebrar / colocar / voar

## Configurações

No menu de pausa: distância de renderização em chunks (4/6/8/12),
campo de visão (padrão 70°), qualidade gráfica e sombras dos mobs.

## Créditos das texturas

- **Slim Textures** (pacote principal dos blocos, atlas otimizado)
- **Splotch** v1.17.0, de cheezlordy (itens, rostos de mobs e reserva)

Jogo inspirado em Minecraft, sem arte ou marca oficial. Feito com Three.js.

## Estrutura

- `index.html` — o jogo inteiro (HTML + CSS + JS + atlas de texturas)
