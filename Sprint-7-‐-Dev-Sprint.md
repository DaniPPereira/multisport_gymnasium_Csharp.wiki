# Sprint planning and development #

Este documento inclui o planeamento do sprint e os artefactos de design desenvolvidos para dar suporte ao desenvolvimento de software. A UC de alta prioridade escolhida para a tabela de priorização, foi o UC Validar marcações (UC1.04).

## Use Case Ver Detalhes(UC1.04) ##
Abaixo estarão os detalhes do UC 1.04.

## Narrative of UC1.04 ##

Basic Flow | Alternative Flow
-----|-----
1. Procurar resevas efetuadas | A1. Não foram efetuadas reservas
2. Mostrar dados físicos | A2. Não foram efetuados testes físicos
3. Visualizar plano de treino | A3. Escolher plano de treino
4. Visualizar horários compostos| A4. Horário composto não foi elaborado

## User stories for UC1.04 ##

Cada User story forma um item de trabalho com um valor para o cliente.

US1.05a - Como utilizador, quero ver as minhas reservas para confirmar que estão marcadas na data correta.

US1.05b - Como utilizador, quero ver os meus dados físicos para ver a minha evolução ao longo dos treinos.

US1.05c - Como utilizador, quero ver os meus planos de treino, caso opte por fazer um dos mesmos.

US1.05d - Como utilizador, quero ver os horários compostos para conciliar os meus treinos com o horário escolar.

## Sprint Planning ##

Case | User Story | Flows | Estimate | 5th SB
-----|----- -----|----- -----|----- -----|-----
1.04 Ver detalhes | 1.04a Verificar reservas | BF, A1 | 1h |
1.04 Ver detalhes | 1.04b Verificar dados físicos | BF, A2 | 1d |  
1.04 Ver detalhes | 1.04c Verificar planos de treino | BF, A3 | 3d |
1.04 Ver detalhes | 1.04d Verificar horários compostos | BF, A4 | 2d |

## Acceptance tests for UC1.04a Verificar Reservas

* O utilizador não tem reservas
* Tentar verificar as reservas enquanto *logado* como um funcionário
* Tentar ver reservas de um utilizador diferente ao que está *logado*

## Acceptance test for UC1.04b Verificar Dados Físicos

* Tentar ver dados físicos de outro utilizador
* Tentar ver dados sem ter feito treinos ou atualizar dados físicos

## Acceptance test for UC1.04c Verificar planos de treino

* Tentar ver plano de treino sem ter feito um
* Tentar ver plano de treino de um utilizador diferente

## Acceptance test for UC1.04d Verificar horários compostos

* Tentar ver o horário composto sem ter horário escolar
* Tentar ver o horário composto sem ter marcado nenhum treino
* Verificar se o horário está corretamente conciliado

## Validate Reserves (UC1.04) Sequence Diagram ##
![2090022672-Sequence Diagram - Sprint07](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/df7463cf-7e82-4cde-9a5e-d4752f367e49)

## MockUps ##

![1897507679-MockUp1](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/12cec715-18e4-4391-b292-7a674ac54aa8)
![2089547334-MockUp2](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/bbbeed37-fbfb-4f1b-8e2f-0e1066d73064)
![1332850962-MockUp3](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/42a1292e-cb99-4c1c-bbf0-9ba4e8820d05)

## Class Diagram ##

![3946856932-Class Diagram - Sales Order System](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/b870867f-6bbb-4eed-9234-7c5a80772a40)

