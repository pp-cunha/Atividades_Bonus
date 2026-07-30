# Atividade: Linguagem Ubíqua

> **Considere o conceito de Voo, no contexto de uma empresa do setor de transporte aéreo.**

> **Pergunta 1:** Defina e caracterize os possíveis usos desse termo, levando em conta seu uso por diferentes áreas como Controle de Tráfego, Aquisição de Passagens, Faturamento e Manutenção.

**Resposta:**
A palavra "Voo" tem significados completamente distintos dependendo de quem fala:
1.  **Aquisição de Passagens (Vendas):** Um Voo é um *Produto*. Possui origem, destino, preço, horários de partida/chegada e assentos disponíveis (poltrona 12B).
2.  **Controle de Tráfego:** Um Voo é uma *Entidade Física*. Possui coordenadas de latitude/longitude, altitude, aerovia atual e velocidade no radar.
3.  **Faturamento (Financeiro):** Um Voo é um *Centro de Custo e Lucro*. Possui métricas de litros de querosene consumidos, taxas pagas ao aeroporto e receita gerada pelas passagens daquela rota.
4.  **Manutenção:** Um Voo é um *Evento de Desgaste*. Possui ciclos de pressurização, horas contínuas de turbina rodando e registro de pouso (impacto no trem de pouso).

---

> **Pergunta 2:** Quais seriam os possíveis domínios onde esse termo seria aplicado?

**Resposta:**
No design do sistema, a palavra "Voo" não pode ser uma classe única universal. Ela deve ser isolada em **Contextos Delimitados (Bounded Contexts)** diferentes, cada um representando os domínios citados acima:
*   Contexto do Domínio de E-Commerce (Ticketing).
*   Contexto do Domínio de Operações de Voo (Flight Ops).
*   Contexto do Domínio de Engenharia e Manutenção (MRO).
*   Contexto do Domínio Financeiro (ERP).