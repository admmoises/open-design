> ⚠️ **AVISO — ESTE ARQUIVO ESTÁ CONTAMINADO. NÃO USE COMO EVIDÊNCIA DA MARCA.**
>
> O conteúdo abaixo descreve o **Pegasus Alpha**, um sistema de cotação B2B sem relação
> alguma com ZERØ. Ele vazou para cá no setup do projeto e envenenou a primeira extração
> programática (descrição, tom e pilares de mensagem do `brand.json`).
>
> A fonte real e única da marca é **`context/input-DESIGN.md`**. Para o sistema já
> normalizado, use `brand.json`, `BRAND.md` e `SKILL.md`.
>
> Mantido apenas como registro de proveniência do defeito. Corrigido em 20-07.

---

# Design System Source Context

This file is generated during setup and should be treated as source evidence for the design-system project. Use it before writing or revising DESIGN.md, previews, tokens, UI kit examples, or assets.

## Company / Product

Canonical design-system title: Pegasus Alpha é um Design System

Pegasus Alpha é um sistema **production-ready** de cotação inteligente que revoluciona o processo de precificação B2B através de IA avançada. Reduz o tempo de cotação de **horas para minutos** com precisão de **98%+** através de busca inteligente contextual.

### ✨ Principais Features

- **🧠 Busca Inteligente 3 Fases**: Validação + Busca + Observações IA
- **✨ Refinar Análise**: Re-processa items não encontrados (economia ~90%)
- **🔐 Autenticação Multi-usuário**: JWT + RBAC + Isolamento Gemini
- **📦 Suporte a Licitações por Lote**: Cotações multi-lote com export K-Sinfi
- **📋 OCR Dual-Pipeline**: PDF digital (pdfplumber, zero custo) + scans (Gemini) com chunking transparente + preview interativo de páginas
- **💬 Chat Pegasus AI**: Assistente IA com **DeepSeek V4 (default)** ou Gemini (interno) + Function Calling + **perfis de ferramentas** (`tool_registry.py`: perfil `chat-geral` expõe 17 tools — K-Sinfi, Catálogo, Clientes, identificação de licitações por sinais) + execução paralela de tools (`gevent.pool.Pool(10)` em `chat_interactions._execute_pending_function_calls`) + upload de arquivos (PDF, imagens via Gemini Files API) + streaming real via sliding tail buffer (Interactions API)
- **🤖 Agente de Cotação**: Sidebar contextual, perfil `agente-cotacao` com 18 tools (leitura in-memory + escrita + I/O curada), conferência analítica item a item. Cada tool tem **risco declarado** (`read`/`write-baixo`/`write-alto`) — base do permission gate planejado
- **🗂️ Cockpit do Pregão (IDE)**: Workspace full-screen para preparar/auditar uma licitação, estilo Cursor/VS Code. Casca de 4 painéis redimensionáveis/colapsáveis (tamanhos persistidos): árvore-checklist de habilitação (fonte única, ações inline de cofre) · editor multi-aba (Edital/Cofre em PDF com rastreabilidade — realça no edital de onde a IA tirou cada exigência — + Cotação/Proposta como dashboards) + dock de **Atividade do agente** (timeline de ferramentas em tempo real) · agente IA embutido com o **texto integral do edital** no contexto (transcrito por pdfplumber no upload → o DeepSeek, sem visão, responde sobre prazo/valor/specs em vez de alucinar). **Grifar→Citar**: seleciona um trecho do PDF → vira um chip de citação no input do agente. **Múltiplas conversas** por pregão (criar/navegar/excluir). Leitura/organização, nunca submissão — risco jurídico zero
- **⚔️ Disputa de Lances (em construção, branch `feat/disputa-leitura-portal`, NÃO mergeada em master)**: Robô que dá lances ao vivo no pregão do **Compras.gov.br** (meta ~200ms), em dois níveis. **Nível 1 — LER do portal (preparação automática, sem sala ativa):** lê as disputas pendentes do operador (`GET /api/disputa/portal/participacoes`) + os itens cadastrados (`POST /api/disputa/portal/preparar`) e alimenta o fluxo de piso/Excel — só lança no que já existe cadastrado, e a chave da disputa vem da participação (sem campo manual). Parser anti-corruption `leitura.py` (fail-loud, `Decimal` p/ dinheiro, testável offline) + rotas multi-tenant + frontend `ParticipacoesPanel`. **Captura do JWT do portal — RESOLVIDA ao vivo na VPS:** a ponte `comprasnet.gov.br/assinadas/dispensa_eletronica.asp` abre o SPA `comprasnet-web` com o JWT no `sessionStorage`; **10 participações reais da empresa piloto foram lidas** (shape bate com o parser). Descoberta: o captcha das **participações é passivo** (o SPA gera o `?captcha=P1_` sozinho no load → 206). **Já os ITENS divergem:** os itens *da licitação* vêm por endpoint próprio (captcha passivo); **"meus itens"** (itens cadastrados pelo fornecedor + valores propostos — o dado central do robô, endpoint `.../participacoes/{cnpj}/itens/propostas?pagina=N`) **capturado ao vivo 30/06**: funciona por **fetch Bearer puro, SEM nenhum captcha** (status 206 direto, paginado 1-item-por-página) — nunca precisou navegar ao `/acompanhamento-compra` (que abre um hCaptcha de raciocínio que o NopeCHA não resolve). Falta só fiar o parser por TDD contra o fixture real capturado. **`_construir_leitor` FIADO** (worker dedicado em processo isolado via `gevent.subprocess` → ponte `/assinadas/` → interceptação passiva → parse), testado offline. **Guia mestre: `docs/DISPUTA_COMPRASNET.md`.** **Nível 2 — ESCREVER (dar o lance, precisa de sala ativa):** feed de mercado por **STOMP/WebSocket** (`WebSocketStompTransport` real, anti-freeze), núcleo protocol-independent (estratégia stateless + 3 modos + validator + **EventBus** pub/sub), **Cofre A1 cifrado** (AES-256-GCM), CRUD de estratégias (BE+FE), telemetria append-only, `DisputaSessionService` + rotas HTTP/SSE (`/api/disputa/sessions`). Abordagem C: browser real sustenta a sessão (mTLS A1 + JWT por-aba + hCaptcha). **Login automático RESOLVIDO ao vivo (29-06):** o NopeCHA **Recognition API** resolve o hCaptcha IN-CONTEXT (reconhece os tiles do widget da página; o nosso browser clica → token da nossa sessão → válido) via **IP residencial** — o Token-API era rejeitado pelo gov.br (binding de sessão). Login assistido (VNC) segue como fallback. **Ainda NÃO dispara lance em produção** — a camada offline do Nível 2 está pronta e testada, mas exige sala ativa
- **🏷️ Enriquecimento de Catálogo**: Dashboard admin para metadados de produtos + exclusão determinística
- **📊 Dashboard Responsivo**: Virtualização + Performance 60fps
- **💰 Precificação Dinâmica**: Margens customizáveis por item
- **📤 Export Personalizado**: Excel + PDF com timbrado, carimbo CNPJ, assinatura e marca d'água
- **⚡ Performance Otimizada**: Bundle 142KB, <50ms interações
- **🎨 Interface Moderna**: Tailwind CSS v4 + Glassmorphism
- **📝 Formulário de Feedback**: Standalone wizard 3 steps, deployado em `feedback.pegasusflow.cloud`
- **📡 SSE Monitoring**: Detecção de conexões zombie, cleanup loop, worker cancellation, endpoint de métricas
- **👥 Cadastro de Clientes**: Upload Excel em massa, seleção em PDFs
- **🏢 Multi-tenant**: Isolamento por company_id em todas as camadas

