# Atividade: Analogia (Por que DDD?)

> **Pergunta 1:** Compare e comente como se dá a construção de estradas:
> * feitas sobre caminhos antigos de carroças
> * planejadas para atender diversas demandas de uma cidade (meio ambiente, fluxo, eficiência, economia, ...)

**Resposta:**
*   **Caminhos de carroças (Desenvolvimento Orgânico/Sem DDD):** São estradas que surgem naturalmente, pavimentando rotas antigas. Elas são baratas e rápidas de fazer no curto prazo, mas herdam todos os defeitos do passado: curvas fechadas, ruas estreitas e falta de planejamento hídrico. No software, isso equivale a adicionar *features* em cima de código legado sem refatorar a arquitetura, gerando o clássico "código espaguete".
*   **Estradas Planejadas (Design Guiado pelo Domínio/DDD):** Exigem estudo prévio, compreensão do fluxo da cidade, desapropriações e fundações sólidas. Custam mais caro e demoram mais no início. No entanto, no longo prazo, garantem alta velocidade, segurança e capacidade de expansão sem colapsar a cidade.

---

> **Pergunta 2:** Quais modelos/projetos podem ser pensados para cada situação?

**Resposta:**
*   Para o cenário da "carroça", o modelo típico é o **"Big Ball of Mud" (Grande Bola de Lama)** ou um Monólito Desestruturado, onde o banco de dados dita as regras e tudo está acoplado (arquitetura reativa).
*   Para o cenário da estrada planejada, o projeto ideal utiliza **Domain-Driven Design (DDD)**, Arquitetura Hexagonal ou Microsserviços, onde o sistema é desenhado em torno dos processos reais do negócio (*Core Domain*) antes de se pensar em banco de dados ou frameworks.

---

> **Pergunta 3:** Qual dará o melhor resultado aos interessados? Analise os impactos das opções.

**Resposta:**
O modelo **planejado (DDD)** dará, inegavelmente, o melhor resultado a médio e longo prazo.
*   **Impacto da carroça (Sem DDD):** Entregas rápidas nas primeiras semanas (bom para agradar investidores iniciais), mas logo a produtividade despenca. Cada nova funcionalidade quebra outra parte do sistema. A manutenção torna-se um pesadelo.
*   **Impacto planejado (Com DDD):** A curva de aprendizado inicial é alta, o time gasta tempo entendendo o negócio com os *Domain Experts*. Mas o impacto futuro é a sustentabilidade: o software acompanha a evolução da empresa com baixo acoplamento e alta resiliência.