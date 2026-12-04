# Controlog

Sistema web de gestão logística: cadastro de pedidos, planejamento e aprovação de
rotas, acompanhamento de entregas em mapa e comprovação de entrega pelo motorista.

Trabalho de Conclusão de Curso em Engenharia de Software — Centro Universitário
Católica de Santa Catarina, Joinville.

| | |
|---|---|
| Produção | <https://controlog.app> |
| Versão no ar | **1.12.3** |
| Código | <https://github.com/davigpe/controlog> |
| Infraestrutura | AWS — EC2 (`t3.micro`), RDS PostgreSQL, SES, Route 53 via Cloudflare |
| Deploy | GitHub Actions → AWS SSM, automático no `main` |

## Por onde começar

| Página | O que responde |
|---|---|
| **[Arquitetura](Arquitetura)** | Como o sistema é dividido, o que roda onde, e o caminho de uma requisição do navegador ao banco |
| **[Decisões de projeto](Decisoes-de-projeto)** | Por que cada escolha relevante foi feita, e o que foi considerado no lugar |
| **[Documentação técnica](Documentacao-tecnica)** | Índice dos documentos que vivem junto do código, em `docs/` |

Os **diagramas C4** ficam em
[`docs/ARQUITETURA.md`](https://github.com/davigpe/controlog/blob/main/docs/ARQUITETURA.md),
onde o GitHub os renderiza a partir do Mermaid.

Para instalar e rodar localmente, o caminho é o
[README do repositório](https://github.com/davigpe/controlog#readme) — ele fica ao
lado do código e é o que não pode ficar desatualizado.

## Perfis de acesso

O sistema tem três perfis, e a separação entre eles é regra de negócio, não só de
tela:

- **Gestor** — acesso total. Exclusivo dele: reativar rota concluída ou cancelada, e
  criar acesso de motorista.
- **Operador** — toda a operação do dia a dia: pedidos, rotas, entregas, clientes,
  frota.
- **Motorista** — vê somente as próprias rotas, registra o andamento das entregas e
  anexa o comprovante.

## Estado dos requisitos do portfólio

Conforme as
[diretrizes do portfólio](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-webapp.md).

| Requisito | Estado |
|---|---|
| Aplicação web funcional em produção | ✅ no ar em <https://controlog.app> |
| Repositório público com histórico de commits | ✅ Git Flow, Conventional Commits, versões em tags |
| CI/CD automatizado | ✅ GitHub Actions, deploy por SSM com autenticação OIDC |
| Testes automatizados com cobertura mínima (75% back / 25% front) | ✅ **88,77%** e **79,89%** de *statements*, medidos na 1.10.0 |
| Acessibilidade WCAG 2.1 AA | ✅ auditada — ver [AUDITORIA_ACESSIBILIDADE.md](https://github.com/davigpe/controlog/blob/main/docs/AUDITORIA_ACESSIBILIDADE.md) |
| Documentação em Wiki | ✅ esta wiki |
| Diagrama de arquitetura C4 ou equivalente | ✅ níveis 1 a 3 em [ARQUITETURA.md](https://github.com/davigpe/controlog/blob/main/docs/ARQUITETURA.md) |
| Documentação de requisitos e casos de uso | ✅ [REQUISITOS.md](https://github.com/davigpe/controlog/blob/main/docs/REQUISITOS.md) |
| Análise estática de código e segurança | ✅ ESLint nas duas pontas, CodeQL como SAST, auditoria de dependências — [SEGURANCA.md](https://github.com/davigpe/controlog/blob/main/docs/SEGURANCA.md) |
| Monitoramento ou observabilidade | ⚙️ definido em CloudFormation, pendente de subir a stack — [OBSERVABILIDADE.md](https://github.com/davigpe/controlog/blob/main/docs/OBSERVABILIDADE.md) |

Para reproduzir a medição de cobertura, `npm run test:coverage` em
`controlog-backend/` e em `controlog-frontend/`.
