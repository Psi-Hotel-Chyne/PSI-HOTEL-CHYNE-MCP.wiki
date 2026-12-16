## Adresa a způsob připojení

- Web hotelu: [psihotelchyne.cz](https://psihotelchyne.cz)
- Adresa MCP: `https://psihotelchyne.cz/mcp`
- Přenos: MCP Streamable HTTP s protokolem JSON-RPC 2.0 přes HTTP POST
- Přístup: Přihlášení ani klíč API nepotřebujete.
- Hlavičky požadavku: `Content-Type: application/json` a `Accept: application/json, text/event-stream`
- Typ obsahu odpovědi: `application/json`

## Přidání serveru do klienta MCP

V klientovi MCP přidejte vzdálený server, vyberte Streamable HTTP a zadejte adresu podle této ukázkové konfigurace serveru.

```json
{
  "url": "https://psihotelchyne.cz/mcp"
}
```

## Bezpečné vyzkoušení: ukázkový server

Ve složce [example-server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-PUBLIC/tree/main/example-server) je malý MCP server, který běží na vašem počítači. Na pokoje, ceny a obsazenost se ptá živého serveru, takže uvidíte skutečné údaje. `send_inquiry` v něm odeslání jen předstírá: hotelu se nic neodešle a nic se neuloží.

Potřebujete Node.js 20 nebo novější.

```sh
cd example-server
npm ci --ignore-scripts
```

Potom ho přidejte do svého klienta MCP jako místní server (stdio) s úplnou cestou k souboru:

```json
{
  "command": "node",
  "args": ["/cesta/k/example-server/server.mjs"]
}
```

## Příklady požadavků HTTP

Knihovna pro klienty MCP tyto kroky udělá sama.

### Inicializace

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"example-client","version":"1.0.0"}}}'
```

### Potvrzení inicializace

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Server odpoví kódem 202 bez těla.

### Výpis nástrojů

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

### Orientační výpočet ceny

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_price_quote","arguments":{"from":"2027-02-14","to":"2027-02-16","dogs":1}}}'
```

