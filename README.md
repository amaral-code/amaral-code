# NovaTech: 30 projetos, uma empresa

A NovaTech é uma empresa de software B2B fictícia. Os 30 repositórios abaixo são o mesmo negócio visto por camadas: o CRM no Salesforce, os dados na AWS, a análise, os modelos, a produção e a tela de quem decide. Todos partem do mesmo [gerador de dados](https://github.com/amaral-code/novatech-data-generator), e por isso um projeto usa a entrega de outro.

Cada repositório segue o mesmo padrão:
- um roteiro "Como explicar em 1 minuto";
- o que rodou e onde;
- uma falha medida e commitada antes do conserto;
- decisões com alternativas e custo;
- runbook;
- CI verde e release por tag.

## Como os projetos se ligam

```mermaid
flowchart LR
    G["01 gerador"] --> CRM["CRM<br/>02 03 04 21 30"]
    G --> AWS["dados na AWS<br/>05 06 22 23"]
    AWS --> W["warehouse e pipeline<br/>07 08 24 28"]
    W --> A["análise<br/>09 10 11 12 13 26"]
    W --> M["modelos<br/>14 15 16 17 18 25"]
    M --> P["produção<br/>19 20 27"]
    M --> CRM
    M --> C["29 cockpit"]
    A --> C
```

## Os 30

### Base e CRM

| # | Projeto | O que é |
| --- | --- | --- |
| 01 | [novatech-data-generator](https://github.com/amaral-code/novatech-data-generator) | a empresa inteira em dados sintéticos, com a verdade plantada que os outros projetos tentam achar |
| 02 | [crm-sales-cloud-b2b](https://github.com/amaral-code/crm-sales-cloud-b2b) | CRM de vendas B2B no Salesforce |
| 03 | [crm-data-migration](https://github.com/amaral-code/crm-data-migration) | migração e qualidade de dados para o Salesforce |
| 04 | [crm-service-cloud-security](https://github.com/amaral-code/crm-service-cloud-security) | atendimento e segurança da org |
| 21 | [crm-lwc-apex-lead-insights](https://github.com/amaral-code/crm-lwc-apex-lead-insights) | o score do lead na tela do vendedor, com LWC e Apex |
| 30 | [cpq-pricing-analytics](https://github.com/amaral-code/cpq-pricing-analytics) | cotação, aprovação de desconto e análise de margem |

### Dados e infraestrutura

| # | Projeto | O que é |
| --- | --- | --- |
| 05 | [aws-salesforce-ingestion](https://github.com/amaral-code/aws-salesforce-ingestion) | ingestão Salesforce → S3 com Lambda |
| 06 | [aws-data-lake-revops](https://github.com/amaral-code/aws-data-lake-revops) | data lake com S3, Glue e Athena |
| 07 | [dbt-novatech-warehouse](https://github.com/amaral-code/dbt-novatech-warehouse) | data warehouse com dbt |
| 08 | [airflow-revops-pipeline](https://github.com/amaral-code/airflow-revops-pipeline) | pipeline de RevOps com Airflow |
| 22 | [realtime-crm-events-aws](https://github.com/amaral-code/realtime-crm-events-aws) | eventos do CRM em tempo real na AWS |
| 23 | [terraform-novatech-aws](https://github.com/amaral-code/terraform-novatech-aws) | a infraestrutura em Terraform, com aprovação antes do apply |
| 24 | [data-quality-observability](https://github.com/amaral-code/data-quality-observability) | contratos e observabilidade de dados |
| 28 | [spark-revops-at-scale](https://github.com/amaral-code/spark-revops-at-scale) | pandas contra Spark, medido até 120 milhões de eventos |

### Análise

| # | Projeto | O que é |
| --- | --- | --- |
| 09 | [sql-revops-analytics](https://github.com/amaral-code/sql-revops-analytics) | as perguntas de RevOps em SQL |
| 10 | [tableau-sales-funnel](https://github.com/amaral-code/tableau-sales-funnel) | funil de vendas no Tableau |
| 11 | [powerbi-revops-kpis](https://github.com/amaral-code/powerbi-revops-kpis) | KPIs de RevOps no Power BI |
| 12 | [customer-cohorts-rfm](https://github.com/amaral-code/customer-cohorts-rfm) | coortes, retenção e RFM |
| 13 | [ab-testing-campaigns](https://github.com/amaral-code/ab-testing-campaigns) | teste A/B de campanha de e-mail |
| 26 | [marketing-attribution](https://github.com/amaral-code/marketing-attribution) | atribuição de marketing |

### Modelos

| # | Projeto | O que é |
| --- | --- | --- |
| 14 | [lead-scoring-ml](https://github.com/amaral-code/lead-scoring-ml) | lead scoring com a chance de hoje, de volta ao Salesforce |
| 15 | [churn-prediction](https://github.com/amaral-code/churn-prediction) | churn com decisão de contato pelo valor esperado |
| 16 | [sales-forecasting](https://github.com/amaral-code/sales-forecasting) | previsão de receita contra um baseline honesto |
| 17 | [customer-voice-nlp](https://github.com/amaral-code/customer-voice-nlp) | voz do cliente com NLP |
| 18 | [cross-sell-recommender](https://github.com/amaral-code/cross-sell-recommender) | recomendação de cross-sell avaliada contra a verdade do gerador |
| 25 | [uplift-modeling-campaigns](https://github.com/amaral-code/uplift-modeling-campaigns) | uplift: para quem a ligação muda o resultado |

### Produção e uso

| # | Projeto | O que é |
| --- | --- | --- |
| 19 | [mlops-lead-scoring-aws](https://github.com/amaral-code/mlops-lead-scoring-aws) | o modelo de leads como API, com registro e monitoramento |
| 20 | [ai-sales-assistant](https://github.com/amaral-code/ai-sales-assistant) | assistente de vendas com IA no Salesforce, com dado pessoal mascarado |
| 27 | [rag-sales-knowledge](https://github.com/amaral-code/rag-sales-knowledge) | base de conhecimento de vendas com RAG e avaliação |
| 29 | [novatech-revenue-cockpit](https://github.com/amaral-code/novatech-revenue-cockpit) | o cockpit da diretoria, com os modelos 14, 15, 16 e 18 fixados por hash |

## Ferramentas

Salesforce (vendas, casos de atendimento, Apex, LWC, Flow, aprovação) · AWS (S3, Lambda, Glue, Athena, EventBridge) · Terraform · dbt · Airflow · Spark · SQL · Python (pandas, scikit-learn, statsmodels) · Tableau · Power BI · Streamlit · Docker · GitHub Actions
