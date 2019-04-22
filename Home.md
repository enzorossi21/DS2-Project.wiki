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

**Objetivo:** Cliente cria uma conta.</br>
**Requisitos:** Ter baixado o aplicativo no celular.</br>
**Atores:** Cliente</br></br>
**Fluxo Principal:**</br>
1. Cliente acessa o sistema e solicita criar uma nova conta.</br>
2. O sistema solicita nome completo.</br>
3. O sistema solicita o e-mail.</br>
4. O sistema solicita endereço completo.</br>
5. O sistema solicita o método de pagamento.</br>
6. O cliente escolhe cadastra o cartão de crédito e ou cartão de débito.</br></br>
**Fluxo de Exceção**</br>
2.1 A pessoa digita um e-mail inválido, o sistema solicita a correção.</br>
6.1 O cliente digita um cartão inválido e o sistema solicita a correção.</br>


**2) Afilicação de Prestador de Serviço ( Criação de conta para prestador de serviço)**

![](https://github.com/enzorossi21/DS2-Project/blob/master/2.png)

**Objetivo:** Prestador de Serviços cria uma conta.</br>
**Requisitos:** Ter baixado o aplicativo no celular.</br>
**Atores:** Prestador de serviços.</br></br>
**Fluxo Principal:**</br>
1. Prestador de Serviço acessa o sistema e solicita criar uma nova conta.</br>
2. O sistema solicita nome completo.</br>
3. O sistema solicita o e-mail.</br>
4. O sistema solicita o CPF ou CNPJ.</br>
5. O sistema solicita o endereço completo.</br>
6. O sistema solicita o tipo de serviço entre: manicure, cabeleireiro ou designer de sobrancelhas.</br>
7. O sistema solicita uma descrição personalizada do serviço.</br></br>
**Fluxo de Exceção**</br>
3.1 A prestador digita um e-mail inválido, o sistema solicita a correção.</br>
4.1 o prestador deve obrigatoriamente apresentar um CPF ou um CNPJ.</br>
6.1 o prestador obrigatoriamente um tipo de serviço.</br>


**3) Elaboração de Proposta de Orçamento para Cliente**

![](https://github.com/enzorossi21/DS2-Project/blob/master/3.png)

**Objetivo:** Cliente solicita um orçamento.</br>
**Requisitos:** Ter realizado o cadastro.</br>
**Atores:** Cliente </br></br>

**Fluxo Principal:**</br>
1. O cliente acessa e efetua o login.</br>
2. O cliente escolhe qual tipo de serviço deseja: designer de sobrancelhas, cabeleireiro ou manicure.</br>
3. O cliente escolhe o prestador de serviços.</br>
4. O cliente solicita um agendamento.</br>
5. O cliente solicita a forma de pagamento.</br></br>

**Fluxo Alternativo:**</br>
4.1 Não há horários vagos para o dia solicitado.</br>
4.2 O sistema apresenta 3 opções de datas mais próximas.</br>
4.3 O cliente solicita uma nova data.</br></br>
**Fluxo de Exceção**</br>
1.1 O cliente digita uma senha incorreta, o sistema envia uma nova senha.

