# SonarQube — Análise de código local

## Antes de começar

1 - Colar projeto na dentro da pasta src



## Iniciar aplicação

**1. Subir o SonarQube, banco de dados e sonar-scanner**
```bash
docker compose up -d
```

Aguarde ~1 minuto e acesse: **http://localhost:9000**
Login/Senha: `admin` / `admin`

**2. Criar projeto na plataforma**

**2.1. Salve o nome do projeto `Project key` no arquivo .env na variável SONAR_PROJECT_KEY**

Após criar o projeto, na tela de analisar projeto selecione a opção
`Local`

**3. Crie o token e salve no arquivo .env na variável SONAR_TOKEN**

**4. Analisar o projeto** (rode sempre que quiser ver os resultados)
```bash
docker compose -f docker-compose.yml up sonar-scanner
```

**5. Ver os resultados**

Acesse http://localhost:9000 e clique no nome do seu projeto.


## Para parar o SonarQube
```bash
docker compose down
```
> Os dados ficam salvos nos volumes do Docker. Ao subir novamente com `docker compose up -d`, tudo estará como antes.


Edite o arquivo `.env` e preencha as informações do seu projeto:

| Variável             | O que é                                          | Exemplo          |
|----------------------|--------------------------------------------------|------------------|
| `SONAR_TOKEN`        | Token de acesso (Obter na plataforma)                     | —                |
| `SONAR_PROJECT_KEY`  | Identificador do projeto (Obter na plataforma)   | `minha-api`      