# Arquitetura

## Visão geral

Monorepo com duas aplicações e um banco relacional. O frontend é uma SPA servida
como arquivos estáticos; o backend é uma API REST; os dois ficam atrás do mesmo
domínio, de modo que não existe requisição entre origens diferentes.

```
                        internet
                            │
                            ▼
                    ┌───────────────┐
                    │     Caddy     │  TLS (Let's Encrypt), HSTS,
                    │   :80 :443    │  redireciono www → apex
                    └───────┬───────┘
                            │ :80
                    ┌───────▼───────┐
                    │     nginx     │  serve a SPA, gzip, cache,
                    │   (web)       │  encaminha /api → api
                    └───┬───────┬───┘
                 /      │       │  /api
         arquivos ◄─────┘       └─────► ┌─────────────┐
         estáticos                      │   Express   │
                                        │    (api)    │
                                        └──┬───────┬──┘
                                           │       │
                              ┌────────────▼┐    ┌─▼──────────────┐
                              │ RDS         │    │ volume Docker  │
                              │ PostgreSQL  │    │ comprovantes   │
                              └─────────────┘    └────────────────┘
```

Caddy, nginx e Express rodam como contêineres na **mesma instância EC2**
(`t3.micro`), orquestrados por Docker Compose. O banco é um RDS PostgreSQL
separado, na mesma VPC.

> **Os diagramas C4 ficam no repositório**, em
> [`docs/ARQUITETURA.md`](https://github.com/davigpe/controlog/blob/main/docs/ARQUITETURA.md):
> contexto, contêineres, componentes da API, o caminho de uma requisição e o
> fluxo de deploy, em Mermaid, que o GitHub renderiza. Ficam lá e não aqui porque
> um diagrama desatualizado é pior do que nenhum, e no repositório ele muda no
> mesmo *commit* que muda o código. Esta página descreve a mesma topologia em
> texto.

## Camadas do backend

```
routes → controllers → services → Prisma → PostgreSQL
                ▲
          validators (Zod)
```

| Camada | Responsabilidade |
|---|---|
| `routes` | Declara o caminho, encaixa middlewares de autenticação, perfil e validação |
| `validators` | Esquemas Zod; rejeita a requisição malformada antes de chegar à regra |
| `controllers` | Traduz HTTP em chamada de serviço e serviço em resposta HTTP. Sem regra de negócio |
| `services` | Toda a regra de negócio. Fábricas que recebem o `prisma` por injeção |
| `middlewares` | Autenticação JWT, autorização por perfil, upload, tratamento de erro |

Os serviços recebem o cliente Prisma por injeção de dependência. É isso que
permite testá-los com um dublê, sem banco nenhum rodando — e é a razão pela qual
a suíte do backend roda em segundos no CI.

## Stack

### Backend
Node 22 · Express 4 · Prisma 6 · PostgreSQL 16 · Zod 3 · JWT (`jsonwebtoken`) ·
bcryptjs · Helmet · `express-rate-limit` · Multer · AWS SDK v3 (SES) · Jest +
Supertest

### Frontend
React 19 · TypeScript · Vite · React Router 7 · TanStack Query 5 ·
React Hook Form + Zod 4 · Tailwind CSS · Radix UI · Leaflet (mapas) ·
Recharts (gráficos) · Axios · Zustand (sessão) · Vitest + Testing Library

### Infraestrutura
Docker + Docker Compose · Caddy 2 · nginx · AWS EC2, RDS, SES, IAM, SSM ·
CloudFormation (`infra/`) · GitHub Actions

## Autenticação

JWT com dois tokens: um de acesso, de vida curta, e um de renovação. O token de
acesso vai no cabeçalho `Authorization`; o interceptador do Axios renova
automaticamente ao receber 401 e repete a requisição original uma vez.

A autorização por perfil é verificada **no servidor**, em middleware, por rota.
A navegação do frontend esconde o que o perfil não pode usar, mas isso é
conveniência: esconder um botão não protege uma rota, porque a API aceita
requisição de qualquer cliente.

## Dados

As entidades centrais são **Cliente**, **Pedido**, **Rota**, **Entrega**,
**Motorista**, **Veículo** e **Usuário**, com os comprovantes pendurados na
entrega.

Dois pontos da modelagem que não são óbvios pelo esquema:

- O pedido guarda `clienteId` **e também** o nome e o endereço do cliente. Não é
  redundância por descuido: é um instantâneo, para que o histórico continue
  dizendo para onde a entrega foi feita mesmo que o cliente mude de endereço
  depois. Por isso a chave estrangeira é `ON DELETE SET NULL`.
- A rota pode ter veículo da frota **ou** a marcação de veículo próprio, nunca as
  duas. A exclusividade é garantida em três camadas: validador, serviço e uma
  *check constraint* no banco.

Migrações são versionadas em `controlog-backend/prisma/migrations/` e aplicadas
com `prisma migrate deploy` pelo próprio contêiner da API, antes de ele passar a
escutar a porta.

## Deploy

Push em `main` dispara o GitHub Actions, que roda lint, testes de backend e de
frontend e, se tudo passar, executa o deploy.

O deploy não usa SSH. O *runner* assume uma role da AWS por **OIDC** — sem chave
de acesso guardada no GitHub — e manda o comando para a instância via **AWS
Systems Manager**. A instância constrói as imagens, sobe os contêineres, espera
`api` e `web` ficarem saudáveis e confere `https://controlog.app/health` pela
porta pública antes de declarar sucesso.

Detalhes e o procedimento manual de contingência:
[DEPLOY_AWS.md](https://github.com/davigpe/controlog/blob/main/docs/DEPLOY_AWS.md).
