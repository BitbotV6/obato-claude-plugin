# Obato plugin voor Claude

Zoek boten te koop en te huur, jachthavens en live Europese marktdata rechtstreeks vanuit Claude. Deze plugin bundelt de publieke Obato MCP-server met een skill die Claude leert hoe je goed zoekt op [Obato](https://obato.eu), de watersportmarktplaats van Europa.

## Wat zit erin

- **MCP-server `obato`** (remote, streamable HTTP, geen authenticatie nodig): 11 read-only tools, waaronder `search_boats`, `get_boat_details`, `get_market_stats`, `compare_brands`, `search_rentals`, `find_marina_with_amenities` en `ask_bo`, Obato's AI-bootexpert.
- **Skill `boten-zoeken`**: gebruiksinstructies zodat Claude de juiste tool kiest, exacte marktcijfers rapporteert en altijd naar de listing op obato.eu linkt.

Endpoint: `https://lxwmpzawnvyyljpqjqmx.supabase.co/functions/v1/obato-mcp`

## Installatie

- **Cowork**: installeer het aangeleverde `.plugin`-bestand, of installeer via de plugin directory zodra de plugin daar gepubliceerd is.
- **Claude Code**: `claude plugin install obato@<marketplace>` zodra gepubliceerd, of lokaal testen met `claude --plugin-dir <pad-naar-deze-map>`.
- Geen API-keys of omgevingsvariabelen nodig.

## Gebruik

Stel gewoon een vraag, bijvoorbeeld: "Zoek een sloep tot 30.000 euro in Friesland", "Wat kost een gemiddelde zeilboot in Nederland?", "Vergelijk Bavaria met Beneteau" of "Welke jachthavens in Zeeland hebben brandstof en wifi?".

## Data en voorwaarden

Alle tools zijn read-only en gebruiken uitsluitend publieke marktplaatsdata. Prijzen in EUR. `ask_bo` is gelimiteerd tot 5 aanvragen per minuut per IP. Transacties lopen altijd via [obato.eu](https://obato.eu).

Meer info: [Verbind Obato met je AI-assistent](https://obato.eu/verbind-je-ai-assistent)
