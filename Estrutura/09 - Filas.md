# Filas (Queues)

## 1. Introdução

Imagine um posto de saúde que recebe pacientes ao longo do dia.

Cada pessoa que chega precisa aguardar sua vez de atendimento. Não seria justo que alguém que acabou de chegar fosse atendido antes de quem já estava esperando.

Para organizar esse atendimento, podemos utilizar uma estrutura de dados chamada **FILA**.

Esse é um exemplo de como situações do cotidiano podem ser representadas por estruturas de dados.

Em programação, uma fila permite armazenar elementos e controlar a ordem em que eles serão processados.

Neste material, utilizaremos como exemplo um sistema de atendimento de um posto de saúde, no qual cada paciente possui:

- Nome;
- CPF;
- Referência para o próximo paciente.

---

# 2. O que é uma Fila?

Uma fila é uma estrutura de dados linear que segue uma regra fundamental:

**FIFO (First In, First Out)**

Traduzindo:

**O primeiro que entra é o primeiro que sai.**

Imagine que três pacientes chegaram ao posto de saúde:

```text
PRIMEIRO           ÚLTIMO
   ↓                 ↓
[ANA] → [CARLOS] → [MARIA]
```

A ordem de chegada foi:

1. Ana;
2. Carlos;
3. Maria.

Consequentemente, a ordem de atendimento deverá ser:

1. Ana;
2. Carlos;
3. Maria.

Quando um novo paciente chega, ele entra no final da fila.

Quando um paciente é atendido, ele sai do início da fila.

Essa é a principal característica de uma fila.

## 2.1. Como funciona o FIFO?

Considere a seguinte situação:

```text
Fila inicial:

[ANA] → [CARLOS] → [MARIA]
```

João acabou de chegar.

Ele deverá entrar no final:

```text
[ANA] → [CARLOS] → [MARIA] → [JOÃO]
```

Agora Ana será atendida.

Ela deverá sair do início:

```text
[CARLOS] → [MARIA] → [JOÃO]
```

Observe que a ordem de chegada foi preservada.

**Uma fila não escolhe quem deve sair. Ela respeita a ordem em que os elementos entraram.**

---

# 3. Principais características de uma fila

Uma fila tradicional possui duas extremidades importantes:

- **Início (frente):** onde os elementos são removidos.
- **Final (traseira):** onde os elementos são inseridos.

Representação:

```text
                 ENTRADA
                    ↓
[ANA] → [CARLOS] → [MARIA]
  ↑                     ↑
INÍCIO                 FINAL
  ↓                     ↓
SAÍDA                 ENTRADA
```

As operações fundamentais são:

| Operação | Finalidade |
|---|---|
| Enfileirar | Inserir um elemento no final |
| Desenfileirar | Remover o elemento do início |
| Consultar | Verificar o próximo elemento |
| Visualizar | Percorrer e apresentar os elementos |
| Verificar tamanho | Descobrir quantos elementos existem |

É importante compreender que essas operações representam o comportamento tradicional da estrutura.

---

# 4. Como representar uma fila na programação?

Existem diferentes maneiras de implementar uma fila.

Neste curso, utilizaremos uma implementação baseada em **listas simplesmente encadeadas**.

Isso significa que cada elemento da fila será representado por um objeto que possui:

1. Os dados que queremos armazenar;
2. Uma referência para o próximo elemento.

No nosso exemplo, cada paciente será representado por um objeto da classe `Pessoa`.

A estrutura será semelhante a:

```text
[Pessoa] → [Pessoa] → [Pessoa] → None
```

Cada paciente conhece o próximo paciente da fila.

O último elemento não possui um próximo elemento. Por isso, sua referência será `None`.

---

# 5. A classe Pessoa

Vamos começar analisando o arquivo `pessoa.py` utilizado na aula.

```python
class Pessoa:

    def __init__(self, nome, cpf):
        self.nome = nome
        self.cpf = cpf
        self.proximo = None

    def __str__(self):
        return f'{self.nome}: {self.cpf}'

    def getNome(self):
        return self.nome

    def setProximo(self, proximo):
        self.proximo = proximo

    def getProximo(self):
        return self.proximo
```

A classe representa cada paciente que será armazenado na fila.

## 5.1. Os atributos

Cada objeto `Pessoa` possui três atributos:

| Atributo | Finalidade |
|---|---|
| `nome` | Armazena o nome do paciente |
| `cpf` | Armazena o CPF do paciente |
| `proximo` | Guarda a referência para o próximo paciente |

