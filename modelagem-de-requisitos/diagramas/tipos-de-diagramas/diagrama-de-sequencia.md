# Diagramas de Sequência

Os **diagramas de sequência** são uma ferramenta da UML (Unified Modeling Language) utilizada para descrever **como os objetos e atores interagem entre si ao longo do tempo** em um cenário específico.  
Eles são ideais para representar o **comportamento dinâmico** do sistema, enfatizando **a ordem e o encadeamento das mensagens** trocadas entre os participantes.

Esse tipo de diagrama é particularmente útil para:
- Detalhar o fluxo de execução de um caso de uso.
- Entender a ordem e a dependência das operações.
- Identificar pontos críticos e interações complexas entre componentes.

---

## **Exemplo Prático: Fluxo de Login**

A seguir, um diagrama de sequência modelando o processo de login em um sistema.

<img src="../../../images/diagrama-de-sequencia.png" width="900px">

---

## **Análise Detalhada do Fluxo**

1. **Início da Interação**  
   O ator **Usuário** inicia o processo enviando a ação **"Faz login"** para o componente **WEB APP APLICAÇÃO**.

2. **Verificação de Credenciais**  
   A aplicação chama o método `buscarUsuario(email, senha)` no serviço de **AUTENTICAÇÃO** para validar as credenciais.

3. **Processo de Autenticação**  
   O serviço de autenticação, por sua vez, chama `autenticar(email, senha)` no **BANCO DE DADOS**.  
   - Se as credenciais forem válidas, o banco retorna um **Token**.

4. **Caminhos Alternativos (Condições)**  
   - **Usuário não existe**:  
     Se `usuarioExiste == false`, o serviço de autenticação lança uma exceção `"Usuário não cadastrado"`.  
     A aplicação captura a exceção e retorna uma **Mensagem de erro** ao usuário.
   - **Usuário existe**:  
     Se `usuarioExiste == true`, a aplicação verifica se há documento cadastrado com `docJaCadastrado()`.

5. **Verificação do Documento**  
   A aplicação consulta novamente o serviço de autenticação para saber se o documento já está registrado (`docJaCadastrado(Token)`).

6. **Desfecho**  
   - **Documento já cadastrado**: O usuário é redirecionado para a **tela principal**.  
   - **Documento não cadastrado**: O usuário é direcionado para a **Tela de cadastro de documento**.

---

## **Benefícios desse diagrama**
- Fornece uma visão clara da sequência de chamadas e retornos.
- Facilita a identificação de exceções e caminhos alternativos.
- Serve como documentação técnica e base para a implementação.
- Ajuda a validar se o fluxo do caso de uso cobre todos os cenários possíveis.
