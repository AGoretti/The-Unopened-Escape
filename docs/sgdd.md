# Short Game Design Document (SGDD)

## 1. Título do Minijogo

**The Unopened Escape**

## 2. Identidade do Minijogo

**The Unopened Escape** é um jogo cooperativo e assimétrico de horror psicológico focado em tensão, comunicação sob pressão e resolução de enigmas. A experiência divide-se entre o **Jogador 1** (em Realidade Virtual) e o **Jogador 2** (em smartphone com cartas físicas), desenvolvendo-se em duas áreas principais:

- **Área 1:** O Jogador 1 inicia preso e imóvel em uma cadeira de ferro em um quarto pequeno, degradado e escuro. À sua frente, sobre uma mesa, estão um rádio velho — utilizado para ajustar o volume da música e dos sons — e um cubo mecânico que funciona como interface inicial do jogo (com face tutorial, autenticação por engrenagens, configuração e saída). Ao confirmar a senha no botão de **Autenticar**, um alarme estridente é disparado e a cadeira é arrastada mecanicamente através de uma escotilha no teto até a sala principal.
- **Área 2:** O Jogador 1 emerge em um galpão claustrofóbico e sujo, ainda preso à cadeira, agora diante de um **cofre rústico** que contém os puzzles em suas faces manipuláveis e luzes na face superior indicando o progresso, acompanhado por um **relógio digital** no canto da mesa que inicia a contagem de tempo. Para vencer a partida antes de o relógio zerar, o Jogador 1 precisa resolver todos os puzzles do cofre enquanto lida com eventos aleatórios de tensão e penalidades de tempo em caso de erro.

Em paralelo, o **Jogador 2** utiliza um aplicativo em smartphone para escanear os QR Codes presentes nas cartas físicas (TUI), abrindo manuais estilizados que contêm as instruções necessárias para orientar verbalmente o Jogador 1 na resolução dos puzzles.

## 3. Público-Alvo

Jogadores de todas as idades, com ou sem experiência prévia em jogos digitais. Tanto o ambiente em Realidade Virtual quanto a interface mobile são projetados para serem intuitivos sem exigir familiaridade prévia: em RV, o cubo inicia sempre em uma face vazia com uma seta riscada que funciona como tutorial natural de rotação e o botão de configuração destaca visualmente o rádio para ajuste de áudio; no smartphone, o fluxo resume-se à tela inicial com botão **Iniciar**, leitura direta de QR Code com instrução centralizada e botão **Voltar**. O visual de horror psicológico atrai fãs do gênero e jogadores interessados em experiências cooperativas assimétricas.

## 4. Abordagem de XR e/ou TUIs

O projeto combina **Realidade Virtual (RV)** para o Jogador 1 com **manual digital em smartphone (GUI)** integrado ao reconhecimento de **TUI (cartas físicas com QR Code)** para o Jogador 2. O objetivo de unir dois tipos distintos de interface é criar ambientes e papéis completamente assimétricos, exigindo comunicação verbal constante e precisa entre os participantes.

Cada carta física possui um QR Code vinculado ao documento de resolução de um tipo específico de puzzle do cofre. O uso de cartas físicas foi projetado propositalmente para dividir a atenção do Jogador 2 entre o manuseio físico das cartas e a tela do smartphone, exigindo organização e agilidade sob pressão.

## 5. Objetivo

O objetivo do jogo é a cooperação mútua entre os dois jogadores para que o Jogador 1 resolva todos os puzzles do cofre antes que o tempo do relógio digital chegue a zero.

## 6. Referências de Jogos Similares

**Keep Talking and Nobody Explodes (Steel Crate Games, 2015):**

- **Influência:** Dinâmica central da gameplay, na qual dois jogadores precisam se comunicar para resolver enigmas sob pressão — o primeiro vê e manipula o dispositivo diretamente, enquanto o segundo consulta o manual e dita as instruções.
- **Diferença:** No jogo original, o jogador manipula uma bomba e o parceiro consulta um manual contínuo convencional; em _The Unopened Escape_, o foco está na estética de horror psicológico e o Jogador 2 interage com cartas físicas (TUI) escaneadas via QR Code no smartphone.

