# 🚀 CryptoTracker API

API REST desenvolvida com FastAPI que consome a CoinGecko API para fornecer informações sobre criptomoedas, implementando Design Patterns e boas práticas de desenvolvimento.

## 📋 Sobre o Projeto

O CryptoTracker é uma API intermediária que facilita o consumo de dados da CoinGecko, adicionando funcionalidades como cache inteligente, sistema de favoritos e cotações em tempo real. O projeto foi desenvolvido com foco em **arquitetura limpa** e **design patterns**.

## ✨ Funcionalidades

- ✅ Listar criptomoedas disponíveis
- ✅ Obter detalhes de uma criptomoeda específica
- ✅ Consultar cotação atual em dólar (USD)
- ✅ Sistema de favoritos (adicionar/remover/listar)
- ✅ Cache inteligente para otimizar requisições
- ✅ Documentação automática com Swagger

## 🏗️ Design Patterns Implementados

### 1. **Repository Pattern**
Separa a lógica de acesso a dados (CoinGecko API e Banco de Dados) da lógica de negócio, facilitando manutenção e testes.

```
repositories/
├── coin_repository.py      # Acesso à CoinGecko API
└── favorite_repository.py  # Acesso ao SQLite
```

### 2. **Strategy Pattern**
Permite alternar entre diferentes estratégias de cache (Redis ou In-Memory) sem modificar o código principal.

```
strategies/
├── cache_strategy.py       # Interface base
├── redis_cache.py          # Implementação Redis
└── memory_cache.py         # Implementação In-Memory
```

### 3. **Singleton Pattern**
Garante uma única instância do cliente HTTP para reutilizar conexões e melhorar performance.

```python
# Uma única instância compartilhada
http_client = HTTPClient()
```

## 🛠️ Tecnologias Utilizadas

- **[FastAPI](https://fastapi.tiangolo.com/)** - Framework web moderno e rápido
- **[SQLAlchemy](https://www.sqlalchemy.org/)** - ORM para Python
- **[SQLite](https://www.sqlite.org/)** - Banco de dados leve
- **[Pydantic](https://docs.pydantic.dev/)** - Validação de dados
- **[HTTPX](https://www.python-httpx.org/)** - Cliente HTTP assíncrono
- **[Redis](https://redis.io/)** (opcional) - Cache distribuído

## 📁 Estrutura do Projeto

```
cryptotracker-api/
│
├── app/
│   ├── main.py                 # Aplicação FastAPI
│   ├── config.py               # Configurações
│   ├── database.py             # Configuração do banco
│   │
│   ├── models/
│   │   └── favorite.py         # Modelo SQLAlchemy
│   │
│   ├── schemas/
│   │   ├── coin.py             # Schemas Pydantic
│   │   └── favorite.py
│   │
│   ├── repositories/
│   │   ├── coin_repository.py
│   │   └── favorite_repository.py
│   │
│   ├── strategies/
│   │   ├── cache_strategy.py
│   │   ├── redis_cache.py
│   │   └── memory_cache.py
│   │
│   ├── services/
│   │   ├── coin_service.py
│   │   └── favorite_service.py
│   │
│   └── routers/
│       ├── coins.py
│       └── favorites.py
│
├── tests/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## 🚀 Como Executar

### Pré-requisitos

- Python 3.10+
- pip ou poetry

### Instalação

1. Clone o repositório:
```bash
git clone https://github.com/victorkelvind/cryptotracker-api.git
cd cryptotracker-api
```

2. Crie um ambiente virtual:
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows
```

3. Instale as dependências:
```bash
pip install -r requirements.txt
```

4. Configure as variáveis de ambiente:
```bash
cp .env.example .env
# Edite o arquivo .env com suas configurações
```

5. Execute a aplicação:
```bash
uvicorn app.main:app --reload
```

6. Acesse a documentação:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## 📌 Endpoints da API

### Criptomoedas

#### `GET /api/v1/coins`
Lista as principais criptomoedas.

**Query Parameters:**
- `limit` (opcional): Número de resultados (padrão: 10, máx: 100)
- `page` (opcional): Página (padrão: 1)

**Response:**
```json
{
  "data": [
    {
      "id": "bitcoin",
      "symbol": "btc",
      "name": "Bitcoin",
      "image": "https://...",
      "current_price": 45000.50,
      "market_cap": 850000000000
    }
  ],
  "total": 100,
  "page": 1,
  "limit": 10
}
```

#### `GET /api/v1/coins/{coin_id}`
Obtém detalhes de uma criptomoeda específica.

**Response:**
```json
{
  "id": "bitcoin",
  "symbol": "btc",
  "name": "Bitcoin",
  "description": "...",
  "market_data": {
    "current_price": 45000.50,
    "market_cap": 850000000000,
    "total_volume": 25000000000
  }
}
```

#### `GET /api/v1/coins/{coin_id}/price`
Obtém a cotação atual em dólar (USD).

**Response:**
```json
{
  "coin_id": "bitcoin",
  "symbol": "BTC",
  "price_usd": 45000.50,
  "last_updated": "2025-11-19T10:30:00Z"
}
```

### Favoritos

#### `POST /api/v1/favorites`
Adiciona uma criptomoeda aos favoritos.

**Request Body:**
```json
{
  "coin_id": "bitcoin"
}
```

#### `GET /api/v1/favorites`
Lista todas as criptomoedas favoritas com preços atualizados.

**Response:**
```json
{
  "favorites": [
    {
      "id": 1,
      "coin_id": "bitcoin",
      "symbol": "BTC",
      "name": "Bitcoin",
      "current_price": 45000.50,
      "added_at": "2025-11-19T10:00:00Z"
    }
  ]
}
```

#### `DELETE /api/v1/favorites/{coin_id}`
Remove uma criptomoeda dos favoritos.

## 🧪 Testes

```bash
pytest
```

## 🔧 Configuração

Crie um arquivo `.env` na raiz do projeto:

```env
# CoinGecko API
COINGECKO_BASE_URL=https://api.coingecko.com/api/v3

# Cache Strategy (memory ou redis)
CACHE_STRATEGY=memory
CACHE_TTL=300

# Redis (se usar redis)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0

# Database
DATABASE_URL=sqlite:///./cryptotracker.db
```

## 📚 Aprendizados e Conceitos

Este projeto demonstra:

- ✅ Arquitetura em camadas (Repository, Service, Router)
- ✅ Injeção de dependências
- ✅ Design Patterns aplicados em contexto real
- ✅ Cache para otimização de performance
- ✅ Validação de dados com Pydantic
- ✅ Documentação automática
- ✅ Código limpo e manutenível

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests.

## 📝 Licença

Este projeto está sob a licença MIT.

## 👤 Autor

**Victor Kelvin**
- GitHub: [@victorkelvin](https://github.com/victorkelvin)
- LinkedIn: [victor-kelvin](https://linkedin.com/in/victor-kelvin)

---

⭐ Se este projeto te ajudou, considere dar uma estrela!