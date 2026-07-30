# Atividade: Implementando um Repositório

> **Perguntas 1 e 2:** Considere o contexto de um Sistema Bancário contendo um agregado para `ContaBancaria`. Apresente a implementação de `ContaBancariaRepositorio` acompanhada de uma implementação de persistência usando Hibernate... com destaque para uma operação de busca para contas com saldo negativo.

**Resposta:**
O padrão **Repository** age como uma coleção de entidades em memória (do ponto de vista do domínio). O domínio cria a interface, e a camada de Infraestrutura a implementa (Inversão de Dependência).

```java
import java.util.List;
import java.util.UUID;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;

// 1. INTERFACE NO DOMÍNIO (Domain Layer)
public interface ContaBancariaRepositorio {
    void salvar(ContaBancaria conta);
    ContaBancaria buscarPorId(UUID id);
    List<ContaBancaria> buscarContasComSaldoNegativo();
}

// 2. IMPLEMENTAÇÃO NA INFRAESTRUTURA (Infrastructure Layer - JPA/Hibernate)
public class ContaBancariaRepositorioHibernate implements ContaBancariaRepositorio {

    @PersistenceContext
    private EntityManager entityManager;

    @Override
    public void salvar(ContaBancaria conta) {
        entityManager.persist(conta);
    }

    @Override
    public ContaBancaria buscarPorId(UUID id) {
        return entityManager.find(ContaBancaria.class, id);
    }

    // Implementação da busca especializada requisitada
    @Override
    public List<ContaBancaria> buscarContasComSaldoNegativo() {
        String jpql = "SELECT c FROM ContaBancaria c WHERE c.saldo < 0";
        
        return entityManager.createQuery(jpql, ContaBancaria.class)
                            .getResultList();
    }
}
```