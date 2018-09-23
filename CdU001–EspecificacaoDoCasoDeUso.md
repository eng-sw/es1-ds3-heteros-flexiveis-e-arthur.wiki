# CdU001 - Responder dúvidas


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|28/08|1º|Criada a "base" do trabalho|Rodrigo Noll|
|11/09|2º||Vitória Quintana|
|11/09|3º||Arthur Baptista|
|11/09|4º||Arthur Baptista|
|11/09|5º|Arrumou alguns erros de sintaxe|Pablo Rogerio|

<img src="http://yuml.me/trabalhodoif/diagram/scruffy/usecase/[Professor]-(&lt;&lt;Abstract&gt;&gt;;Registrar usuário), (Dúvidas)^(&lt;&lt;Abstract&gt;&gt;;Registrar usuário),(Comentários)^(&lt;&lt;Abstract&gt;&gt;;Registrar usuário) "/>

**Resumo**: Professor irá identificar uma dúvida enviada pelo aluno e formular uma solução para a mesma, após isso, enviá-la para o aluno.  
**Tipo**: Concreto 
**Atores**:  
 - *Primário*: Professor 
 - *Secundário*: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. O professor visualiza as dúvidas deixadas pelo aluno.   
P2. O professor formula uma solução ou resposta para a dúvida.   
P3. O professor envia a solução para o sistema notificar o aluno.([A1](#a1)).  
P4. Caso de uso se encerra.   

## Fluxos Alternativos:  

<a name="a1"/>    

### Fluxo Alternativo 1
A1.1. Após o P1, o professor cria opções para a dúvida.  
A1.2. Após o P1, o professor busca a melhor opção de solução entre as possíveis.  
A1.3. Retorna para P3.  

<a name="a2"/>

### Cancelar a resposta
A2.1. Em qualquer momento entre P1 e P1, Professor decide cancelar a resposta.  
A2.2. Sistema solicita uma confirmação do cancelamento para Professor.  
A2.3. Professor confirma o cancelamento.  
A2.4. Sistema solicita que o professor informe se deseja salvar o que já foi feito até o momento.   
A2.5. Professor salva o que já foi feito.   
A2.6. Caso de uso se encerra.   
## Fluxos de Exceção:  



### E1. Pergunta não pôde ser respondida.  
E1.1. Em P2, professor verifica que não há uma resposta para a dúvida.  
E1.2. O sistema exibe mensagem de erro([MSG001](./regras_mensagens#msg001)).  
E1.3. Caso de uso se encerra.  