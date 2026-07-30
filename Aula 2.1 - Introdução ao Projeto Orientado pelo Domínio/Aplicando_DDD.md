# Atividade: Aplicando DDD (1 e 2)

> **Perguntas 1, 2, 3 e 4:** Serviço de **Transporte de Passageiros** (Ex: Uber)

**Resposta:**
1. **Elementos do Domínio Central (Core):** Roteamento Dinâmico (GPS), Algoritmo de *Matchmaking* (ligar Motorista disponível ao Passageiro) e Precificação Dinâmica (Cálculo de tarifa).
2. **Outros Domínios (Relacionados):** Domínio de Pagamentos, Domínio de Identidade (Cadastro/Autenticação), Domínio de Avaliação (Rating), Domínio de Suporte ao Cliente.
3. **Ligações (Integração):** O algoritmo de *Match* (Core) precisa se comunicar com o Domínio de Identidade para ler a foto e o nome do passageiro e enviá-los ao motorista. Ao finalizar a rota (Core), um evento é disparado para o Domínio de Pagamentos efetuar a cobrança no cartão.
4. **Termos Comuns Distintos (Ambiguidade):** O termo **"Corrida"**. 
   * No Domínio de Roteamento, a "Corrida" é um trajeto em um mapa (coordenadas e tempo). 
   * No Domínio de Pagamento, a "Corrida" é uma fatura de R$ 35,00. 
   * No Domínio de Avaliação, a "Corrida" é um registro de satisfação (Ex: 4 de 5 estrelas).

---

> **Pergunta 5:** Repita o exercício, considerando um sistema de **Entregas de Comida**.

**Resposta:**
**Caso de Aplicação: Entregas de Comida (Ex: iFood)**

1. **Elementos do Domínio Central:** Gestão de Transição de Status do Pedido (Lifecycle), Motor de Roteamento Logístico do Entregador.
2. **Outros Domínios:** Catálogo de Cardápio (Restaurantes), Sistema Financeiro (Pagamento do cliente e repasse para o restaurante e entregador), CRM/Marketing (Cupons).
3. **Ligações:** O "Carrinho" (Core) se liga ao "Catálogo" para validar se o prato ainda existe e buscar o preço atualizado. Quando o pedido atinge o status "Entregue" (Core), liga-se ao "Financeiro" para liberar o repasse.
4. **Termos Comuns Distintos:** O termo **"Pedido"**.
   * No Domínio do Restaurante, o "Pedido" é a receita a ser feita na cozinha (Ex: 2 Hambúrgueres sem cebola).
   * No Domínio de Logística, o "Pedido" é um pacote físico com peso, tamanho e um endereço de entrega final, independente do que há dentro.
   * No Domínio Financeiro, o "Pedido" é a transação do cartão de crédito.