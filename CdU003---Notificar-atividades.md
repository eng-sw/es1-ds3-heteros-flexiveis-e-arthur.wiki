# CdU003 - Notificar atividades

### Histórico da Revisão
|Data|Versão|Descrição|Autor|
-----|------|---------|-------|


<img src="http://yuml.me/trabalhodoif/diagram/plain/usecase/[Aluno]-(Gerenciar comentários), [Professor]-(Excluir comentários),(Gerenciar comentários)<(Excluir comentários),(Gerenciar comentários)>(Notificar atividades)"/>

**Resumo**:O sistema irá avisar o usuário de alguma atividade específica.
**Tipo**: Abstrato  
**Atores**:  
 - *Primário*: Não se aplica. 
 - *Secundário*: Não se aplica. 

## Fluxo Principal de Eventos:
P1. Sistema valida os dados dos usuários a serem notificados.

P2. Sistema verifica o que deve ser notificado.

P3. Sistema notifica usuários.

P4. O caso de uso se encerra.


## Fluxos Alternativos:  

<a name="A1"/>

### Notificar comentário 
A1.1. Em P2, o sistema verifica que deve notificar de um comentário.

A1.2. Em P3, o sistema notifica o usuário sobre um comentário.

A1.3 O caso de uso se encerra.

   

<a name = "A2"/>

### Notificar dúvida 
A2.1. Em P2, o sistema verifica que deve notificar de uma dúvida.

A2.2. Em P3, o sistema notifica o usuário sobre uma dúvida .

A2.3  O caso de uso se encerra.


## Fluxos de Exceção:  

### E1. Notificação falhou.  
E1.1. Em P3, o sistema não consegue notificar os usuários.
E1.2. Sistema informa erro desconhecido.
E1.3. O caso de uso se encerra.  

### E2.Conta não existe mais.     
E2.1. Em P2, o sistema verifica que a conta a ser notificada não existe mais .    
E2.2. O sistema notifica o usuário que deseja notificar de que não foi possível enviar a notificação. 
E2.3. O caso de uso se encerra.     