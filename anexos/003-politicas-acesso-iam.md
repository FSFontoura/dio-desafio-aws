## Anexo 3: Checklist de Segurança e Governança (IAM)

Diretrizes obrigatórias aplicadas antes da entrada em produção para proteger dados comerciais e regulatórios da indústria farmacêutica:

> Privilégio Mínimo (Least Privilege): Cada função AWS Lambda possui sua própria IAM Execution Role com permissão restrita apenas às tabelas específicas do DynamoDB (dynamodb:GetItem, PutItem, Query).

> Bloqueio de Acesso Público no S3: Ativação do S3 Block Public Access; os arquivos do frontend e bulas são servidos exclusivamente via Origin Access Control (OAC) do Amazon CloudFront.

> Criptografia em Trânsito e em Repouso: Tráfego forçado via TLS 1.2+ no CloudFront/API Gateway e criptografia nativa habilitada via AWS KMS no S3 e DynamoDB.

> Proteção da Conta Raiz e Orçamento: Autenticação multifator (MFA) ativada na conta Root e alertas configurados no AWS Budgets ao atingir 80% do teto mensal previsto.