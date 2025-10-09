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
