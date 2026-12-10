# Pilhas em Estrutura de Dados

## 1. O que é uma pilha?

Uma **pilha** é uma estrutura de dados linear na qual os elementos são inseridos e removidos seguindo uma regra específica: o último elemento que entra é o primeiro que sai.

Essa regra é conhecida como **LIFO (Last In, First Out)**, que significa:

**O último a entrar é o primeiro a sair.**

Imagine uma pilha de pratos em uma cozinha. Quando alguém coloca um prato sobre os demais, ele fica no topo. Quando alguém precisa retirar um prato, normalmente retira justamente aquele que está por cima.

O mesmo acontece em uma estrutura de dados do tipo pilha.

### Exemplo

Imagine que precisamos organizar containers que chegam a um terminal portuário.

Inicialmente, não existe nenhum container:

```text
Pilha vazia
```

Empilhamos um container com bicicletas:

```text
       TOPO
        |
   +----------+
   | Bicicleta|
   +----------+
```

Em seguida, empilhamos um container com camisas:

```text
       TOPO
        |
   +----------+
   | Camisas  |
   +----------+
   | Bicicleta|
   +----------+
```

Por último, empilhamos um container com máscaras:

```text
       TOPO
        |
   +----------+
   | Máscaras |
   +----------+
   | Camisas  |
   +----------+
   | Bicicleta|
   +----------+
```

Observe que o último container inserido está no topo.

Se precisarmos retirar um container, retiraremos primeiro o que contém máscaras. Depois, o que contém camisas. Por último, o que contém bicicletas.

Isso é LIFO!

---

## 2. Principais operações de uma pilha

Uma pilha possui algumas operações fundamentais.

| Operação | Descrição |
|---|---|
| Empilhar (push) | Insere um elemento no topo da pilha. |
| Desempilhar (pop) | Remove e retorna o elemento que está no topo. |
| Consultar o topo (peek) | Consulta o elemento do topo sem removê-lo. |
| Verificar se está vazia | Informa se a pilha não possui elementos. |
| Ver tamanho | Retorna a quantidade de elementos. |
| Visualizar | Percorre os elementos para apresentá-los. |

É importante compreender que as operações tradicionais de inserção e remoção acontecem no topo da pilha.

Não podemos retirar diretamente um elemento que esteja no meio sem antes retirar os elementos que estão acima dele.

---

## 3. Representação de uma pilha

Existem diferentes maneiras de implementar uma pilha.

Podemos utilizar, por exemplo:

- Vetores ou listas do Python.
- Listas simplesmente encadeadas.

Nesta aula, trabalharemos com uma implementação utilizando **lista simplesmente encadeada**.

Cada elemento possui uma referência para o próximo elemento da estrutura.

No nosso exemplo, utilizaremos a classe `Container`.

## 4. A classe Container

Observe o código:

```python
class Container:
    def __init__(self, produto, origem, destino):
        self.produto = produto
        self.origem = origem
        self.destino = destino
        self.proximo = None

    def __str__(self):
        return f'''Produto: {self.produto}
        Origem: {self.origem}
        Destino: {self.destino}
        --------
        '''

    def setProximo(self, container):
        self.proximo = container

    def getProximo(self):
        return self.proximo
```

A classe `Container` representa cada elemento armazenado na pilha.

Cada container possui:

- `produto`: produto transportado.
- `origem`: local de origem.
- `destino`: local de destino.
- `proximo`: referência para o próximo container da pilha.

### Entendendo o atributo proximo

O atributo `proximo` é fundamental para o encadeamento.

Imagine dois containers:

```python
c1 = Container('Bicicleta', 'China', 'ES-BR')
c2 = Container('Camisa', 'China', 'BA-BR')
```

Podemos estabelecer uma ligação entre eles:

```python
c2.setProximo(c1)
```

Agora, o container `c2` aponta para `c1`.

Representação:

```text
c2                  c1
+---------+         +----------+
| Camisa  | ------> | Bicicleta|
+---------+         +----------+
```

O método `setProximo()` estabelece essa ligação.

Já o método `getProximo()` permite recuperar a referência para o próximo elemento.

**Atenção:** o atributo `proximo` não armazena outro container diretamente. Ele mantém uma referência para outro objeto.

---

## 5. A classe Pilha

Agora que conhecemos a classe `Container`, podemos construir a estrutura responsável por organizar esses objetos.

```python
from elemento import Container

class Pilha:
    def __init__(self):
        self.topo = None
        self.tamanho = 0
```

A classe `Pilha` possui dois atributos importantes.

