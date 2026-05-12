# Projeto de Transfer Learning com Cats vs Dogs

## Descrição
Este projeto teve como objetivo aplicar a técnica de Transfer Learning utilizando Deep Learning em Python no Google Colab.

Foi utilizado o dataset Cats vs Dogs, contendo imagens de gatos e cachorros para classificação automática das imagens.

## Objetivo
O modelo foi treinado para identificar corretamente se a imagem enviada pertence à classe "gato" ou "cachorro".

## Desenvolvimento
Para o desenvolvimento do projeto, foi utilizada uma rede pré-treinada MobileNetV2, aproveitando pesos já treinados na base ImageNet.

As camadas convolucionais da rede foram reutilizadas e apenas as camadas finais foram ajustadas para o novo problema de classificação.

O dataset foi dividido em:
- Treinamento
- Validação
- Teste

Também foram aplicadas técnicas de aumento de dados (Data Augmentation) para melhorar a capacidade de generalização do modelo.

## Resultados
O modelo apresentou boa capacidade de classificação, alcançando aproximadamente 95% de acurácia durante os testes.

## Conclusão
O Transfer Learning demonstrou ser uma técnica eficiente para problemas de classificação de imagens, reduzindo o tempo de treinamento e melhorando os resultados mesmo com uma base de dados relativamente pequena.
