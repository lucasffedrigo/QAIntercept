# Interface aprovada — Dark Graphite v2

Referência oficial: `modal-preview.html`. Protótipo local, com dados simulados, sem motor HTTP. Reproduzir após aprovação da POC, não criar outro tema. Painel lateral Chrome, largura ideal 400–480 px, adaptável até 320 px, sem injetar UI na página testada.

## Painel
- Marca visual `interceptor.` com ícone de raio, subtítulo Local HTTP workspace.
- Estado de captura real, domínio autorizado, iniciar/parar; estado de captura separado de estado de regra.
- Abas Network/Rede e Rules/Regras, contador de regras ativas, busca e limpar histórico. Filtros URL, método, status; Fetch/XHR como padrão.
- Linhas compactas com método, caminho, status e tempo. Seleção abre detalhes e permite criar regra; destacar requisições interceptadas e falhas de rede sem inventar status HTTP.

## Modal — Intercept request
1. Título, subtítulo, fechar. Endpoint e método preenchidos a partir da linha selecionada; correspondência exata de URL completa e método. Mostrar host e caminho; não permitir regra global por padrão.
2. Seletor segmentado Mock / Modify / Block. Mock impede envio ao servidor; Modify altera a resposta depois da execução real; Block interrompe antes do envio. Aviso contextual obrigatório, especialmente para Modify em métodos de escrita.
3. Status HTTP e latência adicional lado a lado (0–30000 ms); ocultar campos que não se aplicam em Block. Falha de rede não é HTTP 500.
4. Editor JSON monoespaçado, validação inline, formatar e copiar. Impedir ativação com JSON inválido ou configuração fora dos limites. Preservar cabeçalhos necessários; tratar respostas sem corpo.
5. CTA verde lima único: Ativar interceptação. Se regra ativa, mostrar Desativar. Alterar campos não modifica silenciosamente regra ativa: desativar explicitamente antes de editar ou exigir aplicação explícita. Confirmação para métodos de escrita antes de ativar. Regras persistidas iniciam desativadas em nova sessão.
6. Rodapé Local only; sem telemetria. Fechar modal não altera regras ativas. Escape fecha; confirmar descarte de edição não aplicada; restaurar foco. Modal com foco contido e rótulos acessíveis. Em painel estreito, rolagem interna e rodapé acessível.

## Idioma
PT-BR nas mensagens e ações; termos técnicos Network, Rules, Mock, Modify, Block, HTTP status e Response body podem permanecer em inglês, como no protótipo aprovado. A decisão busca manter a linguagem familiar a QAs.

## Estados obrigatórios
Captura parada, conectando, ativa, desconectada/erro; lista vazia; detalhes indisponíveis; modal inicial, JSON inválido, regra ativa, bloqueio, confirmação de escrita. Mostrar feedback real do motor; não simular sucesso na versão de produção. Layout e contraste devem ser validados no Chrome real. Não há arquivo Figma editável neste pacote.
