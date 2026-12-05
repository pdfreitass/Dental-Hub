# Integrações

**Status:** Em revisão · **Última atualização:** 05/12/2026

Sistemas e serviços externos que o Dental Hub usa ou pode usar. **Nenhuma integração está implementada.** Nenhum contrato, API ou endpoint externo foi definido; eles só entram aqui quando estiverem em uma spec ou plano aprovado.

| Situação | Significado |
|---|---|
| Implementada | Existe no código e está em uso |
| Aprovada | Faz parte do escopo aprovado; ainda não implementada |
| Pendente de confirmação | Está no escopo, mas precisa de aprovação explícita |
| Considerada | Ideia registrada, fora do MVP |
| Excluída do MVP | Decidido que não entra no MVP |

---

## Serviços de infraestrutura

| Serviço | Uso | Situação | Referência |
|---|---|---|---|
| Armazenamento compatível com S3, região São Paulo | Radiografias, fotos e PDFs, com link temporário | Aprovada; provedor pendente | [ADR-005](../ADR.md#adr-005--dados-no-brasil-e-arquivos-fora-do-banco) |
| Provedor de autenticação (Auth.js ou Supabase Auth) | Login e dois fatores | Aprovada; escolha pendente | [ADR-009](../ADR.md#adr-009--autenticação) |
| Hospedagem (Supabase sa-east-1 ou VPS em São Paulo) | Aplicação, banco e cópias de segurança | Aprovada; escolha pendente | [ADR-010](../ADR.md#adr-010--hospedagem) |

## Integrações de negócio

| Integração | Descrição | Situação | Referência |
|---|---|---|---|
| Link para o WhatsApp | Botão "Abrir no WhatsApp" abre o WhatsApp (web ou aplicativo) na conversa do paciente com uma mensagem pronta. A recepção decide enviar. Não usa API, não envia nada e não recebe dados do WhatsApp | **Pendente de confirmação**: está no escopo aprovado do MVP (SPEC-001, H11, prioridade P3), mas precisa de confirmação explícita por envolver um serviço externo | [SPEC-001](../specifications/agenda/001-agenda/spec.md#h11--abrir-conversa-no-whatsapp-p3) |
| WhatsApp oficial (API) para confirmação e lembretes | Envio automático de mensagens | Considerada: primeira fase depois do MVP | [Roadmap](../Roadmap.md#depois-do-mvp) |
| Assinatura digital ICP-Brasil (NGS2) | Prontuário eletrônico sem papel | Considerada | [seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md#prontuário) |
| Emissão de NFS-e | Nota fiscal de serviço | Considerada | [Roadmap](../Roadmap.md#depois-do-mvp) |
| Conciliação bancária e cobrança automática | Financeiro | Considerada | [Roadmap](../Roadmap.md#depois-do-mvp) |
| Convênios e faturamento TISS | Autorização e faturamento com operadoras | Excluída do MVP | [visao.md](../visao.md#fora-do-mvp) |

## Regras para integrações

- Uma integração nova precisa de spec aprovada e, se tiver impacto amplo, de ADR.
- A integração fica atrás de uma porta (interface) na camada de aplicação; a implementação fica na infraestrutura ([arquitetura.md](arquitetura.md#camadas-e-responsabilidades)).
- Dados pessoais enviados a terceiros exigem base legal e registro em [seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md).
- Nenhuma integração envia mensagens, cobra ou altera dados sem uma pessoa decidir ([visao.md](../visao.md#princípios-do-produto)).
