# Teste A/B em landing page de e-commerce

Análise estatística de um experimento A/B que comparou duas versões da página inicial de um e-commerce, para recomendar qual delas implementar.

**Resultado:** a recomendação é implementar a **página B**. Ela converteu mais visitantes e teve maior gasto médio por comprador.

| Métrica | Página A | Página B | Diferença |
|---|---|---|---|
| Taxa de conversão | 12,57% | 15,96% | +3,38 pontos percentuais |
| Gasto médio por comprador | 61,09 | 68,75 | +12,5% |
| Gasto médio por visitante | 7,68 | 10,97 | +43% |

As diferenças de conversão e de gasto por comprador são estatisticamente significativas (valor p < 0,001).

## Perguntas de negócio

1. O gasto médio por comprador é diferente entre as duas páginas?
2. Qual página gera maior taxa de conversão?
3. A conversão depende da fonte do tráfego?
4. O tipo de usuário, novo ou recorrente, influencia a conversão?

## Dados

O dataset tem 40.000 usuários, cada um exposto a uma única versão da página, entre 01/01/2026 e 28/01/2026. Não há valores ausentes nem usuários duplicados.

| Coluna | Descrição |
|---|---|
| `user_id` | Identificador único do usuário |
| `data` | Data de exposição à página (`date` no arquivo original, renomeada no notebook) |
| `landing` | Versão da página (A = controle, B = teste) |
| `regiao` | Região geográfica |
| `dispositivo` | Celular ou computador |
| `fonte_do_trafego` | Orgânico, Ads, Email ou Indicação |
| `tipo_de_usuario` | Novo ou recorrente |
| `convertido` | 1 se o usuário comprou, 0 se não comprou |
| `gasto` | Valor gasto (0 se não comprou) |

O notebook carrega o arquivo por URL, então não é preciso baixá-lo.

## Testes e resultados

Nível de significância: α = 0,05.

| Pergunta | Teste | Valor p | Conclusão |
|---|---|---|---|
| Gasto médio, A vs B | t de Welch | 3,6 × 10⁻²¹ | Maior na página B |
| Taxa de conversão, A vs B | z para duas proporções | 3,8 × 10⁻²² | Maior na página B |
| Conversão por fonte do tráfego | Qui-quadrado | 0,034 | Associação significativa, mas muito fraca (V de Cramér ≈ 0,015) |
| Conversão por tipo de usuário | Qui-quadrado | 0,474 | Sem evidência de associação |

O teste de Welch foi escolhido porque o teste de Levene indicou variâncias diferentes entre os grupos.

## Recomendações

- Implementar a página B para todos os usuários e acompanhar os resultados após o lançamento.
- Manter uma única página para usuários novos e recorrentes.
- Preservar o tráfego Orgânico, que gera 43,5% das conversões.
- Avaliar o custo por conversão de Email e Ads antes de aumentar o investimento.
- Fazer novos testes A/B para descobrir quais elementos da página B explicam a melhora.

## Limitações

- O experimento durou 28 dias, todos em janeiro, e os resultados podem variar em outras épocas do ano.
- Não há dados de custo por canal, o que impede calcular o retorno do investimento.
- Não foi testado se o efeito da página B varia por canal, tipo de usuário, região ou dispositivo.

## Ferramentas

Python, pandas, NumPy, SciPy, statsmodels, Matplotlib e Jupyter Notebook.

## Como executar

1. Instale as bibliotecas:

   ```bash
   pip install pandas numpy scipy statsmodels matplotlib seaborn notebook
   ```

2. Abra o arquivo `teste_ab_landing_page.ipynb` no Jupyter.
3. Execute todas as células em ordem.

## Contexto

Projeto desenvolvido durante minha formação em análise de dados.
