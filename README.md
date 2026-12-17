# aisles-mens-clothing

The official CLI and JavaScript client for [Aisles Men's Clothing](https://aislesinventory-mens-clothing.com/): men's clothing in stock and prices across stores. Read-only, no key.

```sh
npx -y aisles-mens-clothing search "hoodie" --city chicago
npx -y aisles-mens-clothing ask "where can I buy hoodie in miami"
```

```js
const { createClient } = require('aisles-mens-clothing');
const aisles = createClient(); // https://aislesinventory-mens-clothing.com
const r = await aisles.search({ q: 'hoodie', city: 'chicago' });
```

API docs: https://aislesinventory-mens-clothing.com/developers · OpenAPI: https://aislesinventory-mens-clothing.com/openapi.json · MCP: https://aislesinventory-mens-clothing.com/mcp