## Source Links

- None linked.

## GitHub Repositories

- None linked.

Connector status: GitHub connector is not configured; repository intake will use local git credentials or authenticated GitHub CLI when possible.

## Local Code

Linked folders readable by the local agent: none.

Copied browser-selected code snapshot files under `context/local-code/`: none.

## Design And Brand Resources

Figma files selected: none.

Decoded Figma snapshots: none.
Fonts, logos, and assets selected:
- preview.html
- mixboard-48.png
- mixboard-47.png
- mixboard-46.png
- mixboard-45.png
- mixboard-44.png
- mixboard-43.png
- mixboard-42.png
- mixboard-41.png
- mixboard-40.png
- mixboard-39.png
- mixboard-38.png
- mixboard-37.png
- mixboard-36.png
- mixboard-35.png
- mixboard-34.png
- mixboard-33.jpg
- mixboard-32.jpg
- mixboard-31.jpg
- mixboard-30.png
- mixboard-29.jpg
- mixboard-28.png
- mixboard-27.png
- mixboard-26.png
- mixboard-25.png
- mixboard-24.png
- mixboard-23.jpg
- mixboard-22.png
- mixboard-21.png
- mixboard-20.png
- mixboard-19.png
- mixboard-18.png
- mixboard-17.png
- mixboard-16.png
- mixboard-15.png
- mixboard-14.png
- mixboard-13.png
- mixboard-12.jpg
- mixboard-11.png
- mixboard-10.png
- mixboard-09.png
- mixboard-08.jpg
- mixboard-07.png
- mixboard-05.jpg
- mixboard-03.png
- mixboard-06.jpg
- mixboard-04.jpg
- mixboard-02.png
- mixboard-01.png

