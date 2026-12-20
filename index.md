---
layout: default
title: Bíblia de Prompts
---

# Bíblia de Prompts — Julio Cesar Campos Machado

**Versão viva · criada em 2026-12-19**

Esta Bíblia nasceu de um erro repetido: o avatar do DJ Musinho saiu com recorte feio duas vezes. A culpa não foi do pedido do Julio. A culpa foi da receita: fundo branco para um robô branco, recorte duro e nenhuma limpeza de franja.

Aqui ficam as receitas que funcionam, os resultados reais e o jeito certo de pedir. O Julio pode falar a ideia do jeito dele. O Muse traduz para a fórmula. Ninguém precisa decorar inglês nem termo técnico.

---

## 1. A fórmula de ouro

Um prompt bom tem sete peças:

> **PERSONAGEM/OBJETO + AÇÃO/POSE + ESTILO + FUNDO + LUZ + RESTRIÇÕES + FORMATO**

Exemplo traduzido:

| O Julio fala | O prompt vira |
|---|---|
| “Quero o Musinho acenando” | personagem travado + pose de acenar + render 3D profissional |
| “Fundo limpo pra recortar” | fundo magenta sólido `#FF00FF`, sem sombra, sem chão |
| “Não pode parecer criança” | proporções adultas, pernas longas, postura confiante; nunca bebê/chibi |
| “Quero ele tímido” | ombros para dentro, mãos juntas, olhar baixo e para o lado |
| “Sem texto estranho” | nenhum texto, letra, número, logo ou marca d’água |
| “Vai pro site” | folha horizontal 2048×1024, corpo inteiro, pés na mesma linha |

### Regra de parceiro

O Julio não precisa “saber pedir”. Ele diz o que quer ver. O Muse completa as peças que faltam e mostra o resultado. Se o resultado sair errado, corrige-se a receita — não se culpa o pedido.

---

## 2. Checklist antes de gerar

Antes de apertar o botão, conferir:

- [ ] Quem é o personagem/objeto? Há imagem de referência travada?
- [ ] Quantas poses/versões? Estão numeradas?
- [ ] O corpo inteiro aparece? Pés e mãos não podem cortar.
- [ ] O fundo serve ao uso final? Para recorte: magenta ou verde puro.
- [ ] O estilo está dito? 3D, foto, ilustração, capa, render de produto?
- [ ] A luz está dita? Estúdio, amanhecer, neon, fogo, luz fria?
- [ ] As proibições estão ditas? Sem texto, sem logo, sem sombra, sem cenário.
- [ ] O formato está dito? 1:1, 4:5, 9:16, 16:9, folha de sprites?
- [ ] Se houver texto final, ele será colocado depois em código/editor — nunca confiar texto longo à IA de imagem.

## 3. Checklist depois de gerar

- [ ] É o mesmo personagem em todas as poses?
- [ ] Idade/proporção estão certas?
- [ ] Mãos, pés, fones e acessórios estão inteiros?
- [ ] O fundo está realmente sólido?
- [ ] Há letras inventadas, logo falso ou marca d’água?
- [ ] Ampliando a borda, aparece franja colorida?
- [ ] No tamanho real de uso, continua bonito?
- [ ] O arquivo final foi testado no lugar real (site, capa, vídeo), não só na prévia?

---

## 4. Receita provada nº 1 — Folha de sprites com recorte limpo

### Resultado real

![Folha magenta do Musinho v3](assets/musinho-folha-magenta.webp)

![Recorte final](assets/musinho-recorte.png)

![Borda ampliada](assets/musinho-borda-ampliada.png)

![Quatro estados no chat](assets/musinho-4-estados.png)

### Prompt exato usado em 2026-12-19

