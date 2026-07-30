# Atividade: Implementando um Serviço

> **Perguntas 1 e 2:** Considere o contexto de um sistema de bibliotecas e implemente um `ServicoEmprestimo` que utiliza `Livro`, `Usuario` e `Emprestimo` para efetuar a operação `emprestarLivro`.
> * Um livro só pode ser emprestado se estiver disponível.
> * O usuário deve estar em situação regular.
> * A data de devolução depende do tipo de usuário.
> * Exceções devem ser lançadas para regras quebradas.

**Resposta:**
No DDD, usamos um **Serviço de Domínio (Domain Service)** quando uma operação de negócio envolve múltiplas entidades e não pertence naturalmente a apenas uma delas.

```java
import java.time.LocalDate;

// 1. Serviço de Domínio
public class ServicoEmprestimo {

    public Emprestimo emprestarLivro(Livro livro, Usuario usuario) {
        // Validação 1: O usuário deve estar em situação regular
        if (!usuario.isRegular()) {
            throw new IllegalStateException("Usuário possui pendências e não pode realizar empréstimos.");
        }

        // Validação 2: O livro só pode ser emprestado se estiver disponível
        if (!livro.isDisponivel()) {
            throw new IllegalStateException("O livro selecionado não está disponível para empréstimo.");
        }

        // Regra de Negócio: Calcular data de devolução baseado no tipo de usuário
        int diasParaDevolucao = usuario.getTipo() == TipoUsuario.PROFESSOR ? 30 : 15;
        LocalDate dataDevolucao = LocalDate.now().plusDays(diasParaDevolucao);

        // Orquestrando a mudança de estado
        livro.marcarComoEmprestado();
        
        return new Emprestimo(livro, usuario, LocalDate.now(), dataDevolucao);
    }
}
```