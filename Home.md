**#Trabalho Final – Algoritmos e Programação II**

***

**Objetivo:** Desenvolver uma aplicação com os conceitos trabalhados no semestre e utilização de novas tecnologias.

**##Proposta:**
Uma aplicação pequena visando um negócio. Controle de um estoque de uma franquia de supermercados fictícia. 

**Requisitos Funcionais**
* 1. Solicitação de login e senha.
* 2. Permissões por usuário. 
* 3. Cadastrar produtos. 
* 4. Excluir produtos. 
* 5. Atualizar produtos. 
* 6. Visualizar produtos. 
* 7. Pesquisar produtos. 
* 8. Embalagem (unitário e quilo). 
* 9. Cadastro de usuário. 
* 10. Caixa. 

**Requisitos não-funcionais** 
* 1. Aplicação deve ter um layout simples. 
* 2. Aplicação deve seguir um tempo de execução rápido. 
* 3. Uso de programação orientada a objeto sob a plataforma Java. 
* 4. O sistema deverá se comunicar com o banco de MySQL Server. 
* 5. O custo inicial para colocar a aplicação em funcionamento deve ser nulo. 
* 6. Deve ser usado um banco de dados gratuito. 
* 7. Aplicação será desenvolvida em Maven.

**Criação:**
De início, a aplicação inicia sem nenhum produto, apenas com dinheiro no caixa. Com este dinheiro, o supermercado deverá comprar produtos com seu fornecedor e vender no seu estabelecimento. 
A aplicação iniciará com uma tela de login que registrará o usuário como gerente (pode alterar, excluir e vender produtos) ou funcionário (pode apenas pesquisar e vender produtos). Após, surgirá uma tela com opções de compra, pesquisa e venda. 
Na tela de compra, haverá uma conversação entre o banco de dados dos produtos do fornecedor. Com a compra do produto do fornecedor, o dinheiro sairá do caixa da loja. 
Na tela de venda, o usuário poderá vender os produtos em estoque e o dinheiro irá para o caixa.  
Na tela de pesquisa, será mostrado todos os produtos no estoque e seus respectivos códigos. 
Teremos uma tabela de produtos do fornecedor, onde poderá ser visualizado todos os produtos em estoque do fornecedor. Além disso, poderá ser solicitado o produto requerido. O único limite que temos é o dinheiro no caixa, ele que nos limita quanto e quais produtos iremos comprar do fornecedor. 

**### Projetos seguintes**
* 1. Registro do fornecedor. 
* 2. Tabela do fornecedor. 
* 3. Gerar arquivo PDF. 
* 4. Senha criptografada. 
* 5. Leitura de código de barra. 