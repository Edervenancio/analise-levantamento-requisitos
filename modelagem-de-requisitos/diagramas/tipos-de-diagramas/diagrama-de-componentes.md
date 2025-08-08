# Diagramas de Componentes

Os diagramas de componentes fornecem uma visão arquitetural de alto nível de um sistema, mostrando sua estrutura em termos de **componentes de software** (módulos, serviços, bibliotecas, etc.) e as **dependências entre eles**.  
Eles são fundamentais na fase de design e para requisitos não funcionais, pois ajudam a visualizar como o sistema será construído a partir de partes reutilizáveis e como essas partes interagem para fornecer a funcionalidade completa.

💡 O foco **não** é na lógica interna de cada componente, mas nas **interfaces** que eles oferecem ou consomem e na forma como se conectam.

---

### **Componentes Fundamentais**

* **Componente (`<component>`)**  
  Representa um **bloco lógico e coeso** do sistema (ex.: módulo, microsserviço, biblioteca).  
  É simbolizado por um retângulo com um pequeno ícone de “componentes” no canto.  
  *Exemplo*: Um módulo `Pagamentos` pode agrupar serviços e classes relacionadas ao processamento de transações.

* **Pacote (`package`)**  
  Agrupa múltiplos elementos (classes, componentes, interfaces) em um conjunto lógico.  
  *Exemplo*: O pacote `Financeiro` pode conter os componentes `Pagamentos` e `Faturamento`.

* **Artefato (`<<artifact>>`)**  
  Representa um **arquivo físico** ou recurso gerado ou usado pelo sistema (código-fonte, `.exe`, scripts, documentos).  
  *Exemplo*: O artefato `manual.jar` pode ser o arquivo executável de um módulo Java.

* **Interface Provida ( -( )**  
  Representa **funções ou serviços que o componente oferece** para uso externo.  
  Simbolizada por um “socket” (semicírculo aberto).  
  *Exemplo*: O componente `API de Usuários` provê a interface `autenticar()`.

* **Interface Requerida (—⚬)**  
  Representa **funções ou serviços que o componente precisa consumir** de outro componente.  
  Simbolizada por uma “bolinha” (lollipop).  
  *Exemplo*: O componente `Checkout` requer a interface `processarPagamento()`.

* **Porta (`□`)**  
  Ponto de interação específico de um componente com o ambiente.  
  *Exemplo*: Uma porta de entrada HTTP de um microserviço.

* **Relacionamento (—)**  
  Linha sólida que conecta componentes, indicando comunicação ou vínculo estrutural.

* **Dependência (---→)**  
  Linha tracejada com seta, indicando que **um componente depende de outro** para funcionar.  
  *Exemplo*: O módulo `Relatórios` depende do módulo `Banco de Dados` para buscar informações.

---

<img src="../../../images/elementos-diagrama-componente.png" width="500px">

---

### **Exemplo Explicado**
<img src="../../../images/diagrama-de-componentes.png" width="480px">

### Interpretando o Diagrama de Componentes – Sistema de Compras Online

Este diagrama mostra como diferentes módulos (componentes) de um sistema de compras online interagem entre si usando **interfaces providas** e **interfaces requeridas**.

---

#### **1. Componentes (as “caixinhas”)**
- **Order** → Gerencia pedidos.
- **Product** → Armazena e fornece informações de produtos.
- **Customer** → Armazena dados dos clientes.
- **Account** → Gerencia contas e pagamentos.

---

#### **2. Interfaces (sockets e bolinhas)**
- **Socket (semicírculo aberto)** = **interface provida** → o que o componente oferece.
- **Bolinha (lollipop)** = **interface requerida** → o que o componente precisa receber.

💡 **Pense assim:**  
> Se o módulo **oferece** algo, use um **socket**.  
> Se ele **precisa** de algo, use uma **bolinha**.

---

#### **3. Conexões e Dependências**
- **item code**:  
  - `Order` **requer** (bolinha) o código de item de `Product`.  
  - `Product` **provê** (socket) essa informação.

- **Customer Details**:  
  - `Order` **requer** (bolinha) dados do cliente de `Customer`.  
  - `Customer` **provê** (socket) esses dados.

- **Account details**:  
  - `Order` **requer** (bolinha) informações de conta de `Account`.  
  - `Account` **provê** (socket) essas informações.

- **Payment**:  
  - `Order` **provê** (socket) a interface de pagamento.  
  - `Account` **requer** (bolinha) essa interface para processar o pagamento.

---

#### **4. Leitura do Fluxo**
- Conexão **bolinha → socket** indica: “quem precisa” → “quem oferece”.
- **Linhas sólidas** = dependência direta.  
- **Linhas tracejadas** = dependência condicional ou eventual (ex.: pagamento só acontece após confirmação do pedido).

---

**Resumo visual:**  
- Os **sockets** mostram o que cada componente disponibiliza para outros.  
- As **bolinhas** mostram o que cada componente precisa consumir.  
- O diagrama permite ver rapidamente como os módulos se encaixam e quais dependências existem no sistema.

---

### **Benefícios**
- Ajuda arquitetos e gerentes a entender as **dependências** antes do desenvolvimento.
- Facilita planejamento de **testes de integração** e controle de versões.
- Suporta **identificação de gargalos** e análise de impacto em mudanças.
