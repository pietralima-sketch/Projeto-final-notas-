# Projeto-final-notas-
Período: 01/12/2026 a 04/12/2026.

html: 1. Comandos básicos do HTML

- <!DOCTYPE html> — informa ao navegador que o documento utiliza HTML5.
- <html> — inicia o documento HTML.
- <head> — contém as informações do site.
- <meta charset="UTF-8"> — permite utilizar acentos e caracteres especiais.
- <title> — define o título que aparece na aba do navegador.
- <link rel="stylesheet" href="style.css"> — conecta o arquivo CSS ao HTML.
- <script src="script.js" defer></script> — conecta o arquivo JavaScript ao HTML.
- <body> — contém todo o conteúdo visível do site.

2. Comandos para o formulário de estudantes

- <form> — cria o formulário para cadastrar estudantes.
- <input> — cria os campos para digitar o nome, a nota e a matéria.
- id — identifica cada elemento para que o JavaScript consiga encontrá-lo.
- placeholder — mostra uma mensagem dentro do campo, como "Nome do estudante".
- required — torna o preenchimento do campo obrigatório.
- <button> — cria os botões Adicionar e Cancelar.

3. Comandos para a tabela de notas

- <table> — cria a tabela de estudantes.
- <thead> — define o cabeçalho da tabela.
- <tr> — cria uma linha da tabela.
- <th> — define o título de uma coluna.
- <tbody> — contém os estudantes cadastrados.
- <td> — representa uma célula com os dados do estudante.

4. Comandos para mostrar a média

- <section> — organiza uma parte do conteúdo do site.
- <h1> — define o título principal, como "Avaliações".
- <h2> — define títulos de seções, como "Cálculo Escolar".
- <p> — cria um parágrafo.
- <span> — permite destacar a média em uma parte do texto.

5. Comandos importantes para conectar ao JavaScript

Os elementos precisam ter os seguintes IDs:
- id="nome" — campo do nome do estudante.
- id="nota" — campo da nota.
- id="curso" — campo da matéria.
- id="adicionar" — botão para adicionar ou editar. 
- id="cancelar" — botão para cancelar.
- id="tabelaNotas" — local onde os estudantes aparecem.
- id="media" — local onde aparece a média das notas.

2.1 Comandos básicos do CSS

- * — seleciona todos os elementos do site.
- body — estiliza o corpo da página.
- margin — define o espaçamento externo.
- padding — define o espaçamento interno.
- background-color — define a cor de fundo.
- color — define a cor do texto.
- font-family — define o tipo de fonte.
- font-size — define o tamanho da fonte.
- text-align — define o alinhamento do texto.

2. Comandos para organizar o site

- display: flex — organiza os elementos de forma flexível.
- display: grid — organiza os elementos em linhas e colunas.
- justify-content — alinha os elementos horizontalmente.
- align-items — alinha os elementos verticalmente.
- flex-direction — define a direção dos elementos.
- gap — define o espaço entre os elementos.
- width — define a largura.
- height — define a altura.
- max-width — define a largura máxima.
- min-height — define a altura mínima.

3. Comandos para o formulário

- input — estiliza os campos de entrada.
- border — define a borda dos campos.
- border-radius — arredonda os cantos dos campos.
- outline — controla o contorno que aparece ao selecionar um campo.
- box-shadow — adiciona sombra aos elementos.
- transition — cria uma transição suave entre estilos.
- :focus — estiliza o campo quando ele está selecionado.

4. Comandos para os botões

- button — estiliza os botões.
- background-color — define a cor do botão.
- cursor: pointer — mostra que o elemento pode ser clicado.
- :hover — define o estilo quando o mouse passa sobre o botão.
- :active — define o estilo quando o botão está sendo pressionado.
- opacity — controla a transparência.
- transform — permite movimentar ou modificar o tamanho do elemento.

5. Comandos para a tabela de notas

- table — estiliza a tabela.
- border-collapse — junta as bordas das células.
- thead — estiliza o cabeçalho da tabela.
- tbody — estiliza o corpo da tabela.
- tr — estiliza as linhas.
- th — estiliza os títulos das colunas.
- td — estiliza as células com os dados.
- border — define as bordas da tabela.
- padding — define o espaçamento interno das células.
- :nth-child() — seleciona elementos de acordo com sua posição.

6. Comandos para a média escolar

- .media — estiliza a área da média.
- font-weight — define a espessura da fonte.
- font-size — define o tamanho do texto.
- text-align — alinha o texto.
- margin-top — define o espaço acima da média.

