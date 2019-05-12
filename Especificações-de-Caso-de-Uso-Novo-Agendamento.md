![](https://github.com/enzorossi21/DS2-Project/blob/master/Caso-de-Uso---Novo-Agendamento.jpg)

# Regras de Negócio
**Número** | **Regra de negócio**
---------- | ------------
RNA01 | Apenas para clientes que tenham validado a conta.
RNA02 | Apenas para prestadores que tenham validado o cadastro.
RNA03 | Deve ser cadastrada no mínimo uma conta bancária.

# Caso de Uso: Prestador Solicita Afiliação
&nbsp; | &nbsp;
---------- | ------------
**Sumário** | Novo agendamento
**Ator Principal** | Cliente
**Ator Secundário** | Prestador
**Regras de negócio**| RNA01, RNA02, RNA03.
**Precondições** | Cliente e Prestador devidamente cadastrados no Aplicativo Home Beauty

## Fluxo Principal 
Ações do  Ator | Ações do Sistema
--------- | ---------
1- O cliente solicita qual tipo de serviço deseja fazer, o dia da semana e a faixa de horário. | 2- Sistema exibe na tela os horários e prestadores disponíveis. 
3- O cliente seleciona o horário e o prestador. |   4- O Sistema encaminha para o prestador escolhido.
5- O Prestador aceita o serviço. | 6- Sistema marca nas agendas tanto do cliente, do prestador e na sua base, o dia e horário planejado para aquele prestador não ter duplicidade de tarefas. <br /> 7- O Sistema envia uma mensagem ao prestador e ao cliente um número de voucher para o pagamento.
## Fluxo Alternativo
### Não há agendamentos no dia e/ou horário solicitado pelo cliente
Ações do  Ator | Ações do Sistema
--------- | ---------
&nbsp; | 2- O Sistema mostra que não há agendamento no dia e/ou horário solicitado. <br /> 3- O Sistema exibe datas e horários mais próximos como sugestão.
### Prestador não aceita o serviço
Ações do  Ator | Ações do Sistema
--------- | ---------
&nbsp; | 6- O Sistema mostra novamente o calendário ao cliente que deve fazer uma nova solicitação.