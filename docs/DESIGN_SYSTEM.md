# Design system — Dark Graphite

Identidade aprovada: `interceptor.` / QAInterceptor. Minimalista, developer-first, privacy-first. Sem gradientes, sombras pesadas ou excesso de cards.

| Token | Valor | Uso |
|---|---|---|
| background | #101113 | fundo |
| surface | #1B1C1F | modal |
| selected | #25282B | linha selecionada |
| border | #414247 | contornos |
| text | #F4F4F5 | texto principal |
| muted | #A1A1AA | texto secundário |
| accent | #CBFC84 | ação, captura e sucesso |
| on-accent | #172013 | texto sobre ação |
| error | #FDA4AF | erro |
| method-post | #C4B5FD | método POST |
| accent-muted | #2B3224 | ícone e destaque suave |

Tipografia: Geist (fallback system-ui); código: JetBrains Mono (fallback monospace). Fontes opcionais devem ser empacotadas localmente com licença, sem CDN. Ícones Lucide, 16–20 px; rótulos acessíveis para botões de ícone. Título 18–20 px, texto 13–14 px, metadados 12 px, código 13 px. Espaçamento 4/8/12/16/24 px; raios 6/8/12/16 px. Controles 36–40 px; foco visível de alto contraste. Alvo mínimo 24 px, preferir 36 px. Estados hover, focus, disabled e erro distinguíveis por texto/ícone além de cor. Contraste AA como critério de revisão.

Componentes: AppHeader, CaptureStatus, NetworkTabs, RequestList, RequestRow, InterceptDialog, ModeSelector, StatusSelect, LatencySelect, JsonEditor, RuleAction, PrivacyFooter. Utilizar CSS variables/Tailwind tokens; não duplicar cores arbitrárias. A referência HTML não é código de produção; migrar para React/TypeScript com testes.
