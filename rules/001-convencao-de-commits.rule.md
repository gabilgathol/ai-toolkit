# Convenção de Commits

> Referência: [Conventional Commits Pattern](https://medium.com/linkapi-solutions/conventional-commits-pattern-3778d1a1e657)

---

## Formato

```
<tipo>: <mensagem>
```

**Exemplo:**

```
test: add test for create product automation
```

---

## Tipos

| Tipo | Quando usar | Exemplo |
|---|---|---|
| `test` | Criação, alteração ou exclusão de testes automatizados | `test: add unit tests for transaction service` |
| `feat` | Desenvolvimento de uma nova feature (serviço, funcionalidade, endpoint) | `feat: add actuator healthcheck endpoint` |
| `refactor` | Refatoração de código sem impacto em regras de negócio | `refactor: move uniqueness validations to user service` |
| `style` | Mudanças de formatação e estilo que não alteram comportamento (indentação, espaços, comentários) | `style: remove trailing whitespace from entity classes` |
| `fix` | Correção de erros que geram bugs no sistema | `fix: prevent deadlock by ordering pessimistic locks` |
| `chore` | Mudanças no projeto que não afetam o sistema nem testes (configs de lint, .gitignore, etc.) | `chore: add .env to .gitignore` |
| `docs` | Mudanças na documentação (README, Swagger, comentários de API) | `docs: add environment variables reference to readme` |
| `build` | Mudanças no processo de build ou dependências externas (Dockerfile, pom.xml, Compose) | `build: add multi-stage dockerfile` |
| `perf` | Alterações que melhoram a performance do sistema | `perf: configure database connection pool settings` |
| `ci` | Mudanças em arquivos de configuração de CI/CD (GitHub Actions, Travis, etc.) | `ci: add workflow to run tests on pull request` |
| `revert` | Reversão de um commit anterior | `revert: revert "feat: add wallet endpoint"` |
| `raw` | Ajustes em dados brutos de configuração ou parâmetros | `raw: update default timeout values` |
| `cleanup` | Limpeza de código, como a remoção de trechos comentados | `cleanup: delete commented validation code` |
| `remove` | Exclusão definitiva de arquivos ou funcionalidades obsoletas | `remove: drop legacy export endpoint` |

## Como escrever a mensagem

- Escolha o tipo pela natureza da mudança, independentemente do arquivo alterado.
- Use um espaço após os dois-pontos.
- Escreva em inglês, em letras minúsculas, com o verbo no imperativo.
- Descreva a mudança em até 72 caracteres e omita o ponto final.

| Evite | Prefira | Motivo |
|---|---|---|
| `feature: add search` | `feat: add search` | O tipo correto é `feat`. |
| `fix:prevent login failure` | `fix: prevent login failure` | Falta o espaço após os dois-pontos. |

## Antes de fazer o commit

1. Revise as alterações e respeite o `.gitignore`. Se a tarefa tiver uma especificação e um plano de implementação, inclua ambos no commit.
2. Confira o conteúdo dos arquivos e a mensagem. Não inclua tokens, URLs ou caminhos de pastas no commit.
3. Execute os testes, as verificações de lint e os builds necessários. Corrija eventuais falhas antes de solicitar aprovação.
4. Apresente as alterações para revisão. Só faça o commit após a aprovação explícita do responsável ou de quem solicitou a tarefa.
