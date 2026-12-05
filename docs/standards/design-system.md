# Design system

**Status:** Em revisão · **Última atualização:** 05/12/2026 · **Identidade visual:** pendente

Padrões de interface do Dental Hub. A regra que decide qualquer dúvida:

> **Uma recepcionista nova consegue marcar uma consulta sozinha no primeiro dia, sem treino.**

Toda spec de tela é conferida contra este documento. Componentes vêm de um conjunto único e consistente (shadcn/ui, [ADR-003](../ADR.md#adr-003--stack-typescript-nextjs-nodejs-e-postgresql)); um componente novo só entra se nenhum existente servir.

---

## Princípios

| Princípio | Como se aplica |
|---|---|
| Poucos cliques | Marcar consulta em até 3 cliques; ações mais usadas sempre visíveis, nunca escondidas em menus |
| Uma tela, um trabalho | Cada tela responde a uma pergunta (quem vem hoje, o que falta neste dente, quanto entrou) |
| Busca em todo lugar | Ctrl+K encontra paciente, tela ou ação; a busca de pacientes responde enquanto se digita |
| Estados com cor **e** nome | Nunca só a cor: cada estado tem nome e ícone, para daltônicos e para impressão |
| Linguagem da clínica | Botões dizem a ação ("Marcar consulta", "Registrar pagamento"); mensagens de erro dizem o que fazer |
| Desfazer em vez de perguntar | Ações reversíveis mostram "Desfazer" por alguns segundos, em vez de janela de confirmação |
| Feedback imediato | Toda ação mostra o resultado (sucesso, erro, carregando) em menos de 1 segundo |
| Sem enfeites | Sem excesso de cards, gradientes ou elementos decorativos sem função |

## Identidade visual

- Base clara e limpa, com **uma** cor principal da marca e modo escuro.
- Cantos arredondados, ícones [Lucide](https://lucide.dev).
- Nome comercial, cor principal e logotipo: **pendentes** (ver [Pendências](#pendências)).

## Paleta de cores

Os valores das cores serão definidos com a identidade visual. Até lá, valem os **papéis**: o código usa sempre o papel (token), nunca um valor de cor direto.

| Papel | Uso |
|---|---|
| Primária | Ação principal da tela, links, foco |
| Neutras | Fundo, superfícies, bordas, texto principal e secundário |
| Sucesso | Confirmações, valores recebidos |
| Atenção | Avisos que pedem ação (ex.: cadastro incompleto) |
| Erro | Erros e ações destrutivas |
| Estados do agendamento | Uma cor por estado, sempre acompanhada de nome e ícone |

Todos os pares de texto e fundo atendem contraste WCAG 2.1 AA, nos modos claro e escuro.

## Tipografia

- Fonte: Inter.
- Texto a partir de 14 px; nada de texto informativo menor.
- Hierarquia por tamanho e peso, não por cor.
- Números em tabelas e valores com algarismos de largura fixa, para alinhar colunas.

## Espaçamentos

- Escala única de espaçamento do Tailwind CSS (múltiplos de 4 px); nada de valores avulsos.
- Densidade pensada para o PC da recepção: informação suficiente numa tela, sem apertar.
- Áreas de toque de pelo menos 44 × 44 px no tablet e no celular.

## Componentes

- Usar os componentes do shadcn/ui, adaptados aos tokens do projeto.
- Cada componente tem estados: padrão, foco, passar o mouse, desativado, carregando e erro, quando aplicável.
- Um botão de ação principal por tela ou por bloco.
- Componentes criados para o projeto são documentados aqui quando entram.

## Formulários

- Só o obrigatório aparece primeiro; o resto fica em "Mais detalhes".
- Valores padrão inteligentes (ex.: duração vinda do procedimento, data e dentista vindos do horário clicado).
- Rótulo sempre visível (não só placeholder); campos obrigatórios identificados.
- Validação ao sair do campo e ao enviar, com mensagem junto do campo dizendo como corrigir.
- Enter envia; Esc cancela; a ordem do Tab segue a ordem visual.
- Máscaras para CPF, telefone e datas, sem impedir colar.

## Tabelas e listas

- Busca e filtros no topo; a busca responde enquanto se digita.
- Colunas mais importantes à esquerda; ações da linha sempre no mesmo lugar.
- Estados com nome e ícone, não só cor.
- Paginação ou carregamento progressivo para listas longas.
- No celular, a tabela vira lista de itens com as informações essenciais.

## Modais e painéis

- Usar modal só quando a tarefa é curta e precisa de foco (ex.: nova consulta a partir da agenda).
- Confirmação em modal **só** para o que não se desfaz; o que é reversível usa "Desfazer".
- Esc fecha; o foco vai para o modal ao abrir e volta ao ponto de origem ao fechar.
- Nada de modal sobre modal.

## Navegação

- Menu lateral com as telas principais ([visao.md](../visao.md#telas-principais)); cada perfil vê só o que pode usar.
- Ctrl+K abre a busca global (paciente, tela ou ação).
- A tela e o filtro atuais ficam na URL, para voltar e compartilhar.
- Atalhos de teclado para as ações mais frequentes, visíveis nas dicas dos botões.

## Estados de carregamento

- Resposta visual em menos de 1 segundo após qualquer ação.
- Esqueletos (skeleton) com o formato do conteúdo em vez de telas em branco.
- Botão em ação mostra que está trabalhando e não aceita segundo clique.
- Perda de conexão é avisada; a ação não fica pela metade e o usuário vê que não foi concluída.

## Estados vazios

- Dizem o que é a tela e oferecem a próxima ação (ex.: "Nenhuma consulta hoje. Marcar consulta").
- Busca sem resultado sugere o que fazer (ex.: "Cadastrar paciente").
- Sem ilustrações decorativas grandes.

## Feedback visual

- Sucesso: aviso breve e discreto, com "Desfazer" quando a ação for reversível.
- Erro: mensagem em linguagem simples que diz o que aconteceu e o que fazer; nunca código técnico.
- Conflitos de regra (ex.: horário ocupado) explicam o motivo e sugerem uma alternativa.
- Mudanças feitas por outros usuários aparecem sem recarregar a página quando a spec exigir.

## Responsividade

- Pensado primeiro para o PC da recepção.
- Agenda e ficha do paciente também funcionam no tablet do consultório e no celular do dono.
- Interações que dependem de arrastar sempre têm alternativa por formulário (teclado e toque).

## Acessibilidade

- Contraste WCAG 2.1 AA.
- Tudo funciona pelo teclado, com foco sempre visível.
- Texto a partir de 14 px; o layout aguenta zoom de 200%.
- Estados nunca só por cor: nome e ícone também.
- Elementos interativos com nome acessível (leitores de tela).

## Validação com usuários

As telas principais (Início do dia, Agenda, Ficha do paciente, Odontograma) devem ser prototipadas e testadas com 2 ou 3 pessoas da clínica piloto **antes** de programadas.

## Pendências

- [ ] Nome comercial do produto.
- [ ] Cor principal e paleta completa (valores dos tokens), nos modos claro e escuro.
- [ ] Logotipo.
- [ ] Cores e ícones de cada estado do agendamento.
- [ ] Protótipo das telas principais.
