
Fase Jogável
## 1. Apresentação

A Fase Jogável é a principal parte de **Gremlins: Night Light**, sendo o momento em que o jogador participa diretamente da experiência proposta pelo projeto.

A fase acontece em um ambiente escuro, construído com base no **esboço desenvolvido pela dupla**. A composição do cenário utiliza uma perspectiva baseada em **ponto de fuga**, fazendo com que os elementos do ambiente conduzam visualmente o jogador para dentro da cena.

O principal objetivo do jogador é utilizar uma **lanterna** para encontrar os Gremlins escondidos no ambiente. Quando a luz da lanterna é direcionada corretamente para um Gremlin, ele é eliminado e o jogador recebe pontos.

Entretanto, utilizar a lanterna incorretamente possui uma consequência: o jogador perde uma vida. Dessa maneira, o jogador precisa observar o cenário e utilizar a iluminação de forma cuidadosa.

---

## 2. Desenvolvimento Visual da Fase

A construção visual da fase passou por diferentes etapas. Primeiro, foi produzido um **esboço no papel pela dupla**, utilizado como referência para definir a composição e a perspectiva do ambiente.

Posteriormente, esse esboço foi utilizado como base para produzir uma **representação visual com auxílio de inteligência artificial**. Essa representação serve como uma referência para visualizar como o cenário poderia ficar depois de desenvolvido digitalmente.

Por fim, a representação é utilizada como referência para a construção da **fase jogável dentro da engine**, mantendo os principais elementos e a organização visual definidos inicialmente.

Essa sequência permite demonstrar a evolução da ideia inicial até sua implementação no jogo.

---

<img width="1600" height="1176" alt="image" src="https://github.com/user-attachments/assets/9e9fd5c0-723f-4b32-8516-44c0f7c03ba6" />

---

<img width="1280" height="853" alt="image" src="https://github.com/user-attachments/assets/ac53d65b-35ab-4517-a45d-966e1b76949c" />

Essa imagem apresenta uma interpretação visual mais próxima do resultado esperado para o cenário, mantendo como referência a composição e a perspectiva presentes no desenho original.

---

## 3. Cenário e Perspectiva

O cenário da fase é construído a partir do conceito de **ponto de fuga** presente no esboço original.

A perspectiva é utilizada para criar profundidade no ambiente e organizar os objetos da cena de maneira coerente. Os elementos próximos ao jogador possuem maior presença visual, enquanto aqueles mais distantes são posicionados de acordo com a perspectiva do ambiente.

A iluminação possui um papel fundamental nessa composição. Como o cenário é predominantemente escuro, a lanterna do jogador funciona como a principal fonte de iluminação utilizada durante a exploração da fase.

Essa escolha visual também está relacionada diretamente à mecânica principal do jogo, pois a iluminação não serve apenas para melhorar a visibilidade: ela é utilizada pelo jogador para localizar e eliminar os Gremlins.

---

## 4. Mecânica da Lanterna

Durante a fase, o jogador controla uma lanterna que pode ser direcionada pelo ambiente.

Os Gremlins ficam posicionados em diferentes locais do cenário e precisam ser encontrados pelo jogador. Quando o feixe de luz da lanterna atinge corretamente um Gremlin, ele é eliminado.

Cada Gremlin eliminado aumenta a pontuação do jogador.

A mecânica exige atenção porque o jogador não deve simplesmente iluminar o cenário de maneira aleatória. A utilização incorreta da lanterna resulta na perda de uma vida, fazendo com que o jogador precise controlar cuidadosamente onde direciona a luz.

---

## 5. Sistema de Pontuação

A pontuação representa o desempenho do jogador durante a fase.

Sempre que um Gremlin é atingido corretamente pela lanterna, o jogador recebe pontos. Dessa forma, quanto mais Gremlins forem encontrados e eliminados, maior será a pontuação obtida.

O sistema de pontuação também permite registrar o desempenho durante a partida e reforça o objetivo de encontrar todos os Gremlins presentes na fase.

---

## 6. Sistema de Vidas

O jogador possui uma quantidade limitada de vidas durante a partida.

As vidas são perdidas quando o jogador utiliza a lanterna incorretamente. Portanto, além de procurar os Gremlins, o jogador precisa tomar cuidado para não desperdiçar suas tentativas.

