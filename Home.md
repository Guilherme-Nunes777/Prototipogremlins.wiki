# Gremlins: Night Light

> Jogo inspirado no universo de **Gremlins (1984)**, lançado no Brasil em 1985.

---

## Introdução

**Gremlins: Night Light** é um jogo de ação inspirado no universo de *Gremlins*, desenvolvido com foco na utilização da **luz como principal forma de interação com os inimigos**.

O jogador estará em um ambiente escuro no qual Gremlins estarão escondidos pelo cenário. Para encontrá-los, será necessário utilizar uma lanterna, que funcionará tanto como fonte de iluminação quanto como principal ferramenta para eliminar as criaturas.

A proposta do jogo é criar uma experiência de busca e precisão, na qual o jogador deverá observar o ambiente, localizar os Gremlins e direcionar corretamente a lanterna para eliminá-los.

---

## Objetivo do jogo

O objetivo principal é **encontrar e eliminar os Gremlins presentes na fase**, utilizando corretamente a lanterna.

Cada Gremlin atingido pela luz será eliminado e acrescentará pontos à pontuação do jogador. Entretanto, quando a lanterna for utilizada incorretamente, o jogador perderá uma vida.

O jogador deverá, portanto, procurar as criaturas com atenção e utilizar a iluminação de maneira precisa para conseguir uma boa pontuação sem perder todas as suas vidas.

---

## Mecânica principal

A lanterna será o principal elemento da experiência.

Como o cenário possui pouca iluminação, o jogador dependerá da lanterna para visualizar diferentes partes do ambiente e localizar os Gremlins.

Quando a luz for direcionada corretamente para um Gremlin, o jogo identificará o acerto, eliminará a criatura e aumentará a pontuação do jogador.

Quando a luz for direcionada incorretamente, será considerado um erro e uma vida será perdida.

A mecânica faz com que a direção da lanterna seja fundamental para a gameplay, exigindo que o jogador observe o cenário e escolha cuidadosamente onde utilizar a luz.

---

## Sistema de vidas

O jogo possuirá um sistema de vidas responsável por controlar a quantidade de erros que o jogador poderá cometer.

Cada utilização incorreta da lanterna fará com que uma vida seja perdida. As vidas serão apresentadas na interface por meio de **corações ou de um contador numérico**, sem utilizar imagens de Gremlins como representação.

Quando todas as vidas forem perdidas, a partida será encerrada. Nesse momento, a tela de **Créditos** será apresentada e, depois dela, o jogador retornará ao **Menu Inicial**, podendo começar uma nova partida.

---

## Sistema de pontuação

A pontuação representará o desempenho do jogador durante a fase.

Sempre que um Gremlin for corretamente atingido pela lanterna, ele será eliminado e o jogador receberá pontos.

A pontuação ficará disponível na HUD durante a fase para que o jogador possa acompanhar seu desempenho enquanto procura pelas criaturas.

---

## Controles

A movimentação do personagem será realizada por meio do teclado, utilizando as teclas `W`, `A`, `S` e `D`.

O mouse será utilizado para direcionar a lanterna, permitindo que o jogador escolha qual região do cenário deseja iluminar. O botão esquerdo do mouse será utilizado para ativar a lanterna.

Dessa maneira, o teclado será responsável pela movimentação do personagem, enquanto o mouse estará relacionado à direção e utilização da iluminação.

---

# Desenvolvimento visual da fase

A fase jogável será construída a partir de um **esboço realizado pela dupla no papel**.

O desenho inicial servirá como planejamento para a composição do cenário, indicando a disposição dos elementos e a perspectiva que deverá ser utilizada na construção da fase.

A perspectiva do desenho utilizará **ponto de fuga**, criando a sensação de profundidade e servindo como referência para a organização do ambiente.

A partir desse desenho, será produzida uma **representação visual da fase gerada por inteligência artificial**, utilizando o esboço como referência. Essa representação terá a função de demonstrar visualmente como o cenário planejado poderá ser apresentado no jogo.

Posteriormente, a representação visual servirá como referência para a construção da cena jogável.

---

## Esboço original no papel

O primeiro planejamento visual da fase será apresentado por meio do desenho realizado pela dupla.

Esse esboço demonstra a ideia inicial do ambiente e sua composição em perspectiva, servindo como base para o desenvolvimento das demais representações visuais.

<img width="1600" height="1200" alt="2f0c9be6-fb2e-452f-98d2-5ab1f1d8e0a3" src="https://github.com/user-attachments/assets/537ecc0f-1ab3-4223-98af-89e1ed99371d" />

---

## Representação visual gerada por IA

Depois do desenvolvimento do esboço, será apresentada uma representação visual criada com auxílio de inteligência artificial.

A imagem deverá utilizar o desenho como referência para representar o cenário de maneira mais próxima da aparência que se pretende alcançar no jogo.

Essa imagem não substitui o esboço original. Ela funciona como uma etapa intermediária do planejamento visual, mostrando como as ideias presentes no desenho podem ser transformadas em um ambiente visualmente mais elaborado.

<img width="1280" height="853" alt="image" src="https://github.com/user-attachments/assets/36e9c4b4-4cdc-477a-826d-4ab5a002c9be" />

---

## Cena jogável

A cena jogável será construída utilizando o planejamento apresentado no esboço e a representação visual como referências.

