# MIRY — site-case (DESIGN.md)

Direção: o rio desce a página. Página única editorial, foto liderando, cor vindo da fruta — cada seção muda de margem como folha boiando, sem grade de cards SaaS.
Gesto-assinatura: o seletor de sabores troca cor, pote e marajoara de uma vez; a rolagem revela foto com clip na direção do rio.
Macroestrutura: hero-poster → conceito → nome → sabores interativo → sistema/logo → aplicações editoriais → cardápio/preço → campanha → crédito.

## Paleta (estudo fixo, derivada das peças finais)
Papéis 70-20-10: papel creme do pote manda, roxo açaí estrutura, framboesa é acento raro.
- Papel creme `#F6EFE3` — fundo principal (corpo do pote). Texto roxo sobre ele: contraste alto.
- Roxo açaí `#4B1D6B` — estrutura/texto/logo. Sobre creme ≈ 11:1.
- Verde rio `#173F2C` — seção conceito/campanha, texto creme sobre ele ≈ 10:1.
- Framboesa camu-camu `#D90452` — acento único por tela (preço, detalhe), nunca texto pequeno.
- Terracota marajoara `#B4552D` — faixa/detalhe gráfico.
- Sabores (fundo do seletor, texto creme): açaí #4B1D6B, cupuaçu #5C3220, bacuri #8A5A10, buriti #B34700, taperebá #8A6400, camu-camu #B00342, araçá-boi #5F6216, graviola #22603F.

## Tipo
- Display: Baloo 2 (gorda, arredondada — ecoa o lettering bubble do logo sem redesenhá-lo).
- Texto: Archivo. Metadado/índice: Archivo caixa-alta espaçada.
- Preço com tabular-nums, títulos com text-wrap: balance.

## Motion
Tokens: ease cubic-bezier(.22,1,.36,1); reveal 800ms y 18px stagger .06 once; troca de sabor 360ms crossfade+translate; hover foto scale 1.03.
GSAP+ScrollTrigger via CDN com fallback: sem JS ou reduced-motion, tudo visível e parado no estado final. Sem pin longo no celular, sem rolagem sequestrada.

## Não fazer
Sem gradiente roxo, sem glass, sem card dentro de card, sem legenda sob foto, sem frase de efeito vazia, sem pote inventado — só peças finais de miry-arquivos-lucas.
