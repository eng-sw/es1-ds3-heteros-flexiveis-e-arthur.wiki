# Requisitos Não Funcionais

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|11/09/2018|1.0|UCPS inteira feita, assim como outros tipos de requisitos não funcionais|Sarah Kayser

## Usabilidade  
<sub> _Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._ </sub>  
* RNF001. Aplicação disponível nas línguas inglesa e portuguesa.
* RNF002. A tecla 'TAB' deve auxiliar sendo um atalho para trocar o campo que está se preenchendo.

## Confiabilidade
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade, frequência de falhas e recuperação._ </sub>  
* RNF003. As informações obtidas durante o cadastramento (menos senhas) são mantidas no repositório local, para evitar a perca e reescrita de dados.
* RNF004. O tempo de reinicio após falhas é de, no máximo, 5 minutos.

## Performance  
<sub> _Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._ </sub>  
* RNF005. O envio da notificação de comentário respondido deve ser de, no máximo, 20 segundos (considerando que a internet esteja estável).
* RNF006. O tempo máximo de envio dos dados de cadastro para o banco de dados é de 15 segundos (considerando que a internet esteja estável).

## Suportabilidade
<sub> _Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._ </sub>  
* RNF007. Independente do modo de acesso (front-end) à página web, esta deve rodar adequadamente.

## Interfaces com Usuário
<sub> _Defina aqui os requisitos referentes a interface com o usuário. Considere as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação, etc._ </sub>  
* RNF008. Por ser um sistema de aprendizado, deve contar com uma interface limpa (com cores claras) e de fácil linguagem e utilização.

## Consistência das Interfaces com Usuário
<sub> _Defina aqui como habilitar os usuários a predizer o que irá acontecer através da definição de controle de navegação, tamanhos e formatos das telas, locais para entrada e apresentação de dados, etc._ </sub>  
* RNF009. A aplicação deve seguir normas de cores, como vermelho para cancelar e verde para continuar.

## Interfaces com Sistemas Externos
<sub> _Defina aqui se existem sistemas externos no qual o sistema em desenvolvimento deve se comunicar. Inclua as restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação, etc. Defina aqui a interface que cada sistema irá fornecer (formato de dados)._ </sub>  
* RNF010. O Sistema deve se comunicar com um banco de dados.

## Licenciamento
<sub> _Defina aqui as condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir._ </sub>  
* RNF011. Software web registrado, sem distribuição.

## Legal
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  
* RNF012. A Logo deve ser registrada e patentiada.
* RNF013. A hospedagem da aplicação deve estar declarada e dentro dos conformes.

## Padrões
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  
* RNF014. As matérias disponibilizadas devem estar dentro das normas da língua inglesa, sempre atualizando quando necessário.
* RNF015. Garantir que os conteúdos de acordo com os regulamentos da Legislação Brasileira de Língua Estrangeira.

## Documentação do sistema
<sub> _Defina aqui os requisitos para a documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades, etc. Defina o que é esperado de documentação e quem será responsável por cria-la._ </sub>  
* RNF0016. Devem ser feitas documentações referentes às atualizações de conformidade em caso de mudanças de leis que influenciem no sistema.