A representação das vidas no jogo deve ser feita por **corações ou por um número**, sem utilizar ícones de Gremlins sobre o indicador de vida.

Quando todas as vidas forem perdidas, a partida termina. O jogo então encaminha o jogador para a tela de créditos e, posteriormente, retorna ao Menu Inicial.

---

## 7. Interação do Jogador

A fase utiliza dispositivos de entrada para permitir que o jogador controle sua interação com o jogo.

O teclado e/ou mouse podem ser utilizados para controlar as ações necessárias durante a experiência, principalmente a movimentação e o direcionamento da lanterna, de acordo com a implementação escolhida para o projeto.

A interação deve responder diretamente às ações realizadas pelo jogador, permitindo que a utilização da lanterna seja parte efetiva da jogabilidade.

---

## 8. Elementos de Desenvolvimento Aplicados

A construção da fase permite aplicar diferentes conceitos de desenvolvimento de jogos exigidos pelo projeto.

As **colisões** são utilizadas para controlar a interação entre objetos do cenário e o jogador.

A **física** pode ser utilizada nos objetos que necessitam de comportamento físico dentro da cena.

As **junções (joints)** podem ser utilizadas para estabelecer relações entre objetos que precisem permanecer conectados ou apresentar determinados comportamentos.

O **raycast** possui importância direta na mecânica da lanterna, podendo ser utilizado para verificar o que está sendo atingido pelo direcionamento da luz e identificar corretamente os Gremlins.

A **iluminação** é um dos principais elementos da fase, tanto para construir a atmosfera escura quanto para fazer parte da própria mecânica do jogo.

A **programação orientada a objetos** é utilizada na organização dos diferentes elementos do jogo, permitindo estruturar objetos e comportamentos de maneira organizada e reutilizável.

---

## 9. Implementação da Fase

Depois do desenvolvimento visual e da definição das mecânicas, o cenário é implementado dentro da engine utilizada pelo projeto.

A implementação deve manter como referência o esboço original e sua representação visual, adaptando os elementos para que possam funcionar como uma fase efetivamente jogável.

Nesse processo são adicionados o cenário, a iluminação, os Gremlins, a lanterna, o sistema de pontuação, as vidas e os elementos necessários para a interação do jogador.

O resultado final deve preservar a ideia visual definida pela dupla, mas adaptá-la às necessidades técnicas de um jogo digital.

---

## 10. Objetivo do Jogador

O objetivo principal durante a fase é encontrar e eliminar os Gremlins utilizando corretamente a lanterna.

O jogador deve explorar visualmente o ambiente, identificar os Gremlins e direcionar a luz até eles. Cada acerto aumenta a pontuação, enquanto uma utilização incorreta da lanterna reduz o número de vidas disponíveis.

A fase combina, portanto, **observação, precisão e gerenciamento das vidas**, mantendo a lanterna como elemento central da experiência.

---

## 11. Encerramento da Fase

A experiência da fase termina quando o jogador perde todas as suas vidas.

Nesse momento, a partida é encerrada e o jogo apresenta a tela de **Créditos**. Após a apresentação dos créditos, o jogador retorna ao **Menu Inicial**, permitindo iniciar uma nova partida.

Esse funcionamento conecta diretamente a Fase Jogável às outras duas telas principais do projeto: o Menu Inicial e os Créditos.

---

## 12. Resumo

A Fase Jogável é o núcleo de **Gremlins: Night Light**. Seu cenário é baseado no esboço produzido pela dupla e utiliza uma perspectiva de ponto de fuga para construir a composição do ambiente.

O cenário passa por três etapas visuais: **esboço original → representação visual com IA → implementação da fase no jogo**.

Durante a partida, o jogador utiliza uma lanterna para encontrar os Gremlins. Acertar um Gremlin elimina o inimigo e aumenta a pontuação, enquanto utilizar a lanterna incorretamente faz o jogador perder uma vida.

A fase também permite aplicar conceitos de desenvolvimento como teclado e mouse, colisões, física, junções, raycast, iluminação e programação orientada a objetos.

Ao perder todas as vidas, o jogador é encaminhado para os créditos e posteriormente retorna ao Menu Inicial.
