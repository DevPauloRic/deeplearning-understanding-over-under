# Atividade: Demonstração de Overfitting e Underfitting em Redes Neurais

Este projeto demonstra conceitos de overfitting, underfitting e técnicas de regularização em redes neurais usando o dataset Fashion MNIST.

## Descrição

O notebook tividade_overfitting.ipynb implementa três modelos de redes neurais para classificar imagens do dataset Fashion MNIST:

- **Modelo Underfitting**: Rede simples com poucas neurônios, incapaz de capturar a complexidade dos dados.
- **Modelo Overfitting**: Rede complexa treinada por muitas épocas, que memoriza os dados de treino mas falha na generalização.
- **Modelo Regularizado**: Rede complexa com técnicas de regularização (Dropout e Early Stopping) para melhorar a generalização.

## Requisitos

- Python 3.x
- TensorFlow
- Matplotlib
- NumPy

Instale as dependências com:
`
pip install -r requeriments.txt
`

## Como Executar

1. Ative o ambiente virtual (se aplicável):
   `
   venv\Scripts\activate  # Windows
   `

2. Abra o notebook no Jupyter:
   `
   jupyter notebook atividade_overfitting.ipynb
   `

3. Execute todas as células sequencialmente.

## Modelos

### model_under
- Arquitetura: Flatten -> Dense(5, relu) -> Dense(10, softmax)
- Épocas: 5
- Demonstra underfitting devido à simplicidade excessiva.

### model_over
- Arquitetura: Flatten -> Dense(512, relu) x3 -> Dense(10, softmax)
- Épocas: 20
- Demonstra overfitting devido à complexidade e treinamento prolongado.

### model_reg
- Arquitetura: Flatten -> Dense(512, relu) -> Dropout(0.3) -> Dense(512, relu) -> Dropout(0.3) -> Dense(10, softmax)
- Épocas: Até 20 (com Early Stopping)
- Usa Dropout para reduzir overfitting e Early Stopping para interromper o treinamento quando a validação para de melhorar.

## Resultados

- **Underfitting**: Acurácia baixa em treino e validação.
- **Overfitting**: Acurácia alta em treino, mas baixa em validação.
- **Regularização**: Melhor equilíbrio entre treino e validação, com melhor generalização.

Os gráficos mostram a evolução da acurácia ao longo das épocas para cada modelo.

## Respostas às Questões

Qual modelo apresentou underfitting?  
O modelo model_under (com apenas 5 neurônios na camada oculta), pois é muito simples e não consegue capturar a complexidade dos dados.

Qual modelo apresentou overfitting?  
O modelo model_over (com 3 camadas ocultas de 512 neurônios cada, treinado por 20 épocas), pois apresenta alta acurácia no treino, mas a acurácia na validação estagna ou diminui, indicando que o modelo memorizou os dados de treino em vez de generalizar.

O Dropout ajudou? Como?  
Sim, o Dropout ajudou a reduzir o overfitting. Ele foi aplicado nas camadas do model_reg com taxa de 0.3, desativando aleatoriamente neurônios durante o treino, o que força o modelo a aprender representações mais robustas e menos dependentes de neurônios específicos, melhorando a generalização para dados não vistos.

O EarlyStopping interrompeu o treinamento em qual momento?  
O EarlyStopping monitorou a al_loss com paciência de 3 épocas. Ele interrompeu o treinamento quando a perda na validação parou de melhorar por 3 épocas consecutivas, evitando que o modelo continuasse treinando desnecessariamente e potencialmente piorasse a generalização.

Qual modelo apresentou melhor generalização?  
O modelo model_reg (com Dropout e EarlyStopping), pois as técnicas de regularização impediram o overfitting, resultando em melhor desempenho consistente entre treino e validação.
