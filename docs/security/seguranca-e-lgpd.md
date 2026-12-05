# Segurança e LGPD

**Status:** Em revisão · **Última atualização:** 05/12/2026

O Dental Hub guarda dados pessoais e **dados de saúde**, que a LGPD classifica como dados pessoais sensíveis. Este documento reúne as regras obrigatórias de proteção. Em conflito com qualquer outro documento, ele prevalece ([ordem de precedência](../README.md#ordem-de-precedência)).

Este documento não substitui orientação jurídica. Pontos que dependem de análise jurídica estão em [Pendências](#pendências).

---

## Dados tratados

| Categoria | Exemplos | Classificação |
|---|---|---|
| Identificação e contato | Nome, CPF, telefone, endereço, dados do responsável | Dado pessoal |
| Saúde | Anamnese, odontograma, evolução clínica, anexos (radiografias, fotos), receitas, atestados | Dado pessoal **sensível** |
| Financeiro | Orçamentos, recebimentos | Dado pessoal |
| Agenda | Agendamentos, estados, histórico | Dado pessoal (revela vínculo com a clínica) |
| Acesso | Usuários, perfis, registros de auditoria | Dado pessoal da equipe |

## Proteção de dados pessoais

- Coletar só o necessário para a finalidade da funcionalidade; cada spec diz que dados usa e por quê.
- Cada tela mostra só o que o perfil precisa. Ex.: a agenda mostra do paciente só nome, telefone e etiquetas; dados clínicos não aparecem nela.
- Dados ficam armazenados no Brasil, criptografados em trânsito e em repouso, com cópia de segurança diária ([ADR-005](../ADR.md#adr-005--dados-no-brasil-e-arquivos-fora-do-banco)).
- Anexos ficam fora do banco e são acessados por link temporário.
- Todo dado pertence a uma clínica, e toda consulta filtra pela clínica ([ADR-006](../ADR.md#adr-006--identificador-da-clínica-em-todos-os-dados)).

## Dados sensíveis

- Acesso a dados de saúde só para perfis que precisam deles no atendimento ([modelo-de-permissoes.md](modelo-de-permissoes.md)).
- Toda visualização de prontuário gera registro de auditoria.
- Exportações de dados de saúde são registradas na auditoria.
- Dados reais de pacientes **nunca** entram em testes, seeds, capturas de tela, demonstrações ou relatórios de erro ([padroes-de-testes.md](../standards/padroes-de-testes.md#dados-de-teste)).

## Autenticação

- Todo acesso exige login individual; contas não são compartilhadas.
- Senhas guardadas com algoritmo de hash próprio para senhas; nunca em texto ou com hash comum.
- O perfil de maior privilégio (dono, no modelo atual) usa autenticação em dois fatores.
- Sessões expiram por inatividade; o tempo será definido na spec de Acesso.
- A solução de autenticação está pendente ([ADR-009](../ADR.md#adr-009--autenticação)).

## Autorização e controle de acesso

- Toda operação verifica a permissão do usuário **no back-end**. Esconder um botão na tela não é controle de acesso.
- O acesso segue perfis, e cada perfil vê só o que precisa ([modelo-de-permissoes.md](modelo-de-permissoes.md)).
- Toda rota tem teste de permissão ([padroes-de-testes.md](../standards/padroes-de-testes.md#testes-de-integração)).
- Toda entrada é validada na fronteira (API) e, quando for uma invariante, de novo no domínio.

## Auditoria e histórico

- Operações importantes geram registro de auditoria com **quem, o quê, quando e sobre qual dado**: criar, alterar, cancelar, ver prontuário, exportar, mudar permissões, login.
- O registro de auditoria não é alterado nem apagado pela aplicação.
- Mudanças de estado relevantes (agendamento, orçamento, pagamento) guardam histórico visível para a equipe, com quem fez e quando.
- O sistema nunca cancela, remarca, cobra ou envia mensagens sozinho; quando sugere algo, a pessoa decide e fica registrado quem decidiu.
- Dados operacionais são excluídos de forma lógica (cancelar, inativar), não física, exceto quando a LGPD exigir a exclusão.

## Logs

Logs técnicos **não** contêm:

- CPF, telefone, endereço ou nome completo de pacientes;
- conteúdo clínico (anamnese, evolução, odontograma, anexos);
- senhas, tokens, chaves ou links temporários.

Use identificadores internos para rastrear um problema. Erros inesperados são registrados sem os dados da requisição que contenham informação pessoal.

## Prontuário

- O prontuário **nunca** apaga nem altera um registro; correções são novos registros que referenciam o anterior.
- A [Resolução CFO 91/2009](https://www.normasbrasil.com.br/norma/resolucao-91-2009_109448.html) só dispensa o papel com sistema que cumpra o nível NGS2, com assinatura digital ICP-Brasil. Segundo o doc do MVP, o prontuário eletrônico é guardado para sempre e o de papel por pelo menos 10 anos.
- No MVP não há assinatura ICP-Brasil: a clínica imprime e assina a evolução clínica.
- Pedidos de exclusão do titular respeitam o prazo legal de guarda do prontuário.

## Direitos do titular

- O titular pode obter a exportação dos seus dados.
- O titular pode pedir a exclusão, respeitada a guarda obrigatória do prontuário.
- Pedidos e atendimentos desses direitos são registrados na auditoria.
- O fluxo detalhado será definido numa spec própria.

## Segurança da informação

- Comunicação somente por HTTPS.
- Cópias de segurança diárias, com restauração testada.
- Segredos (chaves, senhas de banco) fora do código e do repositório.
- Dependências atualizadas e verificadas quanto a vulnerabilidades conhecidas.
- Login, permissões e dados de pacientes passam por **revisão de segurança de um desenvolvedor** antes do uso real ([Roadmap](../Roadmap.md#itens-do-mvp)).

## Pendências

- [ ] Termo de tratamento de dados entre o Dental Hub e a clínica piloto (previsto no doc do MVP).
- [ ] Base legal de cada tratamento e consentimento de contato (para a fase de WhatsApp).
- [ ] Prazo de expiração de sessão e política de senhas (spec de Acesso).
- [ ] Prazos de guarda de dados não clínicos.
- [ ] Encarregado de dados (DPO) e canal para o titular.
- [ ] Validação jurídica deste documento.
