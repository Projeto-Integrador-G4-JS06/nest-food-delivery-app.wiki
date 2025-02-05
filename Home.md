# Projeto Integrador 3 - Aplicativo de Delivery de Alimentos 🍟

## Integrantes

- [Alan Bruno de Melo Rosa](https://github.com/alanbrunoscience)  
- [Fernando H. Lana de Oliveira](https://github.com/loslanas)  
- [Gabriela de Andrade Leão Teixeira](https://github.com/gaba-teixeira)  
- [Isis Yume Okamoto Shimoosako](https://github.com/iyumw)  
- [João Henrique Almeida Cerqueira da Silva](https://github.com/Jhacss)  
- [Lia Noemi Matsubara](https://github.com/liamatsubara)  
- [Samuel dos Santos Francisco](https://github.com/Samuel-1210)  

---

## Escopo do Projeto

<br>

* **Nome do Projeto**: PedeAí

<br>

### 1. Modelo do Projeto

<br>

* Aplicativo de Delivery de Alimentos

<br>

### 2. Descrição do Projeto

<br>

* O PedeAí é um app de delivery de alimentos que conecta restaurantes e clientes de forma ágil e eficiente. Priorizamos praticidade e oferecemos recomendações personalizadas com base no NutriScore. Nossa plataforma intuitiva proporciona uma navegação fluida, permitindo que os usuários explorem cardápios e façam pedidos com facilidade. Além disso, garantimos um ambiente seguro e confiável tanto para clientes quanto para fornecedores.

<br>

### 3. Tecnologias Utilizadas
 
<br>

<div align="center">

| Item                      | Tecnologia         |
|---------------------------|--------------------|
| **Servidor**              | Node.js           |
| **Linguagem de Programação** | TypeScript        |
| **Framework**             | Nest.js           |
| **ORM**                   | TypeORM           |
| **Banco de dados**        | MySQL             |
| **Deploy**                | Render             |
| **Documentação da API**   | Swagger           |
| **Banco de dados da nuvem**| PostgreSQL             |

</div>

<br>

---

## Regra de Negócio 📄

### Visão Geral

<br>

O sistema permite o cadastro do usuário como cliente ou fornecedor. Fornecedores podem cadastrar e atualizar seus produtos, vinculando-os a categorias já existentes, enquanto clientes acessam a plataforma para buscar restaurantes (fornecedores), explorar produtos por nome ou categoria e fazer pedidos com facilidade.

<br>

---

### Modelo de Relacionamento 📌

<br>

#### Usuário

<br>

- Pode cadastrar e visualizar produtos;

- Pode realizar pedidos (registrados apenas em memória ou em um sistema externo, já que não há uma tabela Pedido);

- Pode pertencer a diferentes perfis (exemplo: Cliente ou Fornecedor).

<br>

#### Produto

<br>

- Está vinculado a uma categoria;

- Pode ser criado apenas por determinados tipos de usuários (Fornecedores);

- Pode ter atributos como: nome, descrição, preço, etc.

<br>

#### Categoria

<br>

- Agrupa produtos para facilitar a navegação, exemplos: Pizzas, Marmitas, Bebidas, Lanches, Açaí e frutas, Comida brasileira, Vegana, etc.;

<br>

---

### Principais Funcionalidades

<br>

#### 1️⃣ Cadastro de Perfis de Usuário

<br>

* Fornecedores podem cadastrar e gerenciar produtos (criar, atualizar, excluir, etc.);

* Clientes podem visualizar produtos e adicionar ao carrinho;

* A distinção entre esses dois tipos de perfis pode ser feita em um campo da tabela **"tb_usuarios"** chamado **"tipo"**, no qual aceitará os seguintes valores: **"fornecedor"** ou **"cliente"**.

<br>

#### 2️⃣ Gestão de Produtos

<br>

* Produtos podem ser filtrados por categoria;

* Apenas usuários com permissão de fornecedor podem cadastrar produtos;

* Produtos podem ter os status: **"Disponível"** ou **"Indisponível"**.

<br>

#### 3️⃣ Pedidos e Carrinho (Sem entidade no banco)

<br>

* O carrinho de compras pode ser gerenciado no Front-end ou em cache (Redis, por exemplo);

* Os pedidos podem ser processados via API e registrados externamente (exemplo: Firebase, planilhas, ou mesmo apenas um log de transações).

<br>

#### 4️⃣ Regras para Categorias

<br>

* Categorias devem ser pré-definidas pelo administrador, sem que o fornecedor possa cadastrar novas categorias. Na falta de categorias disponíveis, o fornecedor deverá entrar em contato com o fornecedor, ou então selecionar a opção: **"Outros"**;

* Um produto pode pertencer a apenas uma categoria.

<br>

#### 5️⃣ Pagamento e Entrega

<br>

* **(Implementação futura)** Os pagamentos podem ser integrados a serviços como **[Stripe](https://stripe.com/en-br)** ou **[Mercado Pago](https://www.mercadopago.com.br/)**;

* O endereço de entrega será inserido pelo usuário no momento do cadastro da conta. Pensa-se, como implementação futura, dar a opção para que o usuário possa cadastrar mais endereços de entrega. A informação inserida nesta etapa será armazenada no Banco de Dados na tabela “tb_usuarios“.

<br>

#### 6️⃣ Recomendações de Produtos Saudáveis

<br>

* A recomendação apresentada na aba **"Alimentos Saudáveis"** é baseada no cálculo do Nutri Score, um sistema de rotulagem nutricional que classifica os alimentos de A a E, sendo **A** a melhor classificação (Saudável) e **E** a pior (Menos Saudável). Para mais detalhes sobre o cálculo, acesse: **[Regra de Negócio]( https://fog-anise-26d.notion.site/Regra-de-Neg-cio-Plataforma-de-Delivery-de-Alimentos-Saud-veis-PedeA-18a53f6254db810486b9da7e78768beb.)**.

<br>

---

### 🛠️Possíveis Implementações Futuras

<br>
 
* Vincular o campo endereço a uma API de geolocalização externa (ex.: ViaCep, Google Maps, entre outras), para que as informações possam ser buscadas mais facilmente, no momento da inserção do endereço;

* Incluir a opção de método de pagamento utilizando, também, APIs externas como: Stripe ou Mercado Pago;

* Incluir uma opção para que o usuário possa cadastrar mais de um endereço de entrega.

* Vincular uma API externa para cálculo no NutriScore

<br>

---

### Conclusão 🚀

<br>

* O sistema pode funcionar sem a necessidade de um banco de pedidos, registrando as compras temporariamente no Front-end ou em cache;

* Usuários podem ter dois perfis distintos (Cliente e Fornecedor);

* Produtos são categorizados e vinculados a fornecedores;

* Pagamentos e entregas podem ser tratados externamente;

* Há a possibilidade de se recomendar aos clientes os alimentos mais saudáveis, baseada no Nutri Score.

<br>

---

## Diagrama Entidade-Relacionamento (DER)

<br>

<div align="center">

<img src="https://ik.imagekit.io/czhooyc3x/Projeto%20Integrador%20-%20Delivery%20Food%20App/Der.png?updatedAt=1738352971917" width="800" height="auto" />

</div>

<br>

---


## Diagrama UML

<br>

<img src="https://ik.imagekit.io/czhooyc3x/Projeto%20Integrador%20-%20Delivery%20Food%20App/Diagrama_UML.png?updatedAt=1738353438325" width=auto height="auto" />

<br>

---

## Instruções de Configuração e Execução do Projeto

<br>

1. Clone o repositório: `git clone https://github.com/Projeto-Integrador-G4-JS06/nest-food-delivery-app`;
2. Instale dependências: `npm install`;
3. Configure variáveis de ambiente;
4. Rode a aplicação: `npm run start:dev`.

<br>

---

## Materiais Adicionais

<br>

- Leia com mais detalhes a [Regra de Negócio](https://fog-anise-26d.notion.site/Regra-de-Neg-cio-Plataforma-de-Delivery-de-Alimentos-Saud-veis-PedeA-18a53f6254db810486b9da7e78768beb) do nosso Projeto;

- Confira o nosso projeto no [Render](https://nest-food-delivery-app.onrender.com/swagger).
