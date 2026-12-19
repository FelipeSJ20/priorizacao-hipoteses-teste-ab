# Priorização de Hipóteses (ICE/RICE) e Análise de Teste A/B

## Contexto e problema
Duas tarefas de uma loja online: (1) priorizar nove hipóteses de crescimento com os frameworks ICE e RICE; (2) analisar um teste A/B (agosto de 2019) e decidir se deve parar e qual o grupo vencedor.

## Dados utilizados
Incluídos neste repositório: `hypotheses_us.csv` (hipóteses com Reach/Impact/Confidence/Effort), `orders_us.csv` (pedidos do teste) e `visits_us.csv` (visitas por grupo e dia).

## Métodos e ferramentas
Python, pandas, NumPy, matplotlib e SciPy: cálculo e comparação dos rankings ICE/RICE, métricas acumuladas (receita, ticket médio, conversão), deteção de anomalias por percentis e teste de Mann-Whitney U em dados brutos e filtrados.

## Principais resultados
- ICE e RICE ordenam de forma muito diferente: a promoção de desconto lidera o ICE (16,2) mas cai para 5.º no RICE por ter Reach mínimo (1); o formulário de assinatura nas páginas principais sobe de 3.º (ICE) para 1.º no RICE (112,0) por afetar toda a base (Reach 10), seguido dos blocos de recomendação de produtos (RICE 56,0).
- No teste A/B, um pedido atipicamente caro no Grupo B a 19/08/2019 distorce receita e ticket médio acumulados — anomalia isolada, não adoção em massa. Cortes por percentis: pedidos acima de 414,27 $ (p95) e utilizadores com mais de 1 pedido (96,2% dos compradores fizeram só um pedido).
- A conversão do Grupo B é significativamente superior à do Grupo A (p < 0,05) tanto nos dados brutos como nos filtrados; o ticket médio não difere significativamente após remover os outliers.
- Decisão recomendada: parar o teste e declarar o Grupo B vencedor, pelo aumento real de conversão com ticket médio estável.

## Como correr

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Limitações
Teste de um mês com forte influência de outliers no Grupo B; a remoção de utilizadores com mais de um pedido é uma opção metodológica discutida no notebook e afeta a leitura do ticket médio.

---
*Projeto do bootcamp de Análise de Dados da TripleTen (2026), aprovado na revisão. Autor: Felipe Silva de Jesus.*
