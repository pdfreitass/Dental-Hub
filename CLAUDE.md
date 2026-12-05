# Dental Hub: instruções para o Claude

- Leia [`docs/constitution.md`](docs/constitution.md) antes de qualquer trabalho. Ela está acima de qualquer outra prática do projeto.
- Siga SDD: não implemente nada sem `specs/NNN-nome/spec.md` aprovada. Dúvidas de requisito viram `[PRECISA ESCLARECER]` na spec; não invente requisitos, dados ou integrações.
- Escreva specs, nomes do domínio e mensagens da interface em português do Brasil.
- Respeite as camadas: domínio sem dependências externas, um caso de uso por ação, regras de negócio fora das telas e das rotas.
- Cada critério de aceitação vira pelo menos um teste. Nunca use dados reais de pacientes em testes, seeds ou demonstrações.
- Verifique permissões no back-end e nunca registre CPF, telefone, conteúdo clínico, senhas ou tokens em logs.
- Antes de mudar a arquitetura ou acrescentar uma dependência, explique o problema e proponha a solução.
