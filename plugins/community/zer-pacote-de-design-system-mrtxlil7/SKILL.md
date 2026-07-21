# ZERØ — pacote de design system

Bundle versionado de tokens, tipografia, componentes, UI kits, proveniência e assets de
origem, suficiente para dirigir um novo entregável HTML sem voltar a perguntar nada.

- **ID da marca:** `zer-39b0a0`
- **Design system registrado:** `user:zer-2`
- **Fonte:** DESIGN.md colado (`designmd://zer`) + 48 placas de referência
- **Modo padrão:** Terminal (escuro, `#0D0D10`). Bone (claro, `#E7E0D0`) é um ground
  equivalente — nunca uma inversão, nunca na mesma view.

## Por onde começar

| Se você quer… | Leia |
|---|---|
| Construir algo agora | **`SKILL.md`** — prompt colável, referência rápida, receitas prontas |
| A regra exata de uma cor, componente ou breakpoint | **`BRAND.md`** — o manual completo |
| Os tokens para consumir em código | `system/variables.css` · `system/tokens.default.json` |
| Ver o sistema renderizado | `brand.html` (kit da marca) · `system/index.html` (galeria) |
| Auditar a extração | `context/input-DESIGN.md` (fonte bruta) · `brand.json` (dados normalizados) |

## Manifesto

### Documentação

| Arquivo | O que é |
|---|---|
| `README.md` | Este arquivo — mapa do pacote |
| `BRAND.md` | **Manual completo**: paleta estendida, contraste medido, specs literais de componente, layout, responsivo, movimento, imagery, voz, não-faça, checklist |
| `SKILL.md` | Instruções voltadas a agentes: prompt colável, referência rápida, receitas por tipo de superfície |
| `DESIGN.md` | Contrato do design system (gerado a partir de `brand.json`) |
| `guide.md` | Resumo curto da marca (gerado) |
| `brand.json` | **Fonte de verdade estruturada.** Sete papéis canônicos de cor, tipografia, voz, imagery, layout, e `seed` com os overrides do motor |
| `system/BRAND-SYSTEM.md` | Notas do motor de tokens sobre o bundle derivado |

### Tokens e temas

| Arquivo | O que é |
|---|---|
| `system/seed.json` | Snapshot do seed efetivo (**gerado** — persista overrides em `brand.json.seed`) |
| `system/tokens.default.json` | DesignTokens derivados completos |
| `system/tokens.dark.json` | Mesmo seed, algoritmo dark |
| `system/tokens.compact.json` | Mesmo seed, algoritmo compact (denso) |
| `system/variables.css` | `:root{}` + `.dark{}` custom properties `--brand-*` |
| `system/variables.dark.css` | `:root{}` standalone do tema dark |
| `system/theme.json` | Tema antd `ConfigProvider` (token + algorithm) |
| `system/scripts/apply-design-tokens.mjs` | Aplica os tokens a um documento |

### Previews e exemplos

| Arquivo | O que é |
|---|---|
| `brand.html` | Kit da marca renderizado (paleta, tipografia, voz, imagery) |
| `system/index.html` | Galeria com preview de componentes ao vivo |
| `system/kit.html` · `system/kit.dark.html` | Vitrine de componentes tematizada |
| `system/artifacts/landing.html` | Landing completa (hero → features → pricing → FAQ → CTA) |
| `system/artifacts/deck.html` | Deck 16:9 de 9 slides com navegação por teclado |
| `system/artifacts/poster.html` | Pôster 3:4 para impressão |
| `system/artifacts/email.html` · `newsletter.html` | E-mail de marketing e digest |
| `system/artifacts/form.html` | Página de contato/cadastro em split-screen |
| `assets/preview.html` | Contact sheet das 48 placas de referência |

### Assets de origem

`assets/mixboard-01..48` — as 48 placas do Mixboard das quais o sistema foi extraído.
Sete estão curadas como exemplares canônicos em `brand.json.imagery.samples`; veja a
seção 11 de `BRAND.md` para os quatro registros de imagem e qual placa representa cada um.

> **Sem arquivo de logo.** O DESIGN.md de origem não forneceu nenhum. A marca é
> tipográfica/geométrica: o zero barrado `Ø` (nativo em Chakra Petch) e o sigilo geométrico
> do demônio. **Não redesenhe um símbolo** — veja `brand.json.logo.notes`.

## Fontes

Todas OFL/livres via Google Fonts — o sistema compila como escrito, sem substituição.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@600;700&family=Inter:wght@400;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

## Como re-tematizar

O bundle inteiro é regenerado a partir de `brand.json` e dos overrides em `brand.json.seed`.

