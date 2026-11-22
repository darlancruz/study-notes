
## O Nível da Microarquitetura: ULA, UC e Registradores

A máquina não é inteligente. Ela não entende texto, imagens, sons, nem mesmo matemática. Tudo que faz é reagir a pequenas variações de tensão elétrica de forma rápida.  Dessa forma, para entender como o computador é possível, apesar de suas limitações, é preciso explorar o funcionamento da camada de microarquitetura. 

No nível de microarquitetura é onde se encontram os circuitos responsáveis por realizar as operações mais básicas do computador. Nessa camada se encontra um circuito chamado ULA — Unidade Lógica Aritmética, ela é basicamente o músculo físico da máquina, um amontoado complexo de portas lógicas, dedicada a realizar operações primitivas, do tipo lógico (AND, OR...) e fazer adição (adição matemática, com o vai-um).

Ao redor da ULA, formando o que é chamado de "caminho de dados", encontram-se uma coleção de (em geral) 8 a 32 registradores que formam uma memória local de curto prazo para armazenar os dados que estão sendo processados naquele exato nanossegundo. Diferente de outras memórias como a RAM, os registradores est]ao fundidos fisicamente ao lado da ULA, para garantir velocidade na realização das operações.

Para que a ULA realize as operações, é preciso que haja um orquestrador, responsável pode coordenar quais operações serão realizadas e quais dados serão necessários. Nesse momento, entra a Unidade de Controle (UC).

A ULA é atravessada por fios de cobre conhecidos como "linhas de controle". São como linhas de trilhos ferroviários. A UC é quem opera as alavancas para mudar a direção dos trilhos, e decidir quais operações a ULA irá realizar. Então, dependendo de quais linhas recebem tensão elétrica, os dados serão operados de maneira diferente.

	Por exemplo: se a Unidade de Controle mandar tensão pela linha F0 e cortar a da linha F1, a eletricidade passa por um conjunto de portas lógicas que resulta, uma adição aritmética. Mas se ela inverter, mandar tensão na F1 e cortar a F0, essa mesma eletricidade é desviada e vai pra outras portas lógicas que vão fazer uma operação AND.

Não existe código rodando nesse nível, existe apenas o redirecionamento dos elétrons em tempo real. 

## MPC, MIR, Inanição do Processador e o Nível ISA

Para gerenciar a busca e a decodificação das instruções que a ULA vai utilizar, o 