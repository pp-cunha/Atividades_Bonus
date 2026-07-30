# Atividade: Reflexão sobre Estudo de Caso (1 e 2)

*(Reflexão sobre o diagrama de classes interligadas que representa um projeto Scrum)*

> **Perguntas 1 e 2:** Estaria a equipe caindo em uma armadilha? Houve desvio dos conceitos originais associados a projetos Scrum?

**Resposta:**
1. **Sim, a equipe caiu na armadilha do alto acoplamento.** Ao tentar desenhar tudo o que existe na empresa no mesmo diagrama interligado por setas, eles garantiram que a alteração em uma entidade causará efeito colateral em toda a cadeia.
2. **Houve desvio.** O Scrum prega foco e simplicidade iterativa. O modelo apresentado perdeu completamente a abstração, misturando conceitos estratégicos (Produto, Lançamento, Sprint) com detalhes técnicos microscópicos e não relacionados (Post, Fórum, Entrada de Calendário, Lembrete) no mesmo nível hierárquico.

---

> **Perguntas 3 e 4:** O que dizer sobre a linguagem? É clara ou confusa? É consistente? É funcional? Ainda, haverá mais conceitos de suporte a cada conceito nomeado...

**Resposta:**
3. A **linguagem é extremamente confusa e não-funcional.** Ela carece de limites. Termos puramente técnicos e genéricos (como "Incidente", "Conta", "Permissão") se misturam com a linguagem de negócios, provando que não há uma Linguagem Ubíqua acordada com as áreas da empresa.
4. Sim, o problema tende a piorar. Se cada uma dessas caixas exigir suas próprias sub-regras e tabelas de suporte, a complexidade computacional se multiplicará de forma insustentável.

---

> **Perguntas 5 e 6:** Caminhamos para uma "Grande Bola de Lama"? Como lidar com isso?

**Resposta:**
5. Definitivamente sim. Esse diagrama é a definição acadêmica visual de uma arquitetura **"Big Ball of Mud"** (Grande Bola de Lama), onde tudo depende de tudo e o código está amarrado feito um nó.
6. **Como lidar com isso aplicando DDD:** A solução é "cortar as setas" dividindo esse macro-diagrama em *Bounded Contexts* independentes.
   * *Contexto de Identidade:* Cuida de "Usuário, Conta, Permissão".
   * *Contexto de Fórum:* Cuida de "Discussão, Post, Calendário".
   * *Contexto de Planejamento Ágil (O Core):* Cuida de "Sprint, Produto, Backlog".
   A comunicação entre esses contextos passa a ser feita por eventos (*Event-driven*) ou IDs, e não por relacionamentos diretos de banco de dados.