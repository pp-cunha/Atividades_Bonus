# Atividade: ACL, OHS e PL

> **Pergunta 1:** Qual é a principal diferença entre os padrões PL (Published Language) e OHS (Open Host Service)?

**Resposta:**
*   **Open Host Service (OHS):** É o *mecanismo* de integração. O *Upstream* cria uma interface pública, documentada e oficializada (ex: uma API REST ou gRPC) oferecida para quem quiser consumir, evitando ter que fazer integrações exclusivas para cada cliente.
*   **Published Language (PL):** É o *formato/idioma* que trafega nessa interface. É um esquema padronizado e público (ex: JSON Schema, iCalendar, XML) usado para traduzir o modelo interno do fornecedor para algo universal.

> **Pergunta 2:** A ACL pode ser usada em conjunto com esses padrões? Explique.

**Resposta:**
Sim, perfeitamente. O fornecedor fornece a API bem estruturada (OHS) usando um formato universal (PL). No entanto, o sistema consumidor (*Downstream*) pode ter um domínio interno altamente complexo e não querer usar a linguagem publicada "nua e crua". Ele então usa sua própria ACL para capturar os dados do PL e mapeá-los para suas próprias classes internas de domínio.

> **Pergunta 3:** Quais são os benefícios e os riscos de combinar esses padrões?

**Resposta:**
*   **Benefícios:** Máximo desacoplamento e governança. O fornecedor não quebra integrações antigas (mantém a OHS estável) e o cliente não sofre se a OHS mudar (a ACL protege).
*   **Riscos:** Overengineering. Em sistemas muito pequenos, criar APIs versionadas (OHS/PL) e camadas de tradução (ACL) atrasa entregas devido à burocracia técnica desnecessária.

---

> **Estudo de Caso:** Catálogo de Produtos, Loja Virtual, Análise de Vendas, Gestão de Estoque (legado).

> **Pergunta 2:** Como Catálogo de Produtos poderia expor uma linguagem e uma interface de consulta para Loja e Análise de Vendas?

**Resposta:**
O Catálogo agirá como *Upstream*. Ele criará um **Open Host Service (OHS)** através de uma API RESTful (`GET /produtos`). Para não expor seu banco de dados, ele usará uma **Published Language (PL)**, padronizando a saída em um JSON bem documentado (ex: esquema Swagger), que a Loja e a Análise consumirão da mesma forma.

> **Pergunta 3:** Como a Loja poderia se proteger do sistema legado de gestão de estoque?

**Resposta:**
O Estoque possui dados ultrapassados. A Loja (*Downstream*) vai criar uma **Anti-Corruption Layer (ACL)** no momento da consulta de saldo. A ACL lê o modelo complexo do Estoque e traduz para uma interface simples da Loja (ex: `boolean IsDisponivel()`).

> **Pergunta 4:** Documente o plano em um diagrama...

**Resposta:**

**Código ContextMapper (CML):**
```cml
ContextMap {
    contains CatalogoDeProdutos, LojaVirtual, AnaliseDeVendas, GestaoDeEstoque
    
    /* OHS e PL para os consumidores downstream */
    CatalogoDeProdutos [U, OHS, PL] -> [D] LojaVirtual
    CatalogoDeProdutos [U, OHS, PL] -> [D] AnaliseDeVendas
    
    /* Proteção contra o legado */
    GestaoDeEstoque [U] -> [D, ACL] LojaVirtual
}
```

**Diagrama de Contexto (Mermaid):**
```mermaid
flowchart TD
    C[Catálogo de Produtos] -->|OHS + PL| L[Loja Virtual]
    C -->|OHS + PL| A[Análise de Vendas]
    
    E[Gestão de Estoque \n- LEGADO] -->|Upstream| L
    L -->|ACL - Anticorrupção| E
```