# Atividade: Origens e Evolução

> **Pergunta 1:** Pesquise sobre as principais técnicas desenvolvidas ao longo dos anos envolvendo a Modelagem de Software, citando ao menos um exemplo mais notável de cada década.

**Resposta:**
A evolução da modelagem de software acompanhou o aumento da complexidade dos sistemas. Abaixo, as principais técnicas divididas por década:

*   **Anos 1970 - Análise Estruturada (DFD):** Focada no fluxo de processos e dados estruturados. O exemplo mais notável é o **DFD (Data Flow Diagram / Diagrama de Fluxo de Dados)**.
*   **Anos 1980 - Modelagem de Dados Relacional:** Focada em como as informações seriam persistidas. A grande estrela desta década para a modelagem estrutural de dados foi o **Diagrama Entidade-Relacionamento (MER/DER)**.
*   **Anos 1990 - Orientação a Objetos e UML:** A década da unificação. Surgiu a **UML (Unified Modeling Language)**, padronizando a modelagem orientada a objetos (combinando os métodos de Booch, Rumbaugh e Jacobson).
*   **Anos 2000 - Modelagem Orientada ao Domínio (DDD):** Em resposta aos modelos excessivamente técnicos, surgiu o **Domain-Driven Design (DDD)**, focando em modelar a linguagem ubíqua e o domínio do negócio, alinhando especialistas de domínio e desenvolvedores.
*   **Anos 2010+ - Arquitetura Ágil e C4 Model:** Com a ascensão dos microsserviços, diagramas UML complexos ficaram obsoletos. Surgiu o **C4 Model** (Context, Containers, Components, Code), focado em comunicação arquitetural clara através de diferentes níveis de zoom.

---

> **Pergunta 2:** Indique os recursos que melhor explicam as técnicas encontradas (livros, artigos, palestras, ...).

**Resposta:**
*   **DFD (1970s):** Livro *"Structured Analysis and System Specification"* (Tom DeMarco, 1978).
*   **DER (1980s):** Artigo seminal *"The Entity-Relationship Model—Toward a Unified View of Data"* (Peter Chen, 1976 - que popularizou nos anos 80).
*   **UML (1990s):** Livro *"The Unified Modeling Language User Guide"* (Grady Booch, James Rumbaugh, Ivar Jacobson, 1999).
*   **DDD (2000s):** Livro *"Domain-Driven Design: Tackling Complexity in the Heart of Software"* conhecido como "The Blue Book" (Eric Evans, 2003).
*   **C4 Model (2010s):** Livro *"Software Architecture for Developers"* e o site oficial *c4model.com* (Simon Brown, 2012).

---

> **Pergunta 3:** Descreva brevemente o propósito e aplicação dessa técnica quando foi proposta e comente se ainda continua sendo relevante nos dias de hoje.

**Resposta:**

| Técnica | Propósito e Aplicação Original | Relevância Atual |
| :--- | :--- | :--- |
| **DFD** | Mapear como os dados entram, são processados e saem de um sistema de informação sequencial. | **Baixa.** Foi substituído por modelagens de processos de negócios modernos (BPMN) e diagramas de sequência. |
| **DER** | Desenhar a estrutura de tabelas, chaves e relacionamentos para Bancos de Dados Relacionais. | **Alta.** Ainda é amplamente ensinado e utilizado por DBAs e Engenheiros de Dados para modelagem física e lógica. |
| **UML** | Criar um padrão único e universal para desenhar qualquer tipo de software orientado a objetos. | **Média/Alta.** Alguns diagramas (como Classes, Sequência e Casos de Uso) ainda são muito usados, mas a metodologia pesada (MDA) caiu em desuso com a cultura Ágil. |
| **DDD** | Resolver falhas de comunicação entre "Pessoas de Negócios" e "Programadores" modelando o software com base na linguagem do dia a dia. | **Altíssima.** É a base filosófica moderna para a construção de arquiteturas complexas e separação de Microsserviços (*Bounded Contexts*). |
| **C4 Model** | Funcionar como um "Google Maps" do código, oferecendo diferentes níveis de abstração (do sistema macro até a classe) para equipes ágeis. | **Altíssima.** É o padrão atual preferido para documentação de arquitetura de software em empresas de tecnologia. |

---

> **Pergunta 4:** Ilustre com exemplos de modelos gerados pelas técnicas citadas, destacando as ferramentas utilizadas para a modelagem.

**Resposta:**

Abaixo, ilustro dois exemplos utilizando o renderizador **Mermaid**, que é uma ferramenta moderna de *Docs-as-Code* (Diagrama como Código), muito utilizada atualmente para substituir ferramentas gráficas pesadas. Historicamente, ferramentas como *Microsoft Visio*, *Enterprise Architect* ou *Lucidchart* (mais recente) eram as opções padrão.

**Exemplo 1: UML (Diagrama de Classes)**
Representação clássica dos anos 90 para Orientação a Objetos. Mostra estrutura estática.
*Ferramentas comuns na época: Rational Rose, Enterprise Architect.*

```mermaid
classDiagram
    class Pedido {
        +int id
        +Date dataCriacao
        +Status status
        +calcularTotal()
    }
    class ItemPedido {
        +int quantidade
        +float precoUnitario
    }
    Pedido "1" *-- "1..*" ItemPedido : contem
```

**Exemplo 2: C4 Model (Nível 1 - Contexto)**
Representação moderna dos anos 2010+. Foca no relacionamento arquitetural entre o usuário, os sistemas internos e os externos.
*Ferramentas comuns hoje: Structurizr, Draw.io, Mermaid.*

```mermaid
C4Context
    title Sistema de E-commerce (Diagrama de Contexto)
    
    Person(cliente, "Cliente", "Um cliente que compra produtos online.")
    System(ecommerce, "Sistema de E-commerce", "Permite clientes visualizarem e comprarem produtos.")
    System_Ext(pagamento, "Gateway de Pagamento", "Processa cartões de crédito (ex: Stripe).")
    
    Rel(cliente, ecommerce, "Navega e realiza compras usando", "HTTPS")
    Rel(ecommerce, pagamento, "Delega cobranças para", "API")
```