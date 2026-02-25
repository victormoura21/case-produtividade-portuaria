\# Case Técnico — Previsão de Produtividade Portuária



\## Estrutura



\- `case\_produtividade\_final.ipynb` → Notebook principal

\- `Relatorio\_Case\_Produtividade.pdf` → Relatório executivo

\- `requirements.txt` → Dependências

\- `dataset\_case\_produtividade\_porto.xlsx` → Base utilizada

\- `outputs/` → Gráficos gerados



\## Metodologia



\- Diagnóstico de dados

\- Remoção de data leakage

\- Engenharia de features (lags)

\- Split temporal (80/20)

\- Comparação de modelos (Baseline, Linear, RF, LightGBM)



\## Modelo Final



LightGBM com features seguras (sem leakage)



\## Como Executar



```bash

pip install -r requirements.txt

jupyter notebook

