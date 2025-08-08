# Diagramas de Estados

Os **diagramas de estados** são uma ferramenta poderosa para descrever o comportamento dinâmico de **um único objeto** que possui um ciclo de vida complexo e reage a eventos específicos.  
Em vez de focar na interação entre vários objetos, este diagrama se concentra nas **transições de estado** de um objeto, tornando-o ideal para a modelagem de lógicas de negócio complexas, como:
- O status de um pedido em um e-commerce
- O ciclo de vida de um bug
- O comportamento de uma transação financeira

---

## **1. Componentes Fundamentais**

- **Estado (State)**  
  Representado por um **retângulo de cantos arredondados**.  
  Indica uma situação ou condição em que o objeto pode estar.  
  *Exemplo:* “Calendário checado”.

- **Transição (Transition)**  
  Representada por uma **seta** que liga dois estados.  
  Mostra a passagem de um estado para outro, normalmente disparada por um evento ou ação.

- **Estado Inicial (Initial State)**  
  Representado por um **círculo sólido preto**.  
  Indica o ponto de partida do ciclo de vida do objeto.

- **Estado Final (Final State)**  
  Representado por um **círculo com borda preta e preenchimento preto com um ponto no centro**.  
  Indica que o ciclo de vida do objeto terminou.

- **Decisão / Guardião (Choice)**  
  Representada por um **losango**.  
  Usada quando há **condições** que determinam para qual estado o fluxo seguirá.

---

## **2. Componentes Visuais (Notação UML)**

A tabela abaixo resume os principais símbolos usados em um diagrama de estados:

<img src="../../../images/elementos-estado.jpeg" width="500px">

---

## **3. Exemplo: Diagrama de Estado – Calendário**

<img src="../../../images/diagrama-de-estados.png" width="300px">

Este diagrama modela o comportamento de um **objeto Calendário** em um sistema de agendamento, mostrando as etapas desde a checagem até a conclusão ou falha da reserva.

### **Passo a passo do fluxo:**
1. **Início**  
   O fluxo começa no **estado inicial** (círculo sólido preto).

2. **Checagem do Calendário**  
   O sistema executa a ação **“Checar calendário”** e o objeto entra no estado **“Calendário checado”**.

3. **Decisão**  
   O **losango** representa a análise de uma condição:
   - Se o calendário **estiver disponível**, segue-se pelo caminho de sucesso.
   - Se o calendário **não estiver disponível**, o fluxo leva ao estado **“Calendário não disponível”**.

4. **Conclusão**  
   - **Caminho de sucesso**:  
     Após o compromisso ser adicionado, o fluxo termina no **estado final**.
   - **Caminho de falha**:  
     O estado **“Calendário não disponível”** leva ao encerramento do processo (círculo com “X”).

---

**Resumo**  
Este tipo de diagrama garante que todas as possíveis transições de estado e suas condições sejam mapeadas, evitando lacunas na lógica do sistema e aumentando a clareza para desenvolvedores, analistas e testadores.
