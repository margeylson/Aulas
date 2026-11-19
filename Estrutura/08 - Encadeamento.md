# Encadeamento de Elementos em Python

## 1. Introdução

Quando trabalhamos com listas em Python, normalmente utilizamos estruturas como:

```python
numeros = [2, 3, 4]
```

Nesse caso, os valores ficam armazenados em uma única estrutura, e podemos acessar seus elementos utilizando índices.

Entretanto, existe outra maneira de organizar informações: o **encadeamento de elementos**.

Nesse modelo, cada elemento armazena uma informação e uma referência para outro elemento. Dessa forma, podemos estabelecer uma sequência de elementos conectados entre si.

Essa organização é uma das bases para a implementação de estruturas de dados, como as listas simplesmente encadeadas.

## 2. O que é um elemento?

Para começar, precisamos criar uma classe que represente cada elemento da nossa estrutura.

Observe:

```python
class Elemento:
    def __init__(self):
        self.proximo = None
        self.valor = 0
```

Nossa classe possui dois atributos:

- `valor`: armazena a informação do elemento.
- `proximo`: armazena uma referência para o próximo elemento.

Mas o que significa armazenar uma referência?

Imagine que criamos três objetos:

```python
el1 = Elemento()
el2 = Elemento()
el3 = Elemento()
```

Cada objeto possui seu próprio espaço de memória e seus próprios atributos.

Podemos estabelecer uma conexão entre eles:

```python
el1.proximo = el2
el2.proximo = el3
```

Agora, o primeiro elemento conhece o segundo, e o segundo conhece o terceiro.

O terceiro elemento ainda não aponta para ninguém. Portanto, seu atributo `proximo` continua com o valor `None`.

## 3. Como funciona o encadeamento?

Podemos representar nossa estrutura da seguinte maneira:

```text
+-------+       +-------+       +-------+
|   2   |       |   3   |       |   4   |
|       |       |       |       |       |
|proximo| ----> |proximo| ----> |proximo| ----> None
+-------+       +-------+       +-------+
```

Observe que cada elemento possui uma referência para o próximo.

Essa conexão permite percorrer todos os elementos da estrutura sem precisar utilizar índices.

Uma característica importante é que o último elemento sempre aponta para `None`, indicando que não existe outro elemento depois dele.

## 4. Criando uma estrutura encadeada

Vamos utilizar o código desenvolvido em sala para construir uma sequência com três elementos.

```python
class Elemento:
    def __init__(self):
        self.proximo = None
        self.valor = 0

primeiro = None
ultimo = None

el = Elemento()
el.valor = 2
primeiro = el
ultimo = el

el = Elemento()
el.valor = 3
ultimo.proximo = el
ultimo = el

el = Elemento()
el.valor = 4
ultimo.proximo = el
ultimo = el
```

Vamos compreender cada etapa.

### 4.1. Inicializando as referências

```python
primeiro = None
ultimo = None
```

Criamos duas variáveis:

- `primeiro`: guarda a referência para o primeiro elemento.
- `ultimo`: guarda a referência para o último elemento.

Inicialmente, ambas recebem `None`, pois ainda não existem elementos na estrutura.

### 4.2. Inserindo o primeiro elemento

```python
el = Elemento()
el.valor = 2

primeiro = el
ultimo = el
```

Criamos um objeto da classe `Elemento` e armazenamos o valor `2`.

Como esse é o primeiro elemento da estrutura, tanto `primeiro` quanto `ultimo` passam a apontar para ele.

Representação:

```text
primeiro
   |
   v
+-------+
|   2   |
|proximo| ----> None
+-------+
   ^
   |
 ultimo
```

Observe que, nesse momento, o primeiro e o último elemento são o mesmo objeto.

### 4.3. Inserindo o segundo elemento

```python
el = Elemento()
el.valor = 3

ultimo.proximo = el
ultimo = el
```

Agora precisamos entender duas operações importantes.

