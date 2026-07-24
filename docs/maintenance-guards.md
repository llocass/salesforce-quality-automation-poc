# Maintenance Guards

## API Version Upgrade Guard

Execução manual. Consulta a versão de API suportada pela org autenticada, atualiza apenas metadata elegível, compara o Analyzer antes/depois e valida o deploy. Quando o resultado é seguro, cria uma branch isolada e um PR para revisão.

## Basic Code Cleanup Guard

Execução manual com três níveis:

- `safe`: trailing whitespace e final newline;
- `format`: `safe` mais Prettier;
- `format_lintfix`: `format` mais ESLint e SLDS Linter autofix.

O workflow mede Analyzer, Prettier e ESLint antes/depois, rejeita novos High/Critical, valida o deploy e pode comparar contratos LWC. As correções aprovadas seguem para uma branch e um draft PR.

## Maintenance PR Trust Gate

Corre nos PRs gerados pelos guards. Confirma a origem da branch, os resultados, a validação Salesforce e a ausência de regressão antes de emitir `Verify maintenance trust`.

- `SAFE_TO_REVIEW`: automação e validações passaram; o PR está pronto para revisão humana.
- `BLOCKED`: existe regressão, validação em falta ou falha de deploy; não fazer merge.

O ruleset da branch principal deve exigir `Verify maintenance trust`. Quando o GitHub exigir aprovação inicial para workflows de bots, um maintainer deve usar `Approve and run` no primeiro run.
