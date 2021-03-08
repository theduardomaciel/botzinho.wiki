# !aula
## Esse sistema ainda é novo (criado entre 05-08 de março de 2020), ou seja, ele pode apresentar problemas e inconstâncias

Acompanhe a seguir, todas as informações deste comando. Caso você seja somente um aluno, o único sub-comando que não envolve configurações é o: `!aula lista`.

### COMANDOS GERAIS:
Este são os principais comandos do sistema de aulas. Caso você seja somente um aluno, estas informações não são necessárias para você.

> **!aula [materia] [data] [horário] [aluno] [assuntos da aula]:** usado para criar uma aula no banco de dados do servidor em que a mensagem foi inserida.                                 
_(Exemplo: !aula Matemática 08/03 16:00 MeuNomeSemEspaços Assuntos que podem ser espaçados)_

> **!aula lista:** envia uma lista com todas as aulas cadastradas no servidor, incluindo as informações de matéria, data, horário, nome do aluno ministrador e assuntos da aula.
_(Obs.: Caso haja muitas aulas no servidor o bot não será capaz de enviar a lista por conta do limite da API do Discord.)_

> **!aula publicar:** publica as informações da aula no canal em que o comando foi enviado, avisando a todos que uma nova aula será ministrada na data informada.
_(Obs.: O bot também reage com um foguetinho 🚀 para dar uma prévia do engajamento dos alunos)_

> **!aula remover/deletar [id da aula]:** apaga uma aula do banco de dados do servidor                                                                                                         
Exemplo: `!aula delete 0 [o id pode ser visualizado com o comando de lista]

_(Obs.: Os comandos também podem ser inseridos em inglês, como por exemplo: publicar --> publish)`._