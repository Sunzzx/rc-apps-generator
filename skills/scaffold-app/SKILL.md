# Scaffold App

This skill generates a complete Rocket.Chat App skeleton from a natural language description.

## When to Use
When the user asks to create a new Rocket.Chat App, e.g.:
- "Create a poll app for Rocket.Chat"
- "Generate a new App that forwards messages to Slack"
- "Build a Rocket.Chat App for ticket management"

## Steps
1. Ask the user for: App name, description, desired functionality
2. Determine which handlers are needed based on description
3. Generate `app.json` manifest using the template
4. Generate the main App class with appropriate handler interfaces
5. Generate handler implementations
6. Generate `tsconfig.json` and `package.json`
7. Initialize the project structure

## Templates
Use the Handlebars templates in `templates/` directory:
- `app.json.hbs` — App manifest
- `entry-class.ts.hbs` — Main App class
- `handler.ts.hbs` — Handler scaffold

## Output Structure
```
<app-name>/
├── app.json
├── package.json
├── tsconfig.json
├── icon.png
├── src/
│   ├── <AppName>.ts          # Main App class
│   ├── commands/             # Slash commands
│   ├── handlers/             # Event handlers
│   ├── endpoints/            # HTTP endpoints
│   └── lib/                  # Shared utilities
└── tests/
    └── *.test.ts
```
