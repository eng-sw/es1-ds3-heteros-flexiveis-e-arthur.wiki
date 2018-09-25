# CdU004 - Excluir comentários   

### Histórico da Revisão
|Data|Versão|Descrição|Autor|
-----|------|---------|-------|


<img src="http://yuml.me/trabalhodoif/diagram/plain/usecase/[Aluno]-(Gerenciar comentários), [Professor]-(Excluir comentários),(Gerenciar comentários)<(Excluir comentários),(Gerenciar comentários)>(Notificar atividades)"/>

**Resumo**:  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Professor. 
 - *Secundário*: Não se aplica. 

## Fluxo Principal de Eventos:   
P1. O professor solicita visualizar um comentário.  
P2. O sistema exibe uma lista dos comentários. ([IV11](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv011))([RNG005](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng005))([MSG009](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg009))([E2](#E2))  
P3. O professor seleciona um comentário e solicita exclusão.([A1](#A1))  
P4. O sistema pede a confirmação da exclusão.([MSG005](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg005))([A2](#A2))  
P5. O professor confirma a exclusão.  
P6. O sistema exclui o comentário.([RNG004](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng004))([E1](#E1))  
P7. O caso de uso se encerra.     


## Fluxos Alternativos:  

<a name="A1"/>

### Filtrar comentário   
A1.1. Em P3, o professor escolhe filtrar os comentários pelo tipo.  
A1.2. O sistema mostra a lista de comentários filtrados.([IV12](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv012))([RNG005](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng005))  
A1.3. O professor seleciona as suas opções de comentários.  
A1.4. Caso de uso retorna para P4.  

<a name = "A2"/>

### Cancelamento de exclusão    
A2.1. Em P4, o sistema solicita a confirmação da exclusão.  
A2.2. O professor opta por cancelar a exclusão.  
A2.3. O sistema pede a confirmação de cancelamento.([RNG009](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng009))([MSG011](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg011))  
A2.4. O professor confirma o cancelamento.  
A2.5. O sistema informa mensagem de cancelamento.([MSG007](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg007))  
A2.6. Caso de uso retorna para P7.  

## Fluxos de Exceção:  

<a name = "E1"/>

### Falha na Exclusão  
E1.1. Em P6, o sistema percebe que houve um erro na exclusão.  
E1.2. O sistema notifica o professor sobre o erro e pede para que tente novamente.([MSG006](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg006))  
E1.3. O caso de uso se encerra.  

<a name = "E2"/>

### Falha na lista de comentários      
E2.1. Em P2, um erro aconteceu quando o sistema foi procurar os dados no banco de dados.  
E2.2. O sistema exibe mensagem de erro.([MSG004](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg004))    
E2.3. O caso de uso se encerra.    