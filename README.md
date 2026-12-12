# Klarr MCP server

Public documentation and client configuration examples for the **Klarr** remote MCP server.

- **Endpoint:** `https://www.klarr.net/mcp`
- **Transport:** Streamable HTTP (stateless, `POST` with JSON responses)
- **Authorization:** OAuth 2.1 with PKCE (S256). No API key, no client ID or secret to paste.
- **Registry:** `net.klarr/klarr` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=klarr)
- **Docs:** [Klarr AI connector help page (English)](https://www.klarr.net/aide/en/connecteur-ia) · [French](https://www.klarr.net/aide/connecteur-ia)
- **Website:** [klarr.net](https://www.klarr.net/en)

> This repository contains documentation and configuration examples only. The server itself is hosted by Klarr; there is nothing to install or run locally.

## What it is

[Klarr](https://www.klarr.net/en) is an all-in-one platform for independent restaurants: commission-free online bookings, a website with the menu and allergens, the Google Business Profile and reviews, social posts, and table or takeaway ordering. It also measures whether the restaurant is recommended when diners ask AI assistants where to eat, and shows what to fix.

The MCP server lets a restaurant owner connect their Klarr account to the AI assistant they already use and manage the restaurant by talking to it:

- "What do I have tonight?"
- "Accept Saturday's request."
- "Close the terrace this evening."
- "We're out of quenelles tonight."
- "Reply to this week's reviews."

The AI prepares and carries out most of the work; the restaurant owner stays in control.

## Connecting

The address is the same for every assistant and every restaurant: `https://www.klarr.net/mcp`.

When the assistant first connects, a Klarr page opens. The user signs in if needed (email, Google or Apple), reviews what the assistant will be able to do, and clicks **Authorize**. The link then stays active and the assistant renews it on its own.

| Assistant | Where to add it |
|---|---|
| Claude | Open Klarr in the Claude directory and click Connect, or Settings → Connectors → Browse, search for "Klarr" |
| ChatGPT | Plugins → Add → Add a custom MCP server |
| Grok | Settings → Connect Apps → Add a custom connector (at the bottom) |
| Manus | Connectors → Add custom connector |
| Mistral's Le Chat | Sidebar → Context → Connectors → Connect → Add connector → custom |
| Claude Code | `claude mcp add --transport http klarr https://www.klarr.net/mcp`, then run `/mcp` in a session to sign in |
| Cursor | Add the server to `mcp.json` (see [examples](#configuration-examples)) |

Most assistants require a paid plan on their side to add a custom connector. On Klarr's side, the connector is included at no extra cost. Using it requires a Klarr account ([free trial, no credit card](https://www.klarr.net/en)).

Menus in assistants change over time; the [help page](https://www.klarr.net/aide/en/connecteur-ia) is the reference.

## Configuration examples

All examples are in `examples/`. None of them contains a key or a secret: authentication happens through the OAuth sign-in.

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "klarr": {
      "url": "https://www.klarr.net/mcp"
    }
  }
}
```

### Claude Code (`.mcp.json` at the project root)

```json
{
  "mcpServers": {
    "klarr": {
      "type": "http",
      "url": "https://www.klarr.net/mcp"
    }
  }
}
```

Claude Code reads an entry with a `url` but no `type` as a stdio server, so keep `"type": "http"`.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "klarr": {
      "type": "http",
      "url": "https://www.klarr.net/mcp"
    }
  }
}
```

### Clients that only support local (stdio) servers

[`mcp-remote`](https://github.com/punkpeye/mcp-remote) can bridge a stdio-only client to the remote server. It opens the OAuth sign-in in the browser on first use.

```json
{
  "mcpServers": {
    "klarr": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.klarr.net/mcp"]
    }
  }
}
```

## Authentication details

Discovered from the server's public metadata (no account needed to read it):

| Item | Value |
|---|---|
| Protected resource metadata | `https://www.klarr.net/.well-known/oauth-protected-resource/mcp` |
| Authorization server metadata | `https://www.klarr.net/.well-known/oauth-authorization-server` |
| Flow | Authorization code with PKCE (`S256`), plus refresh tokens |
| Client registration | Dynamic client registration and Client ID Metadata Documents |
| Token endpoint auth | `none` (public clients) |
| Scope | `klarr` |
| Token transport | `Authorization: Bearer` header |

A request without a valid token gets `401 Unauthorized` with a `WWW-Authenticate` header pointing to the protected resource metadata, so compliant clients discover the sign-in flow automatically.

Each person signs in with their own Klarr account. The assistant has exactly the same rights as the account that authorized it: a staff account that cannot edit the menu or reviews in the web app cannot do it through the assistant either.

To check the metadata yourself:

```bash
curl -s https://www.klarr.net/.well-known/oauth-protected-resource/mcp
curl -s https://www.klarr.net/.well-known/oauth-authorization-server
```

To open the server in the [MCP Inspector](https://github.com/modelcontextprotocol/inspector), choose **Streamable HTTP**, enter `https://www.klarr.net/mcp`, and complete the OAuth sign-in with a Klarr account.

## Tools

Tool names are in French. Grouped as shown on the server's public landing page:

| Area | Tools |
|---|---|
| Restaurant | `liste_etablissements`, `fiche_etablissement`, `modifier_description`, `horaires`, `modifier_horaires`, `faq`, `gerer_faq` |
| Today | `briefing_du_jour`, `resultats` |
| Bookings | `reservations`, `demandes_en_attente`, `repondre_demande`, `creneaux`, `creer_reservation`, `gerer_reservation`, `fermer`, `rouvrir`, `liste_attente`, `reservations_par_canal`, `statistiques_reservations`, `fiche_client` |
| Reviews and messages | `avis_google`, `repondre_avis`, `messages`, `conversation`, `repondre_message` |
| Menu and orders | `carte`, `ajouter_plat`, `modifier_plat`, `photo_plat`, `plat_epuise`, `commandes`, `pause_commandes` |
| Visibility and content | `visibilite_ia`, `preparations`, `traiter_preparation`, `publier_post`, `ajouter_photo`, `articles`, `ecrire_article`, `publier_article` |
| Marketing | `campagnes`, `preparer_campagne`, `bons_cadeaux` |

In short:

- **Read (changes nothing):** today's briefing, bookings for a day, pending requests, the waitlist, orders, the menu, Google reviews, Instagram and Messenger messages, what Klarr has prepared, Google ranking and AI visibility, where bookings come from, statistics, a guest's profile, the FAQ, articles, opening hours.
- **Act (always after the user's OK):** create, change or cancel a booking, mark an arrival or a no-show; accept or decline a request; block a day, a service, a time or an area, then reopen; add, edit or remove a dish, change its price, allergens or photo, mark it sold out; pause online orders; reply to a Google review or a message; publish or schedule a post, approve what Klarr has prepared; edit the restaurant description or the FAQ; write and publish an article; prepare an email campaign as a draft (sending is always done by the owner, on klarr.net).

Users can write in any language: the assistant reads Klarr and answers in theirs. Review replies go out in the language of the review.

## Safeguards

- **Nothing goes out without the owner's OK.** Klarr asks the assistant to show each action (the text of a reply, the booking to create, the dish to change) and wait for a "yes".
- **Same rights as the account.** Permissions follow the Klarr account that authorized the assistant.
- **No campaign sent from the assistant.** Drafts only.
- **Revoking access.** Remove Klarr from the assistant's connectors, or contact Klarr to cut all current access.
- **The assistant's answers are its own.** Read them as you would a colleague's.

## About Klarr

- Web, iPhone and iPad ([App Store](https://apps.apple.com/us/app/klarr-restaurant/id6817190928)), and Android ([Google Play](https://play.google.com/store/apps/details?id=net.klarr.app))
- Plans: Reservations €29, Visibility €37.50, Reservations + Visibility €59 per month excl. VAT. Free trial, no credit card, no commitment. Self-service, no demo required.
- Available in English, French, German and Chinese.
- Published by EDIREF, a Paris-based company (since 2008).

## License

The documentation and examples in this repository are released under the [MIT License](LICENSE). Klarr itself is a hosted service and is not open source.
