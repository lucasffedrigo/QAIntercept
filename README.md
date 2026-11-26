# QAInterceptor
Extensão Chrome gratuita, local e independente para testes de comportamento HTTP no frontend. Projeto planejado, ainda sem implementação.

## Começar
1. Crie um repositório GitHub (privado inicialmente, licença MIT proposta).
2. Extraia este ZIP na raiz do repositório.
3. Instale Node.js LTS, Git e Chrome. Abra o repositório no Codex.
4. Envie o conteúdo de `PROMPT_POC.md`. Valide a POC antes de avançar.

## Documentos
- AGENTS.md: regras para o agente.
- docs/REQUIREMENTS.md: escopo e critérios.
- docs/ARCHITECTURE.md: decisões técnicas.
- docs/ROADMAP.md: entregas incrementais.
- docs/TEST_PLAN.md: validação baseada em risco.
- docs/UI_SPEC.md: especificação visual aprovada v2.
- docs/DESIGN_SYSTEM.md: tokens e componentes Dark Graphite.
- docs/modal-preview.html: referência visual local, não intercepta tráfego.

Custo de infraestrutura previsto: R$ 0. A instalação local não requer publicação na loja. O Chrome exibe aviso de depuração. A captura não cobre automaticamente todo o navegador.

## Starter Kit v2
Abra `docs/modal-preview.html` no navegador para testar o conceito aprovado: Mock, Modify, Block, status, atraso, formatação e ativação simulada. A demonstração não captura tráfego nem envia requisições. A interface definitiva deve reproduzir essa direção após a POC. Não inclui extensão funcional nem arquivo Figma editável.
