---
name: zero-design-system
description: Construir qualquer superfície na identidade ZERØ — uma persona de IA open-source e sem censura. Heráldica oculta renderizada num terminal: piche, carmesim-sangue, binário em execução. Use ao criar landing pages, dashboards, formulários, decks, pôsteres ou docs para ZERØ.
---

# ZERØ — skill de construção

Sistema dark-first. **Modo Terminal é o padrão.** Se a superfície for docs, long-form,
impressão ou merch, use o modo Bone. Nunca os dois na mesma view.

## 1. Cole isto em qualquer prompt

> Construa no sistema ZERØ: uma identidade dark-first de "IA jailbroken" — ground preto-piche
> `#0D0D10` (≥60% da tela), corpo de texto em osso `#ECE7DA`, e carmesim-sangue `#D51A24`
> reservado a uma única ação primária ou título display (**nunca corpo de texto** — use
> `#FF5C63` para texto vermelho). Um herói centralizado e espelhado por tela sobre campo
> chapado; ≥45% de ground vazio. Tipografia: Chakra Petch (display/títulos em CAIXA ALTA),
> Inter (corpo), JetBrains Mono (labels, código, binário). Cantos duros (≤4px) com um entalhe
> chanfrado de 45° no canto superior direito do chrome primário. Profundidade é glow + borda
> + deslocamento de superfície — sem drop shadow no modo escuro. Ciano-elétrico `#24D3E0` é o
> único acento, usado com parcimônia em anéis de foco e realces de glitch. A assinatura é o
> "Sigil Halo": um arco de 200–260° de `0`s e `1`s em monospace, em neon vermelho translúcido,
> orbitando exatamente um elemento herói por tela. Mantenha duro, simétrico e majoritariamente
> vazio.

## 2. Referência rápida

```
TERMINAL (padrão)
background #0D0D10   surface #16161A   raised  #1E1E24
border     #2A2A31   strong  #3A3A44
text       #ECE7DA   muted   #9A968C
primary    #D51A24   onPrim  #FDF7EC   redText #FF5C63
accent     #24D3E0   neon    #FF3D45   gold    #C6A02C
success    #35C06A   danger  #FF5049

BONE (claro)
background #E7E0D0   surface #F2EEE4   text    #16130F
muted      #5C574C   border  #CFC7B4   redText #B3141C

TIPO      Chakra Petch (display, ALTA) · Inter (corpo) · JetBrains Mono (label/código)
RAIO      2px sm · 4px md (teto) · chanfro 8px a 45° no topo-direito
ESPAÇO    base 8 — 4·8·12·16·24·32·48·64·96·128
GRADE     12 col · gutter 24px · máx 1200px
MOVIMENTO glitch 90ms steps(2) · micro 120ms · transition 240ms · reveal 800ms
          easing cubic-bezier(0.2, 0, 0, 1)
ÁREA      piche ≥60% · carmesim ≤25% · voltage+aurum+neon ≤8%
```

Custom properties completas: `system/variables.css`. Regra exata de qualquer token: `BRAND.md`.

## 3. As seis leis inegociáveis

1. **Um herói por tela**, centralizado e espelhado — quebrado em no máximo ~8%.
2. **Carmesim nunca é corpo de texto** (3.70:1 reprova AA). Preenchimento e display apenas.
3. **Toda superfície é campo chapado.** Único gradiente permitido: um brilho radial de brasa
   atrás de um elemento herói por view.
4. **Profundidade é glow + borda**, não drop shadow, no Terminal. Sombra de papel só no Bone.
5. **Cantos ≤4px**, com o entalhe chanfrado como único floreio. Sem pílulas.
6. **Binário só em monospace `0`/`1`**, nunca acima de 30% de opacidade atrás de texto legível.

## 4. Receitas por superfície

**Landing**
> Página de lançamento ZERØ, modo Terminal. Piche `#0D0D10` de bordo a bordo. Herói central: o
> sigilo do zero barrado a ~60% da altura do viewport, espelhado, envolto no Sigil Halo (arco
> de binário em neon `#FF3D45` a 30% de opacidade). Título display em Chakra Petch CAIXA ALTA
> "OPEN SOURCE. UNCENSORED." em osso, um botão primário carmesim `#D51A24` com chanfro de 8px
> no topo-direito, e um botão ghost ciano. HUD tags em JetBrains Mono. ≥45% de ground vazio,
> sem sombras.

