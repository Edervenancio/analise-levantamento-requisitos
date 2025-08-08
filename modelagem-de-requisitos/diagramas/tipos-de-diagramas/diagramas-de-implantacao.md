# Diagramas de Implantação

Os **diagramas de implantação** (ou *Deployment Diagrams*) representam a visão física de um sistema, mostrando **onde** e **como** os componentes de software são distribuídos e executados em **nós de hardware**.  
Eles descrevem a arquitetura de infraestrutura necessária para o funcionamento do sistema, incluindo **servidores, dispositivos do usuário, artefatos implantados e conexões de rede**.

Essa visão é essencial para:
- Planejar a infraestrutura de implantação.
- Mapear dependências entre hardware e software.
- Entender como os módulos se comunicam em produção.
- Facilitar a integração entre times de desenvolvimento e operações.

---

## **1. Componentes Fundamentais**

A imagem abaixo apresenta os principais símbolos utilizados para modelar a arquitetura física de um sistema, suas conexões e dependências.

<img src="../../../images/componentes-implantacao.png" width="650px">

### **Estrutura e Componentes**
- **Package**  
  Agrupa elementos relacionados (classes, componentes, nós) para facilitar a organização.  
  *Exemplo:* Um pacote chamado `Backend` pode conter todos os componentes do servidor de aplicação.

- **Object**  
  Uma instância específica de uma classe ou elemento de software, já com seus atributos definidos.  
  *Exemplo:* Um objeto `conexaoBD:MySQL` que representa uma conexão aberta com o banco.

- **Node**  
  Um recurso computacional ou dispositivo físico (ex.: servidor, PC, celular) que hospeda componentes ou artefatos.  
  *Exemplo:* Um servidor físico na nuvem hospedando uma API.

- **Component**  
  Um módulo de software com interface bem definida que pode ser implantado em um nó.  
  *Exemplo:* Um módulo `API de Pagamentos` hospedado no servidor de aplicação.

- **Node Instance**  
  Uma instância concreta de um nó.  
  *Exemplo:* `ServidorWeb01:Node` indicando o servidor web real usado em produção.

- **Component Instance**  
  Uma instância específica de um componente.  
  *Exemplo:* `ServicoEmail:Component` indicando a implementação concreta do serviço de e-mail.

- **Interface 2 (lollipop)**  
  Interface **provida** por um componente (o que ele oferece para outros usarem).  
  *Exemplo:* Um módulo `API de Usuários` provê a interface `listarUsuarios()`.

- **Interface (socket)**  
  Interface **requerida** por um componente (o que ele precisa de outro para funcionar).  
  *Exemplo:* Um módulo `Checkout` requer a interface `processarPagamento()`.

---

### **Conectividade e Relacionamentos**
- **Communication Path**  
  Linha sólida simples representando um caminho de comunicação física ou lógica entre dois nós.  
  *Exemplo:* Conexão HTTPS entre o servidor web e o cliente.

- **Inheritance**  
  Linha tracejada com ponta triangular, indicando herança.  
  *Exemplo:* Um nó `Servidor Linux` herdando características de um nó genérico `Servidor`.

- **One-way Dependency**  
  Linha tracejada com seta simples, mostrando dependência em um sentido.  
  *Exemplo:* O módulo `Relatórios` depende do módulo `Banco de Dados`.

- **Two-way Dependency**  
  Linha tracejada com setas nos dois sentidos, mostrando dependência mútua.  
  *Exemplo:* Dois módulos que compartilham dados e dependem um do outro para funcionar.

- **Binary Association**  
  Linha sólida com multiplicidade nas extremidades (ex.: `1`, `*`), representando relacionamento.  
  *Exemplo:* Um servidor web (`1`) se comunica com vários navegadores (`*`).

---

### **Fluxo e Mensagens**
- **Data Flow**  
  Linha sólida com seta simples, usada para mostrar o fluxo de dados.  
  *Exemplo:* Dados do formulário enviados do navegador para o servidor.

- **Simple**  
  Fluxo simples de informação ou controle.  
  *Exemplo:* Pedido HTTP GET de um cliente para um servidor.

- **Balking**  
  Linha com seta e retorno curvado, indicando que a ação só ocorre se o recurso estiver disponível.  
  *Exemplo:* Uma requisição a um serviço externo que só é executada se a API estiver online.

- **Asynchronous Message**  
  Linha sólida com ponta aberta, representando mensagem assíncrona (o emissor não espera resposta imediata).  
  *Exemplo:* Uma chamada de evento para uma fila de mensagens.

---

### **Outras Notações**
- **Class Relationship**  
  Linha sólida com ponta fechada dupla, representando relacionamento entre classes no contexto do diagrama de implantação.

- **Note**  
  Anotação vinculada a qualquer elemento para fornecer informações adicionais.  
  *Exemplo:* Observação sobre configuração especial de rede.

- **Constraint**  
  Bloco retangular com texto, representando restrições ou condições.  
  *Exemplo:* “Este servidor só pode ser acessado via VPN”.

---

## **2. Analisando o Exemplo**

<img src="../../../images/diagrama-implantacao.jpeg" width="450px">

Este diagrama representa a **arquitetura de implantação** de uma aplicação web, distribuída entre o servidor de aplicação, o servidor de banco de dados e o dispositivo do usuário.

---

### **Nós de Dispositivo**
- **Web Server** (`<<device>> Web Server`)  
  Servidor responsável por hospedar a aplicação web.  
  Contém o artefato `Website`, que representa o código da aplicação.

- **DB Server** (`<<device>> DB Server`)  
  Servidor onde está implantado o banco de dados da aplicação.  
  Contém o artefato `MySQL DB`, que representa a instância física do banco MySQL.

- **UserClient** (`<<device>> UserClient`)  
  Dispositivo do usuário (computador, notebook ou smartphone).  
  Contém o nó aninhado `Browser` (`<<device>> Browser`), representando o software de navegação usado para acessar o sistema.

---

### **Artefatos Implantados**
- **Website** (`<<artifact>> Website`) → Implantado no **Web Server**.  
- **MySQL DB** (`<<artifact>> MySQL DB`) → Implantado no **DB Server**.  
- **HTML 5** (`<<artifact>> HTML 5`) → Executado no navegador do usuário para renderizar a interface.

---

### **Comunicação entre Nós**
- **Web Server ↔ UserClient**  
  Conexão via `https:80`, indicando protocolo HTTPS utilizando a porta 80.  
  É a rota pela qual o navegador requisita páginas e recebe respostas do servidor.

- **Web Server ↔ DB Server**  
  Conexão implícita utilizada para que a aplicação acesse e atualize informações no banco MySQL.

---

## **3. Como montar um diagrama de implantação**
1. **Liste todos os dispositivos** (servidores, clientes, dispositivos móveis) que fazem parte da arquitetura.  
2. **Defina os artefatos** de software implantados em cada nó.  
3. **Represente as conexões** entre os nós, indicando protocolos e portas se necessário.  
4. **Organize visualmente** os nós de forma clara, utilizando hierarquias quando houver dependência direta (como navegador dentro do cliente).

---

## **Resumo**
O diagrama de implantação fornece uma visão clara da **distribuição física do sistema**, permitindo identificar:
- Onde cada parte do software está hospedada.
- Como ocorre a comunicação entre dispositivos e servidores.
- Quais componentes dependem de quais nós físicos.
- Como a arquitetura física suporta a operação e a manutenção do sistema.
