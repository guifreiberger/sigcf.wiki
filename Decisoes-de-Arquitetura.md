> Página gerada automaticamente a partir de [`docs/adr/README.md`](https://github.com/guifreiberger/sigcf/blob/develop/docs/adr/README.md). Para alterar, edite o arquivo no repositório.

# Registros de Decisões de Arquitetura (ADRs)

Cada arquivo registra uma decisão relevante: o contexto em que foi tomada, o que se decidiu, as alternativas descartadas e as consequências. O formato segue a proposta de [Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

| Nº | Decisão | Status | Data |
|---|---|---|---|
| [0001](ADR-0001-node-nestjs-mysql) | Node.js com NestJS e MySQL no lugar de Spring Boot e PostgreSQL | Aceita, pendente de validação com o orientador | 25/09/2026 |
| [0002](ADR-0002-pwa-react-para-o-motorista) | Aplicação web progressiva em React para o motorista, no lugar de app nativo em Flutter | Aceita; complementada pelo 0009 no Android | 25/09/2026 |
| [0003](ADR-0003-autenticacao-jwt) | Autenticação stateless com JWT e perfis no token | Aceita | 25/09/2026 |
| [0004](ADR-0004-monorepo-e-containers) | Monorepo com Docker Compose | Aceita | 25/09/2026 |
| [0005](ADR-0005-datas-sem-fuso) | Datas de coleta como texto e "hoje" no fuso de São Paulo | Aceita | 26/09/2026 |
| [0006](ADR-0006-inteligencia-sem-api-de-ia) | Inteligência por estatística e regressão, sem APIs de IA | Aceita | 27/09/2026 |
| [0007](ADR-0007-notificacoes-web-push) | Notificações com Web Push e chaves VAPID próprias | Aceita | 27/09/2026 |
| [0008](ADR-0008-rastreamento-pelo-navegador) | Rastreamento da coleta pelo navegador, com consultas periódicas e OpenStreetMap | Aceita; limitação de segundo plano resolvida pelo 0009 | 04/11/2026 |
| [0009](ADR-0009-app-android-com-capacitor) | App Android com Capacitor para o trajeto em segundo plano e avisos pelo Firebase | Aceita; GPS em segundo plano substituído pelo 0010 | 05/11/2026 |
| [0010](ADR-0010-servico-nativo-de-rastreamento) | Serviço nativo em Java que grava e envia o trajeto no app Android, sem depender da WebView | Aceita | 06/11/2026 |

Para registrar uma decisão nova, copie o formato de um ADR existente, use o próximo número e adicione a linha nesta tabela. Um ADR não é editado depois de aceito: se a decisão mudar, cria-se outro que o substitui.
