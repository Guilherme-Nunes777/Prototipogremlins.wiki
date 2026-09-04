## 1. Apresentação

A programação de **Gremlins: Night Light** é responsável por transformar as mecânicas planejadas em comportamentos funcionais dentro do jogo.

O código controla as ações do jogador, o funcionamento da lanterna, a identificação dos Gremlins, a pontuação, as vidas e a transição entre as diferentes telas da experiência.

A estrutura do projeto busca manter cada responsabilidade organizada, facilitando o desenvolvimento, os testes e possíveis alterações futuras.

---

## 2. Organização da Programação

A programação é dividida de acordo com as diferentes funções necessárias para o funcionamento do jogo.

O jogador possui comportamentos relacionados à movimentação e à interação com a lanterna. Os Gremlins possuem comportamentos relacionados à sua identificação e eliminação. Outros sistemas são responsáveis pelo controle da pontuação, das vidas e das telas.

Essa divisão evita que toda a lógica do jogo fique concentrada em um único código e facilita a manutenção do projeto.

---

## 3. Programação do Jogador

O jogador é responsável pelas principais ações realizadas durante a fase.

Seu código controla as entradas realizadas pelo usuário e permite que ele interaja com o ambiente e utilize a lanterna.

A movimentação e as ações do jogador são vinculadas aos dispositivos de entrada definidos para o projeto, utilizando teclado e/ou mouse.

O jogador também possui informações relacionadas à quantidade de vidas e à pontuação obtida durante a partida.

---

## 4. Programação da Lanterna

A lanterna possui uma lógica própria para controlar sua direção e sua interação com o cenário.

Quando o jogador direciona a lanterna, o sistema utiliza a direção correspondente para realizar a verificação dos objetos encontrados à frente.

O raycast é utilizado nesse processo para identificar o objeto atingido.

Caso o objeto identificado seja um Gremlin, o sistema executa a lógica de eliminação e adiciona pontos ao jogador. Caso a utilização seja considerada incorreta, o sistema realiza a perda de uma vida.

---

## 5. Programação dos Gremlins

Cada Gremlin presente na fase é tratado como um objeto que pode ser identificado pelo sistema da lanterna.

Os Gremlins possuem as características necessárias para que o jogo consiga diferenciá-los dos demais elementos do cenário.

Quando um Gremlin é atingido corretamente pela lanterna, seu estado é alterado e ele deixa de participar da partida.

Essa organização permite que cada Gremlin seja tratado individualmente sem precisar criar uma lógica completamente diferente para cada objeto.

---

## 6. Sistema de Pontuação

A pontuação é controlada por uma variável responsável por armazenar a quantidade de pontos obtidos durante a partida.

Quando o jogador elimina corretamente um Gremlin, o sistema identifica o acerto e atualiza o valor da pontuação.

O valor atualizado pode então ser apresentado na interface da fase para que o jogador acompanhe seu desempenho.

Esse sistema permanece ativo durante a partida e é reiniciado quando uma nova partida é iniciada.

---

## 7. Sistema de Vidas

O sistema de vidas controla a quantidade de tentativas disponíveis para o jogador.

Quando ocorre uma utilização incorreta da lanterna, o código reduz a quantidade de vidas.

Depois da alteração, o indicador presente na interface é atualizado para apresentar a nova quantidade disponível.

Quando o número de vidas chega a zero, o sistema identifica o fim da partida e inicia o processo de encerramento, direcionando o jogador para os créditos.

---

## 8. Raycast e Identificação

O raycast é utilizado como mecanismo de detecção para a lanterna.

A programação verifica o resultado da detecção e analisa qual objeto foi atingido.

Quando o objeto possui a identificação correspondente a um Gremlin, o código executa o comportamento relacionado ao acerto.

Essa abordagem permite que a interação seja baseada na direção real da lanterna, fazendo com que o jogador precise apontar corretamente para o alvo.

---

## 9. Controle das Telas

