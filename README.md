# MLP e Backpropagation

Atividade 1 da disciplina de **Redes Neurais** – Universidade Estadual do Ceará (UECE).

**Autor:** Francisco Cláudio da Silva Sena Filho

Implementação manual, só com **NumPy, Pandas e Matplotlib**, de uma Rede Neural **Multilayer Perceptron (MLP)**, das funções de ativação e do algoritmo de **Backpropagation**, sem PyTorch, TensorFlow, Keras ou redes prontas do Scikit-learn.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/f-claudiosena/MLP-e-Backpropagation/blob/main/Atividade1_MLP_RBF.ipynb)

## Conteúdo

O notebook [`Atividade1_MLP_RBF.ipynb`](Atividade1_MLP_RBF.ipynb) já está salvo com todas as saídas e gráficos. Ele contém:

1. **Funções de ativação**: Sigmoid, Tanh e ReLU com suas derivadas, verificadas contra a derivada numérica.
2. **Função de base radial Gaussiana (RBF)**: testada com diferentes entradas, centros e larguras, com gráficos em 1D e 2D.
3. **MLP** (entrada → camada oculta → saída) com:
   - inicialização dos pesos e bias (LeCun/Xavier para Sigmoid e Tanh, He para ReLU);
   - propagação direta (*forward propagation*);
   - erro quadrático médio (MSE);
   - cálculo dos gradientes por Backpropagation, validado com *gradient checking*;
   - atualização dos parâmetros por descida do gradiente;
   - parâmetros configuráveis: neurônios da camada oculta, função de ativação, taxa de aprendizado e épocas.
4. **Perceptron simples** no AND e no XOR, para mostrar o limite de um modelo linear.
5. **Experimentos no XOR** com 5 configurações (ativação e taxa de aprendizado), incluindo curvas de erro, predições, fronteiras de decisão e um teste de robustez com 20 sementes.

## Resultados principais

Rede 2 → 4 → 1, 10.000 épocas, semente 42:

| Exp. | Ativação (oculta) | Taxa de aprendizado | MSE final | Acurácia | Época em que MSE < 0,01 | Acertou tudo (20 sementes) |
|---|---|---|---|---|---|---|
| A | Sigmoid | 0,5 | 0,00069 | 100% | 2437 | 20/20 |
| B | Tanh | 0,5 | 0,00009 | 100% | 413 | 20/20 |
| C | ReLU | 0,5 | 0,00012 | 100% | 449 | 15/20 |
| D | Sigmoid | 0,05 | 0,155 | 75% | não atingiu | 11/20 |
| E | Sigmoid | 5,0 | 0,00005 | 100% | 247 | 20/20 |

## Como executar

**Google Colab:** clique no botão "Abrir no Colab" acima e use *Ambiente de execução → Executar tudo*.

**Localmente:**

```bash
pip install -r requirements.txt
jupyter notebook Atividade1_MLP_RBF.ipynb
```

Execute as células em ordem. Com as sementes fixas, os resultados são reproduzíveis. A célula do teste de robustez leva cerca de 1 a 2 minutos.