```text
Create ONE professional character sprite sheet for DJ Musinho, using the first image only as the identity/color reference: same friendly adult robot DJ mascot, white rounded robot head, dark glossy face screen, bright blue expressive eyes, large yellow broadcast headphones with a small microphone, but redesign him with clearly ADULT proportions: taller body, longer legs, confident rock-star posture, black leather jacket over a royal-blue shirt, dark jeans, white-and-yellow sneakers, subtle yellow lightning emblem with absolutely no letters or text. He must look like an adult radio DJ robot, never a baby, toddler, chibi child, or cute infant; keep the cheeks very subtle or remove the baby blush. Premium polished 3D game-character render, clean studio lighting, crisp silhouette, full body visible head to shoes.

Arrange EXACTLY FIVE separate full-body poses in one horizontal row, evenly spaced, same character, same outfit, same scale, same camera angle, feet on the same baseline:
1) NEUTRAL: standing relaxed, arms down, calm friendly expression.
2) EXCITED: one arm raised high in celebration, other hand giving thumbs-up, joyful expression.
3) SHY: shoulders slightly inward, both hands clasped together in front, eyes looking down and to the side, embarrassed shy expression.
4) THINKING: one hand on chin, other arm crossed, eyes looking upward thoughtfully.
5) SPEAKING: one hand gesturing as if explaining, mouth open in a friendly speaking expression, headset microphone near mouth.

Background must be one perfectly flat, uniform, solid pure magenta #FF00FF chroma-key background across the entire image. No gradient, no floor, no shadow, no scenery, no props, no text, no letters, no numbers, no logos, no watermark, no speech bubbles, no extra characters, no cropped feet or hands. Leave generous magenta space between poses so each pose can be cut out cleanly. Five poses only.
```

### Por que funcionou

1. **Uma folha só:** o personagem não muda de uma geração para outra.
2. **Referência de identidade:** a primeira imagem trava cores, fones e rosto.
3. **Idade escrita sem rodeio:** “adult proportions”, “never baby/chibi”.
4. **Poses numeradas:** a IA não inventa poses extras.
5. **Magenta puro:** o robô é branco/amarelo/azul; magenta não briga com ele.
6. **Sem sombra e sem chão:** sombra vira sujeira no recorte.
7. **Pés na mesma linha:** a animação não pula.

### Recorte certo em Python

Script reutilizável: `~/workspace/radio-tatuape-fm/sprites/recortar-sprites.py`

Ele faz:

1. Mede a cor-chave pelas bordas.
2. Calcula transparência por distância de cor + dominância magenta.
3. Suaviza a borda com feather de 1,6 px.
4. Remove a franja magenta sem trocar por verde.
5. Separa as poses por componentes conectados.
6. Usa a mesma escala em todos os frames.
7. Ancora todos pelos pés.

Comando usado:

```bash
python3 ~/workspace/radio-tatuape-fm/sprites/recortar-sprites.py folha.webp \
  --outdir saida \
  --names neutro,animado,timido,pensando,falando \
  --canvas 512x768 \
  --feather 1.6 \
  --despill 1.0 \
  --proof prova-recorte.png
```

### A lição do recorte feio

O erro antigo tinha quatro causas:

1. **Fundo branco para personagem branco:** a borda some e o recorte come o contorno.
2. **Corte duro por uma cor só:** nasce serrilhado e franja.
3. **Sem despill:** a cor do fundo fica grudada na borda.
4. **Frames recortados um a um sem âncora:** cada pose muda de tamanho e a animação pula.

Correção permanente: **fundo chroma distante das cores do personagem + alfa suave + despill + escala única + âncora nos pés + prova ampliada da borda.**

---

## 5. Receita provada nº 2 — Personagem consistente

Use sempre que o mesmo personagem voltar.

```text
Use the first image as the locked character reference. Keep the exact same face,
head shape, colors, outfit, accessories, proportions and art style. Change ONLY
the pose/expression described below. Do not redesign the character. Do not add
text, logos, props or extra characters. Full body visible, feet on the same
baseline, solid pure magenta #FF00FF background, no floor and no shadow.
Pose: [descrever uma pose por vez ou numerar todas as poses].
```

Regras:

- Referência primeiro, texto depois.
- Uma folha com todas as poses vence cinco gerações separadas.
- Se o personagem mudar, não “consertar no recorte”: gerar de novo com a referência travada.
- Para Juliette Psicose vale a regra de ouro da casa: referência visual travada sempre; nunca só texto.

---

## 6. Receita provada nº 3 — Capa de livro

### Resultado real — *O Deus Não Crucificado*

![Capa O Deus Não Crucificado](assets/capa-deus-nao-crucificado.jpg)