**Silent Hill 2 Remake (Konami, 2024):**

- **Influência:** Visual e tom atmosférico, servindo de inspiração para ambientes agonizantes, escuros, sujos e de horror psicológico, além do design sonoro voltado à tensão constante.
- **Diferença:** Não há combate nem monstros perseguindo o jogador.

## 7. Características e Estética

![Moodboard — The Unopened Escape](assets/sgdd-moodboard.png)

### Características Principais

**Ambientação:**

- Pressão constante para resolver os puzzles antes de o relógio digital zerar.
- Ambiente sombrio, sujo e claustrofóbico.
- Eventos aleatórios na Área 2 que dificultam a concentração e a comunicação entre os jogadores, como luzes piscando agressivamente e barulhos altos.
- Recomendação expressa para o uso de fones de ouvido na experiência do Jogador 1.

**Tom visual:**

- Agonizante, desconfortável, sujo, claustrofóbico, escuro e focado em horror psicológico.

**Ritmo de jogo:**

- Rápido e sob pressão — tanto pelo limite de tempo e penalidades por erro quanto pela tensão ambiental — exigindo calma, clareza e coordenação entre os jogadores para decifrar os puzzles.

**Elementos marcantes:**

- Assimetria total de interface entre os jogadores (RV vs. smartphone + cartas físicas).
- Papéis bem distintos e complementares.
- Exigência de cooperação, escuta ativa e comunicação verbal sob pressão.
- Interação diegética no cenário (rádio para volume, cubo mecânico, relógio digital e luzes de progresso no cofre).

### Moodboard — Associações Visuais

- **Keep Talking and Nobody Explodes:** Principal referência mecânica do jogo, inspirando a manipulação direta do dispositivo de puzzles em primeira pessoa.
- **Silent Hill 2 Remake:** Principal referência estética e definidora do tom sombrio, sujo e claustrofóbico.
- **Cofre:** Referência visual para o cofre rústico e desgastado da Área 2, sem estética futurista.
- **Carta:** Referência estética para as cartas físicas do Jogador 2, com visual eldritchiano, misterioso e mítico.
- **Paleta de cores:** Cores mortas e com baixa saturação para remeter a ambientes envelhecidos e degradados, com destaque em vermelho para alertas visuais (como o número de penalidade e a tela de derrota).
- **Fundo dos manuais:** Estética de papel envelhecido com anotações feitas à mão e ilustrações misteriosas.

**Fontes:**

- **RV:** Estética misteriosa e desconfortável, com pontas visíveis — _IM FELL English_ (primária) e _Cormorant Garamond_ (secundária).
- **Manual:** Estética manuscrita para reforçar o tom de anotações antigas — _Permanent Marker_ (primária) e _Shadows Into Light_ (secundária).

## 8. Áudio e Som

- Recomendação expressa de uso de fones de ouvido logo após a tela de carregamento para o Jogador 1.
- **Área 1:** música ambiente agonizante vinda do rádio velho sobre a mesa (com volume de música e efeitos ajustável nos botões do próprio aparelho), acompanhada por ruídos constantes de goteiras, faíscas elétricas e passos fortes vindos do teto.
- **Interações:** feedback sonoro de mecanismo analógico antigo ao manipular o cubo mecânico e as engrenagens, som de destaque no rádio ao pressionar _Configuração_, chiado intenso do rádio até o desligamento ao acionar _Sair_ e alarme estridente na transição para a Área 2.
- **Área 2:** efeitos sonoros de erro nos puzzles, barulhos altos em eventos aleatórios de tensão e feedback sonoro de interação no cofre.
- **Desfechos:** som analógico de engrenagens vindo de dentro do cofre na vitória e som de grito na derrota.
- Não apresenta diálogos gravados — toda a fala ocorre entre os próprios jogadores.

## 9. Descrição do Minijogo

