# Smithery

https://smithery.ai/skills

## Common commands

- `smithery skill search [query]`
- `smithery skill add <skill>`

**Note: CLI does not provide option to install to a location so you need to move it afterwards.**

### Alternative API

```bash
curl --request GET \
  --url https://api.smithery.ai/skills \
  --header 'Authorization: Bearer <token>'
```

#### Query Parameters

- **q**: string – Search query for full-text and semantic search across skill names and descriptions.
- **category**: string – Filter by skill category (e.g. 'code', 'data', 'web').
- **namespace**: string – Filter by the namespace that owns the skill.
- **verified**: boolean – Filter by whether the skill's namespace is verified.
- **page**: integer – Page number (1-indexed).
- **pageSize**: integer – Number of results per page (default 20, max 100).

#### Authorization

Use environment variable `SMITHERY_API_KEY` as Bearer token.
