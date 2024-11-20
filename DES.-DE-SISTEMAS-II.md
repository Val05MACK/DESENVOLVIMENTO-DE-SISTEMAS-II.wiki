TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

* Cenário de negócio / Concepção:

O problema ou oportunidade percebida;
As lojas MIEV, uma influente rede de departamentos na região de São Paulo, têm se destacado pelas vendas presenciais, mas percebeu a necessidade de expandir suas operações para o comércio eletrônico.

A descrição sucinta do produto de software que será produzido;
Diante disso, está em desenvolvimento um novo projeto de software para criar uma plataforma de e-commerce, visando alcançar um maior número de clientes e integrar eficientemente os pontos de distribuição dos produtos. 

Identifique os clientes, usuários e demais envolvidos/impactados com o produto.
Os clientes beneficiados serão consumidores que preferem comprar online, enquanto os usuários do sistema incluem a equipe interna de vendas, operadores de logística, e suporte ao cliente. 

* Modelo de caso de uso: Identificar casos de uso de negócio por ator (cumprir metas do usuário);
* Usuário: alguém que interage diretamente com o sistema (por exemplo, cliente).
* Gerente: um administrador deseja gerenciar o estoque ou monitorar vendas.

Descrever os casos de uso de forma resumida;
1. Procurar produto de desejo: O usuário busca um produto no sistema, adiciona ao carrinho e visualiza o valor parcial. O gerente monitora as vendas e o comportamento de busca dos usuários.

2. Efetuar Login/cadastro: O usuário faz login ou se cadastra após adicionar produtos ao carrinho, fornecendo dados pessoais. O gerente pode visualizar os novos cadastros e acompanhar o histórico de compras dos usuários.

3. Escolher forma de pagamento: O usuário escolhe a forma de pagamento (cartão, boleto ou Pix), insere os dados e aguarda a confirmação. O gerente acompanha as transações e pode intervir em caso de problemas ou fraudes no pagamento.

4. Conferir status do pedido: O usuário verifica o status do pedido (separação, rota, entregue) e acessa o código de rastreio. O gerente acompanha a logística e garante que os prazos de entrega sejam cumpridos.

5. Confirmar recebimento do pedido: O usuário confirma o recebimento do pedido ou relata um problema, encerrando a operação. O gerente é notificado e intervém caso haja problemas relatados pelo usuário.

6. Deixar avaliação: O usuário avalia o produto e o site, com a opção de enviar fotos e comentários. O gerente pode revisar as avaliações e tomar ações corretivas baseadas no feedback dos clientes.

