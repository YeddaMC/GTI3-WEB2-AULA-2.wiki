Welcome to the GTI3-WEB2-AULA-2 wiki!


INSTITUTO FEDERAL DO PARANÁ - CAMPUS PINHAIS
DESENVOLVIMENTO WEB - PROF. EDUARDO TIEPPO
# LISTA DE EXERCÍCIOS - JQUERY



INSTITUTO
FEDERAL Paraná
Campus Pinhais

# Objetivo:
Crie um jogo simples onde o jogador deve clicar em um alvo na tela o mais rápido possível num
período de tempo (exemplo abaixo).

# Regras do jogo:
• O jogo começa ao carregar a página, e uma contagem regressiva é disparada (por exemplo,
30 segundos).
• O jogador deve clicar no alvo o mais rápido possível. A cada clique, o jogador ganha um
ponto e o alvo se move para outro lugar.
• O jogador deve conseguir fazer o maior número de pontos antes do tempo acabar.
Instruções:
1. Crie a estrutura do projeto do jogo:
a. Crie uma pasta com o nome do jogo.
b. Crie dois arquivos dentro da pasta: uma página HTML e um script JS.

# 2. Escreva o arquivo HTML:
a. Crie a estrutura básica do arquivo HTML.
b. No corpo do arquivo, crie um <div> (ou similar) para a "tela do jogo" (na imagem de
exemplo, o retângulo branco).
c. Dentro da <div>, adicione uma imagem para servir de alvo (na imagem de exemplo,
a galinha).
d. Adicione a pontuação e a contagem regressiva em outros elementos (<div> ou <p>,
por exemplo), fora da <div> da tela do jogo.

# 3. Adicione o jQuery:
a. Inclua o jQuery através da tag <script> (a partir de um repositório CDN é mais fácil).
b. Inclua outra tag <script>, dessa vez com o script JS (jQuery) para fazer o jogo
funcionar.
c. Teste se ambas as ligações estão funcionando.



# 4. Estilize o jogo com CSS:
a. Use CSS para centralizar o <div> de tela do jogo no centro da tela.
b. Estilize o <div> de tela do jogo com uma largura e altura específicas, cor de fundo,
bordas e sombra.
c. Estilize o alvo do jogo para que tenha um cursor de ponteiro.
d. Estilize os elementos de pontuação e tempo como preferir.

# 5. Escreva o código JavaScript/jQuery para fazer o jogo funcionar:

a. Comece com a função que será executada quando o documento for carregado:
$(document).ready(function() { ... });
b. Defina variáveis para armazenar a pontuação (começando em zero) e o tempo
restante (na imagem de exemplo, 30).
c. Crie três funções:
i. Função mover() :
1. Obtenha a largura do <div> da tela do jogo obtendo o elemento e
usando a função nativa .width( )
2. Obtenha a altura do <div> da tela do jogo obtendo o elemento e
usando a função nativa .height ( )
3. Gere dois novos valores aleatórios para a esquerda e para o topo do
alvo:
Ex. da esquerda: Math.floor(Math.random() * largura)
4. Use os dois valores gerados para definir uma nova posição para o
alvo:
Ex.: alvo.css({left:esquerda+'px',top:cima +'px'});

ii. Função atualizarPontos() :
1. Incremente a variável com a pontuação.
2. Altere o texto do elemento HTML que mostra a pontuação com o
novo valor.

iii. Função atualizarTempo() :
1. Incremente a variável com o tempo restante.
2. Altere o texto do elemento HTML que mostra o tempo restante com
o novo valor.
3. Faça um teste ( if ) para verificar se o tempo restante é menor ou
igual a zero. Se for:
a. Desative o alvo de alguma maneira (desative-o se for um
botão, ou faça-o desaparecer se for uma imagem).
b. Informe o jogador que o jogo acabou e mostre a pontuação
(use um alert(...) para isso, por exemplo ).
c. Use a instrução clearInterval(intervalo); para
parar a contagem regressiva (explicação mais abaixo).





d. Na função de clique do alvo, chame as funções atualizarPontos() e
mover() , ou seja, quando o usuário clicar no alvo, aumente os pontos dele e
mova o objeto para um novo local aleatório.
e. Ao final do script, chame a função mover() para mover (posicionar) o alvo pela
primeira vez.
f. Por último, use a seguinte instrução:
const intervalo = setInterval(atualizarTempo, 1000);
A função setInterval(...) executa a função informada continuamente,
num intervalo de tempo escolhido. No exemplo, a instrução está chamando a
função que atualiza o tempo a cada 1000 milissegundos (1 segundo).

# 6. Teste o jogo:
a. Abra a página HTML no navegador para testar o jogo.
b. Verifique se o alvo se move para uma nova posição quando clicado e se a
pontuação é atualizada corretamente a cada clique certo.
c. Verifique se o tempo é atualizado a cada segundo e se o jogo termina quando o
tempo acaba.

7. O céu é o limite (sugestões opcionais):
a. Adicione novos elementos/funcionalidades para incrementar seu jogo:
i. Troque a imagem do cursor do mouse para algo mais representativo, como
uma flecha, uma espingarda, ou outra ferramenta.
ii. Aumente a interatividade do alvo, por exemplo trocando sua imagem por
outra com o alvo destruído ou adicionando um som a cada acerto no alvo.
iii. Altere elementos de jogabilidade, como reduzir a pontuação a cada clique
fora do alvo.
iv. Permita a escolha de níveis de dificuldade, e altere elementos do jogo de
acordo, como por exemplo, diminuir o tamanho do alvo ou o tempo
disponível.
v. Implemente um histórico de pontuação.



https://sites.google.com/site/proftieppo/disciplinas/desenv-web-ii-gti?authuser=0
