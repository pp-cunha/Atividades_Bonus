# Atividade: C/S, SW e SK

> **Pergunta 1:** Qual é a principal diferença entre os padrões C/S, SW e SK?

**Resposta:**
*   **Customer/Supplier (C/S):** O Cliente (Downstream) e o Fornecedor (Upstream) estão em domínios diferentes, mas o Fornecedor tem a obrigação de atender as necessidades do Cliente (o cliente dita prioridades no *backlog* do fornecedor).
*   **Separate Ways (SW):** (Caminhos Separados) Os contextos não possuem nenhuma relação e não integram. É mais barato fazerem coisas duplicadas ou operarem isolados do que construir uma integração.
*   **Shared Kernel (SK):** Domínios compartilham exatamente a mesma base de código ou modelo estrutural, exigindo sincronia para alterar.

> **Pergunta 2:** Em que situações é benéfico usar cada padrão?

**Resposta:**
*   **C/S:** Quando duas equipes autônomas dependem uma da outra para o negócio fluir, exigindo comunicação corporativa alinhada (Ex: Time de Checkout com Time de Meios de Pagamento).
*   **SW:** Quando funcionalidades não têm sobreposição ou em integrações com sistemas B2B isolados de terceiros, onde ferramentas independentes resolvem o problema.
*   **SK:** Quando regras e objetos são pequenos e idênticos demais para justificar o custo de criar traduções e APIs entre duas equipes pequenas (ex: validação de formato de Documento).

> **Pergunta 3:** É possível combiná-los em um mesmo mapa de contexto? Explique

**Resposta:**
Sim, o Mapa de Contexto é a visão holística da empresa. Entre o Contexto A e B pode haver um SK (pois são similares); entre B e C pode haver um C/S (fornecimento de serviço); e o Contexto D pode atuar em SW (completamente isolado do resto da corporação).

---

> **Estudo de Caso:** Gestão de Pacientes, Gestão de Consultas, Gestão de Medicamentos.

> **Pergunta 2:** Identifique um subconjunto comum de modelos, código ou dados que poderia ser compartilhado entre Gestão de Pacientes e Gestão de Medicamentos, e desenvolva um plano para implementar um SK.

**Resposta:**
Um subconjunto comum vital são as **Alergias e Informações Biológicas** (ex: Peso, Idade, Tipo Sanguíneo). O sistema de Medicamentos precisa disso para evitar prescrever algo letal, e o Paciente detém o dado.
**Plano:** Extrair a classe `PerfilClinicoPaciente` em uma biblioteca compartilhada (Shared Kernel). Qualquer alteração nela precisa de testes de integração executados em ambos os sistemas.

> **Pergunta 3:** Há contextos que não deveriam se relacionar, caracterizando um SW?
> *(Nota técnica: A imagem descreve 'caracterizando um SK', mas a definição de "não se relacionar" no DDD é **Separate Ways (SW)**, logo, o termo foi corrigido para a análise arquitetural correta).*

**Resposta:**
Sim. Os contextos **Gestão de Consultas** e **Gestão de Medicamentos** podem seguir **Caminhos Separados (Separate Ways)**. A Gestão de Consultas foca puramente no tempo, agenda do médico e disponibilidade da sala. Não há razão para o sistema de agendas se comunicar diretamente com o sistema logístico de estoque da farmácia. A integração custaria caro e não agregaria valor.

> **Pergunta 4:** Documente o plano em um diagrama...

**Resposta:**

**Código ContextMapper (CML):**
```cml
ContextMap {
    contains GestaoPacientes, GestaoConsultas, GestaoMedicamentos
    
    /* Customer/Supplier entre Consultas e Pacientes */
    GestaoPacientes [U, S] -> [D, C] GestaoConsultas
    
    /* Shared Kernel entre Pacientes e Medicamentos */
    GestaoPacientes [SK] <-> [SK] GestaoMedicamentos {
        sharedModules = PerfilClinicoPaciente
    }
    
    /* Separate Ways não precisa de setas, mas no CML é explícito */
    GestaoConsultas [SW] <-> [SW] GestaoMedicamentos
}
```

**Diagrama de Contexto (Mermaid):**
```mermaid
flowchart LR
    P[Gestão de Pacientes] -->|Supplier| C[Gestão de Consultas]
    C -->|Customer| P
    
    P ---|Shared Kernel| SK((Dados Clínicos \ne Alergias))
    M[Gestão de Medicamentos] --- SK
    
    C -.-|Separate Ways \nSem relação direta| M
```