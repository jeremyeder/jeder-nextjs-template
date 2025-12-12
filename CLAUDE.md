# jeder-nextjs-template

Minimal Next.js 14 + shadcn starter template for web projects.

## What's Included

- **Next.js 14** - App router, TypeScript, React Server Components
- **shadcn/ui** - Pre-installed components (button, input, card, dialog, dropdown-menu, sonner)
- **Tailwind CSS** - Utility-first styling
- **TypeScript** - Strict mode enabled
- **ESLint + Prettier** - Pre-configured linting

## Quick Start

```bash
# Clone template
git clone https://github.com/jeremyeder/jeder-nextjs-template my-new-project
cd my-new-project

# Remove template git history
rm -rf .git
git init
git add .
git commit -m "Initial commit from jeder-nextjs-template"

# Install and run
npm install
npm run dev
```

## When to Use This Template

Use for:
- ✅ Web dashboards and CRUD apps
- ✅ Internal tools
- ✅ Rapid prototypes needing polished UI

Don't use for:
- ❌ Mobile apps (use jeder-expo-template)
- ❌ CLI tools (use jeder-cli-template)
- ❌ Static sites (use vanilla Next.js)

## Patterns Available

This template is intentionally minimal. Add patterns as needed:
- **Form Autosave**: See Memory MCP for implementation guidance
- **Modal Forms**: Dialog component pre-installed, pattern documented in Memory
- **Google Drive Sync**: Reference `/Users/jeder/repos/jobs/command-center`
- **Global Search**: Reference `/Users/jeder/repos/jobs/command-center`

## Customization Checklist

After cloning:
- [ ] Update `package.json` name and description
- [ ] Update `README.md` with project-specific details
- [ ] Configure environment variables in `.env.local`
- [ ] Set up GitHub repo and push
- [ ] Configure Dependabot (GitHub Settings → Security)
- [ ] Add GitHub Actions for CI (optional)

## Development Standards

See `~/.claude/CLAUDE.md` for Jeremy's global development standards:
- Always use feature branches
- Run `npm run lint` before commits
- Use `uv` for any Python tooling

## Adding shadcn Components

```bash
# See available components
npx shadcn@latest add

# Add specific component
npx shadcn@latest add <component-name>
```

## Pre-installed Components

- **button** - Primary UI component for actions
- **input** - Form fields for user input
- **card** - Content containers with header/footer
- **dialog** - Modal dialogs (foundational for Modal Pattern)
- **dropdown-menu** - Navigation and context menus
- **sonner** - Toast notifications (replaces deprecated toast component)