Observe especialmente:

```python
self.proximo = None
```

Quando uma pessoa é criada, ela ainda não está conectada a nenhum outro elemento.

Por isso, inicialmente, seu atributo `proximo` recebe `None`.

Imagine a criação de um paciente:

```python
p1 = Pessoa("Ana", "111")
```

Visualmente:

```text
+------------------+
| Pessoa           |
|------------------|
| nome: Ana        |
| cpf: 111         |
| proximo: None    |
+------------------+
```

Posteriormente, podemos conectar essa pessoa a outra.

## 5.2. O método setProximo()

```python
def setProximo(self, proximo):
    self.proximo = proximo
```

Esse método permite estabelecer a conexão entre dois objetos.

Por exemplo:

```python
p1.setProximo(p2)
```

Agora, `p1` possui uma referência para `p2`.

```text
[p1] → [p2]
```

## 5.3. O método getProximo()

```python
def getProximo(self):
    return self.proximo
```

Esse método permite descobrir qual é o próximo elemento.

Por exemplo:

```python
aux = p1.getProximo()
```

A variável `aux` receberá a referência para o objeto que vem depois de `p1`.

## 5.4. O método getNome()

```python
def getNome(self):
    return self.nome
```

Permite consultar o nome armazenado no objeto.

## 5.5. O método __str__()

```python
def __str__(self):
    return f'{self.nome}: {self.cpf}'
```

Permite definir como o objeto será apresentado quando utilizarmos `print()`.

Por exemplo:

```python
p1 = Pessoa("Ana", "111")
print(p1)
```

Resultado:

```text
Ana: 111
```

---

# 6. Os controles da fila: pri, ult e tam

No arquivo `principal.py`, encontramos três variáveis fundamentais:

```python
pri = None
ult = None
tam = 0
```

Elas são responsáveis por controlar a estrutura.

## 6.1. pri

Representa o primeiro elemento da fila.

Também podemos chamá-lo de início ou frente.

É por meio dessa referência que começamos a percorrer a fila.

## 6.2. ult

Representa o último elemento da fila.

É por meio dessa referência que conseguimos inserir um novo elemento diretamente no final.

## 6.3. tam

Armazena a quantidade de elementos existentes na fila.

Inicialmente:

```python
pri = None
ult = None
tam = 0
```

Isso significa que a fila está vazia.

Visualmente:

```text
pri = None
ult = None
tam = 0

FILA VAZIA
```

Quando inserimos elementos, essas variáveis precisam ser atualizadas corretamente.

---

# 7. A primeira inserção na fila

Imagine que Ana acabou de chegar ao posto de saúde.

Vamos executar:

```python
enfileirar("Ana", "111")
```

O programa cria um novo objeto:

```python
nova = Pessoa(nome, cpf)
```

Nesse momento:

```text
nova
  ↓
+----------------+
| Ana            |
| CPF: 111       |
| proximo: None  |
+----------------+
```

Mas existe uma particularidade.

A fila está vazia!

Portanto, precisamos fazer com que `pri` e `ult` apontem para o mesmo objeto.

```python
if pri == None:
    pri = nova
    ult = nova
```

Visualmente:

```text
pri
 ↓
[Ana]
 ↑
ult
```

Agora:

```text
tam = 1
```

Observe que o primeiro elemento é simultaneamente o primeiro e o último da fila.

Isso acontece porque existe apenas um paciente.

---

# 8. Inserindo um segundo elemento

Agora Carlos chegou.

Executamos:

```python
enfileirar("Carlos", "222")
```

Como a fila não está vazia, o programa executará:

```python
else:
    ult.setProximo(nova)
    ult = nova
```

Vamos compreender cada linha.

### Primeira linha

```python
ult.setProximo(nova)
```

O último elemento atual passa a apontar para o novo objeto.

Antes:

```text
[Ana] → None
```

Depois:

```text
[Ana] → [Carlos] → None
```

### Segunda linha

```python
ult = nova
```

Agora a referência `ult` precisa apontar para Carlos, pois ele é o novo último elemento.

Visualmente:

```text
pri                         ult
 ↓                           ↓
[Ana] → [Carlos] → None
```

O tamanho também é atualizado:

```python
tam += 1
```

Agora:

```text
tam = 2
```

---

# 9. Inserindo vários elementos

Vamos inserir Maria e João.

```python
enfileirar("Maria", "333")
enfileirar("João", "444")
```

