# jeder-nextjs-template

Minimal Next.js 14 + shadcn starter template for Jeremy Eder's web projects.

## Quick Clone

```bash
git clone https://github.com/jeremyeder/jeder-nextjs-template my-project
cd my-project
rm -rf .git && git init
npm install && npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the result.

## What's Included

- **Next.js 14** - App router, TypeScript, React Server Components
- **shadcn/ui** - Pre-installed components (button, input, card, dialog, dropdown-menu, sonner)
- **Tailwind CSS** - Utility-first styling
- **TypeScript** - Strict mode enabled
- **ESLint + Prettier** - Pre-configured linting

## Documentation

See `CLAUDE.md` for:
- Full documentation
- When to use this template
- Available patterns and customization checklist
- Development standards

## Adding More Components

```bash
npx shadcn@latest add <component-name>
```

See [shadcn/ui](https://ui.shadcn.com/docs/components) for available components.

## Template Philosophy

This template is **intentionally minimal**. Start with a clean foundation and add patterns as you need them. Reference existing projects (like `command-center`) for implementation patterns.