### Atributo topo

O atributo `topo` indica qual é o elemento que está no início da pilha.

Quando a pilha está vazia:

```python
self.topo = None
```

Quando inserimos o primeiro elemento, `topo` passa a apontar para ele.

### Atributo tamanho

O atributo `tamanho` armazena a quantidade de elementos presentes na pilha.

Inicialmente:

```python
self.tamanho = 0
```

A cada inserção, o tamanho aumenta em uma unidade.

A cada remoção, o tamanho diminui em uma unidade.

---

## 6. Verificando se a pilha está vazia

Observe o método:

```python
def esta_vazia(self):
    return True if self.tamanho == 0 else False
```

Esse método verifica se o tamanho da pilha é igual a zero.

Se for, retorna `True`.

Caso contrário, retorna `False`.

Exemplo:

```python
if minhaPilha.esta_vazia():
    print('A pilha está vazia!')
else:
    print('Existem elementos na pilha!')
```

Também poderíamos escrever o método de uma maneira mais simples:

```python
def esta_vazia(self):
    return self.tamanho == 0
```

O resultado é exatamente o mesmo.

---

## 7. Empilhando elementos

A operação de empilhar consiste em inserir um novo elemento no topo da pilha.

Observe o método:

```python
def empilhar(self, container):
    if self.topo == None:
        self.topo = container
        self.tamanho += 1
        print('Empilhado!')
    else:
        container.setProximo(self.topo)
        self.topo = container
        self.tamanho += 1
        print('Empilhado!')
```

Vamos entender o funcionamento.

### Situação 1: pilha vazia

Quando a pilha está vazia, o atributo `topo` possui valor `None`.

Nesse caso, o primeiro container passa a ser o topo.

```python
self.topo = container
```

Representação:

```text
       TOPO
        |
   +----------+
   | Bicicleta|
   +----------+
```

### Situação 2: pilha com elementos

Imagine que já temos um container na pilha:

```text
       TOPO
        |
   +----------+
   | Bicicleta|
   +----------+
```

Agora queremos inserir um container com camisas.

Primeiro, precisamos fazer o novo container apontar para o antigo topo:

```python
container.setProximo(self.topo)
```

Depois, atualizamos o topo:

```python
self.topo = container
```

O resultado será:

```text
       TOPO
        |
   +----------+
   | Camisas  |
   +----------+
        |
        v
   +----------+
   | Bicicleta|
   +----------+
```

Perceba que o novo elemento passa a ocupar o topo, enquanto o antigo topo permanece na pilha.

### O que acontece com o tamanho?

Sempre que inserimos um elemento, precisamos incrementar o tamanho:

```python
self.tamanho += 1
```

Isso mantém a contagem atualizada.

### Uma implementação mais enxuta

Podemos simplificar o método, pois o incremento do tamanho e a mensagem são iguais nos dois casos:

```python
def empilhar(self, container):
    container.setProximo(self.topo)
    self.topo = container
    self.tamanho += 1
    print('Empilhado!')
```

Observe que essa implementação também funciona quando a pilha está vazia.

Isso acontece porque, inicialmente, `self.topo` vale `None`. Portanto, o novo container simplesmente apontará para `None`.

---

## 8. Desempilhando elementos

A operação de desempilhar remove o elemento que está no topo da pilha.

Observe o código original:

```python
def desempilhar(self):
    if self.topo == None:
        print('Não existem Containers para desempilhar')
        return False
    else:
        carga = self.topo
        self.topo = self.topo.getProximo()
        return carga
```

Vamos compreender cada etapa.

### Situação 1: pilha vazia

Se `self.topo == None`, não existe nenhum elemento para remover.

Nesse caso, o método informa que a pilha está vazia e retorna `False`.

### Situação 2: pilha com elementos

Imagine a seguinte pilha:

```text
       TOPO
        |
   +----------+
   | Máscaras |
   +----------+
        |
   +----------+
   | Camisas  |
   +----------+
        |
   +----------+
   | Bicicleta|
   +----------+
```

O primeiro comando:

```python
carga = self.topo
```

Guarda uma referência para o elemento que será removido.

Depois:

```python
self.topo = self.topo.getProximo()
```

O topo passa a apontar para o segundo elemento.

A estrutura fica assim:

```text
       TOPO
        |
   +----------+
   | Camisas  |
   +----------+
        |
   +----------+
   | Bicicleta|
   +----------+
```

O container com máscaras deixa de fazer parte da pilha, mas continua acessível pela variável `carga`, que será retornada.

### Um detalhe importante no código original