7. Comandos para deixar o site responsivo

- @media — aplica estilos dependendo do tamanho da tela.
- max-width — limita a largura dos elementos.
- width: 100% — permite que o elemento ocupe toda a largura disponível.
- overflow-x: auto — permite rolagem horizontal quando a tabela não cabe na tela.
- box-sizing: border-box — inclui bordas e espaçamentos no cálculo da largura e altura.

8. Organização do arquivo CSS

1. Estilos gerais do site.
2. Estilos do cabeçalho.
3. Estilos do formulário.
4. Estilos dos campos de entrada.
5. Estilos dos botões Adicionar e Cancelar.
6. Estilos da tabela de notas.
7. Estilos dos botões Editar e Excluir.
8. Estilos da média escolar.
9. Estilos responsivos para celular.

3.1 Comandos básicos do JavaScript

- let — cria uma variável cujo valor pode ser alterado.
- const — cria uma variável cujo valor não será reatribuído.
- console.log() — mostra informações no console do navegador.
- alert() — mostra uma mensagem de aviso.
- confirm() — mostra uma mensagem de confirmação.
- prompt() — permite que o usuário digite uma informação.
- function — cria uma função para executar determinada tarefa.
- return — retorna um valor de uma função.

2. Comandos para selecionar elementos do HTML

- document.getElementById() — seleciona um elemento pelo seu ID.
- document.querySelector() — seleciona o primeiro elemento que corresponde a um seletor CSS.
- document.querySelectorAll() — seleciona vários elementos.
- .value — obtém ou altera o valor de um campo de entrada.
- .textContent — obtém ou altera o texto de um elemento.
- .innerHTML — permite acessar ou modificar o conteúdo HTML de um elemento.

3. Comandos para adicionar estudantes

- addEventListener() — identifica quando um evento acontece, como um clique.
- click — evento acionado quando o usuário clica em um elemento.
- trim() — remove espaços desnecessários do início e do final de um texto.
- push() — adiciona um novo elemento ao final de um array.
- createElement() — cria um novo elemento HTML.
- appendChild() — adiciona um elemento dentro de outro.
- innerHTML — permite inserir conteúdo HTML na tabela.

4. Comandos para editar e excluir estudantes
- find() — procura um estudante específico dentro do array.
- map() — percorre o array e permite modificar os dados.
- filter() — filtra os estudantes e permite excluir um registro.
- onclick — define uma ação para quando um elemento é clicado.
- Date.now() — gera um número baseado no horário atual, útil para criar identificadores.

5. Comandos para calcular a média das notas
- forEach() — percorre todos os estudantes cadastrados.
- += — soma um valor a uma variável.
- / — realiza uma divisão.
- length — informa a quantidade de elementos de um array.
- toFixed() — define a quantidade de casas decimais de um número.
- Number() — transforma um valor em número.
- isNaN() — verifica se um valor não é um número válido.

6. Comandos para validar o formulário

- if — verifica uma condição.
- else — executa um código quando a condição anterior não é verdadeira.
- return — interrompe a execução de uma função.
- preventDefault() — impede o comportamento padrão de um evento, como o envio automático de um formulário.
- === — compara dois valores.
- !== — verifica se dois valores são diferentes.
- && — verifica se duas condições são verdadeiras.
- || — verifica se pelo menos uma condição é verdadeira.

7. Comandos para usar o localStorage

- localStorage.setItem() — salva uma informação no navegador.
- localStorage.getItem() — recupera uma informação salva.
- localStorage.removeItem() — remove uma informação específica.
- localStorage.clear() — apaga todas as informações armazenadas nesse local.
- JSON.stringify() — transforma um objeto ou array em texto.
- JSON.parse() — transforma o texto salvo novamente em objeto ou array.

8. Organização do arquivo JavaScript


1. Selecionar os elementos do HTML.
2. Criar o array de estudantes.
3. Recuperar os estudantes salvos no localStorage.
4. Criar a função para mostrar os estudantes na tabela.
5. Criar a função para adicionar estudantes.
6. Criar a função para editar estudantes.
7. Criar a função para excluir estudantes.
8. Criar a função para cancelar e limpar o formulário.
9. Criar a função para calcular a média.
10. Criar a função para salvar os estudantes no localStorage.
11. Mostrar os estudantes quando o site for carregado.



<div class="media">
            <section>
                <h3>Média das Notas</h3>
                <span id="media">0</span>
            </section>
        </div>