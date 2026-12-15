# ParkTotal · O que 42 mil tickets dizem sobre o preço da vaga

Estudo de caso do Desafio de Estatística com Python do Bootcamp de Análise de Dados da Generation Brasil (dezembro de 2026). A rede ParkTotal e os dados são fictícios.

## O problema

A diretoria de uma rede de estacionamentos queria revisar a tabela de preços e partia de cinco certezas sobre o próprio negócio. Testei as cinco com Python e pandas. Nenhuma se sustentou.

| # | O que a diretoria afirmava | O que os dados mostraram |
|---|---|---|
| C1 | "Nosso ticket médio é R$ 17,66, o valor que o cliente típico paga." | A média inclui 584 tickets com R$ 0 e é puxada por estadias longas. O cliente típico (mediana) paga R$ 13,61. |
| C2 | "Os tickets sem saída são carros que ainda estão no pátio." | Eles aparecem nos 19 meses, cerca de 31 por mês, e as vagas recebem outros carros depois. É falha de registro e receita não cobrada. |
| C3 | "Quem fica muito tempo é exceção e não pesa no caixa." | Estadias acima de 3 h são 19,7% dos tickets e trazem 42,1% da receita. |
| C4 | "Vagas especiais e pagamento por app trazem clientes que gastam mais." | Todos os grupos gastam quase o mesmo: no máximo R$ 0,78 de diferença na média. |
| C5 | "A tarifa de cada vaga foi definida pela demanda." | No mesmo setor há vagas de R$ 3 e de R$ 15 por hora com o mesmo uso. A correlação entre preço e uso é 0,001. |

## Como fiz

1. **Organização da base antes de qualquer média:** conversão das datas com `pd.to_datetime`, checagem da chave `vaga_id` entre as duas tabelas (nenhum registro órfão), valores ausentes (584 tickets sem saída, 1,4%) e sanidade das durações.
2. **Regra de cobrança:** comparei `valor_pago` com tarifa × tempo. A diferença ficou em ±R$ 0,005 nos 41.416 tickets finalizados, ou seja, cobrança proporcional ao tempo. O acúmulo de 644 tickets com exatamente 10 minutos indica um tempo mínimo de cobrança.
3. **Estatística descritiva:** média, mediana, moda e desvio, separando tickets finalizados dos abertos (na base sem tratamento, a moda era R$ 0).
4. **Comparações e correlação:** receita por faixa de permanência, gasto por tipo de vaga e forma de pagamento, correlação entre tarifa e uso.

## Resultados para a decisão

- Corrigir a falha de registro dos tickets sem saída, que se repete todo mês.
- Rever a tabela de preços, que hoje não segue nenhuma lógica de demanda.
- O relatório simula um piso de tarifa com ganho estimado de +4% a +17% de receita, sem evidência de perda de demanda.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `dfs_ParkTotal.ipynb` | Notebook com toda a análise (Python, pandas) |
| `ParkTotal_Murilo_Oliveira.pdf` | Relatório executivo para a diretoria |
| `vagas.csv` | Cadastro das 10.200 vagas em 51 unidades |
| `movimentacoes.csv` | 42.000 tickets de jan/2025 a jul/2026 |

## Ferramentas

Python, pandas, numpy, matplotlib, Google Colab.

---

Murilo Oliveira · [LinkedIn](https://www.linkedin.com/in/murilooliveiras) · [GitHub](https://github.com/Murilok22)
