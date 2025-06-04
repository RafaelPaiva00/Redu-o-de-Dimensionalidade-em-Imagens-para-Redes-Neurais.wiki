# 🎨 Processamento Básico de Imagens: Minha Aventura em Tons de Cinza e Binarização!

E aí, pessoal! Sejam bem-vindos ao meu cantinho no GitHub onde estou explorando o fascinante mundo do processamento de imagens. Neste projeto, mergulhei fundo para entender como transformamos uma imagem colorida em algo que nossos computadores podem "ver" e analisar de forma mais simples: primeiro em tons de cinza, e depois em preto e branco puro (binarização).

O mais legal aqui é que eu **desenvolvi a lógica principal dessas transformações do zero**, sem depender de bibliotecas superpoderosas como `OpenCV` ou a própria `Pillow` para as etapas cruciais de cálculo de pixels. Isso me permitiu ter um controle total e entender cada etapa do algoritmo por dentro. A `Pillow` está presente, sim, mas apenas para a parte de carregar a imagem e, claro, mostrar o resultado final das minhas transformações! 😉

## ✨ Os Conceitos que Explorei

### 1. Virando a Imagem em Tons de Cinza (Grayscale)

Sabe quando uma foto colorida perde todas as cores e vira só cinza? É exatamente isso! Uma imagem colorida é feita de Vermelho (R), Verde (G) e Azul (B) – o famoso RGB. Para transformá-la em tons de cinza, eu precisei converter esses três valores em um só, que representasse a "luminosidade" daquele ponto. A fórmula que usei, e que é bem comum por aí, é essa:

$L = 0.299 \times R + 0.587 \times G + 0.114 \times B$

Onde $L$ é o novo valor de "cinza" (entre 0 e 255), e $R$, $G$, $B$ são as intensidades originais das cores.

### 2. Binarização: O Mundo em Preto e Branco!

Depois de ter a imagem em tons de cinza, o próximo passo foi simplificar ainda mais: transformá-la em pura arte em preto e branco! Para isso, eu defini um **limiar (threshold)**. É como uma régua:

* Se o valor de cinza de um pixel for **abaixo** do meu limiar, ele vira **PRETO (0)**.
* Se for **igual ou acima** do limiar, ele vira **BRANCO (255)**.

Escolher o limiar certo é super importante! Ele decide o que vai ser preto e o que vai ser branco, e pode mudar bastante o resultado final.

## 📁 Como o Projeto Está Organizado

O coração deste código são as funções Python que trabalham diretamente com as "matrizes de pixels" (pense nelas como grandes tabelas de números que representam a imagem).

* `converter_para_tons_de_cinza(imagem_colorida_pixels)`: Essa função recebe a imagem colorida pixel por pixel e me devolve a mesma imagem, mas agora com cada pixel em seu tom de cinza correspondente.
* `binarizar_imagem(imagem_cinza_pixels, limiar)`: Com a imagem já em tons de cinza, essa função aplica o limiar que eu defini e me entrega a versão final em preto e branco.

A parte principal do script (o `main` do programa) cuida de:
1.  Abrir a minha imagem de teste (`14.jpg`).
2.  Pegar os dados de cada pixel e passá-los para as minhas funções.
3.  Receber o resultado das minhas funções.
4.  E o mais gratificante: exibir as imagens (a original, a em tons de cinza e a binarizada) direto no ambiente de execução (como o Google Colab, que usei bastante!).

## 🚀 Como Rodar o Código

Quer ver como funciona? É bem simples!

1.  Primeiro, **faça o upload** da imagem `14.jpg` para o mesmo local onde você vai rodar o script (ou para o seu ambiente Colab).
2.  Se ainda não tiver, **instale a biblioteca `Pillow`**:
    ```bash
    pip install Pillow
    ```
3.  Agora é só **executar o script Python**!

E pronto! As três versões da imagem (original, cinza e P&B) vão aparecer para você.

Espero que gostem e que sirva de inspiração para explorar mais esse campo incrível! Se tiverem dúvidas ou sugestões, fiquem à vontade para entrar em contato ou abrir uma issue! 😉