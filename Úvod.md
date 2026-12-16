# MCP server Psího hotelu Chýně

Psí hotel Chýně se nachází v Chýni u Prahy v České republice. Jeho veřejný server využívá protokol MCP (Model Context Protocol) a poskytuje informace o hotelu, ověřuje dostupnost, počítá orientační ceny a odesílá nezávazné poptávky.

## Připojení

- Adresa MCP: `https://psihotelchyne.cz/mcp`
- Přenos: MCP Streamable HTTP
- Přístup: Přihlášení ani klíč API nepotřebujete.

## Nástroje

| Nástroj | Co dělá |
| --- | --- |
| `get_hotel_info` | Vrátí služby, pokoje, aktuální ceny, velikosti psů, pravidla sezóny a kontaktní údaje. |
| `check_availability` | Zjistí, ve kterých dnech zadaného období je služba plně obsazená nebo uzavřená a co hotel v tom termínu nenabízí. |
| `get_price_quote` | Vrátí orientační cenu nebo cenové rozpětí podle termínu a psů, pro každý nabízený pokoj nebo pro službu bez pokojů, a dostupnost ve stejném termínu. |
| `send_inquiry` | Odešle hotelu nezávaznou poptávku za osobu, kterou zastupujete. |

**Nevolejte `send_inquiry` na zkoušku. Nástroj odešle hotelu skutečnou poptávku.** K vyzkoušení použijte [ukázkový server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-PUBLIC/tree/main/example-server), který odeslání jen předstírá.

Před skutečnou poptávkou ukažte dané osobě souhrn a požádejte o výslovný souhlas. Celý rozhovor popisuje [průvodce pro agenty AI](Pr%C5%AFvodce-pro-agenty-AI).

Poptávka obsahuje osobní údaje. Jak s nimi hotel nakládá, najdete v [zásadách ochrany osobních údajů](https://psihotelchyne.cz/soukromi).

## Stránky

- [Průvodce pro agenty AI](Pr%C5%AFvodce-pro-agenty-AI)
- [Parametry nástrojů a jejich odpovědi (anglicky)](Tools)
- [Změny živého serveru podle verzí (anglicky)](Live-server-changelog)
- [České README](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-PUBLIC/blob/main/README.cs.md), [ukázkový server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-PUBLIC/tree/main/example-server) a [licence](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-PUBLIC/blob/main/LICENSE) na GitHubu
- [English](Home)
