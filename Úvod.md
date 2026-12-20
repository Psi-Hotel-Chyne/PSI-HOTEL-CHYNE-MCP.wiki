# MCP server Psího hotelu Chýně

[![MCP Observatory risk grade](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/badge/risk-square.svg)](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/security)
[![Better Stack Badge](https://incidents.betterstack.com/status-badges/v1/monitor/37bc9.svg)](https://incidents.betterstack.com/?utm_source=status_badge)
[![MCP Observatory: known vulnerabilities](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/badge/vulns-square.svg)](https://mcpobservatory.com/servers/github:Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/security)
[![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0.1%2Fservers%2Fcz.psihotelchyne%252Fdog-hotel%2Fversions%2Flatest&query=%24.server.version&label=MCP+Registry&color=2ea44f&prefix=v)](https://registry.modelcontextprotocol.io/v0.1/servers/cz.psihotelchyne%2Fdog-hotel/versions/latest)
[![Toolpulse](https://toolpulse.avanciq.com/badge/cz-psihotelchyne-dog-hotel-7b9efa.svg)](https://toolpulse.avanciq.com/s/cz-psihotelchyne-dog-hotel-7b9efa/)
[![Toolpulse seal](https://toolpulse.avanciq.com/seal/cz-psihotelchyne-dog-hotel-7b9efa.svg)](https://toolpulse.avanciq.com/api/seal/cz-psihotelchyne-dog-hotel-7b9efa)

Psí hotel Chýně se nachází v Chýni u Prahy v České republice. Jeho veřejný server využívá protokol MCP (Model Context Protocol) a poskytuje informace o hotelu, ověřuje dostupnost, počítá orientační ceny, připravuje odkaz na formulář a odesílá nezávazné poptávky.

## Připojení

- Adresa MCP: `https://psihotelchyne.cz/mcp`
- Přenos: MCP Streamable HTTP
- Přístup: Přihlášení ani klíč API nepotřebujete.

## Nástroje

| Nástroj | Název | Jen pro čtení | Popis |
| --- | --- | --- | --- |
| `get_hotel_info` | Informace o hotelu | Ano | Vrátí služby hotelu, pokoje s cenami za 24 hodin v Kč, velikostní kategorie psů, pravidla sezóny a příplatky, kontaktní údaje a odkazy na poptávkový formulář, ceník a podmínky. |
| `check_availability` | Ověření dostupnosti | Ano | Zjistí, ve kterých dnech zadaného období je služba plně obsazená nebo uzavřená. |
| `get_price_quote` | Orientační výpočet ceny | Ano | Vrátí orientační cenu pro každý nabízený pokoj, nebo pro službu bez pokojů, jako rozpětí od `czk` do `czkMax` podle termínu, počtu psů a známých údajů o velikosti, hárání a agresivitě vůči jiným psům. Součástí je dostupnost ve stejném termínu. |
| `prepare_inquiry_form` | Příprava poptávkového formuláře | Ano | Sestaví odkaz na formulář hotelu pouze z údajů o pobytu. |
| `send_inquiry` | Odeslání nezávazné poptávky | Ne | Odešle hotelu nezávaznou poptávku za osobu, kterou zastupujete. |

**Nevolejte `send_inquiry` na zkoušku. Nástroj odešle hotelu skutečnou poptávku.** K vyzkoušení použijte [ukázkový server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/tree/main/example-server), který odeslání jen předstírá.

Ptejte se po jedné otázce, nabídněte možnosti a přeskočte už zodpovězené otázky. Na časy, další pobyty a slevový kód se ptejte jen na vyžádání. Kontaktní údaje člověka nepatří do žádného ze čtyř nástrojů pro čtení ani do URL. Používejte jen [uvedená pole](Tools).

1. Proberte nabídku. Než si vyžádáte jméno, telefon nebo e-mail, získejte souhlas s jejich použitím pro tuto poptávku.
2. **Bez jasného souhlasu** použijte `prepare_inquiry_form` pouze s údaji o pobytu. Soukromý odkaz `inquiry` předejte beze změny a vysvětlete každé vynechané pole v `omitted`. Člověk doplní kontakt a odešle formulář sám. Vytvořením odkazu nic neodesíláte hotelu ani nerezervujete.
3. **Se souhlasem** zjistěte kontakt a pak požádejte o samostatné schválení celého souhrnu. Teprve po schválení nastavte `confirmedByUser` na `true` a jednou zavolejte `send_inquiry`. Vznikne nezávazná poptávka. Rezervaci může potvrdit jen hotel.

Poptávka obsahuje osobní údaje. Jak s nimi hotel nakládá, najdete v [zásadách ochrany osobních údajů](https://psihotelchyne.cz/soukromi).

Zranitelnosti hlaste soukromě podle [bezpečnostních zásad](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/blob/main/SECURITY.md#česky).

## Verze

[Vydání na GitHubu a ukázkový server 2.13.2](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/releases/tag/v2.13.2) · [Poslední popsaná změna MCP 2.13.2](Live-server-changelog). Verzi běžícího serveru uvádí `serverInfo.version` v odpovědi na `initialize`.

## Stránky

- [Připojení a příklady](Připojení-a-příklady)

- [Průvodce pro agenty AI](Pr%C5%AFvodce-pro-agenty-AI)
- [Parametry nástrojů a jejich odpovědi (anglicky)](Tools)
- [Změny živého serveru podle verzí (anglicky)](Live-server-changelog)
- [České README](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/blob/main/README.cs.md), [ukázkový server](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/tree/main/example-server) a [licence](https://github.com/Psi-Hotel-Chyne/PSI-HOTEL-CHYNE-MCP/blob/main/LICENSE) na GitHubu
- [English](Home)
