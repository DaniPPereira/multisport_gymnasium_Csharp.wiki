# Project Planning #

## Technical Architecture ##

Os recursos "Agregação de horário escolar com o horário extracurricular" e "Receber/Atualizar progresso físico" apenas
precisam de ser acessíveis de qulquer dispositivo com acesso a internet. Não  requerendo uma resposta imediata e rápida, 
logo estarão implementadas como uma aplicação web.

Por outro lado, os recursos "Desbloquear cacifos" e "Ginásio e aluguer de campos desportivos" têm como requiremento
principal: Rapidez e que estejam 24/7 operacionais.

![346138553-arquitetura](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/10537c7d-b40c-427d-8205-2955dac0b896)

## Product Backlog (PB) preparation ##

Neste projeto, o product backlog é feito através de Use Cases.

A optimização dos UC's é a tarefa de designar o nível de prioridade de cada item da PB, ordenando cada um por nível de prioridade. Assim, os de maior nível de prioridade, são desenvolvidos primeiro. Utilizando a técnica MoSCoW, com 4 níveis de prioridade: Must, Should, Could, Would/Won't.

<table>
  <tr>
    <th>UC Code</th>
    <th>UC Name</th>
    <th>Priority</th>
  </tr>
  <tr>
    <td>UC1.01</td>
    <td>Marcar data de treino/teste físico</td>
    <td>Must</td>
  </tr>
  <tr>
    <td>UC1.04</td>
    <td>Informações de utilizador</td>
    <td>Must</td>
  </tr>
  <tr>
    <td>UC1.05</td>
    <td>Pagamentos</td>
    <td>Must</td>
  </tr>
  <tr>
    <td>UC1.06</td>
    <td>Desbloqueio de cacifos</td>
    <td>Must</td>
  </tr>
  <tr>
    <td>UC1.02</td>
    <td>Cancelar marcação</td>
    <td>Should</td>
  </tr>
  <tr>
    <td>UC1.04</td>
    <td>Cancelar Aluguer</td>
    <td>Should</td>
  </tr>
  <tr>
    <td>UC2.01</td>
    <td>Validar marcações</td>
    <td>Should</td>
  </tr>
  <tr>
    <td>UC2.02</td>
    <td>Validar pagamento</td>
    <td>Should</td>
  </tr>
  <tr>
    <td>UC2.03</td>
    <td>Imprimir comprovativo</td>
    <td>Should</td>
  </tr>
  <tr>
    <td>UC2.04</td>
    <td>Validar aluguer</td>
    <td>Should</td>
  </tr>
</table>


## Project Roadmap ##

Este projeto será lançado em 3 partes

<table>
  <tr>
    <th>Date</th>
    <th>Release</th>
    <th>Features</th>
    <th>Sprint_Nr</th>
  </tr>
  <tr>
    <td>3 Janeiro</td>
    <td>RO1 Sistema de marcações e aluguer</td>
    <td>marcação de aulas, campos desportivos, ginásio, cancelamentos</td>
    <td>06</td>
  </tr>
  <tr>
    <td>9 Março</td>
    <td>RO2 Funcionalidades utilizador</td>
    <td>progresso físico, updates, informações</td>
    <td>09</td>
  </tr>
  <tr>
    <td>24 Julho</td>
    <td>RO3 Reports</td>
    <td>Reports e feedbacks, UI design</td>
    <td>12</td>
  </tr>
</table>


## Class model ##

Baseado no modelo de domínio, necessitamos de desenvolver um diagrama de classes detalhado. O diagrama não precisa de estar completo, contudo deve comprometer grande parte das classes involvidas em casos de uso de alta prioridade. O diagrama de classes também inclui as classes de limites e controle para esses mesmos casos de uso.


![3331463909-Screenshot_1](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/b74bc66e-e395-4628-b026-74d1845489b3)
