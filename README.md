# 🐍 Testes de API com Python

Primeiros testes automatizados de API escritos durante meus estudos de QA,
usando Python e a biblioteca `requests`. O foco é validar o contrato básico
de um endpoint: status code e corpo da resposta, em cenário positivo e
negativo.

> Projeto de estudo. A URL base é um exemplo; para executar, aponte para
> uma API pública de testes ou para o seu ambiente local.

## O que este projeto prova
- Leitura de contrato de API (método, payload, status esperado).
- Cenário positivo: criação de recurso retornando **201 Created** e o
  objeto criado no corpo da resposta.
- Cenário negativo: busca de recurso inexistente retornando
  **404 Not Found**.
- Asserções sobre status code e campos do JSON.

## Estrutura sugerida
- `test_produtos.py` — os dois cenários como funções de teste
- `requirements.txt` — `requests` (e `pytest`, se for rodar com ele)

## Como executar
1. Instale as dependências: `pip install -r requirements.txt`
2. Ajuste `URL_BASE` para a API que você vai testar.
3. Rode: `pytest -v`

## Uso de IA
Usei IA como tutora de estudo para entender a estrutura dos testes.
O código foi revisado e adaptado por mim; nada aqui afirma experiência
profissional com automação — é o registro do meu aprendizado.

## Próximos passos
- Rodar contra uma API pública de testes e registrar o resultado.
- Adicionar cenários de borda (payload inválido, campos obrigatórios).
- Migrar as asserções para Pytest com fixtures.
