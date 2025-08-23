# Projeto E-commerce
Projeto de modelagem sobre e-commerce, aplicando diagrama de classes no MySQL Workbench. Utilizando conhecimentos de DER (Diagrama Entidade-Relacionamento) e o EER (Diagrama Entidade-Relacionamento Estendido).

## Escopo da Modelagem:

Produto:
- Os produtos são vendido por um única plataforma online. Contudo, estes podem ter vendedores distintos (terceiros).
- Cada produto possui um fornecedor.
- Um ou mais produtos podem compor um pedido.

Cliente:
- O cliente pode se cadastrar no site com seu CPF ou CNPJ.
- O endereço do cliente irá determinar o frete.
- Um cliente pode realizar mais de um produto. Este tem um período de carência para devolução do produto.

Pedido: 
- Os pedidos são criado por clientes e possuem informações de compra, endereço e status de entrega.
- Um produto ou mais compõem o pedido.
- O pedido pode ser cancelado.


## Primeira Versão da Modelagem ✅

![Diagrama_Inicial_E-commerce](./imgs/ecommerce_inicial.png)

## 📌 Desafio 📌

Refinar os seguintes pontos:
- Cliente PJ e PF: Uma conta pode ser PJ ou PF, mas não pode ter duas informações.
- Pagamento: Pode ter cadastrado mais de uma forma de pagamento.
- Entrega: Possui status e código de rastreio.

## Segunda Versão da Modelagem ✅

![Diagrama_Refinado_E-commerce](./imgs/ecommerce_refinado.png)

### Ferramenta utilizada:

Modelado pelo MySQL Workbench na versão 8.0 CE
* [MySQL](https://www.mysql.com/)