7. Relatar problema: O usuário entra em contato para relatar problemas com a entrega, preenchendo um formulário para análise. O gerente recebe a notificação, analisa o problema e coordena uma solução para o usuário.

Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;
![image](https://github.com/user-attachments/assets/59e9102c-386f-454e-9428-178846e0b6a4)
![image](https://github.com/user-attachments/assets/2d81ffa9-df5a-434d-aeab-11f8b6623055)
![image](https://github.com/user-attachments/assets/6bf01183-e514-4afb-8be3-e02a6f08f7eb)
![image](https://github.com/user-attachments/assets/31b8829c-a837-4afa-a7e1-036c4b941a27)


Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.
![image](https://github.com/user-attachments/assets/a8d948b7-2d45-4ce9-97cc-867d8c568a26)



----------------------------------------------------------------------------------------------------------------------------------------------------
TG2 - Modelagem de negócio e prototipação

Modelo de Domínio:

1. Realize a modelagem de domínio para o projeto: e-commerce MIEV
2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;
* Classes descritivas:
![image](https://github.com/user-attachments/assets/36c84c1f-beb1-46d2-9135-820d68b7f2a7)

* Analise os atributos:
![image](https://github.com/user-attachments/assets/21aac633-2c23-4e44-b76a-1a23d18d0470)


3. Descreva como a modelagem foi realizada:
A modelagem foi baseada no tipo de modelo de domínio de classes descritivas, onde através dos casos de uso tivemos a identificação das classes, bem como a definição de atributos necessários. Tendo como suporte o padrão de análise (GoF):
* Contexto: E-commerces recebem visitas de clientes que desejam comprar seus produtos.
* Problema: Os clientes podem selecionar e comprar diferentes produtos de uma loja online.
* Fatores:
O cliente deve visualizar de forma clara os itens selecionados, seus preços e o total geral da compra.
Os hábitos de compra dos clientes devem ser coletados para posterior análise (pode ser automática); 
assim, pode ser oferecida uma experiência de compra mais adequada.
* Solução:: A melhor metáfora para o processo de compras online é baseada no conceito de carrinho de compra, análogo aos utilizados em lojas físicas. O carrinho de compras coleta informações sobre todos os produtos escolhidos pelo cliente. Um pedido do carrinho indica a quantidade e o produto selecionado. O cliente pode adicionar e remover itens ao longo da compra.


Prototipação:

![image](https://github.com/user-attachments/assets/569dbc6a-aaae-4f4c-9c30-c8d6dd2784c2)
![image](https://github.com/user-attachments/assets/448869a4-30ff-4e2a-aebf-e8df51953180)
![image](https://github.com/user-attachments/assets/5da2f784-85a2-462a-8080-4e3edc04dcdd)


---------------------------------------------------------------------------------------------------------------------------------------------------------

TG3 - Levantamento e especificação de requisitos
[DOC-20240918-WA0022. (1).pdf](https://github.com/user-attachments/files/17060095/DOC-20240918-WA0022.1.pdf)


![image](https://github.com/user-attachments/assets/cc7adfbd-8aaf-4a42-ac7f-f6603ad5d73a)
![image](https://github.com/user-attachments/assets/405434a1-08bc-402e-9c09-b91b4720c802)
![image](https://github.com/user-attachments/assets/70dea1c1-ff2f-4380-a9b1-09b14c985b78)
![image](https://github.com/user-attachments/assets/8daa610e-7c37-4e4a-8377-b748563ed0ad)
![image](https://github.com/user-attachments/assets/893a468a-34a3-4667-94d2-68bd3473a3b4)
![image](https://github.com/user-attachments/assets/f04cce25-0ded-43dd-83eb-287b354fc075)
![image](https://github.com/user-attachments/assets/c079f97a-cf24-493c-b7aa-ceb81c4ffae1)
![image](https://github.com/user-attachments/assets/cc243eac-533f-4ad9-ba9e-abccdc522a93)
![image](https://github.com/user-attachments/assets/f7e9a841-1551-4cce-88a6-960d1ac9fe06)
![image](https://github.com/user-attachments/assets/8671a4fa-70d5-43c6-be15-2b03d0174776)
![image](https://github.com/user-attachments/assets/a2d20ad6-59e8-4c0a-a8ec-8f4d0444efc5)


---------------------------------------------------------------------------------------------------------------------------------------------------------
                                                             2 BIMESTRE - DSII
---------------------------------------------------------------------------------------------------------------------------------------------------------

TG4 - Diagrama de Sequência

*Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.

•Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.

•Descreva como os padrões foram aplicados e o motivo de sua utilização.

![image](https://github.com/user-attachments/assets/8b4a6ab4-06fe-4353-acf3-b9ba743b414a)


Controlador: O uso de um objeto  ControladorConfirmarPedido é utilizado para coordenar as interações, especialmente no que diz respeito a operações de confirmação e validação do pedido.

Especialista em Informação: Cada objeto parece realizar ações baseadas em seu próprio conjunto de responsabilidades. Por exemplo, o GerenciadorPedidos é responsável por criar e gerenciar os pedidos, enquanto o ValidadorCodigo valida o código inserido. Isso está alinhado com o padrão de Especialista em Informação.

Criador: GerenciadorPedido é responsável pela criação de instâncias de Pedido se houver necessidade de criação de objetos adicionais, além de gerenciar os objetos existentes.

Baixo Acoplamento: A separação entre as classes e o uso de mensagens entre elas indicam uma tentativa de manter o baixo acoplamento, o que é uma boa prática para facilitar a manutenção do sistema.

Alta Coesão: As responsabilidades são divididas de maneira que cada classe tenha uma função específica e coesa. Por exemplo, o ValidadorCodigo tem uma única responsabilidade relacionada à validação.

---------------------------------------------------------------------------------------------------------------------------------------------------------

TG5 - Modularização

Uso do diagrama de componentes para representar módulos/componentes do sistema.

• Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o motivo de um componente estar conectado a outro.
• Atualizar a Wiki do projeto com o novo artefato.

![image](https://github.com/user-attachments/assets/9c020a85-22fb-47c6-b015-46854ac7106d)

 Pagamento → GerenciadorPedido
• O componente Pagamento está ligado ao GerenciadorPedido porque o processo de pagamento pode estar associado à gestão dos pedidos. Por exemplo, ao confirmar um pagamento, o sistema pode atualizar o status do pedido para "Pago" ou "Processando".
• GerenciadorPedido → Autenticador
• GerenciadorPedido se conecta ao Autenticador para validar a identidade do usuário antes de permitir operações no pedido. Esse vínculo garante que apenas usuários autenticados possam visualizar, editar ou confirmar pedidos, adicionando segurança ao gerenciamento.
•  Autenticador → SGBD
• O Autenticador se conecta ao SGBD (Sistema de Gerenciamento de Banco de Dados) para consultar e verificar as credenciais de autenticação armazenadas. O banco de dados contém informações de login e segurança que permitem ao autenticador validar a identidade do usuário.
•  GerenciadorPedido → SGBD
• O GerenciadorPedido acessa o SGBD para armazenar e recuperar dados relacionados aos pedidos, como status, detalhes dos itens e informações do cliente. Isso possibilita o acompanhamento e a atualização dos pedidos de forma eficiente.
•  Autenticador → SGBD
•  O componente Autenticador também está conectado ao SGBD para validar as credenciais dos usuários e garantir que o acesso seja concedido apenas a usuários autenticados. Esse acesso ao banco de dados é essencial para realizar a verificação segura de identidades.

---------------------------------------------------------------------------------------------------------------------------------------------------------
TG6 - Descrição da arquitetura do sistema

* Utilizar o diagrama de pacotes para representar a arquitetura do sistema do projeto.
* Utilizar como base uma das arquiteturas apresentadas (camadas, limpa, microsserviços, etc).
* Atualizar a Wiki do projeto.

![image](https://github.com/user-attachments/assets/1f8561ae-a4a5-412d-b024-cd5ef89a9ed1)

O sistema de e-commerce foi organizado em quatro camadas principais: Apresentação, Negócio, Persistência e Banco de Dados. 
Na Camada de Apresentação, estão os componentes que lidam diretamente com o usuário, como a TelaHome, que exibe os produtos disponíveis, a TelaProduto, que mostra os detalhes de um produto, e a TelaCarrinho, onde o cliente pode ver e gerenciar os itens que adicionou para compra. Esses componentes são responsáveis por obter as ações do usuário e enviá-las para os componentes da Camada de Negócio, que fazem  o processamento dessas ações.
Na Camada de Negócio, encontram-se os componentes que implementam as regras e operações principais do sistema, como o MngProduto, que gerencia as operações relacionadas aos produtos; o MngCliente, responsável pelas operações relacionadas aos clientes, como cadastro ou atualização de dados; e o MngPedido, que cuida do processamento de pedidos. Esses componentes recebem as informações da Camada de Apresentação e aplicam as regras de negócio.
A Camada de Persistência contém os componentes DAOs, que são responsáveis por interagir diretamente com o banco de dados. Os principais componentes dessa camada são o DaoProduto, que realiza operações na tabela de produtos; o DaoCliente, que manipula os dados da tabela de clientes; e o DaoPedido, que gerencia as informações relacionadas aos pedidos. 
A Camada de  Banco de Dados armazena os dados manipulados pelo sistema. Nessa camada, encontram-se as tabelas, como a TabelaProduto, que guarda as informações dos produtos; a TabelaCliente, que armazena os dados dos clientes; e a TabelaPedido, onde são registrados os dados dos pedidos feitos. Os DAOs da camada de Persistência acessam essas tabelas para salvar, buscar ou atualizar informações






