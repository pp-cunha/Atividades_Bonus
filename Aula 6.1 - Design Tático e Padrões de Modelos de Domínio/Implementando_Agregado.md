# Atividade: Implementando um Agregado

> **Perguntas 1 e 2:** Implemente um agregado para o contexto de um sistema de reserva de passagens, considerando elementos como Reserva, Voo, Passageiro. Garanta que a reserva de um passageiro só pode ser confirmada se o voo não estiver lotado.

**Resposta:**
Um **Agregado** (*Aggregate*) é um cluster de objetos de domínio que tratamos como uma unidade única. Todo Agregado tem uma **Raiz de Agregação (Aggregate Root)**. Neste caso, a Raiz é a entidade `Voo`, pois é ela quem detém a regra de limite de lotação, controlando a criação de entidades internas (`Reserva`).

```java
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

// 1. Value Object
record Passageiro(String nome, String documento) {}

// 2. Entidade Interna do Agregado
class Reserva {
    private final UUID id;
    private final Passageiro passageiro;

    // Construtor restrito (pacote) para que só o Voo possa criar
    Reserva(Passageiro passageiro) {
        this.id = UUID.randomUUID();
        this.passageiro = passageiro;
    }
    public UUID getId() { return id; }
}

// 3. Raiz de Agregação (Aggregate Root)
public class Voo {
    private final String codigoVoo;
    private final int capacidadeMaxima;
    private final List<Reserva> reservasConfirmadas;

    public Voo(String codigoVoo, int capacidadeMaxima) {
        this.codigoVoo = codigoVoo;
        this.capacidadeMaxima = capacidadeMaxima;
        this.reservasConfirmadas = new ArrayList<>();
    }

    // Método de negócio que protege a regra de lotação (Invariante)
    public Reserva confirmarReserva(Passageiro passageiro) {
        if (reservasConfirmadas.size() >= capacidadeMaxima) {
            throw new IllegalStateException("Voo lotado. Não é possível confirmar a reserva.");
        }
        
        Reserva novaReserva = new Reserva(passageiro);
        reservasConfirmadas.add(novaReserva);
        
        return novaReserva; // Retorna a entidade criada
    }
}
```