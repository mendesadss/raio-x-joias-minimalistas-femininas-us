# O padrão visual do nicho, medido nas lojas que vendem

> **Isto não é gosto.** São 23 imagens de produto baixadas de 8 lojas que passaram no portão
> desta pesquisa, olhadas uma a uma em 19/08/2026. O prompt de imagem sai daqui, e não da
> imaginação: desenhar sem olhar o mercado é como escrever copy sem ler o anúncio do
> concorrente.
>
> As imagens estão nesta pasta e o índice com loja, produto e preço está em `_indice.json`.
> **Elas são anexo obrigatório na hora de gerar**: prompt sem referência anexada produz
> fundo diferente entre produtos e quebra a grade da coleção.

---

## Os dois arquétipos que aparecem em todas as lojas

### Arquétipo A · packshot em fundo liso quente
Usado como **primeira imagem** de praticamente todo produto. É ele que forma a grade da
coleção, e é por isso que o fundo tem que ser idêntico no catálogo inteiro.

| O que foi medido | Valor observado |
|---|---|
| Fundo | liso, **quente e claro**: marfim/creme (`#FDF6E9`, Avaria) ou cinza neutro claro (`#EDEDED`, Sylvian Grant) |
| Ocupação do quadro | produto em **65% a 80%**, centralizado |
| Colar | curva em **U aberta e simétrica**, corrente visível dos dois lados |
| Brinco e anel | **par** em ângulo 3/4, com sombra suave projetada embaixo |
| Luz | difusa e uniforme, sem reflexo estourado no metal |
| Sombra | suave e curta, ou nenhuma |
| Props | **nenhum**. Sem tecido, sem folha, sem caixa |
| Proporção | 1:1 |

### Arquétipo B · peça no corpo, com o rosto cortado
Usado da segunda imagem em diante. É o que prova escala e uso real.

| O que foi medido | Valor observado |
|---|---|
| Enquadramento | **recorte anatômico**: clavícula e pescoço (colar), orelha (brinco), mão (anel) |
| Rosto | **cortado quase sempre**. No máximo boca e queixo aparecem (Tulas); a Atolea corta na orelha |
| Pele | real, com textura, poros e fios soltos de cabelo. Bronzeada natural, sem retoque de plástico |
| Luz | **natural quente**, lateral, tipo fim de tarde. Nada de estúdio duro |
| Fundo | parede neutra desfocada (bege, off-white) ou ambiente sem informação |
| Roupa | neutra e sem estampa: top branco tomara-que-caia, tricô cru, ombro nu |
| Proporção | 3:4 vertical (corpo) ou 1:1 (macro) |

---

## A paleta que o nicho inteiro usa

Dourado quente · marfim · creme · bege · branco · pele.

**Não apareceu em nenhuma das 23 imagens:** fundo preto, fundo colorido saturado, gradiente,
neon, cenário de estúdio com fundo infinito cinza escuro, prop de pedra ou madeira rústica.

---

## Os cinco erros que a referência real elimina

1. **Rosto inteiro sorrindo para a câmera.** Nenhuma loja do nicho faz isso na foto de
   produto. O rosto compete com a peça, que é o item de US$ 49 que precisa ser visto.
2. **Fundo escuro para “dar luxo”.** O nicho é claro e quente. Fundo escuro tira a peça
   dourada do primeiro plano e muda a categoria percebida.
3. **Joia grande demais.** As peças reais são delicadas: pingente de 6mm, argola fina,
   corrente de 1,2mm. IA tende a engordar a peça e vira bijuteria.
4. **Pele de plástico.** Todas as lojas usam pele com textura visível. Retoque excessivo
   entrega cara de IA na hora.
5. **Fundo diferente entre produtos.** Quebra a grade da coleção, que é a primeira coisa que
   o comprador vê. O fundo do packshot é constante e não se negocia por produto.

---

## Como este padrão vira prompt

Todo prompt de packshot carrega os mesmos cinco blocos, e só o primeiro muda por produto:

```
1. PRODUTO      a peça, com material, espessura e acabamento
2. COMPOSIÇÃO   curva/ângulo, ocupação do quadro, centralização
3. FUNDO        cor exata, liso, sem prop            ← IDÊNTICO em todo o catálogo
4. LUZ E LENTE  câmera, distância focal, abertura     ← IDÊNTICO em todo o catálogo
5. NEGATIVOS    o que não pode aparecer               ← IDÊNTICO em todo o catálogo
```

Os blocos 3, 4 e 5 são constantes do catálogo. Mudar um deles por produto é o que produz
grade quebrada, e é o defeito mais caro porque só aparece quando a coleção já está montada.

---

## Referências por loja

| Loja | Selo | Ticket | O que a imagem dela ensina |
|---|---|---:|---|
| atoleajewelry.com | OBSERVAR | US$ 48,95 | macro extremo em orelha com luz de sol; textura de pele e cabelo reais |
| avariajewelry.com | MODELAR | US$ 44,00 | packshot em marfim, colar em U, luz uniforme sem sombra dura |
| sylviangrant.com | IGNORAR | US$ 39,00 | packshot em cinza claro com sombra suave; par de brincos em 3/4 |
| tulas.co | OBSERVAR | US$ 46,00 | peça personalizada no corpo, rosto cortado na boca, fundo bege |
| indigolune.com | OBSERVAR | US$ 60,00 | anel em macro com pedra colorida, fundo claro |
| oliviajewelry.com | IGNORAR | US$ 54,00 | packshot em branco puro, formato webp, peça pequena no quadro |
| beautifulearthboutique.com | IGNORAR | US$ 28,95 | packshot simples, luz frontal, produto grande no quadro |
| veinci.com | MODELAR | US$ 38,00 | conjunto colar + brinco na mesma foto, fundo claro |

⚠ **A Veinci vende também bolsa e necessaire** (apareceu no catálogo dela). Isso não invalida
a referência de joia, mas mostra que ela não é loja de nicho puro.
