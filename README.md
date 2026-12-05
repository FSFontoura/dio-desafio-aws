## DESAFIO DIO BOOTCAMP Santander 2025 - Ciência de Dados com Python
Este projeto oferece a você a oportunidade única de conceber e projetar uma plataforma virtual para uma farmácia fictícia, utilizando a infraestrutura da AWS. Ao enfrentar e resolver desafios semelhantes aos encontrados no mundo real, você aprofundará seu conhecimento sobre os serviços da AWS. Essa experiência prática servirá como sua porta de entrada para o mundo da computação em nuvem, permitindo que você aplique conceitos teóricos em um cenário prático e dinâmico.



# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 05/12/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Gestor Financeiro 

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Fabiana Fontoura**. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos e viabilizar a transição operacional para o atendimento B2B (outras indústrias e redes de farmácias) por meio de uma nova plataforma de e-commerce.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos para sustentar a operação digital sem gastos fixos de infraestrutura local (*on-premises*). A seguir, serão descritas as etapas do projeto:

**Etapa 1: Hospedagem de Baixo Custo e Entrega de Conteúdo Estático (Frontend do E-commerce)**
- **Nome da ferramenta:** Amazon S3 (Simple Storage Service) + Amazon CloudFront
- **Foco da ferramenta:** Armazenamento de objetos altamente durável, hospedagem de aplicações web estáticas e rede de entrega de conteúdo (CDN) de baixa latência.
- **Descrição de caso de uso:** Como a Abstergo Industries ainda não possui infraestrutura em nuvem, o primeiro passo é colocar a vitrine virtual e o catálogo de insumos farmacêuticos no ar sem contratar servidores dedicados. O **Amazon S3** hospedará os arquivos do frontend do e-commerce e o catálogo de imagens/bulas técnicas com custo baseado estritamente no espaço utilizado (centavos por GB). O **Amazon CloudFront** fará o cache global desses arquivos, reduzindo o tráfego de saída de dados e acelerando o carregamento para compradores de farmácias e indústrias em diferentes regiões.

**Etapa 2: Processamento de Pedidos e Regras de Negócio Sob Demanda (Backend Serverless)**
- **Nome da ferramenta:** AWS Lambda (integrado ao Amazon API Gateway)
- **Foco da ferramenta:** Computação *serverless* (sem servidor) orientada a eventos, com cobrança apenas pelo tempo exato de execução do código.
- **Descrição de caso de uso:** Para gerenciar o carrinho de compras, cálculos de impostos B2B, validação de lotes/estoque e integração de pagamentos, o **AWS Lambda** substitui servidores tradicionais que ficariam ociosos fora do horário comercial. A função é acionada apenas quando um cliente farmacêutico ou industrial realiza uma cotação ou fecha um pedido no e-commerce, escalando automaticamente em horários de pico de reposição de estoque e mantendo o custo zerado durante períodos sem requisições.

**Etapa 3: Banco de Dados Gerenciado de Alta Performance para Catálogo e Pedidos**
- **Nome da ferramenta:** Amazon DynamoDB
- **Foco da ferramenta:** Banco de dados NoSQL totalmente gerenciado, com provisionamento sob demanda (*On-Demand*) e latência de milissegundos.
- **Descrição de caso de uso:** O **Amazon DynamoDB** armazenará o catálogo dinâmico de produtos farmacêuticos, tabelas de preços diferenciadas por volume/CNPJ, históricos de pedidos e sessões de usuários. Ao eliminar a necessidade de administração manual de servidores de banco de dados (atualizações, patches e dimensionamento de disco) e operar no modo *On-Demand*, a Abstergo Industries evita desperdício com capacidade ociosa e garante disponibilidade contínua para compras corporativas recorrentes.

## Resumo do Impacto Financeiro (FinOps)
Com base no levantamento detalhado na planilha de custos, a adoção da arquitetura *Serverless* na AWS projeta um custo operacional estimado em **$4,10/mês (R$ 23,78/mês)** após o período inicial de gratuidade, representando uma economia anual de **R$ 26.162,64 (98,9%)** em comparação à infraestrutura local (*on-premises*) e **R$ 16.356,00 (61,8%)** frente a servidores dedicados 24/7 na nuvem.

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado **a eliminação de custos fixos com servidores ociosos, redução imediata de despesas operacionais (OPEX) por meio da arquitetura serverless e escalabilidade automática para absorver a nova demanda B2B**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias — como o **AWS Cost Explorer** para monitoramento contínuo de gastos e o **Amazon SES** para disparos automatizados de notas fiscais e status de pedidos — que possam melhorar ainda mais os processos da empresa.

## Anexos

**Anexo 1**
- Diagrama de Arquitetura Serverless do E-commerce B2B: **(`001-anexo1-diagrama.md`)**

**Anexo 2**
- Planilha de Estimativa de Custos Mensais - AWS Pricing Calculator **(`002-estimativa-custos-aws.xlsx`)**
 Estruturada em duas abas complementares:
- **Aba 1  (`Estimativa Mensal AWS`)**  Detalhamento por etapa (S3, CloudFront, Lambda, API Gateway e DynamoDB), volumes estimados, limites do Free Tier e fórmulas de soma/conversão USD para BRL ($4,10/mês** ou **R$ 23,78/mês).
  **Aba2 (`Comparativo de Economia`)** Projeção anual comparando a arquitetura Serverless com nuvem tradicional (EC2 + RDS) e infraestrutura local (On-Premises), incluindo gráfico de colunas.

**Anexo 3**
- Checklist de Boas Práticas de Segurança e IAM **(`003-politicas-acesso-iam.md`)**

**Anexo 4**
 - Documentação Técnica da API E-commerce B2B — Abstergo Industries - (`004-documentacao-api-ecommerce.xlsx`)
 Estruturada em duas abas complementares:
  - **Aba 1 (`Endpoints da API`):** Especificação completa das 6 rotas REST (`GET` e `POST`) responsáveis pelo catálogo de insumos farmacêuticos, tabelas de preços escalonadas por CNPJ/UF, geração de cotações com reserva de lote, efetivação de pedidos, rastreamento logístico e download seguro de bulas/laudos técnicos. Mapeia cada rota aos serviços AWS (`API Gateway`, `AWS Lambda`, `DynamoDB` e `CloudFront/S3`), métodos de autenticação (`API Key`, `Bearer Token JWT` e `Presigned URL`), parâmetros/payloads JSON e respostas esperadas.
  - **Aba 2 (`Códigos HTTP e Segurança`):** Matriz de tratamento de status HTTP (`200`, `201`, `400`, `401`, `403`, `429` e `500`) contextualizada para regras de negócio B2B (como validação de licença sanitária ANVISA, lote mínimo e bloqueio de crédito), acompanhada das ações recomendadas no frontend e diretrizes de governança (rate limiting, expiração de URLs e rastreabilidade com AWS X-Ray). 

## Estrutura do Repositório

''
├── Anexos/
│   ├── 001-anexo1-diagrama.md                 # Diagrama de Arquitetura Serverless do E-commerce B2B
│   ├── 001-arquitetura-aws-abstergo-2.png     # Diagrama de Arquitetura Serverless do E-commerce B2B
│   ├── 002-estimativa-custos-aws.xlsx         # Planilha de Estimativa de Custos Mensais 
│   ├── 003-politicas-acesso-iam.md            # Checklist de Boas Práticas de Segurança e IAM
│   └── 04-documentacao-api-ecommerce.xlsx     #  Documentação Técnica
└── README.md
''



**Desenvolvedor Responsável:** Fabiana Fontoura
**Data de entrega:** 05/12/2026                   