Uploaded brand asset files under `assets/`:
- assets/preview.html
- assets/mixboard-48.png
- assets/mixboard-47.png
- assets/mixboard-46.png
- assets/mixboard-45.png
- assets/mixboard-44.png
- assets/mixboard-43.png
- assets/mixboard-42.png
- assets/mixboard-41.png
- assets/mixboard-40.png
- assets/mixboard-39.png
- assets/mixboard-38.png
- assets/mixboard-37.png
- assets/mixboard-36.png
- assets/mixboard-35.png
- assets/mixboard-34.png
- assets/mixboard-33.jpg
- assets/mixboard-32.jpg
- assets/mixboard-31.jpg
- assets/mixboard-30.png
- assets/mixboard-29.jpg
- assets/mixboard-28.png
- assets/mixboard-27.png
- assets/mixboard-26.png
- assets/mixboard-25.png
- assets/mixboard-24.png
- assets/mixboard-23.jpg
- assets/mixboard-22.png
- assets/mixboard-21.png
- assets/mixboard-20.png
- assets/mixboard-19.png
- assets/mixboard-18.png
- assets/mixboard-17.png
- assets/mixboard-16.png
- assets/mixboard-15.png
- assets/mixboard-14.png
- assets/mixboard-13.png
- assets/mixboard-12.jpg
- assets/mixboard-11.png
- assets/mixboard-10.png
- ...and 9 more files.

## Notes

No additional notes provided.

## Review Contract