### Prompt-modelo da arte (sem texto)

```text
Vertical book cover art, portrait orientation, no text. An empty wooden cross
slowly dissolving into warm golden light at dawn, white doves rising into a
soft radiant sky, serene and sacred atmosphere, cinematic painterly realism,
deep blue and warm gold palette, generous calm negative space in the upper
third for the title, reverent mood, no people, no letters, no watermark.
```

### Método que evita erro

1. Gerar **só a arte**, sem título.
2. Colocar título, subtítulo e autor depois, com tipografia de verdade.
3. Conferir acentos letra por letra.
4. Renderizar a capa no tamanho final e olhar em tela cheia e em miniatura.

Texto longo dentro da IA de imagem é convite para letra trocada. Arte primeiro, tipografia depois.

### Resultado real — *Enciclopédia da Loucura e do Desejo Humano*

![Capa da Enciclopédia](assets/capa-enciclopedia.jpg)

Prompt-modelo:

```text
Serious striking Portuguese book cover art, vertical portrait, no text.
A human head in profile dissolving into pages, gears, waves and fragments of
desire and madness, dark intellectual atmosphere, high contrast, dramatic
side light, deep blacks with restrained red and gold accents, premium
editorial illustration, clean composition with title space at the top,
no letters, no watermark.
```

---

## 7. Receita provada nº 4 — Arte de divulgação

### Resultado real

![Arte de divulgação da Enciclopédia](assets/arte-divulgacao-enciclopedia.jpg)

### Fórmula da casa

- Uma ideia por arte.
- Título grande, legível no celular.
- Contraste forte.
- Chamada clara.
- Autor/@/link em destaque.
- Nada de texto sobre rosto ou sobre a arte principal.
- Formatos: 1:1 para feed, 4:5 para feed alto, 9:16 para story/reel.

Prompt-modelo da imagem de fundo:

```text
Bold promotional background art, vertical 4:5, dark dramatic scene about
[tema], one strong central subject, cinematic light, clean empty area at the
top for a large title and clean empty area at the bottom for author credit,
no text, no letters, no logo, no watermark.
```

Depois, em código/editor: título, chamada, autor e link. A IA faz a cena; a tipografia faz a venda.

---

## 8. Receita provada nº 5 — Logo e abertura Fire Blast

### Resultado real

![Fire Blast](assets/fire-blast-miniatura.jpg)

### Regra de ouro do logo

**Logo oficial nunca é redesenhado pela IA.** Logo se compõe a partir do arquivo original. A IA/código cria fogo, luz, fundo e movimento ao redor dele.

Roteiro provado do Fire Blast 2027:

```text
Logo ORIGINAL composto, sem redesenhar. Explosão de fogo revela o logo vindo
do fundo. Fundo escuro estiloso 2027, brasas flutuantes, brilho quente atrás
do logo, fechamento limpo com crédito do criador. Formato 16:9, 1920x1080.
```

Para um logo novo:

```text
Minimal vector-style symbol only, one simple memorable shape about [tema],
flat colors, high contrast, centered on a solid dark background, no text,
no letters, no mockup, no watermark.
```

Depois: nome e slogan entram com fonte de verdade, em vetor/editor.

---

## 9. Receita provada nº 6 — Miniatura de vídeo

### Fórmula

- Rosto ou objeto principal grande.
- No máximo 3 palavras grandes.
- Uma emoção clara: medo, alegria, choque, curiosidade.
- Contraste alto.
- Nada de texto sobre o rosto.
- Testar em tamanho pequeno: se não lê no celular, refaz.

Prompt-modelo:

```text
YouTube thumbnail composition, 16:9, [personagem/objeto] large on the left,
expressive face, dramatic light, dark background, clean empty space on the
right for three large words, high contrast, no text, no logo, no watermark.
```

Para a Série do Anel: rosto da Juliette grande, gancho amarelo curto, sem tela preta, referência travada.

---

## 10. Receita provada nº 7 — Render/foto de produto

### Resultado real — Capa Piezo

![Render Capa Piezo](assets/render-capa-piezo.webp)

Prompt-modelo:

