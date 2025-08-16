# Sistema Zenith – Núcleo de Gestão da SSIA

Este repositório contém um esqueleto funcional do **Zenith**, o sistema de gestão integrado da SSIA. O objetivo deste projeto é servir de base para um ERP modular que possa ser executado tanto em sistemas **Windows** quanto **Linux (Debian)**. Ele demonstra como organizar os módulos principais (financeiro, RH, CRM, suprimentos, documentos e compliance) em uma arquitetura unificada e como consumir APIs públicas de dados.

## Principais características

* **Arquitetura modular** baseada em [FastAPI](https://fastapi.tiangolo.com/), com endpoints separados para cada domínio de negócio.
* **Integração com APIs públicas**. O sistema demonstra como obter cotações de moedas (USD/BRL, EUR/BRL, BTC/BRL) via [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas), horário local via [WorldTimeAPI](https://worldtimeapi.org/) e condições climáticas usando a [Open‑Meteo](https://open-meteo.com/). Os endpoints lidam com erros de rede e tentativas de recuperação.
* **Suporte multiplataforma**: o código é puro Python e utiliza bibliotecas compatíveis com Windows e Linux.
* **Pronto para expansão**: cada módulo possui pontos de extensão para conectar bancos de dados (como PostgreSQL), sistemas de mensagens ou serviços externos.

## Estrutura do projeto

```
zenith_system/
├── app/
│   ├── __init__.py
│   ├── main.py            # Cria a aplicação FastAPI e inclui os roteadores
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── financial.py    # Endpoints do módulo financeiro
│   │   ├── hr.py           # Endpoints do módulo de recursos humanos
│   │   ├── crm.py          # Endpoints do módulo de CRM
│   │   ├── supplies.py     # Endpoints do módulo de suprimentos
│   │   ├── documents.py    # Endpoints do módulo de documentos
│   │   ├── compliance.py   # Endpoints do módulo de compliance (Norma)
│   │   └── market.py       # Endpoints de inteligência de mercado
├── requirements.txt        # Dependências do projeto
└── README.md               # Este documento
```

## Instruções de instalação

1. **Clone** ou copie o diretório `zenith_system` para a máquina desejada.
2. **Crie um ambiente virtual** (opcional, mas recomendado):

```bash
python3 -m venv venv
source venv/bin/activate  # Linux
venv\Scripts\activate    # Windows
```

3. **Instale as dependências**:

```bash
pip install -r requirements.txt
```

4. **Execute a aplicação**:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

5. Acesse a documentação automática em `http://localhost:8000/docs` para explorar e testar os endpoints.

## Expansão futura

Este repositório é apenas um ponto de partida. Para transformá-lo em um ERP completo, considere as seguintes etapas:

1. **Persistência de dados**: adicione uma base de dados PostgreSQL (ou similar) e configure modelos de ORM utilizando [SQLModel](https://sqlmodel.tiangolo.com/). Cada módulo deve ter suas próprias tabelas.
2. **Autenticação e autorização**: implemente um sistema de usuários e permissões (por exemplo, com [FastAPI Users](https://frankie567.github.io/fastapi-users/)).
3. **Serviços assíncronos**: separe os módulos em serviços independentes usando mensageria (RabbitMQ, Kafka) e orquestração via Docker Compose.
4. **Integrações adicionais de API**: conecte-se a bases públicas (como dados abertos do governo, IBGE, portais de transparência), consumindo e normalizando informações conforme a necessidade.

Sinta-se à vontade para adaptar, expandir e evoluir este projeto conforme as necessidades da SSIA.