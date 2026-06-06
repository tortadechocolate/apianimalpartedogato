O enum FurColor foi criado para representar as possíveis cores de pelagem de um gato. Utilizei um enumerado porque as cores possíveis são limitadas e previamente conhecidas, evitando o uso de Strings livres e reduzindo erros de digitação.

Cada constante possui:

Um código inteiro (code), utilizado para identificação.
Um nome de exibição (displayName), utilizado para mostrar um texto amigável ao usuário.

Também foi implementado o método estático fromCode(int code), que permite localizar uma constante a partir do seu código. Caso o código informado não exista, uma exceção IllegalArgumentException é lançada para indicar uso incorreto.

Decisões tomadas
Utilizei atributos private final para garantir que os valores não possam ser alterados após a criação da constante.
Implementei getters para permitir acesso controlado aos dados.
Utilizei um laço em fromCode() para percorrer os valores do enum, seguindo o mesmo padrão normalmente utilizado em enums com busca por código.