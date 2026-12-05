# Lições aprendidas

**Última atualização:** 05/12/2026

Aprendizados do desenvolvimento do Dental Hub que evitam repetir erros. Registre aqui o que custou tempo ou causou defeito e que uma pessoa (ou o Claude) poderia repetir numa próxima funcionalidade.

## O que entra e o que não entra

| Entra | Não entra |
|---|---|
| Problema real encontrado, com causa identificada | Informação trivial ou óbvia |
| Erro que pode se repetir em outro módulo | Decisões de arquitetura (vão para o [ADR](ADR.md)) |
| Prática que funcionou e deve virar padrão | Regras já escritas nos padrões (atualize o padrão e cite a lição) |
| Armadilha de uma ferramenta ou biblioteca usada no projeto | Dados de pacientes, credenciais ou trechos de log com dados sensíveis |

Quando uma lição virar regra, atualize o documento de padrões correspondente e deixe aqui só o link.

## Formato

Copie o bloco abaixo, com o próximo número, no topo da seção [Registro](#registro) (mais recente primeiro).

```markdown
### LA-NNN · Título curto

- **Data:** DD/MM/AAAA
- **Contexto:** spec, módulo ou tarefa em que aconteceu.
- **Problema:** o que deu errado ou custou tempo.
- **Causa:** por que aconteceu.
- **Solução aplicada:** o que foi feito.
- **Evitar:** o erro que não deve se repetir.
- **Recomendação:** o que fazer nas próximas implementações.
- **Referências:** pull request, ADR, spec ou padrão atualizado.
```

## Registro

Nenhuma lição registrada ainda. O desenvolvimento do código não começou.
