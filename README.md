# Classificação de imagens: Fumante x Não fumante

## 1. Descrição do projeto

Este projeto foi desenvolvido como uma atividade de Machine Learning utilizando o Google Teachable Machine.

O objetivo é criar um modelo de visão computacional capaz de classificar imagens em duas classes:

- **Fumante**
- **Não fumante**

O modelo foi treinado com imagens coletadas para esta atividade e depois testado com imagens novas, diferentes das utilizadas no treinamento.

> **Observação:** este é um projeto educacional. A classificação representa apenas o que o modelo visual aprendeu a reconhecer nas imagens e não deve ser interpretada como uma forma confiável de determinar se uma pessoa fuma ou não na vida real.

## 2. Ferramenta utilizada

- Google Teachable Machine
- Projeto: **Image Project**
- Tipo de modelo: classificação de imagens
- Classes: **Fumante** e **Não fumante**

## 3. Origem dos dados

Os dados foram **gravados/coletados pelo próprio autor utilizando a webcam no Teachable Machine**.

Foram utilizados exemplos das duas classes, buscando variar posição, distância, iluminação e enquadramento para aumentar a diversidade do conjunto de treinamento.

**Quantidade de exemplos:**
- Fumante: 358
- Não fumante: 358

## 4. Treinamento

O modelo foi treinado diretamente no Google Teachable Machine.

Durante o treinamento, foram utilizadas as duas classes:
- Fumante
- Não fumante

Depois do treinamento, o modelo foi testado com imagens que não faziam parte dos exemplos utilizados durante o treinamento.

## 5. Link do modelo exportado

**Teachable Machine / TensorFlow.js:**

https://teachablemachine.withgoogle.com/models/O2ZxDmz10/

## 6. Aplicação

A aplicação web utiliza o modelo exportado do Teachable Machine para acessar a câmera do computador e apresentar a classe prevista pelo modelo, juntamente com a porcentagem de confiança.

### Como executar

1. Substitua `SEU_LINK_DO_MODELO` no arquivo `index.html` pelo link do seu modelo exportado.
2. Abra a pasta do projeto em um servidor local ou publique-a no GitHub Pages.
3. Permita o acesso à câmera quando solicitado.
4. Observe a previsão realizada pelo modelo.

## 7. Código-fonte

O código principal está no arquivo `index.html`.

A aplicação utiliza:
- HTML
- JavaScript
- TensorFlow.js
- Biblioteca de imagem do Teachable Machine

## 8. Evidências

As evidências da atividade devem ser adicionadas nesta pasta:

- `evidencias/treinamento.png` — print do painel de treinamento.
- `evidencias/teste.png` — print do modelo realizando uma classificação.
- `evidencias/video.mp4` — vídeo demonstrando a aplicação funcionando.

## 9. Resultados dos testes

Foram realizados testes com imagens novas para verificar se o modelo conseguia diferenciar as duas classes.

**Resultado observado:**
- Fumante: Conseguiu identificar sem muitos problemas
- Não fumante: Também conseguiu identificar sem muitos problemas

## 10. Reflexão

O modelo apresentou alguns erros durante os testes. Isso pode ter acontecido porque a quantidade de exemplos ainda é limitada e porque fatores como iluminação, posição da pessoa, distância da câmera, enquadramento e fundo podem influenciar a classificação. Além disso, o modelo aprende padrões visuais presentes nas imagens de treinamento, podendo ter dificuldade quando encontra situações diferentes. Para melhorar o resultado, seria interessante aumentar a quantidade e a variedade dos exemplos de cada classe.

## 11. Estrutura do projeto

```text
projeto-fumante-nao-fumante/
├── index.html
├── README.md
└── evidencias/
    ├── treinamento.png
    ├── teste.png
    └── video.mp4
```

## 12. Entrega

O repositório do GitHub deve conter:
- README.md
- Código-fonte da aplicação
- Link do modelo exportado
- Prints do treinamento e dos testes
- Vídeo demonstrando o funcionamento
- Reflexão sobre os resultados
