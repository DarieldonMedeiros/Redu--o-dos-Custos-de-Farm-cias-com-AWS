# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 11/06/2025
Empresa: Abstergo Industries
Responsável: Darieldon de Brito Medeiros

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Darieldon de Brito Meediros. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos e modernização da infraestrutura de distribuição farmacêutica. A empresa sairá de um ambiente on-premise (servidores locais) para a nuvem, visando alta disponibilidade para o sistema de pedidos B2B.

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serÃ£o descritas as etapas do projeto:

Etapa 1:

- Amazon EC2 (Elastic Compute Cloud)
- Foco da ferramenta: Hospedagem da aplicação de Pedidos B2B com escalabilidade.
- Descrição de caso de uso: Migração do sistema legado de gestão de pedidos (ERP/Vendas) dos servidores físicos para instâncias EC2 na AWS. A implementação incluirá o recurso de **Auto Scaling**, permitindo que a capacidade de servidores aumente automaticamente durante o horário comercial (quando as farmácias realizam pedidos) e diminua durante a madrugada, gerando um economia estimada de 40% em relação a manutenção de hardware físico legado 24/7 ociosamente.

Etapa 2:

- Amazon RDS (Relational Database Service)
- Banco de dados Gerenciado e Seguro
- Armazenamento de dados críticos de estoque, cadastro de farmácias e histórico de transações. Ao utilizar o RDS, a Abstergo elimina a necessidade de gerenciar o sistema operacional do banco de dados e backups manuais. O serviço automatiza atualizações de segurança (críticas no setor farmacêutico) e garante redundância, evitando que as falhas de hardware possam parar a distribuição de medicamentos.

Etapa 3:

- Amazon S3 (Simple Storage Service)
- Armazenamento de Arquivos Estáticos e Backups Regulatórios.
- Utilizado para armazenar imagens dos medicamentos, bulas em PDF e notas fiscais eletrônicas. Além disso, servirá como repositório de backup de longo prazo (compliance) exigido pela ANVISA. A funcionalidade _Lifecycle Policy_ será configurada para mover dados antigos (com mais de 1 ano) para a classe _S3 Glacier_, reduzindo o custo de armazenamento de dados frios em até 90%.

## Conclusão

A implementação de ferramentas na empresa _AbstergoIndustries tem como esperado a redução de custos fixos (CapEx) transformando-os em custos variáveis (OpEx)_, o que aumentará a eficiência e a produtividade da empresa. O sistema de distribuição ganhará estabilidade, garantindo que as farmácias consigam realizar pedidos a qualquer momento sem lentidão. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- [Documentação Oficial do Amazon EC2](https://docs.aws.amazon.com/pt_br/ec2/)
- [Entenda o S3 Intelligent-Tiering e Glacier](https://aws.amazon.com/pt/s3/storage-classes/)
- [Documentação do S3 e do Aurora](https://docs.aws.amazon.com/pt_br/rds/)
- [Calculadora de preços da AWS](https://calculator.aws/)

## Assinatura do Responsável pelo Projeto

[Darieldon de Brito Medeiros](https://github.com/DarieldonMedeiros)