Esta seção resume o **Jogo Mental** completo documentado em [Descrição do Jogo](descricao-do-jogo.md) e rastreado em [Requisitos](product-backlog/requisitos.md), [Histórias de Usuário](product-backlog/historias-de-usuario.md) e [Backlog](product-backlog/backlog.md).

### 9.1 Área 1

O jogo se inicia com uma tela de loading com os nomes dos estudantes e do professor envolvido no projeto, seguida por uma recomendação expressa para o uso de fones de ouvido.

Em seguida, o **Jogador 1** é introduzido a um quarto pequeno, degradado, escuro (sem janelas) e com temática de horror psicológico de realismo sombrio e sujo. A trilha sonora consiste em uma música ambiente agonizante proveniente de um rádio velho sobre uma mesa de madeira desgastada; o jogador pode segurar o rádio e ajustar o volume da música e dos sons através de seus botões, e ao soltá-lo ou arremessá-lo o aparelho retorna automaticamente à posição padrão na mesa. A sala também conta com barulhos constantes de goteiras, faíscas elétricas e passos fortes vindos do teto.

O jogador permanece preso e imóvel em uma grande cadeira de ferro enferrujada, interagindo com o ambiente apenas por meio de mãos virtuais flutuantes de aparência levemente ferida e suja. À sua frente, no centro da mesa, há um **cubo mecânico** iluminado por uma luz _spotlight_ natural vinda de cima. O jogador pode segurar e girar o cubo horizontalmente em torno do próprio eixo (da direita para a esquerda), com centralização automática na face mais próxima dos olhos; o movimento vertical de baixo para cima fica travado, enquanto o de cima para baixo não se fixa, exibindo a face superior apenas enquanto arrastada e retornando à posição normal ao soltar.

O cubo funciona como a interface inicial de autenticação com feedback sonoro de mecanismo analógico antigo e apresenta:

- **Face vazia:** uma seta desgastada riscada instruindo o jogador a girar o cubo, exibida sempre primeiro como tutorial de movimentação.
- **Botão de Autenticação:** permite selecionar uma combinação de dois números girando engrenagens mecânicas (aumentar/diminuir) e confirmar a senha de acesso.
- **Botão de Configuração:** ao ser pressionado, faz o rádio emitir um som e piscar com contorno branco por alguns segundos para indicar que o volume de som e música é ajustado nele.
- **Botão de Sair:** ao ser apertado, apaga lentamente a luz _spotlight_ e faz o rádio chiar intensamente até desligar, mantendo _blackout_ total e silêncio absoluto por 2 segundos antes de encerrar o aplicativo.

Ao confirmar a senha no botão de **Autenticar**, um alarme estridente é disparado e a cadeira é arrastada mecanicamente através de uma escotilha no teto, elevando o jogador até a Área 2.

### 9.2 Área 2

Ao chegar ao topo, a escotilha se fecha e o jogador, inicialmente ofuscado pela mudança repentina de iluminação, recupera a visão gradualmente. Ele emerge em um galpão claustrofóbico e sujo com ratos correndo pelo chão eventualmente, uma câmera discreta em um dos cantos (perceptível apenas pela luz indicadora de ligada) e uma janela ao fundo mostrando um bosque ao redor. Sobre a mesa central encontra-se agora um **cofre rústico**.

O cofre contém em suas faces manipuláveis os **puzzles** necessários para vencer a partida e, na face superior, luzes indicando a quantidade de puzzles resolvidos. Nesse momento, um **relógio digital** no canto da mesa inicia a contagem de tempo.

Durante a partida, eventos aleatórios — como luzes piscando agressivamente e barulhos altos — ocorrem para gerar desconforto e quebrar a comunicação entre os jogadores. Ao errar um puzzle, o jogador sofre punição: um som de erro é emitido e segundos são descontados do relógio, com feedback visual de um número vermelho flutuante subindo de baixo para cima acima do display antes de desaparecer.

### 9.3 Desfechos e Fim de Jogo

A partida termina quando todos os puzzles são resolvidos ou quando o tempo se esgota:

