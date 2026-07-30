# Atividade: Como funciona a Netflix?

> **Atividade (1):**
> * Pense a respeito do funcionamento de uma plataforma de Streaming como a Netflix...
> * Como explicaria o seu funcionamento para alguém?
> * Tente sintetizar e expressar seu entendimento na forma de um modelo (em papel).

**Resposta:**
Para explicar o funcionamento da Netflix para um leigo, eu diria: "A Netflix é como uma locadora de vídeos digital gigante, mas em vez de você alugar um filme por vez, você paga uma mensalidade (assinatura) e ganha acesso a todo o catálogo. Os filmes não ficam salvos no seu aparelho; eles ficam guardados em servidores (computadores potentes) espalhados pelo mundo. Quando você aperta 'Play', o servidor mais próximo da sua casa começa a enviar o filme em pequenos pedaços (streaming) pela internet, e a sua TV vai montando e exibindo esses pedaços em tempo real."

**Modelo de Entendimento (Representação Visual):**
```mermaid
graph TD
    A[Usuário] -->|Abre o App| B(App da Netflix / TV)
    B -->|Solicita Catálogo| C{Servidores de Aplicação}
    C -->|Retorna Filmes| B
    A -->|Clica em 'Play'| B
    B -->|Solicita Vídeo| D[(CDN / Servidores de Vídeo mais próximos)]
    D -->|Envia blocos de vídeo em Streaming| B
    C -.->|Verifica Assinatura| E[(Banco de Dados de Usuários)]
```

---

> **Atividade (2):**
> * Compare com os modelos criados pelos colegas.
> * Discuta similaridades e diferenças.
> * Seria possível definir um modelo combinado e melhor?
> * Compare com os exemplos a seguir:

**Resposta:**
*   **Similaridades e Diferenças:** Comparando o meu modelo com o de outros colegas, a similaridade é que quase todos identificaram a relação central entre o "Usuário" e o "Servidor de Vídeo". A diferença principal costuma ser o nível de detalhe: alguns colegas focaram mais na camada de pagamento e perfis (quem paga, quem assiste), enquanto eu foquei mais na infraestrutura de entrega (CDN e Streaming).
*   **Modelo Combinado:** Sim, um modelo ideal (combinado) teria duas camadas distintas. Uma visão de "Negócios" (mostrando Planos, Assinaturas, Perfis de Usuário, Algoritmo de Recomendação) e uma visão "Técnica" (mostrando os Servidores Cloud, CDN e fluxo de pacotes de internet). 

---

> **Atividade (3):**
> 1. A partir dos modelos vistos, refaça os comparativos.
> 2. Analise e indique o propósito e funcionalidade de cada modelo.
> 3. Qual é o melhor? Para quem? Por quê?

**Resposta:**
1. **Comparativos:** Modelos estruturais (ex: Diagrama de Classes) mostram *o que* o sistema tem (Filmes, Categorias, Usuários). Modelos comportamentais (ex: Diagrama de Sequência ou Fluxo) mostram *como* o sistema age (Login -> Escolha -> Play).
2. **Propósito:**
   * *Modelo Estrutural:* Funciona para a equipe de Banco de Dados criar as tabelas.
   * *Modelo Comportamental:* Funciona para a equipe de Back-end entender a ordem das requisições web.
   * *Modelo Conceitual (como o meu acima):* Funciona para alinhamento entre a área de negócios (Produto) e a área técnica.
3. **Qual é o melhor?** Não existe um "modelo perfeito" absoluto, mas sim o **melhor modelo para o contexto**. Para um novo investidor entender a Netflix, um modelo conceitual macro é o melhor. Para um desenvolvedor que vai codificar o player de vídeo, um modelo formal de fluxo de dados (DFD) é o melhor. O modelo deve sempre se adequar à audiência.