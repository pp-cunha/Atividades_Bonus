# Atividade: Mais sobre Objetos de Valor

> **Pergunta 1:** Implemente CoordenadaGPS (com latitude/longitude) que valide valores no intervalo (-90 a +90 para latitude e longitude de 0 a 180) e implemente `distanceTo`.

**Resposta:**
```java
public record CoordenadaGPS(double latitude, double longitude) {
    public CoordenadaGPS {
        if (latitude < -90.0 || latitude > 90.0) {
            throw new IllegalArgumentException("Latitude deve estar entre -90 e 90.");
        }
        // Seguindo a restrição exata do enunciado (0 a 180)
        if (longitude < 0.0 || longitude > 180.0) {
            throw new IllegalArgumentException("Longitude deve estar entre 0 e 180.");
        }
    }

    public double distanceTo(CoordenadaGPS outra) {
        // Cálculo simplificado de distância (Teorema de Pitágoras para exemplo plano)
        // Em um cenário real, usaria-se a Fórmula de Haversine.
        double dLat = this.latitude - outra.latitude;
        double dLon = this.longitude - outra.longitude;
        return Math.sqrt((dLat * dLat) + (dLon * dLon));
    }
}
```

---

> **Pergunta 2:** Criar um Value Object Senha que exija no mínimo 8 caracteres e armazena apenas o hash da senha.

**Resposta:**
```java
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;

public final class Senha {
    private final String hash;

    public Senha(String senhaTextoPlano) {
        if (senhaTextoPlano == null || senhaTextoPlano.length() < 8) {
            throw new IllegalArgumentException("A senha deve ter no mínimo 8 caracteres.");
        }
        this.hash = gerarHash(senhaTextoPlano);
    }

    private String gerarHash(String texto) {
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            byte[] bytes = md.digest(texto.getBytes());
            StringBuilder sb = new StringBuilder();
            for (byte b : bytes) sb.append(String.format("%02x", b));
            return sb.toString();
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("Erro ao gerar hash", e);
        }
    }

    public String getHash() { return hash; }
}
```

---

> **Pergunta 3:** Crie um Value Object para E-mail...

**Resposta:**
```java
public record Email(String endereco) {
    public Email {
        // Regex validando: presença do "@", letras, números, ponto e sublinhado.
        if (endereco == null || !endereco.matches("^[a-zA-Z0-9._]+@[a-zA-Z0-9._]+$")) {
            throw new IllegalArgumentException("E-mail com formato inválido.");
        }
    }
}
```

---

> **Pergunta 4:** Implemente um Value Object Temperatura...

**Resposta:**
```java
public record Temperatura(double celsius) {
    public Temperatura {
        if (celsius < -273.15) {
            throw new IllegalArgumentException("A temperatura não pode ser inferior ao zero absoluto (-273.15°C).");
        }
    }

    public double toFahrenheit() {
        return (celsius * 9/5) + 32;
    }
}
```