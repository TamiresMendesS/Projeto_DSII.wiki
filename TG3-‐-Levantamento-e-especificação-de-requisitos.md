## Levantamento de requisitos;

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

* Utilizar o sistema requer autenticação do usuário.****
* Mensalmente o sistema deve solicitar a confirmação de usuário por meio de um código via email ou sms.
* O sistema deve ser capaz de notar caso o usuário erre a senha de login inúmeras vezes e notificar o usuário por sms ou email.
* Para usuários vendedores, o login deve fornecer um campo para introduzir seu código de vendedor.

**Usabilidade**

Fatores Humanos/Acessibilidade

* O sistema deve fornecer acessibilidade para pessoas com sensibilidade à luz, sendo possível utilizar um tema noturno caso necessário.

Deve-se priorizar a velocidade para realizar operações e garantir que o processamento de compras seja isento de erros, uma vez que os produtos serão disponibilizados por vendedores individuais e não por fornecedores. Dessa forma, caso exista apenas uma unidade de um livro específico desejado pelo usuário, ele possa comprar de forma rápida e sentir uma experiência positiva da plataforma.

**Confiabilidade**

Facilidade na recuperação

* O sistema deve ser capaz de notificar quais eram os itens gravados ao carrinho, caso ocorra uma falha no uso de um serviço externo.

**Desempenho**

O sistema deve responder de forma rápida à interações realizadas pelo usuário, bem como seu processamento. A intenção é que o sistema possa contabilizar pagamentos realizados em menos de 1 minuto, e atualizar e redirecionar telas em pelo menos 1 segundo.

**Manutenibilidade**

O sistema deve ser supervisionado mensalmente para manutenções preventivas, preservando a segurança de dados, além de manter seu pleno funcionamento.

**Funcionalidade**

_Requisitos funcionais_