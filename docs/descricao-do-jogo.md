# Descrição do Jogo

Esta seção apresenta o **Jogo Mental** **do The Unopened Escape**. Trata-se de uma descrição puramente linear, cronológica e contínua que mapeia a experiência do início ao fim. Esse processo permite que a equipe simule e valide a jornada do usuário, a curva de tensão e a árvore de interações mentalmente, servindo como base direta para a extração do **backlog de assets**.

## 1\. Áreas

### 1.1 Área 1

O jogo se inicia com uma tela de loading com os nomes dos estudantes e do professor envolvido no projeto, seguida por uma recomendação expressa para o uso de fones de ouvido.

Em seguida, o **Jogador 1** é introduzido a um quarto que possui temática de **horror psicológico** com realismo sombrio e sujo, tendo como característica principal o fato de ser pequeno, degradado e escuro (sem janelas). A trilha sonora consiste em uma música ambiente e agonizante, proveniente de um rádio velho jogado em cima de uma mesa de madeira desgastada, o jogador pode segurar o rádio e ajustar o volume da música e sons através de seus botões, ao soltá-lo ou arremessá-lo o rádio volta a posição padrão na mesa. A sala também acompanha barulhos constantes de goteiras, faíscas elétricas e passos fortes vindos do teto.

Dentro desse quarto, o jogador encontra-se completamente preso e imóvel a uma grande cadeira de ferro enferrujada. Suas mãos virtuais são flutuantes, apresentando uma aparência levemente ferida e suja.

Na frente do jogador, há uma mesa que possui em seu centro um **cubo mecânico** que é banhado por uma luz estilo spotlight natural vinda de cima. Para movimentar as faces do cubo, o jogador poderá segurá-lo e girar o cubo para visualizar outra face, ele gira em torno de seu próprio eixo na mesa, fazendo movimentos da direita para a esquerda, fixando-se sempre no centro da face mais próxima dos olhos do usuário para uma melhor visualização. O movimento de baixo para cima fica travado, enquanto o de cima para baixo não se fixa, só é possível visualizar sua face arrastando e segurando, quando o jogador solta, o cubo volta a sua disposição normal.

Para avançar, o jogador precisa interagir com o cubo, que funciona como a interface inicial de autenticação e possui um feedback sonoro de mecanismo analógico antigo. Ele traz os seguintes botões em suas faces:

- **Face vazia**: apenas uma seta desgastada riscada na caixa, instruindo o jogador a virar a face, essa face será sempre a primeira que o jogador verá nessa tela, servindo como um tutorial de movimentação do cubo.
- **Botão de Autenticação:** Permite que o jogador selecione uma combinação de dois números ao girar engrenagens mecânicas que aumentam ou diminuem os valores. Após ajustar os números, ele clica no botão para confirmar a senha de acesso.
- **Botão de Configuração**: Ao ser pressionado, o rádio emite um som e fica piscando com um contorno branco por alguns segundos, instruindo o jogador a pegá-lo e então percebendo que ele poderá ajustar o som e música do jogo pelo rádio
- **Botão de Sair:** Ao ser apertado, a luz do spotlight se apaga devagar e o rádio velho na mesa começa a chiar intensamente até desligar, deixando o jogador em um blackout total e silêncio absoluto por 2 segundos antes do aplicativo fechar.

Ao confirmar a senha no botão de **Autenticar**, um alarme estridente é disparado e a cadeira é arrastada mecanicamente através de uma escotilha no teto, elevando o jogador para a sala principal do jogo.

### 1.2. Área 2

Ao chegar ao topo, a escotilha se fecha e o jogador, inicialmente ofuscado pela mudança repentina de iluminação, vai recuperando a visão aos poucos. Ele emerge em um galpão, um ambiente claustrofóbico, sujo e infestado por ratos que correm pelo chão eventualmente, acompanhado também de uma câmera em um dos cantos, sendo possível vê-la bem dificilmente apenas pela luz que indica que ela está ligada e também uma janela ao fundo, mostrando um lugar afastado, com um bosque ao redor. A disposição é semelhante à anterior, com uma mesa ao centro, mas agora há um **cofre rústico** à sua frente.

O cofre possui em suas faces, em vez das opções de menu que haviam no cubo mecânico, os **puzzles** necessários para vencer a partida e, na face de cima, uma sinalização com luzes indicando a quantidade de puzzles resolvidos. Nesse momento, um relógio digital no canto da mesa começa a contagem de tempo.

No decorrer da partida, eventos aleatórios criados para gerar desconforto e quebrar a comunicação entre os jogadores começam a acontecer, como luzes piscando agressivamente, e barulhos altos. Ao errar um puzzle, o jogador sofre uma punição: o erro é indicado por um som, decrescendo alguns segundo do relógio, mostrando isso de forma visual para o jogador com um número flutuante em vermelho acima do relógio, com trajetória de baixo para cima (saindo do display do relógio) indicando o decréscimo de tempo, sumindo depois de um tempo.

## 2\. Desfechos e Fim de Jogo

A partida termina quando todos os puzzles são resolvidos ou quando o tempo se esgota, resultando em um dos dois desfechos abaixo:

### 2.1 Vitória

A vitória é alcançada quando todos os puzzles do cofre são resolvidos antes do término do tempo. Ao concluir o último enigma, um som analógico de engrenagens é reproduzido de dentro do cofre e o relógio interrompe imediatamente a contagem. Em seguida, é exibida a tela de fim de jogo parabenizando os jogadores, com as opções **Jogar Novamente** e **Sair**.

### 2.2 Derrota

A derrota ocorre caso o relógio chegue a zero antes que todos os puzzles do cofre sejam resolvidos. Nesse momento, um som de grito é disparado, seguido imediatamente por uma tela vermelha de fim de jogo com as opções **Jogar Novamente** e **Sair**.

## 3\. Experiência do Jogador 2

Para o **Jogador 2**, o aplicativo se inicia com a mesma tela de loading. Em seguida, é exibida uma tela com um vídeo do galpão, simulando a visualização por uma câmera, com o botão **Iniciar** ao centro. Ao clicar nesse botão, a interface ativa a câmera do smartphone exibindo a instrução na tela: “Aponte o QR Code das instruções”, centralizada por uma marcação gráfica.

Ao apontar a câmera para os marcadores presentes nas cartas físicas, o aplicativo identifica o código e abre um documento fixo na tela, similar a um PDF. Este documento é totalmente estilizado com a temática do horror psicológico, assemelhando-se a um manual de instruções velho, com anotações corridas feitas à mão e ilustrações misteriosas.

Cada carta física possui uma estética eldritchiana e mítica, carregando os dados cruciais para desvendar um tipo específico de puzzle do cofre. O **Jogador 2** utiliza o botão "Voltar" no topo da tela para retornar à câmera sempre que precisar escanear uma nova carta, dependendo inteiramente de sua comunicação verbal clara e rápida para ditar as respostas e ajudar o **Jogador 1** a concluir os puzzles a tempo.

## 4. Histórico de Versões

| Versão |    Data    | Descrição                                                                 | Autor(es)                                        |
| :----: | :--------: | :------------------------------------------------------------------------ | :----------------------------------------------- |
| `0.1`  | 27/11/2026 | Adição do Jogo Mental completo                                            | [Yan Matheus](https://github.com/Yanmatheus0812) |
| `1.0`  | 30/11/2026 | Remoção de elementos de história/lore e melhoria na redação dos desfechos | [Yan Matheus](https://github.com/Yanmatheus0812) |
