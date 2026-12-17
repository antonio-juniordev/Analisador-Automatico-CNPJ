# Analisador Automático de CNPJ

Automação de análise cadastral de empresas utilizando **Make, BrasilAPI, Google Sheets e Inteligência Artificial (Gemini)**.

## Sobre o projeto

Este projeto demonstra a aplicação de automação e Inteligência Artificial para apoiar processos de análise cadastral e compliance.

A solução consulta automaticamente os dados de uma empresa a partir do CNPJ informado em uma planilha, processa as informações obtidas por meio de uma API e utiliza IA para gerar um parecer analítico.

O resultado é registrado diretamente na planilha, reduzindo tarefas manuais e facilitando a análise das informações.

## Objetivos

- Automatizar a consulta de dados cadastrais de empresas.
- Integrar diferentes serviços por meio de uma plataforma no-code.
- Utilizar Inteligência Artificial para interpretar informações cadastrais.
- Gerar pareceres que apoiem processos de análise e compliance.
- Demonstrar o potencial da tecnologia aplicada a processos de negócio.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Make | Orquestração e automação do fluxo |
| BrasilAPI | Consulta de dados cadastrais por CNPJ |
| Google Sheets | Entrada, organização e armazenamento dos dados |
| Google Gemini | Análise das informações e geração de parecer |

## Como funciona

1. **Entrada:** um novo CNPJ é informado na planilha Google Sheets.
2. **Gatilho:** o Make identifica a inclusão de uma nova linha.
3. **Consulta:** uma requisição HTTP consulta a BrasilAPI.
4. **Análise com IA:** os dados retornados são enviados ao Gemini para interpretação.
5. **Resultado:** as informações cadastrais e o parecer gerado são registrados na planilha.

## Estrutura da planilha

A planilha utilizada no projeto contempla os seguintes campos:

- CNPJ
- Razão Social
- Situação cadastral
- Data de abertura
- Capital social
- CNAE principal
- Parecer da IA

## Arquitetura da solução

```text
Google Sheets
     |
     v
Make - Monitoramento de novas linhas
     |
     v
HTTP - Consulta BrasilAPI
     |
     v
Google Gemini - Análise cadastral
     |
     v
Google Sheets - Registro do resultado
```

## Aplicações práticas

A solução pode servir como apoio em atividades como:

- Análise cadastral de fornecedores e clientes.
- Processos de onboarding de empresas.
- Triagem inicial de informações para compliance.
- Organização e padronização de análises cadastrais.

**Importante:** o parecer gerado pela IA é um recurso de apoio à análise. Não substitui validações oficiais, procedimentos internos ou a avaliação de um profissional responsável.

## Aprendizados e competências demonstradas

- Automação de processos de negócio.
- Integração de APIs REST.
- Tratamento e organização de dados.
- Engenharia de prompts.
- Aplicação de IA generativa em processos empresariais.
- Integração de plataformas no-code.

## Observação

Este repositório tem finalidade demonstrativa e educacional. Os exemplos publicados devem utilizar dados fictícios ou anonimizados. Não são disponibilizadas credenciais, tokens, conexões privadas ou dados reais de empresas.

---

**Projeto desenvolvido como demonstração de tecnologia aplicada a negócios, automação e Inteligência Artificial.**
