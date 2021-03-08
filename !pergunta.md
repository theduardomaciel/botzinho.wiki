# !pergunta/questão
## Esse sistema ainda é novo (criado entre 05-08 de março de 2020), ou seja, ele pode apresentar problemas e inconstâncias

Acompanhe a seguir, todas as informações deste comando. 
Caso você não seja um moderador, essa página não contém informações úteis para você.

### COMANDOS:
Este são os principais comandos do sistema de questões.

> **!pergunta/questão [materia] [data] [horário] [aluno] [assuntos da aula]:** usado para criar uma aula no banco de dados do servidor em que a mensagem foi inserida.                                 
_(Exemplo: !aula Matemática 08/03 16:00 MeuNomeSemEspaços Assuntos que podem ser espaçados)_

> **!pergunta/questão lista:** envia uma lista com todas as questões cadastradas na aula com o ID informado, incluindo o enunciado, as alternativas e a resposta de cada questão.
_(Obs.: Caso haja muitas questões cadastradas em uma só aula o bot não será capaz de enviar a lista por conta do limite da API do Discord.)_

> **!pergunta/questão publicar:** publica a questão e torna possível a interação entre usuários.
No caso de uma questão aberta os usuários visualizam o enunciado da questão e respondem via DM para o Botzinho a resposta, que será analisada pelo bot como correta ou incorreta.
No caso de uma questão fechada os usuários marcam a alternativa que acham ser a correta através de uma das reações. Após o tempo da questão ou ao digitar o comando `!pergunta/aula finalizar`.

> **!pergunta/questão remover/deletar [id da aula] [id da questão]:** apaga uma questão do banco de dados da aula com id informado.

_(Obs.: Os comandos também podem ser inseridos em inglês, como por exemplo: publicar --> publish)`._