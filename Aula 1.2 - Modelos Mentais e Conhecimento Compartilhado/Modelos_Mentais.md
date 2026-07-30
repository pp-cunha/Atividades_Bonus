# Atividade: Modelos Mentais

> **Atividade (1):**
> 1. Para cada sistema apresentado, recrie um dos diagramas vistos usando as ferramentas indicadas (ou alguma de sua escolha e familiaridade). Procure reproduzir o mais próximo possível do original, utilizando os recursos da ferramenta. Comente as diferenças e limitações da ferramenta (se houver).
> 2. Considere os diagramas que você esboçou e discutiu com os colegas. Da mesma forma, recrie uma versão mais refinada destes diagramas usando as ferramentas.

**Resposta:**
*(Nota de execução)*: Para a recriação e refinamento dos diagramas discutidos nas etapas anteriores (Netflix e Uber), optei por utilizar a linguagem de modelagem em texto **Mermaid**, integrada diretamente à documentação Markdown. 
*   **Ferramenta escolhida:** Mermaid.js (via VS Code).
*   **Diferenças e Limitações:** A principal vantagem do Mermaid é que ele trata "Diagrama como Código" (Docs-as-Code), permitindo versionamento no GitHub junto com o projeto, ao contrário de imagens estáticas exportadas de ferramentas visuais como Draw.io ou Miro. A limitação é que o Mermaid restringe a liberdade de posicionamento livre (arrastar caixas para onde eu quiser); o algoritmo de renderização decide o layout, o que garante padronização, mas tira o controle artístico refinado. Os modelos refinados já foram apresentados nas seções anteriores (arquivos `1_Como_funciona_Netflix.md` e `2_Como_funciona_Uber.md`).

---

> **Atividade (2):**
> 3. Considere outras plataformas e sistemas populares. Repita os exercícios feitos com a Netflix e Uber para consolidar e exercitar sua capacidade de modelagem com as ferramentas sugeridas. Escolha ao menos uma para este exercício (por exemplo, Spotify, AWS, AirBnB, Google Search, Twitter, TikTok, WhatsApp).

**Resposta:**
**Plataforma Escolhida: AirBnB**

**Entendimento do Modelo Mental:** O AirBnB é um *marketplace* que conecta Anfitriões (pessoas com imóveis disponíveis) e Hóspedes. O sistema funciona como um motor de busca indexado por localidade e datas. A complexidade do modelo mental reside no sistema de confiança (avaliações duplas) e no bloqueio de calendário (garantir que um quarto não seja alugado por duas pessoas no mesmo dia).

**Modelo Refinado (Diagrama de Componentes e Fluxo):**

```mermaid
graph LR
    subgraph Frontend
        H[Hóspede]
        A[Anfitrião]
    end

    subgraph Plataforma AirBnB
        B(Motor de Busca e Filtros)
        C(Gerenciador de Calendario)
        D(Sistema de Pagamentos)
        E(Sistema de Avaliacoes)
    end

    H -->|Pesquisa Destino e Datas| B
    B -->|Verifica Disponibilidade| C
    A -->|Cadastra Imovel e Preco| C
    H -->|Reserva e Paga| D
    D -->|Retem Dinheiro ate o Check-in| D
    D -->|Repassa Pagamento descontando taxa| A
    H -.->|Avalia a Estadia| E
    A -.->|Avalia o Hospede| E
```