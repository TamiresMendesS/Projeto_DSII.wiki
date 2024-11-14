# Diagrama de componentes:
![image](https://github.com/user-attachments/assets/f3e53270-1ae2-4228-804a-bf6e349ce541)

**Interface Usuário - Autenticador**
* A Interface Usuário precisa validar as credenciais do usuário antes de permitir acesso ao sistema. O Autenticador fornece os serviços de autenticação e autorização.

**Interface Usuário - Gerenciador Catálogo**
* A Interface Usuário precisa exibir os livros disponíveis para o usuário. O Gerenciador Catálogo fornece os serviços de busca e listagem de livros.

**Interface Usuário - Gerenciador Carrinho**
* A Interface Usuário precisa possibilitar que o usuário armazene temporariamente os livros selecionados antes de finalizar a compra/aluguel. O Gerenciador Carrinho fornece os serviços de adição, remoção e listagem de itens no carrinho, mantendo o estado da seleção do usuário até que ele decida finalizar ou cancelar o processo.

**Gerenciador Carrinho - Gerenciador Venda**
* Quando o usuário finaliza o carrinho, é necessário criar um pedido de venda. O Gerenciador Venda fornece os serviços para processar novos pedidos.

**Gerenciador Venda - Pagamento**
* Após criar o pedido, é necessário processar o pagamento. O componente Pagamento fornece os serviços para processar transações financeiras.

**Gerenciador Venda - Gerenciador Retirada**
* Após confirmação do pagamento, é necessário gerenciar a retirada do livro. O Gerenciador Retirada fornece os serviços para definir e controlar pontos de retirada.

**Gerenciador Retirada - SGBD**
* O Gerenciador Retirada precisa registrar e consultar informações sobre locais de retirada e status das entregas. O SGBD fornece serviços para persistir estas informações.

**Autenticador - SGBD**
* O Autenticador precisa verificar e armazenar dados dos usuários. O SGBD fornece serviços de persistência e consulta de dados.

**Gerenciador Catálogo - SGBD**
* O Gerenciador Catálogo precisa acessar e atualizar informações dos livros. O SGBD fornece serviços de armazenamento e recuperação destes dados.
