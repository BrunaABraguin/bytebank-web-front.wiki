## Arquitetura atual - Outubro/2025

* Documentação pouco detalhada sobre arquitetura em geral
* Falta de clareza de padronização
* Falta de explicação clara sobre decisões técnicas abordadas
* Sem documentação de componentes
* Sem testes unitários ou ao menos a configuração
* Poucos detalhes sobre features
* UI chamando serviços diretamente (infra) em apps/transactions/app/services/transactions.ts
* Falta camada Application (use cases) e Domain (entidades/VOs), ficando difícil testar e evoluir regras
* API (apps/api/pages/*.ts) acoplando rota à lógica sem orquestração via use cases
* “contants” escrito errado em apps/transactions/app/contants (deveria ser constants)
* packages/ui e packages/utils sem fronteiras explícitas de dependências (domain-free), o que permite “vazar” infra para UI

<img width="236" height="338" alt="image" src="https://github.com/user-attachments/assets/424a8543-7213-42bf-87a1-e59bbeb5fc07" />

### Packages
<img width="196" height="297" alt="image" src="https://github.com/user-attachments/assets/ab791b15-9c16-4490-8720-2739c75749e7" />

### Apps
<img width="170" height="177" alt="image" src="https://github.com/user-attachments/assets/027df470-6010-4022-a612-37d44da6bb76" />


## Melhorias recomendadas

Camadas explícitas em packages
– packages/domain: entidades (Transaction, Wallet, User), value objects (Money, Category), regras puras
– packages/application: casos de uso (CreateTransaction, ListTransactions, GetStatistics, Login), portas (TransactionRepository, WalletRepository, UserRepository)
– packages/infra: adapters (HTTP/Firebase/Mongo), implementações das portas (ex.: HttpTransactionRepository)
– packages/presentation (opcional): contratos de ViewModel/Mapper se quiser padronizar presenters

Inversão de dependência e DI
– UI e Rotas chamam apenas casos de uso (application). Implementações (infra) são injetadas via contêiner (ex.: awilix/tsyringe) ou composition root do app

Separação UI x Infra
– Mover apps/transactions/app/services/* para packages/infra/http ou semelhante
– Em apps/api/pages/*, chamar use cases, nunca a infra diretamente

Config segura de ambiente
– Não incluir JWT_SECRET em env de build do front. Se o app de UI usar build com esse env, há risco de expor o segredo no bundle. Deixe JWT_SECRET apenas onde há server runtime (API) e injete por variável de ambiente no servidor
– Criar packages/config para validar env com Zod e expor apenas o que é safe para client

Contratos e DTOs
– Criar mapeadores request/response em application para não “vazar” formatos de API na UI
– Tipar schemas (Zod) e usar Result/Either para erros

Testes
– Unit (domain e use cases), integration (infra adapters) e contract tests (mocks da API)
– Introduzir jest/vitest no monorepo e pipelines de CI

Boundaries de módulos
– Eslint plugin (import/boundaries) para impedir UI importar infra e vice-versa
– Paths @bytebank/domain, @bytebank/application etc.

Organização/níveis por feature
– Em packages/application/domain, criar pastas por domínio (transactions, wallets, users) com index públicos

Pequenos ajustes
– Corrigir “contants” para “constants”
– Garantir que Zustand (packages/store) exponha ViewModels/Selectors que não conheçam infra

Mobile X Web
- Mobile está com códigos mais atualizados e entidades mais condizentes com as regras negócios
- Não está perfeito, mas atualmente está com a qualidade no [Sonarqube](https://sonarcloud.io/organizations/brunaabraguin/projects) melhor que [web-dev](https://sonarcloud.io/summary/overall?id=BrunaABraguin_bytebank-web-front&branch=main)

<img width="1251" height="452" alt="image" src="https://github.com/user-attachments/assets/8ea3dc8b-49be-4367-8ad3-e6bf477f5bdb" />
