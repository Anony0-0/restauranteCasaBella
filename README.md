# Restaurante Italiano Casa Bella

Sistema completo de gestão para um restaurante fictício, desenvolvido como **projeto extensionista acadêmico**. O projeto reúne um **site com área do cliente e painel administrativo** (Java + JSP), uma **API REST** e um **aplicativo mobile (Flutter)** para uso dos funcionários.

---

## 📑 Sumário

- [Visão geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Banco de dados](#-banco-de-dados)
- [Como executar](#-como-executar)
- [API REST](#-api-rest)
- [Aplicativo mobile](#-aplicativo-mobile)
- [Capturas de tela](#-capturas-de-tela)
- [Melhorias futuras](#-melhorias-futuras)
- [Autores](#-autores)

---

## 🔎 Visão geral

O sistema atende a três perfis de uso:

| Perfil | Acesso | O que faz |
|---|---|---|
| **Visitante** | Site público | Conhece o restaurante, vê o cardápio, cria conta e faz login |
| **Cliente** | Área do cliente (web) | Solicita, edita e cancela reservas de mesa e gerencia seus dados |
| **Funcionário** | Painel de gerenciamento (web) e app mobile | Gerencia pedidos, reservas, clientes, produtos e funcionários |

O login é único: ao entrar, o sistema procura o e-mail primeiro na tabela de **funcionários** e depois na de **clientes**, e redireciona cada um para a sua área.

---

## ✨ Funcionalidades

### Site público
- Página inicial com apresentação, endereço, telefone e horários de funcionamento
- Cardápio (`cardapio.html`)
- Cadastro de novos clientes e tela de login

### Área do cliente
- Visualização das próprias reservas
- Solicitação de nova reserva (data, horário e número de pessoas)
- Edição e cancelamento das próprias reservas
- Edição dos dados pessoais e alteração de senha

### Regras de reserva
- Máximo de **6 pessoas** por reserva (grupos maiores devem ligar para o restaurante)
- A data e o horário precisam ser **futuros**
- **Fechado às segundas-feiras**
- Dias úteis: reservas das **18h às 22h**; fins de semana: das **12h às 22h**
- A mesa é atribuída automaticamente, conforme a disponibilidade e a capacidade
- O sistema impede que o mesmo cliente tenha duas reservas em horários muito próximos
- Toda reserva nasce como **Pendente** e fica aguardando confirmação da equipe

### Painel de gerenciamento (funcionários)
O painel (`/PainelGerenciamento`) é organizado em abas, todas com busca:

- **Pedidos**: filtro por status (em preparo, concluído, cancelado) e por mesa; criação de pedidos, adição e remoção de itens, finalização e cancelamento
- **Reservas**: cadastro, edição, confirmação de chegada, conclusão e cancelamento
- **Clientes**: cadastro, edição, alteração de senha e exclusão
- **Funcionários**: cadastro, edição e exclusão
- **Produtos**: cadastro, edição, exclusão e controle de disponibilidade

### Aplicativo mobile
- Login de funcionários integrado à API
- Catálogo com busca e filtro por categoria, carrinho e total do pedido
- Seleção de mesas e criação de pedidos
- Acompanhamento de status, alteração de quantidades, remoção de itens e cancelamento
- Consulta e confirmação de reservas

---

## 🛠 Tecnologias

**Backend / Web**
- Java (Servlets e JSP) com **Jakarta EE 11** (`jakarta.jakartaee-web-api 11.0.0`)
- Maven (com Maven Wrapper) e empacotamento em **WAR**
- JDBC com **MySQL Connector/J 8.3.0** (padrão DAO)
- Jakarta JSON (Eclipse Parsson 1.1.7) para as respostas da API
- HTML, CSS e JSP no front-end

**Banco de dados**
- MySQL (InnoDB, `utf8mb4`), com *constraints*, chaves estrangeiras e *triggers*

**Mobile**
- Flutter / Dart (Android, iOS, Web e Desktop)
- Pacotes: `http`, `shared_preferences`, `crypto`

---

## 📁 Estrutura do repositório

```
restauranteCasaBella/
├── BDCasaBella.sql                  # Script completo do banco de dados
├── README.md
├── CasaBellaProjeto/                # Aplicação web + API (Maven / WAR)
│   ├── pom.xml
│   ├── mvnw, mvnw.cmd               # Maven Wrapper
│   └── src/main/
│       ├── java/
│       │   ├── controle/            # Servlets (telas) e APIs REST
│       │   └── dao/                 # Acesso ao banco (DAOs + conexão)
│       ├── resources/META-INF/      # beans.xml, persistence.xml e cópia do SQL
│       └── webapp/
│           ├── index.html, cardapio.html, cadastro.html
│           ├── login.jsp, cadastroCliente.jsp, reservas.jsp, mensagens.jsp
│           ├── areaCliente.jsp      # Área do cliente
│           ├── areaCliente/         # Edição de dados e de reservas do cliente
│           ├── gerenciamento.jsp    # Painel dos funcionários
│           ├── gerenciamentoAdmins/ # Telas de cadastro/edição do painel
│           ├── main.css
│           └── WEB-INF/web.xml
└── mobile/
    ├── api_service.dart             # Cliente HTTP da API (cópia de referência)
    └── restauranteCasaBella-mobile.zip   # Projeto Flutter completo
```

### Camadas do backend (`src/main/java`)

| Pacote | Classe | Responsabilidade |
|---|---|---|
| `controle` | `ControleLogin` | Login/logout web e redirecionamento por perfil |
| `controle` | `ControleCliente`, `ControleFuncionario`, `ControleProduto`, `ControleReserva`, `ControlePedidos` | CRUD e regras de cada módulo |
| `controle` | `PainelGerenciamento` | Carrega todos os dados do painel e aplica filtros/buscas |
| `controle` | `ApiLoginMobile`, `ApiProdutos`, `ApiReservas`, `ApiPedidos` | Endpoints REST consumidos pelo app |
| `controle` | `CorsFilter` | Libera CORS em `/api/*` (usado para rodar o Flutter no navegador) |
| `dao` | `ClientesDao`, `FuncionariosDao`, `ProdutosDao`, `ReservasDao`, `PedidosDao`, `ItensPedidoDao` | Consultas SQL via JDBC |
| `dao` | `ConexaoBD` | Conexão com o MySQL |

---

## 🗄 Banco de dados

O script `BDCasaBella.sql` cria o banco **`BDcasaBella`** do zero (ele apaga e recria as tabelas) e insere dados de exemplo.

**Tabelas**

| Tabela | Descrição |
|---|---|
| `clientes` | Clientes do restaurante (e-mail único) |
| `funcionarios` | Equipe, com `usermobi` (usuário do app) e cargo |
| `produtos` | Itens do cardápio, com categoria, preço e disponibilidade |
| `mesas` | Mesas e suas capacidades |
| `reservas` | Reservas com horário, quantidade de pessoas, mesa e status |
| `pedidos` | Pedidos vinculados a cliente, mesa e reserva |
| `itens_pedido` | Itens de cada pedido (quantidade e preço unitário) |

**Triggers:** três *triggers* (`INSERT`, `UPDATE` e `DELETE` em `itens_pedido`) recalculam automaticamente o `valor_total` do pedido.

**Categorias de produtos:** Massas, Pizzas, Risotos, Saladas, Sobremesas, Bebidas, Vinhos, Entradas, Pratos prontos, Individuais e Infantil.

---

## 🚀 Como executar

### Pré-requisitos
- **JDK 17 ou superior**
- **Maven** (ou use o `mvnw` incluído no projeto)
- **MySQL 8+**
- Um servidor compatível com **Jakarta EE 11 / Servlet 6.1**, como Apache Tomcat 11, GlassFish 8 ou Payara 7
- (Opcional) **Flutter SDK** para o app mobile

### 1. Banco de dados
Importe o script no MySQL:

```bash
mysql -u root -p < BDCasaBella.sql
```

Crie também um usuário com acesso ao banco `BDcasaBella`.

### 2. Configurar a conexão
Edite `CasaBellaProjeto/src/main/java/dao/ConexaoBD.java` com os dados do **seu** MySQL:

```java
private static final String URL = "jdbc:mysql://localhost:3306/BDcasaBella";
private static final String USUARIO = "seu_usuario";
private static final String SENHA = "sua_senha";
```

> Por padrão, o projeto aponta para um servidor MySQL da equipe. Para rodar localmente, é obrigatório trocar esses valores.

### 3. Compilar
```bash
cd CasaBellaProjeto
./mvnw clean package        # Windows: mvnw.cmd clean package
```
O arquivo gerado será `target/CasaBellaProjeto-1.0-SNAPSHOT.war`.

### 4. Implantar
Copie o `.war` para o servidor de aplicações (por exemplo, a pasta `webapps` do Tomcat) e inicie-o. A aplicação ficará disponível em:

```
http://localhost:8080/CasaBellaProjeto-1.0-SNAPSHOT/
```

Rotas principais:

| Rota | Descrição |
|---|---|
| `/index.html` | Página inicial |
| `/cardapio.html` | Cardápio |
| `/login.jsp` | Login |
| `/cadastro.html` | Cadastro de cliente |
| `/ControleReserva?origem=listarMinhas` | Área do cliente |
| `/PainelGerenciamento` | Painel dos funcionários |

---

## 🔌 API REST

Base: `http://SEU_IP:8080/CasaBellaProjeto-1.0-SNAPSHOT/api`

As respostas são em JSON e os parâmetros são enviados como `application/x-www-form-urlencoded`.

| Método | Endpoint | Parâmetros | Descrição |
|---|---|---|---|
| `POST` | `/login` | `usermobi`, `senha` | Login do funcionário. Retorna `nome`, `cargo`, `email` e `usermobi` (`401` se inválido) |
| `GET` | `/produtos` | `todos=true` *(opcional)* | Lista os produtos (por padrão, apenas os disponíveis) |
| `GET` | `/reservas` | `status` *(opcional)* | Lista as reservas, com filtro por status |
| `POST` | `/reservas` | `acao=confirmar` ou `acao=cancelar`, `id` | Confirma ou cancela uma reserva |
| `GET` | `/pedidos` | `id` *(opcional)* | Lista os pedidos ou detalha um pedido |
| `POST` | `/pedidos` | `id_reserva` ou `id_mesa` | Cria um pedido e retorna `id_pedido` |
| `POST` | `/pedidos/itens` | `id_pedido`, `id_produto`, `quantidade` | Adiciona um item ao pedido |
| `POST` | `/pedidos/itens/remover` | `id_pedido`, `id_itens` | Remove um item do pedido |
| `POST` | `/pedidos/status` | `id_pedido`, `status` (`Concluido` ou `cancelado`) | Atualiza o status do pedido |

---

## 📱 Aplicativo mobile

O app Flutter está compactado em `mobile/restauranteCasaBella-mobile.zip`. Ele segue o padrão **MVC**:

```
lib/
├── models/         # Cliente, Usuario, Produto, Mesa, Reserva, Pedido, ItemPedido
├── controllers/    # Catálogo, mesas, pedidos e reservas
├── repositories/   # Persistência local (SharedPreferences)
├── servicos/       # api_service.dart (backend) e cozinha_service.dart
└── telas/          # Login, início, cardápio, mesas, pedidos, reservas, acompanhamento
```

### Executar
```bash
unzip mobile/restauranteCasaBella-mobile.zip
cd restauranteCasaBella-mobile
flutter pub get
flutter run
```

Antes de executar, ajuste o endereço do servidor em `lib/servicos/api_service.dart`, substituindo o IP pelo da máquina onde o backend está rodando (em emulador Android, normalmente `10.0.2.2`):

```dart
http://SEU_IP:8080/CasaBellaProjeto-1.0-SNAPSHOT/api
```

> Parte dos dados de mesas e pedidos do app funciona em modo de demonstração, salva localmente no dispositivo. O app não acessa o banco diretamente: toda validação passa pela API.

---

## 🖼 Capturas de tela

**Tela de introdução**

<img width="1877" height="924" alt="Tela de introdução" src="https://github.com/user-attachments/assets/728de5bf-5ba3-4fd9-9f29-50210c47074a" />

**Painel de gerenciamento: Pedidos**

<img width="1863" height="928" alt="Tabela de pedidos" src="https://github.com/user-attachments/assets/76f477cc-de9f-47f3-ba6f-2035ab9ab030" />

**Painel de gerenciamento: Clientes**

<img width="1863" height="929" alt="Tabela de clientes" src="https://github.com/user-attachments/assets/9c0a68a1-99e6-48b2-98f6-8b1d976a3ab1" />

**Painel de gerenciamento: Reservas**

<img width="1557" height="907" alt="Tabela de reservas" src="https://github.com/user-attachments/assets/52d6ea70-ba56-49c1-8a35-2f31cadfe649" />

**Painel de gerenciamento: Funcionários**

<img width="1879" height="927" alt="Tabela de funcionários" src="https://github.com/user-attachments/assets/b281c67d-0773-4842-90e9-4003d58e4541" />

**Tela de login**

<img width="1861" height="927" alt="Tela de login" src="https://github.com/user-attachments/assets/80cae7f2-567a-4541-90bc-78a0998781a4" />

**Tela de cadastro**

<img width="1861" height="929" alt="Tela de cadastro" src="https://github.com/user-attachments/assets/715c81e1-4bf6-4d82-ac10-51ada7663ace" />

---

## 🔮 Melhorias futuras

- Página de log de ações no sistema
- Armazenar senhas com hash (por exemplo, BCrypt) em vez de texto simples
- Mover as credenciais do banco para variáveis de ambiente ou arquivo de configuração
- Proteger as rotas `/api/*` e o painel com autenticação por sessão ou token (JWT)
- Usar HTTPS em produção
- Testes automatizados

---

## 👥 Autores

- Alana Rafaela (https://github.com/Anony0-0)

- Christhian Kauã 

- Elenice Alexandre (https://github.com/elenicealexandresantos-beep)

- Gabriel de Souza

- Guilherme Cosme

- Guilherme Francisquini

- Gustavo Hitzschky 
  
- Juan Leite (https://github.com/JuanLeite7)

- Leonardo Barreto

- Patricia Kaiane
  
---

📚 Projeto desenvolvido para fins acadêmicos (projeto extensionista de faculdade).
