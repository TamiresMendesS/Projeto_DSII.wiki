## Levantamento de requisitos;

___Coleta colaborativa.___

**Adicionar Carrinho e Visualizar Catálogo:**

1. O usuário pode realizar o login no sistema com o objetivo de comprar ou alugar livros.
2. O usuário deve visualizar um catálogo com diversos livros disponíveis para venda ou aluguel.
3. O usuário pode buscar, por meio de uma barra de pesquisa, um livro específico pelo título ou palavras chaves.
4. O retorno da busca não pode demorar mais que 1 segundo e deve indicar o livro que se aproxima com o que está sendo digitado, filtrando aos poucos.
5. O usuário pode ser capaz de selecionar o livro que deseja, adicionar ou remover do carrinho. 
6. O usuário pode ser capaz de finalizar a compra ou a cancelar.
7. O usuário pode escolher sair do carrinho por um tempo, e voltar ao catálogo caso deseje adicionar mais de um livro.
8. O carrinho deve salvar os livros escolhidos, até que o usuário escolha prosseguir ou não com a compra.
9. Ao retornar ao carrinho, ele deve mostrar os livros que já estão salvos, além de seus preços e quantidades.
10. O carrinho deve permitir alteração de itens individuais, como remover apenas um livro e permanecer com os outros, sem que toda a seleção seja modificada.

**Realizar Pagamento:**

1. Ao prosseguir para a finalização da compra, o usuário deve escolher um método de pagamento.
2. Em retorno, o sistema deve fornecer os métodos de pagamento disponíveis.
3. O sistema deve fornecer uma opção para revisar os dados de contato antes de sua finalização.
4. O cliente pode optar por revisar os dados, sendo redirecionado para uma lista editável com suas informações de contato.
5. Caso modificado, o sistema deve atualizar a lista de contatos.
6. A geração de fatura não pode demorar mais que 1 segundo.
7. O usuário deve ser redirecionado de volta ao catálogo, uma vez que sua compra foi encerrada.

## Especificação de requisitos;

**Introdução**

Aqui serão contabilizados todos os requisitos do sistema que não foram documentados nos casos de uso.

**Segurança**

* O sistema deve exigir autenticação de todos os usuários para acessar qualquer funcionalidade.
* As senhas dos usuários devem ser atualizadas a cada 60 dias.
* Mensalmente o sistema deve solicitar a confirmação de usuário por meio de um código via email ou sms.
* O sistema deve ser capaz de notar caso o usuário erre a senha de login inúmeras vezes e notificar o usuário por sms ou email.
* Para usuários vendedores, o login deve fornecer um campo para introduzir seu código de vendedor.

**Usabilidade**

Fatores Humanos/Acessibilidade

* O sistema deve fornecer acessibilidade para pessoas com sensibilidade à luz, sendo possível utilizar um tema noturno caso necessário.
* A interface deve ser adaptável tanto para dispositivos móveis quanto para desktop.
* Deve haver feedback sonoro para alertas críticos ou notificações de erro.

Deve-se priorizar a velocidade para realizar operações e garantir que o processamento de compras seja isento de erros, uma vez que os produtos serão disponibilizados por vendedores individuais e não por fornecedores. Dessa forma, caso exista apenas uma unidade de um livro específico desejado pelo usuário, ele possa comprar de forma rápida e sentir uma experiência positiva da plataforma.

**Confiabilidade**

Facilidade na recuperação

* O sistema deve ser capaz de funcionar em modo offline temporário, armazenando itens no carrinho e sincronizando-os quando a conexão for reestabelecida.
* Em caso de falhas no sistema de pagamento, o sistema deve permitir ao cliente concluir a reserva e retomar o pagamento posteriormente.

**Desempenho**

* O tempo para processamento de pagamentos não deve exceder 30 segundos.
* O sistema deve responder de forma rápida à interações realizadas pelo usuário. A intenção é que o sistema possa atualizar e redirecionar telas em, no máximo, 1 segundo.
* O sistema deve ser escalável para suportar até 10.000 usuários simultâneos, sem comprometer a performance.

**Manutenibilidade**

O sistema deve ser supervisionado mensalmente para manutenções preventivas, preservando a segurança de dados, além de manter seu pleno funcionamento.

**Funcionalidade**
 ___Requisitos Funcionais:___

**CdU 1: Adicionar Livros ao Carrinho**
* O cliente seleciona um livro no catálogo;
* O sistema exibe os detalhes do livro;
* O cliente confirma a adição do livro ao carrinho;
* O sistema atualiza o carrinho com o livro selecionado.

**CdU 2: Realizar Pagamento**
* O cliente acessa a opção de pagamento na sua área de reservas;
* O sistema exibe o valor a ser pago;
* O cliente seleciona o método de pagamento;
* O sistema processa o pagamento e exibe uma confirmação;
* O cliente recebe uma notificação de pagamento realizado.

**CdU 3: Reservar Livro**
* O cliente acessa o catálogo de livros disponíveis;
* O cliente seleciona o livro que deseja reservar;
* O sistema verifica a disponibilidade do livro;
* O cliente confirma a reserva;
* O sistema gera uma confirmação de reserva e envia um e-mail para o cliente.

### Regras de Negócio.

Limite de Reservas: Um cliente só pode reservar até 5 livros por vez.

Período de Reserva: As reservas são válidas por até 7 dias. Caso o cliente não retire o livro, a reserva é cancelada automaticamente.

Política de Devolução: O cliente pode cancelar a reserva de um livro sem custo até 24 horas antes da data marcada para retirada.

Disponibilidade de Livros: O sistema deve manter um controle rigoroso da quantidade de livros disponíveis em estoque. Livros indisponíveis devem ser removidos do catálogo temporariamente.

Descontos para Aluguel: Clientes que realizarem mais de 3 reservas por mês ganham um desconto de 10% no valor do aluguel.

Gerenciamento de Multas: O sistema deve calcular automaticamente as multas por atraso na devolução dos livros alugados e incluí-las no próximo pagamento do cliente.