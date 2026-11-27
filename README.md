<div align="center">

# Hospital ERP

### Sistema web para gerenciamento de médicos e consultas hospitalares

Aplicação desenvolvida como trabalho da disciplina **Desenvolvimento Web III**.

</div>

---

## Sobre o projeto

O Hospital ERP é uma aplicação web para organizar informações de um hospital em um só lugar. Permite autenticar usuários e realizar operações de cadastro, consulta, atualização e remoção lógica de **médicos** e **consultas**. A interface é renderizada no servidor e se comunica com uma API REST.

## Funcionalidades

- Autenticação com token JWT.
- Cadastro e gerenciamento de médicos, com nome, CRM e especialidade.
- Cadastro e gerenciamento de consultas, com paciente, data, valor, médico responsável e indicação de realização.
- Interface com páginas para listar, cadastrar, editar e visualizar registros.
- Persistência dos dados em PostgreSQL.

## Tecnologias

| Tecnologia | Uso no projeto |
|---|---|
| **Node.js** | Ambiente de execução JavaScript do backend e do servidor de interface. |
| **Express** | Criação dos servidores HTTP, rotas da API e páginas. |
| **Nunjucks** | Templates usados para renderizar as páginas HTML no servidor. |
| **PostgreSQL 16** | Banco relacional que armazena usuários, médicos e consultas. |
| **Docker** | Empacota os serviços e suas dependências em containers. |
| **Docker Compose** | Configura e inicia a aplicação e seus serviços em conjunto. |
| **JWT (`jsonwebtoken`)** | Geração e validação dos tokens de autenticação. |
| **bcryptjs** | Comparação de senhas armazenadas com hash. |
| **pg** | Conexão do Node.js com o PostgreSQL. |
| **dotenv** | Carregamento de configurações e credenciais a partir do `.env`. |

## 🐳 Aplicação containerizada

A aplicação é **containerizada**: o Docker Compose coordena quatro serviços — frontend, backend, PostgreSQL e pgAdmin — ligados por uma rede interna. O banco e os dados do pgAdmin usam volumes para persistência.

## 🚀 Como executar

### Pré-requisitos

- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/) com o Docker Compose disponível (`docker compose`)

### 1. Clone o repositório

```bash
git clone https://github.com/LeonardoTeixeiraa/controle_hospitais_erp.git
cd controle_hospitais_erp
```

### 2. Configure as variáveis de ambiente

Crie o arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```
Antes de iniciar, abra `.env` e substitua as senhas de exemplo (`DB_PASSWORD` e `PGADMIN_DEFAULT_PASSWORD`) e defina um valor próprio e seguro para `JWT_SECRET`. O arquivo `.env` contém credenciais locais e não deve ser compartilhado.

### 3. Crie as tabelas do banco de dados:
Acesse o PgAdmin4 no navegador:
- **pgAdmin:** [http://localhost:8081](http://localhost:8081)

(O pgAdmin é uma ferramenta opcional para administração do banco. As credenciais de acesso são as definidas em `PGADMIN_DEFAULT_EMAIL` e `PGADMIN_DEFAULT_PASSWORD` no `.env`.)

Execute o SQL dentro do arquivo em `backend/databaseConfig.sql` dentro do postgres (Pode ser via PgAdmin) para fazer a criação das tabelas.

### 4. Construa e inicie os containers

```bash
docker compose up -d --build
```

Confira o estado dos serviços e os logs, se necessário:

```bash
docker compose ps
docker compose logs -f
```

### 5. Acesse no navegador

- **Aplicação:** [http://localhost:40100](http://localhost:40100) — redireciona para a página de login.
- **API:** `http://localhost:40000`

> **Login de demonstração:** `user1` / `1234` (definido pelo script inicial do banco). Troque ou remova essas credenciais antes de usar em qualquer ambiente compartilhado ou de produção.

### Encerrar

```bash
docker compose down
```

Para encerrar e também apagar os dados persistidos do banco e do pgAdmin:

```bash
docker compose down -v
```

> O comando com `-v` remove os volumes e os dados armazenados neles.

