# CdU002 - Gerenciar comentários

### Histórico da Revisão
|Data|Versão|Descrição|Autor|
-----|------|---------|-------|
|11/09|------|criação da pagina para o caso de uso gerenciar comentarios|Vitória Quintana|

<img src="http://yuml.me/trabalhodoif/diagram/plain/usecase/[Aluno]-(Gerenciar comentários), [Professor]-(Excluir comentários),(Gerenciar comentários)&lt;(Excluir comentários),(Gerenciar comentários)&gt;(Notificar atividades)"/>

**Resumo**:  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Aluno 
 - *Secundário*: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. O aluno adiciona um comentário.   
P2. O professor recebe notificação de atividade.   
P3. O professor visualiza o comentário.   
P4. O professor analisa se está dentro dos padrões de políticas do site.   
P5. O professor retorna um feedback do comentário.   
P6. O caso de uso se encerra.   


## Fluxos Alternativos:  

<a name="a1"/>    

### Fluxo Alternativo 1
A1.1. Após o P3, o professor cria opções para responder o comentário.    
A1.2. O professor separa as opções para que seja do tipo do comentário. ([A1](#a1))  
A1.3. Retorna para P3.   

<a name="a2"/>

### Exclusão de comentário
A2.1. Após P4, caso o comentário seja ofensivo ou esteja ferindo as políticas o professor pede para o sistema apagar.   
A2.2. Sistema verifica se confirma com as políticas.   
A2.3. Professor confirma a exclusão.     
A2.4. Professor envia mensagem. [MSG003]  
A2.5. Exclusão é feita.   
A2.6. O caso de uso se encerra.   

## Fluxos de Exceção:  

### E1. Comentário gerenciado.     
E1.1. Em P1, um erro no sistema aconteceu quando o aluno tentou gerenciar um comentário.   
E1.2. O sistema exibe mensagem de erro[MSG001].     
E1.3. O caso de uso se encerra.     