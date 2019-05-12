![](https://github.com/enzorossi21/DS2-Project/blob/master/Caso-de-Uso---Prestador_afiliacao.jpg)

# Regras de Negócio
**Número** | **Regra de negócio**
---------- | ------------
RNP01 | A conta é criada após a validação do e-mail do prestador.
RNP02 | Deve possuir um CNPJ válido.
RNP03 | Deve ser cadastrada no mínimo uma conta bancária.

# Caso de Uso: Prestador Solicita Afiliação
&nbsp; | &nbsp;
---------- | ------------
**Sumário** | Cadastro do Prestador.
**Ator Principal** | Prestador de Serviços.
**Regras de negócio**| RNP01, RNP02, RNP03.
**Precondições** | O prestador preenche o formulário de cadastro corretamente.

## Fluxo Principal 
Ações do  Ator | Ações do Sistema
--------- | ---------
1- Prestador de Serviços preenche formulário com CNPJ, e-mail e insere informações necessárias para cadastro. | 2- Sistema busca por e-mail e CPF (ou CNPJ) por cadastro anterior <br /> 3- Sistema valida informações preenchidas. <br /> 4- Sistema envia verificação de e-mail.
5- Prestador de Serviços verifica e-mail. |  6- Sistema valida e armazena os dados do prestador.<br /> 7- Sistema exibe o termo de aceite.
8- O Prestador aceita e submete.<br /> 9- Prestador customiza seu perfil de acordo com serviço prestado. | 10- Sistema salva informações.

## Fluxo Alternativo

### CNPJ já cadastrado
Ações do  Ator | Ações do Sistema
--------- | ---------
&nbsp; | 3- O Sistema verifica que o usuário já possui cadastro com o CNPJ informado, e retorna ao cadastro.

### O Prestador não aceita os termos de aceite do aplicativo.
Ações do  Ator | Ações do Sistema
--------- | ---------
8- O Prestador não aceita as diretrizes estabelecidas no termo de aceite e submete. | 9- Sistema solicita o usuário o aceite.
