# CdU001 - Responder dúvidas


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Ator Primário]-(Caso de Uso)"/>

**Resumo**: Professor irá identificar uma dúvida enviada pelo aluno e formular uma solução para a mesma, após isso, enviá-la para o aluno.  
**Tipo**: Concreto 
**Atores**:  
 - *Primário*: Professor 
 - *Secundário*: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. O professor visualiza as dúvidas deixadas pelo aluno.
P2. O professor formula uma solução ou resposta para a dúvida.([IV001](./prototipos#iv001), [RNG001](./regras_mensagens#rng001), [MSG001](./regras_mensagens#msg001) )   
P3. O professor envia a solução para o sistema que  para aluno ([A1](#a1))   


## Fluxos Alternativos:  

<a name="a1"/>    

### Fluxo Alternativo 1
A1.1. Após o P1, o professor cria opções para a dúvida. 
A1.2. Após o P1, o professor busca a melhor opção de solução entre as possíveis . 
A1.3. .  

<a name="a2"/>

### Fluxo Alternativo 2
A2.1. .  
A2.2. Passo do fluxo alternativo.  
A2.3. Passo do fluxo alternativo.  

## Fluxos de Exceção:  



### E1. Pergunta não pode ser respondida.  
E1.1. Em P2, professor verifica que não há uma resposta para a dúvida.  
E1.2. O sistema exibe mensagem de erro[MSG005].  
E1.3. Caso de uso se encerra.  