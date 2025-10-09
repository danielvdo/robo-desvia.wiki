# Etapa 1: Montagem do Carrinho

Recebemos os kits para iniciar a construção do carrinho, contendo:

3 rodas (incluindo 1 roda boba);

1 placa controladora;

8 baterias, entre outros componentes.

Durante a montagem, tivemos algumas dificuldades para encaixar as rodas, mas conseguimos resolver.
Já instalamos as baterias e, no momento, a próxima etapa é conectar os fios para que o carrinho funcione.

---

# Etapa 2: Soldagem dos Fios

Esta etapa descreve o processo de soldagem e ligação dos fios entre baterias, motores, sensores de fim de curso e a chave geral.

Preparação Inicial

O fio negativo de um dos suportes de bateria estava curto → foi necessário usar um extensor para aumentar o comprimento.
Os sensores de fim de curso foram colados na parte superior da placa, um em cada canto.

## Lado Esquerdo:

Soldar o fio positivo da bateria esquerda no motor esquerdo.

Soldar um fio do motor esquerdo até o Comum (C) do sensor de fim de curso direito.

Estender o fio negativo da bateria esquerda e soldar no Terminal 1 (T1) do sensor de fim de curso direito.

## Lado Direito:

Soldar o fio negativo da bateria direita no motor direito.

Soldar o fio do motor direito no Comum (C) do sensor de fim de curso esquerdo.

Soldar o fio positivo da bateria direita no Terminal 2 (T2) do sensor de fim de curso direito.

## Conexões Entre Sensores:

Soldar um fio ligando T1 do sensor direito com T1 do sensor esquerdo.

Soldar um fio ligando T2 do sensor direito com T2 do sensor esquerdo.

Soldar um fio unindo o positivo da bateria esquerda com o negativo da bateria direita.

## Chave Geral (Interruptor) Foi definido:

Comum (C) → entrada principal.

Terminal 2 (T2) → saída de controle.

### Conexões:

Soldar um fio do T2 da chave geral até o negativo do motor direito.
Soldar outro fio do Comum da chave geral até o Comum (C) do sensor de fim de curso esquerdo (ou seja, comum com comum).

## Resumo Final

Lado esquerdo → positivo da bateria no motor, negativo estendido até T1 do sensor direito.

Lado direito → negativo da bateria no motor, positivo da bateria no T2 do sensor direito.

Motores interligados aos Comuns dos sensores opostos.

Sensores interligados entre si (T1↔T1 e T2↔T2).

Baterias interligadas (+ da esquerda com - da direita).

Chave geral controla o circuito ligando motor direito e sensor esquerdo.

---

# Etapa 3: Robô Desvia Finalizado

Durante a montagem final, foi necessário refazer toda a fiação do carrinho, pois os fios estavam conectados de forma incorreta.
O objetivo foi reorganizar tudo da maneira mais clara e funcional possível.

### Etapas de Soldagem:

Motores e Sensores

Um fio foi soldado no pino A do Motor A e no pino A do Motor B.

Cada fio foi ligado ao Comum de cada sensor (esquerdo e direito).

O fio positivo da bateria esquerda foi soldado no pino do meio do sensor esquerdo.

O fio negativo da bateria direita foi soldado no pino direito do sensor direito.

Foi soldado um fio ligando o pino direito do sensor direito ao pino esquerdo do sensor esquerdo.

Outro fio foi soldado ligando o pino do meio do sensor esquerdo ao pino do meio do sensor direito.

Motores (pino B)

### Dois fios pequenos foram soldados:

Um no pino B do Motor A.

Outro no pino B do Motor B.

Alimentação


O fio negativo da bateria esquerda e o fio positivo da bateria direita foram unidos aos fios já soldados nos motores (pino B).

### Resultado: 

uma soldagem conjunta de 4 fios.

Testes e Ajustes

**Primeiro teste:** apenas uma das rodas girou.

**Segundo teste:** ao pressionar o sensor, apenas uma roda funcionava.

**Correção:** foi necessário inverter os fios do motor esquerdo (o fio que estava no pino A foi movido para o pino B).

## Resultado Final:

Após os ajustes, o Robô Desvia funcionou com sucesso!

O sistema de sensores e motores respondeu corretamente, permitindo que o carrinho desviasse de obstáculos.
