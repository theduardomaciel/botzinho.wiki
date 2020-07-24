# !EAD
## Sendo o principal sistema do bot, esta seção será a mais longa de toda a documentação.

Acompanhe a seguir, todas as informações deste comando. Lembrando que caso você seja um aluno, as informações necessárias são as gerais.

### COMANDOS GERAIS:
Este são os principais comandos do sistema de EAD. Caso você seja somente um aluno, estas são as informações necessárias para você.

> **!ead [sem argumentos]:** quando não há argumentos, o bot envia a mensagem com todas as aulas do dia atual.                                     
_(Obs.: O status padrão do link das aulas é `Indeterminado...`, ou seja, caso o link não haja links, nenhum moderador atualizou as aulas ainda._

> **!ead atual:** este comando é simples e somente informa a aula atual, além de informar a aula seguinte.

**Em relação aos diferentes sistemas criados para auxiliar os estudos, temos os seguintes:**
* Chat Geral: canal destinado ao diálogo dos alunos (provavelmente caótico), em que é possível responder dúvidas, em relação a questões, atividades, trabalhos e provas.
* Canal de Atividades: neste canal estarão disponíveis as atividades da semana, com sua descrição e prazo de entrega. Dentro desse sistema há também um marcador de realização de atividades, em que você pode marcar caso tenha realizado determinada atividade.

***

### MODERAÇÃO:

> **!ead offset [valor em horas]:** é responsável por determinar offset de tempo do aviso de aulas. O padrão brasileiro é 0, porém, ao exportar o bot para a nuvem, este offset é de 3 horas.

> **!ead set [número da aula]:** determina o link da aula determinada segundo argumento, sendo, por exemplo, 1, a primeira aula

Exemplo: `!ead set 1 https://zoom.us/algumacoisaae.com`           
_(Obs.: A aula 5 é identificada como INTERVALO, ou seja, caso queira mudar os links específicos, ignore a 5a aula e continue a partir da sexta._

> **!ead all [links]:** EM BREVE...