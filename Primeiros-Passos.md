O backend encapsula toda a camada de lógica e processamento de dados que não é vista pelo usuário final da aplicação . 

## O que o Backend faz?

Quando o usuário interage com a interface é enviada uma solicitação (HTTP) para o backend, o qual processa e retorna uma resposta (JSON ou código de confirmação/falha de comunicação).

Quando o backend processa uma solicitação, geralmente interage com o seguinte:

- Servidores de banco de dados para recuperar ou modificar dados relevantes
- APIs usadas para coletar informações adicionais ou executar funções adicionais

## O que é um Servidor?

Um servidor hospeda websites e aplicativos, armazena dados, executa aplicações complexas e mantém essas informações acessíveis e seguras para milhões de usuários na internet. Seja enviando um email, assistindo a um vídeo online ou acessando um site, há um servidor trabalhando.

---

# Primeiros Passos

## **Pré-requisitos**

- **Para macOS (Recomendado)**
    
    ```
    # 1. Instalar Xcode (App Store)
    # 2. Instalar Homebrew
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"# 3. Instalar Docker
    brew install --cask docker
    
    # 4. Verificar Swift
    swift --version  # Deve mostrar Swift 5.9+
    ```
    

- **Instalar Insomnia**
    
    ```
    # Download: https://insomnia.rest/download
    # Ou usar curl/Postman
    ```
    

## **Setup do Projeto**

### **1. Clone e Build**

```
- Clone
git clone [URL_DO_REPOSITORIO]
cd <nome pasta>

- Build com Docker (funciona em qualquer OS)
docker compose build

- OU Build local (apenas macOS com Xcode)
swift build

- Rodar com Docker (funciona em qualquer OS)
docker compose run app

- OU Rodar local (apenas macOS com Xcode)
swift run
```

### **2. Verificação da Instalação**

```
- Projeto deve estar rodando em localhost:8080
curl http://localhost:8080/hello
- Resposta esperada: "Hello, world!"

- Verificar database
docker ps
- Deve mostrar containers: app + postgres
```

### **3. Database Setup**

```
- Migrations executam automaticamente no startup
- Para resetar database (se necessário):
docker compose down -v
docker compose build
```

### **4. Testando a API**

```
- 1. Health check
curl http://localhost:8080/hello

- Ou utilize o Insomnia/Postman
```

## **Dúvidas Frequentes**

- **Preciso instalar PostgreSQL separado?** R: Não! O Docker Compose já inclui postgres container.
- **Posso usar outro editor além do Xcode?** R: Sim! VS Code com Swift extension funciona bem.
- **Como fazer debug de SQL queries?** R: Adicione `.enableLogging()` nas queries Fluent.
- **E se eu não souber Swift?** R: Sem problema! A sintaxe é similar a outras linguagens. Foque primeiro na lógica.

Em caso de dúvidas sobre a instalação, verifique a documentação do Vapor e Docker 

