# Telegram Weather Chatbot (n8n)

## Descrição

Este projeto implementa um chatbot no Telegram com **n8n** que recebe
mensagens no formato `Cidade,UF`, consulta a **OpenWeather API** e
responde com a temperatura atual da cidade.

Exemplo de sucesso:

`🌤️ A temperatura em Belo Horizonte é de 25°C.`

Exemplo de erro:

`❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).`

------------------------------------------------------------------------

## Requisitos

-   n8n\
-   Telegram Bot Token\
-   OpenWeather API key\
-   Docker (opcional para execução local)

------------------------------------------------------------------------

## Variáveis de Ambiente

O workflow utiliza estas variáveis:

-   `OPENWEATHER_API_KEY`
-   `TELEGRAM_BOT_TOKEN`

Exemplo de `.env`:

``` env
OPENWEATHER_API_KEY=your_openweather_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
```

------------------------------------------------------------------------

## Parâmetros de Entrada

Formato esperado da mensagem no Telegram:

`Cidade,UF`

Exemplos:

-   `Sao Paulo,SP`
-   `Curitiba,PR`
-   `Fortaleza,CE`

------------------------------------------------------------------------

## Como importar o workflow

1.  Inicie o **n8n**.
2.  Abra o editor do n8n.
3.  Importe o arquivo:

```{=html}
<!-- -->
```
    workflow-chatbot-telegram.json

4.  Configure a credencial do Telegram nos nós:

-   `Telegram Trigger`
-   `Telegram Send (Success)`
-   `Telegram Send (Error)`

5.  Para ambiente **self-hosted**, garanta que a variável
    `OPENWEATHER_API_KEY` esteja disponível no ambiente do n8n.

6.  Para **n8n Cloud**, configure o nó `HTTP Request (OpenWeather)` com
    uma credencial `Query Auth`:

Name: `appid`\
Value: sua chave da OpenWeather

Remova o parâmetro `appid` manual do nó ao usar essa credencial.

7.  Ative ou publique o workflow.

------------------------------------------------------------------------

## Execução local com Docker

Para rodar localmente com Docker:

``` bash
docker compose up -d
```

Depois abra no navegador:

    http://localhost:5678

------------------------------------------------------------------------

## Webhook do Telegram para Localhost

Para uso local com `Telegram Trigger`, o n8n precisa estar acessível por
uma **URL HTTPS pública**, pois o Telegram não envia webhooks para
`localhost`.

Fluxo recomendado para execução local:

1.  Inicie o n8n com Docker.

2.  Inicie um túnel HTTPS público com **ngrok**:

``` bash
ngrok http 5678
```

3.  Copie a URL HTTPS gerada pelo ngrok.

4.  Atualize `WEBHOOK_URL` no arquivo `docker-compose.yml`.

5.  Reinicie o container:

``` bash
docker compose down
docker compose up -d
```

6.  Ative o workflow no n8n.

Sem um túnel HTTPS público, o `Telegram Trigger` não funciona em
ambiente local.

------------------------------------------------------------------------

## Como testar

Envie mensagens para o bot como:

-   `Fortaleza,CE`
-   `São Paulo,SP`
-   `Curitiba,PR`

Resposta esperada:

`🌤️ A temperatura em Fortaleza é de 29°C.`

Exemplo de erro:

Entrada:

`CidadeTeste,XX`

Resposta:

`❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).`

------------------------------------------------------------------------

## Notas

-   O arquivo JSON exportado **não contém tokens nem chaves reais**.
-   Para OpenWeather, o workflow consulta `Cidade,UF,BR` para reduzir
    ambiguidades na busca por cidades brasileiras.
-   Em **n8n Cloud**, a forma mais segura de manter o workflow funcional
    sem expor segredos no JSON é usar uma credencial
    `HTTP Request → Query Auth`.
-   Para execução local com Telegram, `WEBHOOK_URL` deve apontar para
    uma **URL HTTPS pública ativa**.
