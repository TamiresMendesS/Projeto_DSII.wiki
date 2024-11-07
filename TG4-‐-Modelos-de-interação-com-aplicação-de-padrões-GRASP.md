# Diagrama de Sequência;

![ds drawio](https://github.com/user-attachments/assets/6ecce1a0-184f-4f9f-82ad-924344c07f02)

# Padrões GRASP aplicados;

Os padrões foram aplicados levando em consideração as funções de cada componente no Diagrama de Sequência e suas funções no sistema em si, considerando também seu objetivo principal e sua organização, prezando por um sistema mais claro, organizado e compreensível.

* Controlador: O uso do Controlador foi essencial para coordenar a operação do Sistema. É ele quem delega as funções dos demais objetos, recebendo e tratando mensagens de operação.
* Especialista da Informação: O Formulário é o objeto que tem as informações necessárias para satisfazer a responsabilidade do sistema. É ele quem recebe todas as informações digitadas pelo Vendedor para inserir um Livro no sistema.
* Acoplamento Baixo: Neste sistema, o Acoplamento Baixo se dá à atribuição de responsabilidades de uma forma menos dependente e com poucas conexões interligadas. As responsabilidades foram atribuídas aos devidos objetos e cada uma realiza o que lhe foi definido de forma dependente.
* Coesão Alta: Apoiando o Acoplamento Baixo, a Coesão Alta se faz presente neste sistema, atribuindo responsabilidades de forma que não se exceda o volume.
* Indireção: É o responsável por realizar a ponte entre os componentes e evitar que eles sejam diretamente acoplados, servindo como um mediador.