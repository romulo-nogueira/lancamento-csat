# Lançamento de CSAT

Página para lançar as notas de 1 a 5 de cada dia e acompanhar o CSAT do mês: totais, pontos, CSAT diário, semanal e acumulado, calendário, tabela e quantas notas 5 faltam para a meta.

## Onde os dados ficam

O salvamento usa o banco de dados de artifacts do claude.ai (`claude.use("db")`). Aberta fora do claude.ai, a página carrega, mas não lê nem grava lançamentos. Para hospedar em outro lugar é preciso trocar essa parte por outro banco.

Este repositório tem só o código. Nenhum lançamento está incluído.

## Estrutura dos dados

- `dias/AAAA-MM-DD`: `{ "m": "AAAA-MM", "n": [nota5, nota4, nota3, nota2, nota1] }`
- `config/geral`: `{ "meta": 4.45 }`