- **9.3.1 Vitória:** alcançada quando todos os puzzles do cofre são resolvidos antes do término do tempo. Ao concluir o último enigma, um som analógico de engrenagens é reproduzido de dentro do cofre e o relógio interrompe imediatamente a contagem. Em seguida, surge a tela de fim de jogo parabenizando os jogadores, com as opções **Jogar Novamente** e **Sair**.
- **9.3.2 Derrota:** ocorre caso o relógio chegue a zero antes que todos os puzzles do cofre sejam resolvidos. Um som de grito é disparado, seguido imediatamente por uma tela vermelha de fim de jogo com as opções **Jogar Novamente** e **Sair**.

### 9.4 Experiência do Jogador 2

Para o **Jogador 2**, o aplicativo inicia com a mesma tela de loading. Em seguida, exibe uma tela inicial com um vídeo do galpão simulando visão de câmera e o botão **Iniciar** centralizado. Ao clicar em iniciar, a câmera do smartphone é ativada com uma marcação gráfica centralizada e a instrução _"Aponte o QR Code das instruções"_.

Ao apontar a câmera para os marcadores presentes nas cartas físicas (com estética eldritchiana e mítica), o aplicativo identifica o QR Code e abre um documento fixo na tela, similar a um PDF, estilizado como um manual antigo de horror psicológico com anotações corridas à mão e ilustrações misteriosas. O Jogador 2 utiliza o botão **Voltar** no topo da tela para retornar à câmera sempre que precisar escanear outra carta e ditar as respostas ao Jogador 1.

## 10. Assets Necessários

### Arte

- Tela de loading (nomes dos estudantes e do professor)
- Tela de recomendação para uso de fones de ouvido
- Ambiente 3D da Área 1 (quarto pequeno, degradado, escuro e sem janelas):
  - Texturas de paredes descascadas/manchadas, piso envelhecido e teto com infiltrações
  - Luz _spotlight_ natural vinda de cima
- Modelo 3D da cadeira de ferro enferrujada
- Modelo 3D das mãos virtuais flutuantes (aparência levemente ferida e suja)
- Modelo 3D da mesa de madeira desgastada
- Modelo 3D do rádio velho com botões de volume e efeito de contorno branco piscante
- Modelo 3D do cubo mecânico (Área 1):
  - Face vazia com seta desgastada riscada (tutorial)
  - Face de Autenticação com engrenagens numéricas e botão de confirmação
  - Botão de Configuração e botão de Sair
- Modelo 3D da escotilha no teto e animação de elevação da cadeira
- Efeito visual de ofuscamento e recuperação gradual da visão na chegada à Área 2
- Ambiente 3D da Área 2 (galpão claustrofóbico e sujo):
  - Ratos ocasionais correndo pelo chão (modelo e animação)
  - Câmera discreta no canto com luz indicadora de ligada
  - Janela ao fundo com vista para bosque
- Modelo 3D do cofre rústico com puzzles nas faces e luzes indicadoras de progresso na face superior
- Modelo 3D do relógio digital com display de tempo e efeito de número vermelho flutuante de penalidade
- Efeitos visuais de eventos aleatórios (luzes piscando agressivamente) e transição de apagamento/_blackout_
- Telas de fim de jogo (vitória parabenizando os jogadores e tela vermelha de derrota, ambas com **Jogar Novamente** e **Sair**)
- Interface mobile do Jogador 2:
  - Vídeo do galpão em visão de câmera e botão **Iniciar**
  - Tela de câmera com marcação gráfica centralizada e instrução de QR Code
  - Documentos fixos (estilo PDF de manual antigo com anotações manuscritas e ilustrações misteriosas) e botão **Voltar**
- Design visual das cartas físicas (estética eldritchiana e mítica) com marcadores QR Code

### Música e Sons

