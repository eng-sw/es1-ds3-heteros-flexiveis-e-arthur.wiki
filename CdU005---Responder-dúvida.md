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
P4.1. O sistema mostra as opções de tipo de resposta para o professor.   
P4.2. O professor escolhe a opção responder uma dúvida.(A2 - Cancelar a resposta)   
P4.3. O sistema mostra uma lista com as dúvidas dos alunos.   
P4.4. O professor clica em uma dúvida da lista e solicita os detalhes dessa dúvida.   
P4.5. O sistema apresenta os detalhes dessa dúvida.   
P4.6. O  
P4.7. O caso de uso retorna para o caso de uso base em .   

P3. O professor envia a solução para o sistema notificar o aluno.([A1](#a1)).  



## Fluxos Alternativos:  

<a name="a1"/>    

### Fluxo Alternativo 1
A1.1. Após o P1, o professor cria opções para a dúvida.  
A1.2. Após o P1, o professor busca a melhor opção de solução entre as possíveis.  
A1.3. Retorna para P3.  

<a name="a2"/>

### Cancelar a resposta
Em qualquer momento entre P2 e P1, o professor decide cancelar a resposta.   
A2.1. O sistema solicita uma confirmação do cancelamento para professor.   
A2.2. O professor confirma o cancelamento.   
A2.3. O sistema solicita que o professor informe se deseja salvar o que já foi feito até o momento.    
A2.4. O professor informa que deseja salvar.     
A2.5. O sistema salva as informações.   
A2.6. O caso de uso retorna ao caso de uso base em .   



## Fluxos de Exceção:  


### E1. .    
E1.1. .    
E1.3. O caso de uso se encerra.   

### E2. .  
E2.1. .    
E2.2. O sistema exibe mensagem de erro([MSG001](./regras_mensagens#msg001)).  
E1.3. Caso de uso se encerra.  