Observe que o método `desempilhar()` não atualiza o atributo `tamanho`.

Isso significa que a quantidade de elementos ficará incorreta depois de uma remoção.

Por exemplo:

- A pilha possui 3 elementos.
- Desempilhamos um elemento.
- A pilha passa a possuir 2 elementos.
- Entretanto, `tamanho` continua valendo 3.

Para corrigir isso, precisamos decrementar o tamanho.

A implementação corrigida fica:

```python
def desempilhar(self):
    if self.topo == None:
        print('Não existem Containers para desempilhar')
        return False

    carga = self.topo
    self.topo = self.topo.getProximo()
    self.tamanho -= 1

    return carga
```

Agora, sempre que um elemento for removido, o tamanho será atualizado.

**Importante:** não basta retirar o elemento da estrutura. Também precisamos manter os atributos de controle coerentes com a quantidade real de elementos.

---

## 9. Consultando o elemento do topo

Uma operação bastante útil é consultar qual elemento está no topo sem removê-lo.

Essa operação é conhecida como `peek`.

Podemos implementá-la assim:

```python
def consultar_topo(self):
    if self.topo == None:
        return None

    return self.topo
```

Se a pilha estiver vazia, retornamos `None`.

Caso contrário, retornamos o elemento que está no topo.

Observe a diferença:

- `desempilhar()`: remove e retorna o elemento.
- `consultar_topo()`: apenas retorna o elemento, sem removê-lo.

Essa distinção é fundamental para compreender o comportamento de uma pilha.

---

## 10. Consultando o tamanho da pilha

O método utilizado na aula é:

```python
def ver_tamanho(self):
    return self.tamanho
```

Ele simplesmente retorna a quantidade de elementos armazenados.

Exemplo:

```python
print(minhaPilha.ver_tamanho())
```

Se existirem três containers na pilha, o resultado será:

```text
3
```

A consulta ao tamanho é uma operação simples porque não precisamos percorrer os elementos. A quantidade já está armazenada no atributo `tamanho`.

---

## 11. Visualizando os elementos da pilha

Observe o método:

```python
def visualizar_pilha(self):
    aux = self.topo

    while aux:
        print(aux)
        aux = aux.getProximo()
```

Esse método percorre todos os elementos da pilha, começando pelo topo.

### Entendendo o funcionamento

Primeiro:

```python
aux = self.topo
```

Criamos uma variável auxiliar que recebe a referência para o topo.

Depois:

```python
while aux:
```

Enquanto existir um elemento, o laço continuará executando.

Dentro do laço:

```python
print(aux)
```

Exibimos as informações do container.

Em seguida:

```python
aux = aux.getProximo()
```

Avançamos para o próximo elemento.

O processo se repete até que `aux` receba `None`.

### Exemplo de visualização

Considerando os três containers inseridos na aula:

```text
Produto: Máscaras
Origem: Índia
Destino: SP-BR

Produto: Camisa
Origem: China
Destino: BA-BR

Produto: Bicicleta
Origem: China
Destino: ES-BR
```

Observe que a visualização começa pelo último elemento inserido.

**Atenção:** a variável `aux` é utilizada apenas para percorrer a estrutura. Não devemos alterar `self.topo` durante a visualização, pois ele é a referência que permite acessar o início da pilha.

---

## 12. Entendendo o programa principal

Na aula, utilizamos o seguinte código:

```python
minhaPilha = Pilha()

print(minhaPilha.ver_tamanho())

novo = Container('Bicicleta', 'China', 'ES-BR')
minhaPilha.empilhar(novo)

novo = Container('Camisa', 'China', 'BA-BR')
minhaPilha.empilhar(novo)

novo = Container('Máscaras', 'Índia', 'SP-BR')
minhaPilha.empilhar(novo)

print(minhaPilha.ver_tamanho())

minhaPilha.visualizar_pilha()
```

Vamos analisar a sequência.

### Primeiro: criação da pilha

```python
minhaPilha = Pilha()
```

Criamos um objeto da classe `Pilha`.

Nesse momento:

```text
topo = None
tamanho = 0
```

### Segundo: inserção dos containers

```python
novo = Container('Bicicleta', 'China', 'ES-BR')
minhaPilha.empilhar(novo)
```

Criamos um container e o inserimos na pilha.

Depois fazemos o mesmo com os outros dois:

```python
novo = Container('Camisa', 'China', 'BA-BR')
minhaPilha.empilhar(novo)

novo = Container('Máscaras', 'Índia', 'SP-BR')
minhaPilha.empilhar(novo)
```

