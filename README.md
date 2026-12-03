# Relacionamento entre Tabelas (pedidos)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Modelo de pedidos: `Cliente`, `Endereco`, `Cidade`, `Estado`, `Produto`, `Categoria`, `Pedido`, `ItemPedido`
- `@OneToMany` (6) e `@ManyToOne` (6) com chaves estrangeiras
- 8 controllers e consultas com `@Query`

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Data JPA · PostgreSQL · Lombok · Bean Validation · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `clientes` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/example/relacionamentoEntreTabelas/controller/PedidoController.java`](src/main/java/com/example/relacionamentoEntreTabelas/controller/PedidoController.java) — endpoints de pedidos
- [`src/main/java/com/example/relacionamentoEntreTabelas/controller/ItemPedidoController.java`](src/main/java/com/example/relacionamentoEntreTabelas/controller/ItemPedidoController.java) — itens do pedido
- [`src/main/java/com/example/relacionamentoEntreTabelas/model/ClienteModel.java`](src/main/java/com/example/relacionamentoEntreTabelas/model/ClienteModel.java) — entidade com relacionamentos

## O que eu faria diferente hoje
- Mapear a chave composta de `ItemPedido` com `@EmbeddedId` e evitar o N+1 com `JOIN FETCH`.
- Usar DTOs com `record` e não expor a entidade JPA direto na API.