A fila ficará assim:

```text
pri                                      ult
 ↓                                        ↓
[Ana] → [Carlos] → [Maria] → [João] → None
```

E teremos:

```text
tam = 4
```

Observe que cada novo elemento é conectado ao final da estrutura.

**Não precisamos percorrer toda a fila para encontrar o último elemento**, pois já temos a referência `ult`.

Essa é uma das grandes vantagens de manter uma referência para o final da fila.

---

# 10. A função enfileirar()

Vamos analisar a implementação completa utilizada na aula:

```python
def enfileirar(nome, cpf):
    global pri, ult, tam

    nova = Pessoa(nome, cpf)

    if pri == None:
        pri = nova
        ult = nova

    else:
        ult.setProximo(nova)
        ult = nova

    tam += 1

    return f'{nome} adicionado à fila!'
```

Observe os principais passos:

1. Recebe o nome e o CPF;
2. Cria um novo objeto `Pessoa`;
3. Verifica se a fila está vazia;
4. Se estiver vazia, atualiza `pri` e `ult`;
5. Caso contrário, conecta o novo objeto ao último;
6. Atualiza `ult`;
7. Incrementa o tamanho.

## Por que utilizamos global?

```python
global pri, ult, tam
```

Essas variáveis foram declaradas fora da função.

Como a função precisa modificar seus valores, utilizamos `global`.

Sem essa declaração, as atribuições feitas dentro da função poderiam criar variáveis locais, em vez de modificar as variáveis globais.

---

# 11. Desenfileirar: removendo o primeiro elemento

Agora chegamos à operação mais importante de uma fila.

Imagine que temos:

```text
pri                                      ult
 ↓                                        ↓
[Ana] → [Carlos] → [Maria] → [João] → None
```

Ana será atendida.

Como a fila segue FIFO, devemos remover o primeiro elemento.

A pergunta é:

**Como removemos Ana sem perder o restante da fila?**

Precisamos fazer com que `pri` passe a apontar para Carlos.

A instrução responsável por isso é:

```python
pri = pri.getProximo()
```

Antes:

```text
pri
 ↓
[Ana] → [Carlos] → [Maria] → [João]
```

Depois:

```text
         pri
          ↓
[Ana]   [Carlos] → [Maria] → [João]
```

A referência inicial agora aponta para Carlos.

Ana deixa de fazer parte da fila.

Observe que não precisamos deslocar os outros elementos.

Apenas modificamos a referência que indica o início.

---

# 12. A função desenfileirar()

Código utilizado na aula:

```python
def desenfileirar():
    global pri, tam

    if pri == None:
        return 'Fila vazia!'

    print(f'Atendendo {pri.nome}')

    pri = pri.getProximo()

    tam -= 1
```

Vamos compreender a lógica.

### Primeiro passo: verificar se a fila está vazia

```python
if pri == None:
    return 'Fila vazia!'
```

Não podemos remover um elemento de uma fila vazia.

### Segundo passo: apresentar quem será atendido

```python
print(f'Atendendo {pri.nome}')
```

O elemento que será removido está no início.

### Terceiro passo: atualizar o início

```python
pri = pri.getProximo()
```

O início passa a ser o segundo elemento da fila.

### Quarto passo: atualizar o tamanho

```python
tam -= 1
```

Como removemos uma pessoa, a quantidade de elementos diminui em uma unidade.

---

# 13. Uma situação especial: removendo o último elemento

Existe um detalhe muito importante!

Imagine que a fila possui apenas uma pessoa:

```text
pri
 ↓
[Ana]
 ↑
ult
```

Se Ana for atendida, teremos:

```python
pri = pri.getProximo()
```

Como Ana não possui próximo elemento:

```text
pri = None
```

Entretanto, precisamos também atualizar `ult`.

Caso contrário, `ult` continuará apontando para o objeto que acabou de sair da fila.

O tratamento correto é:

```python
pri = pri.getProximo()

if pri == None:
    ult = None

tam -= 1
```

Assim, depois da remoção:

```text
pri = None
ult = None
tam = 0
```

**Atenção:** esse tratamento é necessário para que uma nova inserção funcione corretamente depois que todos os elementos forem removidos.

---

# 14. Visualizando a fila

Outra operação importante é percorrer todos os elementos e apresentar suas informações.

No código da aula:

```python
def visualizar_fila():

    if pri == None:
        return 'Fila Vazia!'

    pos = 0
    aux = pri

    print('Posição -> Paciente')

    while aux:
        pos += 1
        print(f'{pos} -> {aux}')
        aux = aux.getProximo()
```

Observe que utilizamos uma variável chamada `aux`.

Mas por que não utilizamos diretamente `pri`?

Porque precisamos percorrer a fila sem perder a referência do primeiro elemento.

Imagine:

```text
pri
 ↓
[Ana] → [Carlos] → [Maria] → None
```

Se modificássemos `pri` durante o percurso, poderíamos perder o controle do início da estrutura.

Por isso, fazemos:

```python
aux = pri
```

Agora `aux` começa apontando para Ana.

## 14.1. Como funciona o while?

```python
while aux:
```

Enquanto `aux` possuir uma referência válida, o programa continuará executando.

Dentro do laço:

```python
aux = aux.getProximo()
```

Essa instrução faz com que `aux` avance para o próximo paciente.

Visualmente:

```text
Primeira execução:

aux
 ↓
[Ana] → [Carlos] → [Maria] → None


Segunda execução:

         aux
          ↓
[Ana] → [Carlos] → [Maria] → None


Terceira execução:

                  aux
                   ↓
[Ana] → [Carlos] → [Maria] → None


Quarta execução:

aux = None
```

Quando `aux` recebe `None`, a condição do `while` torna-se falsa e o percurso termina.

**Esse processo é chamado de percorrer uma lista encadeada.**

---

# 15. A variável auxiliar aux

A variável `aux` é muito importante para trabalhar com listas encadeadas.

Ela funciona como uma referência temporária que permite percorrer os elementos sem modificar os controles principais da estrutura.

Podemos utilizar `aux` em várias operações:

- Visualizar a fila;
- Buscar um paciente;
- Encontrar determinado elemento;
- Inserir em uma posição específica;
- Remover um elemento de determinada posição.

Uma regra importante:

**Quando precisamos percorrer uma lista encadeada, normalmente utilizamos uma variável auxiliar para caminhar pelos elementos.**

---

# 16. Consultando o tamanho da fila

No código da aula temos:

```python
tam = 0

def tamanho():
    return tam
```

A variável `tam` controla quantos elementos estão armazenados.

Sempre que inserimos:

```python
tam += 1
```

Sempre que removemos:

```python
tam -= 1
```

Assim, podemos consultar a quantidade de elementos sem precisar percorrer toda a fila.

Por exemplo:

```python
print(tamanho())
```

Se existem cinco pacientes, o resultado será:

```text
5
```

É importante lembrar que a variável `tam` precisa ser atualizada corretamente em todas as operações que alteram a quantidade de elementos.

---

# 17. Buscando um paciente na fila

No sistema do posto de saúde, também podemos precisar descobrir se determinado paciente está aguardando atendimento.

Para isso, utilizamos uma busca sequencial.

Código da aula:

```python
def buscar_paciente():

    if pri == None:
        print('A fila não possui elementos.')
        return

    vl = input('Buscar por: ')

    aux = pri
    pos = 0

    while aux:
        pos += 1

        if aux.getNome() == vl:
            print(f'Posição: {pos}')
            return

        aux = aux.getProximo()

    print('Paciente não encontrado!')
```

Vamos entender.

### Primeiro passo

```python
aux = pri
```

Começamos a busca pelo primeiro paciente.

### Segundo passo

```python
while aux:
```

Percorremos os elementos enquanto houver um objeto válido.

### Terceiro passo

```python
if aux.getNome() == vl:
```

Comparamos o nome do paciente atual com o nome procurado.

### Quarto passo

```python
aux = aux.getProximo()
```

Se não encontramos o paciente, avançamos para o próximo.

Se encontrarmos:

```python
return
```

A função termina imediatamente.

Se chegarmos ao final sem encontrar ninguém, apresentamos:

```text
Paciente não encontrado!
```

Essa busca é importante porque demonstra que podemos pesquisar elementos em uma estrutura encadeada sem acessar diretamente seus índices.

---

# 18. Inserindo um elemento no meio da fila

Na aula também implementamos uma funcionalidade adicional:

**Inserir um paciente antes de outro paciente que já está na fila.**

Imagine:

```text
[Ana] → [Carlos] → [Maria] → [João]
```

Queremos inserir Pedro antes de Maria.

O resultado deverá ser:

```text
[Ana] → [Carlos] → [Pedro] → [Maria] → [João]
```