- `/design-systems/create` only collected setup inputs. All GitHub extraction, website/source URL review, local evidence intake, source reading, design-system construction, package audit, and artifact writes should happen inside this project workspace.
- DESIGN.md is the canonical source of truth.
- Use the canonical design-system title above for headings, README/SKILL names, preview labels, and UI-kit copy unless inspected evidence proves a more accurate product name. Never title the system from URL protocol text such as `https`.
- colors_and_type.css should hold concrete reusable tokens when the source evidence supports them; if fonts/ contains preserved font files, colors_and_type.css must bind those files with @font-face, @import, or url(...) references so typography does not fall back to substitute fonts.
- README.md and SKILL.md should make the extracted system reusable as a real Open Design design-system package.
- README.md should include a source-backed Product Overview/Product Context section, source repository or source folder references, package contents, a concrete `## Preview Manifest` listing every generated `preview/*.html` card, and reuse workflow, similar to Claude Design exports.
- SKILL.md should include YAML frontmatter with `name`, `description`, and `user-invocable`, plus Claude-style reusable skill sections: What is inside, Source context, When to use this skill, How to use, and Design system highlights. The usage guidance should point agents at README.md, DESIGN.md, colors_and_type.css, preview/, assets/, build/, fonts/, source_examples/, and ui_kits/app/.
- README.md, SKILL.md, DESIGN.md, and ui_kits/app/README.md must describe the final focused preview cards and `ui_kits/app/` paths, not old scaffold names such as `preview/typography-scale.html` or `ui_kits/generated_interface/`.
- preview/ should contain small reviewable HTML cards for typography, color themes, spacing, radius, shadows, brand assets, and component evidence.
- source_examples/ or equivalent root/nested source files should preserve selected high-signal original components when snapshots include substantial app/component source, similar to Claude Design exports that keep files like SelectModelButton.tsx or ChatNavBar/index.tsx alongside the package. These examples should contain substantive original implementation code, not tiny stubs that only share the component name.
- ui_kits/app/ should contain an applied interface example, plus substantive role-based files under `ui_kits/app/components/` when the source snapshots include representative app shells, navigation, chat/input surfaces, or reusable components. `ui_kits/app/README.md` should explain structure, component files, usage, design notes, and source basis. `ui_kits/app/index.html` must load `../../colors_and_type.css`, must load/import/compose the modular component files, and must mount/render the composed interface instead of staying as a standalone generic static mock or disconnected script list. If the entry directly loads `.jsx`/`.tsx` files, include React, ReactDOM, and Babel standalone scripts and expose each loaded component as `window.ComponentName` / `globalThis.ComponentName`, or write compiled browser-ready JavaScript instead. For chat/workspace evidence, cover app shell, sidebar/navigation, assistant/list rail, chat area, input bar/composer, and message bubble/comment roles; the app shell component must compose those roles into one product-like surface. Placeholder component shells are not sufficient.
Claude-style UI-kit entry contract:
- When `ui_kits/app/components/*.jsx` or `*.tsx` files exist, `ui_kits/app/index.html` must behave like a runnable browser entry, not a static mock.
- Use the same structure as Claude Design exports: load React, ReactDOM, and Babel standalone scripts, load `../../colors_and_type.css`, create a `#root`, load each component script from `components/`, then render the composed `App` component.
- `App.jsx` must assign `window.App = App` (or `globalThis.App = App`), and every directly loaded component file must expose the same browser global for its component name.
- Use this skeleton for direct JSX component kits, replacing the component list only when evidence supports different names:
```html
<script src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"></script>
<link rel="stylesheet" href="../../colors_and_type.css">
<div id="root"></div>
<script type="text/babel" src="components/Sidebar.jsx"></script>
<script type="text/babel" src="components/AssistantsList.jsx"></script>
<script type="text/babel" src="components/ChatArea.jsx"></script>
<script type="text/babel" src="components/MessageBubble.jsx"></script>
<script type="text/babel" src="components/InputBar.jsx"></script>
<script type="text/babel" src="components/App.jsx"></script>
<script type="text/babel">
const { App } = window;
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
</script>
```
- Preview cards and UI-kit visuals should explicitly label or model source-backed modules from the captured evidence instead of generic placeholder modules.
- assets/, build/, fonts/, and context/ should preserve logos, app icons, tray icons, installer/runtime icons, wordmarks, font files, provenance, and source notes for future projects.
Claude-style build asset contract:
- When evidence includes `context/.../files/build/...`, create a root `build/` directory and copy representative runtime assets there with their original filenames and path intent, such as `build/icon.png`, `build/logo.png`, `build/tray_icon.png`, and `build/icon.ico`.
- Copy those runtime assets byte-for-byte from the captured `context/.../files/...` snapshots. Do not redraw, re-encode, optimize, or substitute generated placeholders for files that the evidence already captured.
- Do not satisfy build/runtime icon evidence by only renaming those files into `assets/`. `assets/` may include convenience aliases, but root `build/` must preserve the source runtime files for future agents and package consumers.
- `preview/brand-assets.html` should reference at least some real preserved files from `build/` or `assets/` with `<img>`, `<picture>`, `<object>`, or CSS `url(...)`, and README.md / SKILL.md should mention `build/` in the package manifest when it exists.
- preview/brand-assets.html should visibly reference preserved files from assets/ or build/ instead of recreating logos/icons as inline placeholder drawings.
- GitHub evidence must come from the bounded `github-design-context` command, not direct connector tree/content/raw tool calls. The command tries this-device git first, authenticated GitHub CLI second, and connector-platform fallback only when local access cannot read the repository.
- Linked local folder evidence should come from the bounded `local-design-context` command, which writes a local evidence note and snapshots under `context/local-code/` before final design-system rules are drafted.
- Before marking the design system ready, run `"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings` and fix every reported error or warning.
- Draft design systems cannot be used by other projects until published.
