# Atividade: Implementando uma Entidade

> **Perguntas 1, 2 e 3:** Implemente uma entidade `Livro` para um sistema de biblioteca; considere que o id é definido pelo código ISBN (validado no construtor); implemente a regra de citação ABNT.

**Resposta:**
Diferente de um *Value Object*, uma **Entidade** possui ciclo de vida e identidade única (neste caso, o ISBN). Se os títulos de dois livros forem iguais, mas os ISBNs forem diferentes, eles são entidades distintas.

```java
import java.util.Objects;

// Value Object para servir de Identidade da Entidade Livro
record Isbn(String codigo) {
    public Isbn {
        if (codigo == null || codigo.isBlank()) {
            throw new IllegalArgumentException("ISBN inválido.");
        }
    }
}

// Entidade Livro
public class Livro {
    private final Isbn id; // Identificador único
    private String titulo;
    private String autorSobrenome;
    private String autorNome;
    private int anoPublicacao;

    public Livro(Isbn id, String titulo, String autorNome, String autorSobrenome, int anoPublicacao) {
        Objects.requireNonNull(id, "O livro deve possuir um ISBN (ID) válido.");
        this.id = id;
        this.titulo = titulo;
        this.autorNome = autorNome;
        this.autorSobrenome = autorSobrenome;
        this.anoPublicacao = anoPublicacao;
    }

    // O ID de uma entidade geralmente não possui setter, pois a identidade não muda.
    public Isbn getId() {
        return id;
    }

    // Regra de Negócio: Gerar citação ABNT
    public String gerarCitacaoAbnt() {
        return String.format("%s, %s. %s. %d.", 
            autorSobrenome.toUpperCase(), 
            autorNome, 
            titulo, 
            anoPublicacao
        );
    }

    // Entidades são comparadas EXCLUSIVAMENTE pelo seu ID.
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Livro livro = (Livro) o;
        return id.equals(livro.id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```