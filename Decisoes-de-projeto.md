# Decisões de projeto

As escolhas que não se explicam lendo o código, com o motivo e o que foi
considerado no lugar. Várias nasceram de um defeito real em produção — essas
estão marcadas.

## Infraestrutura

### Contêineres em EC2, não plataforma gerenciada

O projeto nasceu na Vercel + Neon e migrou para a AWS. As diretrizes do
portfólio vedam deploy em plataformas gerenciadas do tipo Vercel, Netlify,
Firebase e Render, e cumpri-las significava assumir a infraestrutura. O
histórico da arquitetura anterior está preservado em
[DEPLOY.md](https://github.com/davigpe/controlog/blob/main/docs/DEPLOY.md).

### Caddy na frente do nginx, não certbot nem Load Balancer

O Caddy obtém e renova o certificado Let's Encrypt sozinho, sem *cron*, sem
*hook* de renovação e sem recarregar o nginx. Um Application Load Balancer
resolveria também, mas custa mais do que toda a instância — e o orçamento do
projeto é de 10 dólares por mês.

O nginx continua existindo porque já servia a SPA e já encaminhava `/api`; o
Caddy entrou na frente apenas para o TLS. Na sobreposição do Compose, as portas
do `web` são anuladas com `ports: !override []` — sem isso o Compose
**concatena** as listas de portas dos arquivos, e os dois serviços disputariam a
porta 80.

### Deploy por AWS Systems Manager, não SSH

O *security group* libera a porta 22 só para um IP fixo, e os *runners* do
GitHub têm IP dinâmico. As alternativas por SSH seriam abrir a porta 22 para a
internet ou guardar a chave privada da instância no repositório — as duas piores
do que o problema.

Com o SSM não existe porta de entrada nova: a instância abre a conexão para
fora. A autenticação é por **OIDC**, com a confiança amarrada a
`repo:davigpe/controlog:ref:refs/heads/main` por `StringEquals`, sem curinga —
então nem outro ramo nem outro repositório conseguem assumir a role.

### Imagem Debian slim, não Alpine

O Prisma escolhe o *engine* pela versão do OpenSSL, e na *musl* do Alpine essa
detecção é fonte conhecida de erro **em tempo de execução**: o build passa e a
aplicação quebra ao subir. Os cerca de 40 MB a mais de imagem são o preço de não
ter essa classe de falha.

### CloudWatch, não Prometheus e Grafana

*Decidido, ainda não implementado.* A instância tem **913 MiB** de RAM, e o build
do frontend já foi morto por falta de memória ali dentro — o processo morre com
código 137, sem erro de compilação, o que torna o sintoma difícil de ler. Subir
Prometheus e Grafana na mesma máquina competiria pela mesma memória. O CloudWatch
já está na conta e não consome recurso da instância.

## Regras de negócio

### Comprovante obrigatório, validado no serviço

O motorista não conclui a entrega sem anexar ao menos um comprovante. A regra
vive no **serviço**, não apenas no botão desabilitado: a tela é conveniência, e
uma requisição direta à API contornaria qualquer bloqueio visual.

Depois de concluída, o comprovante não pode mais ser removido — caso contrário
daria para concluir com uma foto e apagá-la em seguida, esvaziando a regra.

### Veículo próprio como marcação, não veículo falso na frota

Cadastrar um veículo chamado "PRÓPRIO" seria mais rápido, mas poluiria a listagem
da frota, a contagem de disponíveis e os relatórios de uso com uma linha que não
é um veículo. Como marcação, a rota existe e é acompanhada sem consumir a frota.

A exclusividade entre veículo da frota e veículo próprio é garantida em três
camadas: validador, serviço e uma *check constraint* no banco.

### RN06 revisada: motorista e veículo passaram a ser opcionais

A regra original exigia motorista e veículo para aprovar a rota. Na prática isso
obrigava a escolher um motorista provisório só para destravar a aprovação, e
trocá-lo depois — **sem registro nenhum de que a escolha fora provisória**. A
regra passou a exigir apenas origem, destino e data/hora, e a rota pode ficar
explicitamente "a definir".

> Essa mudança produziu dois defeitos de tela branca: duas páginas tinham tipo
> TypeScript próprio que continuou declarando `motorista` e `veiculo` como
> obrigatórios, então o compilador não acusou o acesso desprotegido. A correção
> foi varrer todas as declarações de tipo, não corrigir por reclamação.

### A rota não se conclui sozinha

Fechar a rota é ação manual de gestor ou operador, mesmo quando todas as entregas
já terminaram. Uma rota com entregas "não entregue" ainda pode receber segunda
tentativa, e fechá-la automaticamente obrigaria a reabri-la — o que exige
permissão de gestor.

## Dados

### Endereços reais, extraídos uma vez e gravados no seed

Os 200 clientes de demonstração usam endereços reais de Joinville — 10 em cada um
de 20 bairros — obtidos da **Overpass API** do OpenStreetMap. Geocodificar 200
endereços um a um no Nominatim seria uso em massa, que a política do serviço
desaconselha.

A extração foi feita **uma vez** e o resultado está gravado literalmente no
arquivo: o *seed* não depende de rede, de chave nem de serviço externo, e as
coordenadas são as mesmas em qualquer ambiente. O procedimento e as armadilhas
estão em
[DADOS_DE_DEMONSTRACAO.md](https://github.com/davigpe/controlog/blob/main/docs/DADOS_DE_DEMONSTRACAO.md).

### O pedido guarda um instantâneo do cliente

Além de `clienteId`, o pedido guarda o nome e o endereço do cliente. Se o cliente
mudar de endereço ou for renomeado, o histórico precisa continuar dizendo para
onde aquela entrega foi feita e para quem. Por isso a chave estrangeira é
`ON DELETE SET NULL`, e não `CASCADE`.

Excluir cliente que já tem pedidos é bloqueado de todo modo: não apagaria nada,
mas deixaria pedidos órfãos, identificados só pelo nome gravado. Para quem deixou
de ser cliente, o caminho é marcar como inativo — some das sugestões e o
histórico fica inteiro.

### Migração de renomear coluna escrita à mão

> Decisão tomada para evitar perda de dados.

Ao renomear `cliente` para `cliente_nome`, o Prisma gerou `DROP COLUMN` seguido
de `ADD COLUMN ... NOT NULL`. Isso apagaria o nome do cliente de todo pedido
existente e, pior, falharia na hora: coluna `NOT NULL` sem valor padrão não pode
ser adicionada a uma tabela que já tem linhas. O Prisma não distingue "coluna
renomeada" de "coluna trocada por outra".

A migração foi substituída por `ALTER TABLE ... RENAME COLUMN` escrito à mão.
Daí a regra geral: toda migração gerada que contenha `DROP COLUMN` é lida antes
de ser aplicada.

## Segurança

### Resposta uniforme em "esqueci minha senha"

A rota responde sucesso tanto para e-mail cadastrado quanto para inexistente.
Resposta diferente permitiria **enumerar usuários**, descobrindo quais endereços
existem um a um. Pela mesma razão, falha no envio do e-mail não vira erro de
resposta: é registrada no log do servidor, com o destinatário, e o cliente recebe
o mesmo sucesso.

### Nome do arquivo de comprovante gerado pelo servidor

O nome em disco é um UUID gerado no servidor, com a extensão vinda de uma lista
fechada por *MIME type*; o nome do navegador é guardado apenas para exibição. Um
nome vindo do cliente poderia virar caminho — um `../../.env` escreveria fora da
pasta. A leitura valida o caminho outra vez, para a defesa valer
independentemente de quem escreveu a linha no banco.

### SES por *instance profile*, sem chave de API no servidor

O SDK da AWS pega a credencial do *metadata* da instância; não existe chave em
`.env.production` nem no repositório. A permissão fica na role e é restrita por
recurso à identidade do domínio, então a instância não consegue enviar e-mail por
nenhuma outra identidade da conta.

### `TRUST_PROXY=2`

> Configuração que já esteve silenciosamente errada.

Com Caddy e nginx há dois *proxies*, e o nginx manda
`X-Forwarded-For: cliente, caddy`. Confiando em um salto só, o Express leria o IP
**do contêiner do Caddy** — e o limitador de requisições trataria todos os
usuários como um cliente único, sem nada no log explicando. Verificado de ponta a
ponta: dois IPs de origem caem em baldes separados.

## Qualidade de código

### Booleanos de *query string* não usam `z.coerce.boolean()`

> Causa de um defeito visível em produção.

`z.coerce.boolean()` faz `Boolean(valor)`, e em *query string* tudo chega como
texto: **`Boolean('false')` é `true`**. O card "Motoristas Ativos" mostrava zero
com sete motoristas ativos, porque `?emRota=false` virava `true` e a resposta
trazia apenas quem estava em rota. O mesmo defeito zerava "Disponíveis" na frota.

Existe agora um único `booleanoDeQuery` compartilhado, que trata o texto
explicitamente.

### Rótulos de status em fonte única, com tipo fechado

> Causa de um defeito visível em produção.

O mapa de rótulos estava duplicado em cinco telas. Quando `NAO_ENTREGUE` foi
criado, o mapa do Dashboard ficou para trás e o gráfico passou a exibir o enum
cru — e o defeito sobreviveu a várias versões porque o *fallback* `?? status` não
quebra nada, só mostra o identificador do banco.

Hoje há uma fonte só, declarada como `Record<StatusEntrega, string>`. O tipo
fechado é a parte que importa: acrescentar um status ao enum passa a ser **erro
de compilação**, em vez de rótulo faltando em produção.

### Serviços recebem o Prisma por injeção

Cada serviço é uma fábrica que recebe o cliente Prisma como parâmetro. É isso que
permite testar a regra de negócio com um dublê, sem banco rodando, e é a razão de
a suíte do backend terminar em segundos no CI.
