## 1. Apresentação

As mecânicas de **Gremlins: Night Light** foram desenvolvidas para transformar a ideia principal do projeto em uma experiência interativa.

O jogador utiliza uma lanterna para localizar os Gremlins presentes no cenário. A partir dessa ação são trabalhados diferentes sistemas, como detecção de objetos, iluminação, pontuação e gerenciamento de vidas.

Além das mecânicas diretamente relacionadas à jogabilidade, o projeto utiliza conceitos de desenvolvimento de jogos como **colisões, física, junções, raycast, iluminação e programação orientada a objetos**.

---

## 2. Sistema da Lanterna

A lanterna é o principal elemento da jogabilidade.

Durante a fase, o jogador controla a direção da iluminação para procurar os Gremlins escondidos no ambiente. A luz funciona como uma ferramenta de identificação dos objetos presentes no cenário.

Quando o jogador direciona corretamente a lanterna para um Gremlin, o jogo identifica a interação e elimina o Gremlin.

A lanterna também é responsável por criar a principal característica visual da fase, já que o ambiente permanece predominantemente escuro e a área iluminada pelo jogador ganha maior destaque.

---

## 3. Detecção por Raycast

O **raycast** é utilizado para detectar o objeto que está sendo atingido pela direção da lanterna.

A partir da posição e da direção determinadas pelo jogador, o sistema verifica se o feixe está encontrando um Gremlin.

Quando o objeto detectado corresponde a um Gremlin, a ação correta é executada e o inimigo é eliminado.

Esse sistema permite transformar o direcionamento da lanterna em uma interação precisa com os objetos presentes na fase.

---

## 4. Sistema de Pontuação

O sistema de pontuação registra os acertos realizados pelo jogador.

Sempre que um Gremlin é atingido corretamente pela lanterna, uma quantidade de pontos é adicionada à pontuação atual.

A pontuação permanece associada à partida enquanto o jogador continua na fase, permitindo acompanhar seu desempenho.

Esse sistema também cria um objetivo adicional além de simplesmente completar a fase: o jogador pode tentar eliminar os Gremlins de maneira eficiente e obter uma pontuação maior.

---

## 5. Sistema de Vidas

O jogador possui um número limitado de vidas.

Quando a lanterna é utilizada incorretamente, o jogador perde uma vida. Essa consequência faz com que seja necessário ter atenção durante a utilização da lanterna.

O indicador de vidas deve apresentar a quantidade restante de forma clara, utilizando **corações ou um número**.

Não são utilizados ícones de Gremlins sobre as vidas.

Quando a quantidade de vidas chega a zero, a partida é encerrada e o jogo passa para a tela de Créditos.

---

## 6. Colisões

As colisões são utilizadas para controlar a interação física entre determinados objetos presentes na fase.

Elas permitem que o jogo reconheça quando diferentes elementos da cena entram em contato ou quando o jogador encontra limites definidos no ambiente.

Esse sistema contribui para que o cenário possua limites e comportamentos coerentes durante a movimentação do jogador.

---

## 7. Física

O sistema de física é utilizado nos elementos que necessitam de comportamento físico dentro do ambiente.

Ele permite controlar propriedades relacionadas ao movimento e à interação dos objetos, de acordo com a necessidade de cada elemento da fase.

A utilização da física também demonstra a aplicação de conceitos fundamentais de desenvolvimento de jogos dentro do projeto.

---

## 8. Junções (Joints)

As **junções**, ou *joints*, são utilizadas para estabelecer relações entre determinados objetos.

Elas permitem conectar elementos e definir restrições de movimento ou comportamento entre eles quando necessário.

Sua utilização faz parte dos conceitos de desenvolvimento solicitados para o projeto e contribui para demonstrar diferentes formas de interação entre objetos dentro da engine.

---

## 9. Sistema de Iluminação

A iluminação possui uma função tanto visual quanto funcional no jogo.

O cenário é construído com uma iluminação reduzida para criar a atmosfera de suspense desejada. Nesse ambiente, a lanterna do jogador se torna uma das principais fontes de luz utilizadas durante a fase.

A iluminação também está diretamente relacionada à mecânica principal, pois o jogador precisa utilizar a luz para encontrar os Gremlins.

Dessa forma, a iluminação não é apenas um recurso estético, mas também um elemento importante da jogabilidade.

---

## 10. Interação por Teclado e Mouse

O jogo utiliza sistemas de entrada para permitir que o jogador controle sua experiência.

O teclado e/ou mouse são utilizados de acordo com a implementação escolhida para controlar as ações necessárias durante a partida.

Essas entradas permitem que o jogador interaja com o jogo e controle a utilização da lanterna, tornando suas ações diretamente responsáveis pelos resultados obtidos durante a fase.

---

## 11. Programação Orientada a Objetos

A programação orientada a objetos é utilizada para organizar os diferentes elementos e comportamentos do jogo.

Objetos relacionados ao jogador, lanterna, Gremlins, pontuação, vidas e outros componentes podem possuir suas próprias propriedades e comportamentos.

Essa organização facilita a manutenção do código e permite separar responsabilidades dentro do projeto.

A utilização desse conceito também torna o desenvolvimento mais estruturado, evitando concentrar toda a lógica do jogo em um único sistema.

---

## 12. Integração dos Sistemas

As diferentes mecânicas trabalham em conjunto durante a partida.

A entrada do jogador controla a lanterna, a iluminação apresenta visualmente o feixe de luz e o raycast verifica o objeto atingido.

Quando um Gremlin é identificado corretamente, ele é eliminado e a pontuação é atualizada. Quando ocorre uma utilização incorreta da lanterna, uma vida é removida.

Esses sistemas permanecem conectados durante toda a fase até que o jogador elimine os Gremlins ou perca todas as vidas.

---

## 13. Relação com os Requisitos do Projeto

As mecânicas desenvolvidas permitem aplicar os principais conceitos solicitados para o desenvolvimento do jogo:

* **Teclado e/ou mouse:** interação do jogador com o jogo.
* **Colisões:** controle de contatos e limites entre objetos.
* **Física:** comportamento físico de elementos da cena.
* **Junções (Joints):** conexão e restrição entre objetos.
* **Raycast:** identificação dos objetos atingidos pela lanterna.
* **Iluminação:** construção da atmosfera e funcionamento da lanterna.
* **Programação orientada a objetos:** organização dos objetos e sistemas do jogo.

Dessa maneira, os requisitos técnicos não são utilizados apenas de forma demonstrativa, mas são integrados ao funcionamento da experiência.

---

## 14. Resumo

As mecânicas de **Gremlins: Night Light** são organizadas em torno da utilização da lanterna.

O jogador deve direcionar a luz para encontrar os Gremlins. Os acertos são identificados por meio do sistema de raycast, eliminam os Gremlins e aumentam a pontuação. O uso incorreto da lanterna reduz as vidas disponíveis.

A fase também utiliza iluminação, colisões, física, junções, entrada por teclado e/ou mouse e programação orientada a objetos.

A integração desses sistemas transforma o conceito inicial do projeto em uma experiência jogável e permite demonstrar os diferentes conhecimentos técnicos exigidos na atividade.
