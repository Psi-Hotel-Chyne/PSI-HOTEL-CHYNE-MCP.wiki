# Połączenie i przykłady

[English](Connection-and-examples) · [Česky](P%C5%99ipojen%C3%AD-a-p%C5%99%C3%ADklady) · [Slovenčina](SK-Pripojenie-a-pr%C3%ADklady) · **Polski** · [Deutsch](DE-Verbindung-und-Beispiele) · [Українська](UK-%D0%9F%D1%96%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%BD%D1%8F-%D1%82%D0%B0-%D0%BF%D1%80%D0%B8%D0%BA%D0%BB%D0%B0%D0%B4%D0%B8)

[Strona główna](PL-Strona-g%C5%82%C3%B3wna) · **Połączenie i przykłady** · [Poradnik dla agentów AI](PL-Poradnik-dla-agent%C3%B3w-AI) · [Narzędzia](PL-Narz%C4%99dzia) · [Zmiany serwera produkcyjnego](PL-Zmiany-serwera) · [Historia wydań](PL-Historia-wyda%C5%84) · [Bezpieczeństwo](PL-Bezpiecze%C5%84stwo)


## Adres i transport

- Strona internetowa: [psihotelchyne.cz](https://psihotelchyne.cz)
- Punkt końcowy MCP: `https://psihotelchyne.cz/mcp`
- Transport: MCP Streamable HTTP, z użyciem JSON-RPC 2.0 przez HTTP POST
- Dostęp: nie jest wymagane uwierzytelnianie ani klucz API.
- Nagłówki żądania: `Content-Type: application/json` i `Accept: application/json, text/event-stream`
- Typ zawartości odpowiedzi: `application/json`

## Dodawanie serwera do klienta MCP

Należy dodać zdalny serwer w kliencie MCP, wybrać Streamable HTTP i ustawić jego adres URL tak, jak pokazano w tym przykładowym wpisie serwera.

```json
{
  "url": "https://psihotelchyne.cz/mcp"
}
```

## Bezpieczne próby z serwerem przykładowym

Folder [example-server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/tree/main/example-server) zawiera mały serwer MCP działający na komputerze użytkownika. Pyta działający serwer o pokoje, ceny i dostępność, dzięki czemu użytkownik widzi prawdziwe dane. `send_inquiry` jest tam tylko symulowane: nic nie jest wysyłane do hotelu i nic nie jest przechowywane.

Wymagany jest Node.js w wersji 20 lub nowszej.

```sh
cd example-server
npm ci --ignore-scripts
```

Następnie należy dodać go do klienta MCP jako serwer lokalny (stdio), podając pełną ścieżkę do pliku:

```json
{
  "command": "node",
  "args": ["/path/to/example-server/server.mjs"]
}
```

## Przykłady HTTP

Biblioteka klienta MCP wykonuje te kroki sama.

### Inicjalizacja

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"example-client","version":"1.0.0"}}}'
```

### Potwierdzenie inicjalizacji

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Serwer odpowiada kodem 202 z pustym ciałem.

### Lista narzędzi

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

### Pobranie orientacyjnej wyceny

```sh
curl --request POST 'https://psihotelchyne.cz/mcp' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-06-18' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_price_quote","arguments":{"from":"2027-02-14","to":"2027-02-16","dogs":1}}}'
```


### Przygotowanie formularza bez wysyłania zapytania

Przykład wykorzystuje fikcyjne dane pobytu. Przekaż link `inquiry` bez zmian i wyjaśnij pola `omitted`. Link niczego nie rezerwuje.

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "prepare_inquiry_form",
    "arguments": {
      "service": "stay",
      "from": "2027-02-14",
      "to": "2027-02-16",
      "variant": "classic",
      "dogCount": 1,
      "dogs": [
        {
          "name": "Rex",
          "breed": "mix",
          "size": "medium",
          "sex": "male",
          "bite": "no"
        }
      ],
      "language": "pl"
    }
  }
}
```

## Jak wyglądają odpowiedzi

To przykładowe odpowiedzi z 16 grudnia 2026 r. Serwer zawsze zwraca aktualne wartości.

**`get_hotel_info`**, pokoje:

| Pokój | Cena za 24 godziny | Psy objęte | Spacery dziennie | Codzienne zdjęcie |
| --- | --- | --- | --- | --- |
| Classic | 550 CZK | 1 | 0 | Nie |
| Premium | 650 CZK | 1 | 1 | Tak |
| Suite | 1,100 CZK | 2 | 0 | Nie |
| VIP (cały dom, wszystko w cenie) | 2,200 CZK | 2 | 2 | Tak |

Dodatkowy spacer ponad liczbę wliczoną w pokój kosztuje 200 CZK za psa w każdym pokoju, także w VIP.

**`check_availability`**, od 14 do 16 lutego 2027 (serwer odpowiada po angielsku):

> No full or closed day in this range. Occupancy: low. [...] Nothing is reserved.

**`get_price_quote`**, jeden pies, od 14 do 16 lutego 2027 (serwer odpowiada po angielsku):

> Indicative price for 1 dog(s), 2027-02-14 to 2027-02-16: Classic 1 100 to 2 510 Kč; Premium 1 300 to 2 710 Kč; VIP 4 400 Kč. [...] The price is indicative and nothing is reserved.

Cena jest zakresem, ponieważ nie podano wielkości psa ani odpowiedzi o cieczce.
