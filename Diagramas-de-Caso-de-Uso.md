![](https://github.com/enzorossi21/DS2-Project/blob/master/CasoDeUso_HomeBeauty.jpg)



## Análise de Requisitos Funcionais
Para este projeto foi proposto o cenário descrito abaixo.
### 1.1 Usuária
Ao acessar o sistema a usuária cadastra seus dados pessoais:  Nome, endereço, telefone, e-mail. A usuária seleciona um dos serviços disponíveis: manicure, cabeleireiro ou designer de sobrancelhas. Ela pode seleciona o dia que deseja utilizar o serviço e a faixa de horário. O sistema verifica os profissionais disponíveis no dia e faixa de horário solicitado e os exibe a usuária. A usuária então solicita o agendamento selecionando o profissional. Depois ela confirma o local de atendimento se será no endereço cadastrado ou em outro. O sistema envia uma mensagem ao profissional e cria um novo evento na agenda do profissional. A usuária recebe um voucher eletrônico com um código para o pagamento e o resumo do agendamento. Após a visita do profissional, este solicita o código para realizar o pagamento do serviço executado. O sistema computa o pagamento e envia a nota fiscal ao cliente.

### 1.2 Profissional.
Ao acessar o sistema o profissional cadastra seus dados: Nome, telefone, e-mail e qual função está habilitado a executar. O sistema exibe uma agenda ao profissional mostrando o dia, horário e o endereço do seu serviço a ser prestado. Após a execução o profissional avisa o sistema que foi finalizado e solicita a validação do pagamento atrás do código fornecido pela usuária. O sistema computa o pagamento e envia a nota fiscal ao cliente. O profissional tem acesso ao painel consultando todos os serviços executados e quanto tem a receber. Ele pode solicitar o reembolso se o saldo for positivo em qualquer valor.