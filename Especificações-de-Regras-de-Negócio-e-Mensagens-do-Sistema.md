# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------|


## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------|


## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

/*### RNG001  
A descrição da regra pode ser feita em linguagem natural e obedecendo tipicamente uma tabela de decisão ou um padrão como: se lista_de_condições, então lista_de_ações. 

### RNG001: 
A autenticação só será valida caso o login seja em minúsculo.
### RNG002:  
Só pode ser selecionado uma área de comentário por vez.
### RNG003:  
O comentário só poderá ser confirmado se estiver dentro dos padrões de política do sistema.
### RNG004:
O sistema só excluirá um comentário se estiver ferindo os padrões de política do sistema.
### RNG005:
O sistema só exibe a lista de comentários se o usuário estiver autenticado. Caso não esteja autenticado, a mensagem ([MSG009](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg009)) é exibida e o fluxo de exceção ([E2](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/CdU004---Excluir-coment%C3%A1rios#e2-falha-na-lista-de-coment%C3%A1rios)) é invocado.
### RNG006:
Autenticações com erros devem ser feitas novamente.
### RNG007:
O sistema só exibe a lista de dúvidas se o usuário estiver autenticado.
### RNG008:
Os campos com asterisco devem ser obrigatoriamente preenchidos.
### RNG009:
Cancelamentos só são feitos pelo sistema se houver uma confirmação do usuário.
### RNG010:
O sistema não irá prosseguir sem que um usuário esteja selecionado.
***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
Digite aqui seu comentário! [COMENTÁRIO]
### MSG002:  
Comentário adicionado! [SUCESSO]
### MSG003: 
Erro na autenticação , por favor tente novamente! [ERRO]
### MSG004:
Erro no sistema![ERRO]
### MSG005:
Por favor, confirme a exclusão. [ALERTA]
### MSG006:
Erro na exclusão,  por favor tente novamente! [ERRO]
### MSG007:
Cancelamento feito com sucesso! [SUCESSO]
### MSG008:
Sua solução foi enviada! [SUCESSO]
### MSG009:
Por favor esteja autenticado! [ALERTA]
### MSG010:
Por favor, preencha todos os campos sinalizados com * ou os campos necessários. [ALERTA]
### MSG011:
Por favor, confirme o cancelamento! [ALERTA]
### MSG012:
Uma falha está ocorrendo! [ERRO]