Ao final, temos:

```text
       TOPO
        |
   +----------+
   | Máscaras |
   +----------+
        |
   +----------+
   | Camisas  |
   +----------+
        |
   +----------+
   | Bicicleta|
   +----------+
```

### Terceiro: visualização

```python
minhaPilha.visualizar_pilha()
```

O programa percorre a estrutura a partir do topo, apresentando os containers na ordem em que serão removidos.

---

## 13. O que significa utilizar := no desempilhamento?

Na aula, também utilizamos:

```python
if c := minhaPilha.desempilhar():
    print(c)
```

Esse operador é chamado de **operador de atribuição expressiva** (ou operador walrus).

Ele permite atribuir um valor a uma variável e utilizar esse mesmo valor em uma condição.

Nesse exemplo, o resultado de `desempilhar()` é atribuído à variável `c`.

Se o retorno for verdadeiro, o conteúdo será exibido.

Quando a pilha estiver vazia, o método retorna `False`, e o bloco não será executado.

O mesmo comportamento poderia ser escrito de maneira mais tradicional:

```python
c = minhaPilha.desempilhar()

if c:
    print(c)
```

As duas formas funcionam.

---

## 14. Por que uma pilha é uma lista encadeada?

Na implementação da aula, utilizamos objetos que apontam para outros objetos.

Cada container possui uma referência chamada `proximo`.

Assim, os elementos ficam conectados por meio dessas referências.

A diferença é que, em uma pilha, existe uma regra de utilização: as inserções e remoções tradicionais acontecem no topo.

Portanto:

- A lista simplesmente encadeada é uma forma de organizar os elementos.
- A pilha é uma estrutura de dados que define como esses elementos devem ser inseridos e removidos.

Uma pilha pode ser implementada utilizando uma lista encadeada, mas nem toda lista encadeada é uma pilha.

---

## 15. Complexidade das operações

A complexidade representa como o custo de uma operação cresce conforme aumenta a quantidade de elementos armazenados.

Na implementação estudada, temos:

| Operação | Complexidade | Justificativa |
|---|---|---|
| Empilhar | O(1) | Insere diretamente no topo. |
| Desempilhar | O(1) | Remove diretamente o topo. |
| Consultar topo | O(1) | Acesso direto ao atributo `topo`. |
| Verificar se está vazia | O(1) | Consulta o tamanho. |
| Consultar tamanho | O(1) | Retorna um atributo já armazenado. |
| Visualizar | O(n) | Precisa percorrer todos os elementos. |

### Por que empilhar é O(1)?

Porque não precisamos percorrer a pilha para inserir um elemento.

Basta:

1. Fazer o novo elemento apontar para o antigo topo.
2. Atualizar o topo.

Independentemente de a pilha possuir 5, 100 ou 10.000 elementos, a quantidade de operações necessárias permanece constante.

### Por que desempilhar é O(1)?

Porque também não precisamos percorrer a estrutura.

Basta guardar o elemento do topo e atualizar a referência para o próximo.

### Por que visualizar é O(n)?

Porque precisamos visitar todos os elementos para apresentá-los.

Se a pilha possuir 10 elementos, visitaremos 10 elementos.

Se possuir 1.000 elementos, visitaremos 1.000 elementos.

---

## 16. Cuidados e situações especiais

Existem algumas situações que precisam ser consideradas durante a implementação de uma pilha.

### Pilha vazia

Não podemos remover um elemento de uma pilha vazia.

É necessário verificar se existe algum elemento antes de executar a remoção.

### Remover o único elemento

Imagine uma pilha com apenas um container:

```text
       TOPO
        |
   +----------+
   | Bicicleta|
   +----------+
```

Depois de desempilhar, o topo deverá voltar a ser `None`.

Isso acontece naturalmente quando fazemos:

```python
self.topo = self.topo.getProximo()
```

Como o único elemento aponta para `None`, o topo receberá `None`.

### Manter o tamanho atualizado

Toda inserção deve incrementar o tamanho:

```python
self.tamanho += 1
```

Toda remoção deve decrementar o tamanho:

```python
self.tamanho -= 1
```

Caso contrário, a informação armazenada no atributo `tamanho` ficará diferente da quantidade real de elementos.

### Não confundir o topo com o último elemento inserido

O topo é sempre o elemento que será removido na próxima operação de desempilhamento.

Portanto, a cada nova inserção, o topo muda.

---

## 17. Aplicações das pilhas

As pilhas aparecem em diversas situações da computação.

Alguns exemplos:

