# 🎨 Meu Primeiro Mergulho no Processamento de Imagens!

E aí, galera! Saca só o que eu aprontei por aqui: um projetinho onde eu transformo imagens coloridas em preto e branco. Mas não é só isso! A grande sacada é que eu **fiz toda a lógica da transformação dos pixels na mão**, sem usar aquelas bibliotecas famosas de processamento de imagem.

Por que fazer isso? Pra entender de verdade como as coisas funcionam por baixo do capô! A `Pillow` (que é ótima!) só me ajudou a abrir a imagem e a mostrar o resultado final.

## O Que Eu Aprendi:

1.  **De Colorido para Cinza:** Peguei cada pixel RGB e calculei um valor único de cinza pra ele, usando essa fórmula aqui:
    $L = 0.299 \times R + 0.587 \times G + 0.114 \times B$
    Simples, né? Mas faz toda a diferença!

2.  **De Cinza para P&B (Binarização):** Depois, para deixar a imagem só em preto e branco, eu escolhi um "limiar". Tudo que era mais escuro que esse limite virou preto, e o resto, branco. É tipo um "sim ou não" para cada pixel!

## Como Rodar:

Curtiu? Pra testar é fácil:

1.  Joga a `14.jpg` na mesma pasta do código (ou faz o upload no Colab).
2.  Se não tiver, `pip install Pillow`.
3.  Executa o script!

Você vai ver a imagem original, a versão em tons de cinza e, claro, a minha obra em preto e branco!

Foi uma baita experiência de aprendizado. Espero que curtam! 😉