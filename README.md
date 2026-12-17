# Loja online — Priorização de hipóteses e Teste A/B

> Priorizar ideias de crescimento e decidir se um teste A/B deve ser terminado.

## O que fiz
- Priorizei hipóteses de marketing com os frameworks ICE e RICE.
- Analisei receita acumulada, ticket médio e conversão por grupo; removi usuários anômalos.
- Testei a significância com Mann-Whitney U (α = 0,05) em dados brutos e filtrados.

## Resultado
- Conversão: o grupo B é significativamente maior (p = 0,011 brutos; p = 0,016 filtrados).
- Ticket médio: sem diferença significativa em nenhum cenário.

## Tecnologias
Python · pandas · NumPy · Matplotlib · SciPy

## Como ver
Abra [`priorizacao_hipoteses_teste_ab.ipynb`](priorizacao_hipoteses_teste_ab.ipynb) aqui no GitHub (com gráficos e resultados).
Para executar: `pip install -r requirements.txt` e Jupyter. Os dados são da TripleTen e não estão incluídos.

---
Projeto do bootcamp **Analista de Dados – TripleTen** (Sprint 9). Autor: [Ozeias Ramos](https://www.linkedin.com/in/ozeias-ramos-107a8211a)
