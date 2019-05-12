# Diagrama de Caso de Uso

## Análise de Requisitos Funcionais
Para este projeto foi proposto o cenário descrito abaixo.
### 1.1 Usuária
Ao acessar o sistema a usuária cadastra seus dados pessoais:  Nome, endereço, telefone, e-mail. A usuária seleciona um dos serviços disponíveis: manicure, cabeleireiro ou designer de sobrancelhas. Ela pode seleciona o dia que deseja utilizar o serviço e a faixa de horário. O sistema verifica os profissionais disponíveis no dia e faixa de horário solicitado e os exibe a usuária. A usuária então solicita o agendamento selecionando o profissional. Depois ela confirma o local de atendimento se será no endereço cadastrado ou em outro. O sistema envia uma mensagem ao profissional e cria um novo evento na agenda do profissional. A usuária recebe um voucher eletrônico com um código para o pagamento e o resumo do agendamento. Após a visita do profissional, este solicita o código para realizar o pagamento do serviço executado. O sistema computa o pagamento e envia a nota fiscal ao cliente.

### 1.2 Profissional.
Ao acessar o sistema o profissional cadastra seus dados: Nome, telefone, e-mail e qual função está habilitado a executar. O sistema exibe uma agenda ao profissional mostrando o dia, horário e o endereço do seu serviço a ser prestado. Após a execução o profissional avisa o sistema que foi finalizado e solicita a validação do pagamento atrás do código fornecido pela usuária. O sistema computa o pagamento e envia a nota fiscal ao cliente. O profissional tem acesso ao painel consultando todos os serviços executados e quanto tem a receber. Ele pode solicitar o reembolso se o saldo for positivo em qualquer valor.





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

