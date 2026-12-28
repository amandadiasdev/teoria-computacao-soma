# Quatro formas de fazer uma soma

![A soma 2 + 1 escrita em quatro modelos: Máquina de Turing, Funções de Kleene, Cálculo Lambda e Programas.](docs/imagens/capa.png)

**Trabalho de disciplina:** trabalho final de Teoria da Computação (AL0349), Unipampa, campus Alegrete, 2026/2. Feito por Amanda Dias, com o Prof. Dr. Paulo Silas Severo de Souza.

Páginas interativas que resolvem a mesma conta, 2 + 1 = 3, em quatro modelos de computação. Cada página avança um passo por vez e mostra o que mudou.

**[Abrir as páginas no navegador](https://amandadiasdev.github.io/teoria-computacao-soma/)**

## O que o projeto faz

| Página                                                                                             | O que dá para fazer                                                        |
| :------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------- |
| [Máquina de Turing](https://amandadiasdev.github.io/teoria-computacao-soma/mt.html)                | Digitar uma soma em unário e acompanhar a fita, o diagrama e a regra usada |
| [Funções Recursivas de Kleene](https://amandadiasdev.github.io/teoria-computacao-soma/kleene.html) | Montar `soma(x, y)` descendo até o caso base e subindo com os valores      |
| [Cálculo Lambda](https://amandadiasdev.github.io/teoria-computacao-soma/lambda.html)               | Escrever um termo e reduzi-lo em ordem normal, linha por linha             |
| [Programas](https://amandadiasdev.github.io/teoria-computacao-soma/programas.html)                 | Comparar as versões monolítica, iterativa e recursiva com teste de mesa    |
| [Glossário](https://amandadiasdev.github.io/teoria-computacao-soma/glossario.html)                 | Buscar os termos usados nas quatro páginas                                 |
| [Questões de marcar](https://amandadiasdev.github.io/teoria-computacao-soma/questoes.html)         | Responder vinte questões, cinco por modelo, com correção na hora           |

### Máquina de Turing

Em unário, o número 2 é escrito como `11` e o 1 como `1`. A máquina troca o `+` por `1`, vai até o fim da fita e apaga o `1` que sobrou.

![Simulador no segundo passo da entrada 11+1, com a fita, os botões e o diagrama com o estado q1 em destaque.](docs/imagens/maquina-de-turing.png)

O botão "Reconhece" acrescenta uma regra que faz a máquina andar para sempre quando a entrada não tem `+`. Com ele dá para ver a diferença entre decidir e reconhecer uma linguagem.

### Cálculo Lambda

O numeral 3 é uma função que aplica `f` três vezes a `x`. A página reduz `SOMA 2 1` até chegar a esse formato.

![Redução de SOMA 2 1 em nove passos, terminando no numeral 3.](docs/imagens/calculo-lambda.png)

## Como rodar

As páginas usam HTML, CSS e JavaScript, sem instalação. Baixe o repositório e abra `index.html` no navegador:

```bash
git clone https://github.com/amandadiasdev/teoria-computacao-soma.git
```

As fontes vêm do Google Fonts. Sem internet, o navegador usa as fontes do sistema.

## Estrutura

| Arquivo          | Função                                      |
| :--------------- | :------------------------------------------ |
| `index.html`     | Página inicial, com os links para as outras |
| `mt.html`        | Simulador da Máquina de Turing              |
| `kleene.html`    | Montador da soma por recursão primitiva     |
| `lambda.html`    | Redutor de termos do Cálculo Lambda         |
| `programas.html` | Executor dos três programas                 |
| `glossario.html` | Termos e notação, com busca                 |
| `questoes.html`  | Vinte questões com placar                   |
| `estilo.css`     | Estilo comum, com uma cor para cada modelo  |

## Fontes

Texto-Aulas 16 a 19 de Teoria da Computação (AL0349), do Prof. Dr. Paulo Silas Severo de Souza, Unipampa, 2026/2.

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
