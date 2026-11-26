# Arquitetura
Chrome MV3, TypeScript, Vite, React na V1, CSS/Tailwind opcional. Vitest e Playwright (Chromium com extensão carregada, validar suporte do ambiente). Permissões mínimas: debugger, storage, sidePanel na V1; adicionar outras apenas com justificativa. Definir versão mínima do Chrome após POC (avaliar Chrome 125+ para sessões CDP secundárias).

## Módulos
- background/debugger: attach/detach, onEvent/onDetach, estado por tabId.
- background/network-monitor: Network.enable, requestWillBeSent, responseReceived, loadingFinished/loadingFailed; getResponseBody após conclusão, tratar indisponibilidade e base64.
- background/interceptor: Fetch.enable apenas para padrões necessários; requestPaused, continueRequest, fulfillRequest, failRequest. Separar IDs Fetch/Network, inclusive redirects. Mock na etapa Request; modificação na etapa Response (avaliar getResponseBody do Fetch). Usar conteúdo codificado em base64, cabeçalhos coerentes com o novo corpo, preservar CORS quando aplicável; remover content-length/content-encoding incompatíveis. Não gerar corpo em HEAD/204/304. Tratar respostas binárias/streaming como fora do escopo inicial.
- core/rule-engine: correspondência exata URL+método; primeira regra ativa por ordem explícita vence; validação antes de ativar; limite de atraso e tamanho.
- core/storage: regras locais, schemaVersion, sem histórico nem segredos.
- sidepanel: mensagens tipadas e estado confirmado pelo worker, sem acesso direto à rede interceptada.

## Segurança e ciclo de vida
Ativação manual por aba e origem de API autorizada; não anexar automaticamente. Em erro, liberar requisição quando possível (fail-open), sem duplicar envio. Rastrear pausadas e drenar antes de desabilitar Fetch/detach; watchdog com prazo superior ao atraso máximo. Validar reconexão, suspensão do worker e concorrência na POC; não pressupor que timers sobrevivam. Ao perder sessão, desativar regras e informar usuário. Mascarar Authorization, Cookie, Set-Cookie, chaves e parâmetros sensíveis; não persistir tráfego; não alegar que máscara detecta todos os segredos.

## Referências oficiais para conferir na implementação
- https://developer.chrome.com/docs/extensions/reference/api/debugger
- https://developer.chrome.com/docs/extensions/reference/api/sidePanel
- https://chromedevtools.github.io/devtools-protocol/tot/Network/
- https://chromedevtools.github.io/devtools-protocol/tot/Fetch/
