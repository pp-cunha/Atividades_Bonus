# Atividade: Domínio Central

> **Considerando o desenvolvimento de um sistema para um Serviço de Entrega de Comidas:**

> **Pergunta 1:** Indique quais conceitos poderiam ser considerados para seu Domínio Central;

**Resposta:**
Os conceitos pertencentes ao Domínio Central (*Core Domain*) seriam:
*   O **Algoritmo de Roteamento/Matchmaking** (encontrar o entregador mais próximo, restaurante disponível e calcular o tempo de entrega).
*   A **Gestão de Transição de Status do Pedido** (Preparando, Saiu para Entrega, Entregue) em tempo real.

---

> **Pergunta 2:** Justifique as motivações para incluir estes elementos;

**Resposta:**
Esses elementos compõem o Domínio Central porque eles representam a **vantagem competitiva** da empresa. É o coração do negócio. Se o roteamento for ineficiente, a comida chega fria e o aplicativo perde para a concorrência. Nenhuma empresa de *delivery* consegue terceirizar essa inteligência; ela precisa ser desenvolvida em casa com o maior nível de excelência arquitetural possível.

---

> **Pergunta 3:** Indique conceitos importantes para esse domínio, mas que ficariam de fora do Domínio Central. Justifique.

**Resposta:**
Ficariam de fora do Domínio Central (como *Subdomínios de Suporte* ou *Genéricos*):
*   **Sistema de Pagamento / Faturamento.**
*   **Sistema de Notificações (Envio de SMS / E-mail).**
*   **Gestão de Frota e Manutenção de Veículos.**

**Justificativa:** Embora sejam essenciais para a empresa funcionar, eles não são o diferencial estratégico. Existem milhares de empresas que fazem pagamentos melhor que um app de *delivery* (Stripe, PayPal). Portanto, o ideal é não gastar o esforço dos melhores desenvolvedores criando um sistema de pagamento do zero, mas sim integrar soluções prontas.