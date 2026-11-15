# Documentação técnica

Os documentos longos vivem em
[`docs/`](https://github.com/davigpe/controlog/tree/main/docs), versionados junto
do código — assim uma mudança de comportamento e a atualização do documento que a
descreve entram no mesmo *commit*, no mesmo *pull request*. Esta página é o
índice deles.

## Arquitetura e requisitos

### [ARQUITETURA.md](https://github.com/davigpe/controlog/blob/main/docs/ARQUITETURA.md)
Os diagramas **C4** nos níveis de contexto, contêineres e componentes, mais o
caminho de uma requisição e o fluxo de deploy — todos em Mermaid, renderizados
pelo GitHub. Inclui as decisões visíveis em cada nível e as limitações
conhecidas, como o *snapshot* do banco não cobrir os comprovantes.

### [REQUISITOS.md](https://github.com/davigpe/controlog/blob/main/docs/REQUISITOS.md)
Requisitos funcionais, não funcionais, as treze regras de negócio e dez casos de
uso com fluxos alternativos. Consolida no repositório os RF do RFC, que eram
referenciados por código no plano de testes mas não estavam definidos aqui, e
explica por que a RN06 e a RN07 foram revisadas.

## Operação e deploy

### [DEPLOY_AWS.md](https://github.com/davigpe/controlog/blob/main/docs/DEPLOY_AWS.md)
**Este é o deploy em vigor.** Arquitetura na AWS, provisionamento de EC2 e RDS,
Docker Compose, TLS com Caddy, variáveis de ambiente de produção, e o
procedimento manual de contingência para quando o deploy automático não for
possível.

O caminho normal é automático: *push* em `main` dispara o GitHub Actions, que
roda os testes e aciona a instância por AWS Systems Manager. O procedimento
manual descrito no documento existe como contingência, não como rotina.

### [DEPLOY.md](https://github.com/davigpe/controlog/blob/main/docs/DEPLOY.md)
**Histórico.** A arquitetura anterior, em Vercel + Neon, que esteve no ar até a
migração para a AWS. Preservado para registro da evolução do projeto; o texto
ainda se refere à Vercel como ambiente corrente e precisa de revisão.

### [OBSERVABILIDADE.md](https://github.com/davigpe/controlog/blob/main/docs/OBSERVABILIDADE.md)
Os nove alarmes do CloudWatch e o limite escolhido para cada um, o painel, o log
da aplicação no Logs Insights com consultas prontas, e a verificação externa de
`/health`. Explica por que o monitoramento é CloudWatch e não Prometheus com
Grafana, e por que memória e disco vêm de um script no cron em vez do agente.

## Qualidade

### [SEGURANCA.md](https://github.com/davigpe/controlog/blob/main/docs/SEGURANCA.md)
As quatro camadas de análise estática — ESLint nas duas pontas, CodeQL como SAST,
auditoria de dependências — e, principalmente, **o que foi conscientemente
aceito**: cada advisory que sobrou, com o motivo e a exposição real medida. Inclui
a análise do advisory do zod, que levou a um teto de 500 itens nas listas de
pedidos.

### [PLANO_DE_TESTES.md](https://github.com/davigpe/controlog/blob/main/docs/PLANO_DE_TESTES.md)
Casos de teste por funcionalidade, estratégia de testes das duas camadas, e como
a autenticação e os perfis de acesso são implementados e verificados. Responde ao
parecer do professor sobre o RFC do projeto.

### [AUDITORIA_ACESSIBILIDADE.md](https://github.com/davigpe/controlog/blob/main/docs/AUDITORIA_ACESSIBILIDADE.md)
Auditoria WCAG 2.1 nível AA referente à RNF06: metodologia, o que foi verificado,
o que foi encontrado, o que foi corrigido, e como a conformidade segue sendo
verificada.

## Dados

### [DADOS_DE_DEMONSTRACAO.md](https://github.com/davigpe/controlog/blob/main/docs/DADOS_DE_DEMONSTRACAO.md)
Como a carteira de 200 clientes de exemplo foi montada com endereços reais de
Joinville, por que endereços reais em vez de sorteados, e como refazer a
extração. Inclui as armadilhas encontradas — entre elas por que uma consulta
única à Overpass API devolve uma base enviesada, e por que erro de limite de
requisição não deve ser lido como ausência de dado.

## Planejamento

### [ROADMAP.md](https://github.com/davigpe/controlog/blob/main/docs/ROADMAP.md)
Funcionalidades e melhorias previstas para as próximas iterações.

## Fora de `docs/`

| Onde | O que |
|---|---|
| [README.md](https://github.com/davigpe/controlog#readme) | Instalação local, scripts, estrutura do repositório, fluxo de colaboração |
| [`infra/`](https://github.com/davigpe/controlog/tree/main/infra) | CloudFormation — `cicd.yml` (OIDC, role de deploy, perfil da instância), `email.yml` (identidade SES, DKIM, MAIL FROM) e `observabilidade.yml` (alarmes, painel, log, *health check*) |
| [`.github/workflows/`](https://github.com/davigpe/controlog/tree/main/.github/workflows) | `ci.yml` (lint, testes, auditoria de dependências, deploy) e `codeql.yml` (SAST) |
| [`controlog-backend/prisma/`](https://github.com/davigpe/controlog/tree/main/controlog-backend/prisma) | Esquema, migrações versionadas e *seed* |