[https://docs.vapor.codes/](https://docs.vapor.codes/)

https://docs.docker.com/desktop/setup/install/mac-install/

---

# Roteiro de Aprendizado

## Parte 1: Fundamentos e Setup

### Etapa 1: Environment Setup

- [ ]  Instalar Xcode pelo link:  [https://apps.apple.com/br/app/xcode/](https://apps.apple.com/br/app/xcode/id497799835?l=en-GB&mt=12)
- [ ]  Instalar Vapor e Brew pelo link: [https://docs.vapor.codes/](https://docs.vapor.codes/)

### Etapa 1: Arquivos

Quando o projeto é criado alguns arquivos são gerados automaticamente, sendo eles o entrypoint, configure e routes. Abaixo explicaremos mais sobre cada um.

- **Entrypoint:**  É uma ferramenta para configurar contêineres do Docker. Ele define o comando padrão que é executado quando um contêiner é iniciado a partir de uma imagem, definindo sua função principal.
- **Configure:**  Esse arquivo contem a função `configure(_:)`, que é chamada no entrypoint, essa função é usada para configurar a aplicação. Nesse arquivo devem ser registradas as rotas, migrations, banco de dados, provedores e outros. Abaixo há um exemplo de implementação do arquivo:
    
    ```swift
    public func configure(_ app: Application) async throws {
    
    		app.databases.use(DatabaseConfigurationFactory.postgres(configuration: .init(
            hostname: Environment.get("DATABASE_HOST") ?? "localhost",
            port: Environment.get("DATABASE_PORT").flatMap(Int.init(_:)) ?? SQLPostgresConfiguration.ianaPortNumber,
            username: Environment.get("DATABASE_USERNAME") ?? "vapor_username",
            password: Environment.get("DATABASE_PASSWORD") ?? "vapor_password",
            database: Environment.get("DATABASE_NAME") ?? "vapor_database",
            tls: .prefer(try .init(configuration: .clientDefault)))
        ), as: .psql)
    
        let corsConfiguration = CORSMiddleware.Configuration(
            allowedOrigin: .all,
            allowedMethods: [.GET, .POST, .PUT, .PATCH, .DELETE],
            allowedHeaders: [.accept, .authorization, .contentType, .origin, .xRequestedWith, .userAgent]
        )
        
        let cors = CORSMiddleware(configuration: corsConfiguration)
    
    		app.middleware.use(cors, at: .beginning)
        app.migrations.add(UserMigration())
        app.migrations.add(CreateAppointment())
    
        // register routes
        try routes(app)
    ```
    

- **Routes:** esse arquivo possui a função `routes(_:)`. Esse método é chamado no final de `configure(_:)` para registrar as rotas da sua `Application`
    
    ```jsx
    func routes(_ app: Application) throws {
        app.get { req async in
            "It works!"
        }
    
        app.get("hello") { req async -> String in
            "Hello, world!"
        }
     }
    ```
    

### Etapa 2: Conceitos Vapor

- [ ]  Entender MVC pattern
- [ ]  Estudar Fluent ORM basics
- [ ]  Conceitos de Routes, Controllers e Endpoints

### Etapa 2.1: Estruturação do Projeto

Dentro do projeto do backend nós usamos três estruturas principais, os Models, as Migrations, os DTO’s e os Controllers. Abaixo explicaremos um pouco mais sobre cada um.

- **Model:**  Cada  `Model` corresponde a uma tabela do seu banco de dados, define a estrutura e propriedades dos dados dessa tabela.  Observe o modelo abaixo:
    
    ```swift
    final class User: Model, @unchecked Sendable, Content{
        /// The schema name for the user table.
        static let schema = "TB_users"
        /// Unique identifier for the user.
        @ID(key: .id)
        var id: UUID?
        /*User Atributes*/
        @Field(key: "name")
        var name: String
        
        @Field(key: "email")
        var email: String
        
        @Field(key: "password")
        var password: String
    ```
    

- **Migration:** O Fluent usa as Migrations para fazer o gerenciamento do banco de dados. Uma observação importante é que a sua Migration deve ser idêntica ao seu Model. As Migrations definem como as tabelas do banco de dados devem ser criadas e alteradas, se os campos devem ser obrigatórios, quais os tipos de dado armazenados em cada campo e etc.
    
    Essas estruturas também garantem que o modelo esteja sincronizado com o esquema do banco de dados. Observe o modelo abaixo:
    
    ```swift
    /// control system for your database, defining the change an undo it
    struct UserMigration: AsyncMigration {
    		func prepare(on database: any Database) async throws {
    				try await database.schema("TB_users")
                .id()
                /// The full name of the user.
                .field("name", .string, .required)
                /// The email address of the user, must be unique.
                .field("email", .string, .required)
                /// The encrypted password of the user.
                .field("password", .string, .required)
        }
        
        /// Undo the change made in `prepare`, if possible.
        /// - Parameter database: where the data is stored
        func revert(on database: any Database) async throws {
            try await database.schema("TB_users").delete()
        }
    }
    ```
    
- **Data Transfer Object:** DTO consiste na transferencia de dados entre as camadas de uma aplicação. Ele agrupa dados em um conjunto de atributos, sem conter lógica de negócio, a fim de otimizar a transmissão destes
    
    ```jsx
    /// A DTO is a type that represents what a client should send or receive.
    struct UserDTO: Authenticatable, Content {
        ///User Atributes
        var id: UUID?
        var name: String?
        var email: String?
        var password: String?
     }
    ```
    

### Etapa 3: Database e Models

- [ ]  Entender PostgreSQL relationships
- [ ]  Estruturar Models
- [ ]  Executar Migrations

---

## Parte 2: Desenvolvimento Hands-on

### Etapa 1: Primeira Feature

- [ ]  Implementar endpoint simples
- [ ]  Implementar CRUDs simples
- [ ]  Testar com Insomnia/Postman
- [ ]  Fazer code review

Exemplo da implementação da função Create no controller de Usuário:

```swift
 /// Creates a new user in data base
 /// - Parameter req: HTTP Request
 /// - Returns: userDTO
 @Sendable
    func create(req: Request) async throws -> User.Public {
        try UserDTO.Create.validate(content: req)
        let create = try req.content.decode(UserDTO.Create.self)
        guard create.password == create.confirmedPassword else{
            throw Abort(.badRequest, reason: "password doesn't match")
        }
        
        let user = try User(
            name: create.name,
            email: create.email,
            password: Bcrypt.hash(create.password),
        )
        
        try await user.save(on: req.db)
        return user.convertToPublic()
    }
```

Exemplo da implementação das função Get no controller de Usuário:

```swift
/// Fetches all users in data base
/// - Parameter req: HTTP Request
/// - Returns: A list of usersDTO
    func index(req: Request) async throws -> [UserDTO] {
        try await User.query(on: req.db).all().map { $0.toDTO() }
    }
```

Exemplo da implementação das função Update no controller de Usuário:

```jsx
/// Updates a user's name
/// Expects JSON body: { "id": UUID, "name": String }
func updateUserName(req: Request) async throws -> UserDTO {
    // Define a minimal request body
    struct UpdateNameBody: Content {
        let id: UUID
        let name: String
    }
    // Decode request body
    let body = try req.content.decode(UpdateNameBody.self)
    
    // Find the user by ID
    guard let user = try await User.find(body.id, on: req.db) else {
        throw Abort(.notFound, reason: "User not found")
    }
    
    // Update and persist
    user.name = body.name
    try await user.update(on: req.db)
    
    // Return updated DTO
    return user.toDTO()
}
```

Exemplo da implementação das função Update no controller de Usuário:

```jsx
/// Deletes an user object
/// - Parameter req: HTTP Request
/// - Returns: HTTP code
func delete(req: Request) async throws -> HTTPStatus {
    guard let user = try await User.find(req.parameters.get("id"), on: req.db) else {
        throw Abort(.notFound)
    }
    try await user.delete(on: req.db)
    return .ok
}
```

---

## Recursos de Estudo

### Swift/Vapor

- [[Vapor Documentation](https://docs.vapor.codes/)](https://docs.vapor.codes/)
- [[Swift by Sundell](https://www.swiftbysundell.com/)](https://www.swiftbysundell.com/)

### Database/Fluent

- [[Fluent Documentation](https://docs.vapor.codes/fluent/overview/)](https://docs.vapor.codes/fluent/overview/)
- [[PostgreSQL Tutorial](https://www.postgresqltutorial.com/)](https://www.postgresqltutorial.com/)

### API Testing

- [[Insomnia Download](https://insomnia.rest/download)](https://insomnia.rest/download)
- [[Postman Download](https://www.postman.com/downloads/)](https://www.postman.com/downloads/)

---

## Autores:

Dayo Araújo - https://www.linkedin.com/in/dayo-araujo/

Carolina Sun - https://www.linkedin.com/in/carolina-sun/

Rafael Neves - https://www.linkedin.com/in/rafael-oneves/