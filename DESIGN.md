# MIRY — site v3 (correções Lucas 2026-12-18)

Direção: conhecer a marca passo a passo, uma ideia por tela, respiro grande.
Dials (taste-skill): variância 6, motion 6, densidade 3.
Skills: design_taste_frontend+taste-skill (direção/foto real), site-qualidade-motion
(roteamento), gsap-motion (GSAP+ScrollTrigger+Lenis desktop, reveal clip/y, scrub
contido no hero), emil-motion-taste (ease/duração, nada sem propósito),
feel-toque-motion (press scale .96, hover), color-expert-oklch (paleta abaixo),
hallmark-macroestrutura (capítulos, não hero→features→CTA), frontend-design-direcao
(plano antes do código), typography-craft+microdetalhes-interface (Archivo, balance/
pretty, outline sutil em imagem), impeccable-critica (gate PASS/FAIL),
verificacao_entrega_site_publicado (prova na URL ao vivo).

Paleta (papéis, contraste medido aprox.):
- papel #F7F1E5 (fundo 70%), tinta #2B2118 (texto/títulos, >12:1 no papel),
  tinta2 #5C4B3A (corpo secundário, ~7:1), roxo açaí #4B1D6B (acento raro:
  capítulo, foco, barra de progresso), escuro #211812 (fecho, texto papel >13:1).
- Fundo de sabores: tom claro da cor do sabor, muda junto no crossfade.
  Texto nunca todo roxo.
Logo: nunca digitada/redesenhada — só dentro das fotos aprovadas; hero mostra o
pôster INTEIRO (contain, sem corte), logo visível na primeira tela.
Imagens: só zips enviados por Lucas; nenhuma com object-fit:cover (sem crop);
JPEG q88, largura ~2x da exibição. Sem cardápio. Boné citado no texto.
Motion: sabores alternam automático (3,4s, crossfade .95s + fundo 1s, barra de
progresso, pausa hover/foco/toque, só quando visível); reveal clip-path nas
imagens e y nos textos, once; parallax -26px só no pôster do hero.
prefers-reduced-motion: sem autoplay, sem Lenis/GSAP, conteúdo todo visível.
