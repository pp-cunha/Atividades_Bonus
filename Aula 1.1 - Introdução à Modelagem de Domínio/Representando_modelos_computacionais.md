# Atividade: Representando Modelos Computacionais

> **Pergunta 1:** Considerando um segundo algoritmo de ordenação (ex. Quick Sort), revise o algoritmo e tente explicá-lo usando diferentes perspectivas e representações: 
> 1. Linguagem natural 
> 2. Diagramas livres 
> 3. Pseudo-código ou código 
> 4. Diagrama formal (UML, DFD, ...)

**Resposta:**
*   **1. Linguagem natural:** O algoritmo *Quick Sort* escolhe um elemento da lista de forma arbitrária para ser o "pivô". Em seguida, ele percorre a lista e reorganiza os elementos, jogando todos os números menores que o pivô para o lado esquerdo e os maiores para o lado direito. Ele repete esse processo (recursivamente) para os lados esquerdo e direito de forma isolada, até que a lista inteira esteja ordenada.
*   **2. Diagramas livres:**
    ```text
    Array original: [8, 3, 1, 7, 0, 10, 2] -> Escolhendo o Pivô: 7
    Separando:
    Menores: [3, 1, 0, 2] | Pivô: [7] | Maiores: [8, 10]
    (O processo se repete nos blocos de Menores e Maiores)
    ```
*   **3. Pseudo-código ou código:**
    ```python
    def quicksort(arr):
        if len(arr) <= 1: return arr
        pivot = arr[len(arr) // 2]
        left = [x for x in arr if x < pivot]
        middle = [x for x in arr if x == pivot]
        right = [x for x in arr if x > pivot]
        return quicksort(left) + middle + quicksort(right)
    ```
*   **4. Diagrama formal (UML, Fluxograma):** *(Uma representação teórica de fluxo)* 
    O fluxograma iniciaria com uma condicional `Tamanho do Array > 1?`. Se "Não", retorna o array. Se "Sim", passa para o processo `Selecionar Pivô`, bifurcando para dois laços de repetição que populam os vetores `Esquerda` e `Direita`, terminando com chamadas recursivas ligadas de volta ao início.

---

> **Pergunta 2:** Compare as explicações dadas em cada perspectiva quanto a clareza e facilidade de entendimento, tipo de público alvo, curva de aprendizado necessária para criar e compreender, recursos disponíveis para representação e contexto de aplicação (quando seria utilizada?).

**Resposta:**

| Perspectiva | Clareza e Entendimento | Público-Alvo | Curva de Aprendizado | Contexto de Aplicação (Quando usar?) |
| :--- | :--- | :--- | :--- | :--- |
| **Linguagem Natural** | Alta para entender a "ideia", mas baixa para os detalhes lógicos. | Leigos, Área de Negócios, Devs iniciantes. | Muito Baixa (Requer apenas saber ler/falar). | Explicar o conceito de forma rápida em uma reunião ou e-mail. |
| **Diagrama Livre** | Muito alta e bastante visual. | Estudantes, Professores, Equipe de Devs. | Baixa. | Aulas, explicações na lousa durante *brainstormings* de arquitetura. |
| **Código** | Exata e determinística, mas exige conhecimento de sintaxe. | Desenvolvedores. | Alta (requer saber programar e entender recursividade). | Implementação real do software no dia a dia. |
| **Diagrama Formal** | Padronizada, regras estritas. Visual, mas rígida. | Arquitetos de Software, Devs Sêniores. | Média/Alta (requer saber notação UML/Fluxograma). | Documentação técnica oficial e definitiva de um sistema complexo. |