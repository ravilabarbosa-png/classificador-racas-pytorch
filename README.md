# Classificador de raças de cães e gatos com PyTorch

Reconhece 37 raças em fotos usando *transfer learning*.

## Dados
[Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/), baixado pela cópia do fast.ai.
Treino: 2.944 imagens. Validação: 736. Teste: 3.669.

## Método
ResNet18 pré-treinada, com as camadas congeladas. Apenas a última camada foi treinada, por 5 épocas (otimizador Adam, taxa de aprendizado 0,001, lotes de 32).

## Resultados
- Acurácia no teste: **88,4%**
- Acurácia na validação na última época: 90,6%

![Acurácia na validação](acuracia_validacao.png)
![Exemplos de previsões](exemplos.png)

| Raça real | Prevista como | Vezes |
|---|---|---|
| American Pit Bull Terrier | Staffordshire Bull Terrier | 39 |
| Bengal | Egyptian Mau | 20 |
| British Shorthair | Russian Blue | 18 |
| Staffordshire Bull Terrier | American Pit Bull Terrier | 16 |
| Birman | Ragdoll | 15 |

## Limitações e próximos passos
- As confusões mais comuns são entre raças de aparência parecida.
- Testar o ajuste fino (*fine-tuning*) das últimas camadas e o aumento de dados.

## Como executar
Abra o notebook no Google Colab, ative a GPU e execute as células em ordem.

## Uso de IA
Projeto desenvolvido com apoio do Claude (IA, Anthropic).
