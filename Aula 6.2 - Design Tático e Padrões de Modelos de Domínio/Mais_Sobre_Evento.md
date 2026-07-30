# Atividade: Mais sobre Evento

> **Pergunta 1:** Implemente um evento `EstoqueAbaixoDoMinimo`:
> * Dados: produtoId, quantidadeAtual, quantidadeMinima.
> * Regra: Disparar apenas quando: quantidadeAtual < quantidadeMinima.

**Resposta:**
Este padrão é muito útil para disparar e-mails para o setor de compras ou realizar pedidos automáticos sem acoplar a entidade a um serviço de e-mail.

```java
import java.time.LocalDateTime;
import java.util.UUID;
import java.util.Optional;

// 1. Evento de Domínio
public record EstoqueAbaixoDoMinimoEvent(
    UUID produtoId,
    int quantidadeAtual,
    int quantidadeMinima,
    LocalDateTime ocorridoEm
) {}

// 2. Entidade EstoqueProduto
public class ProdutoEstoque {
    private final UUID produtoId;
    private int quantidadeAtual;
    private final int quantidadeMinima;

    public ProdutoEstoque(UUID produtoId, int quantidadeInicial, int quantidadeMinima) {
        this.produtoId = produtoId;
        this.quantidadeAtual = quantidadeInicial;
        this.quantidadeMinima = quantidadeMinima;
    }

    // Método retorna um Optional contendo o evento apenas se a regra for atingida
    public Optional<EstoqueAbaixoDoMinimoEvent> retirarEstoque(int quantidade) {
        if (quantidadeAtual < quantidade) {
            throw new IllegalArgumentException("Estoque insuficiente para retirada.");
        }

        this.quantidadeAtual -= quantidade;

        // Regra do Evento: Disparar apenas se ficou menor que o mínimo
        if (this.quantidadeAtual < this.quantidadeMinima) {
            EstoqueAbaixoDoMinimoEvent evento = new EstoqueAbaixoDoMinimoEvent(
                this.produtoId, 
                this.quantidadeAtual, 
                this.quantidadeMinima, 
                LocalDateTime.now()
            );
            return Optional.of(evento);
        }

        return Optional.empty();
    }
}
```