```text
Photorealistic product render of [produto], three-quarter view, studio
lighting, clean dark background, sharp materials, realistic reflections,
full product visible, no hands, no text, no logo, no watermark.
```

Regras de honestidade:

- Render é ilustração do conceito, não prova de funcionamento.
- Medida, potência e preço vêm da engenharia/medida real, nunca da imagem.
- Se o produto ainda não foi prototipado, a arte diz “conceito”.

---

## 11. Erros clássicos e correções

| Erro | Causa provável | Correção |
|---|---|---|
| Recorte com franja colorida | Fundo parecido com o personagem; corte duro; sem despill | Fundo magenta/verde distante; alfa suave; despill; prova ampliada |
| Personagem muda a cada pose | Gerações separadas, sem referência | Uma folha só + imagem de referência travada |
| Personagem infantil sem querer | Proporções não foram ditas | Escrever “adult proportions; never baby/chibi” |
| Texto com letra errada | Texto longo gerado pela IA | Gerar arte sem texto; tipografia depois |
| Logo deformado | IA redesenhou o logo | Compor o arquivo original; IA só faz o entorno |
| Mãos/pés cortados | Enquadramento não foi exigido | “Full body visible, head to shoes, no cropped hands or feet” |
| Animação pulando | Frames com escalas/âncoras diferentes | Mesma escala + âncora nos pés |
| Arte bonita, mas ilegível | Título pequeno ou sobre a imagem | Título grande, área limpa reservada, teste em miniatura |
| Fundo “limpo” com gradiente | Prompt não exigiu cor sólida | “Perfectly flat uniform solid #FF00FF, no gradient, no floor, no shadow” |
| Resultado genérico | Pedido sem estilo/luz/restrições | Completar as sete peças da fórmula |

---

## 12. Como o Julio pede — e como o Muse traduz

O Julio pode pedir assim, do jeito dele:

> “Muse, quero o Musinho com uma luzinha. Se a pergunta for legal, verde. Se for pessoal, ele fica tímido, vermelho.”

A tradução vira:

1. Cinco poses numeradas: neutro, animado, tímido, pensando, falando.
2. Fundo magenta para recorte limpo.
3. Anel de luz no site: verde = animado; vermelho = tímido; azul = neutro; amarelo pulsante = pensando.
4. Classificador simples no cliente lê a pergunta e troca pose + cor.
5. Prova com screenshots dos estados antes de publicar.

É assim que esta Bíblia cresce: **pedido do Julio → receita escrita → resultado provado → lição registrada.**

---

## 13. Registro de lições

### 2026-12-19 — Recorte do Musinho

- **Erro:** sprites com borda feia, personagem infantilizado e animação instável.
- **Causa:** fundo branco, recorte duro, sem despill, sem âncora comum.
- **Correção:** folha única adulta em magenta `#FF00FF`, script com alfa suave + despill + escala única + pés ancorados.
- **Prova:** borda ampliada limpa e quatro estados funcionando no chat.
- **Regra nova:** nenhum sprite entra no site sem prova ampliada da borda.

### Regras permanentes da casa

1. Personagem recorrente sempre com referência travada.
2. Logo oficial nunca redesenhado por IA.
3. Texto final entra depois da arte, com tipografia real.
4. Sprite só com fundo chroma distante das cores do personagem.
5. Nada publica sem prova no tamanho e no lugar reais.
6. Crédito ao Julio em toda arte/vídeo da rádio.
7. Se errar, registra a lição aqui antes de tentar de novo.

---

## 14. Próximas receitas para adicionar

- [ ] Cena da Juliette com referência travada (arte primeiro, animação depois)
- [ ] Vinheta animada a partir de uma imagem aprovada
- [ ] Foto de produto com fundo removido para loja
- [ ] Capa de playlist com selo e logo compostos em código
- [ ] Personagem 2D desenhado (quando o estilo pedir desenho, não 3D)

*Fim da versão 1. Esta Bíblia é viva: cada erro vira lição, cada acerto vira receita.*


---

*Site criado por Julio Cesar Campos Machado · Like Look Solutions — Soluções e Consultoria de TI, desde 1994 · WhatsApp da Rádio Tatuapé FM: +55 11 97060-3441*
