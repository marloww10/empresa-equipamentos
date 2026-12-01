# API de Controle de Equipamentos

API REST em **Java com Spring Boot** para gerenciar o estoque de equipamentos de uma empresa: cadastro de usuários e equipamentos, entradas e saídas de estoque, histórico de movimentações e alerta de estoque mínimo. O acesso é protegido por autenticação **JWT**.

## Sumário

- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como executar](#como-executar)
- [Banco de dados](#banco-de-dados)
- [Autenticação](#autenticação)
- [Documentação com Swagger](#documentação-com-swagger)
- [Endpoints](#endpoints)
- [Regras de negócio](#regras-de-negócio)
- [Exemplos de uso](#exemplos-de-uso)

## Funcionalidades

- Cadastro, listagem, busca e exclusão de **usuários**
- Cadastro, listagem, busca, atualização e exclusão de **equipamentos**
- **Login** com geração de token JWT
- Proteção das rotas com **Spring Security**
- **Entrada e saída** de equipamentos do estoque
- **Histórico de movimentações**, com equipamento, usuário, tipo, quantidade e data
- Consulta de equipamentos com **estoque mínimo**
- Contagem de usuários e de equipamentos
- Documentação e testes da API pelo **Swagger**

## Tecnologias

| Tecnologia | Versão | Uso |
|---|---|---|
| Java | 21 | Linguagem |
| Spring Boot | 4.0.8 | Framework |
| Spring Data JPA / Hibernate | — | Acesso ao banco |
| Spring Security | — | Proteção das rotas |
| jjwt | 0.13.0 | Geração e validação do JWT |
| PostgreSQL | — | Banco de dados |
| springdoc OpenAPI | 2.2.0 | Swagger UI |
| Maven | wrapper incluso | Build e dependências |

## Estrutura do projeto

```
src/main/java/com/senai/backend/equipamentos/
├── EquipamentosApplication.java   # Classe principal
├── configs/
│   ├── SpringSecurityConfigs.java # Segurança, geração e filtro do JWT
│   └── Swagger.java               # Configuração do OpenAPI
├── controllers/                   # Rotas e requisições
├── services/                      # Regras de negócio
├── repositories/                  # Comunicação com o banco (JPA)
└── models/                        # Entidades: Usuario, Equipamento, movimentacao
documentação/
├── script/Script.sql              # Dados de exemplo (usuários e equipamentos)
├── documentação_api_java.docx
└── Documentacao_JWT.docx
```

Fluxo de uma requisição: `controller → service → repository → banco`, com o filtro JWT validando o token antes do controller.

## Como executar

**Pré-requisitos:** JDK 21 e PostgreSQL em execução.

```bash
# 1. Clonar o repositório
git clone https://github.com/marloww10/empresa-equipamentos.git
cd empresa-equipamentos

# 2. Configurar o banco em src/main/resources/application.properties
#    (url, usuário e senha do seu PostgreSQL)

# 3. Executar
./mvnw spring-boot:run        # Linux/macOS
mvnw.cmd spring-boot:run      # Windows
```

A API sobe em `http://localhost:8080`.

## Banco de dados

A configuração fica em `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres
spring.datasource.username=<seu usuário>
spring.datasource.password=<sua senha>
spring.jpa.hibernate.ddl-auto=update
```

Com `ddl-auto=update`, o Hibernate **cria as tabelas automaticamente** na primeira execução. As tabelas são:

| Tabela | Campos |
|---|---|
| `usuario` | id, nome, email, senha |
| `equipamento` | id, marca, modelo, categoria, potencia, material, peso, dimensao, cor, quantidade, quantidademinima |
| `movimentacao` | id, tipo, data, quantidade, equipamento (FK), usuario (FK) |

Para carregar dados de exemplo, execute o arquivo `documentação/script/Script.sql` no PostgreSQL depois da primeira execução da API (ele insere 5 usuários e 8 equipamentos).

## Autenticação

1. Cadastre um usuário em `POST /usuarios/cadastrar-usuario`.
2. Faça login em `POST /usuarios/login` e copie o `token` da resposta.
3. Envie o token nas demais requisições:

```
Authorization: Bearer <token>
```

- O token expira em **24 horas**.
- São públicos apenas o login, o cadastro de usuário e o Swagger. Todas as outras rotas exigem token.
- Sem token válido, a API recusa a requisição.

## Documentação com Swagger

Com a API rodando, acesse:

```
http://localhost:8080/controle-equipamentos/swagger-ui.html
```

Para testar as rotas protegidas, faça o login, clique em **Authorize** e cole o token.

## Endpoints

### Usuários — `/usuarios`

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| POST | `/usuarios/login` | Login (retorna o token) | Público |
| POST | `/usuarios/cadastrar-usuario` | Cadastrar usuário | Público |
| GET | `/usuarios/listar-usuarios` | Listar usuários | Token |
| GET | `/usuarios/buscar-usuario/{id}` | Buscar usuário por ID | Token |
| GET | `/usuarios/contar-usuarios` | Contar usuários | Token |
| DELETE | `/usuarios/deletar-usuario/{id}` | Excluir usuário | Token |

### Equipamentos — `/equipamentos`

| Método | Rota | Descrição |
|---|---|---|
| POST | `/equipamentos/cadastrar-equipamento` | Cadastrar equipamento |
| GET | `/equipamentos/listar-equipamentos` | Listar equipamentos |
| GET | `/equipamentos/buscar-equipamento/{id}` | Buscar equipamento por ID |
| GET | `/equipamentos/contar-equipamentos` | Contar equipamentos |
| GET | `/equipamentos/estoque-minimo` | Listar equipamentos com estoque no mínimo ou abaixo |
| PUT | `/equipamentos/atualizar-equipamento/{id}` | Atualizar equipamento |
| DELETE | `/equipamentos/deletar-equipamento/{id}` | Excluir equipamento |

### Movimentações — `/movimentacoes`

| Método | Rota | Descrição |
|---|---|---|
| POST | `/movimentacoes/movimentar` | Registrar entrada ou saída de estoque |
| GET | `/movimentacoes/historico` | Listar o histórico de movimentações |

Parâmetros de `/movimentacoes/movimentar` (enviados na URL): `idEquipamento`, `idUsuario`, `tipo` (`entrada` ou `saida`) e `quantidade`.

## Regras de negócio

- Uma **entrada** soma a quantidade ao estoque do equipamento.
- Uma **saída** subtrai a quantidade do estoque e é recusada se não houver quantidade suficiente.
- O tipo da movimentação deve ser `entrada` ou `saida`; qualquer outro valor é recusado.
- Toda movimentação registra o equipamento, o usuário responsável, o tipo, a quantidade e a data e hora.
- Um equipamento está em **estoque mínimo** quando `quantidade <= quantidademinima`.
- O equipamento e o usuário informados em uma movimentação precisam existir.

## Exemplos de uso

**Cadastrar usuário**
```http
POST /usuarios/cadastrar-usuario
Content-Type: application/json

{ "nome": "Marlon", "email": "marlon@gmail.com", "senha": "123" }
```

**Login**
```http
POST /usuarios/login
Content-Type: application/json

{ "email": "marlon@gmail.com", "senha": "123" }
```
Resposta:
```json
{ "token": "eyJhbGciOiJIUzI1NiJ9..." }
```

**Cadastrar equipamento**
```http
POST /equipamentos/cadastrar-equipamento
Authorization: Bearer <token>
Content-Type: application/json

{
  "marca": "Epson",
  "modelo": "PowerLite E20",
  "categoria": "Projetor",
  "potencia": 340.0,
  "material": "Plástico",
  "peso": 2.7,
  "dimensao": 30.0,
  "cor": "Branco",
  "quantidade": 10.0,
  "quantidademinima": 3.0
}
```

**Registrar uma saída de estoque**
```http
POST /movimentacoes/movimentar?idEquipamento=1&idUsuario=1&tipo=saida&quantidade=2
Authorization: Bearer <token>
```

## Autor

Desenvolvido por [marloww10](https://github.com/marloww10).
