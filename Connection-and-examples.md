## Endpoint and transport

- Website: [psihotelchyne.cz](https://psihotelchyne.cz)
- MCP endpoint: `https://psihotelchyne.cz/mcp`
- Transport: MCP Streamable HTTP, using JSON-RPC 2.0 over HTTP POST
- Access: No authentication or API key is required.
- Request headers: `Content-Type: application/json` and `Accept: application/json, text/event-stream`
- Response content type: `application/json`

## Add the server to an MCP client

Add a remote server in your MCP client, select Streamable HTTP and set its URL as shown in this example server entry.

```json
{
  "url": "https://psihotelchyne.cz/mcp"
}
```

## Try it safely with the example server

The folder [example-server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-PUBLIC/tree/main/example-server) holds a small MCP server that runs on your computer. It asks the live server for rooms, prices and availability, so you see real data. `send_inquiry` is only simulated there: nothing is sent to the hotel and nothing is stored.

You need Node.js 20 or newer.

```sh
cd example-server
npm ci --ignore-scripts
```

Then add it to your MCP client as a local (stdio) server, with the full path to the file:

```json
{
  "command": "node",
  "args": ["/path/to/example-server/server.mjs"]
}
```

## HTTP examples

An MCP client library does these steps itself.

### Initialize

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"example-client","version":"1.0.0"}}}'
```

### Confirm the initialization

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

The server answers 202 with an empty body.

### List tools

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

### Get an indicative price quote

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_price_quote","arguments":{"from":"2027-02-14","to":"2027-02-16","dogs":1}}}'
```

