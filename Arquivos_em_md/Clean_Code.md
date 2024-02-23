# Clean Code e Clean Architecture

## Clean Code

<details>
<summary>Code Smells</summary>

Code smells são sintomas de problemas no código. Eles são sintomas de que o código pode estar ruim. Alguns exemplos de code smells são:

1. `Nome estranho`: Um nome de variável, método, classe, arquivo ou diretório que não faz sentido.

> Soluções: Renomear para um nome que faça sentido.

2. `Linhas em branco`: Muitas linhas em branco podem indicar que o código está mal organizado.

> Soluções: Apagar linhas em branco, extrair métodos que estão sendo separados pela linha em branco.

3. `Comentários`: Comentários demais podem indicar que o código está mal escrito, um código bem escrito não precisa de muitos comentários, exceto em casos de documentação de métodos.

> Soluções: Apagar comentários, introduzir variável explicativa, extrair método, introduzir método semântico.

4. `Código morto`: Código que não é mais utilizado.

> Soluções: Apagar código.

5. `Condições complexas`: Condições confusas e aninhadas.

> Soluções: Simplificar condições, inverter condições, introduzir ternários, extrair condição.

6. `Números mágicos`: Números que não fazem sentido no código.

> Soluções: Extrair constante, introduzir variável explicativa.

7. `Tratamento inadequado de exceções`: Tratamento de exceções que não fazem sentido.

> Soluções: Tratar exceções de forma adequada, lançar exceções de forma adequada.

8. `Excesso de parâmetros`: Métodos que recebem muitos parâmetros.

> Soluções: Introduzir objeto, extrair objeto.

9. `Classe muito grande`: Classes que fazem muitas coisas.

> Soluções: Extrair classe, introduzir classe semântica.

10. `Métodos muito grandes`: Métodos que fazem muitas coisas.

> Soluções: Extrair método, introduzir método semântico.

</details>

<details>
<summary>Testes</summary>

Existem vários tipos de testes, os mais comuns são `testes unitários`, `testes de integração` e `testes end-to-end`. A ideia é que não se deve implementar somente um tipo de teste, mas uma combinação deles. Dessa forma, é possível garantir que o código está funcionando corretamente em múltiplos níveis.

Além de existirem vários tipos de testes, também existem várias formas de testar. A forma mais comum é `TDD` (Test Driven Development), que consiste em escrever os testes antes de implementar o código. Outra forma de testar é `BDD` (Behavior Driven Development), que consiste em escrever testes que descrevem o comportamento do código.

Também existem princípios de testes, como o `FIRST`:

- `Fast`: Testes devem ser rápidos.
- `Independent`: Testes devem ser independentes.
- `Repeatable`: Testes devem ser repetíveis.
- `Self-Validating`: Testes devem ser auto-validados.
- `Timely`: Testes devem ser escritos no momento certo.

</details>

## Clean Architecture

A orientação a objeto está ligada a 2 coisas:

1. Proteção de invariância: protege as características do objeto. Para isso são usados modificadores de acesso, como `private`, `protected` e `public`.
2. Disciplina sobre a mudança indireta de controle: a ideia é que um objeto não deve ser modificado por outro objeto, mas sim por ele mesmo.
