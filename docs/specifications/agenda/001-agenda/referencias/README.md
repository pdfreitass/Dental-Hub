# Referências visuais · Agenda atual da clínica

**Status:** referência, não normativo · **Última atualização:** 05/12/2026 · **Spec:** [SPEC-001](../spec.md)

Capturas da agenda que a clínica usa hoje, guardadas como inspiração para a [SPEC-001](../spec.md) e para o [design-system.md](../../../../standards/design-system.md). Elas mostram o que a equipe já conhece; não são requisito nem modelo a copiar.

## Proteção de dados

As capturas originais tinham nomes e telefones de pacientes e nomes de profissionais. Por isso, **a linha de detalhes de cada consulta foi coberta por uma faixa escura**, e só os horários ficaram visíveis. As originais não foram versionadas. Qualquer nova captura segue a mesma regra antes de entrar no repositório ([seguranca-e-lgpd.md](../../../../security/seguranca-e-lgpd.md)).

## Imagens

| Arquivo | O que mostra |
|---|---|
| [agenda-atual-12h55-13h55.png](agenda-atual-12h55-13h55.png) | Sequência de consultas de 5 em 5 minutos, a maioria verde, duas cinzas e uma vermelha (cancelada) |
| [agenda-atual-14h35-15h05.png](agenda-atual-14h35-15h05.png) | Horários livres, uma consulta azul (confirmada) e duas vermelhas (canceladas) |

![Agenda atual, 12h55 a 13h55](agenda-atual-12h55-13h55.png)

![Agenda atual, 14h35 a 15h05](agenda-atual-14h35-15h05.png)

## O que a referência mostra

- **Uma cor de fundo por estado**, ocupando o bloco inteiro:

  | Cor | Valor aproximado | Estado |
  |---|---|---|
  | Azul | `#6BA5C2` | Confirmado |
  | Vermelho | `#FF4040` | Cancelado |
  | Verde | `#40A040` | Atendido |
  | Cinza | `#A0A0A0` | Não identificado na captura `[PRECISA ESCLARECER]` |

- **Grade de 5 minutos**, com a hora de cada linha numa coluna fixa à esquerda.
- **Uma linha por consulta**: no topo do bloco, o intervalo (ex.: `13:00 - 13:05`); abaixo, uma única linha com os dados separados por `|` (paciente, tipo de consulta, convênio ou particular, telefone, cidade, profissional e, quando há, a origem da confirmação ou do cancelamento).
- Horários livres aparecem como linhas vazias, sem marcação.
- Consultas canceladas continuam visíveis no horário, como pede o RF-007 da SPEC-001.

## Pontos de atenção para o Dental Hub

- A referência indica o estado **só pela cor**. A SPEC-001 (H1, critério 5) e o design system exigem cor **e** nome **e** ícone.
- A grade de 5 minutos é um dado para a dúvida **D2** da SPEC-001, que hoje propõe 15 minutos. A decisão continua na spec.
- A referência usa quatro cores, e a tabela de H3 da SPEC-001 tem oito estados (Marcado, Confirmado, Chegou, Em atendimento, Atendido, Faltou, Cancelado, Remarcado). As cores e ícones de cada um seguem pendentes no [design-system.md](../../../../standards/design-system.md#pendências).
