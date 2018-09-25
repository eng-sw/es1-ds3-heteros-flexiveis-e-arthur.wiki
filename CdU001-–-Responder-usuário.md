# CdU001 - Responder usuário


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------


<img src="http://yuml.me/trabalhodoif/diagram/scruffy/usecase/[Professor]-(&lt;&lt;Abstract&gt;&gt;;Responder usuário), (Responder dúvida)^(&lt;&lt;Abstract&gt;&gt;;Responder usuário),(Responder comentário)^(&lt;&lt;Abstract&gt;&gt;;Responder usuário) "/>

**Resumo**: Professor irá identificar uma dúvida ou comentário enviado por um aluno e formular uma solução para a mesma, após isso, enviá-la para o aluno.  
**Tipo**: Abstrato  
**Atores**:  
 - *Primário*: Professor 
 - *Secundário*: Não se aplica  

## Fluxo Principal de Eventos:   
P1. O professor se autentica no sistema.(IV)([E1](#E1))(RNG001,RNG006)    
P2. O sistema carrega a tela home.   
P3. O professor solicita responder um usuário.  
P4. O sistema mostra as opções de tipo de resposta para o professor.([A1](#A1))      
P5. {Professor responde um usuário}   
P6. O sistema salva a resposta e automaticamente envia para o aluno.([E2](#E2))(MSG008)    
P7. O caso de uso se encerra.   



## Fluxos Alternativos:  

<a name="A1"/>   

### Professor decidiu deslogar.  
A1.1. No lugar de P5, o professor não seleciona nenhuma opção e solicita deslogar.   
A1.2. O sistema solicita uma confirmação de deslogin.   
A1.3. O professor confirma o deslogin.   
A1.4. O sistema desloga e volta para a tela home.   
A1.5. O caso de uso se encerra.   

### Fluxo Alternativo 1

<a name="A2"/>

### .  
A2.1. Em qualquer momento entre P1 e P1, Professor decide cancelar a resposta.  
A2.6. O caso de uso se encerra.   



## Fluxos de Exceção:  

<a name="E1"/>  

### Falha na autenticação.  
E1.1. Em P1, o sistema percebe que houve um erro na autenticação. (RNG001,RNG006)   
E1.2. O sistema notifica o professor sobre o erro e pede para ele tentar se autenticar novamente.(MSG003)     
E1.3. O caso de uso se encerra.  

<a name="E2"/>  

### Erro ao salvar resposta.  
E2.1. Em P5, um erro aconteceu quando o sistema foi salvar a resposta no banco de dados.   
E2.2. O sistema exibe mensagem de erro.((MSG004)(link))    
E2.3. O caso de uso se encerra. 