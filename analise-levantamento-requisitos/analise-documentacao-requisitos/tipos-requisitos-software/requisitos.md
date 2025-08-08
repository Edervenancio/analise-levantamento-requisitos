# Tipos de Requisitos de Software

Este repositório contém estudos e exemplos práticos sobre os diferentes tipos de requisitos de software, fundamentais para a análise e o levantamento de informações em projetos de desenvolvimento.

A correta identificação e especificação dos requisitos é a base para o sucesso de um sistema, garantindo que ele atenda às necessidades do negócio e dos usuários.

---

### 1. Requisitos Funcionais

**O que são:** Descrevem o "o quê" o sistema deve fazer. São as funcionalidades, serviços e comportamentos específicos que o software precisa ter para atender às necessidades do usuário. Eles definem as ações que o sistema deve realizar em resposta a uma entrada ou em uma situação específica.

**Características:**
* São verificáveis e mensuráveis.
* Estão diretamente ligados às regras de negócio.
* Geralmente são expressos com verbos de ação (ex: "O sistema deve permitir...", "O usuário deve ser capaz de...").

**Exemplos:**
* O sistema deve permitir que o usuário faça login com e-mail e senha.
* O sistema deve calcular o total da compra e aplicar o desconto.
* O sistema deve gerar um relatório de vendas mensais.

---

### 2. Requisitos Não Funcionais

**O que são:** Descrevem o "como" o sistema deve funcionar, ou seja, as qualidades e restrições do sistema. Eles não se referem a uma funcionalidade específica, mas a atributos de qualidade, desempenho, segurança e usabilidade. São cruciais para a experiência do usuário e para o sucesso técnico do projeto.

**Características:**
* São restrições sobre os serviços ou funções oferecidas.
* São frequentemente mais difíceis de testar do que os funcionais.
* Afetam a arquitetura e a implementação do sistema como um todo.

**Exemplos:**
* **Desempenho:** A página de login deve carregar em menos de 3 segundos.
* **Segurança:** O sistema deve usar criptografia para proteger os dados do usuário.
* **Confiabilidade:** O sistema deve estar disponível 99,9% do tempo.

---

### 3. Requisitos de Domínio

**O que são:** São requisitos que vêm do domínio de aplicação do software, ou seja, do negócio específico no qual o sistema será utilizado. Eles refletem regras, leis e práticas inerentes a uma área de conhecimento, como finanças, saúde ou educação.

**Características:**
* São específicos da área de negócio e não do software em si.
* Podem ser funcionais ou não funcionais.
* Podem incluir leis, regulamentos, padrões da indústria ou terminologia específica.

**Exemplos:**
* O sistema de um hospital deve estar em conformidade com as leis de privacidade de dados de pacientes (LGPD).
* Um sistema bancário deve seguir as regulamentações do Banco Central sobre transações financeiras.
* O cálculo de impostos em um sistema de vendas deve seguir a legislação fiscal vigente.

---

### 4. Requisitos de Interface

**O que são:** Descrevem a forma como o sistema interage com outros sistemas ou com o usuário. Eles definem a estrutura, o layout e o comportamento da interface do usuário (UI) e as interfaces de comunicação com outros softwares (APIs).

**Características:**
* Focam na comunicação e na apresentação de informações.
* Podem ser externos (com outros sistemas) ou internos (com o usuário).
* Garantem a consistência e a integração entre diferentes componentes.

**Exemplos:**
* O sistema deve exibir uma lista de produtos em um formato de tabela com colunas de "Nome", "Preço" e "Estoque".
* O sistema deve ser capaz de importar dados de um arquivo Excel.
* A API do sistema deve retornar os dados no formato JSON.

---

### 5. Requisitos de Usabilidade

**O que são:** Relacionam-se à facilidade com que o usuário pode interagir com o sistema. Eles se concentram em tornar o software intuitivo, eficiente e satisfatório, minimizando a curva de aprendizado e a ocorrência de erros.

**Características:**
* São um subconjunto de requisitos não funcionais.
* Normalmente são definidos por métricas (tempo para aprender, número de erros).
* Focam na experiência do usuário (UX).

**Exemplos:**
* A navegação no menu principal deve ser consistente em todas as páginas.
* O usuário deve conseguir completar o processo de checkout em no máximo 5 passos.
* O sistema deve fornecer mensagens de erro claras e úteis, sem jargões técnicos.