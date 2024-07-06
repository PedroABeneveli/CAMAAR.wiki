# Sprint 3

Scrum Master: Gustavo Borges Caldas Nogueira

Product Owner: Pedro Avila Beneveli

## Refatoramento de Código

Após a _Sprint 2_, foi verificada a necessidade de uma refatoração do código das views relativas aos _templates_, tanto na visualização e na criação, quanto na edição e deleção, visando otimizar a implementação e garantir que todas as funcionalidades dos mesmos operem de forma correta. Essa modificação ocasionou também uma mudança na implementação dos respectivos _controllers_ e _models_ das _views_, além de alterações nos testes **rspec** e nas **features do Cucumber** para se adequarem às diferenças em labels existentes. 

No âmbito das métricas de otimização do código, quanto à **Complexidade Ciclomática**, foi encontrado o erro `unitialized constant TokenCounter::RubyToken (NameError)` ao tentar executar a gema **Saikuro**, e tal métrica foi desconsiderada após instruções do monitor da matéria. 

## Métricas

### Cobertura dos Testes (RSpec)

Para visualizar a cobertura dos testes, basta executar os testes RSpec e abrir a página ```./coverage/index.html```. No topo da página podemos observar a porcentagem do código coberto por testes. A cobertura observada antes e depois do refatoramento são:
* Antes: **78.73%**
* Depois: **97.54%**

### ABC Score

Para analisar essa métrica, utilizamos a gema _rubycritic_, executando o comando ```rubycritic``` no terminal do projeto, para gerar um relatório que nos diz a complexidade de cada classe do nosso sistema. Para exemplificar uma métrica antes e depois do refatoramento, vamos observar a controladora _GerenciamentoController_, uma classe em que observamos uma alta complexidade. Temos que:
* Antes do refatoramento:
  * Complexidade: 199.03
  * Número de métodos: 5
  * Complexidade por método: 39.8
  * Obs.: o método _import_ possuía uma flog score de 121
* Depois do refatoramento:
  * Complexidade: 137.17
  * Número de métodos: 14
  * Complexidade por método: 9.8
  * Obs.: Não foi possível descobrir o novo flog score do método _import_ pois o Warning sumiu devido a diminuição de sua complexidade.

### Happy Path e Sad Path das features no Cucumber

Na versão da sprint 3, todos os testes feitos com o Cucumber estão passando, com apenas poucas alterações para a padronização entre os testes criados por diferentes pessoas, como na nomeação de textos e botôes. Podemos ver que os testes de aceitação estão passando ao executar o comando ```cucumber``` no diretório base de projeto e observarmos que os 30 cenários definidos estão aceitos, com nenhum falhando ou pendente.

### Documentação do código com RDoc

Todas as controladoras e _models_ criadas pelo grupo, incluindo os métodos de ambas, foram documentadas seguindo o guia de documentação do RDoc. As informações colocadas na documentação seguem as instruções da entrega da Sprint 3, que são:
* Uma breve descrição do que faz o método
* O método recebe argumentos? Se sim, quais/o que?
* O método retorna algum valor? Possui mais de uma possibilidade de retorno?
* O método possui algum efeito colateral? 

Para montar a documentação, basta executar o comando ```rdoc``` no diretório base do projeto. Com isso, vários arquivos serão gerados na pasta ```./doc```, e para acessar a página inicial basta executar o arquivo html ```./doc/index.html```. Com isso, será possível ver e selecionar a documentação dos arquivos do projeto.

Porém, devido a alta quantidade de arquivos gerados por bibliotecas externas e outros arquivos do rails, vários componentes não definidas por nós estão sem documentação ou com documentação confusa e sem sentido. As classes criadas para o CAMAAR estão na seção _Class and Module Index_.

## Responsabilidades

A divisão de tarefas e responsabilidades do grupo se deu da seguinte forma:
* ABC Score: Pedro Avila Beneveli e Mateus Oliveira Santos
* Cobertura dos testes: Gustavo Borges Caldas Nogueira, Luiz Eduardo Pereira Reis e Mateus Oliveira Santos
* Happy path e Sad path das features do Cucumber/RSpec: Todos
* Documentação do código: Akin Sangiacomo Bazila, Gustavo Borges Caldas Nogueira, Luiz Eduardo Pereira Reis e Pedro Avila Beneveli

Na parte do refatoramento do código, as responsabilidades foram distribuídas assim:
* Refatoramento dos templates: Mateus Oliveira Santos
* Refatoramento da importação de dados: Pedro Avila Beneveli
