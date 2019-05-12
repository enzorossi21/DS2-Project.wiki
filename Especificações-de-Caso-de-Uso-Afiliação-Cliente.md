![](https://github.com/enzorossi21/DS2-Project/blob/master/Caso-de-Uso---Cliente_Afiliacao.jpg)

# Regras de Negócio
**Número** | **Regra de negócio**
---------- | ------------
RN01 | A conta é criada após a validação do e-mail do cliente.
RN02 | É necessário o cliente associar ao menos um cartão de crédito ou débito na criação da conta.
RN03 | O link para validação do e-mail ficará válido durante 48 horas.

# Caso de Uso: Cliente Solicita Afiliação
&nbsp; | &nbsp;
---------- | ------------
**Sumário** | O cliente acessa o sistema um serviço.
**Ator Principal** | cliente.
**Regras de negócio**| RN01, RN02, RN03.
**Precondições** | O cliente preenche o formulário de cadastro.

## Fluxo Principal 
Ações do  Ator | Ações do Sistema
--------- | ---------
1- O cliente informa seu e-mail e CPF (CNPF, se for pessoa jurídica) e solicita afiliação. | 2- Sistema busca por e-mail e CPF (ou CNPJ) por cadastro anterior <br /> 3- Sistema exibe formulário identificação do cliente (nome, sexo, data nascimento, endereço e telefone) caso CNPJ exibe formulário de empresa, sistema exibe o formulário para cadastrar o cartão.
4- O cliente preenche formulário de identificação e submete |  5- Sistema valida e armazena os dados do cliente.<br /> 6- Sistema valida os dados do cartão.<br /> 7- Sistema exibe o termo de aceite.
8- Cliente aceita e submete | 9- Sistema envia uma mensagem de validação no e-mail do cliente.<br /> 10-  Sistema exibe mensagem solicitando a validação. 
11- Cliente acessa sua caixa de mensagens e valida o endereço de e-mail clicando no link de validação enviado. | 12. O Sistema atualiza situação do cliente para “Aguardando aprovação”.<br /> 13. Sistema informa a situação do cliente que está esperando a aprovação de sua afiliação pelo sistema e deve receber liberação em breve.

## Fluxo Alternativo

### CPF/CNPJ já cadastrado
Ações do  Ator | Ações do Sistema
--------- | ---------
&nbsp; | 5- O Sistema verifica que o cliente já possui cadastro com o CPF/CNPJ informado, e retorna ao cadastro.

### O cliente não aceita os termos de aceite do aplicativo.
Ações do  Ator | Ações do Sistema
--------- | ---------
8- Cliente não aceita as diretrizes estabelecidas no termo de aceite e submete. | 9- Sistema não efetua o armazenamento e solicita o cliente o aceite.

### O cartão não é válido.
Ações do  Ator | Ações do Sistema
--------- | ---------
&nbsp; | 6- Sistema não consegue validar o cartão de crédito do cliente, sistema retorna informação que o cartão está errado.