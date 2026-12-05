# Padrões de testes

**Status:** Em revisão · **Última atualização:** 05/12/2026

Como o Dental Hub é testado e quando uma funcionalidade é considerada validada. Ferramentas: Vitest para unidade e integração, Playwright para interface ([ADR-004](../ADR.md#adr-004--vitest-e-playwright-para-testes)). Nenhum teste existe ainda.

---

## Estratégia

Os testes **provam a spec**: cada critério de aceitação tem pelo menos um teste automatizado que o comprova. A maior parte dos testes fica nas camadas de domínio e aplicação, que são rápidas e não dependem de banco nem de tela.

| Nível | O que cobre | Depende de | Ferramenta | Volume |
|---|---|---|---|---|
| Unidade | Regras do domínio e casos de uso, com portas em memória | Nada externo (sem banco, rede ou tela) | Vitest | Maior |
| Integração | Implementações das portas (repositórios no PostgreSQL), rotas da API, permissões no back-end | Banco de teste | Vitest | Médio |
| Interface (ponta a ponta) | Fluxos principais das telas, teclado, estados visíveis | Aplicação rodando | Playwright | Menor, só fluxos principais |

## Testes unitários

- Toda regra de domínio e todo caso de uso têm testes de unidade.
- Cobrir o caminho feliz, cada regra violada e os limites (ex.: agendamento que termina exatamente quando outro começa).
- Usar implementações em memória das portas; nada de banco ou rede.
- Um teste verifica um comportamento; nomes descrevem o comportamento, não o método.

## Testes de integração

- Cada implementação de porta é testada contra o recurso real (banco de teste), com os mesmos casos da implementação em memória.
- Toda rota da API tem teste de **permissão**: um perfil sem acesso recebe recusa, mesmo chamando a rota diretamente.
- Operações importantes têm teste que confirma o registro de auditoria.
- Restrições de concorrência (ex.: duas marcações no mesmo horário) têm teste dedicado.

## Testes de interface

- Fluxos principais de cada tela (ex.: marcar, remarcar e mudar o estado de uma consulta) têm teste ponta a ponta.
- Os testes usam o teclado onde a spec exige acessibilidade por teclado.
- Verificam o que o usuário vê: estados com nome, mensagens de erro, opção "Desfazer".

## Critérios de aceitação e regras de negócio

- Cada critério de aceitação da spec (`CA-NNN`, ou `H2.6` na SPEC-001) tem pelo menos um teste que cita o seu identificador.
- Cada regra de negócio (`RN-NNN`) tem teste de unidade no domínio ou no caso de uso.
- A seção "Rastreabilidade" da spec liga critérios a testes durante a implementação ([specifications/README.md](../specifications/README.md#rastreabilidade)).

## Nomenclatura

- Descrições em português, no formato de comportamento: "impede marcar dois agendamentos sobrepostos para o mesmo dentista".
- Testes que comprovam um critério de aceitação começam com o identificador: `SPEC-001/H2.6: impede marcar em horário bloqueado`.
- Agrupe por caso de uso ou regra (`describe('MarcarConsulta')`).
- Arquivos de teste seguem a convenção definida no plano da primeira spec ([padroes-de-codigo.md](padroes-de-codigo.md#organização-de-arquivos)).

## Dados de teste

- Testes, seeds, capturas de tela e demonstrações usam **somente dados fictícios**.
- Dados reais de pacientes **nunca** entram em testes, seeds, capturas, demonstrações ou relatórios de erro.
- CPFs e telefones de teste são gerados ou claramente fictícios.
- Horários de teste são fixos e no fuso da clínica (America/Sao_Paulo), para não depender do relógio da máquina.

## Regras invioláveis

- Um pull request não é aprovado com testes falhando.
- Testes não são desligados, ignorados ou apagados para "passar".
- Um defeito corrigido ganha um teste que falharia sem a correção.

## Quando uma funcionalidade está validada

Uma funcionalidade só está validada quando cumpre a [Definição de pronto](../specifications/README.md#definição-de-pronto). Para os testes, isso significa:

- [ ] todos os critérios de aceitação da spec têm teste e passam;
- [ ] todas as regras de negócio têm teste de unidade;
- [ ] as permissões estão cobertas por teste de integração;
- [ ] os fluxos principais de tela têm teste de interface;
- [ ] as telas principais foram testadas com pessoas da clínica piloto, quando a spec exige (ver [design-system.md](design-system.md)).
