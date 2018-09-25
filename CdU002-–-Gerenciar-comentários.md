# CdU002 - Gerenciar comentários

### Histórico da Revisão
|Data|Versão|Descrição|Autor|
-----|------|---------|-------|


<img src="http://yuml.me/trabalhodoif/diagram/plain/usecase/[Aluno]-(Gerenciar comentários), [Professor]-(Excluir comentários),(Gerenciar comentários)<(Excluir comentários),(Gerenciar comentários)>(Notificar atividades)"/>

**Resumo**:  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Aluno  
 - *Secundário*: Não se aplica.  

## Fluxo Principal de Eventos:   
P1. O aluno se autentica no sistema.([RNG001](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng001))([E1](#E1))  
P2. O sistema carrega a tela home.([IV2](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv002))  
P3. O aluno solicita adicionar um comentário.([A2](#A2))   
P4. O sistema carrega as opções de áreas para adicionar um comentário.([IV3](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv003))       
P5. O aluno seleciona qual área deseja comentar.([RNG002](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng002))   
P6. O sistema carrega o campo de texto.([IV4](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv004))   
P7. O aluno adiciona as informações do comentário e envia para análise.([MSG001](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg001))   
P8. O sistema salva o comentário no banco de dados e espera pela ação de um professor.([E2](#E2))([A1](#A1))   
P9. O professor aprova o comentário.   
P10. O sistema adiciona o comentário na área selecionada.([RNG003](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003))([MSG002](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg002))([Inclui CdU003 - Notificar atividades](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/CdU003---Notificar-atividades))   
P11. O caso de uso se encerra.   



## Fluxos Alternativos:  

<a name="A1"/>

### Exclusão de comentário.   
A1.1. [Excluir comentários]    

<a name = "A2"/>

### Editar um comentário.    
A2.1. No lugar de P3, o aluno solicita editar um comentário.   
A2.2. O sistema carrega a lista dos comentários editáveis.([IV5](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv005))     
A2.3. O aluno seleciona qual comentário deseja editar.    
A2.4. O sistema carrega o campo de texto.([IV6](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/prototipos#iv006))   
A2.5. O aluno informa as novas informações do comentário e envia para análise.([MSG001](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg001))    
A2.6. O sistema salva o comentário no banco de dados e espera pela ação de um professor.([E2](#E2))([A1](#A1))  
A2.7. O professor aprova o comentário.([RNG003](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#rng003))  
A2.8. O sistema atualiza o comentário antigo com os dados do novo comentário.   
A2.9. O caso de uso se encerra.   

## Fluxos de Exceção:  

<a name = "E1"/>

### Falha na autenticação.  
E1.1. Em P1, o sistema percebe que houve um erro na autenticação.   
E1.2. O sistema notifica o aluno sobre o erro e pede para ele tentar se autenticar novamente.([MSG003](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg003))  
E1.3. O caso de uso se encerra.  

<a name = "E2"/>

### Falha ao salvar.     
E2.1. Em P8, um erro aconteceu quando o sistema foi salvar os dados do comentário no banco de dados.    
E2.2. O sistema exibe mensagem de erro.([MSG004](https://github.com/eng-sw/es1-ds3-heteros-flexiveis-e-arthur/wiki/Especifica%C3%A7%C3%B5es-de-Regras-de-Neg%C3%B3cio-e-Mensagens-do-Sistema#msg004))       
E2.3. O caso de uso se encerra.     