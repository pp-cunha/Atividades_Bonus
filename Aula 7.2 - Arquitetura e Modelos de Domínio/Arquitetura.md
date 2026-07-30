# Atividade: Arquitetura (1 e 2)

> **1. Revise os artigos apresentados durante o curso e identifique os estilos e padrões arquiteturais citados em cada um.**
> **2. Comente as vantagens e desvantagens citadas pelos autores em função do uso desses modelos arquiteturais em seus trabalhos.**

**Resposta Conjunta (1 e 2):**
Com base na literatura acadêmica e técnica fundamental do DDD (Domain-Driven Design), os estilos arquiteturais geralmente discutidos e contrastados são:

*   **1. Arquitetura em Camadas (Layered Architecture - Tradicional de 3/4 Camadas)**
    *   **Vantagens:** Familiaridade (padrão de mercado há décadas), curva de aprendizado baixa e facilidade de separação de times por especialidade técnica (Front-end vs. DBA).
    *   **Desvantagens:** Tendência severa ao acoplamento transitivo (a UI acaba dependendo indiretamente do Banco de Dados). Ocorre o antipadrão *Domain Bleeding* (vazamento de regras de negócio para a camada de interface ou de banco de dados). Promove modelos de domínio "anêmicos".

*   **2. Arquitetura Hexagonal (Ports and Adapters) / Clean Architecture**
    *   **Vantagens:** O Domínio fica no centro, totalmente isolado e agnóstico de frameworks, banco de dados ou interfaces de usuário. Testabilidade extrema (é possível testar 100% das regras de negócio sem subir um banco de dados, usando *Mocks* nos *Adapters*).
    *   **Desvantagens:** Excesso de abstrações (indireção). Para operações simples de CRUD, criar Portas (Interfaces), Casos de Uso e Adaptadores gera um *overhead* de código desnecessário e aumenta a complexidade estrutural inicial.

*   **3. Microsserviços (Microservices Architecture)**
    *   **Vantagens:** Alinhamento perfeito com o conceito de *Bounded Contexts* do DDD Estratégico. Permite escalabilidade independente (um microsserviço de "Pagamento" pode escalar mais que o de "Catálogo") e deploy autônomo.
    *   **Desvantagens:** Complexidade operacional massiva. Traz desafios inerentes a sistemas distribuídos: latência de rede, necessidade de lidar com consistência eventual (Eventual Consistency), tolerância a falhas e rastreamento distribuído.

---

> **3. Retorne a projetos que tenha desenvolvido anteriormente e comente: que tipo de estilo e/ou padrão arquitetural foi utilizado? Quais dificuldades você encontrou no desenvolvimento e manutenção do projeto?**

**Resposta:**
*(Análise de um projeto corporativo legado de E-commerce/ERP)*
Em projetos anteriores, o estilo predominante utilizado foi a **Arquitetura Tradicional em 3 Camadas** (Apresentação, Regras de Negócio/Serviços e Acesso a Dados), acoplada a um modelo arquitetural de **Big Ball of Mud** (Grande Bola de Lama) com o passar do tempo. O padrão de projeto utilizado para as entidades era o **Modelo de Domínio Anêmico** (onde as entidades possuíam apenas *getters* e *setters*).

**Dificuldades encontradas:**
1.  **Classes de Serviço "Deus" (God Classes):** Toda a lógica ficava retida em serviços gigantescos (ex: `PedidoService` com milhares de linhas), misturando validação de UI, regras de negócio e consultas SQL.
2.  **Dificuldade de Testes:** Como as regras de negócio dependiam diretamente das classes de acesso a dados (DAOs/Repositories acoplados a frameworks), era impossível escrever testes de unidade rápidos. Todo teste exigia levantar o contêiner da aplicação e o banco de dados.
3.  **Manutenção Frágil:** Alterar uma coluna no banco de dados frequentemente quebrava a lógica de apresentação, evidenciando o alto acoplamento (violação do Princípio da Responsabilidade Única - SRP).

---

> **4. Dando sequência à análise da última questão... como o projeto poderia ser melhorado? Quais estilos ou padrões poderiam ser empregados para isso? Explique.**

**Resposta:**
O projeto poderia ser radicalmente melhorado através da adoção da **Arquitetura Hexagonal (Ports and Adapters)** combinada com os **Padrões Táticos do DDD**.

**Estilos e Padrões a serem empregados:**
*   **Inversão de Dependência (Solid - DIP):** O núcleo da aplicação deixaria de depender do banco de dados. O domínio ditaria as regras através de interfaces (*Ports*), e a infraestrutura implementaria essas regras (*Adapters*).
*   **Modelo de Domínio Rico (Rich Domain Model):** A lógica espalhada no antigo `PedidoService` seria movida para dentro da **Entidade** `Pedido`. A entidade passaria a proteger suas próprias invariantes (ex: o método `confirmar()` dentro da entidade validaria se há itens antes de mudar o status).
*   **Agregados (Aggregates):** Agruparíamos `Pedido` e `ItemPedido` em um único Agregado, onde o `Pedido` seria a Raiz de Agregação (*Aggregate Root*). Ninguém fora do agregado poderia alterar um `ItemPedido` diretamente.
*   **CQRS (Command Query Responsibility Segregation):** Como dificuldade comum em e-commerces é a leitura massiva de catálogos vs. escrita transacional de pedidos, poderíamos separar o modelo de leitura (otimizado com queries diretas ou views) do modelo de escrita (protegido pelo domínio e agregados).

**Explicação dos ganhos:** 
Essas mudanças isolariam a complexidade técnica (frameworks web, persistência) da complexidade de negócio. Qualquer nova regra de negócio poderia ser implementada e testada isoladamente do banco de dados, reduzindo os bugs em produção, facilitando integrações com novas APIs no futuro e devolvendo a capacidade de manutenção ágil ao time.