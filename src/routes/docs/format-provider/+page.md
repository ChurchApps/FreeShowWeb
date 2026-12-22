---
title: Custom Service Provider API
description: Build a custom service provider endpoint that syncs services and songs into FreeShow.
---

# Custom Service Provider API

> Connect any planning or service management tool to FreeShow using a simple two-endpoint JSON API.

:::admonition type=note
Work in progress.
:::

In FreeShow, go to **settings>Connection**, click **Connect to Custom provider**, and enter your **Endpoint URL** and optional **API key**.

## Authentication

Providers can use either a **Bearer API key** (default) or **OAuth2 + PKCE** for per-user sign-in.

-   **Bearer token**: If the user enters an API key, FreeShow sends:

```text
Authorization: Bearer <apiKey>
```

-   **OAuth2 + PKCE (optional)**: Return an `auth` object from `GET {endpoint}/manifest` and FreeShow will open the browser sign-in flow automatically (redirect URI: `http://localhost:5504/auth/complete`) and refresh tokens when expired.

```json
{
	"name": "My Service Provider",
	"website": "https://myprovider.com",
	"auth": {
		"type": "oauth2_pkce",
		"client_id": "freeshow",
		"authorization_url": "https://myprovider.com/oauth/authorize",
		"token_url": "https://myprovider.com/oauth/token",
		"scopes": ["services"]
	}
}
```

## Endpoints

### `GET {endpoint}/manifest`

Called when connecting to verify the endpoint and get the provider's display name.

```json
{
	"name": "My Service Provider",
	"website": "https://myprovider.com"
}
```

-   `name` _(optional)_: Displayed in FreeShow settings and used as the project category name. Defaults to the endpoint hostname.
-   `website` _(optional)_: Adds a quick-launch link button in FreeShow settings.

### `GET {endpoint}/services`

Called on sync (and on startup when auto-sync is enabled) to pull services/projects and songs.

Optional query parameters that FreeShow may send:

-   `from`: ISO date string to filter upcoming services.
-   `limit`: Maximum number of services to return.
-   `id`: Fetch a single service by ID.

Returns either `{ "services": [...] }` or a top-level JSON array `[...]`.

```json
{
	"services": [
		{
			"id": "svc-1",
			"title": "Sunday Service",
			"scheduled_time": "2026-12-27T10:00:00Z",
			"folder": ["Campus A"],
			"items": [
				{
					"id": "item-1",
					"type": "song",
					"title": "Amazing Grace",
					"artist": "John Newton",
					"ccli_number": "22025",
					"key": "G",
					"lyrics": "Amazing grace, how sweet the sound\nThat saved a wretch like me\n\nTwas grace that taught my heart to fear\nAnd grace my fears relieved"
				},
				{
					"id": "item-2",
					"type": "header",
					"title": "Welcome"
				},
				{
					"id": "item-3",
					"type": "text",
					"title": "Announcements",
					"description": "Join us for coffee after service."
				}
			]
		}
	]
}
```

## Fields

### Service

| Field            | Type               | Description                                          |
| ---------------- | ------------------ | ---------------------------------------------------- |
| `id`             | `string`           | Required unique service ID.                          |
| `title`          | `string`           | Project name shown in FreeShow.                      |
| `scheduled_time` | `string \| number` | Optional ISO date string or timestamp.               |
| `updated_at`     | `string \| number` | Optional last-modified ISO date string or timestamp. |
| `folder`         | `string[]`         | Optional folder path inside the project list.        |
| `items`          | `array`            | Ordered list of service items.                       |

### Item

| Field         | Type     | Description                                                                                                                                     |
| ------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`          | `string` | Required unique item ID.                                                                                                                        |
| `type`        | `string` | `"song"`, `"header"`, `"section"`, `"text"`, or `"other"`. `"header"` and `"section"` become project section dividers; all others become shows. |
| `title`       | `string` | Item title.                                                                                                                                     |
| `description` | `string` | Optional notes, or fallback body text if `lyrics` is empty.                                                                                     |
| `artist`      | `string` | Optional song artist metadata.                                                                                                                  |
| `ccli_number` | `string` | Optional CCLI number metadata.                                                                                                                  |
| `key`         | `string` | Optional musical key metadata.                                                                                                                  |
| `lyrics`      | `string` | Optional lyrics. Separate slides with a blank line (`\n\n`). A first line like `[Chorus]` or `Verse 1` sets the slide group label.              |
