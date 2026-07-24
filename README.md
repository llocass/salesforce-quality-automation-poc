# Salesforce DevOps Quality Automation

Pacote portátil para projetos Salesforce com quatro fluxos independentes:

- análise contínua com Salesforce Code Analyzer;
- insights opcionais via Gemini, alertas Cliq e persistência de métricas no Salesforce;
- correção manual e validada de versões de API;
- limpeza automatizada de formatação, lint e findings com PR de revisão e trust gate.

## Conteúdo

- `repo-template/`: ficheiros para integrar na raiz do repositório alvo.
- `docs/runbook.html`: runbook visual da integração principal.
- `docs/maintenance-guards.md`: operação dos workflows de manutenção.

## Instalação

1. Integrar `repo-template/` no repositório Salesforce, preservando configurações existentes.
2. Se não existir `sfdx-project.json`, adaptar `sfdx-project.example.json` e remover o sufixo `.example`.
3. Fazer deploy da metadata `GitHub_Workflow_*` e atribuir o permission set `GitHub Workflow Metrics Integration`.
4. Configurar apenas os secrets necessários.
5. Executar os workflows manualmente e configurar os status checks obrigatórios no ruleset da branch principal.

## Secrets

| Secret | Utilização | Obrigatório |
| --- | --- | --- |
| `SF_AUTH_URL` | Versão da API e validação de deploy dos maintenance guards | Sim para validação Salesforce |
| `SF_VISUAL_AUTH_URL` | Validação visual opcional de contratos LWC | Não; o cleanup manual pode usar `SF_AUTH_URL` |
| `SF_AUTH_URL_METRICS` | Persistência de runs e findings na dashboard Salesforce | Não |
| `GEMINI_API_KEY` | Insights Gemini | Não; existe fallback local determinístico |
| `CLIQ_BOT_WEBHOOK_URL` | Alertas Cliq | Não |
| `TOOLS_REPOSITORY_TOKEN` | Scripts num repositório central via `workflow_call` | Não no modo local |

Nunca guardar auth URLs, API keys, tokens ou webhooks no Git.

## Quality gates

- O Analyzer bloqueia apenas Criticals nos ficheiros alterados pelo PR ou push.
- O API Version Guard cria uma alteração isolada, compara Analyzer antes/depois e valida o deploy.
- O Cleanup Guard corrige, volta a analisar, valida o deploy e abre um draft PR quando o trust gate permite.
- `maintenance-pr-trust-gate.yml` revalida o PR gerado antes da decisão humana de merge.

O GitHub só impede o merge quando os checks forem obrigatórios no ruleset da branch.

## Validação local

```powershell
npm test
```

Os workflows não fazem merge automático. As branches e os PRs de correção ficam disponíveis para revisão.
