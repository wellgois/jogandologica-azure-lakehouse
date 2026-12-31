# Lakehouse Azure da JogandoLógica

[English](README.md) · [Registro de incidentes](TROUBLESHOOTING.pt-BR.md)

Estudo de caso de um pipeline medallion em Azure Databricks e Data Factory, alimentado por uma plataforma real de jogos educacionais.

> **Situação:** o ambiente Azure operou em junho e julho de 2026 e depois foi encerrado. Os notebooks não foram salvos antes do fechamento do workspace, então este repositório documenta o desenho, os incidentes e os custos. Ainda não há código Spark executável. Nenhum dado de aluno é publicado aqui.

## 1. Visão geral

A [JogandoLógica](https://jogandologica.site) é uma plataforma de jogos que construí e uso com meus próprios alunos do Ensino Fundamental II. Os dados dela alimentam dois pipelines independentes:

| Pipeline | Finalidade | Situação |
|---|---|---|
| Analítico | Lakehouse medallion no Azure | Operou em jun–jul/2026, encerrado |
| Operacional | Export diário pseudonimizado em CSV, a partir do PostgreSQL | Roda em um servidor; a saída é privada |

## 2. Problema de negócio

Cada sessão de jogo registra pontos, respostas e tempo, mas os professores não conseguiam ver padrões no banco transacional. O objetivo era responder a perguntas como:

- Qual habilidade da BNCC cada turma menos domina?
- Em quais dias da semana os alunos participam mais?

## 3. Objetivos técnicos

1. Carregar somente as janelas de dados novas.
2. Reexecutar uma janela com falha sem recarregar o histórico.
3. Rastrear cada job do Databricks até a execução do Data Factory.
4. Manter credenciais fora do código.
5. Remover identificadores diretos antes de os dados saírem do servidor.

## 4. Arquitetura

```mermaid
flowchart LR
  API[API da plataforma] --> B
  subgraph Azure ["Azure, jun-jul/2026"]
    B[(Bronze<br/>Delta)] --> S[(Silver<br/>Delta)] --> G[(Gold<br/>Delta)]
  end
  ADF[Data Factory<br/>janelas de tempo] -. orquestra .-> B
  PG[(PostgreSQL)] --> X[Export diário<br/>cron + psql]
  X -->|HMAC-SHA256| CSV[(CSVs privados)]
```

## 5. Tecnologias

| Camada | Tecnologia |
|---|---|
| Orquestração | Azure Data Factory, cron |
| Processamento | Azure Databricks, PySpark |
| Formato de tabela | Delta Lake |
| Fontes | API REST (OAuth2), PostgreSQL |
| Segredos | Databricks Secrets |
| Diagnóstico | Azure CLI |
| Export operacional | Bash, psql, Git |

## 6. Fluxo de dados

**Pipeline analítico**

1. Um gatilho por janela de tempo passa `from_date` e `to_date` ao notebook bronze.
2. **Bronze** lê a API com esquema explícito e guarda os eventos brutos.
3. **Silver** remove duplicados e eventos órfãos e padroniza os identificadores de turma e aluno.
4. **Gold** monta uma tabela fato de atividades com dimensões de aluno, turma e data.
5. O `@pipeline().RunId` é passado a cada job para permitir o rastreamento.

**Pipeline operacional**

1. Um job diário às 03:00 (Brasília) une quatro tabelas de atividade em um esquema único.
2. Os identificadores de alunos e equipes são substituídos com HMAC-SHA256.
3. O commit só é feito se o arquivo do dia tiver mudado.

## 7. Estrutura do repositório

```text
README.md                 versão em inglês
README.pt-BR.md           este documento
TROUBLESHOOTING.md        versão em inglês do registro de incidentes
TROUBLESHOOTING.pt-BR.md  três incidentes reais: diagnóstico, causa e correção
```

## 8. Instalação

No momento não há nada para instalar. Para ver um pipeline Spark e Delta executável, acesse a [Plataforma de Dados do MeuInglês](https://github.com/wellgois/meuingles-app/blob/main/data-platform/README.pt-BR.md).

## 9. Configuração

O pipeline original usava estes parâmetros:

| Item | Onde era definido |
|---|---|
| `from_date`, `to_date` | Gatilho por janela de tempo |
| `pipeline_run_id` | `@pipeline().RunId` |
| Credenciais da API | Databricks Secrets |
| Tipo e tamanho do cluster | Linked service do Data Factory |

## 10. Execução

O Data Factory iniciava uma execução por dia e encadeava bronze, silver e gold. Cada pipeline também podia rodar sozinho para depuração. Os comandos usados para investigar falhas estão no [TROUBLESHOOTING.pt-BR.md](TROUBLESHOOTING.pt-BR.md).

## 11. Testes

O pipeline Azure não tinha testes automatizados, e essa é sua principal lacuna técnica. Corrigi isso em projetos posteriores: o MeuInglês testa Spark, Delta e dbt no CI.

## 12. Qualidade de dados

- Esquema explícito na ingestão.
- Eventos duplicados e órfãos removidos no silver.
- No export operacional, escola e turma ficam vazias quando não há vínculo confiável. Preferi o dado ausente ao dado errado.

## 13. Segurança e privacidade

Os dados de origem são de menores de idade, por isso:

- Os arquivos diários são privados e não fazem parte deste repositório.
- Nomes, senhas e tokens não são exportados.
- Registros pseudonimizados continuam sendo tratados como dados pessoais.
- Qualquer amostra pública futura será sintética.

## 14. Resultados

| Item | Resultado |
|---|---|
| Pipeline Azure | Execuções incrementais em jun–jul/2026 |
| Incidentes | 3 diagnosticados e documentados |
| Custo total no Azure | R$ 301,69 |
| Export operacional | 160 arquivos diários e 10.954 registros, de 16/03 a 09/12/2026 |
| Backfill inicial | 72 dias, 4.929 registros |

## 15. Desafios

- **Falha silenciosa por 8 dias.** O tipo de máquina virtual estava indisponível na região. Troquei o tipo do cluster; a verdadeira lição foi a falta de alerta.
- **Parâmetro vazio.** O Data Factory enviava o ID da execução em branco e o job era recusado. Substituí por `@pipeline().RunId`.
- **Cota de CPU.** A assinatura permitia só 4 vCPUs. Passei para um cluster de nó único.
- **Custo inesperado.** Cerca de 80% da conta foi NAT Gateway, não processamento. Em projeto pequeno, o custo fixo de rede pesa mais que o de computação.
- **Código perdido.** Encerrar o workspace sem exportar os notebooks tornou o trabalho impossível de reproduzir. O código dos meus pipelines posteriores está versionado no Git.

## 16. Melhorias futuras

- [ ] Refazer os notebooks e publicá-los com dados sintéticos.
- [ ] Adicionar testes automatizados e alertas de falha.
- [ ] Definir um alerta de orçamento antes de criar qualquer recurso.
- [ ] Publicar o script do export operacional.

---

**Autor:** Wellington Gois · [LinkedIn](https://www.linkedin.com/in/wellingtongois) · [GitHub](https://github.com/wellgois)
