# Atividade: Limitações do DDD

> **Pergunta 1:** Pesquise casos em que a DDD não foi aplicada com sucesso;

**Resposta:**
O DDD frequentemente falha ou é abandonado quando aplicado no desenvolvimento de **Startups em fase inicial (MVP)**, em sistemas do tipo **CRUD simples** (Cadastros básicos como uma agenda de contatos ou um blog), ou em softwares onde a equipe técnica não tem acesso aos especialistas do negócio (*Domain Experts*).

---

> **Pergunta 2:** Comente as causas apontadas para a falha;

**Resposta:**
A principal causa de falha é a **Overengineering (Superengenharia)**. O DDD exige muito código *boilerplate*, abstrações pesadas, criação de camadas (Interfaces, Repositórios, Application Services) e longas reuniões de alinhamento tático. Se o domínio do problema for simples (apenas gravar e ler dados do banco, sem regras de negócio complexas), o custo de aplicar o DDD supera em muito os seus benefícios, atrasando o projeto e frustrando a equipe.

---

> **Pergunta 3:** Indique qual foi a alternativa para lidar com a situação.

**Resposta:**
Para sistemas simples (domínios anêmicos), a alternativa correta é abandonar o DDD tático e utilizar abordagens arquiteturais mais diretas, como:
*   **Arquitetura MVC (Model-View-Controller) Tradicional.**
*   **Padrão Active Record:** Onde a própria classe do modelo se salva no banco de dados (muito popularizado pelo framework *Ruby on Rails* ou *Laravel*).
*   **Data-Driven Design:** Focar puramente na modelagem do banco de dados relacional e fazer operações simples de inserção e leitura.