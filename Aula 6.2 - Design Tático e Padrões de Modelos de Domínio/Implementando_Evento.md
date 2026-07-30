# Atividade: Implementando um Evento

> **Perguntas 1 e 2:** Considere o contexto de um sistema de hotel: Implemente um evento representativo para `ReservaConfirmada` (id reserva, cliente, datas, custo). Considere ainda um agregado `Reserva`, contendo funcionalidade para gerar a confirmação.

**Resposta:**
Um **Evento de Domínio (Domain Event)** captura a memória de algo interessante que aconteceu no domínio. O nome do evento deve sempre estar no **passado**.

```java
import java.time.LocalDate;
import java.util.UUID;
import java.math.BigDecimal;
import java.time.LocalDateTime;

// 1. O Evento de Domínio (Imutável, geralmente um Record no Java moderno)
public record ReservaConfirmadaEvent(
    UUID reservaId,
    String nomeCliente,
    LocalDate dataEntrada,
    LocalDate dataSaida,
    BigDecimal custoTotal,
    LocalDateTime ocorridoEm
) {}

// 2. A Raiz de Agregação que gera o evento
public class Reserva {
    private UUID id;
    private String cliente;
    private LocalDate checkIn;
    private LocalDate checkOut;
    private BigDecimal custo;
    private boolean confirmada;

    public Reserva(String cliente, LocalDate checkIn, LocalDate checkOut, BigDecimal custo) {
        this.id = UUID.randomUUID();
        this.cliente = cliente;
        this.checkIn = checkIn;
        this.checkOut = checkOut;
        this.custo = custo;
        this.confirmada = false;
    }

    public ReservaConfirmadaEvent confirmar() {
        if (this.confirmada) {
            throw new IllegalStateException("A reserva já está confirmada.");
        }
        
        this.confirmada = true;
        
        // Retorna (ou publica em um barramento) o evento informando o que aconteceu
        return new ReservaConfirmadaEvent(
            this.id, this.cliente, this.checkIn, this.checkOut, this.custo, LocalDateTime.now()
        );
    }
}
```