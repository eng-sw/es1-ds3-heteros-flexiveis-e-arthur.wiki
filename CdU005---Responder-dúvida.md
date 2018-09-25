# CdU005 - Responder dúvida


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|28/08|1º|Criada a "base" do trabalho|Rodrigo Noll|
|11/09|2º||Vitória Quintana|
|11/09|3º||Arthur Baptista|
|11/09|4º||Arthur Baptista|
|11/09|5º|Arrumou alguns erros de sintaxe|Pablo Rogerio|

<img src="http://yuml.me/trabalhodoif/diagram/scruffy/usecase/[Professor]-(&lt;&lt;Abstract&gt;&gt;;Responder usuário), (Responder dúvida)^(&lt;&lt;Abstract&gt;&gt;;Responder usuário),(Responder comentário)^(&lt;&lt;Abstract&gt;&gt;;Responder usuário) "/>

**Resumo**: Professor irá identificar uma dúvida enviada pelo aluno e formular uma solução para a mesma, após isso, enviá-la para o aluno.  
**Tipo**: Concreto   
**Atores**:  
 - *Primário*: Professor 
 - *Secundário*: Não se aplica  

## Fluxo Principal de Eventos:   
Em {Professor responde um usuário}   
P4.1. O professor escolhe a opção responder uma dúvida.(A2 - Cancelar a resposta)   
P4.2. O sistema mostra uma lista com as dúvidas dos alunos.    
P4.3. O professor clica em uma dúvida da lista e solicita os detalhes dessa dúvida.(E1 - Lista de dúvidas vazia)      
P4.4. O sistema apresenta os detalhes dessa dúvida.(E2 - Erro ao detalhar)    
P4.5. O professor solicita responder a dúvida selecionada.   
P4.6. O sistema carrega o campo de texto para a resposta.   
P4.7. O professor formula uma resposta e a envia.(A1 - Resposta sem conteúdo)  
P4.8. O caso de uso retorna para o caso de uso base em {Professor responde um usuário}.  
([A1](#a1)).  



## Fluxos Alternativos:  

<a name="A1"/>    

### Resposta sem conteúdo.
A1.1. No lugar de P4.7., o professor não preenche o campo de texto e envia.  
A1.2. O sistema mostra uma mensagem para o professor e continua na mesma tela.  
A1.3. O caso de uso se encerra.  

<a name="A2"/>

### Cancelar a resposta.
Em qualquer momento entre P4.1. e P4.7., o professor decide cancelar a resposta.   
A2.1. O sistema solicita uma confirmação do cancelamento para professor.   
A2.2. O professor confirma o cancelamento.        
A2.3. O sistema descarta as informações, retorna para a tela home e exibe uma mensagem.   
A2.4. O caso de uso se encerra.   



## Fluxos de Exceção:  


### E1. Lista de dúvidas vazia.    
E1.1. No lugar de P4.3., o professor clica na lista de dúvidas que esta vazia.   
E1.2. O sistema carrega a tela home e exibe uma mensagem de falha.  
E1.3. O caso de uso se encerra.   

### E2. Erro ao detalhar.  
E2.1. No lugar de P4.4., o sistema falha ao exibir os detalhes da dúvida selecionada e exibe uma mensagem de erro.([MSG001]./regras_mensagens#msg001)).  
E2.2. O caso de uso se encerra.  