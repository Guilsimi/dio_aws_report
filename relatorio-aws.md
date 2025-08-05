# RELATÓRIO: IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 01/09/2025 </br>
Empresa: Abstergo Industries </br>
Responsável: Guilherme Simioni Pedro Oliveira
</br>

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo, realizado por Guilherme Simioni Pedro Oliveira. O objetivo do projeto foi apresentar 3 serviços de nuvem da AWS, com a finalidade de diminuir os custos imediatos da empresa.

## Descrição

O projeto de implementação de ferramentas foi feito em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1:

- DynamoDB
- Banco de dados NoSQL Serverless
- O DynamoDB será utilizado no registro de compradores, onde será registrado as informações e items comprados pelo mesmo. Com o DynamoDB, a empresa pode armazenar informações detalhadas sobre cada cliente, histórico de compras e produtos vendidos, facilitando o controle de estoque, análise de vendas e geração de relatórios. Por ser um serviço serverless, somente terá gastos com o que está sendo utilizado, assim evitando gerar gastos desnecessários.

Etapa 2:

- AWS Lambda
- Executa códigos Serverless
- O AWS Lambda será utilizado na automação de cadastro e modificação de compradores no DynamoDB. Sempre que houver a necessidade de registrar ou modificar um cliente, uma função , validando os dados recebidos e inserindo as informações diretamente na tabela do DynamoDB. Isso elimina a necessidade de servidores dedicados, reduz custos operacionais e garante escalabilidade e agilidade no processo de cadastro.

Etapa 3:

- Amazon Redshift
- Performance em grande escala com o SQL para o seu data lakehouse
- O Amazon Redshift será utilizado para integrar e analisar os dados armazenados no DynamoDB. Por meio de integrações nativas, é possível transferir de maneira periodica os registros de compras e clientes do DynamoDB para o Redshift. Dessa forma, a empresa poderá executar consultas SQL avançadas, e gerar relatórios detalhados, identificar tendências de vendas, produtos mais vendidos e melhorias que podem ser feitas no estoque.

## Conclusão

A implementação dessas ferramentas na empresa Abstergo, tem como esperado implementar o registro automatizado e prático de compradores do produto a fim de gerar relatórios para a descoberta de melhorias no estoque e gerenciamento de precificação dos produtos, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- [Conceitos básicos do DynamoDB](https://aws.amazon.com/pt/dynamodb/getting-started/)
- [Guia do desenvolvedor DynamoDB](https://docs.aws.amazon.com/pt_br/amazondynamodb/latest/developerguide/Introduction.html)
- [Conceitos básicos do AWS Lambda](https://aws.amazon.com/pt/lambda/getting-started/)
- [Guia do desenvolvedor AWS Lambda](https://docs.aws.amazon.com/pt_br/lambda/latest/dg/welcome.html)
- [Conceitos básicos do Redshift](https://aws.amazon.com/pt/redshift/getting-started/)
- [Guia do desenvolvedor Redshift](https://docs.aws.amazon.com/pt_br/redshift/latest/dg/welcome.html)
- [Crie uma API HTTP CRUD com o Lambda e o DynamoDB](https://docs.aws.amazon.com/pt_br/apigateway/latest/developerguide/http-api-dynamo-db.html)
- [DynamoDB - Integração com Redshift](https://docs.aws.amazon.com/pt_br/amazondynamodb/latest/developerguide/RedshiftforDynamoDB.html)
- [Enviar dados do DynamoDB para o Redshift com o comando COPY](https://docs.aws.amazon.com/pt_br/amazondynamodb/latest/developerguide/RedshiftforDynamoDB-copy-data.html)

</br>
Assinatura do Responsável pelo Projeto: </br>
Guilherme Simioni P. Oliveira
