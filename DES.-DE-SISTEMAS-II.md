TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

* Cenário de negócio / Concepção:
As lojas MIEV, uma influente rede de departamentos na região de São Paulo, têm se destacado pelas vendas presenciais, mas percebeu a necessidade de expandir suas operações para o comércio eletrônico. Diante disso, está em desenvolvimento um novo projeto de software para criar uma plataforma de e-commerce, visando alcançar um maior número de clientes e integrar eficientemente os pontos de distribuição dos produtos. Este projeto busca oferecer uma experiência de compra online competitiva e ágil, melhorando a eficiência das entregas em todo o Brasil. Os clientes beneficiados serão consumidores que preferem comprar online, enquanto os usuários do sistema incluem a equipe interna de vendas, operadores de logística, e suporte ao cliente. A qualidade do produto será medida pela sua disponibilidade, usabilidade, escalabilidade, segurança, e eficiência.

* Forma resumida:

Procurar produto de desejo: O usuário procura em nosso sistema o objeto de desejo e adiciona ao carrinho. Dentro do carrinho ficará salvo todos os produtos de desejo e mostrará o valor parcial de suas comprar sem o frete e demais valores a acrescentar.

Efetuar Login/cadastro: Após adicionar produtos ao carrinho é necessário q efetue o login ou cadastro caso seja a primeira compra. Na página de dados pessoais será necessário colocar todos os dados referente ao local de entrega e  documentos do usuário. 

Escolher forma de pagamento: Com o loguin pronto podemos seguir para a parte de pagamento do produto, será necessário escolher entre cartão de crédtio, débito, boleto bancário e pix. Ao escolher uma das opções de cartões é necessário informar nos campos necessários os dados do cartão, caso escolha o boleto bancário, o sistema irá gerar o boleto e encaminhar no e-mail cadastrado e por fim caso o pix seja a escolha deverá aguardar o sistema gerar o código para pagamento e o qrcode. Após isso é só aguardar a confirmação do pagamento. 


Confirir status do pedido: Depois da confirmação do pedido uma nova abe abrirá com o número do pedido e seu  status, onde o usuário podera confirir onde seu pedido se encontra: separação,em rota, entregue, com o código de rastreio pelos correios. 

Confirmar recebimento do pedido: 
Após os status do pedido se encontrar em "entregue" aparecerá um botão escrito "confirmar pedido" e outro "relatar problema" e assim a operação será encerrada. 

Deixar avaliação: Após o pedido ser entregue será possível fazer uma avaliação tanto do site quanto do produto em específico, atravéz de fotos e comentários, tanto na página inicial(quando se tratar da nossa empresa) quanto na de cada produto avaliado. 

Relatar problema: Caso após o pedido constar como entregue e não tenha sido recebi é possível entrar em contato com o nosso número no rodapé da página ou abrir um formulário com uma explição do problema que será enviado aos nossos analistas para resolverem da melhor forma.

* Diagrama de caso:
![Captura de tela 2024-08-28 132417](https://github.com/user-attachments/assets/1cd83136-5f08-4abe-9941-d3e6a7de76e8)

* Caso de Uso:
![image](https://github.com/user-attachments/assets/bd517b0f-5e60-4514-8271-ec307db164c7)

*Caso Crítico: 

Finalização da compra
Após o cliente colocar os produtos no carrinho de compras, ele inicia o processo
de pedido. O sistema deve permitir ao cliente selecionar a forma de pagamento,
fornecer informações de entrega, revisar o pedido e confirmar a compra. O
sistema então verifica se os produtos estão com disponibilidade no estoque,
processa o pagamento e confirma o pedido. Caso ocorra algum problema, como
erro de pagamento, o sistema notifica o cliente e sugere alternativas, como tentar
outra forma de pagamento ou ajustar o pedido.
Pré-condições: O cliente precisa ter uma conta criada e estar logado no sistema.
Pós-condições: O pedido é concluído, o pagamento é aprovado, e o cliente recebe
uma confirmação do pedido por e-mail ou notificação.
Alternativa de fluxo: Se algum produto no carrinho estiver indisponível, o sistema
notifica o cliente e propõe alternativas.
Fluxo Principal:
- O cliente acessa o carrinho de compras.
- O cliente revisa os produtos e os preços no carrinho.
- O cliente seleciona a forma de pagamento.
- O cliente insere ou confirma os dados de entrega.
- O cliente revisa todo o pedido e finaliza a compra.
- O sistema verifica a disponibilidade dos produtos e processa o pagamento.
- O sistema confirma a compra e gera um número de pedido.
- O cliente recebe a confirmação e os detalhes do pedido.
