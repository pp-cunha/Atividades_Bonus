# Atividade: Identificar e Classificar Subdomínios (1 e 2)

*(Nota: Considerando o contexto acadêmico padrão para os estudos de caso Gigmaster, plataforma de intermediação/gig economy, e BusVNext, plataforma de frota/transporte).*

> **Estudo de Caso 1: Gigmaster**

> **1. Identifique o domínio de negócios da Gigmaster.**
**Resposta:** Plataforma de *Gig Economy* (Marketplace / Intermediação de talentos e serviços temporários). 

> **2. Identifique e classifique os subdomínios associados, justificando.**
**Resposta:**
*   **Subdomínio Principal (Core Domain):** *Matchmaking / Busca e Recomendação.* Justificativa: É o que faz a plataforma ter sucesso, ligar o cliente certo ao profissional perfeito.
*   **Subdomínio de Suporte (Supporting Subdomain):** *Gestão de Portfólio e Sistema de Reputação (Reviews).* Justificativa: Apoia o Core (sem bons perfis e notas, o Match falha), exige customização para o negócio, mas não é a inteligência principal.
*   **Subdomínio Genérico (Generic Subdomain):** *Processamento de Pagamentos e Chat.* Justificativa: Todo e-commerce precisa disso, não traz diferencial competitivo nenhum tentar reinventar a roda aqui.

> **3. Quais decisões de design podem ser consideradas?**
**Resposta:** A decisão arquitetural chave baseia-se em *Build vs. Buy* (Construir vs. Comprar). 
*   **Core (Matchmaking):** Construir internamente com os melhores engenheiros. Aplicar DDD tático pesado.
*   **Suporte (Portfólio):** Construir internamente, mas pode usar arquitetura mais simples (CRUD padrão).
*   **Genérico (Pagamento/Chat):** Comprar/Terceirizar. Integrar com soluções prontas via APIs (ex: Stripe para pagamentos, Twilio para chat).

---

> **Estudo de Caso 2: BusVNext**

> **1. Identifique o domínio de negócios da BusVNext.**
**Resposta:** Gestão Inteligente de Frota de Ônibus e Logística de Mobilidade Urbana.

> **2. Identifique e classifique os subdomínios associados, justificando.**
**Resposta:**
*   **Subdomínio Principal (Core Domain):** *Otimização de Rotas e Previsão de Chegada (ETA) em Tempo Real.* Justificativa: O diferencial da empresa de transporte moderno é não atrasar e economizar combustível definindo as melhores rotas dinamicamente.
*   **Subdomínio de Suporte (Supporting Subdomain):** *Gestão de Escala de Motoristas.* Justificativa: Sem motoristas escalados não há viagem, mas é um processo de apoio logístico interno.
*   **Subdomínio Genérico (Generic Subdomain):** *Faturamento/Emissão de Notas Fiscais e Manutenção Mecânica.* Justificativa: São obrigações legais e de infraestrutura padrão; não oferecem vantagem técnica contra a concorrência.

> **3. Quais decisões de design podem ser consideradas?**
**Resposta:** A principal decisão de design estratégico é separar fortemente o *Core Domain* logístico dos domínios Genéricos utilizando **Contextos Delimitados (Bounded Contexts) distintos**.
*   O sistema de Rotas (*Core*) deve ser altamente performático (possivelmente utilizando bancos de dados em grafos e processamento de eventos espaciais).
*   Já a Gestão Financeira e a Manutenção devem ser sistemas totalmente isolados (talvez até comprando um ERP de prateleira, como SAP ou TOTVS) que se comunicam com o motor logístico apenas através de eventos assíncronos (Mensageria/RabbitMQ), evitando que uma falha no sistema de notas fiscais pare a frota de ônibus na rua.