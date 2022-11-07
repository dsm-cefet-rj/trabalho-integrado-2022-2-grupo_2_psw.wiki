O projeto da criação do software Collecting será realizado de outubro de
2022 até dezembro do mesmo ano. Serão alocados quatro programadores júnior
e quatro gerenciadores de projeto.

Neste projeto deverá ser criado um software de e-commerce para
colecionadores onde os usuários poderão interagir entre si, contendo: um
sistema de cadastro de usuários e de itens colecionáveis, uma tela de pesquisa
de produtos e usuários, um chat para interação para colecionadores e um
sistema de compra e venda, que contará com múltiplas formas de pagamento.

O software terá o paradigma mobile-first. No entanto, também poderá ser
utilizado em dispositivos com telas maiores.

## Requisitos:

| Nome | Sumário |
| ------------- | ------------- |
| Cadastro de Usuário | Permite o cadastro de novos usuários no sistema|
| Manter Usuário | Permite a atualização dos dados de um usuário já criado |
| Deletar Usuário | Permite a exclusão do usuário no sistema |
| Pesquisar Usuários | Permite a busca por usuários |
| Anunciar item colecionável | Permite a inserção de itens colecionáveis no sistema |
| Pesquisar Produtos | Permite a busca por itens colecionáveis específicos dentro do sistema |
| Deletar Produtos | Permite a exclusão de um produto do sistema |
| Criar Chat | Permite a criação de um chat entre dois usuários, sendo um comprador e outro vendedor do produto específico |
| Deletar Chat | Permite a exclusão de um chat entre usuários do sistema |
| Realizar Compra/Venda | Permite a realização do processo de compra/venda de um produto, feito por um usuário, incluindo forma de pagamento e forma e endereço de entrega. Também cadastra a venda no sistema |
| Registrar Pagamento | Registra o pagamento referente a uma venda no sistema |

## Matriz de rastreabilidade:

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-88e0f5cd-7fff-c2df-883f-5d6b39985b01"><div dir="ltr" style="margin-left:0pt;" align="left">

Requisito | Necessidade do negócio | Objetivo | Entregável | Design
-- | -- | -- | -- | --
Cadastro de Usuário | Inserir um login para que os usuários acessem suas informações. | Permitir que usuários se cadastrem no sistema. | Cadastrar novo usuário | Tela de Login
Manter Usuário | Alteração das informações de um usuário já cadastrado. | Permitir que o usuário consiga atualizar suas informações no sistema. | Atualizar Cadastro | Tela Inicial
Deletar Usuário | Excluir um usuário da base dados. | Permitir que o usuário delete o registro no sistema. | Excluir Usuário | Tela de informações do usuário
Pesquisar Usuários | Encontrar informações de usuários. | Permitir o acesso à informações de outros usuários, como avaliações, produtos anunciados, entre outros. | Pesquisar Usuários | Tela Inicial
Anunciar item colecionável | Anunciar itens para a venda. | Permitir que outros usuários encontrem e comprem o item disponível. | Cadastrar Item Colecionável | Tela inicial
Pesquisar Produtos | Encontrar produtos anunciados. | Facilitar a pesquisa pelo item desejado. | Pesquisar Item | Tela inicial
Deletar Produtos | Excluir produtos que não quer mais vender. | Permitir a exclusão de itens que não se pretende mais vender. | Excluir Item. | Tela de Meus Produtos
Criar Chat | Criar um chat de texto entre o anunciante e o comprador. | Permitir a comunicação direta entre o vendedor e o comprador, via texto. | Criar Chat | Tela de informações do produto.
Deletar Chat | Excluir um chat da base de dados | Permite a exclusão de um chat previamente feito com um vendedor/comprador. | Excluir Chat | Tela de Conversas
Realizar Compra/Venda | Inicia o processo de compra/venda. | Permitir a realização de compra/venda de um produto anunciado. | Comprar Produto | Tela de informações do produto.
Registrar Pagamento | Registra no sistema um pagamento bem sucedido. | Permite a realização do processo final da venda, aprovando o pagamento. | Realizar Pagamento | Tela de compra do produto

</div><br /></b><!--EndFragment-->
</body>
</html>