A programação também é responsável pela organização das diferentes telas do projeto.

O Menu Inicial funciona como ponto de entrada. A partir dele, o jogador inicia a experiência e chega à fase jogável.

Durante o término da partida, quando todas as vidas são perdidas, o código realiza a transição para os Créditos.

Depois da apresentação dos Créditos, o jogo retorna ao Menu Inicial.

Esse controle garante que as diferentes partes da experiência funcionem de maneira integrada.

---

## 10. Reinício da Partida

Quando uma nova partida é iniciada pelo Menu Inicial, os valores relacionados à partida precisam ser restaurados.

As vidas retornam ao valor inicial definido pelo projeto e a pontuação é reiniciada.

Os Gremlins também precisam estar novamente disponíveis na fase para que o jogador possa realizar uma nova tentativa.

Dessa forma, cada partida começa em um estado inicial consistente, sem carregar os resultados da partida anterior.

---

## 11. Programação Orientada a Objetos

A programação orientada a objetos é utilizada para estruturar os elementos do projeto de maneira organizada.

Cada objeto pode possuir suas próprias propriedades e comportamentos, permitindo separar responsabilidades entre diferentes componentes.

O jogador, os Gremlins e os sistemas responsáveis pela partida podem ser organizados dessa maneira, facilitando a comunicação entre os diferentes elementos.

Esse modelo também permite reutilizar estruturas de código e realizar alterações específicas sem modificar todo o funcionamento do jogo.

---

## 12. Integração entre os Sistemas

A programação conecta os diferentes sistemas utilizados durante a partida.

A entrada do jogador controla suas ações. A lanterna utiliza a direção definida pelo jogador para realizar o raycast. O resultado do raycast determina se houve interação com um Gremlin.

Quando ocorre um acerto, o Gremlin é eliminado e a pontuação é atualizada.

Quando ocorre uma utilização incorreta da lanterna, o sistema reduz uma vida.

Caso as vidas cheguem a zero, o sistema encerra a partida e realiza a transição para os Créditos.

Assim, cada sistema possui uma responsabilidade específica, mas todos trabalham em conjunto para formar a experiência completa.

---

## 13. Testes e Ajustes

Durante o desenvolvimento, os sistemas precisam ser testados individualmente e posteriormente em conjunto.

Os testes devem verificar se a lanterna está funcionando corretamente, se o raycast identifica os objetos esperados, se os Gremlins são eliminados após um acerto, se a pontuação é atualizada e se as vidas são reduzidas corretamente.

Também é necessário verificar as transições entre Menu Inicial, Fase Jogável e Créditos, garantindo que o jogador consiga iniciar uma nova partida depois do encerramento da anterior.

Esses testes permitem encontrar erros de programação e realizar os ajustes necessários antes da versão final.

---

## 14. Resultado Esperado

A programação final deve permitir que o jogador tenha uma experiência consistente desde o início até o encerramento da partida.

O Menu Inicial deve iniciar corretamente o jogo, a fase deve responder às ações do jogador e os sistemas de lanterna, Gremlins, pontuação e vidas devem funcionar de maneira integrada.

Ao perder todas as vidas, a partida deve ser encerrada, os Créditos devem ser apresentados e, posteriormente, o jogador deve retornar ao Menu Inicial.

Dessa forma, a programação sustenta todo o funcionamento da experiência desenvolvida.

---

## 15. Resumo

A programação de **Gremlins: Night Light** integra os principais elementos do projeto.

Ela controla o jogador, a lanterna, o raycast, os Gremlins, a pontuação, as vidas e as transições entre as telas.

A utilização de programação orientada a objetos permite organizar esses componentes em diferentes responsabilidades, enquanto os testes garantem que os sistemas funcionem corretamente quando integrados.

O resultado esperado é um jogo em que todas as mecânicas definidas no projeto funcionem de forma conjunta e o fluxo entre **Menu Inicial, Fase Jogável e Créditos** ocorra corretamente.
