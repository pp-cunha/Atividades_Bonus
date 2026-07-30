# Atividade: CF (Conformist) e ACL (Anti-Corruption Layer)

> **Pergunta 1:** Qual é a principal diferença entre os padrões CF e ACL?

**Resposta:**
*   **Conformist (CF):** O contexto consumidor (*Downstream*) aceita passivamente o modelo do contexto fornecedor (*Upstream*). Se o fornecedor muda o modelo, o consumidor tem que alterar seu próprio código para se adaptar.
*   **Anti-Corruption Layer (ACL):** O consumidor cria uma camada de proteção (um "tradutor"). Ele lê o dado do fornecedor e o traduz para o seu próprio modelo de domínio rico. Mudanças no fornecedor quebram apenas a camada de tradução (ACL), mantendo o domínio do consumidor intacto.

> **Pergunta 2:** Em que situações seria benéfico usar cada um desses padrões?

**Resposta:**
*   **CF:** Quando o *Upstream* é uma API padrão mundialmente bem desenhada (ex: API da Amazon AWS) ou quando a equipe *Downstream* não tem orçamento/tempo para criar camadas de tradução.
*   **ACL:** Quando o *Upstream* é um sistema **Legado** (nomes de colunas confusos, XMLs arcaicos) ou quando ele muda constantemente sem aviso prévio.

> **Pergunta 3:** Quais são os benefícios e os riscos de usá-los?

**Resposta:**
*   **CF:** Benefício: Rapidez e simplicidade (usa os dados como vêm). Risco: Alto acoplamento e adoção de um modelo que pode não fazer sentido semântico para o seu negócio.
*   **ACL:** Benefício: Proteção total do modelo de domínio e independência. Risco: Custo computacional (latência na tradução) e esforço de engenharia para manter a camada atualizada.

---

> **Estudo de Caso:** Gestão de Frotas, Planejamento de Rotas, Cobrança de Pedágios (legado).

> **Pergunta 2:** Como os contextos de Gestão de Frotas e Planejamento de Rotas poderiam se beneficiar do padrão Conformista?

**Resposta:**
A Gestão de Frotas (*Upstream*) dita como é o modelo de um "Veículo" (placa, peso, eixos). Como esse é um domínio de negócio limpo e bem feito, o Planejamento de Rotas (*Downstream*) apenas "se conforma" a esse modelo, consumindo a estrutura JSON exata enviada pela Frota, sem precisar re-mapear o que é um caminhão.

> **Pergunta 3:** Como o contexto de Planejamento de Rotas poderia se proteger do sistema legado de cobrança de pedágios usando uma ACL?

**Resposta:**
A ACL seria implementada dentro do Planejamento de Rotas através do padrão *Facade* ou *Adapter*. A camada intercepta a comunicação do legado (que talvez devolva códigos obscuros como `TIPO_PED_01`), consulta e traduz isso para uma classe rica do domínio moderno: `TaxaPedagio`. Assim, o motor lógico da Rota não sabe que o legado existe.

> **Pergunta 4:** Documente o plano em um diagrama...

**Resposta:**

**Código ContextMapper (CML):**
```cml
ContextMap {
    contains GestaoDeFrotas, PlanejamentoDeRotas, CobrancaPedagios
    
    /* Conformist */
    GestaoDeFrotas [U] -> [D, CF] PlanejamentoDeRotas
    
    /* Anti-Corruption Layer */
    CobrancaPedagios [U] -> [D, ACL] PlanejamentoDeRotas
}
```

**Diagrama de Contexto (Mermaid):**
```mermaid
flowchart LR
    F[Gestão de Frotas] -->|U | R[Planejamento de Rotas]
    R -->|CF - Conformista| F
    
    P[Cobrança de Pedágios \n- LEGADO] -->|U | R
    R -->|ACL - Camada Anticorrupção| P
```
*(Nota de leitura do gráfico: A seta cheia indica o fluxo de fornecimento de dados, enquanto a seta pontilhada/textual indica como o Downstream recebe essa relação).*