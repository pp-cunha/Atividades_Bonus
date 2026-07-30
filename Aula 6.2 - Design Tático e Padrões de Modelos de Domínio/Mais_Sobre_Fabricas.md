# Atividade: Mais sobre Fábricas

> **Pergunta 1:** Implemente uma `NotaFiscalFabrica` considerando: Validação: Itens não podem ser vazios. Calcule impostos automaticamente.

**Resposta:**
Uma fábrica deve garantir que o objeto gerado não possa ser criado em um estado inválido. Se as regras forem violadas, a fábrica lança uma exceção antes mesmo de invocar o `new`.

```java
import java.math.BigDecimal;
import java.util.List;

public class NotaFiscalFactory {

    private static final BigDecimal ALIQUOTA_IMPOSTO_PRODUTOS = new BigDecimal("0.18"); // Exemplo ICMS

    public NotaFiscal gerarNota(Cliente cliente, List<ItemVenda> itens) {
        
        // 1. Validação restrita da Fábrica
        if (itens == null || itens.isEmpty()) {
            throw new IllegalArgumentException("A Nota Fiscal não pode ser gerada sem itens.");
        }

        if (cliente == null) {
            throw new IllegalArgumentException("Cliente é obrigatório para gerar Nota Fiscal.");
        }

        // 2. Cálculos automáticos internos (esconde a complexidade do Agregado)
        BigDecimal valorTotalProdutos = BigDecimal.ZERO;
        
        for (ItemVenda item : itens) {
            valorTotalProdutos = valorTotalProdutos.add(item.getSubTotal());
        }

        BigDecimal valorImposto = valorTotalProdutos.multiply(ALIQUOTA_IMPOSTO_PRODUTOS);
        BigDecimal valorFinal = valorTotalProdutos.add(valorImposto);

        // 3. Montagem do Agregado
        return new NotaFiscal(
            cliente,
            itens,
            valorTotalProdutos,
            valorImposto,
            valorFinal
        );
    }
}
```