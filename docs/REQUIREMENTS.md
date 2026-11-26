# Requisitos
## POC — v0.1.0
| ID | Requisito / aceitação |
|---|---|
| RF01 | Conectar manualmente à aba escolhida; mostrar domínio e estado real da conexão. |
| RF02 | Capturar Fetch/XHR após conexão; listar método, URL sanitizada, status, duração, payload e resposta quando disponíveis. |
| RF03 | Criar regra por URL exata e método; substituir status e corpo JSON para requisições futuras. |
| RF04 | Simular atraso configurável de 0 a 30000 ms. |
| RF05 | Desativar regra e restaurar respostas originais; liberar requisições não correspondentes. |
| RF06 | Desconectar com segurança, tratar fechamento da aba e conflito com DevTools. |

## V1
Filtros por URL, método e status; painel lateral, detalhes com headers/payload/response, modal de regras, bloqueio, edição de regras, persistência local de configurações desativadas por padrão ao iniciar nova sessão. Distinguir mock antes do envio e alteração após resposta: esta última pode produzir efeitos reais no servidor. Confirmação explícita para ativar regras em métodos de escrita. Domínio autorizado por sessão.

## V2/V3 (fora do MVP)
Modificar request/headers, exportar cURL sanitizado, executar novamente com confirmação, regras de uso único, projetos, importação/exportação, múltiplas abas e evidências.

## Não funcionais
Sem transmissão externa; histórico limitado a 500 registros e corpos a 256 KiB (valores iniciais ajustáveis); dados capturados em memória, não persistidos. Acesso por teclado e contraste AA como meta. Interface em PT-BR. Não prometer captura de iframes, workers, WebSocket, downloads ou tráfego fora da aba na POC.
