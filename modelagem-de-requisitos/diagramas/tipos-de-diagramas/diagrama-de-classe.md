# Diagramas de Classes

Os diagramas de classes são, por essência, o blueprint da estrutura estática de um sistema. Eles são a espinha dorsal da UML e uma ferramenta indispensável na modelagem de requisitos, pois traduzem os conceitos de negócio em uma estrutura de software. Ao representar as entidades (classes), seus atributos (as propriedades que as definem) e seus comportamentos (métodos), e, crucialmente, os relacionamentos que as conectam, o diagrama de classes oferece uma visão clara e detalhada de como o sistema é construído em um nível de abstração alto.

---

### Componentes Fundamentais

* **Classes:** Representadas por retângulos divididos em três seções:
    - **Nome da classe** (parte superior)
    - **Atributos** – propriedades que descrevem a classe (ex.: `nome`, `dataNascimento`)
    - **Métodos** – comportamentos ou funções (ex.: `calcularIdade()`)

    💡 *Exemplo*: A classe `Pessoa` pode ter atributos como `nome` e `dataNascimento`, e métodos como `calcularIdade()`.

* **Relacionamentos:** Linhas e setas que conectam as classes e indicam como elas interagem. Os principais tipos são:

    * **Associação (→)**  
      Relação genérica de colaboração entre classes.  
      *Exemplo*: `Professor` → `Escola` (um professor trabalha em uma escola).  
      Pode ter multiplicidade, como `1..*` (um professor pode trabalhar em várias escolas).

    * **Herança / Generalização (↦ com triângulo branco)**  
      Uma classe filha herda atributos e métodos de uma classe pai, representando uma relação "é um".  
      *Exemplo*: `Funcionario` herda de `Pessoa` – um funcionário *é um tipo de* pessoa.

    * **Realização / Implementação (---↦ com triângulo branco)**  
      Mostra que uma classe concreta implementa uma interface.  
      *Exemplo*: `Carro` implementa `VeiculoMotorizado`.

    * **Dependência (---→)**  
      Uma classe precisa temporariamente de outra para executar uma função.  
      *Exemplo*: O método `processarPagamento()` de `Pedido` depende da classe `ServicoPagamento`.

    * **Agregação (◊—)**  
      Relação “todo–parte” onde as partes **podem existir independentemente** do todo.  
      *Exemplo*: Uma `Empresa` agrega `Funcionarios` – se a empresa fechar, os funcionários continuam existindo.

    * **Composição (◆—)**  
      Relação “todo–parte” onde as partes **não podem existir sem o todo**.  
      *Exemplo*: Um `Pedido` é composto por `Itens` – se o pedido for excluído, seus itens também deixam de existir.

* **Multiplicidade:** Indica, nas extremidades dos relacionamentos, quantos objetos de uma classe se relacionam com quantos objetos de outra:
    - `1` → exatamente um  
    - `*` → muitos  
    - `1..*` → um ou mais  
    - `0..1` → opcional

    💡 *Exemplo*: Em `Cliente` 1—* `Pedido`, um cliente pode ter vários pedidos, mas cada pedido pertence a apenas um cliente.

---

<img src="../../../images/elementos-diagrama-classe.png" width="500px">



---

<img src="../../../images/diagrama-classe.png" width="500px">


O diagrama acima modela um sistema com classes como `pessoa`, `funcionario`, `empresa` e `salario`. Analisando os elementos, podemos inferir a seguinte estrutura e lógica de negócio:
* **Herança (Generalização):** A classe `funcionario` herda da classe `pessoa`. Isso é indicado pela seta triangular que aponta para a classe pai. Isso significa que um `funcionario` "é um tipo de" `pessoa`, herdando todos os seus atributos (`nome`, `data_de_nascimento`) e métodos. Essa herança é fundamental para a reutilização de código e a organização hierárquica das entidades.
* **Associação:** O relacionamento "Trabalha em" entre `funcionario` e `empresa` demonstra que um funcionário está associado a uma empresa. A multiplicidade aqui seria, por exemplo, de `1..*` (um ou mais) para `funcionario` e `1` (exatamente um) para `empresa`, indicando que uma empresa tem um ou mais funcionários, mas um funcionário trabalha em apenas uma empresa.
* **Agregação/Composição:** A relação entre `funcionario` e `salario` (indicada pelo losango) pode ser interpretada como uma agregação, onde um `salario` está associado a um `funcionario`, mas pode existir de forma independente. O relacionamento `empresa` e `predio` é um exemplo semelhante de agregação, onde uma empresa "possui" um prédio.
* **Atributos e Métodos:** Os atributos (`nome`, `data_de_nascimento`, `identificador_na_empresa`) definem as propriedades das classes. Já os métodos (`CalcularIdade`, `CalcularImposto`) representam as operações que as classes podem realizar.