# Atividade: Exemplos práticos de Aplicações

> **Pergunta 1:** Estude os exemplos anteriores e faça um breve resumo sobre seu entendimento dos casos;

**Resposta:**
*(Nota baseada na aplicação geral do DDD)*: O entendimento central dos estudos de caso sobre DDD é que a complexidade técnica raramente é o motivo da falha de um software, mas sim a **complexidade de negócio e a falha de comunicação**. O DDD resolve o problema de sistemas grandes e caóticos ao dividir a aplicação em fronteiras lógicas menores, onde cada área conversa na sua própria língua, sem interferir na outra.

---

> **Pergunta 2:** Identifique conceitos e elementos de DDD citados nesses exemplos;

**Resposta:**
Os elementos práticos centrais do DDD que viabilizam o sucesso de sistemas complexos são:
*   **Linguagem Ubíqua (Ubiquitous Language):** O código deve usar os mesmos termos falados pelos especialistas de negócio.
*   **Contextos Delimitados (Bounded Contexts):** Fronteiras estritas dentro do sistema onde um termo tem um único significado.
*   **Domínio Central (Core Domain):** A parte do sistema que realmente traz dinheiro ou diferencial para a empresa.
*   **Entidades e Agregados:** Classes que possuem regras de negócio ricas e estado mutável rastreável.

---

> **Pergunta 3:** Pesquise e cite outros dois casos de sucesso e aplicação da DDD em sistemas conhecidos.

**Resposta:**
1.  **Nubank:** A arquitetura do Nubank é um grande caso de sucesso no uso de conceitos de DDD alinhados com microsserviços. Eles separam rigorosamente os *Bounded Contexts* (ex: Contexto de Fatura, Contexto de Emissão de Cartão, Contexto de Rewards). Isso permite que centenas de times trabalhem simultaneamente sem quebrar o código um do outro.
2.  **Netflix:** A plataforma isola fortemente o seu "Domínio Central" (Recomendação e Streaming de Vídeo) de domínios genéricos (como Cobrança no Cartão e Envio de E-mails marketing). Cada domínio tem seu próprio banco de dados e modelo de negócio, refletindo a essência do DDD.