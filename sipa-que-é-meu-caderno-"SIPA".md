 Aula 1 (19/04/2023)
Imprimir Mensagens no Terminal
Mensagens e outras informações podem ser exibidas no terminal utilizando a função print()

print("Olá Mundo!")

Após essa função, a mensagem é exibida na tela. Até onde meu conhecimento se estende, não é possível modificar a saída após ela ser exibida.

Aula 2 (24/04/2023)
Consultar versão do Python pelo terminal
Para consultar a atual versão instalada do interpretador Python, deve-se abrir o terminal e digitar o seguinte comando:

python --version

A atual versão do interpretador será exibida caso exista. Caso não seja encontrada nenhuma versão, uma mensagem de erro será apresentada.

Executar código Python pelo terminal
Para executar código Python pelo terminal, é necessário inserir o seguinte comando:

python

Ao executar esse comando, uma espécie de "editor" será aberta no terminal e, por lá, poderá ser digitado código Python. Como o Python é uma linguagem interpretada, o código fonte é convertido em código máquina em tempo real, sendo assim, cada linha é executada logo após escrita, bastando apenas apertar um ENTER.

Funciona da mesma forma em casos onde se é necessário utilizar semânticas que requeiram mais de uma linha, como por exemplos nas estruturas if e while. Ao clicar em ENTER, no entanto, uma nova linha, com um indicador diferente aparece e, no lugar, deve-se digitar os elementos dentro dessa estrutura, utilizando do TAB para manter a organização. Quando o código contido na estrutura estiver pronto, basta apenas pressionar ENTER mais uma vez, e o código digitado até ali será executado.

Executar arquivo de código Python
Para executar um código já pronto escrito em Python utilizando o terminal, é necessário definir o caminho do arquivo no terminal. Utilizando o Prompt de Comando (ou CMD), utiliza-se principalmente dois comandos:

dir para exibir as pastas e arquivos da pasta atual

cd para mover-se a determinada pasta dentro do diretório atual

Quando dentro do diretório onde se encontra o arquivo de código Python, utiliza-se o comando python, seguido pelo nome do arquivo. Tendo isso em mente, o comando completo ficaria assim:

python arquivo.py

Após esse comando, o arquivo de código seria interpretado e o programa, executado.

Comandos de entrada Python
Para receber dados do teclado em um programa escrito em Python, utiliza-se a função input(), alocando-a a uma variável. Dessa maneira, uma variável que armazena os dados inseridos por um usuário ficaria assim:

num1 = input()

Também é possível adicionar uma mensagem antes do usuário, de fato, digitar as informações requisitadas. Para isso, escreve-se a mensagem que se deseja exibir dentro da função input(). Ficaria da seguinte forma:

num1 = input("Primeiro número: ")

Quando se é necessário somar duas variáveis que armazenam a entrada do usuário, é necessário o uso de casting (também conhecido como conversão de valores), que especifica o tipo da variável. Quando não se utiliza dessa prática, as variáveis são tidas como do tipo string e, ao invés de serem somadas, elas são concatenadas. Existem algumas formas de se realizar casting:

Na forma abaixo, utiliza-se da alocação dos valores convertidos em variáveis diferentes. Assim, as variáveis que armazenam a entrada não sofrem alteração em seus valores.

x = int(num1)

Da outra forma, utiliza-se da conversão diretamente na variável que armazena a entrada de dados. Normalmente, utiliza-se dessa forma.

num1 = int(input("Primeiro número: "))

Dessa maneira, é possível realizar cálculos com os dados inseridos, uma vez que foram convertidos de string para int