Para isso, precisamos modificar as referências dos objetos.

## 18.1. Localizando a posição

Começamos percorrendo a fila:

```python
aux = pri
```

Procuramos o elemento que está imediatamente antes daquele que receberá a inserção.

No exemplo, queremos inserir antes de Maria.

Portanto, precisamos encontrar Carlos.

## 18.2. Criando o novo elemento

```python
nova = Pessoa(nome, cpf)
```

Criamos o objeto Pedro.

## 18.3. Realizando o encadeamento

As duas instruções mais importantes são:

```python
nova.setProximo(aux.getProximo())
aux.setProximo(nova)
```

Vamos compreender a ordem.

Primeiro:

```python
nova.setProximo(aux.getProximo())
```

Pedro passa a apontar para Maria.

Depois:

```python
aux.setProximo(nova)
```

Carlos passa a apontar para Pedro.

Resultado:

```text
Antes:

[Carlos] → [Maria]


Depois:

[Carlos] → [Pedro] → [Maria]
```

Observe que a ordem das instruções é importante.

Se modificássemos primeiro a referência de Carlos, poderíamos perder a referência para Maria antes de conectá-la a Pedro.

## 18.4. Uma restrição do código da aula

A implementação apresentada não permite inserir antes do primeiro elemento.

Ela também não trata uma fila vazia.

Essas são restrições da implementação apresentada, não características obrigatórias de todas as filas.

Além disso, uma inserção no meio modifica a ordem normal de chegada. Por isso, essa funcionalidade deve ser entendida como uma operação adicional do sistema, e não como uma operação tradicional de fila.

---

# 19. Removendo um elemento do meio da fila

Outra funcionalidade adicional da aula é remover um paciente específico que não esteja no início ou no final.

Imagine:

```text
[Ana] → [Carlos] → [Maria] → [João]
```

Queremos remover Maria.

O resultado será:

```text
[Ana] → [Carlos] → [João]
```

Como fazer isso?

Precisamos encontrar o elemento anterior àquele que será removido.

No exemplo, precisamos encontrar Carlos.

## 19.1. Encontrando o elemento anterior

Utilizamos:

```python
aux = pri
```

Depois percorremos a fila até encontrar um elemento cujo próximo seja o paciente procurado.

## 19.2. Modificando as referências

As instruções fundamentais são:

```python
proximo = aux.getProximo()

aux.setProximo(proximo.getProximo())
```

Vamos analisar.

Primeiro:

```python
proximo = aux.getProximo()
```

Guardamos a referência para Maria.

Depois:

```python
aux.setProximo(proximo.getProximo())
```

Carlos passa a apontar diretamente para João.

Visualmente:

```text
ANTES:

[Ana] → [Carlos] → [Maria] → [João]


DEPOIS:

[Ana] → [Carlos] ─────────→ [João]
```

Maria deixa de fazer parte do encadeamento.

Podemos ainda desconectá-la:

```python
proximo.setProximo(None)
```

E atualizar o tamanho:

```python
tam -= 1
```

## 19.3. Uma restrição da implementação

Na versão utilizada na aula, não permitimos remover o último elemento por meio dessa operação.

Também é necessário verificar se a fila está vazia antes de tentar acessar `ult`.

Essas decisões pertencem às regras específicas implementadas no exercício.

Na fila tradicional, a remoção normal acontece pelo início.

---

# 20. Diferença entre fila e lista encadeada

É importante não confundir os dois conceitos.

**Lista encadeada** é uma forma de organizar elementos em que cada objeto possui uma referência para o próximo.

**Fila** é uma estrutura de dados que determina uma regra de utilização dos elementos: FIFO.

No nosso exemplo, implementamos uma fila utilizando uma lista simplesmente encadeada.

Podemos representar:

```text
LISTA ENCADEADA
       +
REGRAS FIFO
       =
FILA ENCADEADA
```

A lista encadeada fornece a organização e as conexões.

A fila determina como os elementos devem entrar e sair.

---

# 21. O que acontece quando a fila está vazia?

Uma fila vazia possui:

```python
pri = None
ult = None
tam = 0
```

Não existe nenhum objeto armazenado.

Por isso, algumas operações precisam verificar essa condição antes de executar.

Exemplo:

```python
if pri == None:
    print("Fila vazia!")
```

Essa verificação evita tentar acessar atributos de um objeto que não existe.

Imagine executar:

```python
pri.getNome()
```

quando:

```python
pri = None
```

O