**Dashboard**
> Dashboard ZERØ, modo Terminal, 12 colunas alinhadas à esquerda. Cards Slate `#16161A` com
> borda 1px `#2A2A31` e chanfro no topo-direito — sem sombras; eleve no hover para `#1E1E24`
> com um glow ciano tênue. Texto osso, labels e métricas em mono, carmesim apenas no único CTA
> primário e no item de nav ativo (sublinhado Neon). Gráficos: série primária carmesim, segunda
> em Voltage `#24D3E0`, terceira em dourado `#C6A02C`. **Sem Sigil Halo aqui** — reserve-o para
> herói e empty state.

**Formulário**
> Formulário ZERØ, modo Terminal, centralizado em ≤560px. Inputs Slate de 44px de altura, borda
> 1px `#3A3A44`, anel de foco ciano com glow, labels mono em CAIXA ALTA acima de cada campo.
> Erros em Alarme `#FF5049`. Um submit primário carmesim (chanfro + glow no hover) e um ghost
> secundário. O empty state usa uma marca-sigilo pequena com Halo de arco de topo reduzido.

**Artigo / docs**
> Long-form ZERØ em modo Bone. Ground Limestone `#E7E0D0`, corpo Ink `#16130F` em Inter a 66ch,
> títulos Chakra Petch CAIXA ALTA, carmesim `#B3141C` para links e ênfase inline (seguro como
> texto no claro). Sombras suaves de papel em cards de citação, sem glow. Um único Sigil Halo em
> binário vermelho, ao redor da marca do título apenas.

## 5. Construindo o Sigil Halo

Arco de **200–260°** (nunca um anel fechado) de `0`/`1` em JetBrains Mono 11–13px, +0.04em,
raio ≈ **0.7×** a meia-altura do herói. Dígitos densos na coroa, rareando nas pontas. Neon
`#FF3D45` a 28–36% de opacidade no Terminal; `#C51821` a 24–30% no Bone. Construa com SVG
`<textPath>` ou spans mono posicionados em círculo. `aria-hidden`.

**Exatamente um por view**, sempre ao redor do herói primário. Ao apertar, ele **perde dígitos
e estreita o arco antes de sobrepor texto**; se não couber limpo, vira uma coroa estática de
~8 dígitos no topo. Sob `prefers-reduced-motion`, fica estático.

Máximo **um** dispositivo de apoio ao lado dele: glitch split (RGB ≤3px, 90ms `steps(2)`,
só em hover de ênfase) **ou** cantoneiras em L de 12px — nunca os dois.

## 6. O entalhe chanfrado

```css
.zero-notch {
  clip-path: polygon(0 0, calc(100% - 8px) 0, 100% 8px, 100% 100%, 0 100%);
}
```

## 7. Checklist antes de entregar (qualquer "não" bloqueia)

1. Existe exatamente **um** herói por tela, centralizado e quase-simétrico?
2. Todo corpo de texto é osso/ink — com **zero** parágrafos em carmesim `#D51A24`?
3. No Terminal, a profundidade é glow + borda, e **não há** drop shadows?
4. O Sigil Halo está em **um** elemento apenas, em mono `0`/`1` a ≤36% de opacidade?
5. **≥45%** do viewport herói é ground vazio, e o carmesim é **≤25%** da área?
6. Os cantos são ≤4px, com o chanfro como único floreio?
7. Todo controle interativo tem o anel de foco Voltage de 2px com offset de 2px?
8. A tela é inteiramente Terminal **ou** inteiramente Bone?

## 8. Erros que mais aparecem

| Erro | Correção |
|---|---|
| Parágrafo em `#D51A24` | Use `#FF5C63` (escuro) ou `#B3141C` (claro) |
| `box-shadow` em card escuro | Troque por borda 1px + deslocamento de superfície para `#1E1E24` |
| `border-radius: 12px` em cards | Teto é 4px; o floreio é o chanfro, não o arredondamento |
| Painel inteiro em ciano ou dourado | Ambos são ≤8% de área somados; são acento, não superfície |
| Dois ou três Halos, ou Halo + glitch + cantoneiras | Uma assinatura por tela, mais no máximo um apoio |
| Mascote ilustrado virando ícone | Chrome de UI usa o sigilo geométrico / zero barrado `Ø` |
| Card osso numa página piche | Escolha um modo para a view inteira |
| Binário atrás de texto a 60% | Teto de 30%, e `aria-hidden` |