Aula 3 (24/04/2023)
Exercício 1: Multiplicação de dois valores
Durante a aula foi proposta uma atividade em que fosse possível, por meio de um código Python, multiplicar dois valores, ambos inseridos pelo usuário, e exibir seu resultado na tela. Para a resolução desse problema, escrevi um código com título [multiplication.py](https://github.com/PortalSoap/anotacoes-python/blob/main/multiplication.py), que pode ser encontrado clicando no link citado ou, alternativamente, na página principal deste repositório.

Exercício 2: Verificação de maioridade
Também foi proposta uma atividade em que fosse possível, por meio de um código Python, verificar a maioridade do usuário, com base na idade que inserida pelo mesmo, e exibir na tela se o usuário é maior de idade ou não. Para a resolução desse problema, escrevi um outro código, com título [majority-verifier.py](https://github.com/PortalSoap/anotacoes-python/blob/main/majority-verifier.py), que pode ser encontrado clicando no link citado, ou alternativamente, na página inicial desse repositório.

Introdução ao Ren'Py Game Engine
O Ren'Py é uma game engine, um software contendo bibliotecas de código capazes de criar um jogo do gênero "visual novel". A linguagem utilizada pela game engine é o Python, muito por conta de sua facilidade de aprendizado.

Depois de realizar a instalação do software, cria-se um projeto de jogo. A interface do editor é intuitiva e de fácil aprendizado. Com apenas alguns minutos, é possível criar um projeto básico, pronto para desenvolvimento. Após a criação do projeto, é necessário utilizar uma IDE para editar os códigos criados na pasta do projeto. Durante as aulas, foi utilizado o Visual Studio Code, em sua versão para Windows. Os códigos necessários para o projeto estão contidos na pasta game.

Criação de personagens e falas em Ren'Py
Para criar uma variável de personagem, utiliza-se a função define, seguida pelo nome de variável.

define personagemA

Para nomear este personagem, atribui-se a função Character() usando uma string contendo o nome como argumento.

define personagemA = Character("Nome do Personagem")

As funções apresentadas são funções externas, adicionadas por meio de uma biblioteca instalada junto com o editor Ren'Py. Sem as bibliotecas necessárias, o interpretador não consegue converter os códigos para código máquina.

Para fazer com que um personagem diga algo, é necessário usar sua variável de personagem, seguido pela frase que se deseja exibir, como no exemplo a seguir.

personagemA "Olá mundo!"

Também é possível exibir uma fala sem um personagem que cumpra o papel de orador. Para isso, basta adicionar uma linha contendo o texto desejado a se exibir entre aspas.

"olá mundo!"

Esses foram as funções que aprendemos hoje. Elas são fundamentais para a criação de uma visual novel usando Ren'Py.

Aula 4 (26/04/2023)
Exercício 3: Questionário Ren'Py
1. O que é Ren'Py?

Reposta: Ren'Py é uma game engine capaz de criar jogos "visual novel", um gênero de jogo.

2. Como fazemos para instalar e criar um novo jogo usando Ren'Py?

Reposta: Para realizar a instalação do Ren'py, é necessário acessar o [site oficial da game engine](https://www.renpy.org/) e realizar o processo de download e extração do software e então, será possível criar um novo projeto através do editor instalado.

3. Qual o comando para criar um novo personagem?

Reposta: Utilizando a função define, é possível criar uma variável de personagem e definir um nome para ele, utilizando a função Character().

4. Como exibir a fala do personagem?

Reposta: Para exibir a fala do personagem, é necessário utilizar a variável do personagem desejado, seguido da frase que será exibida pelo mesmo.

Alterar visibilidade de componentes visuais usando Ren'Py
Tanto para alterar planos de fundos e sprites de personagens, é necessário, antes, adicioná-los a pasta images, onde poderão ser acessados facilmente pelos arquivos de código.

Para definir um plano de fundo, utiliza-se a função scene, seguida pelo nome dado a imagem, ocultando a extensão de seu nome de arquivo.

scene plano-de-fundo

Para definir um sprite de personagem, utiliza-se a função show, também seguida pelo nome dado a imagem, ocultado a extensão de seu nome de arquivo.

show sprite-de-personagem

Para ocultar um sprite da tela, utiliza-se a função hide, com o nome do arquivo de imagem desejado.

hide sprite-de-personagem

É importante ressaltar que, para exibir outro personagem da maneira correta, é necessário ocultar os outros personagens que também utilizam do espaço de tela. Basicamente, apenas pode haver um personagem ativo por vez na tela.

Aula 5 (27/04/2023)
Adição de sistema de escolhas usando Ren'Py
Apenas com essas funções já é possível criar diálogos entre personagens, mas ainda não torna o projeto um jogo, uma vez que não existe interação do usuário a não ser clicar na tela para avançar as cenas. Para aprimorar o projeto e torná-lo jogável, deve-se adicionar mais funcionalidades.

Para adicionar a funcionalidade de escolhas ao jogador e oferecer a ele uma experiência adaptável a suas escolhas, deve-se utilizar a estrutura menu. A estrutura menu é composta por dois componentes principais: jump e label. A função jump tem por função redirecionar a narrativa para um conjunto determinado de cenas caso dada escolha seja tomada. Ela redireciona a execução para a estrutura label, que é seguida pelo nome do conjunto de cenas programado. Dentro da estrutura label, é especificado os eventos a ocorrerem naquele cenário e, logo após se encerrarem os eventos desse cenário, a execução é lançada para fora da estrutura menu e o andamento da história ocorre.

menu:
     "Escolha A":
         jump sceneryA
         label sceneryA:
             personagemA "A escolha A, é sem dúvidas, uma boa opção."

     "Escolha B":
         jump sceneryB
         label sceneryB:
             personagemA "A escolha B também é ótima, mas prefiro a escolha A."
É recomendado desenvolver a estrutura label logo abaixo do comando jump, tanto para manter a organização do código quanto para prevenir possíveis problemas causados por identação e outros artifícios.

Aula 6 (28/04/2023)
Exercício 4: Questionário sobre menu interativo em Ren'Py
1. Descreva como criar um menu interativo na engine Ren'Py, mostrando um exemplo de código.

Resposta: Para criar um menu interativo na engine escolhida, é necessário utilizar a estrutura anteriormente descrita, a estrutura menu. Seus componentes devem ser adicionados em ordem correta, para evitar complicações no código. O exemplo anterior é um exemplo ideal para mostrar como a estrutura citada funciona.