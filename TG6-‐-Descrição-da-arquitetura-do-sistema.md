## Diagrama de Pacotes
![DS](https://github.com/user-attachments/assets/856ebc1e-6eff-4db3-aea7-5bf4ef2a3372)

**Interface Usuário:** 
* Gerencia ações como autenticação, consulta de catálogo e manipulação do carrinho.

**Autenticador:**
* Realiza a validação de credenciais e gerencia sessões de usuário.

**Gerenciador Catálogo:** 
* Responsável por listar, buscar e verificar disponibilidade de livros.

**Gerenciador Carrinho:** 
* Controla os itens selecionados pelo usuário.

**Gerenciador Venda:** 
* Gerencia o processo de criação de pedidos e transações financeiras.

**Pagamento:**
* Processa e valida as transações financeiras.

**Gerenciador Retirada:**
* Define e gerencia os pontos de retirada para os livros.

**SGBD:**
* Armazena informações de livros, usuários, transações. Atualiza e mantém o controle de quantidades disponíveis.
 
### Arquitetura em Camadas
As camadas são:
* Apresentação: Responsável pela interação direta com o usuário.
* Lógica de Negócio: Processa as regras do sistema e coordena as ações.
* Infraestrutura: Gerencia persistência de dados e comunicação com serviços externos.
