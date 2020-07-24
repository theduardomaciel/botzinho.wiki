# !EAD
## Sendo o principal comando do bot, esta seção será a mais longa de toda a documentação.

Acompanhe a seguir, todas as informações deste comando:

> **!ead [sem argumentos]:** quando não há argumentos, o bot envia a mensagem com todas as aulas do dia atual.           
_(Obs.: O dia informado pode aparecer incorreto em alguns momentos. **Isso ocorre porque o comando não foi recarregado**. Para atualizar o comando use `!reload ead`._
_(Obs.: O status padrão do link das aulas é `Indeterminado...`, ou seja, caso o link não esteja determinado, esta mensagem será o placeholder._

> **!ead [atual]:** este comando é simples e somente informa a aula atual, além de informar a aula seguinte.

> **!ead [offset]:** é responsável por determinar offset de tempo do aviso de aulas. O padrão brasileiro é 0, porém, ao exportar o bot para a nuvem, este offset é de 3 horas.
(Obs.: Atualmente quebrado...)

> **!ead [set] [número da aula]:** este comando determina o link da aula com o ID determinado pelo segundo argumento.
Exemplo: `!ead set 1 https://zoom.us/algumacoisaae.com`

> **!ead [all]:** EM BREVE...