- Música ambiente agonizante proveniente do rádio (Área 1)
- Sons constantes da Área 1: goteiras, faíscas elétricas e passos fortes vindos do teto
- Som de destaque no rádio ao acionar o botão de Configuração
- Chiado intenso e desligamento do rádio ao acionar o botão de Sair
- Feedback sonoro de mecanismo analógico antigo ao girar o cubo, acionar engrenagens e interagir com os botões
- Alarme estridente e som mecânico da cadeira/escotilha na transição para a Área 2
- Sons de ratos e ambiência do galpão na Área 2
- Som de erro nos puzzles (punição no relógio)
- Barulhos altos e efeitos sonoros de eventos aleatórios (luzes piscando)
- Som analógico de engrenagens vindo de dentro do cofre (vitória)
- Som de grito (derrota)

### Hardware / Interface Tangível

- Óculos de Realidade Virtual (Meta Quest) com controles para manipulação pelas mãos virtuais (Jogador 1)
- Fones de ouvido (recomendados para imersão sonora do Jogador 1)
- Cartas físicas (TUI) com estética eldritchiana/mítica contendo marcadores QR Code
- Smartphone com acesso à câmera para leitura de QR Code (Jogador 2)

### Programação

- Sistema de loading inicial e exibição de aviso de fones de ouvido
- Gerenciamento de fluxo e cenas (Área 1 → Área 2 → Vitória / Derrota)
- Restrição do Jogador 1 na cadeira e interação por mãos virtuais flutuantes
- Interação com o rádio: segurar, ajustar volume de música/sons, piscar contorno branco e retorno automático à mesa ao soltar ou arremessar
- Mecânica do cubo mecânico: rotação horizontal no eixo com centralização automática, travamento vertical de baixo para cima e retorno automático no movimento de cima para baixo
- Lógica dos botões da Área 1 (Autenticação com engrenagens numéricas, Configuração destacando o rádio e Sair com apagamento gradual + _blackout_ de 2 segundos)
- Transição mecânica pela escotilha, fechamento na Área 2 e efeito de ofuscamento visual
- Lógica dos puzzles do cofre e atualização das luzes indicadoras de progresso
- Temporizador em relógio digital, punição por erro (som, desconto de tempo e número vermelho flutuante) e eventos aleatórios de luz e som
- Estados de fim de jogo (vitória com parada do relógio e som de engrenagens; derrota com som de grito e tela vermelha) e reset completo em **Jogar Novamente**
- Aplicativo mobile do Jogador 2: tela inicial com vídeo e botão **Iniciar**, ativação da câmera, leitura de QR Code, exibição de documento fixo (estilo PDF) e navegação pelo botão **Voltar**

## 11. Dificuldade e Desafios

- **Desafios para o Jogador 1 (VR):**
  - Resolver todos os puzzles do cofre antes de o relógio digital zerar.
  - Descrever com precisão ao Jogador 2 o que vê e ouve no ambiente virtual.
  - Manter o foco diante dos eventos aleatórios (luzes piscando agressivamente e barulhos altos).
  - Evitar erros nos puzzles, pois cada erro desconta segundos do relógio.
- **Desafios para o Jogador 2 (Mobile / TUI):**
  - Manter as cartas físicas organizadas para localizar e escanear rapidamente o QR Code correto.
  - Ler os manuais com objetividade e transmitir instruções claras e sequenciais para o Jogador 1.

### Progressão e Desfecho

A partida ocorre em sessão contínua na Área 2, na qual a progressão é acompanhada pelas luzes na face superior do cofre conforme os puzzles são resolvidos e depende diretamente da eficiência na comunicação entre os dois jogadores:

- **Vitória:** todos os puzzles são resolvidos antes de o relógio chegar a zero, encerrando a contagem com som de engrenagens e exibindo a tela de parabéns.
- **Derrota:** o relógio chega a zero antes da resolução completa do cofre, disparando o som de grito e a tela vermelha de fim de jogo.

## 12. Histórico de Versões

| Versão |    Data    | Descrição                                  | Autor(es)                                        |
| :----: | :--------: | :----------------------------------------- | :----------------------------------------------- |
| `0.1`  |     —      | Versão inicial do SGDD                     | Grupo 1 - TEJD                                   |
| `1.0`  | 30/11/2026 | Refatoração do SGDD com as novas mecânicas | [Yan Matheus](https://github.com/Yanmatheus0812) |