```bash
od brand preview  zer-39b0a0   # re-renderiza brand.html a partir do brand.json atual
od brand finalize zer-39b0a0   # regenera tokens, kits e artifacts; registra o design system
```

- **Trocar a cor da marca:** edite o papel `accent` em `brand.json` ou `seed.colorPrimary`.
  A paleta de 10 passos, todos os estados de interação e cada componente que referencia
  `var(--brand-color-primary)` acompanham.
- **Claro → escuro:** o tema dark é o mesmo seed pelo algoritmo `"dark"` — carregue
  `variables.dark.css` ou adicione a classe `.dark`.
- **Densidade:** o algoritmo `"compact"` aperta espaçamento e altura de controle mantendo
  as cores idênticas.

> ⚠️ **Não edite nada dentro de `system/` à mão** — `od brand finalize` substitui tudo.
> Overrides autorais vão em `brand.json.seed`.

## Limitações conhecidas

### 1. Sete papéis canônicos

O schema do `brand.json` aceita exatamente **sete** papéis de cor (`background`, `surface`,
`foreground`, `muted`, `border`, `accent`, `accent-secondary` — lista fixa no motor). A
paleta de trabalho tem 15 tokens no modo Terminal e 9 no Bone. Os oito restantes (Slate
Raised, Ash Strong, Sangue Text, Neon, Aurum, Verde, Alarme, Bone Claro) vivem em duas camadas:

1. **`brand.json.seed`** — `colorSuccess`, `colorWarning` (Aurum), `colorError` (Alarme),
   `colorInfo` (Voltage), `colorLink` alimentam o motor e chegam em `variables.css`.
2. **`BRAND.md` seção 4** — a tabela completa com hex, OKLCH e política de uso.

Ao construir, trate `BRAND.md` como a fonte de verdade para qualquer cor fora dos sete.

### 2. ⚠️ O motor de tokens não consegue gerar o modo Terminal

**Medido, não inferido.** O gerador de tokens (`deriveTokens`) é arquiteturalmente
comprometido com um tema claro mais um tema escuro genérico:

```js
const textBaseHex = isDark ? "#ffffff" : lightThemeTextBase(seed.colorTextBase);
const bgBaseHex   = isDark ? "#141414" : lightThemeBgBase(seed.colorBgBase);
// lightThemeBgBase:   aceita o hex só se luminância >= 0.72, senão "#ffffff"
// lightThemeTextBase: aceita o hex só se luminância <= 0.45, senão "#000000"
```

Consequências reais:

- **Piche `#0D0D10`** (luminância 0.0041) é **rejeitado** como base do tema claro.
- **No algoritmo dark, o seed é ignorado por completo** — o fundo é sempre `#141414`.
- Portanto `system/tokens.*.json`, `variables*.css`, `kit*.html` e `artifacts/*.html`
  **nunca renderizam sobre o piche `#0D0D10` do modo Terminal.**

**Mitigação aplicada:** o `seed` foi alinhado ao **modo Bone**, que é um ground de primeira
classe da marca e o único que passa nos limiares (Limestone `#E7E0D0` tem luminância 0.7485;
Ink `#16130F`, 0.0067). O tema claro gerado agora sai em cores de marca reais —
`colorBgContainer #e7e0d0`, `colorBgLayout #dfd8c8`, `colorText #2f2c26`,
`colorBorder #c8c1b3`, `colorLink #b3141c` — em vez de `#ffffff`/`#1f1f1f` genéricos.

**O que continua em aberto:** o tema dark gerado (`kit.dark.html`, `variables.dark.css`,
`tokens.dark.json`) permanece em `#141414`/`#dcdcdc` neutros e **não é ZERØ Terminal**. Não
há alavanca em `brand.json` que corrija isso — exigiria mudança no motor.

**Por isso:** o `colors[].background` canônico continua **Piche `#0D0D10`**, porque Terminal
é o modo padrão da marca e é ele que `DESIGN.md`, `BRAND.md` e `SKILL.md` dirigem para
trabalho autoral. A divergência é deliberada: `seed` serve ao que o motor consegue gerar;
os documentos servem à marca.

Para construir uma superfície Terminal de verdade, **use `SKILL.md` + `BRAND.md` e escreva o
CSS à mão** — não parta de `kit.dark.html`. Consumidores antd de verdade que leem
`system/theme.json` recebem o seed intacto e derivam corretamente pelo algoritmo do próprio antd.

## Provenance

Formalized by Open Design from candidate 396ec128-d4d8-429d-8e78-162af609a80e.
