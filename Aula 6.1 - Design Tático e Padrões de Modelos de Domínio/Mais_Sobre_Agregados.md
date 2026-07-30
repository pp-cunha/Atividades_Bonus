# Atividade: Mais sobre Agregados

> **Pergunta 1:** Implemente um agregado para um sistema bancário onde: Raiz é ContaBancária; Invariante é o saldo nunca ser negativo; Métodos depositar() e sacar() (validando saldo).

**Resposta:**
```java
import java.util.UUID;

public class ContaBancaria {
    private final UUID numeroConta; // Identidade da Raiz
    private double saldo;           // Estado a ser protegido

    public ContaBancaria(UUID numeroConta) {
        this.numeroConta = numeroConta;
        this.saldo = 0.0;
    }

    public void depositar(double valor) {
        if (valor <= 0) throw new IllegalArgumentException("Depósito deve ser maior que zero.");
        this.saldo += valor;
    }

    public void sacar(double valor) {
        // Proteção da Invariante (Regra de Negócio)
        if (this.saldo - valor < 0) {
            throw new IllegalStateException("Saldo insuficiente. O saldo não pode ficar negativo.");
        }
        this.saldo -= valor;
    }

    public double getSaldo() { return saldo; }
}
```

---

> **Pergunta 2:** Implemente um agregado para um sistema de bibliotecas onde: Raiz é `Biblioteca`; Entidade interna é `Livro` (não pode ser emprestado diretamente, só pela raiz); Value Object: `ISBN`.

**Resposta:**
O conceito-chave aqui é que objetos de fora do agregado **NÃO podem chamar métodos da entidade interna diretamente**. Tudo deve passar pela Raiz de Agregação (`Biblioteca`).

```java
import java.util.HashMap;
import java.util.Map;

// Value Object (Identificador)
record Isbn(String codigo) {}

// Entidade Interna
class Livro {
    private final Isbn isbn;
    private boolean emprestado;

    Livro(Isbn isbn) {
        this.isbn = isbn;
        this.emprestado = false;
    }

    // Método restrito (package-private). Só a raiz (Biblioteca) deve chamar.
    void marcarComoEmprestado() {
        if (emprestado) throw new IllegalStateException("O livro já está emprestado.");
        this.emprestado = true;
    }
}

// Raiz de Agregação (Aggregate Root)
public class Biblioteca {
    private final String idFilial;
    private final Map<Isbn, Livro> acervo;

    public Biblioteca(String idFilial) {
        this.idFilial = idFilial;
        this.acervo = new HashMap<>();
    }

    public void registrarLivro(Isbn isbn) {
        acervo.put(isbn, new Livro(isbn));
    }

    // Agregado controla o comportamento da entidade interna
    public void emprestarLivro(Isbn isbn) {
        Livro livro = acervo.get(isbn);
        if (livro == null) {
            throw new IllegalArgumentException("Livro não pertence a esta biblioteca.");
        }
        // Chamada intermediada pela Raiz
        livro.marcarComoEmprestado(); 
    }
}
```