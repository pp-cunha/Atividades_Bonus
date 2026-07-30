# Atividade: Mais sobre Repositório

> **Pergunta 1:** Implemente `ProdutoRepositorio`: Interface com `buscarPorFaixaDePreco`. Implementação 1: Hibernate com `@NamedQuery`. Implementação 2: Arquivo serializado.

**Resposta:**
Este exemplo prova o poder do padrão Repository: o domínio não muda, mas a tecnologia por trás da persistência pode ser trocada sem quebrar as regras de negócio.

**1. A Interface no Domínio:**
```java
import java.math.BigDecimal;
import java.util.List;

public interface ProdutoRepositorio {
    List<Produto> buscarPorFaixaDePreco(BigDecimal min, BigDecimal max);
}
```

**2. Implementação 1 (JPA/Hibernate com `@NamedQuery`):**
```java
// Na entidade Produto (Mapeamento JPA)
// @Entity
// @NamedQuery(name = "Produto.porFaixaDePreco", query = "SELECT p FROM Produto p WHERE p.preco BETWEEN :min AND :max")
// public class Produto { ... }

import javax.persistence.EntityManager;
import java.math.BigDecimal;
import java.util.List;

public class ProdutoRepositorioHibernate implements ProdutoRepositorio {
    private EntityManager em;

    public ProdutoRepositorioHibernate(EntityManager em) { this.em = em; }

    @Override
    public List<Produto> buscarPorFaixaDePreco(BigDecimal min, BigDecimal max) {
        return em.createNamedQuery("Produto.porFaixaDePreco", Produto.class)
                 .setParameter("min", min)
                 .setParameter("max", max)
                 .getResultList();
    }
}
```

**3. Implementação 2 (Persistência em Arquivo via Serialização Java):**
```java
import java.io.*;
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

public class ProdutoRepositorioArquivo implements ProdutoRepositorio {
    private final String caminhoArquivo;

    public ProdutoRepositorioArquivo(String caminhoArquivo) {
        this.caminhoArquivo = caminhoArquivo;
    }

    @Override
    public List<Produto> buscarPorFaixaDePreco(BigDecimal min, BigDecimal max) {
        List<Produto> todosProdutos = lerDoArquivo();
        
        // Filtra em memória usando Java Streams
        return todosProdutos.stream()
                .filter(p -> p.getPreco().compareTo(min) >= 0 && p.getPreco().compareTo(max) <= 0)
                .collect(Collectors.toList());
    }

    @SuppressWarnings("unchecked")
    private List<Produto> lerDoArquivo() {
        File file = new File(caminhoArquivo);
        if (!file.exists()) return new ArrayList<>();

        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(file))) {
            return (List<Produto>) ois.readObject();
        } catch (IOException | ClassNotFoundException e) {
            throw new RuntimeException("Falha ao recuperar produtos serializados.", e);
        }
    }
}
```