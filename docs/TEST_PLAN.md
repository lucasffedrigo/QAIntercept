# Plano de testes
Fixture local com GET /api/users (200), POST /api/users (201 e contador de gravações), /api/slow, /api/error, CORS e redirecionamento. Dados sintéticos. Evidenciar com prints/GIF e logs sanitizados, nunca credenciais.

| ID | Prioridade | Dado / Quando / Então |
|---|---|---|
| CT01 | P0 | Aba conectada / executar GET / exibir método, status e JSON reais. |
| CT02 | P0 | Mock POST 500 / enviar formulário / frontend recebe 500 e contador do servidor não muda. |
| CT03 | P0 | Modify Response em POST / executar / frontend recebe erro simulado e contador aumenta uma vez. (V1) |
| CT04 | P0 | Regra ativa / chamada não correspondente ou outra aba / resposta original intacta. |
| CT05 | P0 | Regra ativa / desativar e repetir / resposta original. |
| CT06 | P0 | Requisições concorrentes e pausadas / interromper captura / nenhuma permanece indefinidamente bloqueada, sem reenvio duplicado. |
| CT07 | P0 | Desconexão/aba fechada / verificar painel / estado correto, regras desativadas. |
| CT08 | P1 | Delay 0, 1, 30000, -1, 30001 / validar / limites aceitos, inválidos rejeitados; medir atraso adicional com tolerância explícita. |
| CT09 | P1 | JSON inválido, status inválido, 204 com corpo / salvar / rejeitar com mensagem. |
| CT10 | P1 | Duas regras coincidentes / executar / primeira vence (V1). |
| CT11 | P0 | Headers e query sensíveis / capturar / máscara e ausência de persistência. |
| CT12 | P1 | Modal aberto / Tab, Escape, salvar inválido / foco contido, retorno ao disparador, feedback acessível (V1). |

Unitários: validação e matching; integração: adaptador CDP simulado; E2E: Chrome real com fixture local. Registrar versão do Chrome, resultado, evidência e defeitos. Testes não executados devem permanecer pendentes.

## Revisão visual v2 (após POC)
- Em 320, 400 e 480 px, modal sem overflow horizontal; CTA acessível com rolagem.
- Alternar Mock/Modify/Block: aviso correto, campos aplicáveis, sem status HTTP fictício em bloqueio.
- JSON inválido, atraso fora do limite e status incompatível: impedir ativação; formatar mantém significado.
- Ativação explícita, confirmação em métodos de escrita, editar sem aplicar silenciosamente; fechar modal mantém regra ativa.
- Navegação por teclado, Escape, foco restaurado, estados de erro e contraste AA.
- Comparar screenshot da extensão real com referência HTML; registrar diferenças justificadas.
