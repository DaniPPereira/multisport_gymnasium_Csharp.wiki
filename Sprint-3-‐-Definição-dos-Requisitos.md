# Definição dos requisitos #
## Use Case (UC) model ##

O seguinte use case diagram mostra os use cases feitos pelo componente "Aquisição de informações/marcações".   

![846920287-Use Case Diagram](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/e56591da-c4b4-43df-899f-b75f54b8e97a)


O Use case do login fornecerá a autenticação do usuário e deverá ser implementado por um servidor de autenticação federado externo. De seguida estará uma breve descrição dos use cases implementados:

* **UC1.01- Marcar data de treino/teste físico**- O utilizador irá escolher na aplicação o horário que deseja realizar o seu treino, teste físico e tipo de treino (ginásio, aula de grupo…).

* **UC1.02- Cancelar marcação**- O utilizador poderá desmarcar o seu treino caso se tenha enganado a colocar a data ou caso não possa estar presente devido a algum imprevisto.

* **UC1.03- Aluguer de espaço (campos...)**- O utilizador poderá reservar um espaço para um jogo amigável através da aplicação.

* **UC1.04- Informações de utilizador**- O utilizador ao abrir a aplicação terá lá todos os seus dados, devido à mesma estar associada ao site do IPCA e onde estarão registadas as marcações, estatísticas físicas, planos e horários.

* **UC1.05- Pagamentos**- O utilizador poderá efetuar os pagamentos mensais ou de alugueres através da aplicação.

* **UC1.06- Desbloqueio de cacifos**- O utilizador poderá desbloquear o cacifo através da aplicação.

## Posto de serviço do pavilhão ##

O seguinte use case diagram mostra os use cases feitos pelo componente "Posto de serviço do pavilhão"

![1183486376-diagram2](https://github.com/DaniPPereira/multisport_gymnasium_Csharp/assets/95705913/2cada984-8716-4824-bb5e-91bff532dad8)


De seguida estará uma breve descrição de cada um dos use cases:

* **UC2.01- Validar marcações**- O funcionário verifica no sistema a marcação do utilizador.

* **UC2.02- Validar pagamento**- O funcionário verifica no sistema se o pagamento mensal ou do aluguer foi efetuado.

* **UC2.03- Imprimir comprovativo**- O funcionário imprime um talão com as informações do utilizador mais a informação do pagamento (isto apenas será necessário se o utilizador assim o desejar).

* **UC2.04- Validar aluguer**- O funcionário verifica através do sistema se o aluguer foi efetuado.

## Requisitos técnicos ##

Nesta secção estarão expostas as regras de negócio (RN), requisitos não funcionais (RNF), suposições e restrições (SR).

## Regras de negócio ##

As Regras de Negócios (RN) são a fonte de muitas decisões de negócios. O que pode mudar ao longo do tempo e pode ter impacto em mais que um use case. Portanto, é importante identificá-los e rastreá-los.

* **RN01- Regra de pagamento**- O utilizador tem de efetuar o pagamento de mês a mês e terá 5 dias de tolerância, se ultrapassar esse prazo pagará mais 40% de multa.

* **RN02- Horário**- Aberto 24/7 durante todo o ano

* **RN03- Ginásio**- Só é possível usufruir do mesmo uma vez por dia.

* **RN04- Cancelamento**- Tem de ser feito 24 antes da hora do agendamento.

* **RN05- Aluguer**- Só é possível usufruir do mesmo uma vez por dia.

## Requisitos não funcionais ##

A maioria dos requisitos não funcionais (RNF) estão implícitos nas condições abaixo:

* **RNF01- Conta de utilizador**- O utilizador deve utilizar as credenciais do site do IPCA.

* **RNF02- Pagamentos**- O utilizador terá de efetuar os pagamentos na aplicação com aplicativos externos caso tenha passado o prazo como por exemplo o MBWay.

* **RNF03- Métodos de Pagamento**- O sistema tem de ser compatível com as várias aplicações de pagamento. 

## Suposições e Restrições ##

Todas as restrições e decisões que tenham um impacto relevante no projeto serão explicitamente mencionadas e documentadas abaixo:

* **SR01- Prazo de construção**- O pavilhão deve estar pronto em 5 anos após o inicio da sua construção.

* **SR02- Aplicação**- A aplicação estará encarregue de conseguir gerenciar tudo sem intervenção humana.

* **SR03- Linguagens**- A aplicação estará pronta para os alunos de ERASMUS, logo será possível selecionar a linguagem portuguesa ou inglesa.