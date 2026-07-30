# Atividade: Implementando um Value Object

> **Pergunta 1:** Implemente um CPF como Value Object, considerando a estrutura clássica de classes Java:
> * Garantir que os atributos não sejam alterados após a criação do objeto;
> * Garantir que haja exatamente 11 dígitos.

**Resposta:**
No DDD, um *Value Object* não tem identidade própria, sendo definido apenas pelos seus atributos. Na estrutura clássica do Java, garantimos a imutabilidade usando a palavra-chave `final` na classe e nos atributos.

```java
public final class Cpf {
    private final String numero;

    public Cpf(String numero) {
        if (numero == null || !numero.matches("\\d{11}")) {
            throw new IllegalArgumentException("CPF inválido: deve conter exatamente 11 dígitos numéricos.");
        }
        this.numero = numero;
    }

    public String getNumero() {
        return numero;
    }

    // Value Objects devem SEMPRE sobrescrever equals e hashCode
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Cpf cpf = (Cpf) o;
        return numero.equals(cpf.numero);
    }

    @Override
    public int hashCode() {
        return numero.hashCode();
    }
}
```

---

> **Pergunta 2:** Refaça o exemplo usando o recurso de "record".

**Resposta:**
A partir do Java 14, os `records` reduzem drasticamente o *boilerplate* (código repetitivo) para criar Value Objects, pois já são imutáveis por padrão e implementam `equals` e `hashCode` automaticamente sob o capô.

```java
public record Cpf(String numero) {
    
    // Construtor compacto para validação
    public Cpf {
        if (numero == null || !numero.matches("\\d{11}")) {
            throw new IllegalArgumentException("CPF inválido: deve conter exatamente 11 dígitos numéricos.");
        }
    }
}
```