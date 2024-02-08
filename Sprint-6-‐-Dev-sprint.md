[Voltar para Home](https://bitbucket.org/manuelfernandes02/repo_g09/wiki/Home)

# Sprint planning and development #

Este documento inclui o planeamento do sprint e os artefactos de design desenvolvidos para dar suporte ao desenvolvimento de software. A UC de alta prioridade escolhida para a tabela de priorização, foi o UC Validar marcações (UC2.01).

## Use Case Validar marcações(UC2.01) ##
Abaixo estarão os detalhes do UC 2.01.

## Narrative of UC2.01 ##

Basic Flow | Alternative Flow
-----|-----
1. Procurar nome do utilizador | A1. Utilizador não está registado
2. Mostrar reserva | A2. A reserva não foi efetuada
3. Visualizar espaço reservado | A3. Usuário reservou dois espaços na mesma hora
4. Verificação da presença do usuário à sua reserva | A4. Usuário não compareceu

## User stories for UC2.01 ##

Cada história de usuário forma um item de trabalho que é de valor claro para o cliente.

**US2.1a** -Como funcionário, quero validar a reserva do utente para poder confirmar que este pode usufruir das instalações.

**US2.1b** -Como funcionário, quero validar a reserva do utente para poder confirmar que ele existe na plataforma, se este tem os pagamentos em dia e para ver as reservas efetuadas anteriormente.

**US2.1c** -Como funcionário, quero visualizar os espaços reservados, pois só é possível uma reserva em cada espaço durante certo período de tempo.

**US2.1d** -Como funcionário, quero visualizar se o usuário apareceu à sua reserva para saber se este será multado ou não.

## Sprint planning ##

A próxima tabela inclui todas as histórias de usuários dos casos de uso que foram divididos anteriormente. BF significa Basic flow e A#  Alternative flow. O 3º Sprint Backlog (SB) incluirá o UCS marcado com um "X".

Use Case | User Story | Flows | Estimate | 5th SB
-----|----- -----|----- -----|----- -----|-----
1.1 Reservas | 1.1d Efetuar pagamento | BF, A4 | 10h |  
2.1 Validar marcações | 2.1a Validar reserva | BF, A1 | 2d |  X
2.1 Validar marcações | 2.1b Visualizar dados | BF, A1, A2, A3, A4 | 5d |  X
2.1 Validar marcações | 2.1c Visualizar reservas | BF, A2, A3 | 10h |
2.1 Validar marcações | 2.1d Verificar presença | BF, A2,A4 | 8h |

## Acceptance tests for US2.1a ##

* tentar diferentes usernames, incluindo nomes inválidos
* tentar o username com uma ou várias reservas para o dia marcado
* tentar o username com uma ou várias reservas para o dia marcado e dias seguintes
* verificar se a reserva foi validada corretamente

## Interface mockups

Os mockups de interface ajudam a entender melhor as funcionalidades aplicadas.


## Mockup for UC2.01
A figura abaixo representa o mockup da UC2.01, Validar Marcação. O funcionar tem acesso a um painel que transmite as marcações de um utilizador. 
![4266643422-Screenshot_8](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/7f7e619c-9d59-486f-96c6-30301ff14aa0)


## Validate Reserves (UC2.01) Sequence Diagram ##
![1914521074-Sequence Diagram - Hotel Reservation](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/3ffe32bb-a1d8-4199-9452-c5e413e7c8a3)


