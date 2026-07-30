# Atividade: Implementando uma Fábrica

> **Perguntas 1 e 2:** Considere o contexto de um Sistema de RH envolvendo a geração de uma folha de pagamento... Implemente uma fábrica capaz de gerar folhas de pagamento, parametrizada pelo funcionário e quantidade de horas trabalhadas, considerando salários, horas extras e impostos.

**Resposta:**
No DDD, **Fábricas (Factories)** são usadas para encapsular o conhecimento necessário para criar objetos complexos ou agregados, tirando essa lógica do construtor da entidade.

```java
import java.math.BigDecimal;
import java.time.YearMonth;

// Fábrica de Domínio
public class FolhaPagamentoFactory {

    private static final BigDecimal VALOR_HORA_EXTRA_MULTIPLICADOR = new BigDecimal("1.5");
    private static final BigDecimal TAXA_IMPOSTO = new BigDecimal("0.20"); // 20% de impostos genéricos

    // O método encapsula a complexidade do cálculo na hora da criação
    public FolhaPagamento criarFolha(Funcionario funcionario, int horasTrabalhadasNoMes, YearMonth competencia) {
        
        int horasBase = 160; // Exemplo de jornada padrão
        BigDecimal salarioBruto = funcionario.getSalarioBase();
        BigDecimal valorHora = salarioBruto.divide(new BigDecimal(horasBase), BigDecimal.ROUND_HALF_UP);
        BigDecimal totalHorasExtras = BigDecimal.ZERO;

        // Lógica complexa embutida na fábrica: cálculo de horas extras
        if (horasTrabalhadasNoMes > horasBase) {
            int horasExtras = horasTrabalhadasNoMes - horasBase;
            totalHorasExtras = valorHora.multiply(VALOR_HORA_EXTRA_MULTIPLICADOR)
                                        .multiply(new BigDecimal(horasExtras));
            salarioBruto = salarioBruto.add(totalHorasExtras);
        }

        // Lógica de dedução de impostos
        BigDecimal impostos = salarioBruto.multiply(TAXA_IMPOSTO);
        BigDecimal salarioLiquido = salarioBruto.subtract(impostos);

        // Finalmente cria a entidade pronta e consistente
        return new FolhaPagamento(
            funcionario.getId(),
            competencia,
            salarioBruto,
            totalHorasExtras,
            impostos,
            salarioLiquido
        );
    }
}
```