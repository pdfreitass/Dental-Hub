# Referências visuais · Pacientes no sistema atual

**Status:** referência, não normativo · **Última atualização:** 05/12/2026 · **Módulo:** [Pacientes](../README.md)

Capturas da área de pacientes do sistema que a clínica usa hoje. A clínica indicou essas telas como referência de como será a aba de pacientes do Dental Hub. Elas servem de base para a spec de Pacientes, que ainda não existe: o que entra ou não no produto continua sendo decidido na spec.

## Proteção de dados

As capturas originais tinham dados pessoais e de saúde reais. Antes de entrarem no repositório, **todos os valores foram cobertos por faixas cinza**: nomes, códigos de paciente, CPF, telefones, datas de nascimento e idade, sexo e gênero, endereço, cidade, convênio, números e datas de prontuário, nomes e fotos de profissionais, o logotipo da clínica e todo o texto clínico do histórico. A barra de tarefas do computador foi cortada. Ficaram só rótulos, abas, botões e a estrutura das telas. As originais não foram versionadas.

## Imagens

| Arquivo | O que mostra |
|---|---|
| [lista-de-pacientes.png](lista-de-pacientes.png) | Busca e lista dos últimos pacientes cadastrados |
| [cadastro-dados-basicos.png](cadastro-dados-basicos.png) | Ficha do paciente, aba Cadastro › Dados básicos (identificação e documentação) |
| [cadastro-endereco-e-familia.png](cadastro-endereco-e-familia.png) | Continuação dos Dados básicos: endereço e dados familiares |
| [cadastro-convenios.png](cadastro-convenios.png) | Aba Cadastro › Convênios |
| [historicos-prontuario.png](historicos-prontuario.png) | Aba Históricos › Prontuário padrão, com a lista de atendimentos |

![Lista de pacientes](lista-de-pacientes.png)

![Cadastro, dados básicos](cadastro-dados-basicos.png)

![Cadastro, endereço e dados familiares](cadastro-endereco-e-familia.png)

![Cadastro, convênios](cadastro-convenios.png)

![Históricos, prontuário padrão](historicos-prontuario.png)

## O que a referência mostra

### Busca de pacientes

- Botão de destaque **Cadastrar novo paciente** e atalhos para **Aniversariantes** e **Imprimir etiquetas**.
- Filtros lado a lado, cada um com o próprio botão de busca: código, CPF, nome, data de nascimento e celular, com máscara nos campos.
- Tabela de resultados ordenável com código, nome completo, data de nascimento (com idade), sexo, celular, CPF e cidade, e escolha de quantos registros mostrar.

### Ficha do paciente

- **Coluna fixa à esquerda** com nome, código, foto, ações de foto e um resumo (idade, CPF, celular, e-mail, cidade). Ela continua visível em todas as abas.
- **Abas principais:** Cadastro, Históricos, Mídias, Registro financeiro e Gestão de cuidados.
- **Cadastro** tem sub-abas: Dados básicos, Convênios, Outras informações e Configurações.
- **Dados básicos** em seções recolhíveis:
  - Identificação: nome de registro, nome social, sexo biológico, gênero e data de nascimento;
  - Documentação: CPF (com opção "Não tem CPF?"), RG, emissor, estado civil, estrangeiro, passaporte e certidão de nascimento;
  - Endereço: CEP, logradouro, número, complemento, bairro, cidade e UF, código IBGE e naturalidade;
  - Dados familiares: mãe, pai, profissões, responsável, CPF do responsável, tipo de vínculo, nascimento do responsável e contato de emergência.
- Campos obrigatórios marcados com asterisco vermelho; botões **Salvar e sair** e **Salvar dados** no fim do formulário.
- **Convênios:** convênio, plano, número e validade da carteirinha, "Adicionar convênio" e Cartão Nacional de Saúde.
- **Históricos** tem sub-abas: Prontuário padrão, Exames, Personalizados, Perícias e Termos e documentos. Cada atendimento aparece como um cartão com data, número do prontuário, profissional (com foto e especialidade), procedimento e o começo do texto ("Enunciado").

## Pontos de atenção para o Dental Hub

- O MVP atende **só particular** ([visao.md](../../../visao.md)): convênio, plano, carteirinha e CNS não se aplicam por ora.
- O escopo do MVP para Pacientes ([README do módulo](../README.md#escopo-aprovado-no-mvp)) inclui itens que a referência não mostra, como anamnese, etiquetas e linha do tempo com consultas, tratamentos e pagamentos. A referência também tem itens fora desse escopo, como Perícias e Gestão de cuidados. A spec decide.
- A busca do MVP é por nome, CPF ou telefone. A referência usa cinco filtros separados; vale avaliar uma busca única que aceite os três.
- O resumo à esquerda mostra CPF e celular em todas as abas. O que cada perfil vê segue o [modelo-de-permissoes.md](../../../security/modelo-de-permissoes.md) e o princípio de usar só o necessário de [seguranca-e-lgpd.md](../../../security/seguranca-e-lgpd.md).
- O histórico clínico é dado de saúde: no Dental Hub ele pertence ao prontuário, que nunca apaga nem altera registros.
- Odontograma, plano de tratamento e orçamento, centrais numa clínica odontológica, não aparecem nesta referência, que vem de uma clínica médica.
