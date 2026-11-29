# Baozi Store — API REST

API REST simples da Baozi Store (pãozinho chinês), para o trabalho de Desenvolvimento Web Back-End.

Permite cadastrar **clientes**, **produtos** e **pedidos**. Cada pedido liga um cliente a um produto, com uma quantidade.

## Tecnologias

- Java 21
- Spring Boot
- Spring Data JPA
- H2 (banco em memória; o enunciado também aceita MySQL/MariaDB)
- Arquitetura MVC: `model`, `repository`, `controller`

## Como rodar

Requisito: JDK 21. No Eclipse, use File > Import > Maven > Existing Maven Projects, selecione a pasta com pom.xml e execute BaoziStoreApplication.java com Run As > Java Application.

```bash
./mvnw spring-boot:run
```

No Windows:

```bash
mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8472`.

O banco H2 é criado automaticamente. Os dados somem quando a aplicação é encerrada.

## Endpoints

Para cada entidade: **POST** (criar), **GET /{id}** (consultar), **GET** (listar), **DELETE /{id}** (apagar).

### Clientes — `/clientes`

| Método | URL | Descrição |
|--------|-----|-----------|
| POST | `/clientes` | Criar cliente |
| GET | `/clientes/{id}` | Buscar por ID |
| GET | `/clientes` | Listar todos |
| DELETE | `/clientes/{id}` | Apagar |

Exemplo de body (JSON):

```json
{
  "nome": "ClienteExemplo",
  "clienteDesde": "2026-11-28"
}
```

### Produtos — `/produtos`

| Método | URL | Descrição |
|--------|-----|-----------|
| POST | `/produtos` | Criar produto |
| GET | `/produtos/{id}` | Buscar por ID |
| GET | `/produtos` | Listar todos |
| DELETE | `/produtos/{id}` | Apagar |

```json
{
  "nome": "Baozi tradicional",
  "preco": 8.50,
  "estoque": true
}
```

### Pedidos — `/pedidos`

| Método | URL | Descrição |
|--------|-----|-----------|
| POST | `/pedidos` | Criar pedido |
| GET | `/pedidos/{id}` | Buscar por ID |
| GET | `/pedidos` | Listar todos |
| DELETE | `/pedidos/{id}` | Apagar |

O pedido guarda os IDs do cliente e do produto, com chaves estrangeiras mapeadas via JPA. O cadastro verifica se os IDs existem e se a quantidade é positiva. Clientes e produtos vinculados a pedidos não podem ser apagados antes dos pedidos.

```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 3
}
```

Crie o cliente e o produto antes do pedido, e use os `id` devolvidos no POST.

## Entidades

**Produto:** `id`, `nome`, `preco`, `estoque`

**Cliente:** `id`, `nome`, `clienteDesde`

**Pedido:** `id`, `clienteId`, `produtoId`, `quantidade`

O `id` é gerado pelo banco (`IDENTITY`).

## Organização do código

```
com.baozistore
 ├── BaoziStoreApplication.java
 ├── model          → Cliente, Produto, Pedido
 ├── repository     → interfaces JPA
 └── controller     → endpoints REST
```

## Testes no Postman

O enunciado pede prints de:

- Criar Cliente
- Criar Produto
- Criar Pedido
- Listagem geral
- Consulta por ID
- DELETE de cada entidade (pedido antes de produto e cliente)

Execute a coleção Postman na ordem de 01 a 12 e capture a tela de cada resposta. POST retorna 201, GET retorna 200 e DELETE retorna 204. No Postman, use `Content-Type: application/json` nos POST.
