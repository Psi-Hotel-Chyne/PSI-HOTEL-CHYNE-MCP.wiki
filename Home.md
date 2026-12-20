# Psí hotel Chýně MCP server

[![MCP Observatory risk grade](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/badge/risk-square.svg)](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/security)
[![Better Stack Badge](https://incidents.betterstack.com/status-badges/v1/monitor/37bc9.svg)](https://incidents.betterstack.com/?utm_source=status_badge)
[![MCP Observatory: known vulnerabilities](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/badge/vulns-square.svg)](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/security)
[![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0.1%2Fservers%2Fcz.psihotelchyne%252Fdog-hotel%2Fversions%2Flatest&query=%24.server.version&label=MCP+Registry&color=2ea44f&prefix=v)](https://registry.modelcontextprotocol.io/v0.1/servers/cz.psihotelchyne%2Fdog-hotel/versions/latest)
[![Toolpulse](https://toolpulse.avanciq.com/badge/cz-psihotelchyne-dog-hotel-7b9efa.svg)](https://toolpulse.avanciq.com/s/cz-psihotelchyne-dog-hotel-7b9efa/)
[![Toolpulse seal](https://toolpulse.avanciq.com/seal/cz-psihotelchyne-dog-hotel-7b9efa.svg)](https://toolpulse.avanciq.com/api/seal/cz-psihotelchyne-dog-hotel-7b9efa)

Psí hotel Chýně is a dog hotel in Chýně near Prague, Czech Republic. Its public Model Context Protocol (MCP) server provides hotel information, checks availability, estimates prices, prepares a form link and sends non-binding inquiries.

## Connection

- MCP endpoint: `https://psihotelchyne.cz/mcp`
- Transport: MCP Streamable HTTP
- Access: No authentication or API key is required.

## Tools

| Tool | Title | Read only | Description |
| --- | --- | --- | --- |
| `get_hotel_info` | Hotel information | Yes | Returns the hotel's services, its rooms with their prices per 24 hours in CZK, the dog size classes, the season rule and surcharges, contact details and links to the inquiry form, price list and terms. |
| `check_availability` | Check availability | Yes | Tells which days of a date range are full or closed for a service. |
| `get_price_quote` | Get an indicative price quote | Yes | Gives an indicative price (a range from czk to czkMax) per offered room, or for a service without rooms, for dates, a number of dogs and, when known, the size, heat answer and aggression-to-dogs answer of each dog, together with the availability of the same dates. |
| `prepare_inquiry_form` | Prepare an inquiry form | Yes | Builds a link to the hotel form from stay details only. |
| `send_inquiry` | Send a non-binding inquiry | No | Sends a non-binding inquiry to the hotel for the person you act for. |

**Do not call `send_inquiry` to test. It sends a real inquiry to the hotel.** To try it, use the [example server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/tree/main/example-server), which only simulates the sending.

Ask one question at a time, offer choices and skip answers already given. Ask about times, extra stays or a promo code only on request. Keep personal contact details out of all four read-only tools and URLs. Use only the fields in [Tools](Tools).

1. Discuss the quote. Before asking for a name, phone number or email address, ask for consent to use them for this inquiry.
2. **No clear consent:** Use `prepare_inquiry_form` with stay details only. Share the private `inquiry` link unchanged and explain each field in `omitted`. The person adds their own contact details and submits the form. Creating the link sends no inquiry and reserves nothing.
3. **With consent:** Collect the contact details, then ask for separate approval of the complete summary. Only after approval, set `confirmedByUser` to `true` and call `send_inquiry` once. This sends a non-binding inquiry. Only the hotel can confirm a booking.

An inquiry contains personal data, and how the hotel handles it is described in the [privacy policy](https://psihotelchyne.cz/en/soukromi).

Report vulnerabilities privately under the [security policy](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/blob/main/SECURITY.md#english).

## Versions

[Documentation and example server 1.3.1](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/blob/main/CHANGELOG.md) · [Latest documented MCP change 2.13.2](Live-server-changelog). Check `serverInfo.version` in the `initialize` response for the running version.

## Pages

- [Connection and examples](Connection-and-examples)

- [Guide for AI agents](Guide-for-AI-agents)
- [Tool parameters and responses](Tools)
- [Changes of the live server by version](Live-server-changelog)
- [README, example server and licence on GitHub](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP)
- [Česky](%C3%9Avod)
