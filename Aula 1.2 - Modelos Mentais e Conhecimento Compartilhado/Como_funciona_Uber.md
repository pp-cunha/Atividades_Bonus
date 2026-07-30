# Atividade: Como funciona a Uber?

> **Atividade (1):**
> * Vamos repetir o processo, considerando agora o Uber.
> * Novamente, pense a respeito do seu funcionamento...
> * Como explicá-lo para alguém?
> * Sintetize e expresse seu entendimento na forma de um modelo (em papel).

**Resposta:**
Para explicar a Uber, eu diria: "A Uber é uma plataforma de tecnologia que conecta pessoas que precisam ir de um lugar para outro (Passageiros) com pessoas que têm um carro e tempo disponível para dirigir (Motoristas). A mágica acontece via GPS: o aplicativo localiza onde o passageiro está, calcula o preço da corrida até o destino, e 'chama' o motorista que estiver geograficamente mais perto e disponível. A Uber não é dona dos carros, ela apenas cobra uma taxa por fazer essa intermediação e gerenciar o pagamento."

**Modelo de Entendimento (Representação Visual):**
```mermaid
sequenceDiagram
    actor Passageiro
    participant Plataforma Uber
    actor Motorista
    
    Passageiro->>Plataforma Uber: Informa Destino (Solicita Viagem)
    Plataforma Uber->>Plataforma Uber: Calcula Preço e Rota (GPS)
    Plataforma Uber->>Motorista: Notifica motorista mais próximo
    Motorista-->>Plataforma Uber: Aceita Corrida
    Plataforma Uber->>Passageiro: Informa placa e tempo de chegada
    Motorista->>Passageiro: Encontra o passageiro e inicia viagem
    Motorista->>Plataforma Uber: Finaliza Viagem
    Plataforma Uber->>Passageiro: Cobra no Cartão de Crédito
```

---

> **Atividade (2):**
> * Novamente, compare com os modelos criados pelos colegas.
> * Discuta similaridades e diferenças.
> * Tente definir um modelo combinado e melhor.

**Resposta:**
*   **Similaridades e Diferenças:** Em geral, todos os modelos incluem os três pilares centrais: Passageiro, Motorista e Aplicativo. A principal diferença entre os modelos dos colegas geralmente reside na complexidade da etapa de *Match* (o algoritmo que escolhe o motorista). Alguns tratam como um passo mágico simples, outros detalham a geolocalização e recusa de chamadas.
*   **Modelo Combinado (Melhoria):** Um modelo combinado ideal não se limitaria ao fluxo feliz (solicita -> aceita -> viaja). Ele incluiria fluxos de exceção: O que acontece se o motorista cancelar? O que acontece se o cartão de crédito falhar? Um modelo robusto utilizando UML (Máquina de Estados, por exemplo) para a entidade "Viagem" (Status: Solicitada -> Aceita -> Em Andamento -> Finalizada -> Paga) seria a evolução técnica ideal para este cenário.