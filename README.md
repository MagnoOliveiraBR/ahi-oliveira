# Algoritmo Heurístico de Intermitência (AHI) de Oliveira

Repositório oficial do artigo:

> **O Algoritmo Heurístico de Intermitência (AHI) de Oliveira para Sequências Não Lineares e Séries Temporais Irregulares**

## 📂 Estrutura do repositório

| Notebook | Figuras geradas | Descrição |
|---|---|---|
| `AHI_Simulacoes.ipynb` | — | Notebook principal com o núcleo do algoritmo |
| `Figura_1_2_3_Comportamento_Assintótico_EN.ipynb` | 1, 2, 3 | Comportamento assintótico do fator `k/(k-3)` e invariância ao parâmetro B |
| `Figura_4_5_6_Simulação_em_Cardiologia_(Contagem...).ipynb` | 4, 5, 6 | Simulação em cardiologia (contagem cumulativa de batimentos) |
| `Figura_7_8_Simulação_em_IoT_e_Dados_de_UTI.ipynb` | 7, 8 | Simulação em IoT (UCI Air Quality) e UTI (PhysioNet 2012) |
| `Figuras_09_10_11_Comparação_de_métodos_-_Valid...ipynb` | 9, 10, 11 | Validação em OEIS e benchmark de 50.000 reconstruções |
| `Figure_12_Benchmark_em_Dataset_de_Extrapolação_...ipynb` | 12 | Benchmark no Kaggle Sequence Extrapolation |
| `FIGURA_13_Comparação_com_inteligência_artificial_de_estado_de_arte.ipynb` | 13 | Comparação com a IA NextTerm-47M |

## ▶️ Como reproduzir

Todos os notebooks podem ser abertos diretamente no Google Colab clicando no botão **"Open in Colab"** no topo de cada arquivo. Não é necessário instalar nenhuma dependência localmente — o Colab já possui `numpy`, `pandas`, `matplotlib` e `scikit-learn` pré-instalados.

Para os notebooks que usam o modelo `NextTerm-47M` (Figura 13), execute a primeira célula (que instala `transformers` e `torch`) antes de rodar o restante.

## 📊 Dados utilizados

- **OEIS** — On-Line Encyclopedia of Integer Sequences (A002378, A000290)
- **UCI Machine Learning Repository** — Air Quality Data Set
- **PhysioNet Challenge 2012** — dados de UTI
- **Kaggle** — Sequence Extrapolation Benchmark Dataset
- **Hugging Face** — `num_seq_bench`

## 📖 Como citar

Se você usar este código, por favor cite o artigo e o DOI do Zenodo:

> OLIVEIRA, M. **O Algoritmo Heurístico de Intermitência (AHI) de Oliveira para Sequências Não Lineares e Séries Temporais Irregulares**. 2026.
> DOI: [10.5281/zenodo.XXXXXXX](https://doi.org/10.5281/zenodo.XXXXXXX)

## 📜 Licença

Este código é disponibilizado sob a licença **MIT** para uso acadêmico e científico.
