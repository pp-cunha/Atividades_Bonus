# Atividade: Parceria e Núcleo Compartilhado

> **Pergunta 1:** Qual é a principal diferença entre os padrões Parceria (Partnership) e Núcleo Compartilhado (Shared Kernel)?

**Resposta:**
*   **Parceria (Partnership):** É um padrão de relacionamento de *equipes*. Duas equipes dependem tanto uma da outra que o sucesso ou fracasso é mútuo. Elas precisam coordenar seus ciclos de lançamento (releases) juntas.
*   **Núcleo Compartilhado (Shared Kernel):** É um padrão de *código/dados*. Duas ou mais equipes decidem compartilhar um pequeno subconjunto do modelo de domínio (ex: um pacote NuGet/NPM, uma biblioteca, ou tabelas comuns). Qualquer mudança nesse núcleo exige a aprovação de todas as equipes envolvidas, pois quebra o sistema de todos.

> **Pergunta 2:** Em que situações você acha que seria benéfico usar ambos os padrões?

**Resposta:**
É altamente benéfico usar ambos simultaneamente quando dois contextos altamente acoplados precisam ser desenvolvidos por equipes diferentes, mas representam a mesma jornada do cliente. Como as equipes já operam em Parceria (alinhando deploys e negócios), elas podem extrair entidades idênticas que ambas usam o tempo todo em um Shared Kernel para evitar duplicação severa de regras de negócio.

> **Pergunta 3:** Quais são os benefícios e os riscos de combinar esses dois padrões?

**Resposta:**
*   **Benefícios:** Redução imediata de duplicação de código (*DRY*). Integração nativa, já que ambas as partes falam exatamente a mesma língua dentro do núcleo e se planejam juntas.
*   **Riscos:** Alto acoplamento e lentidão. Mudanças exigem longas reuniões de alinhamento. Se o núcleo crescer demais, ele se torna um "monólito" e destrói o propósito de dividir o sistema em contextos.

---

> **Estudo de Caso:** Gestão de Pedidos, Logística e Gestão de Clientes.

> **Pergunta 2:** Analise como os contextos de Gestão de Pedidos e Logística poderiam se beneficiar de uma Parceria.

**Resposta:**
Eles operam juntos: se a "Gestão de Pedidos" cria uma nova modalidade de venda (ex: "Entrega Expressa em 2 horas"), a "Logística" precisa, simultaneamente, suportar algoritmos de rotas expressas. Operar em Parceria garante que a Logística não trave o lançamento das inovações de Vendas, e vice-versa.

> **Pergunta 3:** Identifique um subconjunto comum de modelos, código ou dados que poderia ser compartilhado entre os contextos e indique um plano para implementar um Núcleo Compartilhado.

**Resposta:**
Um forte candidato para o *Shared Kernel* é a entidade **`EnderecoEntrega`** e o enumerador de **`StatusDoPedido`** (Aguardando, Despachado, Entregue). 
**Plano:** Extrair essas classes e suas validações de regras (ex: validar CEP) para uma biblioteca (biblioteca compilada ou pacote interno). Ambos os microserviços (Pedidos e Logística) importarão essa biblioteca.

> **Pergunta 4:** Documente o plano em um diagrama, complementando por texto...

**Resposta:**

**Código ContextMapper (CML):**
```cml
ContextMap {
    contains GestaoDePedidos, Logistica
    
    /* Padrão Partnership */
    GestaoDePedidos [P]<->[P] Logistica
    
    /* Padrão Shared Kernel */
    GestaoDePedidos [SK]<->[SK] Logistica {
        sharedModules = EnderecoEntrega, StatusPedido
    }
}
```

**Diagrama de Contexto (Mermaid):**
```mermaid
flowchart LR
    P[Gestão de Pedidos] <-->|Partnership| L[Logística]
    P ---|Shared Kernel| SK((Núcleo Compartilhado: \nEndereço e Status))
    L --- SK
```