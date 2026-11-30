# Backlog

## 1. Introdução

Esta página apresenta o **Product Backlog** de **The Unopened Escape**, organizando de forma hierárquica as entregas planejadas em **Épicos**, **Features** e **Histórias de Usuário**, mantendo rastreabilidade direta com [Histórias de Usuário](historias-de-usuario.md) e [Requisitos](requisitos.md).

## 2. Metodologia e Estrutura

O backlog segue a decomposição em três níveis funcionais:

- **Épico (`EP`):** grande conjunto de funcionalidades ou etapa central da experiência do jogo.
- **Feature (`FT`):** funcionalidade específica que compõe um épico e agrupa histórias relacionadas.
- **História de Usuário (`US`):** item entregável e verificável detalhado em [Histórias de Usuário](historias-de-usuario.md).
- **Versão:** versão atual da especificação de cada item no backlog.

## 3. Product Backlog

<table>
  <thead>
    <tr>
      <th>Épico</th>
      <th>Feature</th>
      <th>História de Usuário</th>
      <th style="text-align: center;">Versão</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="7" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>EP01</code> — Inicialização e Área 1</td>
      <td style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT01</code> — Carregamento e Aviso de Áudio</td>
      <td><code>US01</code> — Tela de carregamento com créditos e recomendação de fones de ouvido</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td rowspan="2" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT02</code> — Ambiente e Áudio da Área 1</td>
      <td><code>US02</code> — Quarto sombrio, cadeira de ferro e mãos virtuais feridas e sujas</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td><code>US03</code> — Ambientação sonora e controle de volume no rádio com retorno automático</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td rowspan="4" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT03</code> — Interação com o Cubo Mecânico</td>
      <td><code>US04</code> — Manipulação, restrições de rotação e tutorial do cubo mecânico</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td><code>US05</code> — Botão de Configuração com destaque sonoro e visual no rádio</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td><code>US06</code> — Botão de Sair com transição gradual de luz e som</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td><code>US07</code> — Autenticação no cubo e transição pela escotilha para a Área 2</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td rowspan="3" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>EP02</code> — Área 2 (Galpão e Puzzles)</td>
      <td style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT04</code> — Ambiente da Área 2 e Cofre</td>
      <td><code>US08</code> — Galpão claustrofóbico, cofre rústico e luzes de progresso dos puzzles</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td rowspan="2" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT05</code> — Tempo, Punições e Tensão</td>
      <td><code>US09</code> — Relógio digital e feedback visual e sonoro de punição por erro</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td><code>US10</code> — Eventos aleatórios de luz e som durante a partida</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td rowspan="3" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>EP03</code> — Desfechos e Fim de Jogo</td>
      <td rowspan="2" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT06</code> — Condições de Encerramento</td>
      <td><code>US11</code> — Feedback sonoro e tela de vitória ao resolver todos os puzzles</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td><code>US12</code> — Feedback sonoro e tela vermelha de derrota ao zerar o relógio</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT07</code> — Fluxo Pós-Partida</td>
      <td><code>US13</code> — Opções de "Jogar Novamente" e "Sair" na tela de fim de jogo</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td rowspan="3" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>EP04</code> — Experiência do Jogador 2 (Mobile)</td>
      <td style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT08</code> — Tela Inicial e Câmera</td>
      <td><code>US14</code> — Tela inicial com visão do galpão e ativação da câmera com marcação de QR Code</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td rowspan="2" style="vertical-align: middle; border-right: 1px solid var(--md-typeset-table-color);"><code>FT09</code> — Leitura de Cartas e Manuais</td>
      <td><code>US15</code> — Leitura de QR Code das cartas físicas e exibição do manual estilizado</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
    <tr>
      <td><code>US16</code> — Botão "Voltar" no documento para retornar à câmera e escanear novas cartas</td>
      <td style="text-align: center;"><code>1.0</code></td>
    </tr>
  </tbody>
</table>

## 4. Histórico de Versões

| Versão |    Data    | Descrição                                                                 | Autor(es)                                        |
| :----: | :--------: | :------------------------------------------------------------------------ | :----------------------------------------------- |
| `1.0`  | 30/11/2026 | Elaboração do Product Backlog estruturado em Épicos, Features e Histórias | [Yan Matheus](https://github.com/Yanmatheus0812) |
