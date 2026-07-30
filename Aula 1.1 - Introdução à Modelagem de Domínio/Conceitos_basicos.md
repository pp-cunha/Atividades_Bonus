# Atividade: Conceitos Básicos

> **Considere uma aplicação de entrega de comidas. Reflita sobre o seu próprio modelo mental em relação ao funcionamento deste tipo de aplicação:**

> **Pergunta 1:** Considere um cenário de uso, desde o pedido até a efetivação da entrega. Tente descrever brevemente o seu entendimento.

**Resposta:**
O cliente abre o aplicativo, navega pelo cardápio de um restaurante específico, adiciona itens ao carrinho e realiza o pagamento via plataforma. Imediatamente, o restaurante recebe uma notificação, aceita o pedido e inicia o preparo. Quando a comida está quase pronta, o sistema aciona um entregador disponível na região. O entregador coleta o pacote no restaurante e dirige até o endereço do cliente, entregando a comida e marcando o pedido como concluído no app.

---

> **Pergunta 2:** Descreva: atores envolvidos na aplicação; produtos e artefatos produzidos e manipulados; ações e operações permitidas; os relacionamentos entre todos esses elementos.

**Resposta:**
*   **Atores:** Cliente, Restaurante, Entregador, Sistema (Plataforma/App).
*   **Produtos/Artefatos:** Cardápio (Itens), Pedido (Carrinho), Nota Fiscal/Comprovante de Pagamento, Rota de Entrega (Mapa).
*   **Ações/Operações:** Escolher prato, Pagar, Aceitar Pedido, Preparar Comida, Coletar Pedido, Confirmar Entrega, Avaliar.
*   **Relacionamentos:**
    *   O Cliente *cria* um Pedido no Sistema.
    *   O Sistema *envia* o Pedido para o Restaurante.
    *   O Restaurante *prepara* os Itens do Pedido.
    *   O Sistema *aloca* uma Rota para o Entregador.
    *   O Entregador *transporta* o Pedido *para* o Cliente.

---

> **Pergunta 3:** Com base nos exemplos vistos e nas reflexões anteriores, crie um diagrama ilustrativo que represente este modelo mental.

**Resposta:**
Abaixo, um diagrama de fluxo (*Sequence Diagram* renderizado via Mermaid) ilustrando a interação temporal entre os atores do sistema:

```mermaid
sequenceDiagram
    actor Cliente
    participant App as Plataforma
    participant Restaurante
    actor Entregador

    Cliente->>App: Navega no cardápio e faz Pedido
    App->>Cliente: Processa Pagamento
    App->>Restaurante: Notifica novo Pedido
    Restaurante->>App: Aceita e inicia preparo
    App->>Entregador: Envia solicitação de coleta
    Entregador->>Restaurante: Chega no local e coleta
    Restaurante->>Entregador: Entrega o pacote
    Entregador->>Cliente: Realiza a entrega no endereço
    Cliente->>App: Avalia o serviço