**Histórico de navegação:** em determinados mecanismos de navegação, podemos utilizar uma pilha para controlar páginas visitadas e permitir o retorno às páginas anteriores.

**Desfazer ações:** editores de texto podem utilizar pilhas para armazenar operações realizadas pelo usuário. Ao solicitar uma ação de desfazer, a última operação pode ser recuperada.

**Chamadas de funções:** a execução de funções utiliza uma estrutura chamada pilha de chamadas, que organiza informações necessárias para controlar a execução dos métodos e funções.

**Avaliação de expressões:** pilhas podem auxiliar no processamento de expressões matemáticas e na organização de operadores e operandos.

**Verificação de parênteses:** podemos utilizar uma pilha para verificar se os parênteses de uma expressão estão corretamente abertos e fechados.

Esses exemplos mostram que pilhas não são apenas um exercício acadêmico. Elas aparecem em mecanismos importantes de funcionamento dos programas.

---

## 18. Exercícios para praticar

### Exercício 1: compreensão da estrutura

Considere que uma pilha inicialmente vazia recebe os seguintes elementos:

```text
A, B, C, D
```

Responda:

1. Qual elemento ficará no topo?
2. Qual elemento será removido primeiro?
3. Qual elemento será removido por último?
4. Qual será o tamanho da pilha depois das quatro inserções?
5. Qual será o tamanho depois de duas remoções?

### Exercício 2: acompanhando as operações

Considere uma pilha inicialmente vazia e execute:

```python
empilhar('A')
empilhar('B')
empilhar('C')
desempilhar()
empilhar('D')
desempilhar()
```

Responda:

1. Qual é a sequência de elementos que permanece na pilha?
2. Qual elemento está no topo?
3. Quantos elementos existem na pilha?
4. Qual elemento será removido na próxima operação?

### Exercício 3: implementação

Acrescente à classe `Pilha` um método chamado `consultar_topo()`.

Esse método deverá retornar o elemento que está no topo sem removê-lo.

Caso a pilha esteja vazia, deverá retornar `None`.

### Exercício 4: interpretação de código

Analise o trecho:

```python
def empilhar(self, container):
    container.setProximo(self.topo)
    self.topo = container
    self.tamanho += 1
```

Responda:

1. O que aconteceria se a primeira e a segunda linhas fossem invertidas?
2. Por que precisamos atualizar `self.topo`?
3. Qual é a função de `setProximo()`?
4. Por que o tamanho é incrementado?

### Exercício 5: aplicação prática

Imagine um sistema de controle de cargas em um terminal portuário.

Implemente um programa que permita:

1. Empilhar um novo container.
2. Desempilhar o container do topo.
3. Visualizar todos os containers.
4. Consultar o container do topo.
5. Consultar o tamanho da pilha.
6. Verificar se a pilha está vazia.

Utilize a classe `Container` apresentada nesta aula.

---

## 19. Checklist: o que você precisa saber sobre pilhas?

Ao concluir o estudo deste conteúdo, você deverá conseguir:

- [ ] Explicar o que é uma pilha.
- [ ] Compreender o conceito LIFO.
- [ ] Identificar o elemento que está no topo.
- [ ] Explicar a diferença entre empilhar e desempilhar.
- [ ] Compreender como os elementos são encadeados.
- [ ] Explicar a função do atributo `proximo`.
- [ ] Explicar a função do atributo `topo`.
- [ ] Implementar a operação de empilhar.
- [ ] Implementar a operação de desempilhar.
- [ ] Identificar o que acontece quando a pilha está vazia.
- [ ] Consultar o elemento do topo sem removê-lo.
- [ ] Percorrer os elementos de uma pilha.
- [ ] Manter o tamanho da estrutura atualizado.
- [ ] Compreender a complexidade das principais operações.
- [ ] Identificar situações em que uma pilha pode ser utilizada.

---

## 20. Considerações finais

Uma pilha é uma estrutura de dados simples em sua organização, mas extremamente importante para a construção de algoritmos e sistemas computacionais.

O principal aprendizado não deve ser apenas memorizar os métodos `empilhar()` e `desempilhar()`.

É necessário compreender como as referências entre os objetos são modificadas durante cada operação.

Lembre-se:

- O novo elemento entra no topo.
- O elemento removido sempre será o que está no topo.
- O topo é atualizado a cada inserção ou remoção.
- O último elemento inserido será o primeiro a sair.

Se você compreendeu essas regras e consegue acompanhar as mudanças nas referências dos objetos, já possui uma boa base para implementar e utilizar pilhas em diferentes situações.
