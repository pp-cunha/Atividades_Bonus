# Atividade: Mais sobre serviços

> **Pergunta 1:** Implemente um serviço de `ConversorMoeda` capaz de realizar conversão de valores entre diferentes moedas, baseado em diferentes taxas de câmbio.

**Resposta:**
Como as taxas de câmbio geralmente vêm de uma API externa (como o Banco Central), no DDD modelamos isso como uma interface de serviço que será implementada na camada de infraestrutura.

```java
import java.math.BigDecimal;

public interface ConversorMoeda {
    BigDecimal converter(BigDecimal valor, String moedaOrigem, String moedaDestino);
}

// Exemplo de uso em um Serviço de Domínio (Injeção de Dependência)
public class ServicoPagamentoInternacional {
    private final ConversorMoeda conversor;

    public ServicoPagamentoInternacional(ConversorMoeda conversor) {
        this.conversor = conversor;
    }

    public void processar(BigDecimal valorEmReal) {
        BigDecimal valorEmDolar = conversor.converter(valorEmReal, "BRL", "USD");
        // lógica de pagamento...
    }
}
```

---

> **Pergunta 2:** Implemente um serviço de `AnaliseCredito` que avalia se um empréstimo deve ser concedido a um cliente, considerando seu histórico de compras, dívidas ativas, salário e valor do empréstimo.

**Resposta:**
Um serviço de domínio perfeito para centralizar regras de negócio complexas.

```java
import java.math.BigDecimal;

public class ServicoAnaliseCredito {

    public boolean aprovarEmprestimo(Cliente cliente, BigDecimal valorSolicitado) {
        // Regra 1: Rejeitar se houver dívida ativa
        if (cliente.temDividaAtiva()) {
            return false;
        }

        // Regra 2: A parcela estimada não pode comprometer mais de 30% do salário
        // (Cálculo simplificado)
        BigDecimal limiteComprometimento = cliente.getSalario().multiply(new BigDecimal("0.30"));
        BigDecimal parcelaEstimada = valorSolicitado.divide(new BigDecimal("12"), BigDecimal.ROUND_HALF_UP);
        
        if (parcelaEstimada.compareTo(limiteComprometimento) > 0) {
            return false;
        }

        // Regra 3: Histórico de compras deve ser considerado como "BOM"
        if (cliente.getScoreCompras() < 700) {
            return false;
        }

        return true;
    }
}
```