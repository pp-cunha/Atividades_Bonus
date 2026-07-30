# Atividade: Mais sobre Entidades

> **Pergunta 1:** Implemente uma entidade `ReservaHotel` com: Identidade (UUID) e Regra (Não pode ser cancelada após check-in).

**Resposta:**
Entidades são responsáveis por proteger suas próprias regras de negócio e transições de estado.

```java
import java.util.UUID;

public class ReservaHotel {
    private final UUID id;
    private boolean checkInRealizado;
    private boolean cancelada;

    public ReservaHotel() {
        this.id = UUID.randomUUID(); // Identidade gerada na criação
        this.checkInRealizado = false;
        this.cancelada = false;
    }

    public void realizarCheckIn() {
        if (cancelada) throw new IllegalStateException("Reserva já foi cancelada.");
        this.checkInRealizado = true;
    }

    public void cancelar() {
        // Regra de Negócio (Invariante da Entidade) protegida
        if (checkInRealizado) {
            throw new IllegalStateException("A reserva não pode ser cancelada após o check-in.");
        }
        this.cancelada = true;
    }

    public UUID getId() { return id; }
}
```

---

> **Pergunta 2:** No contexto de publicações acadêmicas... faça uma análise sobre os códigos ISBN, ISSN e DOI. Como eles poderiam ser utilizados na implementação de diferentes entidades? Dê exemplos práticos.

**Resposta:**
No DDD, strings genéricas (como `String id`) são desencorajadas. O ideal é usar **Value Objects como Identificadores** (padrão *Strongly Typed ID*). ISBN, ISSN e DOI são perfeitos para isso, pois cada um possui regras de formatação distintas no mundo real.

*   **ISBN (International Standard Book Number):** Identifica monografias e livros físicos/digitais de forma única. 
    *   *Uso Prático:* Serviria como o ID da entidade `Livro` ou `Ebook`.
*   **ISSN (International Standard Serial Number):** Identifica publicações em série (revistas, periódicos).
    *   *Uso Prático:* Serviria como ID da entidade `RevistaCientifica`. Se a revista muda de título, ela ganha um novo ISSN.
*   **DOI (Digital Object Identifier):** Identifica um documento digital permanente na web (geralmente artigos).
    *   *Uso Prático:* Serviria como ID da entidade `ArtigoAcademico`. Diferente da URL, o DOI nunca "quebra", garantindo integridade referencial.

Exemplo de implementação:
```java
// VOs de Identidade
record DOI(String prefixo, String sufixo) { /* validações */ }

// Entidade usando o VO de Identidade
class ArtigoAcademico {
    private final DOI id;
    private String titulo;
    
    public ArtigoAcademico(DOI id, String titulo) {
        this.id = id;
        this.titulo = titulo;
    }
}
```