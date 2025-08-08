# Diagrama de Casos de Uso

O Diagrama de Casos de Uso é uma das ferramentas mais importantes da UML (Unified Modeling Language) para a modelagem de requisitos de software. Seu objetivo é ilustrar a funcionalidade de um sistema sob a perspectiva dos usuários, mostrando o que o sistema deve fazer sem detalhar como ele faz.

Um diagrama de caso de uso é composto por três elementos principais:

* **Atores:** Representam as entidades externas que interagem com o sistema, como usuários, outros sistemas ou dispositivos.
* **Casos de Uso:** Representam as funcionalidades ou serviços que o sistema oferece para os atores.
* **Relacionamentos:** Conexões entre os atores e os casos de uso, e também entre os próprios casos de uso.

---

### Exemplo Prático: Sistema de Gerenciamento

A imagem abaixo ilustra um diagrama de caso de uso para um sistema de gerenciamento.

<img src="../../../images/casos-de-uso.png" width="500px">

#### Análise do Diagrama:

**Atores:**
* **Usuário:** Ator principal que interage com a maioria das funcionalidades.
* **Moderador:** Tipo especial de Usuário. Ele herda as funcionalidades de um Usuário, mas tem permissões adicionais.
* **Administrador:** Tipo especial de Usuário. Ele tem permissões mais amplas, incluindo as do Moderador e Usuário.

**Casos de Uso:**
* **Funcionalidades Básicas:** Registrar-se e Efetuar login.
* **Funcionalidades de Usuário:** Manter Pet e Adotar Pet.
* **Funcionalidades de Moderador:** Manter localidades.
* **Funcionalidades de Administrador:** Gerenciar usuários.

**Relacionamentos:**
* **Herança (Generalização):** O Moderador e o Administrador herdam as funcionalidades do Usuário.
* **`<<extend>>`:** O caso de uso `Manter Pet` estende o caso de uso `CRUD`. Isso significa que, em certas condições, a funcionalidade de Manter Pet pode incluir as ações de criar, ler, atualizar e deletar.
* **`<<include>>`:** O caso de uso `Gerenciar usuários` inclui o caso de uso `Buscar`. Isso indica que, para gerenciar usuários, a funcionalidade de busca é uma parte obrigatória do processo.