**Primeira operação:**

```python
ultimo.proximo = el
```

Como `ultimo` aponta para o primeiro elemento, estamos alterando o atributo `proximo` desse elemento.

Ele passa a apontar para o novo objeto, que armazena o valor `3`.

**Segunda operação:**

```python
ultimo = el
```

Atualizamos a variável `ultimo`, que agora passa a apontar para o novo último elemento.

Representação:

```text
primeiro
   |
   v
+-------+       +-------+
|   2   |       |   3   |
|proximo| ----> |proximo| ----> None
+-------+       +-------+
                    ^
                    |
                  ultimo
```

### 4.4. Inserindo o terceiro elemento

O processo se repete:

```python
el = Elemento()
el.valor = 4

ultimo.proximo = el
ultimo = el
```

Primeiro, conectamos o último elemento ao novo objeto.

Depois, atualizamos a referência `ultimo`.

Representação:

```text
primeiro
   |
   v
+-------+       +-------+       +-------+
|   2   |       |   3   |       |   4   |
|proximo| ----> |proximo| ----> |proximo| ----> None
+-------+       +-------+       +-------+
                                    ^
                                    |
                                  ultimo
```

Agora temos três elementos encadeados.

## 5. Percorrendo os elementos

Depois de construir a estrutura, precisamos de uma maneira de acessar seus elementos.

Como não utilizamos índices, precisamos seguir as referências armazenadas em `proximo`.

Observe:

```python
aux = primeiro

while aux:
    print(aux.valor)
    aux = aux.proximo
```

Vamos entender o funcionamento.

Primeiro, criamos uma variável auxiliar:

```python
aux = primeiro
```

Ela começa apontando para o primeiro elemento.

Depois, utilizamos um laço `while`:

```python
while aux:
```

Enquanto `aux` não for `None`, significa que existe um elemento para acessar.

Dentro do laço:

```python
print(aux.valor)
```

Exibimos o valor armazenado no elemento atual.

Em seguida:

```python
aux = aux.proximo
```

Atualizamos a variável auxiliar para que ela passe a apontar para o próximo elemento.

O processo continua até chegarmos ao último elemento. Como seu atributo `proximo` contém `None`, o laço termina.

Resultado:

```text
2
3
4
```

**Atenção:** utilizamos a variável `aux` para percorrer a estrutura porque não queremos perder a referência armazenada em `primeiro`.

Se alterássemos diretamente `primeiro`, poderíamos perder o acesso ao início da estrutura.

## 6. Visualizando o percurso passo a passo

Considere a estrutura:

```text
primeiro
   |
   v
+-------+       +-------+       +-------+
|   2   | ----> |   3   | ----> |   4   | ----> None
+-------+       +-------+       +-------+
```

O percurso acontece da seguinte maneira:

| Iteração | Elemento atual (`aux`) | Próxima referência |
|---|---:|---|
| 1 | 2 | Elemento com valor 3 |
| 2 | 3 | Elemento com valor 4 |
| 3 | 4 | `None` |
| 4 | O laço termina | Não existe próximo elemento |

Perceba que não precisamos saber quantos elementos existem na estrutura. O próprio encadeamento permite descobrir quando chegamos ao final.

## 7. Diferença entre listas comuns e elementos encadeados

Até agora, utilizamos uma estrutura encadeada para armazenar os valores `2`, `3` e `4`.

Mas qual é a diferença entre essa organização e uma lista tradicional do Python?

| Característica | Lista Python | Elementos encadeados |
|---|---|---|
| Organização | Elementos armazenados em uma lista | Objetos conectados por referências |
| Acesso por índice | Sim | Não diretamente |
| Percurso | Pode utilizar índices ou `for` | Segue as referências |
| Próximo elemento | Determinado pelo índice | Indicado pelo atributo `proximo` |
| Inserção de elementos | Gerenciada pela própria lista | Exige atualizar as referências |

