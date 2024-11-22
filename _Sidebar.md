# TG6 - Descrição da arquitetura do sistema

## Diagrama de Pacotes
![DS](https://github.com/user-attachments/assets/b53e20df-fe7e-4f52-9aeb-12e8fb096fbe)

* Interface Usuário: Gerencia ações como autenticação, consulta de catálogo e manipulação do carrinho.
* Autenticador: Realiza a validação de credenciais e gerencia sessões de usuário.
* Gerenciador Catálogo: Responsável por listar, buscar e verificar disponibilidade de livros.
* Gerenciador Carrinho: Controla os itens selecionados pelo usuário.
* Gerenciador Venda: Gerencia o processo de criação de pedidos e transações financeiras.
* Pagamento: Processa e valida as transações financeiras.
* Gerenciador Retirada: Define e gerencia os pontos de retirada para os livros.
* SGBD: Banco de dados que persiste e consulta informações do sistema.

### Arquitetura em Camadas
As camadas são:
* Apresentação: Responsável pela interação direta com o usuário.
* Lógica de Negócio: Processa as regras do sistema e coordena as ações.
* Infraestrutura: Gerencia persistência de dados e comunicação com serviços externos



