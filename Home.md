Objetivo do Projeto

O Projeto Home Beauty tem como principal objetivo agenciar manicures, cabeleireiros e designer de sobrancelhas para prestar serviços na casa de nossas clientes que buscam economizar tempo e ter mais comodidade no seu dia a dia.

Principais Funcionalidades
É possível em nossa aplicação:
- Oferecer o serviço de delivery;
- Procurar profissionais;
- Selecionar o prestador;
- Agendar um horário;
- A cliente pagar o serviço;
- Emitir nota fiscal;
- Pagar as fornecedoras.

**1) Afiliação de Cliente (criação de conta para cliente)**

![](https://github.com/enzorossi21/DS2-Project/blob/master/1.png)

**Objetivo:** Cliente cria uma conta.
**Requisitos:** Ter baixado o aplicativo no celular.
**Atores:** Cliente
**Fluxo Principal:**
1. Cliente acessa o sistema e solicita criar uma nova conta.
2. O sistema solicita nome completo.
3. O sistema solicita o e-mail.
4. O sistema solicita endereço completo.
5. O sistema solicita o método de pagamento.
6. O cliente escolhe cadastra o cartão de crédito e ou cartão de débito.
**Fluxo de Exceção**
2.1 A pessoa digita um e-mail inválido, o sistema solicita a correção.
6.1 O cliente digita um cartão inválido e o sistema solicita a correção.


**2) Afilicação de Prestador de Serviço ( Criação de conta para prestador de serviço)**

![](https://github.com/enzorossi21/DS2-Project/blob/master/2.png)

**Objetivo:** Prestador de Serviços cria uma conta.
**Requisitos:** Ter baixado o aplicativo no celular.
**Atores:** Prestador de serviços
**Fluxo Principal:**
1. Prestador de Serviço acessa o sistema e solicita criar uma nova conta.
2. O sistema solicita nome completo.
3. O sistema solicita o e-mail.
4. O sistema solicita o CPF ou CNPJ.
5. O sistema solicita o endereço completo.
6. O sistema solicita o tipo de serviço entre: manicure, cabeleireiro ou designer de sobrancelhas.
7. O sistema solicita uma descrição personalizada do serviço.
**Fluxo de Exceção**
3.1 A prestador digita um e-mail inválido, o sistema solicita a correção.
4.1 o prestador deve obrigatoriamente apresentar um CPF ou um CNPJ.
6.1 o prestador obrigatoriamente um tipo de serviço.


**3) Elaboração de Proposta de Orçamento para Cliente**

![](https://github.com/enzorossi21/DS2-Project/blob/master/3.png)

**Objetivo:** Cliente solicita um orçamento.
**Requisitos:** Ter realizado o cadastro.
**Atores:** Cliente 

**Fluxo Principal:**
1. O cliente acessa e efetua o login.
2. O cliente escolhe qual tipo de serviço deseja: designer de sobrancelhas, cabeleireiro ou manicure.
3. O cliente escolhe o prestador de serviços
4. O cliente solicita um agendamento
5. O cliente solicita a forma de pagamento.

**Fluxo Alternativo:**
4.1 Não há horários vagos para o dia solicitado.
4.2 O sistema apresenta 3 opções de datas mais próximas.
4.3 O cliente solicita uma nova data.
**Fluxo de Exceção**
1.1 O cliente digita uma senha incorreta, o sistema envia uma nova senha.