Uma observação importante: as listas tradicionais do Python possuem mecanismos internos de gerenciamento de memória e podem realizar diversas operações de forma bastante eficiente. O objetivo do encadeamento é compreender outra forma de organizar e relacionar elementos.

## 8. Vantagens e características do encadeamento

O encadeamento apresenta algumas características importantes:

**1. Organização por referências**

Os elementos não precisam estar fisicamente lado a lado na memória. A conexão acontece por meio das referências armazenadas em cada objeto.

**2. Crescimento dinâmico**

Podemos criar novos elementos conforme a necessidade, sem precisar definir previamente uma quantidade máxima de posições.

**3. Inserção e remoção**

Podemos inserir ou remover elementos alterando as referências entre os objetos. Em determinadas situações, essas operações podem ser realizadas sem deslocar todos os demais elementos.

**4. Acesso sequencial**

Para chegar a um elemento, precisamos partir do início e seguir as referências até encontrá-lo. Não temos acesso direto por índice como em uma lista Python.

## 9. Exercícios de fixação

### Questão 1

Considere o seguinte código:

```python
class Elemento:
    def __init__(self):
        self.proximo = None
        self.valor = 0


primeiro = Elemento()
primeiro.valor = 10

segundo = Elemento()
segundo.valor = 20

terceiro = Elemento()
terceiro.valor = 30

primeiro.proximo = segundo
segundo.proximo = terceiro
```

Responda:

a) Qual é o valor armazenado no primeiro elemento?

b) Qual objeto é referenciado por `segundo.proximo`?

c) Qual é o valor de `terceiro.proximo`?

d) Por que o terceiro elemento não precisa apontar para outro objeto?

### Questão 2

Uma estrutura possui quatro elementos com os seguintes valores:

```text
5 -> 10 -> 15 -> 20 -> None
```

Explique o que aconteceria se executássemos:

```python
aux = primeiro

aux = aux.proximo
aux = aux.proximo
```

Qual elemento estará sendo referenciado por `aux` ao final das operações?

### Questão 3

Observe o trecho:

```python
el = Elemento()
el.valor = 50

ultimo.proximo = el
```

a) Qual é a finalidade da primeira linha?

b) O que acontece na segunda linha?

c) O que acontece na terceira linha?

d) Por que precisamos atualizar `ultimo` depois de conectar o novo elemento?

### Questão 4

Uma escola deseja armazenar os números de matrícula dos alunos utilizando elementos encadeados.

Cada elemento deverá armazenar:
- O número de matrícula;
- Uma referência para o próximo elemento.

Implemente uma estrutura capaz de armazenar os números `101`, `102`, `103` e `104`.

Depois, percorra a estrutura e apresente os números de matrícula.

### Questão 5

Imagine que uma estrutura possui cinco elementos encadeados.

Um programador deseja acessar diretamente o quarto elemento utilizando:

```python
aux = primeiro
aux = aux.proximo
aux = aux.proximo
aux = aux.proximo
```

Explique por que essa operação não utiliza índices e como o programa consegue chegar ao quarto elemento.

### Questão 6

Um programador executou o seguinte código para percorrer uma estrutura:

```python
aux = primeiro

while aux:
    print(aux.valor)
```

Entretanto, o programa não termina.

Explique o motivo do problema e apresente a linha que precisa ser acrescentada para corrigir o percurso.

## 10. Para concluir

O encadeamento permite organizar informações por meio de objetos que mantêm referências uns para os outros.

Neste primeiro exemplo, trabalhamos com uma estrutura simples, na qual cada elemento possui:

- Um valor;
- Uma referência para o próximo elemento.

Essa organização é conhecida como **lista simplesmente encadeada**.

Compreender esse funcionamento é fundamental para estudar estruturas mais elaboradas, como listas duplamente encadeadas, pilhas, filas e outras estruturas de dados.

O ponto principal é entender que não estamos apenas armazenando valores: estamos construindo uma sequência de objetos conectados por referências.
