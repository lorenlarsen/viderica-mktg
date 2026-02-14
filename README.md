# Viderica Marketing Site

Marketing website for Viderica — a gamified startup-building platform that helps founding teams navigate the journey from idea to scale.

## Tech Stack

- **Framework**: [Astro](https://astro.build)
- **Deployment**: [Vercel](https://vercel.com)
- **Icons**: [Lucide](https://lucide.dev)
- **Fonts**: Fraunces (display) + DM Sans (body)

## Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Deployment

This site is configured for Vercel deployment. Simply push to your main branch and Vercel will auto-deploy.

### Manual Deploy

```bash
npm run build
vercel deploy --prod
```

## Project Structure

```
├── public/
│   └── favicon.svg
├── src/
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
│       └── index.astro
├── astro.config.mjs
└── package.json
```

## Brand Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Deep Navy | `#0a1628` | Primary text, dark backgrounds |
| Amber | `#f59e0b` | Primary accent |
| Orange | `#ea580c` | Gradient endpoint |
| Surface | `#faf9f7` | Light backgrounds |

## License

Proprietary — Viderica, Inc.
