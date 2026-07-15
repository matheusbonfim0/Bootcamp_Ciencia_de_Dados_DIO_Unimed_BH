# Bootcamp Ciência de Dados — DIO / Unimed-BH

Exercícios e projetos do bootcamp, organizados por assunto.

- `python/`: fundamentos, orientação a objetos, ETL, análise de dados, imagens e projeto COVID-19.
- `sql/`: modelagem, SGBDs e fundamentos de SQL.
- Os conjuntos de dados usados nos exercícios ficam próximos dos respectivos notebooks.

## Ambiente

```bash
python -m venv .venv
python -m pip install -r requirements.txt
jupyter lab
```

Alguns notebooks registram a saída obtida na época do curso e podem usar APIs ou
dados históricos. O CI valida a estrutura JSON de todos os notebooks para avisar
quando um arquivo estiver truncado ou em conflito.