O ambiente será predominantemente escuro para destacar a iluminação da lanterna. O jogador poderá se movimentar pelo cenário enquanto procura os Gremlins escondidos.

A composição da fase deverá preservar a perspectiva planejada no desenho, adaptando os elementos para o ambiente do jogo.

---

# Telas principais

O jogo será organizado principalmente em **três telas**: o **Menu Inicial**, a **Fase Jogável** e os **Créditos**.

Essas telas representam os principais momentos da experiência e estão diretamente relacionadas ao fluxo de funcionamento do jogo.

---

## Menu Inicial

O **Menu Inicial** será a primeira tela apresentada ao jogador.

Ele funcionará como ponto de entrada para o jogo, permitindo que o jogador inicie uma partida.

O menu também será o ponto para o qual o jogador retornará depois que os créditos forem exibidos ao perder todas as vidas.

---

## Esboço original no papel

<img width="1600" height="1200" alt="7db5b2ef-dab9-46f2-b180-f8bb4399c461" src="https://github.com/user-attachments/assets/fd202ac4-0351-4ae4-bb21-bd2eb4f5eb58" />

---

## Representação visual gerada por IA
 
<img width="1280" height="853" alt="image" src="https://github.com/user-attachments/assets/ab48348f-6921-473b-b808-c917234181d6" />

---

## Fase Jogável

A **Fase Jogável** será o núcleo da experiência.

Nela, o jogador controlará o personagem dentro do cenário e utilizará a lanterna para procurar os Gremlins.

A iluminação reduzida do ambiente fará com que a lanterna seja essencial para localizar as criaturas.

Ao acertar um Gremlin com a luz, o inimigo será eliminado e a pontuação aumentará. Ao utilizar a lanterna incorretamente, o jogador perderá uma vida.

---

## Esboço original no papel

<img width="1600" height="1200" alt="2f0c9be6-fb2e-452f-98d2-5ab1f1d8e0a3 (1)" src="https://github.com/user-attachments/assets/f40a2fcd-593f-4be2-b028-6caf1a04e728" />

---

## Representação visual gerada por IA
 
<img width="1280" height="853" alt="image" src="https://github.com/user-attachments/assets/15f2874b-49e6-479a-b166-94a9e7563f39" />

---

## Créditos

A tela de **Créditos** será exibida quando o jogador perder todas as vidas.

Ela apresentará as informações relacionadas aos responsáveis pelo desenvolvimento do projeto.

Após a exibição dos créditos, o jogo retornará automaticamente ao **Menu Inicial**, permitindo que o jogador inicie uma nova partida.

---

## Esboço original no papel

<img width="1600" height="976" alt="image" src="https://github.com/user-attachments/assets/048b337e-f73d-4363-9310-57d0e255db0a" />

---

## Representação visual gerada por IA
 
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/0269fd8d-1fc5-453a-a774-b1025a76e8ec" />

---

# Conceitos de desenvolvimento

O projeto utilizará diferentes conceitos fundamentais de desenvolvimento de jogos.

A **interação por teclado e mouse** será utilizada para controlar o personagem e direcionar a lanterna. As **colisões** serão responsáveis por controlar a interação do personagem com paredes e outros elementos do cenário.

A **física** será aplicada aos objetos que necessitarem de comportamento físico dentro do ambiente. As **junções** serão utilizadas para estabelecer relações entre determinados objetos e seus movimentos.

O **Raycast** será utilizado na mecânica da lanterna para identificar o que está sendo atingido pela direção da luz e verificar se o elemento atingido é um Gremlin.

A **iluminação** será utilizada para construir o ambiente escuro da fase e fazer com que a lanterna tenha importância tanto visual quanto funcional.

A **orientação a objetos** será aplicada na organização do código, permitindo que os diferentes elementos do jogo sejam estruturados em classes e objetos com funções específicas.

---

# Funcionamento geral

A experiência começa no **Menu Inicial**, onde o jogador poderá iniciar uma partida.

Após iniciar o jogo, o jogador será encaminhado para a **Fase Jogável**. Dentro dela, deverá procurar os Gremlins utilizando a lanterna.

Quando a luz atingir corretamente um Gremlin, ele será eliminado e a pontuação será aumentada.

Quando a lanterna for utilizada incorretamente, o jogador perderá uma vida.

Caso o jogador perca todas as vidas, a partida será encerrada e a tela de **Créditos** será apresentada.

Depois dos créditos, o jogo retornará ao **Menu Inicial**, permitindo que o jogador comece novamente.

---

## Resumo

**Gremlins: Night Light** é uma experiência inspirada no universo de *Gremlins* na qual o jogador utiliza uma lanterna para encontrar e eliminar Gremlins escondidos em um cenário escuro.

O desenvolvimento visual da fase parte de um **esboço feito no papel**, que será utilizado como referência para uma **representação visual gerada por IA** e, posteriormente, para a construção da cena jogável.

O jogo será composto principalmente pelas telas de **Menu Inicial, Fase Jogável e Créditos**. Durante a fase, o jogador deverá eliminar os Gremlins para obter pontos e utilizar a lanterna com precisão para evitar perder suas vidas.

Quando todas as vidas forem perdidas, os créditos serão apresentados e o jogador retornará ao Menu Inicial para poder iniciar uma nova partida.
