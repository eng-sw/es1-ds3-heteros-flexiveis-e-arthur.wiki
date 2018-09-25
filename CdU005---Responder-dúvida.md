# CdU005 - Responder dúvida


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------


<img src="http://yuml.me/trabalhodoif/diagram/scruffy/usecase/[Professor]-(&lt;&lt;Abstract&gt;&gt;;Responder usuário), (Responder dúvida)^(&lt;&lt;Abstract&gt;&gt;;Responder usuário),(Responder comentário)^(&lt;&lt;Abstract&gt;&gt;;Responder usuário) "/>

**Resumo**: Professor irá identificar uma dúvida enviada pelo aluno e formular uma solução para a mesma, após isso, enviá-la para o aluno.  
**Tipo**: Concreto   
**Atores**:  
 - *Primário*: Professor.  
 - *Secundário*: Não se aplica.    

## Fluxo Principal de Eventos:   
Em {Professor responde um usuário}   
P4.1. O professor escolhe a opção responder uma dúvida.([A2](#A2))   
P4.2. O sistema mostra uma lista com as dúvidas dos alunos.([IV8](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv008))([RNG007](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng007))([MSG009](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg009))   
P4.3. O professor clica em uma dúvida da lista e solicita os detalhes dessa dúvida.([E1](#E1))      
P4.4. O sistema apresenta os detalhes dessa dúvida.([E2](#E2))([IV9](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv009))   
P4.5. O professor solicita responder a dúvida selecionada.   
P4.6. O sistema carrega o campo de texto para a resposta.([IV10](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv010))   
P4.7. O professor formula uma resposta e a envia.([A1](#A1))([MSG008](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg008))  
P4.8. O caso de uso retorna para o caso de uso base em {Professor responde um usuário}.  


## Fluxos Alternativos:  

<a name="A1"/>    

### Resposta sem conteúdo.   
A1.1. O professor não preenche o campo de texto e envia.([RNG008](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng008))   
A1.2. O sistema mostra uma mensagem para o professor e continua na mesma tela.([MSG010](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg010))  
A1.3. O caso de uso se encerra.  

<a name="A2"/>

### Cancelar a resposta.   
Em qualquer momento entre P4.1. e P4.7., o professor decide cancelar a resposta.     
A2.1. O sistema solicita uma confirmação do cancelamento para professor. ([RNG009](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng009))([MSG011](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg011))  
A2.2. O professor confirma o cancelamento.        
A2.3. O sistema descarta as informações, retorna para a tela home e exibe uma mensagem.([MSG007](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg007))   
A2.4. O caso de uso se encerra.  



## Fluxos de Exceção:  

<a name="E1"/>    

### Lista de dúvidas vazia.    
E1.1. Em P4.3. o professor clica na lista de dúvidas que esta vazia.   
E1.2. O sistema carrega a tela home e exibe uma mensagem de falha.([MSG012]())  
E1.3. O caso de uso se encerra.   


<a name="E2"/>   

### Erro ao detalhar.  
E2.1. Em P4.4. o sistema falha ao exibir os detalhes da dúvida selecionada e exibe uma mensagem de erro.([MSG004]())  
E2.2. O caso de uso se encerra.  