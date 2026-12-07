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

Também existem alguns princípios de testes:

`FIRST`:

- `Fast`: Testes devem ser rápidos. Não devem demorar muito para finalizar.
- `Independent`: Testes devem ser independentes. Um teste não deve depender do resultado de outro teste, os testes devem ser independentes.
- `Repeatable`: Testes devem ser repetíveis. Um teste deve sempre retornar o mesmo resultado independente de quantas vezes é executado.
- `Self-Validating`: Testes devem ser auto-validados, o próprio teste deve ter uma saída bem definida que é válida ou não, fazendo que ele passe ou falhe.
- `Timely`: Testes devem ser escritos no momento certo, devem ser escritos antes do código fonte.

`TDD` que possuí 3 leis:

- `Primeira Lei`: Você não pode escrever nenhum código até que você tenha escrito um teste que detecte uma possível falha.
- `Segunda Lei`: Você não pode escrever mais do que o suficiente para detectar a falha.
- `Terceira Lei`: Você não pode escrever mais do que o suficiente para fazer o teste passar.

> Essas leis são usadas para garantir que o código está sendo testado corretamente e que sejam ciclos curtos de desenvolvimento.

### Test double

Um `test double` é um padrão que tem o **objetivo de substituir um `DOC (depended-on component)` em um determinado tipo de teste** por motivos de performance ou segurança. Existem alguns tipos de `test doubles`:

- `Dummy Object` - Objetos que criamos apenas para completar a lista de parâmetros que precisamos passar para invocar um determinado método (exemplo: um _nome_, uma _senha_, um _número_);
- `Stubs` - Objetos que retornam respostas prontas, definidas para um determinado teste, por questão de performance ou segurança (exemplo: quando eu executar o método `fazer pedido`, preciso que o método `pegar cotação do dólar` retorne R$3,00);
- `Spies` - Objetos que "espionam" a execução do método e armazenam os resultados para verificação posterior (exemplo: quando eu executar o método `fazer pedido`, preciso saber se o método `enviar email` foi invocado internamente e com quais parâmetros);
- `Mocks` - Objetos similares a `stubs` e `spies`, permitem que você diga exatamente o que quer que ele faça e o teste vai quebrar se isso não acontecer;
- `Fakes` - Objetos que tem implementações que simulam o funcionamento da instância real, que seria utilizada em produção (exemplo: uma base de dados em memória);

</details>

## Clean Architecture

O código é uma mera `sequência de instruções`, enquanto o design reflete a `interação de vários blocos` e a arquitetura é a `sustentação para que tudo alcance o resultado necessário em cada contexto`.

A orientação a objeto está ligada a 2 coisas:

1. Proteção de invariância: protege as características do objeto. Para isso são usados modificadores de acesso, como `private`, `protected` e `public`.
2. Disciplina sobre a mudança indireta de controle: a ideia é que um objeto não deve ser modificado por outro objeto, mas sim por ele mesmo.

<details>
<summary>Ports and Adapters</summary>

A arquitetura limpa é baseada em 4 conceitos:

1. `Entities`: São as entidades do sistema, são objetos que possuem identidade, que são únicos e possuem regras de negócio independentes.
2. `Use Cases`: São os casos de uso do sistema, são objetos que representam as regras de negócio.
3. `Controllers`: São os controladores do sistema, são objetos que representam a interface do sistema.
4. `Frameworks and Drivers`: São os frameworks e drivers do sistema, são objetos que representam a infraestrutura do sistema.

A ideia é que os objetos de `Use Cases` não devem depender de objetos de `Controllers` e `Frameworks and Drivers`, mas sim o contrário. Dessa forma, é possível garantir que a regra de negócio do sistema não dependa da interface do sistema.

### Drivers

Os drivers são os objetos que representam a infraestrutura do sistema. Eles são responsáveis por fazer a comunicação com o mundo externo. Alguns exemplos de drivers são:

- `UI`
- `Test Cases`
- `Aplicações remotas`
- `Single Page Applications`
- `Mobile App`
- `HTTP`
- `File System`

### Driven

Os driven são os objetos que representam a regra de negócio do sistema. Eles são responsáveis por fazer a comunicação com os drivers. Alguns exemplos de driven são:

- `Database`
- `Remote Application`
- `SMTP`
- `Entity`

</details>