## 🔌 Endpoints da API

A API fica disponível em `http://localhost:40000`. As rotas abaixo são definidas no backend. Exceto login e logout, exigem o token JWT no cabeçalho `Authorization: Bearer <token>`; o token emitido pelo login expira em **10 minutos**.

### Autenticação

| Método | Endpoint | Autenticação | Descrição |
|---|---|---|---|
| `POST` | `/login` ou `/Login` | Não | Autentica o usuário e retorna um token JWT. |
| `POST` | `/logout` ou `/Logout` | Não | Retorna a resposta de logout (`auth: false`, `token: null`). |
| `GET` | `/home` | Sim | Verifica o acesso autenticado ao painel e retorna `{ "status": "ok" }`. |

Exemplo de requisição de login:

```json
{
  "username": "user1",
  "password": "1234"
}
```

### Médicos

Todos os endpoints de médicos exigem autenticação.

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/getAllMedicos` | Lista os médicos ativos. |
| `GET` | `/getMedicoByID/:medicoid` | Busca um médico pelo identificador. |
| `POST` | `/insertMedico` | Cadastra um médico. |
| `PUT` | `/updateMedico/:medicoid` | Atualiza os dados de um médico. |
| `DELETE` | `/deleteMedico/:medicoid` | Remove logicamente um médico. |

Corpo esperado para `POST /insertMedico` e `PUT /updateMedico/:medicoid`:

```json
{
  "nome": "Ana Silva",
  "crm": "CRM-12345",
  "especialidade": "Cardiologia"
}
```

### Consultas

Todos os endpoints de consultas exigem autenticação.

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/getAllConsultas` | Lista as consultas ativas. |
| `GET` | `/getConsultaByID/:consultaid` | Busca uma consulta pelo identificador. |
| `POST` | `/insertConsulta` | Cadastra uma consulta vinculada a um médico. |
| `PUT` | `/updateConsulta/:consultaid` | Atualiza os dados de uma consulta. |
| `DELETE` | `/deleteConsulta/:consultaid` | Remove logicamente uma consulta. |

Corpo esperado para `POST /insertConsulta` e `PUT /updateConsulta/:consultaid` (`data_consulta` no formato `AAAA-MM-DD`):

```json
{
  "paciente_nome": "João Santos",
  "data_consulta": "2026-12-10",
  "valor": 250.00,
  "realizada": false,
  "medico_id": 1
}
```

### Cabeçalho de autenticação

Após fazer login, envie o token retornado nas rotas protegidas:

```http
Authorization: Bearer <token>
```

## 🖥️ Páginas do frontend

| Rota | Página |
|---|---|
| `/` | Redireciona para `/login`. |
| `/login` | Tela de login. |
| `/home` | Painel principal. |
| `/medicos` | Listagem de médicos. |
| `/medicos/novo` | Formulário de cadastro de médico. |
| `/medicos/editar/:id` | Formulário de edição de médico. |
| `/medicos/visualizar/:id` | Visualização de médico. |
| `/consultas` | Listagem de consultas. |
| `/consultas/novo` | Formulário de cadastro de consulta. |
| `/consultas/editar/:id` | Formulário de edição de consulta. |
| `/consultas/visualizar/:id` | Visualização de consulta. |

## 📁 Estrutura do projeto

```text
.
├── backend/                  # API Express, autenticação e acesso ao banco
│   ├── consultas/            # Lógica de consultas
│   ├── databaseConfig.sql    # Criação inicial do banco e usuário de demonstração
│   ├── login/                # Autenticação e validação JWT
│   ├── medicos/              # Lógica de médicos
│   └── routes/               # Rotas da API
├── frontend/                 # Aplicação Express e páginas Nunjucks
├── docker-compose.yml        # Orquestração dos containers
├── Dockerfile.backend        # Imagem do backend
├── Dockerfile.frontend       # Imagem do frontend
├── .env.example              # Exemplo de configuração
└── package.json              # Dependências e scripts Node.js
```

---

<p>Projeto acadêmico — Desenvolvimento Web III</p>
