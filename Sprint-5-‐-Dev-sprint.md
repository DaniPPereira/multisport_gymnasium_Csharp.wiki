# Sprint planning and development #

Durante o planeamento do sprint, os casos de uso de alta prioridade são detalhados por meio do desenvolvimento de narrativas. Para cada caso de uso, o conjunto de histórias de usuário deve completar o comportamento completo do caso de uso. Este documento apresenta também os artefactos de design de projeto desenvolvidos para dar suporte ao desenvolvimento de software. Considerando o UC de alta prioridade na tabela de priorização, foi selecionada a UC Reservas (UC1.01).

## Use case: Reservas UC1.01 ##
Para cada UC, precisamos desenvolver a narrativa, detalhar as possibilidades dos utilizadores e escrever a lista de testes de aceitação.

## Narrative of UC1.01

Basic Flow | Alternative Flow
-----|-----
1. Escolher entre os espaços disponíveis | A1. Selecionar outro 
2. Escolher horários para utilizar o espaço | A2. Selecionar outra hora/dia
3. Definir a quantidade de utilizadores | A3. Campo indisponível na data colocada
4. Efetuar pagamento | A4. Efetuar pagamento do aluguer do campo
5. Atualizar dados de utilizador | A5. Visualizar alterações 


## User stories for UC1.01

Cada *User story* forma um item de trabalho com um valor para o cliente.

**US1.1a** - Como utilizador, quero escolher o espaço onde quero realizar o meu treino.

**US1.1b** - Como utilizador, quero ver os horários para que possa escolher o dia e hora que quero treinar.
 
**US1.1c** - Como utilizador, quero escolher quantas pessoas vão estar presentes.

**US1.1d** - Como utilizador, quero efetuar o pagamento dos meu alugueres na data proposta para que não tenha multas.

**US1.1e** - Como utilizador, quero efetuar testes físicos para ver o meu progresso físico.
 
## Sprint Planning

A tabela seguinte inclui todos os US dos UC's anteriores. BF significa *Basic Flow*, A# significa *Alternative flows*. 

Use Case | User Story | Flows | Estimate | 5th SB
-----|----- -----|----- -----|----- -----|-----
1.1 Reservas | 1.1a Espaço para treinar | BF, A1 | 1d |  X
1.1 Reservas | 1.1b Selecionar horário | BF, A2, A3 | 1d |  X
1.1 Reservas | 1.1c Escolher campo | BF, A1, A3 | 2d |  X
1.1 Reservas | 1.1d Efetuar pagamento | BF, A4 | 10h |
1.1 Reservas | 1.1e Progressos Fisicos | BF, A5 | 5d | 


## Acceptance tests for US1.1a Espaco para treinar (Reservas)

* Tentar alugar campo/ginasio que nao exista
* Verificar se a reserva foi designada ao utilizador correto com sucesso
* Verificar se o saldo foi atualizado
* Verificar se a reserva foi marcada para a data correta

## Acceptance tests for US1.1b Selecionar horario (Reservas)

* Tentar reservar para dias anteriores ao dia atual
* Tentar reservar para uma data fora da(o) hora/dia operacional do complexo desportivo
* Verificar se o horario foi marcado para a data correta

## Accpetance tests for US1.1c Escolher campo (Reserva)

* Tentar escolher um campo ja escolhido no mesmo horario por outro utilizador
* Tentar escolher um campo em manutencao

## Acceptance tests for US1.1d Efetuar Pagamento (Reservas)

* Tentar pagar uma reserva sem saldo suficiente

## Accpetance tests for US1.1e Progressos fisicos (Reservas)

* Atualizar o progresso fisico fora de horas operacionais do sistema/complexo desportivo
* Introduzir dados invalidos/impossiveis (ao submeter kilos, por letras em vez de numeros)



## Mockup for UC1.01 ##

![1858696135-frontpage](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/37926112-b539-4651-8238-51b3efdd3cf2)
![2851120785-reservepage](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/b0fce829-a2b8-4538-af18-010554191930)


## State diagram ##
![3669736411-Activity Diagram - Order Processing State Machine Diagram](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/710f0176-2f6f-42f2-a542-d0c06e48f5d4)


