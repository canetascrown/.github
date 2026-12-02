# Como contribuir

Regras do time de TI da Canetas CROWN para trabalhar nos repositórios da org.

## 1. Fluxo básico

1. Crie uma branch a partir da `main` para cada tarefa.
2. Faça commits pequenos e com mensagem clara.
3. Abra um Pull Request para a `main`.
4. Espere o CI passar e a revisão de alguém do time.
5. Faça o merge com **Squash and merge**. A branch é apagada automaticamente.

Ninguém faz push direto na `main`. Isso é bloqueado pelo ruleset da organização.

## 2. Nome das branches

Use `tipo/descricao-curta`, tudo minúsculo e com hífen:

| Tipo | Quando usar | Exemplo |
| --- | --- | --- |
| `feat/` | Funcionalidade nova | `feat/sync-contatos-hubspot` |
| `fix/` | Correção de bug | `fix/erro-data-pedido` |
| `chore/` | Manutenção, config, dependência | `chore/atualiza-gradle` |
| `docs/` | Só documentação | `docs/readme-deploy` |
| `hotfix/` | Correção urgente em produção | `hotfix/timeout-api-banco` |

## 3. Mensagens de commit

Formato: `tipo: o que mudou`, no presente e em português.

```
feat: envia pedidos faturados para o HubSpot
fix: corrige arredondamento no valor do título
chore: atualiza dependências do add-on financeiro
```

## 4. Pull Requests

- PR pequeno é revisado rápido. Se passou de ~400 linhas, considere quebrar.
- Preencha o template: o que mudou, por quê e como testou.
- Linke a issue relacionada com `Closes #123`.
- Não aprove o próprio PR (quando houver mais alguém no time do repo).

## 5. Versões e releases

- Toda versão que vai para produção ganha uma tag `vMAJOR.MINOR.PATCH` (ex.: `v1.4.0`).
- Em add-ons do Sankhya, a tag tem o mesmo número da versão do `.exts` publicado.
- Crie a release em **Releases → Draft a new release** e use *Generate release notes*.
- Tags `v*` não podem ser apagadas nem movidas depois de criadas.

## 6. Segredos e arquivos proibidos

- Nunca commite senhas, tokens ou chaves. Use **Settings → Secrets and variables → Actions**.
- `.env`, chaves e backups de banco são bloqueados no push.
- Use `.env.example` (sem valores reais) para documentar as variáveis necessárias.

## 7. GitHub Actions

- Actions são fixadas por SHA completo, não por tag (ex.: `actions/checkout@<sha> # v4`).
- Todo workflow declara `permissions:` com o mínimo necessário.
- O Dependabot atualiza os SHAs automaticamente.

Dúvidas? Fale com o time `@canetascrown/ti-admins`.
