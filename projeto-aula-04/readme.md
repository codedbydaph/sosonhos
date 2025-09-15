Passo 2 – Usar Flexbox no menu ou em uma lista

Nós optamos por utilizar justify-content: center; no menu de navegação, pois as opções space-between ou space-around não correspondiam à estética desejada para o site. Como o valor center já é autoexplicativo, ele centraliza todos os elementos da lista. Para controlar o espaçamento entre eles, utilizamos a propriedade gap. Essa mudança está presente na linha 68 até 74 da nossa lista presente na nav bar.

Passo 3 – Criar estrutura principal com Grid // Passo 4 – Deixar o layout responsivo

Na aba Sobre, aplicamos display: grid; na classe .s-all, que funciona como contêiner das colunas. A propriedade grid-template-columns foi utilizada para organizar os elementos de forma responsiva, mantendo o formato desejado em diferentes tamanhos de tela.
Dentro da tag main, criamos a classe .s-container, onde aplicamos margin: 0 auto; para centralizar o conteúdo, max-width: 1200px; para limitar a largura máxima em telas grandes e width: 90%; para ajustar proporcionalmente em telas menores. Assim, todo o layout se adapta de forma responsiva. Além da aba Sobre, a aba produtos e a home ficaram com um layout responsivo que se adapta a difentes tamanhos, se enquadradam aos tamanhos de Celulares e de Tablets.

Passo 5 – Combinar Flexbox + Grid

Combinamos a Flexbox + o Grid no main da aba de Produtos, aonde tem a tabela com os produtos, descrição e seus respectivos valores. Dentro do CSS na classe "tabelao" apenas substituimos no justify-content o atributo center por space-arround e adicionamos para manter um layout mais responsivo na classe "tabela" outro justify-content com o atributo space-arround. No aquivo CSS está localizado nas Linhas 244 a 257


Passo 6 – Testar casos rápidos
    
    1. Centralizar um botão:
    
    Na aba Home, dentro da div .botoes (trecho localizado no arquivo style.css entre as linhas 136 e 142), aplicamos display: flex; para organizar os elementos em linha. Utilizamos justify-content: left; para alinhá-los à esquerda e align-items: center; para centralizá-los verticalmente. Além disso, definimos gap: 1.5rem; para o espaçamento entre os itens e height: 5rem; para padronizar a altura do contêiner. 

    2. Galeria com Grid:

    Ainda na aba Home, temos um ranking de sonhos composto por 3 imagens e alguns elementos complementares. Para estruturar essa seção, optamos por utilizar display: flex; com flex-direction: row;, em vez de grid e grid-template-columns. Dessa forma, os itens ficam organizados em linha. Além disso, aplicamos gap: 2rem; para definir o espaçamento uniforme entre os elementos.
    
        