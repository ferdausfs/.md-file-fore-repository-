# art-bake-up3(2) — Single Markdown Export

This file is a consolidated Markdown export of the ZIP contents. Text/code files are embedded below; binary/image assets are listed separately.

- Root folder: `art-bake-up3(2).zip` extracted contents
- Text/code files included: **54**
- Binary/media files listed: **11**

## File Tree

```text
  - .env.example
  - .gitignore
  - README.md
  - index.html
  - package-lock.json
  - package.json
  - supabase-schema.sql
  - tsconfig.json
  - vite.config.ts
  - .github/
    - workflows/
      - deploy.yml
  - public/
    - favicon.svg
    - logo-bunny.png
    - manifest.json
    - sw.js
    - banners/
      - banner1.jpg
      - banner2.jpg
      - banner3.jpg
    - cakes/
      - butterscotch.png
      - chocolate-truffle.png
      - hero-banner.png
      - logo-cake.png
      - red-velvet.png
      - strawberry-pink.png
  - src/
    - App.tsx
    - index.css
    - main.tsx
    - components/
      - AuthSheet.tsx
      - BottomTabBar.tsx
      - BrandLogo.tsx
      - ChatBot.tsx
      - Header.tsx
      - LocationGate.tsx
      - NotificationsSheet.tsx
      - OccasionIcon.tsx
      - OrderTimeline.tsx
      - PhoneFrame.tsx
      - ProductCard.tsx
      - SearchBar.tsx
      - SectionHeader.tsx
    - hooks/
      - useAuth.ts
      - useCustomers.ts
      - useGallery.ts
      - useLocationGate.ts
      - useOrders.ts
      - useProducts.ts
      - useReviews.ts
    - lib/
      - data.ts
      - store.ts
      - supabase.ts
      - utils.ts
      - zones.ts
    - screens/
      - AdminScreen.tsx
      - CartScreen.tsx
      - CategoriesScreen.tsx
      - CheckoutScreen.tsx
      - CustomizeScreen.tsx
      - HomeScreen.tsx
      - OrdersScreen.tsx
      - ProductScreen.tsx
      - ProfileScreen.tsx
      - SplashScreen.tsx
      - SuccessScreen.tsx
      - TrackingScreen.tsx
      - WishlistScreen.tsx
    - types/
      - index.ts
```

## Binary / Media Assets

- `public/banners/banner1.jpg` (176616 bytes)
- `public/banners/banner2.jpg` (184645 bytes)
- `public/banners/banner3.jpg` (134803 bytes)
- `public/cakes/butterscotch.png` (2360649 bytes)
- `public/cakes/chocolate-truffle.png` (2512165 bytes)
- `public/cakes/hero-banner.png` (2349587 bytes)
- `public/cakes/logo-cake.png` (1825482 bytes)
- `public/cakes/red-velvet.png` (2491886 bytes)
- `public/cakes/strawberry-pink.png` (2811541 bytes)
- `public/favicon.svg` (1101 bytes)
- `public/logo-bunny.png` (1784560 bytes)

## Embedded Text / Code Files

### `.env.example`

```dotenv
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### `.github/workflows/deploy.yml`

```yaml
name: CI / Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - name: Install
        run: npm ci
      - name: Type check
        run: npm run typecheck
      - name: Build
        run: npm run build
        env:
          VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}
      - name: Deploy to Vercel
        if: github.ref == 'refs/heads/main'
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
          working-directory: ./
```

### `.gitignore`

```
node_modules
dist
.env
.env.local
*.tsbuildinfo
.DS_Store
.vercel
```

### `README.md`

```markdown
# 🎂 Bake Art Style

Handcrafted artisan cakes — modern mobile-first ordering app.
**React 19 · Vite 7 · Tailwind 4 · Zustand 5 · Supabase**

## Quick Start

```bash
npm install
cp .env.example .env   # optional — runs in demo mode without
npm run dev
```

## Supabase Setup (optional)

1. Create a project at [supabase.com](https://supabase.com)
2. Run `supabase-schema.sql` in the SQL editor
3. Copy URL + anon key into `.env`

> Without Supabase the app runs fully in demo mode with localStorage persistence
> and a hard-coded OTP `123456`.

## Admin Access

Tap the brand logo **5 times** within 3 seconds → enter PIN (default `1234`).
PIN is editable in the admin Settings tab.

## Deploy (Vercel)

Push to GitHub → import in Vercel → add env vars → auto-deploy.

## Tech Stack

React 19 · Vite 7 · Tailwind 4 (via `@theme` in CSS) · Zustand 5 · Supabase ·
TypeScript 5 · lucide-react · react-hot-toast

## Project Structure

```
src/
├── components/    Reusable UI (Header, ProductCard, PhoneFrame, AuthSheet, ChatBot, ...)
├── screens/       Top-level views (Home, Cart, Checkout, Profile, Wishlist, Admin, ...)
├── hooks/         Data hooks (useAuth, useProducts, useOrders, useReviews, useGallery)
├── lib/           store (Zustand), supabase client, utils, data seeds, zones
└── types/         TypeScript types
```
```

### `index.html`

```html
<!doctype html>
<html lang="bn">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
    <meta name="theme-color" content="#F25E73" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-status-bar-style" content="default" />
    <meta name="apple-mobile-web-app-title" content="Bake Art Style" />

    <title>Bake Art Style — ভালোবাসায় তৈরি প্রিমিয়াম কেক</title>
    <meta name="description" content="Bake Art Style — জন্মদিন, বার্ষিকী ও কাস্টম কেক। ফ্রেশ, প্রিমিয়াম, ভালোবাসায় ডেলিভারি।" />

    <!-- Open Graph -->
    <meta property="og:type" content="website" />
    <meta property="og:title" content="Bake Art Style — ভালোবাসায় তৈরি প্রিমিয়াম কেক" />
    <meta property="og:description" content="জন্মদিন, বার্ষিকী ও কাস্টম কেক। ফ্রেশ, প্রিমিয়াম, ভালোবাসায় ডেলিভারি।" />
    <meta property="og:locale" content="bn_BD" />
    <meta property="og:image" content="/banners/banner1.jpg" />

    <!-- Twitter -->
    <meta name="twitter:card" content="summary_large_image" />
    <meta name="twitter:title" content="Bake Art Style — প্রিমিয়াম কেক" />
    <meta name="twitter:description" content="ভালোবাসায় তৈরি ফ্রেশ কেক।" />
    <meta name="twitter:image" content="/banners/banner1.jpg" />

    <!-- PWA -->
    <link rel="manifest" href="/manifest.json" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />

    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700;9..144,800&family=Great+Vibes&display=swap"
      rel="stylesheet"
    />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

### `package-lock.json`

```json
{
  "name": "react-vite-tailwind",
  "version": "0.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "react-vite-tailwind",
      "version": "0.0.0",
      "dependencies": {
        "@supabase/supabase-js": "^2.108.2",
        "clsx": "2.1.1",
        "lucide-react": "^1.21.0",
        "react": "19.2.6",
        "react-dom": "19.2.6",
        "react-hot-toast": "^2.6.0",
        "tailwind-merge": "3.4.0",
        "zustand": "^5.0.14"
      },
      "devDependencies": {
        "@tailwindcss/vite": "4.1.17",
        "@types/node": "22.19.17",
        "@types/react": "19.2.7",
        "@types/react-dom": "19.2.3",
        "@vitejs/plugin-react": "5.1.1",
        "tailwindcss": "4.1.17",
        "typescript": "5.9.3",
        "vite": "7.3.2",
        "vite-plugin-singlefile": "2.3.0"
      }
    },
    "node_modules/@babel/code-frame": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/code-frame/-/code-frame-7.29.7.tgz",
      "integrity": "sha512-Aup7aUOfpbAUg2ROOJN6Iw5f9DMBlzu0mIkm/malLQFN/YQgO48wCj0Kxa3sEHJvPVFg7siR+qRInwXd2qhQKw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-validator-identifier": "^7.29.7",
        "js-tokens": "^4.0.0",
        "picocolors": "^1.1.1"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/compat-data": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/compat-data/-/compat-data-7.29.7.tgz",
      "integrity": "sha512-locTkQyKvwIEgBzVrn8693ebc97F2U8ZHjbXwDXJ5Fn2TCpNwTlKcaKLkdHop5c/icOFE7qt7Q9JC5hnKNa6Gg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/core": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/core/-/core-7.29.7.tgz",
      "integrity": "sha512-RgHBCvtjbOK2gXSNBNIkNoEc9qoVEtau3hj8gEqKQuL3HZAibKarWFEI3Lfm6EYKkLalOh8eSrj9b+ch9H/VBA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/code-frame": "^7.29.7",
        "@babel/generator": "^7.29.7",
        "@babel/helper-compilation-targets": "^7.29.7",
        "@babel/helper-module-transforms": "^7.29.7",
        "@babel/helpers": "^7.29.7",
        "@babel/parser": "^7.29.7",
        "@babel/template": "^7.29.7",
        "@babel/traverse": "^7.29.7",
        "@babel/types": "^7.29.7",
        "@jridgewell/remapping": "^2.3.5",
        "convert-source-map": "^2.0.0",
        "debug": "^4.1.0",
        "gensync": "^1.0.0-beta.2",
        "json5": "^2.2.3",
        "semver": "^6.3.1"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/babel"
      }
    },
    "node_modules/@babel/generator": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/generator/-/generator-7.29.7.tgz",
      "integrity": "sha512-DkXD5OJQaAQIdZ1bt3UZdEnHAn9Imd3IVBdX03UFe+ony9Ojw5pzr9YVKGDY1jt+Gcn/FnGkNf8r+Vj5NOJWtQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/parser": "^7.29.7",
        "@babel/types": "^7.29.7",
        "@jridgewell/gen-mapping": "^0.3.12",
        "@jridgewell/trace-mapping": "^0.3.28",
        "jsesc": "^3.0.2"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-compilation-targets": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-compilation-targets/-/helper-compilation-targets-7.29.7.tgz",
      "integrity": "sha512-wem6WaBj4NaVYVdNhLPPVacES6ZJ+KBBfSkTMD3YZxbP3rm3Di85tJU5ljaUNhaOynt+Aj0xruhYuzQBt8n71g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/compat-data": "^7.29.7",
        "@babel/helper-validator-option": "^7.29.7",
        "browserslist": "^4.24.0",
        "lru-cache": "^5.1.1",
        "semver": "^6.3.1"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-globals": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-globals/-/helper-globals-7.29.7.tgz",
      "integrity": "sha512-3nQVUAtvkKH9zahfWgw96Jc/uFOmjACE1kQz82E2lqWmHBgjzbNlsC22nuQTfahmWeQtTq5nQ/4Nnd2A1wj4zA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-module-imports": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-module-imports/-/helper-module-imports-7.29.7.tgz",
      "integrity": "sha512-ejHwrQQYcm9xnTivShn2IDOlIzInN34AXskvq9QicvCtEzq1Vzclu/tKF8Jq1Cg8JG2GL6/EmjgsCT7lXepE3g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/traverse": "^7.29.7",
        "@babel/types": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-module-transforms": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-module-transforms/-/helper-module-transforms-7.29.7.tgz",
      "integrity": "sha512-UPUVSyXbOh627KiCIGQSgwWzGeBKLkaJ9PJEdrngIwMSzxLR4jS4+f1f1jb7VzBbg8nFLaYotvVPFCTqdrmTAg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-module-imports": "^7.29.7",
        "@babel/helper-validator-identifier": "^7.29.7",
        "@babel/traverse": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "peerDependencies": {
        "@babel/core": "^7.0.0"
      }
    },
    "node_modules/@babel/helper-plugin-utils": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-plugin-utils/-/helper-plugin-utils-7.29.7.tgz",
      "integrity": "sha512-G7sHYigPY17oO5SYWnfD/0MTBwVR781S/JI643e/JhUYgVgWE/61SoW3NH9KWUKyKq5LVh3npif99Wkt6j86Jw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-string-parser": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-string-parser/-/helper-string-parser-7.29.7.tgz",
      "integrity": "sha512-Pb5ijPrZ89GDH8223L4UP8i6QApWxs04RbPQJTeWDV0/keR2E36MeKnyr6LYmUUvqRRI+Iv87SuF1W6ErINzYw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-validator-identifier": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-validator-identifier/-/helper-validator-identifier-7.29.7.tgz",
      "integrity": "sha512-qehxGkRj55h/ff8EMaJ+cYhyaKlHIxqYDn682wQD7RNp9UujOQsHog2uS0r2vzr4pW+sXf90NeeayjcNaX3fFg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helper-validator-option": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helper-validator-option/-/helper-validator-option-7.29.7.tgz",
      "integrity": "sha512-N9ZErrD+yW5geCDtBqnOoxmR8+tNKiGuxKlDpuJxfsqpa2dFcexaziGAE/qoHLiDDreVNMupxGmSoNlyvsA3gw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/helpers": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/helpers/-/helpers-7.29.7.tgz",
      "integrity": "sha512-1k2lAGRMfHTcwuNYcCNUmaUffmQv8KWMfh2iJUUeRlwlwH4FdNG7mfPI10NPfLHJFThE4Tyr4mv7kTNZOiPuBg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/template": "^7.29.7",
        "@babel/types": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/parser": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/parser/-/parser-7.29.7.tgz",
      "integrity": "sha512-hnORnjP/1P/zFEndoeX+n+t1RwWRJiJpM/jO7FW32Kn9r5+sJB2JWOdYo4L6k78j15eCwY3Gm/7364B1EMwtNg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/types": "^7.29.7"
      },
      "bin": {
        "parser": "bin/babel-parser.js"
      },
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/@babel/plugin-transform-react-jsx-self": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/plugin-transform-react-jsx-self/-/plugin-transform-react-jsx-self-7.29.7.tgz",
      "integrity": "sha512-TL0hMc9xzy86VD31nUiwzd5otRAcyEPcsegCxolO0PvcXuH1v0kECe/UIznYFihpkvU5wg/jk4v0TTEFfm53fw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-plugin-utils": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "peerDependencies": {
        "@babel/core": "^7.0.0-0"
      }
    },
    "node_modules/@babel/plugin-transform-react-jsx-source": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/plugin-transform-react-jsx-source/-/plugin-transform-react-jsx-source-7.29.7.tgz",
      "integrity": "sha512-06IyK09H3wi4cGbhDBwp5gUGo0IKtnYa8tyTiephirPCK6fbobVGiXMMI5zLQ4aKEYP3wZ3ArU44o+8KMrSG/Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-plugin-utils": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      },
      "peerDependencies": {
        "@babel/core": "^7.0.0-0"
      }
    },
    "node_modules/@babel/template": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/template/-/template-7.29.7.tgz",
      "integrity": "sha512-puq+Gf35oI24FeN11LkoUQFqv9uwNeWpxXZi/Ji3rRIoKAzKnxRaZ+Gkj0vKS9ZCiTESfng1N9LyOyXvo+m+Gg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/code-frame": "^7.29.7",
        "@babel/parser": "^7.29.7",
        "@babel/types": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/traverse": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/traverse/-/traverse-7.29.7.tgz",
      "integrity": "sha512-EhlfNQtZ+NK22w5BM61ciuiq1m58ed33Wr1Xan//ZRTy6hgjnwyCffRYwzsGXdASJSUJ1guZILsErh1eQcl+zw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/code-frame": "^7.29.7",
        "@babel/generator": "^7.29.7",
        "@babel/helper-globals": "^7.29.7",
        "@babel/parser": "^7.29.7",
        "@babel/template": "^7.29.7",
        "@babel/types": "^7.29.7",
        "debug": "^4.3.1"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@babel/types": {
      "version": "7.29.7",
      "resolved": "https://registry.npmjs.org/@babel/types/-/types-7.29.7.tgz",
      "integrity": "sha512-4zBIxpPzowiZpusoFkyGVwakdRJUyuH5PxQ/PrqghfdFWWasvnCdPfQXHrenDai+gyLARulZjZowCOj6fjT4pA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/helper-string-parser": "^7.29.7",
        "@babel/helper-validator-identifier": "^7.29.7"
      },
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/@esbuild/aix-ppc64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/aix-ppc64/-/aix-ppc64-0.27.7.tgz",
      "integrity": "sha512-EKX3Qwmhz1eMdEJokhALr0YiD0lhQNwDqkPYyPhiSwKrh7/4KRjQc04sZ8db+5DVVnZ1LmbNDI1uAMPEUBnQPg==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "aix"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/android-arm": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm/-/android-arm-0.27.7.tgz",
      "integrity": "sha512-jbPXvB4Yj2yBV7HUfE2KHe4GJX51QplCN1pGbYjvsyCZbQmies29EoJbkEc+vYuU5o45AfQn37vZlyXy4YJ8RQ==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/android-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/android-arm64/-/android-arm64-0.27.7.tgz",
      "integrity": "sha512-62dPZHpIXzvChfvfLJow3q5dDtiNMkwiRzPylSCfriLvZeq0a1bWChrGx/BbUbPwOrsWKMn8idSllklzBy+dgQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/android-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/android-x64/-/android-x64-0.27.7.tgz",
      "integrity": "sha512-x5VpMODneVDb70PYV2VQOmIUUiBtY3D3mPBG8NxVk5CogneYhkR7MmM3yR/uMdITLrC1ml/NV1rj4bMJuy9MCg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/darwin-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-arm64/-/darwin-arm64-0.27.7.tgz",
      "integrity": "sha512-5lckdqeuBPlKUwvoCXIgI2D9/ABmPq3Rdp7IfL70393YgaASt7tbju3Ac+ePVi3KDH6N2RqePfHnXkaDtY9fkw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/darwin-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/darwin-x64/-/darwin-x64-0.27.7.tgz",
      "integrity": "sha512-rYnXrKcXuT7Z+WL5K980jVFdvVKhCHhUwid+dDYQpH+qu+TefcomiMAJpIiC2EM3Rjtq0sO3StMV/+3w3MyyqQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/freebsd-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-arm64/-/freebsd-arm64-0.27.7.tgz",
      "integrity": "sha512-B48PqeCsEgOtzME2GbNM2roU29AMTuOIN91dsMO30t+Ydis3z/3Ngoj5hhnsOSSwNzS+6JppqWsuhTp6E82l2w==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/freebsd-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/freebsd-x64/-/freebsd-x64-0.27.7.tgz",
      "integrity": "sha512-jOBDK5XEjA4m5IJK3bpAQF9/Lelu/Z9ZcdhTRLf4cajlB+8VEhFFRjWgfy3M1O4rO2GQ/b2dLwCUGpiF/eATNQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-arm": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm/-/linux-arm-0.27.7.tgz",
      "integrity": "sha512-RkT/YXYBTSULo3+af8Ib0ykH8u2MBh57o7q/DAs3lTJlyVQkgQvlrPTnjIzzRPQyavxtPtfg0EopvDyIt0j1rA==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-arm64/-/linux-arm64-0.27.7.tgz",
      "integrity": "sha512-RZPHBoxXuNnPQO9rvjh5jdkRmVizktkT7TCDkDmQ0W2SwHInKCAV95GRuvdSvA7w4VMwfCjUiPwDi0ZO6Nfe9A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-ia32": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ia32/-/linux-ia32-0.27.7.tgz",
      "integrity": "sha512-GA48aKNkyQDbd3KtkplYWT102C5sn/EZTY4XROkxONgruHPU72l+gW+FfF8tf2cFjeHaRbWpOYa/uRBz/Xq1Pg==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-loong64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-loong64/-/linux-loong64-0.27.7.tgz",
      "integrity": "sha512-a4POruNM2oWsD4WKvBSEKGIiWQF8fZOAsycHOt6JBpZ+JN2n2JH9WAv56SOyu9X5IqAjqSIPTaJkqN8F7XOQ5Q==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-mips64el": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-mips64el/-/linux-mips64el-0.27.7.tgz",
      "integrity": "sha512-KabT5I6StirGfIz0FMgl1I+R1H73Gp0ofL9A3nG3i/cYFJzKHhouBV5VWK1CSgKvVaG4q1RNpCTR2LuTVB3fIw==",
      "cpu": [
        "mips64el"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-ppc64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-ppc64/-/linux-ppc64-0.27.7.tgz",
      "integrity": "sha512-gRsL4x6wsGHGRqhtI+ifpN/vpOFTQtnbsupUF5R5YTAg+y/lKelYR1hXbnBdzDjGbMYjVJLJTd2OFmMewAgwlQ==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-riscv64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-riscv64/-/linux-riscv64-0.27.7.tgz",
      "integrity": "sha512-hL25LbxO1QOngGzu2U5xeXtxXcW+/GvMN3ejANqXkxZ/opySAZMrc+9LY/WyjAan41unrR3YrmtTsUpwT66InQ==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-s390x": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-s390x/-/linux-s390x-0.27.7.tgz",
      "integrity": "sha512-2k8go8Ycu1Kb46vEelhu1vqEP+UeRVj2zY1pSuPdgvbd5ykAw82Lrro28vXUrRmzEsUV0NzCf54yARIK8r0fdw==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/linux-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/linux-x64/-/linux-x64-0.27.7.tgz",
      "integrity": "sha512-hzznmADPt+OmsYzw1EE33ccA+HPdIqiCRq7cQeL1Jlq2gb1+OyWBkMCrYGBJ+sxVzve2ZJEVeePbLM2iEIZSxA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/netbsd-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/netbsd-arm64/-/netbsd-arm64-0.27.7.tgz",
      "integrity": "sha512-b6pqtrQdigZBwZxAn1UpazEisvwaIDvdbMbmrly7cDTMFnw/+3lVxxCTGOrkPVnsYIosJJXAsILG9XcQS+Yu6w==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "netbsd"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/netbsd-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/netbsd-x64/-/netbsd-x64-0.27.7.tgz",
      "integrity": "sha512-OfatkLojr6U+WN5EDYuoQhtM+1xco+/6FSzJJnuWiUw5eVcicbyK3dq5EeV/QHT1uy6GoDhGbFpprUiHUYggrw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "netbsd"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/openbsd-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/openbsd-arm64/-/openbsd-arm64-0.27.7.tgz",
      "integrity": "sha512-AFuojMQTxAz75Fo8idVcqoQWEHIXFRbOc1TrVcFSgCZtQfSdc1RXgB3tjOn/krRHENUB4j00bfGjyl2mJrU37A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/openbsd-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/openbsd-x64/-/openbsd-x64-0.27.7.tgz",
      "integrity": "sha512-+A1NJmfM8WNDv5CLVQYJ5PshuRm/4cI6WMZRg1by1GwPIQPCTs1GLEUHwiiQGT5zDdyLiRM/l1G0Pv54gvtKIg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/openharmony-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/openharmony-arm64/-/openharmony-arm64-0.27.7.tgz",
      "integrity": "sha512-+KrvYb/C8zA9CU/g0sR6w2RBw7IGc5J2BPnc3dYc5VJxHCSF1yNMxTV5LQ7GuKteQXZtspjFbiuW5/dOj7H4Yw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openharmony"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/sunos-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/sunos-x64/-/sunos-x64-0.27.7.tgz",
      "integrity": "sha512-ikktIhFBzQNt/QDyOL580ti9+5mL/YZeUPKU2ivGtGjdTYoqz6jObj6nOMfhASpS4GU4Q/Clh1QtxWAvcYKamA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "sunos"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/win32-arm64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-arm64/-/win32-arm64-0.27.7.tgz",
      "integrity": "sha512-7yRhbHvPqSpRUV7Q20VuDwbjW5kIMwTHpptuUzV+AA46kiPze5Z7qgt6CLCK3pWFrHeNfDd1VKgyP4O+ng17CA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/win32-ia32": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-ia32/-/win32-ia32-0.27.7.tgz",
      "integrity": "sha512-SmwKXe6VHIyZYbBLJrhOoCJRB/Z1tckzmgTLfFYOfpMAx63BJEaL9ExI8x7v0oAO3Zh6D/Oi1gVxEYr5oUCFhw==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@esbuild/win32-x64": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/@esbuild/win32-x64/-/win32-x64-0.27.7.tgz",
      "integrity": "sha512-56hiAJPhwQ1R4i+21FVF7V8kSD5zZTdHcVuRFMW0hn753vVfQN8xlx4uOPT4xoGH0Z/oVATuR82AiqSTDIpaHg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@jridgewell/gen-mapping": {
      "version": "0.3.13",
      "resolved": "https://registry.npmjs.org/@jridgewell/gen-mapping/-/gen-mapping-0.3.13.tgz",
      "integrity": "sha512-2kkt/7niJ6MgEPxF0bYdQ6etZaA+fQvDcLKckhy1yIQOzaoKjBBjSj63/aLVjYE3qhRt5dvM+uUyfCg6UKCBbA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/sourcemap-codec": "^1.5.0",
        "@jridgewell/trace-mapping": "^0.3.24"
      }
    },
    "node_modules/@jridgewell/remapping": {
      "version": "2.3.5",
      "resolved": "https://registry.npmjs.org/@jridgewell/remapping/-/remapping-2.3.5.tgz",
      "integrity": "sha512-LI9u/+laYG4Ds1TDKSJW2YPrIlcVYOwi2fUC6xB43lueCjgxV4lffOCZCtYFiH6TNOX+tQKXx97T4IKHbhyHEQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/gen-mapping": "^0.3.5",
        "@jridgewell/trace-mapping": "^0.3.24"
      }
    },
    "node_modules/@jridgewell/resolve-uri": {
      "version": "3.1.2",
      "resolved": "https://registry.npmjs.org/@jridgewell/resolve-uri/-/resolve-uri-3.1.2.tgz",
      "integrity": "sha512-bRISgCIjP20/tbWSPWMEi54QVPRZExkuD9lJL+UIxUKtwVJA8wW1Trb1jMs1RFXo1CBTNZ/5hpC9QvmKWdopKw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/@jridgewell/sourcemap-codec": {
      "version": "1.5.5",
      "resolved": "https://registry.npmjs.org/@jridgewell/sourcemap-codec/-/sourcemap-codec-1.5.5.tgz",
      "integrity": "sha512-cYQ9310grqxueWbl+WuIUIaiUaDcj7WOq5fVhEljNVgRfOUhY9fy2zTvfoqWsnebh8Sl70VScFbICvJnLKB0Og==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@jridgewell/trace-mapping": {
      "version": "0.3.31",
      "resolved": "https://registry.npmjs.org/@jridgewell/trace-mapping/-/trace-mapping-0.3.31.tgz",
      "integrity": "sha512-zzNR+SdQSDJzc8joaeP8QQoCQr8NuYx2dIIytl1QeBEZHJ9uW6hebsrYgbz8hJwUQao3TWCMtmfV8Nu1twOLAw==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/resolve-uri": "^3.1.0",
        "@jridgewell/sourcemap-codec": "^1.4.14"
      }
    },
    "node_modules/@rolldown/pluginutils": {
      "version": "1.0.0-beta.47",
      "resolved": "https://registry.npmjs.org/@rolldown/pluginutils/-/pluginutils-1.0.0-beta.47.tgz",
      "integrity": "sha512-8QagwMH3kNCuzD8EWL8R2YPW5e4OrHNSAHRFDdmFqEwEaD/KcNKjVoumo+gP2vW5eKB2UPbM6vTYiGZX0ixLnw==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@rollup/rollup-android-arm-eabi": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-android-arm-eabi/-/rollup-android-arm-eabi-4.62.0.tgz",
      "integrity": "sha512-IPIQ55ythEHkfEd9jMEi32OQ7SxURsGA43JI22lj01OLZNt2NUbJX8YUHxkVWyQ6daHPNn0truF5nSj3DQp6YQ==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ]
    },
    "node_modules/@rollup/rollup-android-arm64": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-android-arm64/-/rollup-android-arm64-4.62.0.tgz",
      "integrity": "sha512-M6s9cr10MibETyo8JsOkq+Lo1+lU6hcvb1MApnUql5qte/5hMEgzlN8/ReIKNfRV8rrqX50W1BX9zoUhC192RA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ]
    },
    "node_modules/@rollup/rollup-darwin-arm64": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-darwin-arm64/-/rollup-darwin-arm64-4.62.0.tgz",
      "integrity": "sha512-BqCoMoIbn0keKys+dEAdBa70EtOwV1bEsQCUgU9FdiZmmMge/Zk7LlkYGqbrdHR+Frnt0E1FOanly+rlwvvQzw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@rollup/rollup-darwin-x64": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-darwin-x64/-/rollup-darwin-x64-4.62.0.tgz",
      "integrity": "sha512-SIMzST3VFNXDAbeIWDWiFCNM5qncUBDWaEV7NfE7oZbDt2mgfW4MvbKdbYiGOLoM32gbTv608UMd0XktEYSD7w==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@rollup/rollup-freebsd-arm64": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-freebsd-arm64/-/rollup-freebsd-arm64-4.62.0.tgz",
      "integrity": "sha512-ezjfSQMP7ArdUsbBwbQIfwAlhE84I2iVnzQNCFSveqV42q+BmKlzVpf7mxv5EchLcoWU4y6/heFzVg1F+hodUQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ]
    },
    "node_modules/@rollup/rollup-freebsd-x64": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-freebsd-x64/-/rollup-freebsd-x64-4.62.0.tgz",
      "integrity": "sha512-9+qTWGW9AZRhnUgwtTwzNwcPlL87ngkeN0LA+q1bADvmY9aNvWaF2TFW8BZgnQPYxpDI7+rMVLivcd4V737TAQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm-gnueabihf": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm-gnueabihf/-/rollup-linux-arm-gnueabihf-4.62.0.tgz",
      "integrity": "sha512-T1dMEQhXA/jkJ/jyMIw9IovK8bSUq7A8kLIlvZTb/6YIVsp2zLavr4F3oyllHWo7eIVJRyE5n3tUjQJEbE1IuQ==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm-musleabihf": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm-musleabihf/-/rollup-linux-arm-musleabihf-4.62.0.tgz",
      "integrity": "sha512-2as0LgT7qQpyceQq6VUJYnumUMUrgGQCWIiDIN9DE0/tglsk6o66uCB4f3djRawAltvfCNLyZZrsqbPA6inCsA==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm64-gnu": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm64-gnu/-/rollup-linux-arm64-gnu-4.62.0.tgz",
      "integrity": "sha512-bVURMg+6eNN9C/yc0aVjooZcwTTtYF4YW3xta5pP0//r3o1V8gXEHXWCndj47w/HhwsFroZrFhR+6uQP5T0n0g==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-arm64-musl": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-arm64-musl/-/rollup-linux-arm64-musl-4.62.0.tgz",
      "integrity": "sha512-Ful8pM/2yYI83PViWdFdpZhdI8HJ5qsXANe5atypbHDf+KIBBDsZsbyy8hbXnULVvW9NsTh5DHwbcBftyLTfiw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-loong64-gnu": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-loong64-gnu/-/rollup-linux-loong64-gnu-4.62.0.tgz",
      "integrity": "sha512-9Gp/DgrkzfUBmNPVTyPTvay+4xEP7M/clXpj3efXBcm6uTIVIgDg4rqUpqKXvLEuFRVuEpSAOkhgNeecvaZ4Cg==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-loong64-musl": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-loong64-musl/-/rollup-linux-loong64-musl-4.62.0.tgz",
      "integrity": "sha512-m9tsJz54LUXkSYM8+8PG81B9IKK5r+2T0clMq4QrS16xFosufU7firBDAZEsDheDs7wTlP7h3++S7lMsU955HA==",
      "cpu": [
        "loong64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-ppc64-gnu": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-ppc64-gnu/-/rollup-linux-ppc64-gnu-4.62.0.tgz",
      "integrity": "sha512-3UvJ5PNVU16aJf6M3tFI24pWzAl2/ynfbyRN3ICyQajK1lSkrnVYNnLz3v04J32qKa0FczJc22zeToc0lr2A3w==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-ppc64-musl": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-ppc64-musl/-/rollup-linux-ppc64-musl-4.62.0.tgz",
      "integrity": "sha512-vRWUAbYLGHBZS6Q8Msb2sfnf1fvJf+47t8l/TwOerM2qArzy+IeNMTHrYLHXh95h8MoatPHI5hhSZNs+mGXKPg==",
      "cpu": [
        "ppc64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-riscv64-gnu": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-riscv64-gnu/-/rollup-linux-riscv64-gnu-4.62.0.tgz",
      "integrity": "sha512-c00T5SYENHAt86cfW47URaP3Us5vLC/4QO7GYud1G5VNRffCwwCuBspwqYrriuJB+5m0WFzClCn9wed0FBjKvg==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-riscv64-musl": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-riscv64-musl/-/rollup-linux-riscv64-musl-4.62.0.tgz",
      "integrity": "sha512-krrCDilhXOwFkSkO3Wm9I/f9H0L92XHHwy2fwxjukxIbh0dem8gZqOW5Y8BsHrpJv5qwlRBV+Wl4ZFyRWhUpwg==",
      "cpu": [
        "riscv64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-s390x-gnu": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-s390x-gnu/-/rollup-linux-s390x-gnu-4.62.0.tgz",
      "integrity": "sha512-7pfYFSTc4/rUC/FtAI0Qp6QthDBCIi6/AuP1xYqFk5vanI6KnL5dWKP60OM/05LOsbwTmIcvr6eXC4CJuJ75IA==",
      "cpu": [
        "s390x"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-x64-gnu": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-x64-gnu/-/rollup-linux-x64-gnu-4.62.0.tgz",
      "integrity": "sha512-7SDIalKeIpG0Ifogbbdn58HmSotYMlf23K3dCJEmiVd9Fg36Vmni82iPQec27N3wY4Bvbxftkxz6vSx9OcouTg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-linux-x64-musl": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-linux-x64-musl/-/rollup-linux-x64-musl-4.62.0.tgz",
      "integrity": "sha512-eRZevouTH2i1HeAVLqJuLnt256krQkGY0TN6WsTmsIhuzbh457HuWDMakKwmi0Cjadux983CoSr8Lim2QhUIFw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@rollup/rollup-openbsd-x64": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-openbsd-x64/-/rollup-openbsd-x64-4.62.0.tgz",
      "integrity": "sha512-3oVS7FLGa4U1qcvao9ylGxrjXZyUQqR8UwxEcnUEyPX53O/C/mKDZegNXTdHCP+h3e6ta/f1EN38Yif1mmZHYg==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openbsd"
      ]
    },
    "node_modules/@rollup/rollup-openharmony-arm64": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-openharmony-arm64/-/rollup-openharmony-arm64-4.62.0.tgz",
      "integrity": "sha512-yTB9TgfWj5wHe5QgktAgXTLLot1gvEjl1NiPPAUiCs4oPrIWFl5V4nC3GrkNdj9LaAU4s94nVrGbGOCqUpyWsg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "openharmony"
      ]
    },
    "node_modules/@rollup/rollup-win32-arm64-msvc": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-arm64-msvc/-/rollup-win32-arm64-msvc-4.62.0.tgz",
      "integrity": "sha512-5LOhoaesY3doG1c+ac/2JtgREpKoJr5bUHH8tKY0V8di7+uSV6BwLs2PlR0/yzefGOkR+wE7ZolZphHCsyG5Rw==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-ia32-msvc": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-ia32-msvc/-/rollup-win32-ia32-msvc-4.62.0.tgz",
      "integrity": "sha512-yYkWHhmbhRTWTnWos5HC4GcPQfjlzzCNbM9e/+GXrLuaBXYA3qSDR9f0Vgufd5S8yX81U8jPKp7ZnAjZFMtRnw==",
      "cpu": [
        "ia32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-x64-gnu": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-x64-gnu/-/rollup-win32-x64-gnu-4.62.0.tgz",
      "integrity": "sha512-SoTb6lPg25xZlA2ibwQ++ahCCnH+FP0qmEuafMJ4gznZKOlXioKEAeJLgCrqjM98ACziXM9V1amFjICVL4IFoA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@rollup/rollup-win32-x64-msvc": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/@rollup/rollup-win32-x64-msvc/-/rollup-win32-x64-msvc-4.62.0.tgz",
      "integrity": "sha512-5L+T1fMX4RIEBoZzT0+sQ0PhTS36NULFmMXtl1TZo44TMAROIMHbZufSOjVWt/Y622BtxgxtaNOokbTDvfsrZA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@supabase/auth-js": {
      "version": "2.108.2",
      "resolved": "https://registry.npmjs.org/@supabase/auth-js/-/auth-js-2.108.2.tgz",
      "integrity": "sha512-tNaQmBgodDZwgB40mRwVbxFy8IDYwjdpcZ0BYrWiwlULCSQoJj4QoG4zgJT7QRPXcqipefNOzvO/qAu4dF98ag==",
      "license": "MIT",
      "dependencies": {
        "tslib": "2.8.1"
      },
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/@supabase/functions-js": {
      "version": "2.108.2",
      "resolved": "https://registry.npmjs.org/@supabase/functions-js/-/functions-js-2.108.2.tgz",
      "integrity": "sha512-RNUX8EiBy3iLwAX19jtRzLyePnl11/fHcgwDHLnpKcDSXt/5qBnh3LUwAtIjT21Q66QsmNUR2esrHziLCpNubw==",
      "license": "MIT",
      "dependencies": {
        "tslib": "2.8.1"
      },
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/@supabase/phoenix": {
      "version": "0.4.4",
      "resolved": "https://registry.npmjs.org/@supabase/phoenix/-/phoenix-0.4.4.tgz",
      "integrity": "sha512-Gt0pqoXuIqX/8dvG0OKp/wMCobXNH3klNbUPBNyOfN0YA1IswrM3HyWFMOPk1Jy+BRaIyDPcFx4jLBwHNmlyfQ==",
      "license": "MIT"
    },
    "node_modules/@supabase/postgrest-js": {
      "version": "2.108.2",
      "resolved": "https://registry.npmjs.org/@supabase/postgrest-js/-/postgrest-js-2.108.2.tgz",
      "integrity": "sha512-GQ28/Y8hk3CFmkb3kXH1h/AQx6JIYSQfO0CJMRVBcEKZoNy6C45cXAZ4fcJvRC5Id0cs6xnkUV0+c0rIocigsw==",
      "license": "MIT",
      "dependencies": {
        "tslib": "2.8.1"
      },
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/@supabase/realtime-js": {
      "version": "2.108.2",
      "resolved": "https://registry.npmjs.org/@supabase/realtime-js/-/realtime-js-2.108.2.tgz",
      "integrity": "sha512-aAGxCSUemZvQIibnCdvNvgaKib28I4rfrNjKbQ9cG1uBLwUsI7hVpGXgEbypCCDhLjQlDTAiJlu7rgljYUT73g==",
      "license": "MIT",
      "dependencies": {
        "@supabase/phoenix": "^0.4.2",
        "tslib": "2.8.1"
      },
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/@supabase/storage-js": {
      "version": "2.108.2",
      "resolved": "https://registry.npmjs.org/@supabase/storage-js/-/storage-js-2.108.2.tgz",
      "integrity": "sha512-TVZPQxXGxY2+A6yTtm77zUHsh70lBhYUEaJL8RQC+BghcX/ygiMG/rmXrNVBce30/WAeNPa8FiG8HbqlGeV05g==",
      "license": "MIT",
      "dependencies": {
        "iceberg-js": "^0.8.1",
        "tslib": "2.8.1"
      },
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/@supabase/supabase-js": {
      "version": "2.108.2",
      "resolved": "https://registry.npmjs.org/@supabase/supabase-js/-/supabase-js-2.108.2.tgz",
      "integrity": "sha512-hFhnPveb5JQg4a0QYicM0swT253YHMdfeRAl2BKHOlI5VAzuHxUGSr8RbwNLYNPauWOgQMS1H8sz8bvYlgwUfQ==",
      "license": "MIT",
      "dependencies": {
        "@supabase/auth-js": "2.108.2",
        "@supabase/functions-js": "2.108.2",
        "@supabase/postgrest-js": "2.108.2",
        "@supabase/realtime-js": "2.108.2",
        "@supabase/storage-js": "2.108.2"
      },
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/@tailwindcss/node": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/node/-/node-4.1.17.tgz",
      "integrity": "sha512-csIkHIgLb3JisEFQ0vxr2Y57GUNYh447C8xzwj89U/8fdW8LhProdxvnVH6U8M2Y73QKiTIH+LWbK3V2BBZsAg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/remapping": "^2.3.4",
        "enhanced-resolve": "^5.18.3",
        "jiti": "^2.6.1",
        "lightningcss": "1.30.2",
        "magic-string": "^0.30.21",
        "source-map-js": "^1.2.1",
        "tailwindcss": "4.1.17"
      }
    },
    "node_modules/@tailwindcss/oxide": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide/-/oxide-4.1.17.tgz",
      "integrity": "sha512-F0F7d01fmkQhsTjXezGBLdrl1KresJTcI3DB8EkScCldyKp3Msz4hub4uyYaVnk88BAS1g5DQjjF6F5qczheLA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">= 10"
      },
      "optionalDependencies": {
        "@tailwindcss/oxide-android-arm64": "4.1.17",
        "@tailwindcss/oxide-darwin-arm64": "4.1.17",
        "@tailwindcss/oxide-darwin-x64": "4.1.17",
        "@tailwindcss/oxide-freebsd-x64": "4.1.17",
        "@tailwindcss/oxide-linux-arm-gnueabihf": "4.1.17",
        "@tailwindcss/oxide-linux-arm64-gnu": "4.1.17",
        "@tailwindcss/oxide-linux-arm64-musl": "4.1.17",
        "@tailwindcss/oxide-linux-x64-gnu": "4.1.17",
        "@tailwindcss/oxide-linux-x64-musl": "4.1.17",
        "@tailwindcss/oxide-wasm32-wasi": "4.1.17",
        "@tailwindcss/oxide-win32-arm64-msvc": "4.1.17",
        "@tailwindcss/oxide-win32-x64-msvc": "4.1.17"
      }
    },
    "node_modules/@tailwindcss/oxide-android-arm64": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-android-arm64/-/oxide-android-arm64-4.1.17.tgz",
      "integrity": "sha512-BMqpkJHgOZ5z78qqiGE6ZIRExyaHyuxjgrJ6eBO5+hfrfGkuya0lYfw8fRHG77gdTjWkNWEEm+qeG2cDMxArLQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-darwin-arm64": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-darwin-arm64/-/oxide-darwin-arm64-4.1.17.tgz",
      "integrity": "sha512-EquyumkQweUBNk1zGEU/wfZo2qkp/nQKRZM8bUYO0J+Lums5+wl2CcG1f9BgAjn/u9pJzdYddHWBiFXJTcxmOg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-darwin-x64": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-darwin-x64/-/oxide-darwin-x64-4.1.17.tgz",
      "integrity": "sha512-gdhEPLzke2Pog8s12oADwYu0IAw04Y2tlmgVzIN0+046ytcgx8uZmCzEg4VcQh+AHKiS7xaL8kGo/QTiNEGRog==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-freebsd-x64": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-freebsd-x64/-/oxide-freebsd-x64-4.1.17.tgz",
      "integrity": "sha512-hxGS81KskMxML9DXsaXT1H0DyA+ZBIbyG/sSAjWNe2EDl7TkPOBI42GBV3u38itzGUOmFfCzk1iAjDXds8Oh0g==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-linux-arm-gnueabihf": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-linux-arm-gnueabihf/-/oxide-linux-arm-gnueabihf-4.1.17.tgz",
      "integrity": "sha512-k7jWk5E3ldAdw0cNglhjSgv501u7yrMf8oeZ0cElhxU6Y2o7f8yqelOp3fhf7evjIS6ujTI3U8pKUXV2I4iXHQ==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-linux-arm64-gnu": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-linux-arm64-gnu/-/oxide-linux-arm64-gnu-4.1.17.tgz",
      "integrity": "sha512-HVDOm/mxK6+TbARwdW17WrgDYEGzmoYayrCgmLEw7FxTPLcp/glBisuyWkFz/jb7ZfiAXAXUACfyItn+nTgsdQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-linux-arm64-musl": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-linux-arm64-musl/-/oxide-linux-arm64-musl-4.1.17.tgz",
      "integrity": "sha512-HvZLfGr42i5anKtIeQzxdkw/wPqIbpeZqe7vd3V9vI3RQxe3xU1fLjss0TjyhxWcBaipk7NYwSrwTwK1hJARMg==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-linux-x64-gnu": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-linux-x64-gnu/-/oxide-linux-x64-gnu-4.1.17.tgz",
      "integrity": "sha512-M3XZuORCGB7VPOEDH+nzpJ21XPvK5PyjlkSFkFziNHGLc5d6g3di2McAAblmaSUNl8IOmzYwLx9NsE7bplNkwQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-linux-x64-musl": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-linux-x64-musl/-/oxide-linux-x64-musl-4.1.17.tgz",
      "integrity": "sha512-k7f+pf9eXLEey4pBlw+8dgfJHY4PZ5qOUFDyNf7SI6lHjQ9Zt7+NcscjpwdCEbYi6FI5c2KDTDWyf2iHcCSyyQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-wasm32-wasi": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-wasm32-wasi/-/oxide-wasm32-wasi-4.1.17.tgz",
      "integrity": "sha512-cEytGqSSoy7zK4JRWiTCx43FsKP/zGr0CsuMawhH67ONlH+T79VteQeJQRO/X7L0juEUA8ZyuYikcRBf0vsxhg==",
      "bundleDependencies": [
        "@napi-rs/wasm-runtime",
        "@emnapi/core",
        "@emnapi/runtime",
        "@tybys/wasm-util",
        "@emnapi/wasi-threads",
        "tslib"
      ],
      "cpu": [
        "wasm32"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "@emnapi/core": "^1.6.0",
        "@emnapi/runtime": "^1.6.0",
        "@emnapi/wasi-threads": "^1.1.0",
        "@napi-rs/wasm-runtime": "^1.0.7",
        "@tybys/wasm-util": "^0.10.1",
        "tslib": "^2.4.0"
      },
      "engines": {
        "node": ">=14.0.0"
      }
    },
    "node_modules/@tailwindcss/oxide-win32-arm64-msvc": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-win32-arm64-msvc/-/oxide-win32-arm64-msvc-4.1.17.tgz",
      "integrity": "sha512-JU5AHr7gKbZlOGvMdb4722/0aYbU+tN6lv1kONx0JK2cGsh7g148zVWLM0IKR3NeKLv+L90chBVYcJ8uJWbC9A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/oxide-win32-x64-msvc": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/oxide-win32-x64-msvc/-/oxide-win32-x64-msvc-4.1.17.tgz",
      "integrity": "sha512-SKWM4waLuqx0IH+FMDUw6R66Hu4OuTALFgnleKbqhgGU30DY20NORZMZUKgLRjQXNN2TLzKvh48QXTig4h4bGw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@tailwindcss/vite": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/@tailwindcss/vite/-/vite-4.1.17.tgz",
      "integrity": "sha512-4+9w8ZHOiGnpcGI6z1TVVfWaX/koK7fKeSYF3qlYg2xpBtbteP2ddBxiarL+HVgfSJGeK5RIxRQmKm4rTJJAwA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@tailwindcss/node": "4.1.17",
        "@tailwindcss/oxide": "4.1.17",
        "tailwindcss": "4.1.17"
      },
      "peerDependencies": {
        "vite": "^5.2.0 || ^6 || ^7"
      }
    },
    "node_modules/@types/babel__core": {
      "version": "7.20.5",
      "resolved": "https://registry.npmjs.org/@types/babel__core/-/babel__core-7.20.5.tgz",
      "integrity": "sha512-qoQprZvz5wQFJwMDqeseRXWv3rqMvhgpbXFfVyWhbx9X47POIA6i/+dXefEmZKoAgOaTdaIgNSMqMIU61yRyzA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/parser": "^7.20.7",
        "@babel/types": "^7.20.7",
        "@types/babel__generator": "*",
        "@types/babel__template": "*",
        "@types/babel__traverse": "*"
      }
    },
    "node_modules/@types/babel__generator": {
      "version": "7.27.0",
      "resolved": "https://registry.npmjs.org/@types/babel__generator/-/babel__generator-7.27.0.tgz",
      "integrity": "sha512-ufFd2Xi92OAVPYsy+P4n7/U7e68fex0+Ee8gSG9KX7eo084CWiQ4sdxktvdl0bOPupXtVJPY19zk6EwWqUQ8lg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/types": "^7.0.0"
      }
    },
    "node_modules/@types/babel__template": {
      "version": "7.4.4",
      "resolved": "https://registry.npmjs.org/@types/babel__template/-/babel__template-7.4.4.tgz",
      "integrity": "sha512-h/NUaSyG5EyxBIp8YRxo4RMe2/qQgvyowRwVMzhYhBCONbW8PUsg4lkFMrhgZhUe5z3L3MiLDuvyJ/CaPa2A8A==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/parser": "^7.1.0",
        "@babel/types": "^7.0.0"
      }
    },
    "node_modules/@types/babel__traverse": {
      "version": "7.28.0",
      "resolved": "https://registry.npmjs.org/@types/babel__traverse/-/babel__traverse-7.28.0.tgz",
      "integrity": "sha512-8PvcXf70gTDZBgt9ptxJ8elBeBjcLOAcOtoO/mPJjtji1+CdGbHgm77om1GrsPxsiE+uXIpNSK64UYaIwQXd4Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/types": "^7.28.2"
      }
    },
    "node_modules/@types/estree": {
      "version": "1.0.9",
      "resolved": "https://registry.npmjs.org/@types/estree/-/estree-1.0.9.tgz",
      "integrity": "sha512-GhdPgy1el4/ImP05X05Uw4cw2/M93BCUmnEvWZNStlCzEKME4Fkk+YpoA5OiHNQmoS7Cafb8Xa3Pya8m1Qrzeg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/@types/node": {
      "version": "22.19.17",
      "resolved": "https://registry.npmjs.org/@types/node/-/node-22.19.17.tgz",
      "integrity": "sha512-wGdMcf+vPYM6jikpS/qhg6WiqSV/OhG+jeeHT/KlVqxYfD40iYJf9/AE1uQxVWFvU7MipKRkRv8NSHiCGgPr8Q==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "undici-types": "~6.21.0"
      }
    },
    "node_modules/@types/react": {
      "version": "19.2.7",
      "resolved": "https://registry.npmjs.org/@types/react/-/react-19.2.7.tgz",
      "integrity": "sha512-MWtvHrGZLFttgeEj28VXHxpmwYbor/ATPYbBfSFZEIRK0ecCFLl2Qo55z52Hss+UV9CRN7trSeq1zbgx7YDWWg==",
      "devOptional": true,
      "license": "MIT",
      "dependencies": {
        "csstype": "^3.2.2"
      }
    },
    "node_modules/@types/react-dom": {
      "version": "19.2.3",
      "resolved": "https://registry.npmjs.org/@types/react-dom/-/react-dom-19.2.3.tgz",
      "integrity": "sha512-jp2L/eY6fn+KgVVQAOqYItbF0VY/YApe5Mz2F0aykSO8gx31bYCZyvSeYxCHKvzHG5eZjc+zyaS5BrBWya2+kQ==",
      "dev": true,
      "license": "MIT",
      "peerDependencies": {
        "@types/react": "^19.2.0"
      }
    },
    "node_modules/@vitejs/plugin-react": {
      "version": "5.1.1",
      "resolved": "https://registry.npmjs.org/@vitejs/plugin-react/-/plugin-react-5.1.1.tgz",
      "integrity": "sha512-WQfkSw0QbQ5aJ2CHYw23ZGkqnRwqKHD/KYsMeTkZzPT4Jcf0DcBxBtwMJxnu6E7oxw5+JC6ZAiePgh28uJ1HBA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@babel/core": "^7.28.5",
        "@babel/plugin-transform-react-jsx-self": "^7.27.1",
        "@babel/plugin-transform-react-jsx-source": "^7.27.1",
        "@rolldown/pluginutils": "1.0.0-beta.47",
        "@types/babel__core": "^7.20.5",
        "react-refresh": "^0.18.0"
      },
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      },
      "peerDependencies": {
        "vite": "^4.2.0 || ^5.0.0 || ^6.0.0 || ^7.0.0"
      }
    },
    "node_modules/baseline-browser-mapping": {
      "version": "2.10.38",
      "resolved": "https://registry.npmjs.org/baseline-browser-mapping/-/baseline-browser-mapping-2.10.38.tgz",
      "integrity": "sha512-31/02mVB4yuQU6adKk5SlY6m+mxDwUq5KZkyYgnLrrKl7TEm1+3PyDtDBz2kOv/wxZz41GHsvV1A/u6RmiyBvw==",
      "dev": true,
      "license": "Apache-2.0",
      "bin": {
        "baseline-browser-mapping": "dist/cli.cjs"
      },
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/braces": {
      "version": "3.0.3",
      "resolved": "https://registry.npmjs.org/braces/-/braces-3.0.3.tgz",
      "integrity": "sha512-yQbXgO/OSZVD2IsiLlro+7Hf6Q18EJrKSEsdoMzKePKXct3gvD8oLcOQdIzGupr5Fj+EDe8gO/lxc1BzfMpxvA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "fill-range": "^7.1.1"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/browserslist": {
      "version": "4.28.2",
      "resolved": "https://registry.npmjs.org/browserslist/-/browserslist-4.28.2.tgz",
      "integrity": "sha512-48xSriZYYg+8qXna9kwqjIVzuQxi+KYWp2+5nCYnYKPTr0LvD89Jqk2Or5ogxz0NUMfIjhh2lIUX/LyX9B4oIg==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/browserslist"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/browserslist"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "baseline-browser-mapping": "^2.10.12",
        "caniuse-lite": "^1.0.30001782",
        "electron-to-chromium": "^1.5.328",
        "node-releases": "^2.0.36",
        "update-browserslist-db": "^1.2.3"
      },
      "bin": {
        "browserslist": "cli.js"
      },
      "engines": {
        "node": "^6 || ^7 || ^8 || ^9 || ^10 || ^11 || ^12 || >=13.7"
      }
    },
    "node_modules/caniuse-lite": {
      "version": "1.0.30001799",
      "resolved": "https://registry.npmjs.org/caniuse-lite/-/caniuse-lite-1.0.30001799.tgz",
      "integrity": "sha512-hG1bReV+OUU+MOqK4t/ZWI0tZOyz3rqS9XuhOUz1cIcbwBKjOyJEJuw9ER5JuNyqxNk8u/JUVbGibBOL1yrjFw==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/browserslist"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/caniuse-lite"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "CC-BY-4.0"
    },
    "node_modules/clsx": {
      "version": "2.1.1",
      "resolved": "https://registry.npmjs.org/clsx/-/clsx-2.1.1.tgz",
      "integrity": "sha512-eYm0QWBtUrBWZWG0d386OGAw16Z995PiOVo2B7bjWSbHedGl5e0ZWaq65kOGgUSNesEIDkB9ISbTg/JK9dhCZA==",
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/convert-source-map": {
      "version": "2.0.0",
      "resolved": "https://registry.npmjs.org/convert-source-map/-/convert-source-map-2.0.0.tgz",
      "integrity": "sha512-Kvp459HrV2FEJ1CAsi1Ku+MY3kasH19TFykTz2xWmMeq6bk2NU3XXvfJ+Q61m0xktWwt+1HSYf3JZsTms3aRJg==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/csstype": {
      "version": "3.2.3",
      "resolved": "https://registry.npmjs.org/csstype/-/csstype-3.2.3.tgz",
      "integrity": "sha512-z1HGKcYy2xA8AGQfwrn0PAy+PB7X/GSj3UVJW9qKyn43xWa+gl5nXmU4qqLMRzWVLFC8KusUX8T/0kCiOYpAIQ==",
      "license": "MIT"
    },
    "node_modules/debug": {
      "version": "4.4.3",
      "resolved": "https://registry.npmjs.org/debug/-/debug-4.4.3.tgz",
      "integrity": "sha512-RGwwWnwQvkVfavKVt22FGLw+xYSdzARwm0ru6DhTVA3umU5hZc28V3kO4stgYryrTlLpuvgI9GiijltAjNbcqA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "ms": "^2.1.3"
      },
      "engines": {
        "node": ">=6.0"
      },
      "peerDependenciesMeta": {
        "supports-color": {
          "optional": true
        }
      }
    },
    "node_modules/detect-libc": {
      "version": "2.1.2",
      "resolved": "https://registry.npmjs.org/detect-libc/-/detect-libc-2.1.2.tgz",
      "integrity": "sha512-Btj2BOOO83o3WyH59e8MgXsxEQVcarkUOpEYrubB0urwnN10yQ364rsiByU11nZlqWYZm05i/of7io4mzihBtQ==",
      "dev": true,
      "license": "Apache-2.0",
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/electron-to-chromium": {
      "version": "1.5.375",
      "resolved": "https://registry.npmjs.org/electron-to-chromium/-/electron-to-chromium-1.5.375.tgz",
      "integrity": "sha512-ZWP5eB4BVPW/ZYo9252hQZHZ5XavtsTgpbhcmMmRwymavC5AsLWQWBPaKMeNd2LW0KGby5HPXvj7+sr4ta5j/Q==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/enhanced-resolve": {
      "version": "5.24.0",
      "resolved": "https://registry.npmjs.org/enhanced-resolve/-/enhanced-resolve-5.24.0.tgz",
      "integrity": "sha512-SkE2t82KlkkxQRVMVLAGKxLfORGQfrkx5dkj+vlgXRVNEdPc4eZcR+J/Fvj8C+yKSFH5L0q3NFlyufOVQnCcYQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "graceful-fs": "^4.2.4",
        "tapable": "^2.3.3"
      },
      "engines": {
        "node": ">=10.13.0"
      }
    },
    "node_modules/esbuild": {
      "version": "0.27.7",
      "resolved": "https://registry.npmjs.org/esbuild/-/esbuild-0.27.7.tgz",
      "integrity": "sha512-IxpibTjyVnmrIQo5aqNpCgoACA/dTKLTlhMHihVHhdkxKyPO1uBBthumT0rdHmcsk9uMonIWS0m4FljWzILh3w==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "bin": {
        "esbuild": "bin/esbuild"
      },
      "engines": {
        "node": ">=18"
      },
      "optionalDependencies": {
        "@esbuild/aix-ppc64": "0.27.7",
        "@esbuild/android-arm": "0.27.7",
        "@esbuild/android-arm64": "0.27.7",
        "@esbuild/android-x64": "0.27.7",
        "@esbuild/darwin-arm64": "0.27.7",
        "@esbuild/darwin-x64": "0.27.7",
        "@esbuild/freebsd-arm64": "0.27.7",
        "@esbuild/freebsd-x64": "0.27.7",
        "@esbuild/linux-arm": "0.27.7",
        "@esbuild/linux-arm64": "0.27.7",
        "@esbuild/linux-ia32": "0.27.7",
        "@esbuild/linux-loong64": "0.27.7",
        "@esbuild/linux-mips64el": "0.27.7",
        "@esbuild/linux-ppc64": "0.27.7",
        "@esbuild/linux-riscv64": "0.27.7",
        "@esbuild/linux-s390x": "0.27.7",
        "@esbuild/linux-x64": "0.27.7",
        "@esbuild/netbsd-arm64": "0.27.7",
        "@esbuild/netbsd-x64": "0.27.7",
        "@esbuild/openbsd-arm64": "0.27.7",
        "@esbuild/openbsd-x64": "0.27.7",
        "@esbuild/openharmony-arm64": "0.27.7",
        "@esbuild/sunos-x64": "0.27.7",
        "@esbuild/win32-arm64": "0.27.7",
        "@esbuild/win32-ia32": "0.27.7",
        "@esbuild/win32-x64": "0.27.7"
      }
    },
    "node_modules/escalade": {
      "version": "3.2.0",
      "resolved": "https://registry.npmjs.org/escalade/-/escalade-3.2.0.tgz",
      "integrity": "sha512-WUj2qlxaQtO4g6Pq5c29GTcWGDyd8itL8zTlipgECz3JesAiiOKotd8JU6otB3PACgG6xkJUyVhboMS+bje/jA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/fdir": {
      "version": "6.5.0",
      "resolved": "https://registry.npmjs.org/fdir/-/fdir-6.5.0.tgz",
      "integrity": "sha512-tIbYtZbucOs0BRGqPJkshJUYdL+SDH7dVM8gjy+ERp3WAUjLEFJE+02kanyHtwjWOnwrKYBiwAmM0p4kLJAnXg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12.0.0"
      },
      "peerDependencies": {
        "picomatch": "^3 || ^4"
      },
      "peerDependenciesMeta": {
        "picomatch": {
          "optional": true
        }
      }
    },
    "node_modules/fill-range": {
      "version": "7.1.1",
      "resolved": "https://registry.npmjs.org/fill-range/-/fill-range-7.1.1.tgz",
      "integrity": "sha512-YsGpe3WHLK8ZYi4tWDg2Jy3ebRz2rXowDxnld4bkQB00cc/1Zw9AWnC0i9ztDJitivtQvaI9KaLyKrc+hBW0yg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "to-regex-range": "^5.0.1"
      },
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/fsevents": {
      "version": "2.3.3",
      "resolved": "https://registry.npmjs.org/fsevents/-/fsevents-2.3.3.tgz",
      "integrity": "sha512-5xoDfX+fL7faATnagmWPpbFtwh/R77WmMMqqHGS65C3vvB0YHrgF+B1YmZ3441tMj5n63k0212XNoJwzlhffQw==",
      "dev": true,
      "hasInstallScript": true,
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": "^8.16.0 || ^10.6.0 || >=11.0.0"
      }
    },
    "node_modules/gensync": {
      "version": "1.0.0-beta.2",
      "resolved": "https://registry.npmjs.org/gensync/-/gensync-1.0.0-beta.2.tgz",
      "integrity": "sha512-3hN7NaskYvMDLQY55gnW3NQ+mesEAepTqlg+VEbj7zzqEMBVNhzcGYYeqFo/TlYz6eQiFcp1HcsCZO+nGgS8zg==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6.9.0"
      }
    },
    "node_modules/goober": {
      "version": "2.1.19",
      "resolved": "https://registry.npmjs.org/goober/-/goober-2.1.19.tgz",
      "integrity": "sha512-U7veizMqxyKlM58+Z5j2ngJBH/r9siDmxpvNxSw0PylF6WQvrASJEZrxh1hidRBJc2jqoBVSyOban5u8m+6Rxg==",
      "license": "MIT",
      "peerDependencies": {
        "csstype": "^3.0.10"
      }
    },
    "node_modules/graceful-fs": {
      "version": "4.2.11",
      "resolved": "https://registry.npmjs.org/graceful-fs/-/graceful-fs-4.2.11.tgz",
      "integrity": "sha512-RbJ5/jmFcNNCcDV5o9eTnBLJ/HszWV0P73bc+Ff4nS/rJj+YaS6IGyiOL0VoBYX+l1Wrl3k63h/KrH+nhJ0XvQ==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/iceberg-js": {
      "version": "0.8.1",
      "resolved": "https://registry.npmjs.org/iceberg-js/-/iceberg-js-0.8.1.tgz",
      "integrity": "sha512-1dhVQZXhcHje7798IVM+xoo/1ZdVfzOMIc8/rgVSijRK38EDqOJoGula9N/8ZI5RD8QTxNQtK/Gozpr+qUqRRA==",
      "license": "MIT",
      "engines": {
        "node": ">=20.0.0"
      }
    },
    "node_modules/is-number": {
      "version": "7.0.0",
      "resolved": "https://registry.npmjs.org/is-number/-/is-number-7.0.0.tgz",
      "integrity": "sha512-41Cifkg6e8TylSpdtTpeLVMqvSBEVzTttHvERD741+pnZ8ANv0004MRL43QKPDlK9cGvNp6NZWZUBlbGXYxxng==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.12.0"
      }
    },
    "node_modules/jiti": {
      "version": "2.7.0",
      "resolved": "https://registry.npmjs.org/jiti/-/jiti-2.7.0.tgz",
      "integrity": "sha512-AC/7JofJvZGrrneWNaEnJeOLUx+JlGt7tNa0wZiRPT4MY1wmfKjt2+6O2p2uz2+skll8OZZmJMNqeke7kKbNgQ==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "jiti": "lib/jiti-cli.mjs"
      }
    },
    "node_modules/js-tokens": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/js-tokens/-/js-tokens-4.0.0.tgz",
      "integrity": "sha512-RdJUflcE3cUzKiMqQgsCu06FPu9UdIJO0beYbPhHN4k6apgJtifcoCtT9bcxOpYBtpD2kCM6Sbzg4CausW/PKQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/jsesc": {
      "version": "3.1.0",
      "resolved": "https://registry.npmjs.org/jsesc/-/jsesc-3.1.0.tgz",
      "integrity": "sha512-/sM3dO2FOzXjKQhJuo0Q173wf2KOo8t4I8vHy6lF9poUp7bKT0/NHE8fPX23PwfhnykfqnC2xRxOnVw5XuGIaA==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "jsesc": "bin/jsesc"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/json5": {
      "version": "2.2.3",
      "resolved": "https://registry.npmjs.org/json5/-/json5-2.2.3.tgz",
      "integrity": "sha512-XmOWe7eyHYH14cLdVPoyg+GOH3rYX++KpzrylJwSW98t3Nk+U8XOl8FWKOgwtzdb8lXGf6zYwDUzeHMWfxasyg==",
      "dev": true,
      "license": "MIT",
      "bin": {
        "json5": "lib/cli.js"
      },
      "engines": {
        "node": ">=6"
      }
    },
    "node_modules/lightningcss": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss/-/lightningcss-1.30.2.tgz",
      "integrity": "sha512-utfs7Pr5uJyyvDETitgsaqSyjCb2qNRAtuqUeWIAKztsOYdcACf2KtARYXg2pSvhkt+9NfoaNY7fxjl6nuMjIQ==",
      "dev": true,
      "license": "MPL-2.0",
      "dependencies": {
        "detect-libc": "^2.0.3"
      },
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      },
      "optionalDependencies": {
        "lightningcss-android-arm64": "1.30.2",
        "lightningcss-darwin-arm64": "1.30.2",
        "lightningcss-darwin-x64": "1.30.2",
        "lightningcss-freebsd-x64": "1.30.2",
        "lightningcss-linux-arm-gnueabihf": "1.30.2",
        "lightningcss-linux-arm64-gnu": "1.30.2",
        "lightningcss-linux-arm64-musl": "1.30.2",
        "lightningcss-linux-x64-gnu": "1.30.2",
        "lightningcss-linux-x64-musl": "1.30.2",
        "lightningcss-win32-arm64-msvc": "1.30.2",
        "lightningcss-win32-x64-msvc": "1.30.2"
      }
    },
    "node_modules/lightningcss-android-arm64": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-android-arm64/-/lightningcss-android-arm64-1.30.2.tgz",
      "integrity": "sha512-BH9sEdOCahSgmkVhBLeU7Hc9DWeZ1Eb6wNS6Da8igvUwAe0sqROHddIlvU06q3WyXVEOYDZ6ykBZQnjTbmo4+A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "android"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-darwin-arm64": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-darwin-arm64/-/lightningcss-darwin-arm64-1.30.2.tgz",
      "integrity": "sha512-ylTcDJBN3Hp21TdhRT5zBOIi73P6/W0qwvlFEk22fkdXchtNTOU4Qc37SkzV+EKYxLouZ6M4LG9NfZ1qkhhBWA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-darwin-x64": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-darwin-x64/-/lightningcss-darwin-x64-1.30.2.tgz",
      "integrity": "sha512-oBZgKchomuDYxr7ilwLcyms6BCyLn0z8J0+ZZmfpjwg9fRVZIR5/GMXd7r9RH94iDhld3UmSjBM6nXWM2TfZTQ==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-freebsd-x64": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-freebsd-x64/-/lightningcss-freebsd-x64-1.30.2.tgz",
      "integrity": "sha512-c2bH6xTrf4BDpK8MoGG4Bd6zAMZDAXS569UxCAGcA7IKbHNMlhGQ89eRmvpIUGfKWNVdbhSbkQaWhEoMGmGslA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-arm-gnueabihf": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-arm-gnueabihf/-/lightningcss-linux-arm-gnueabihf-1.30.2.tgz",
      "integrity": "sha512-eVdpxh4wYcm0PofJIZVuYuLiqBIakQ9uFZmipf6LF/HRj5Bgm0eb3qL/mr1smyXIS1twwOxNWndd8z0E374hiA==",
      "cpu": [
        "arm"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-arm64-gnu": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-arm64-gnu/-/lightningcss-linux-arm64-gnu-1.30.2.tgz",
      "integrity": "sha512-UK65WJAbwIJbiBFXpxrbTNArtfuznvxAJw4Q2ZGlU8kPeDIWEX1dg3rn2veBVUylA2Ezg89ktszWbaQnxD/e3A==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-arm64-musl": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-arm64-musl/-/lightningcss-linux-arm64-musl-1.30.2.tgz",
      "integrity": "sha512-5Vh9dGeblpTxWHpOx8iauV02popZDsCYMPIgiuw97OJ5uaDsL86cnqSFs5LZkG3ghHoX5isLgWzMs+eD1YzrnA==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-x64-gnu": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-x64-gnu/-/lightningcss-linux-x64-gnu-1.30.2.tgz",
      "integrity": "sha512-Cfd46gdmj1vQ+lR6VRTTadNHu6ALuw2pKR9lYq4FnhvgBc4zWY1EtZcAc6EffShbb1MFrIPfLDXD6Xprbnni4w==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-linux-x64-musl": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-linux-x64-musl/-/lightningcss-linux-x64-musl-1.30.2.tgz",
      "integrity": "sha512-XJaLUUFXb6/QG2lGIW6aIk6jKdtjtcffUT0NKvIqhSBY3hh9Ch+1LCeH80dR9q9LBjG3ewbDjnumefsLsP6aiA==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-win32-arm64-msvc": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-win32-arm64-msvc/-/lightningcss-win32-arm64-msvc-1.30.2.tgz",
      "integrity": "sha512-FZn+vaj7zLv//D/192WFFVA0RgHawIcHqLX9xuWiQt7P0PtdFEVaxgF9rjM/IRYHQXNnk61/H/gb2Ei+kUQ4xQ==",
      "cpu": [
        "arm64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lightningcss-win32-x64-msvc": {
      "version": "1.30.2",
      "resolved": "https://registry.npmjs.org/lightningcss-win32-x64-msvc/-/lightningcss-win32-x64-msvc-1.30.2.tgz",
      "integrity": "sha512-5g1yc73p+iAkid5phb4oVFMB45417DkRevRbt/El/gKXJk4jid+vPFF/AXbxn05Aky8PapwzZrdJShv5C0avjw==",
      "cpu": [
        "x64"
      ],
      "dev": true,
      "license": "MPL-2.0",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 12.0.0"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/parcel"
      }
    },
    "node_modules/lru-cache": {
      "version": "5.1.1",
      "resolved": "https://registry.npmjs.org/lru-cache/-/lru-cache-5.1.1.tgz",
      "integrity": "sha512-KpNARQA3Iwv+jTA0utUVVbrh+Jlrr1Fv0e56GGzAFOXN7dk/FviaDW8LHmK52DlcH4WP2n6gI8vN1aesBFgo9w==",
      "dev": true,
      "license": "ISC",
      "dependencies": {
        "yallist": "^3.0.2"
      }
    },
    "node_modules/lucide-react": {
      "version": "1.21.0",
      "resolved": "https://registry.npmjs.org/lucide-react/-/lucide-react-1.21.0.tgz",
      "integrity": "sha512-reEZMXq8Qdd5jg5XYkQ5TR1fB/GiQ7ih4vcrthYDtgjSDwh0i6/YLiGjsWsIwgN49gpAnd4J2elSNzncMEEUUQ==",
      "license": "ISC",
      "peerDependencies": {
        "react": "^16.5.1 || ^17.0.0 || ^18.0.0 || ^19.0.0"
      }
    },
    "node_modules/magic-string": {
      "version": "0.30.21",
      "resolved": "https://registry.npmjs.org/magic-string/-/magic-string-0.30.21.tgz",
      "integrity": "sha512-vd2F4YUyEXKGcLHoq+TEyCjxueSeHnFxyyjNp80yg0XV4vUhnDer/lvvlqM/arB5bXQN5K2/3oinyCRyx8T2CQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@jridgewell/sourcemap-codec": "^1.5.5"
      }
    },
    "node_modules/micromatch": {
      "version": "4.0.8",
      "resolved": "https://registry.npmjs.org/micromatch/-/micromatch-4.0.8.tgz",
      "integrity": "sha512-PXwfBhYu0hBCPw8Dn0E+WDYb7af3dSLVWKi3HGv84IdF4TyFoC0ysxFd0Goxw7nSv4T/PzEJQxsYsEiFCKo2BA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "braces": "^3.0.3",
        "picomatch": "^2.3.1"
      },
      "engines": {
        "node": ">=8.6"
      }
    },
    "node_modules/micromatch/node_modules/picomatch": {
      "version": "2.3.2",
      "resolved": "https://registry.npmjs.org/picomatch/-/picomatch-2.3.2.tgz",
      "integrity": "sha512-V7+vQEJ06Z+c5tSye8S+nHUfI51xoXIXjHQ99cQtKUkQqqO1kO/KCJUfZXuB47h/YBlDhah2H3hdUGXn8ie0oA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=8.6"
      },
      "funding": {
        "url": "https://github.com/sponsors/jonschlinkert"
      }
    },
    "node_modules/ms": {
      "version": "2.1.3",
      "resolved": "https://registry.npmjs.org/ms/-/ms-2.1.3.tgz",
      "integrity": "sha512-6FlzubTLZG3J2a/NVCAleEhjzq5oxgHyaCU9yYXvcLsvoVaHJq/s5xXI6/XXP6tz7R9xAOtHnSO/tXtF3WRTlA==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/nanoid": {
      "version": "3.3.12",
      "resolved": "https://registry.npmjs.org/nanoid/-/nanoid-3.3.12.tgz",
      "integrity": "sha512-ZB9RH/39qpq5Vu6Y+NmUaFhQR6pp+M2Xt76XBnEwDaGcVAqhlvxrl3B2bKS5D3NH3QR76v3aSrKaF/Kiy7lEtQ==",
      "dev": true,
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "bin": {
        "nanoid": "bin/nanoid.cjs"
      },
      "engines": {
        "node": "^10 || ^12 || ^13.7 || ^14 || >=15.0.1"
      }
    },
    "node_modules/node-releases": {
      "version": "2.0.48",
      "resolved": "https://registry.npmjs.org/node-releases/-/node-releases-2.0.48.tgz",
      "integrity": "sha512-1uz8041X6LoI6ZSdZacM9lVY28vuzDlSKitnpbSNK0RfKoIJkX29NBPVEFXhnuSuEOA9Ww0xnPJ+ILWbGAv8DA==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/picocolors": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/picocolors/-/picocolors-1.1.1.tgz",
      "integrity": "sha512-xceH2snhtb5M9liqDsmEw56le376mTZkEX/jEb/RxNFyegNul7eNslCXP9FDj/Lcu0X8KEyMceP2ntpaHrDEVA==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/picomatch": {
      "version": "4.0.4",
      "resolved": "https://registry.npmjs.org/picomatch/-/picomatch-4.0.4.tgz",
      "integrity": "sha512-QP88BAKvMam/3NxH6vj2o21R6MjxZUAd6nlwAS/pnGvN9IVLocLHxGYIzFhg6fUQ+5th6P4dv4eW9jX3DSIj7A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=12"
      },
      "funding": {
        "url": "https://github.com/sponsors/jonschlinkert"
      }
    },
    "node_modules/postcss": {
      "version": "8.5.15",
      "resolved": "https://registry.npmjs.org/postcss/-/postcss-8.5.15.tgz",
      "integrity": "sha512-FfR8sjd4em2T6fb3I2MwAJU7HWVMr9zba+enmQeeWFfCbm+UOC/0X4DS8XtpUTMwWMGbjKYP7xjfNekzyGmB3A==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/postcss/"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/postcss"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "nanoid": "^3.3.12",
        "picocolors": "^1.1.1",
        "source-map-js": "^1.2.1"
      },
      "engines": {
        "node": "^10 || ^12 || >=14"
      }
    },
    "node_modules/react": {
      "version": "19.2.6",
      "resolved": "https://registry.npmjs.org/react/-/react-19.2.6.tgz",
      "integrity": "sha512-sfWGGfavi0xr8Pg0sVsyHMAOziVYKgPLNrS7ig+ivMNb3wbCBw3KxtflsGBAwD3gYQlE/AEZsTLgToRrSCjb0Q==",
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/react-dom": {
      "version": "19.2.6",
      "resolved": "https://registry.npmjs.org/react-dom/-/react-dom-19.2.6.tgz",
      "integrity": "sha512-0prMI+hvBbPjsWnxDLxlCGyM8PN6UuWjEUCYmZhO67xIV9Xasa/r/vDnq+Xyq4Lo27g8QSbO5YzARu0D1Sps3g==",
      "license": "MIT",
      "dependencies": {
        "scheduler": "^0.27.0"
      },
      "peerDependencies": {
        "react": "^19.2.6"
      }
    },
    "node_modules/react-hot-toast": {
      "version": "2.6.0",
      "resolved": "https://registry.npmjs.org/react-hot-toast/-/react-hot-toast-2.6.0.tgz",
      "integrity": "sha512-bH+2EBMZ4sdyou/DPrfgIouFpcRLCJ+HoCA32UoAYHn6T3Ur5yfcDCeSr5mwldl6pFOsiocmrXMuoCJ1vV8bWg==",
      "license": "MIT",
      "dependencies": {
        "csstype": "^3.1.3",
        "goober": "^2.1.16"
      },
      "engines": {
        "node": ">=10"
      },
      "peerDependencies": {
        "react": ">=16",
        "react-dom": ">=16"
      }
    },
    "node_modules/react-refresh": {
      "version": "0.18.0",
      "resolved": "https://registry.npmjs.org/react-refresh/-/react-refresh-0.18.0.tgz",
      "integrity": "sha512-QgT5//D3jfjJb6Gsjxv0Slpj23ip+HtOpnNgnb2S5zU3CB26G/IDPGoy4RJB42wzFE46DRsstbW6tKHoKbhAxw==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/rollup": {
      "version": "4.62.0",
      "resolved": "https://registry.npmjs.org/rollup/-/rollup-4.62.0.tgz",
      "integrity": "sha512-nc72Wgq62I7rtDV4izT5/aaS0zxy3kttkinf9586ApknY3jZO9NYsmtc24fUckA0X7Q2v+ML4a15pdUlV5V/jA==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "@types/estree": "1.0.9"
      },
      "bin": {
        "rollup": "dist/bin/rollup"
      },
      "engines": {
        "node": ">=18.0.0",
        "npm": ">=8.0.0"
      },
      "optionalDependencies": {
        "@rollup/rollup-android-arm-eabi": "4.62.0",
        "@rollup/rollup-android-arm64": "4.62.0",
        "@rollup/rollup-darwin-arm64": "4.62.0",
        "@rollup/rollup-darwin-x64": "4.62.0",
        "@rollup/rollup-freebsd-arm64": "4.62.0",
        "@rollup/rollup-freebsd-x64": "4.62.0",
        "@rollup/rollup-linux-arm-gnueabihf": "4.62.0",
        "@rollup/rollup-linux-arm-musleabihf": "4.62.0",
        "@rollup/rollup-linux-arm64-gnu": "4.62.0",
        "@rollup/rollup-linux-arm64-musl": "4.62.0",
        "@rollup/rollup-linux-loong64-gnu": "4.62.0",
        "@rollup/rollup-linux-loong64-musl": "4.62.0",
        "@rollup/rollup-linux-ppc64-gnu": "4.62.0",
        "@rollup/rollup-linux-ppc64-musl": "4.62.0",
        "@rollup/rollup-linux-riscv64-gnu": "4.62.0",
        "@rollup/rollup-linux-riscv64-musl": "4.62.0",
        "@rollup/rollup-linux-s390x-gnu": "4.62.0",
        "@rollup/rollup-linux-x64-gnu": "4.62.0",
        "@rollup/rollup-linux-x64-musl": "4.62.0",
        "@rollup/rollup-openbsd-x64": "4.62.0",
        "@rollup/rollup-openharmony-arm64": "4.62.0",
        "@rollup/rollup-win32-arm64-msvc": "4.62.0",
        "@rollup/rollup-win32-ia32-msvc": "4.62.0",
        "@rollup/rollup-win32-x64-gnu": "4.62.0",
        "@rollup/rollup-win32-x64-msvc": "4.62.0",
        "fsevents": "~2.3.2"
      }
    },
    "node_modules/scheduler": {
      "version": "0.27.0",
      "resolved": "https://registry.npmjs.org/scheduler/-/scheduler-0.27.0.tgz",
      "integrity": "sha512-eNv+WrVbKu1f3vbYJT/xtiF5syA5HPIMtf9IgY/nKg0sWqzAUEvqY/xm7OcZc/qafLx/iO9FgOmeSAp4v5ti/Q==",
      "license": "MIT"
    },
    "node_modules/semver": {
      "version": "6.3.1",
      "resolved": "https://registry.npmjs.org/semver/-/semver-6.3.1.tgz",
      "integrity": "sha512-BR7VvDCVHO+q2xBEWskxS6DJE1qRnb7DxzUrogb71CWoSficBxYsiAGd+Kl0mmq/MprG9yArRkyrQxTO6XjMzA==",
      "dev": true,
      "license": "ISC",
      "bin": {
        "semver": "bin/semver.js"
      }
    },
    "node_modules/source-map-js": {
      "version": "1.2.1",
      "resolved": "https://registry.npmjs.org/source-map-js/-/source-map-js-1.2.1.tgz",
      "integrity": "sha512-UXWMKhLOwVKb728IUtQPXxfYU+usdybtUrK/8uGE8CQMvrhOpwvzDBwj0QhSL7MQc7vIsISBG8VQ8+IDQxpfQA==",
      "dev": true,
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/tailwind-merge": {
      "version": "3.4.0",
      "resolved": "https://registry.npmjs.org/tailwind-merge/-/tailwind-merge-3.4.0.tgz",
      "integrity": "sha512-uSaO4gnW+b3Y2aWoWfFpX62vn2sR3skfhbjsEnaBI81WD1wBLlHZe5sWf0AqjksNdYTbGBEd0UasQMT3SNV15g==",
      "license": "MIT",
      "funding": {
        "type": "github",
        "url": "https://github.com/sponsors/dcastil"
      }
    },
    "node_modules/tailwindcss": {
      "version": "4.1.17",
      "resolved": "https://registry.npmjs.org/tailwindcss/-/tailwindcss-4.1.17.tgz",
      "integrity": "sha512-j9Ee2YjuQqYT9bbRTfTZht9W/ytp5H+jJpZKiYdP/bpnXARAuELt9ofP0lPnmHjbga7SNQIxdTAXCmtKVYjN+Q==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/tapable": {
      "version": "2.3.3",
      "resolved": "https://registry.npmjs.org/tapable/-/tapable-2.3.3.tgz",
      "integrity": "sha512-uxc/zpqFg6x7C8vOE7lh6Lbda8eEL9zmVm/PLeTPBRhh1xCgdWaQ+J1CUieGpIfm2HdtsUpRv+HshiasBMcc6A==",
      "dev": true,
      "license": "MIT",
      "engines": {
        "node": ">=6"
      },
      "funding": {
        "type": "opencollective",
        "url": "https://opencollective.com/webpack"
      }
    },
    "node_modules/tinyglobby": {
      "version": "0.2.17",
      "resolved": "https://registry.npmjs.org/tinyglobby/-/tinyglobby-0.2.17.tgz",
      "integrity": "sha512-wXR/dYpcqKmfWpEdZjiKJOwCNFndD0DMnrW/cYjVGttEkBfVgcLFHoNrlj47mjOVic9yyNu65alsgF4NQyTa2g==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "fdir": "^6.5.0",
        "picomatch": "^4.0.4"
      },
      "engines": {
        "node": ">=12.0.0"
      },
      "funding": {
        "url": "https://github.com/sponsors/SuperchupuDev"
      }
    },
    "node_modules/to-regex-range": {
      "version": "5.0.1",
      "resolved": "https://registry.npmjs.org/to-regex-range/-/to-regex-range-5.0.1.tgz",
      "integrity": "sha512-65P7iz6X5yEr1cwcgvQxbbIw7Uk3gOy5dIdtZ4rDveLqhrdJP+Li/Hx6tyK0NEb+2GCyneCMJiGqrADCSNk8sQ==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "is-number": "^7.0.0"
      },
      "engines": {
        "node": ">=8.0"
      }
    },
    "node_modules/tslib": {
      "version": "2.8.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-2.8.1.tgz",
      "integrity": "sha512-oJFu94HQb+KVduSUQL7wnpmqnfmLsOA/nAh6b6EH0wCEoK0/mPeXU6c3wKDV83MkOuHPRHtSXKKU99IBazS/2w==",
      "license": "0BSD"
    },
    "node_modules/typescript": {
      "version": "5.9.3",
      "resolved": "https://registry.npmjs.org/typescript/-/typescript-5.9.3.tgz",
      "integrity": "sha512-jl1vZzPDinLr9eUt3J/t7V6FgNEw9QjvBPdysz9KfQDD41fQrC2Y4vKQdiaUpFT4bXlb1RHhLpp8wtm6M5TgSw==",
      "dev": true,
      "license": "Apache-2.0",
      "bin": {
        "tsc": "bin/tsc",
        "tsserver": "bin/tsserver"
      },
      "engines": {
        "node": ">=14.17"
      }
    },
    "node_modules/undici-types": {
      "version": "6.21.0",
      "resolved": "https://registry.npmjs.org/undici-types/-/undici-types-6.21.0.tgz",
      "integrity": "sha512-iwDZqg0QAGrg9Rav5H4n0M64c3mkR59cJ6wQp+7C4nI0gsmExaedaYLNO44eT4AtBBwjbTiGPMlt2Md0T9H9JQ==",
      "dev": true,
      "license": "MIT"
    },
    "node_modules/update-browserslist-db": {
      "version": "1.2.3",
      "resolved": "https://registry.npmjs.org/update-browserslist-db/-/update-browserslist-db-1.2.3.tgz",
      "integrity": "sha512-Js0m9cx+qOgDxo0eMiFGEueWztz+d4+M3rGlmKPT+T4IS/jP4ylw3Nwpu6cpTTP8R1MAC1kF4VbdLt3ARf209w==",
      "dev": true,
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/browserslist"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/browserslist"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "escalade": "^3.2.0",
        "picocolors": "^1.1.1"
      },
      "bin": {
        "update-browserslist-db": "cli.js"
      },
      "peerDependencies": {
        "browserslist": ">= 4.21.0"
      }
    },
    "node_modules/vite": {
      "version": "7.3.2",
      "resolved": "https://registry.npmjs.org/vite/-/vite-7.3.2.tgz",
      "integrity": "sha512-Bby3NOsna2jsjfLVOHKes8sGwgl4TT0E6vvpYgnAYDIF/tie7MRaFthmKuHx1NSXjiTueXH3do80FMQgvEktRg==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "esbuild": "^0.27.0",
        "fdir": "^6.5.0",
        "picomatch": "^4.0.3",
        "postcss": "^8.5.6",
        "rollup": "^4.43.0",
        "tinyglobby": "^0.2.15"
      },
      "bin": {
        "vite": "bin/vite.js"
      },
      "engines": {
        "node": "^20.19.0 || >=22.12.0"
      },
      "funding": {
        "url": "https://github.com/vitejs/vite?sponsor=1"
      },
      "optionalDependencies": {
        "fsevents": "~2.3.3"
      },
      "peerDependencies": {
        "@types/node": "^20.19.0 || >=22.12.0",
        "jiti": ">=1.21.0",
        "less": "^4.0.0",
        "lightningcss": "^1.21.0",
        "sass": "^1.70.0",
        "sass-embedded": "^1.70.0",
        "stylus": ">=0.54.8",
        "sugarss": "^5.0.0",
        "terser": "^5.16.0",
        "tsx": "^4.8.1",
        "yaml": "^2.4.2"
      },
      "peerDependenciesMeta": {
        "@types/node": {
          "optional": true
        },
        "jiti": {
          "optional": true
        },
        "less": {
          "optional": true
        },
        "lightningcss": {
          "optional": true
        },
        "sass": {
          "optional": true
        },
        "sass-embedded": {
          "optional": true
        },
        "stylus": {
          "optional": true
        },
        "sugarss": {
          "optional": true
        },
        "terser": {
          "optional": true
        },
        "tsx": {
          "optional": true
        },
        "yaml": {
          "optional": true
        }
      }
    },
    "node_modules/vite-plugin-singlefile": {
      "version": "2.3.0",
      "resolved": "https://registry.npmjs.org/vite-plugin-singlefile/-/vite-plugin-singlefile-2.3.0.tgz",
      "integrity": "sha512-DAcHzYypM0CasNLSz/WG0VdKOCxGHErfrjOoyIPiNxTPTGmO6rRD/te93n1YL/s+miXq66ipF1brMBikf99c6A==",
      "dev": true,
      "license": "MIT",
      "dependencies": {
        "micromatch": "^4.0.8"
      },
      "engines": {
        "node": ">18.0.0"
      },
      "peerDependencies": {
        "rollup": "^4.44.1",
        "vite": "^5.4.11 || ^6.0.0 || ^7.0.0"
      }
    },
    "node_modules/yallist": {
      "version": "3.1.1",
      "resolved": "https://registry.npmjs.org/yallist/-/yallist-3.1.1.tgz",
      "integrity": "sha512-a4UGQaWPH59mOXUYnAG2ewncQS4i4F43Tv3JoAM+s2VDAmS9NsK8GpDMLrCHPksFT7h3K6TOoUNn2pb7RoXx4g==",
      "dev": true,
      "license": "ISC"
    },
    "node_modules/zustand": {
      "version": "5.0.14",
      "resolved": "https://registry.npmjs.org/zustand/-/zustand-5.0.14.tgz",
      "integrity": "sha512-/8tAspM5LMPr28b3fwLYrtdj77ECpfZviaP75CMTnwO8ISyaE4GDIG/9rDDYq/cH9D2Xw2A2RXglLInmVBQB/g==",
      "license": "MIT",
      "engines": {
        "node": ">=12.20.0"
      },
      "peerDependencies": {
        "@types/react": ">=18.0.0",
        "immer": ">=9.0.6",
        "react": ">=18.0.0",
        "use-sync-external-store": ">=1.2.0"
      },
      "peerDependenciesMeta": {
        "@types/react": {
          "optional": true
        },
        "immer": {
          "optional": true
        },
        "react": {
          "optional": true
        },
        "use-sync-external-store": {
          "optional": true
        }
      }
    }
  }
}
```

### `package.json`

```json
{
  "name": "react-vite-tailwind",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@supabase/supabase-js": "^2.108.2",
    "clsx": "2.1.1",
    "lucide-react": "^1.21.0",
    "react": "19.2.6",
    "react-dom": "19.2.6",
    "react-hot-toast": "^2.6.0",
    "tailwind-merge": "3.4.0",
    "zustand": "^5.0.14"
  },
  "devDependencies": {
    "@tailwindcss/vite": "4.1.17",
    "@types/node": "22.19.17",
    "@types/react": "19.2.7",
    "@types/react-dom": "19.2.3",
    "@vitejs/plugin-react": "5.1.1",
    "tailwindcss": "4.1.17",
    "typescript": "5.9.3",
    "vite": "7.3.2",
    "vite-plugin-singlefile": "2.3.0"
  }
}
```

### `public/manifest.json`

```json
{
  "name": "Bake Art Style",
  "short_name": "BakeArt",
  "description": "Handcrafted artisan cakes — modern mobile-first ordering app",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#FBF7F5",
  "theme_color": "#F25E73",
  "lang": "en",
  "orientation": "portrait",
  "icons": [
    { "src": "/favicon.svg", "sizes": "any", "type": "image/svg+xml", "purpose": "any maskable" },
    { "src": "/logo-bunny.png", "sizes": "512x512", "type": "image/png", "purpose": "any" }
  ]
}
```

### `public/sw.js`

```javascript
// Minimal service worker — caches the shell, network-first for API
const CACHE = 'bake-art-v1';
const SHELL = ['/'];

self.addEventListener('install', (event) => {
  event.waitUntil(caches.open(CACHE).then((c) => c.addAll(SHELL)).catch(() => {}));
  self.skipWaiting();
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(keys.filter((k) => k !== CACHE).map((k) => caches.delete(k)))
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url);
  if (event.request.method !== 'GET') return;
  // Network-first for Supabase/API
  if (url.host.includes('supabase.co') || url.pathname.startsWith('/api/')) {
    event.respondWith(fetch(event.request).catch(() => caches.match(event.request) as Promise<Response>));
    return;
  }
  // Cache-first for static
  event.respondWith(
    caches.match(event.request).then(
      (cached) =>
        cached ||
        fetch(event.request).then((res) => {
          const copy = res.clone();
          caches.open(CACHE).then((c) => c.put(event.request, copy)).catch(() => {});
          return res;
        })
    )
  );
});
```

### `src/App.tsx`

```tsx
import { Toaster } from 'react-hot-toast';
import { useUI } from './lib/store';
import PhoneFrame from './components/PhoneFrame';
import BottomTabBar from './components/BottomTabBar';
import SplashScreen from './screens/SplashScreen';
import HomeScreen from './screens/HomeScreen';
import CategoriesScreen from './screens/CategoriesScreen';
import OrdersScreen from './screens/OrdersScreen';
import ProfileScreen from './screens/ProfileScreen';
import ProductScreen from './screens/ProductScreen';
import CustomizeScreen from './screens/CustomizeScreen';
import CartScreen from './screens/CartScreen';
import CheckoutScreen from './screens/CheckoutScreen';
import SuccessScreen from './screens/SuccessScreen';
import WishlistScreen from './screens/WishlistScreen';
import TrackingScreen from './screens/TrackingScreen';
import AdminScreen from './screens/AdminScreen';
import AuthSheet from './components/AuthSheet';
import LocationGate from './components/LocationGate';
import ChatBot from './components/ChatBot';
import { useAuth } from './hooks/useAuth';

export default function App() {
  const { view, tab } = useUI();
  useAuth(); // boot auth subscription

  const activeTab = view.name === 'tabs' ? view.tab : tab;
  const screenKey = [
    view.name,
    view.name === 'tabs' ? activeTab : '',
    view.name === 'product' ? view.productId : '',
    view.name === 'customize' ? view.productId ?? 'custom' : '',
    view.name === 'success' ? (view as any).orderId : '',
    view.name === 'tracking' ? view.orderId ?? '' : '',
    view.name === 'admin' ? view.tab ?? 'dashboard' : '',
  ].join('-');

  const showTabBar = view.name === 'tabs';
  const isAuthView = view.name === 'auth';
  const showChat = view.name === 'tabs' || view.name === 'product';

  return (
    <PhoneFrame>
      <div className="relative h-full w-full">
        <div key={screenKey} className="anim-fade h-full">
          {view.name === 'splash' && <SplashScreen />}
          {view.name === 'tabs' && activeTab === 'home' && <HomeScreen />}
          {view.name === 'tabs' && activeTab === 'categories' && <CategoriesScreen />}
          {view.name === 'tabs' && activeTab === 'orders' && <OrdersScreen />}
          {view.name === 'tabs' && activeTab === 'profile' && <ProfileScreen />}
          {view.name === 'product' && <ProductScreen />}
          {view.name === 'customize' && <CustomizeScreen />}
          {view.name === 'cart' && <CartScreen />}
          {view.name === 'checkout' && <CheckoutScreen />}
          {view.name === 'success' && <SuccessScreen />}
          {view.name === 'wishlist' && <WishlistScreen />}
          {view.name === 'tracking' && <TrackingScreen />}
          {view.name === 'admin' && <AdminScreen />}
        </div>

        {showTabBar && <BottomTabBar />}
        {showChat && <ChatBot />}
        <LocationGate />
        {isAuthView && <AuthSheet />}

        <Toaster
          position="top-center"
          containerStyle={{ top: 16 }}
          toastOptions={{
            duration: 2800,
            style: {
              background: '#FFFFFF',
              color: '#1A1311',
              borderRadius: 14,
              border: '1px solid #ECDDDE',
              padding: '10px 14px',
              fontSize: 13,
              fontWeight: 600,
              boxShadow: '0 10px 30px -10px rgba(26,19,17,.18)',
              fontFamily: 'Inter, system-ui, sans-serif',
            },
            success: { iconTheme: { primary: '#10B981', secondary: '#FFFFFF' } },
            error:   { style: { background: '#FEF2F2', color: '#991B1B', border: '1px solid #FECACA' } },
          }}
        />
      </div>
    </PhoneFrame>
  );
}
```

### `src/components/AuthSheet.tsx`

```tsx
import { useState } from 'react';
import { X, Mail, Phone, ArrowRight, ShieldCheck } from 'lucide-react';
import { useUI } from '../lib/store';
import { useAuth } from '../hooks/useAuth';
import { isValidPhone } from '../lib/utils';
import toast from 'react-hot-toast';

export default function AuthSheet() {
  const { view, back, setTab } = useUI();
  const open = view.name === 'auth';
  const [mode, setMode] = useState<'phone' | 'email'>('phone');
  const [identifier, setIdentifier] = useState('');
  const [otp, setOtp] = useState('');
  const [otpSent, setOtpSent] = useState(false);
  const { loading, sendOTP, verifyOTP, signInWithGoogle } = useAuth();

  if (!open) return null;

  const handleSend = async () => {
    if (mode === 'phone' && !isValidPhone(identifier)) {
      toast.error('সঠিক ফোন নম্বর দিন');
      return;
    }
    if (mode === 'email' && !/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(identifier)) {
      toast.error('সঠিক ইমেইল দিন');
      return;
    }
    await sendOTP(identifier, mode);
    setOtpSent(true);
  };

  const handleVerify = async () => {
    const ok = await verifyOTP(identifier, otp, mode);
    if (ok) {
      setOtpSent(false); setOtp(''); setIdentifier('');
      setTab('home');
    }
  };

  return (
    <div className="absolute inset-0 z-50 flex items-end justify-center anim-fade">
      <div className="absolute inset-0 bg-ink/40" onClick={() => back()} />
      <div className="relative w-full max-w-md rounded-t-[28px] bg-white p-5 pb-8 anim-up"
           style={{ boxShadow: '0 -20px 60px -20px rgba(26,19,17,.25)' }}>
        <div className="mb-3 flex items-center justify-between">
          <div>
            <div className="section-eyebrow">Account</div>
            <h2 className="mt-1 font-display text-[22px] font-bold tracking-tight text-ink">
              চালিয়ে যেতে সাইন ইন করুন
            </h2>
          </div>
          <button onClick={() => back()} className="flex h-9 w-9 items-center justify-center rounded-full bg-cream text-ink-200 active:scale-90">
            <X className="h-[18px] w-[18px]" />
          </button>
        </div>

        {!otpSent ? (
          <>
            <div className="flex gap-2 rounded-full bg-cream p-1">
              <button
                onClick={() => setMode('phone')}
                className={`flex-1 rounded-full py-2 text-[12.5px] font-bold transition ${mode === 'phone' ? 'bg-white text-ink shadow' : 'text-ink-200'}`}
              >
                <Phone className="mr-1 inline h-3.5 w-3.5" /> ফোন
              </button>
              <button
                onClick={() => setMode('email')}
                className={`flex-1 rounded-full py-2 text-[12.5px] font-bold transition ${mode === 'email' ? 'bg-white text-ink shadow' : 'text-ink-200'}`}
              >
                <Mail className="mr-1 inline h-3.5 w-3.5" /> ইমেইল
              </button>
            </div>

            <input
              value={identifier}
              onChange={(e) => setIdentifier(e.target.value)}
              placeholder={mode === 'phone' ? '+880 1712 345678' : 'you@example.com'}
              type={mode === 'phone' ? 'tel' : 'email'}
              className="mt-3 h-12 w-full rounded-2xl border border-ink-50 bg-white px-4 text-[14px] font-medium outline-none focus:border-coral focus:ring-4 focus:ring-coral/10"
            />

            <button
              onClick={handleSend}
              disabled={loading}
              className="btn-primary mt-3 flex h-12 w-full items-center justify-center gap-2 rounded-2xl text-[14px] font-bold"
            >
              {loading ? 'পাঠানো হচ্ছে…' : 'OTP পাঠান'} <ArrowRight className="h-4 w-4" />
            </button>

            <div className="my-4 flex items-center gap-3 text-[11px] text-ink-200">
              <div className="h-px flex-1 bg-ink-50" /> OR <div className="h-px flex-1 bg-ink-50" />
            </div>

            <button
              onClick={signInWithGoogle}
              className="btn-secondary flex h-12 w-full items-center justify-center gap-2 rounded-2xl text-[13.5px] font-bold"
            >
              <GoogleIcon /> Google দিয়ে চালিয়ে যান
            </button>

            <button
              onClick={() => { back(); setTab('home'); }}
              className="mt-3 w-full text-center text-[12.5px] font-semibold text-ink-200 hover:text-ink"
            >
              এখনই স্কিপ করুন
            </button>

            <div className="mt-4 flex items-center justify-center gap-1.5 text-[10.5px] text-ink-200">
              <ShieldCheck className="h-3 w-3 text-emerald-500" />
              আপনার তথ্য কখনো শেয়ার করা হবে না
            </div>
          </>
        ) : (
          <>
            <p className="text-[13px] text-ink-200">
              <strong className="text-ink">{identifier}</strong> এ পাঠানো ৬ সংখ্যার কোড দিন
            </p>
            <input
              value={otp}
              onChange={(e) => setOtp(e.target.value.replace(/\D/g, '').slice(0, 6))}
              placeholder="••••••"
              inputMode="numeric"
              className="mt-3 h-14 w-full rounded-2xl border border-ink-50 bg-white px-4 text-center text-[22px] font-bold tracking-[0.4em] tabular outline-none focus:border-coral focus:ring-4 focus:ring-coral/10"
            />
            <button
              onClick={handleVerify}
              disabled={loading || otp.length !== 6}
              className="btn-primary mt-3 flex h-12 w-full items-center justify-center gap-2 rounded-2xl text-[14px] font-bold disabled:opacity-50"
            >
              যাচাই করে চালিয়ে যান
            </button>
            <button
              onClick={() => { setOtpSent(false); setOtp(''); }}
              className="mt-2 w-full text-center text-[12.5px] font-semibold text-coral"
            >
              নম্বর পরিবর্তন করুন
            </button>
          </>
        )}
      </div>
    </div>
  );
}

function GoogleIcon() {
  return (
    <svg width="16" height="16" viewBox="0 0 48 48">
      <path fill="#FFC107" d="M43.6 20.5H42V20H24v8h11.3c-1.7 4.8-6.3 8-11.3 8-6.6 0-12-5.4-12-12s5.4-12 12-12c3.1 0 5.9 1.2 8 3.1l5.7-5.7C34.3 6.2 29.4 4 24 4 12.9 4 4 12.9 4 24s8.9 20 20 20 20-8.9 20-20c0-1.3-.1-2.3-.4-3.5z"/>
      <path fill="#FF3D00" d="M6.3 14.7l6.6 4.8C14.7 16 19 13 24 13c3.1 0 5.9 1.2 8 3.1l5.7-5.7C34.3 6.2 29.4 4 24 4 16.4 4 9.8 8.3 6.3 14.7z"/>
      <path fill="#4CAF50" d="M24 44c5.3 0 10.1-2 13.7-5.3l-6.3-5.3c-2.1 1.6-4.6 2.6-7.4 2.6-5 0-9.3-3.2-10.9-7.6l-6.5 5C9.6 39.6 16.2 44 24 44z"/>
      <path fill="#1976D2" d="M43.6 20.5H42V20H24v8h11.3c-.8 2.3-2.3 4.3-4.3 5.7l6.3 5.3C40.1 36.1 44 30.6 44 24c0-1.3-.1-2.3-.4-3.5z"/>
    </svg>
  );
}
```

### `src/components/BottomTabBar.tsx`

```tsx
import { Home, Search, Receipt, User } from 'lucide-react';
import { useUI, type Tab } from '../lib/store';

const tabs: { id: Tab; label: string; Icon: typeof Home }[] = [
  { id: 'home', label: 'শপ', Icon: Home },
  { id: 'categories', label: 'ব্রাউজ', Icon: Search },
  { id: 'orders', label: 'অর্ডার', Icon: Receipt },
  { id: 'profile', label: 'প্রোফাইল', Icon: User },
];

export default function BottomTabBar() {
  const { tab, setTab } = useUI();

  return (
    <div className="pointer-events-none absolute right-0 bottom-0 left-0 z-30 flex justify-center pb-3">
      <div className="pointer-events-auto mx-3 flex max-w-[360px] flex-1 items-center justify-between rounded-full border border-ink-50/60 bg-white/95 px-2 py-2 shadow-[0_18px_50px_-20px_rgba(26,19,17,.35),0_1px_0_rgba(26,19,17,.04)] backdrop-blur-xl">
        {tabs.map((t) => {
          const active = tab === t.id;
          return (
            <button
              key={t.id}
              onClick={() => setTab(t.id)}
              className={`relative flex flex-1 flex-col items-center justify-center gap-0.5 rounded-full py-2 transition-all duration-200 ${
                active ? 'text-coral' : 'text-ink-200 hover:text-ink-300'
              }`}
            >
              {active && (
                <span className="absolute inset-0 rounded-full bg-coral-50" aria-hidden />
              )}
              <span className="relative">
                <t.Icon
                  className="h-[20px] w-[20px]"
                  strokeWidth={active ? 2.5 : 1.8}
                />
              </span>
              <span className={`relative text-[10.5px] font-semibold tracking-wide ${active ? 'opacity-100' : 'opacity-80'}`}>
                {t.label}
              </span>
            </button>
          );
        })}
      </div>
    </div>
  );
}
```

### `src/components/BrandLogo.tsx`

```tsx
type BrandLogoProps = {
  size?: number;
  showText?: boolean;
  stacked?: boolean;
  className?: string;
};

/**
 * Transparent brand lockup.
 * - No background badge
 * - Small standalone cake/strawberry mark
 * - Script wordmark matching the reference feel
 */
export default function BrandLogo({
  size = 34,
  showText = false,
  stacked = false,
  className = '',
}: BrandLogoProps) {
  return (
    <div className={`flex items-center ${stacked ? 'flex-col gap-3' : 'gap-2.5'} ${className}`}>
      <svg
        width={size}
        height={size}
        viewBox="0 0 56 56"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        className="flex-shrink-0"
        aria-label="Bake Art Style"
      >
        {/* cake plate */}
        <ellipse cx="28" cy="41.5" rx="16" ry="3.5" fill="#F8D2D7" opacity="0.55" />

        {/* cake base */}
        <rect x="16" y="28" width="24" height="10" rx="2.6" fill="#F25E73" />

        {/* cream drip */}
        <path
          d="M16 29.2C17.5 31.6 19.2 31.6 20.8 29.2C22.2 31.4 23.8 31.4 25.2 29.2C26.7 31.6 28.3 31.6 29.8 29.2C31.2 31.4 32.8 31.4 34.2 29.2C35.8 31.7 37.4 31.7 39 29.2V38H16V29.2Z"
          fill="#FFFDFD"
        />

        {/* top sponge */}
        <rect x="18.6" y="23.2" width="18.8" height="6" rx="2" fill="#FFFDFD" stroke="#F25E73" strokeOpacity="0.65" strokeWidth="0.9" />

        {/* frosting dome */}
        <path
          d="M21.2 22.8C21.2 19.9 24.2 17.7 28 17.7C31.8 17.7 34.8 19.9 34.8 22.8"
          stroke="#F25E73"
          strokeWidth="1.8"
          strokeLinecap="round"
        />
        <path
          d="M21.5 22.9C22.5 20.5 24.9 18.8 28 18.8C31.1 18.8 33.5 20.5 34.5 22.9"
          fill="#FFFDFD"
        />

        {/* strawberry */}
        <path
          d="M28 11.8C30.7 11.8 32.3 13.3 32.3 15.4C32.3 17.1 30.7 18.4 28 18.4C25.3 18.4 23.7 17.1 23.7 15.4C23.7 13.3 25.3 11.8 28 11.8Z"
          fill="#E0394F"
        />
        <path d="M25.9 12.2L28 10.5L30.1 12.2L29 13.6L28 12.95L27 13.6Z" fill="#4A8B3A" />
        <circle cx="26.7" cy="15.2" r="0.45" fill="#FFE2E7" />
        <circle cx="29.3" cy="15.8" r="0.45" fill="#FFE2E7" />
        <circle cx="28" cy="16.55" r="0.45" fill="#FFE2E7" />

        {/* tiny heart accent */}
        <path
          d="M40.5 16.5C39.6 15.6 38.2 15.6 38.2 17.1C38.2 18.3 40.5 20 40.5 20C40.5 20 42.8 18.3 42.8 17.1C42.8 15.6 41.4 15.6 40.5 16.5Z"
          fill="#F25E73"
          opacity="0.9"
        />
      </svg>

      {showText && (
        <div className={`${stacked ? 'text-center' : 'leading-none'} select-none`}>
          <div className={`font-brand text-coral ${stacked ? 'text-[42px]' : 'text-[32px] leading-none'}`}>
            Bake Atr Style
          </div>
          {!stacked && (
            <div className="-mt-0.5 pl-1 text-[9px] font-semibold tracking-[0.18em] text-ink-200 uppercase">
              আর্টিজান কেক
            </div>
          )}
        </div>
      )}
    </div>
  );
}
```

### `src/components/ChatBot.tsx`

```tsx
import { useEffect, useRef, useState } from 'react';
import { MessageCircle, X, Send, Phone } from 'lucide-react';
import { useSettings } from '../lib/store';
import { products } from '../lib/data';
import { formatINR } from '../lib/store';
import { waLink } from '../lib/utils';

type Msg = { role: 'bot' | 'user'; text: string };

const QUICK = [
  'মেনু দেখান',
  'বেস্টসেলার?',
  'কাস্টমাইজ কিভাবে?',
  'ডেলিভারি সময়?',
  'দাম ও পেমেন্ট?',
];

export default function ChatBot() {
  const { settings } = useSettings();
  const [open, setOpen] = useState(false);
  const [msgs, setMsgs] = useState<Msg[]>([
    { role: 'bot', text: 'হাই! আমি BakeBot 🍰 — কেক সম্পর্কে যেকোনো প্রশ্ন করুন।' },
  ]);
  const [input, setInput] = useState('');
  const [busy, setBusy] = useState(false);
  const endRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    endRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [msgs, open]);

  async function ask(question: string) {
    if (!question.trim()) return;
    setMsgs((m) => [...m, { role: 'user', text: question }]);
    setInput('');
    setBusy(true);

    let reply = '';
    if (settings.geminiApiKey) {
      try {
        const ctx = `You are BakeBot, a helpful assistant for Bake Art Style bakery. Menu: ${products
          .map((p) => `${p.name} (₹${p.price})`).join(', ')}. Delivery: ${settings.deliveryEstimate}. Free delivery over ₹${settings.freeDeliveryThreshold}. WhatsApp: ${settings.whatsappNumber}. Be friendly, concise.`;
        const res = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${settings.geminiApiKey}`,
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              contents: [{ parts: [{ text: `${ctx}\n\nUser: ${question}` }] }],
            }),
          }
        );
        const json = await res.json();
        reply = json?.candidates?.[0]?.content?.parts?.[0]?.text || ruleReply(question);
      } catch {
        reply = ruleReply(question);
      }
    } else {
      reply = ruleReply(question);
    }
    setMsgs((m) => [...m, { role: 'bot', text: reply }]);
    setBusy(false);
  }

  function ruleReply(q: string): string {
    const lo = q.toLowerCase();
    if (lo.includes('menu') || lo.includes('মেনু')) {
      return 'আমাদের টপ কেক: ' + products.slice(0, 5).map((p) => `${p.name} (${formatINR(p.price)})`).join(', ') + '। আরও দেখতে শপ ট্যাব দেখুন!';
    }
    if (lo.includes('best') || lo.includes('সেরা')) {
      const b = products.filter((p) => p.bestseller).slice(0, 3);
      return 'বেস্টসেলার: ' + b.map((p) => `${p.name} (${formatINR(p.price)})`).join(', ') + '।';
    }
    if (lo.includes('custom') || lo.includes('কাস্টম')) {
      return 'যেকোনো কেক খুলে “এই কেকটি কাস্টমাইজ করুন” চাপুন — ৫ ধাপে শেপ, ফ্লেভার, ওজন, কালার ও মেসেজ বাছুন। ✨';
    }
    if (lo.includes('deliver') || lo.includes('ডেলিভারি')) {
      return `ডেলিভারি সময়: ${settings.deliveryEstimate}। ${formatINR(settings.freeDeliveryThreshold)}-এর বেশি অর্ডারে ফ্রি।`;
    }
    if (lo.includes('price') || lo.includes('payment') || lo.includes('দাম') || lo.includes('পেমেন্ট')) {
      return `কেক শুরু ${formatINR(699)} থেকে। আমরা কার্ড, বিকাশ/নগদ ও ক্যাশ অন ডেলিভারি গ্রহণ করি। ${settings.promoCode} কোডে ${settings.promoPercent}% ছাড়!`;
    }
    return 'সাহায্য করতে পেরে খুশি! quick reply ব্যবহার করুন অথবা WhatsApp-এ কথা বলুন।';
  }

  return (
    <>
      {!open && (
        <button
          onClick={() => setOpen(true)}
          className="btn-primary absolute right-4 bottom-24 z-30 flex h-14 w-14 items-center justify-center rounded-full active:scale-90"
          aria-label="Chat"
        >
          <MessageCircle className="h-6 w-6" />
        </button>
      )}

      {open && (
        <div className="absolute inset-0 z-50 flex items-end justify-center anim-fade">
          <div className="absolute inset-0 bg-ink/40" onClick={() => setOpen(false)} />
          <div className="relative flex h-[80%] w-full max-w-md flex-col overflow-hidden rounded-t-[28px] bg-cream anim-up"
               style={{ boxShadow: '0 -20px 60px -20px rgba(26,19,17,.25)' }}>
            <header className="flex flex-shrink-0 items-center justify-between bg-white px-5 py-3" style={{ boxShadow: '0 1px 0 rgba(26,19,17,.05)' }}>
              <div className="flex items-center gap-2.5">
                <div className="flex h-9 w-9 items-center justify-center rounded-full bg-coral-50 text-coral">
                  <MessageCircle className="h-[17px] w-[17px]" />
                </div>
                <div>
                  <div className="font-display text-[15px] font-bold text-ink">BakeBot</div>
                  <div className="text-[10.5px] text-emerald-600">অনলাইন · দ্রুত রিপ্লাই</div>
                </div>
              </div>
              <button onClick={() => setOpen(false)} className="flex h-9 w-9 items-center justify-center rounded-full bg-cream text-ink-200 active:scale-90">
                <X className="h-[18px] w-[18px]" />
              </button>
            </header>

            <div className="no-scrollbar flex-1 space-y-2 overflow-y-auto p-4">
              {msgs.map((m, i) => (
                <div key={i} className={`flex ${m.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                  <div className={`max-w-[85%] rounded-2xl px-3.5 py-2.5 text-[13px] leading-relaxed ${
                    m.role === 'user'
                      ? 'bg-coral text-white'
                      : 'bg-white text-ink'
                  }`} style={m.role === 'bot' ? { boxShadow: '0 1px 2px rgba(26,19,17,.04)' } : {}}>
                    {m.text}
                  </div>
                </div>
              ))}
              {busy && (
                <div className="flex justify-start">
                  <div className="rounded-2xl bg-white px-4 py-2 text-[13px] text-ink-200">…</div>
                </div>
              )}
              <div ref={endRef} />
            </div>

            <div className="flex-shrink-0 border-t border-ink-50 bg-white px-4 py-3">
              <div className="no-scrollbar mb-2 flex gap-1.5 overflow-x-auto">
                {QUICK.map((q) => (
                  <button key={q} onClick={() => ask(q)} className="chip flex-shrink-0">
                    {q}
                  </button>
                ))}
                <a
                  href={waLink(settings.whatsappNumber, 'Hi! I need help with my order.')}
                  target="_blank" rel="noreferrer"
                  className="chip flex-shrink-0 bg-emerald-50 text-emerald-700 !border-emerald-200"
                >
                  <Phone className="h-3 w-3" /> মানুষের সাথে কথা বলুন
                </a>
              </div>
              <div className="flex items-center gap-2">
                <input
                  value={input}
                  onChange={(e) => setInput(e.target.value)}
                  onKeyDown={(e) => e.key === 'Enter' && ask(input)}
                  placeholder="মেসেজ লিখুন…"
                  className="h-11 flex-1 rounded-2xl border border-ink-50 bg-white px-4 text-[13.5px] outline-none focus:border-coral focus:ring-4 focus:ring-coral/10"
                />
                <button
                  onClick={() => ask(input)}
                  className="btn-primary flex h-11 w-11 items-center justify-center rounded-2xl"
                >
                  <Send className="h-4 w-4" />
                </button>
              </div>
            </div>
          </div>
        </div>
      )}
    </>
  );
}
```

### `src/components/Header.tsx`

```tsx
import { useRef, useState } from 'react';
import { Heart, ShoppingBag, Bell } from 'lucide-react';
import { useUI, useCart, useUser } from '../lib/store';
import BrandLogo from './BrandLogo';
import NotificationsSheet from './NotificationsSheet';

export default function Header() {
  const { go, setTab, notifications, setView } = useUI();
  const { items } = useCart();
  const { wishlist } = useUser();
  const cartCount = items.reduce((s, i) => s + i.quantity, 0);
  const wishCount = wishlist.length;
  const unreadCount = notifications.filter((n) => !n.read).length;
  const [showNotif, setShowNotif] = useState(false);

  // 5-tap admin gate
  const tapsRef = useRef<number[]>([]);
  const handleLogoTap = () => {
    const now = Date.now();
    tapsRef.current = [...tapsRef.current, now].filter((t) => now - t < 3000);
    if (tapsRef.current.length >= 5) {
      tapsRef.current = [];
      setView({ name: 'admin' });
      return;
    }
    setTab('home');
  };

  return (
    <>
      <header className="flex flex-shrink-0 items-center justify-between px-5 pb-3 pt-4">
        <button
          onClick={handleLogoTap}
          className="flex items-center gap-2.5 transition active:scale-95"
        >
          <BrandLogo size={36} showText />
        </button>

        <div className="flex items-center gap-1">
          <button
            onClick={() => setShowNotif(true)}
            className="relative flex h-10 w-10 items-center justify-center rounded-full text-ink-300 transition active:scale-90 hover:bg-ink-50"
            aria-label="Notifications"
          >
            <Bell className="h-[19px] w-[19px]" strokeWidth={1.8} />
            {unreadCount > 0 && (
              <span className="absolute top-1 right-1 h-2 w-2 rounded-full bg-coral" />
            )}
          </button>
          <button
            onClick={() => setView({ name: 'wishlist' })}
            className="relative flex h-10 w-10 items-center justify-center rounded-full text-ink-300 transition active:scale-90 hover:bg-ink-50"
            aria-label="Wishlist"
          >
            <Heart
              className={`h-[19px] w-[19px] ${wishCount > 0 ? 'fill-coral text-coral' : ''}`}
              strokeWidth={1.8}
            />
            {wishCount > 0 && (
              <span className="absolute top-1 right-1 flex h-4 min-w-[16px] items-center justify-center rounded-full bg-coral px-1 text-[9px] font-bold text-white">
                {wishCount}
              </span>
            )}
          </button>
          <button
            onClick={() => go({ name: 'cart' })}
            className="relative flex h-10 w-10 items-center justify-center rounded-full bg-ink text-white transition active:scale-90"
            aria-label="Cart"
          >
            <ShoppingBag className="h-[18px] w-[18px]" strokeWidth={2} />
            {cartCount > 0 && (
              <span className="absolute -top-1 -right-1 flex h-5 min-w-[20px] items-center justify-center rounded-full bg-coral px-1 text-[10px] font-bold text-white ring-2 ring-cream">
                {cartCount}
              </span>
            )}
          </button>
        </div>
      </header>
      <NotificationsSheet open={showNotif} onClose={() => setShowNotif(false)} />
    </>
  );
}
```

### `src/components/LocationGate.tsx`

```tsx
import { useEffect, useState } from 'react';
import { MapPin, Loader2, X } from 'lucide-react';
import { useLocation, useSettings, useAuth } from '../lib/store';
import { useLocationGate } from '../hooks/useLocationGate';
import { waLink } from '../lib/utils';

export default function LocationGate() {
  const { verified } = useLocation();
  const { settings } = useSettings();
  const { user } = useAuth();
  const [dismissed, setDismissed] = useState(false);
  const { status, detect } = useLocationGate();

  useEffect(() => {
    setDismissed(false);
  }, [user?.id]);

  if (!user) return null;
  if (verified) return null;
  if (dismissed) return null;
  if (!settings.deliveryZonesEnabled) return null;
  if (user.email && user.email === settings.adminEmail) return null;

  return (
    <div className="absolute inset-0 z-40 flex items-end justify-center anim-fade">
      <div className="absolute inset-0 bg-ink/40" onClick={() => setDismissed(true)} />
      <div className="relative w-full max-w-md rounded-t-[28px] bg-white p-5 pb-8 anim-up"
           style={{ boxShadow: '0 -20px 60px -20px rgba(26,19,17,.25)' }}>
        <div className="mb-3 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="flex h-9 w-9 items-center justify-center rounded-full bg-coral-50 text-coral">
              <MapPin className="h-[17px] w-[17px]" />
            </div>
            <div>
              <div className="section-eyebrow">ডেলিভারি</div>
              <div className="font-display text-[18px] font-bold tracking-tight text-ink">
                কোথায় ডেলিভারি দেব?
              </div>
            </div>
          </div>
          <button onClick={() => setDismissed(true)} className="flex h-9 w-9 items-center justify-center rounded-full bg-cream text-ink-200 active:scale-90">
            <X className="h-[18px] w-[18px]" />
          </button>
        </div>

        {status === 'blocked' ? (
          <>
            <p className="text-[13px] text-ink-200">{settings.outOfZoneMessage}</p>
            <a
              href={waLink(settings.whatsappNumber, 'Hi! I would like to order a cake.')}
              target="_blank" rel="noreferrer"
              className="btn-primary mt-3 flex h-12 w-full items-center justify-center gap-2 rounded-2xl text-[13.5px] font-bold"
            >
              WhatsApp-এ অর্ডার করুন
            </a>
          </>
        ) : (
          <>
            <p className="text-[13px] text-ink-200">
              আমরা {settings.allowedZones.length}টি এলাকায় ডেলিভারি দিই। লোকেশন নিশ্চিত করুন।
            </p>
            <button
              onClick={detect}
              disabled={status === 'requesting'}
              className="btn-primary mt-3 flex h-12 w-full items-center justify-center gap-2 rounded-2xl text-[14px] font-bold"
            >
              {status === 'requesting' ? (
                <><Loader2 className="h-4 w-4 animate-spin" /> লোকেশন দেখা হচ্ছে…</>
              ) : (
                <><MapPin className="h-4 w-4" /> আমার লোকেশন দেখুন</>
              )}
            </button>
            <button
              onClick={() => setDismissed(true)}
              className="mt-2 w-full text-center text-[12.5px] font-semibold text-ink-200"
            >
              এখন স্কিপ করুন
            </button>
          </>
        )}
      </div>
    </div>
  );
}
```

### `src/components/NotificationsSheet.tsx`

```tsx
import { X, Bell, CheckCheck } from 'lucide-react';
import { useUI } from '../lib/store';

export default function NotificationsSheet({ open, onClose }: { open: boolean; onClose: () => void }) {
  const { notifications, markAllRead } = useUI();
  if (!open) return null;

  return (
    <div className="absolute inset-0 z-50 flex items-end justify-center anim-fade">
      <div className="absolute inset-0 bg-ink/40" onClick={onClose} />
      <div className="relative max-h-[70%] w-full max-w-md overflow-hidden rounded-t-[28px] bg-cream anim-up"
           style={{ boxShadow: '0 -20px 60px -20px rgba(26,19,17,.25)' }}>
        <header className="flex items-center justify-between bg-white px-5 py-4">
          <div className="flex items-center gap-2">
            <div className="flex h-9 w-9 items-center justify-center rounded-full bg-coral-50 text-coral">
              <Bell className="h-[17px] w-[17px]" />
            </div>
            <div>
              <div className="font-display text-[16px] font-bold text-ink">নোটিফিকেশন</div>
              <div className="text-[11px] text-ink-200">{notifications.length}টি আপডেট</div>
            </div>
          </div>
          <div className="flex items-center gap-1">
            {notifications.length > 0 && (
              <button onClick={markAllRead} className="flex h-9 items-center gap-1 rounded-full px-2.5 text-[11px] font-bold text-coral hover:bg-coral-50">
                <CheckCheck className="h-3.5 w-3.5" /> সব পড়া
              </button>
            )}
            <button onClick={onClose} className="flex h-9 w-9 items-center justify-center rounded-full bg-cream text-ink-200 active:scale-90">
              <X className="h-[18px] w-[18px]" />
            </button>
          </div>
        </header>
        <div className="no-scrollbar max-h-[60vh] overflow-y-auto p-4">
          {notifications.length === 0 ? (
            <div className="py-12 text-center">
              <div className="text-4xl">🔔</div>
              <p className="mt-2 text-[13px] font-medium text-ink-300">এখনো নোটিফিকেশন নেই</p>
              <p className="text-[11px] text-ink-200">অর্ডার ও প্রোমো আপডেট এখানে দেখবেন</p>
            </div>
          ) : (
            <div className="space-y-2">
              {notifications.map((n) => (
                <div
                  key={n.id}
                  className="rounded-2xl bg-white p-3"
                  style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 4px 16px -12px rgba(26,19,17,.16)' }}
                >
                  <div className="flex items-start justify-between gap-2">
                    <div className="flex-1">
                      <div className="text-[13px] font-bold text-ink">{n.title}</div>
                      <div className="mt-0.5 text-[11.5px] text-ink-200">{n.body}</div>
                    </div>
                    {!n.read && <span className="mt-1.5 h-2 w-2 flex-shrink-0 rounded-full bg-coral" />}
                  </div>
                  <div className="mt-1.5 text-[10px] text-ink-200">
                    {new Date(n.createdAt).toLocaleString()}
                  </div>
                </div>
              ))}
            </div>
          )}
        </div>
      </div>
    </div>
  );
}
```

### `src/components/OccasionIcon.tsx`

```tsx
type OccasionIconProps = {
  id: string;
  size?: number;
  className?: string;
};

export default function OccasionIcon({ id, size = 24, className = '' }: OccasionIconProps) {
  const common = {
    width: size,
    height: size,
    viewBox: '0 0 24 24',
    fill: 'none',
    stroke: 'currentColor',
    strokeWidth: 1.9,
    strokeLinecap: 'round' as const,
    strokeLinejoin: 'round' as const,
    className,
  };

  if (id === 'birthday') {
    return (
      <svg {...common}>
        <path d="M12 4v3" />
        <path d="M10.5 5.2 12 3.7l1.5 1.5" />
        <path d="M5 12.5h14" />
        <path d="M6.5 9.5h11A1.5 1.5 0 0 1 19 11v7.5A1.5 1.5 0 0 1 17.5 20h-11A1.5 1.5 0 0 1 5 18.5V11a1.5 1.5 0 0 1 1.5-1.5Z" />
        <path d="M5 14.5c1.4 0 1.4 1 2.8 1s1.4-1 2.8-1 1.4 1 2.8 1 1.4-1 2.8-1 1.4 1 2.8 1" />
      </svg>
    );
  }

  if (id === 'anniversary') {
    return (
      <svg {...common}>
        <path d="M12 20s-7-4.35-7-10a3.9 3.9 0 0 1 7-2.35A3.9 3.9 0 0 1 19 10c0 5.65-7 10-7 10Z" />
        <path d="M9.2 10.2h.01" />
        <path d="M14.8 10.2h.01" />
      </svg>
    );
  }

  if (id === 'cupcakes') {
    return (
      <svg {...common}>
        <path d="M8 12.2c-.9-.6-1.3-1.4-1.3-2.3 0-2 2.2-3.6 5.3-3.6s5.3 1.6 5.3 3.6c0 .9-.4 1.7-1.3 2.3" />
        <path d="M7 12h10l-1.2 8H8.2L7 12Z" />
        <path d="M9 15h6" />
        <path d="M10 18h4" />
        <path d="M12 4.5v1.3" />
      </svg>
    );
  }

  if (id === 'gift') {
    return (
      <svg {...common}>
        <path d="M4.5 11h15v8.5A1.5 1.5 0 0 1 18 21H6a1.5 1.5 0 0 1-1.5-1.5V11Z" />
        <path d="M3.8 7.5h16.4V11H3.8z" />
        <path d="M12 7.5V21" />
        <path d="M12 7.5c-2.7 0-4.5-.8-4.5-2.2C7.5 4.2 8.4 3.5 9.4 4c1.2.5 2 1.8 2.6 3.5Z" />
        <path d="M12 7.5c2.7 0 4.5-.8 4.5-2.2 0-1.1-.9-1.8-1.9-1.3-1.2.5-2 1.8-2.6 3.5Z" />
      </svg>
    );
  }

  return (
    <svg {...common}>
      <path d="M12 3.5 13.8 8l4.7 1.7-4.7 1.8L12 16l-1.8-4.5-4.7-1.8L10.2 8 12 3.5Z" />
      <path d="M18 14.5 18.8 17l2.2.8-2.2.9L18 21l-.8-2.3-2.2-.9 2.2-.8.8-2.5Z" />
    </svg>
  );
}
```

### `src/components/OrderTimeline.tsx`

```tsx
import { Check, Package, ChefHat, Truck } from 'lucide-react';
import type { OrderStatus } from '../types';

export const STATUSES: { key: OrderStatus; label: string; icon: any }[] = [
  { key: 'placed',    label: 'প্লেসড',      icon: Check },
  { key: 'confirmed', label: 'কনফার্মড',    icon: Package },
  { key: 'baking',    label: 'বেকিং',       icon: ChefHat },
  { key: 'ready',     label: 'রেডি',        icon: Package },
  { key: 'out',       label: 'ডেলিভারি',    icon: Truck },
  { key: 'delivered', label: 'ডেলিভার্ড',   icon: Check },
];

export default function OrderTimeline({ status, compact = false }: { status: OrderStatus; compact?: boolean }) {
  const currentIdx = STATUSES.findIndex((s) => s.key === status);

  return (
    <div>
      <div className="flex items-center gap-1">
        {STATUSES.map((s, i) => (
          <div
            key={s.key}
            className={`h-1 flex-1 rounded-full transition-all ${i <= currentIdx ? 'bg-coral' : 'bg-ink-50'}`}
          />
        ))}
      </div>
      {!compact && (
        <div className="mt-2 flex items-center gap-0.5">
          {STATUSES.map((s, i) => {
            const done = i <= currentIdx;
            return (
              <div key={s.key} className="flex flex-1 flex-col items-center gap-1">
                <div className={`flex h-5 w-5 items-center justify-center rounded-full transition ${done ? 'bg-coral text-white' : 'bg-ink-50 text-ink-200'}`}>
                  <s.icon className="h-3 w-3" strokeWidth={2.5} />
                </div>
                <span className={`text-[9px] font-semibold ${done ? 'text-ink' : 'text-ink-200'}`}>
                  {s.label}
                </span>
              </div>
            );
          })}
        </div>
      )}
    </div>
  );
}
```

### `src/components/PhoneFrame.tsx`

```tsx
import type { ReactNode } from 'react';

/**
 * Phone frame:
 * - On small viewports: fullscreen native mobile experience.
 * - On md+: centered "phone" stage with soft warm gradients around it.
 */
export default function PhoneFrame({ children }: { children: ReactNode }) {
  return (
    <div className="min-h-screen w-full mesh-warm">
      {/* Desktop stage */}
      <div className="hidden md:block">
        <div className="mx-auto flex min-h-screen items-center justify-center px-6 py-10">
          <div className="relative">
            {/* Decorative warm blobs */}
            <div className="pointer-events-none absolute -inset-40">
              <div className="anim-blob absolute top-10 left-0 h-72 w-72 rounded-full bg-coral-200/40 blur-3xl" />
              <div className="anim-blob absolute right-0 bottom-10 h-80 w-80 rounded-full bg-blush-200/50 blur-3xl" style={{ animationDelay: '4s' }} />
              <div className="absolute top-1/3 right-1/3 h-64 w-64 rounded-full bg-gold/15 blur-3xl" />
            </div>

            {/* Phone bezel — modern minimal */}
            <div
              className="relative rounded-[44px] border border-black/10 bg-[#1a1311] p-[8px] shadow-[0_50px_100px_-30px_rgba(26,19,17,.45),0_0_0_1px_rgba(255,255,255,.04)_inset]"
              style={{
                height: 'min(880px, calc(100vh - 60px))',
                width: 'min(420px, calc((100vh - 60px) * 0.477))',
              }}
            >
              <div className="relative h-full w-full overflow-hidden rounded-[36px] bg-cream">
                <div className="absolute inset-0 flex flex-col overflow-hidden">{children}</div>
                <HomeIndicator />
              </div>
            </div>
          </div>
        </div>
      </div>

      {/* Mobile / native */}
      <div className="relative h-[100dvh] overflow-hidden md:hidden">
        <div className="absolute inset-0 flex flex-col overflow-hidden">{children}</div>
      </div>
    </div>
  );
}

function HomeIndicator() {
  return (
    <div className="pointer-events-none absolute right-0 bottom-1.5 left-0 z-50 flex justify-center">
      <div className="h-[5px] w-[130px] rounded-full bg-ink/85" />
    </div>
  );
}
```

### `src/components/ProductCard.tsx`

```tsx
import { Heart, Plus, Star } from 'lucide-react';
import { useCart, formatINR } from '../lib/store';
import type { Product } from '../types';

type Props = {
  product: Product;
  wished: boolean;
  onOpen: () => void;
  onWish: (id: string) => void;
  variant?: 'horizontal' | 'grid';
};

export default function ProductCard({ product, wished, onOpen, onWish, variant = 'horizontal' }: Props) {
  const { add } = useCart();

  const handleAdd = (e: React.MouseEvent) => {
    e.stopPropagation();
    e.preventDefault();
    add({
      productId: product.id,
      name: product.name,
      image: product.image,
      size: product.weights[0].size,
      flavor: product.flavors[0],
      price: product.price,
      quantity: 1,
    });
  };

  const handleWish = (e: React.MouseEvent) => {
    e.stopPropagation();
    e.preventDefault();
    onWish(product.id);
  };

  if (variant === 'grid') {
    return (
      <article
        onClick={onOpen}
        className="group relative cursor-pointer overflow-hidden rounded-3xl bg-white transition active:scale-[.98]"
        style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 12px 32px -20px rgba(26,19,17,.18)' }}
      >
        <div className="relative aspect-square overflow-hidden">
          <img
            src={product.image}
            alt={product.name}
            loading="lazy"
            className="h-full w-full object-cover transition-transform duration-700 group-hover:scale-[1.04]"
          />

          {/* Wishlist */}
          <button
            onClick={handleWish}
            className={`absolute top-3 right-3 flex h-9 w-9 items-center justify-center rounded-full backdrop-blur-md transition active:scale-90 ${
              wished ? 'bg-white text-coral' : 'bg-white/90 text-ink-200'
            }`}
            style={{ boxShadow: '0 4px 14px -6px rgba(26,19,17,.25)' }}
          >
            <Heart className={`h-[15px] w-[15px] ${wished ? 'fill-current' : ''}`} strokeWidth={2} />
          </button>

          {/* Badges */}
          <div className="absolute top-3 left-3 flex flex-col gap-1.5">
            {product.bestseller && (
              <span className="rounded-full bg-ink px-2.5 py-1 text-[10px] font-bold uppercase tracking-wide text-white">
                সেরা
              </span>
            )}
            {product.newArrival && (
              <span className="rounded-full bg-coral px-2.5 py-1 text-[10px] font-bold uppercase tracking-wide text-white">
                নতুন
              </span>
            )}
          </div>
        </div>

        <div className="p-3.5">
          <div className="flex items-center gap-1 text-[11px]">
            <Star className="h-3 w-3 fill-gold text-gold" />
            <span className="font-bold text-ink">{product.rating}</span>
            <span className="text-ink-200">({product.reviews.toLocaleString()})</span>
          </div>
          <h3 className="mt-1 line-clamp-1 font-display text-[16px] font-bold tracking-tight text-ink">
            {product.name}
          </h3>
          <div className="mt-2 flex items-center justify-between">
            <span className="font-display text-[17px] font-bold tabular text-ink">
              {formatINR(product.price)}
            </span>
            <button
              onClick={handleAdd}
              className="flex h-9 w-9 items-center justify-center rounded-full bg-coral text-white shadow-[0_8px_20px_-8px_rgba(242,94,115,.5)] transition active:scale-90 hover:brightness-105"
              aria-label="Add to cart"
            >
              <Plus className="h-4 w-4" strokeWidth={2.5} />
            </button>
          </div>
        </div>
      </article>
    );
  }

  // Horizontal scroll variant
  return (
    <article
      onClick={onOpen}
      className="group relative flex w-[170px] flex-shrink-0 cursor-pointer flex-col overflow-hidden rounded-3xl bg-white transition active:scale-[.98]"
      style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 12px 32px -20px rgba(26,19,17,.18)' }}
    >
      <div className="relative aspect-square overflow-hidden">
        <img
          src={product.image}
          alt={product.name}
          loading="lazy"
          className="h-full w-full object-cover transition-transform duration-700 group-hover:scale-[1.04]"
        />

        <button
          onClick={handleWish}
          className={`absolute top-3 right-3 flex h-8 w-8 items-center justify-center rounded-full backdrop-blur-md transition active:scale-90 ${
            wished ? 'bg-white text-coral' : 'bg-white/90 text-ink-200'
          }`}
          style={{ boxShadow: '0 4px 12px -6px rgba(26,19,17,.25)' }}
        >
          <Heart className={`h-3.5 w-3.5 ${wished ? 'fill-current' : ''}`} strokeWidth={2} />
        </button>

        <div className="absolute top-3 left-3 flex flex-col gap-1">
          {product.bestseller && (
            <span className="rounded-full bg-ink px-2 py-0.5 text-[9px] font-bold uppercase tracking-wide text-white">
              সেরা
            </span>
          )}
          {product.newArrival && (
            <span className="rounded-full bg-coral px-2 py-0.5 text-[9px] font-bold uppercase tracking-wide text-white">
              নতুন
            </span>
          )}
        </div>
      </div>

      <div className="flex flex-1 flex-col p-3">
        <div className="flex items-center gap-1 text-[10px]">
          <Star className="h-2.5 w-2.5 fill-gold text-gold" />
          <span className="font-bold text-ink">{product.rating}</span>
          <span className="text-ink-200">({product.reviews.toLocaleString()})</span>
        </div>
        <h3 className="mt-1 line-clamp-1 font-display text-[15px] font-bold tracking-tight text-ink">
          {product.name}
        </h3>
        <div className="mt-auto flex items-center justify-between pt-2">
          <span className="font-display text-[15px] font-bold tabular text-ink">
            {formatINR(product.price)}
          </span>
          <button
            onClick={handleAdd}
            className="flex h-8 w-8 items-center justify-center rounded-full bg-coral text-white shadow-[0_6px_16px_-8px_rgba(242,94,115,.5)] transition active:scale-90"
            aria-label="Add to cart"
          >
            <Plus className="h-3.5 w-3.5" strokeWidth={2.5} />
          </button>
        </div>
      </div>
    </article>
  );
}
```

### `src/components/SearchBar.tsx`

```tsx
import { Search } from 'lucide-react';
import { forwardRef } from 'react';

type Props = {
  value: string;
  onChange: (v: string) => void;
  placeholder?: string;
  className?: string;
};

const SearchBar = forwardRef<HTMLInputElement, Props>(
  ({ value, onChange, placeholder = 'কেক, উপলক্ষ বা ফ্লেভার খুঁজুন…', className = '' }, ref) => {
    return (
      <div className={`relative ${className}`}>
        <div className="pointer-events-none absolute top-1/2 left-4 -translate-y-1/2 text-ink-100">
          <Search className="h-[18px] w-[18px]" strokeWidth={2} />
        </div>
        <input
          ref={ref}
          value={value}
          onChange={(e) => onChange(e.target.value)}
          placeholder={placeholder}
          className="h-12 w-full rounded-2xl border border-ink-50/80 bg-white pl-11 pr-4 text-[14px] font-medium text-ink outline-none transition placeholder:font-normal placeholder:text-ink-100 focus:border-coral focus:bg-white focus:ring-4 focus:ring-coral/10"
        />
      </div>
    );
  }
);

SearchBar.displayName = 'SearchBar';
export default SearchBar;
```

### `src/components/SectionHeader.tsx`

```tsx
import { ChevronRight } from 'lucide-react';

type Props = {
  eyebrow?: string;
  title: string;
  subtitle?: string;
  action?: { label: string; onClick: () => void };
};

export default function SectionHeader({ eyebrow, title, subtitle, action }: Props) {
  return (
    <div className="flex items-end justify-between px-5">
      <div>
        {eyebrow && <div className="section-eyebrow">{eyebrow}</div>}
        <h2 className="mt-1 font-display text-[22px] font-bold tracking-tight text-ink">
          {title}
        </h2>
        {subtitle && <p className="mt-0.5 text-[13px] text-ink-200">{subtitle}</p>}
      </div>
      {action && (
        <button
          onClick={action.onClick}
          className="flex items-center gap-0.5 text-[13px] font-semibold text-coral transition active:scale-95"
        >
          {action.label}
          <ChevronRight className="h-3.5 w-3.5" strokeWidth={2.5} />
        </button>
      )}
    </div>
  );
}
```

### `src/hooks/useAuth.ts`

```ts
import { useEffect, useRef, useState } from 'react';
import toast from 'react-hot-toast';
import { supabase, isSupabaseConfigured } from '../lib/supabase';
import { useAuth as useAuthStore } from '../lib/store';
import { ls } from '../lib/utils';

const DEMO_OTP_KEY = 'bakeart-pending-otp';

export function useAuth() {
  const { user, login, logout } = useAuthStore();
  const [loading, setLoading] = useState(false);
  const subRef = useRef<{ data: { subscription: { unsubscribe: () => void } } } | null>(null);

  useEffect(() => {
    if (!isSupabaseConfigured() || !supabase) return;
    // Hydrate current session
    supabase.auth.getSession().then(({ data: { session } }) => {
      if (session?.user) {
        const u = session.user;
        login({
          id: u.id,
          name: (u.user_metadata as any)?.full_name || (u.email?.split('@')[0] ?? 'Guest'),
          email: u.email || '',
          phone: u.phone || '',
          avatar: (u.user_metadata as any)?.avatar_url || '',
        });
        upsertProfile(u);
      }
    });
    const sub = supabase.auth.onAuthStateChange((_event, session) => {
      if (session?.user) {
        const u = session.user;
        login({
          id: u.id,
          name: (u.user_metadata as any)?.full_name || (u.email?.split('@')[0] ?? 'Guest'),
          email: u.email || '',
          phone: u.phone || '',
          avatar: (u.user_metadata as any)?.avatar_url || '',
        });
        upsertProfile(u);
      } else {
        logout();
      }
    });
    subRef.current = sub as any;
    return () => subRef.current?.data.subscription.unsubscribe();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  async function upsertProfile(u: any) {
    if (!supabase) return;
    try {
      await supabase.from('profiles').upsert({
        id: u.id,
        email: u.email,
        name: (u.user_metadata as any)?.full_name || u.email?.split('@')[0],
        phone: u.phone || '',
        avatar: (u.user_metadata as any)?.avatar_url || '',
      });
    } catch {}
  }

  // ============= Send OTP =============
  async function sendOTP(identifier: string, mode: 'phone' | 'email') {
    setLoading(true);
    try {
      if (isSupabaseConfigured() && supabase) {
        const opts: any = mode === 'phone'
          ? { phone: identifier }
          : { email: identifier };
        const { error } = await supabase.auth.signInWithOtp(opts);
        if (error) throw error;
        toast.success('OTP পাঠানো হয়েছে! ' + (mode === 'phone' ? 'SMS দেখুন' : 'ইনবক্স দেখুন'));
      } else {
        // Demo mode
        ls.set(DEMO_OTP_KEY, { identifier, mode, code: '123456', at: Date.now() });
        toast.success('ডেমো মোড — OTP 123456 ব্যবহার করুন');
      }
    } catch (e: any) {
      toast.error(e?.message || 'OTP পাঠানো যায়নি');
    } finally {
      setLoading(false);
    }
  }

  // ============= Verify OTP =============
  async function verifyOTP(identifier: string, code: string, mode: 'phone' | 'email') {
    setLoading(true);
    try {
      if (isSupabaseConfigured() && supabase) {
        const opts: any = mode === 'phone'
          ? { phone: identifier, token: code, type: 'sms' }
          : { email: identifier, token: code, type: 'email' };
        const { data, error } = await supabase.auth.verifyOtp(opts);
        if (error) throw error;
        if (data.user) {
          const u = data.user;
          login({
            id: u.id,
            name: (u.user_metadata as any)?.full_name || (u.email?.split('@')[0] ?? 'Guest'),
            email: u.email || '',
            phone: u.phone || '',
            avatar: (u.user_metadata as any)?.avatar_url || '',
          });
          toast.success(`স্বাগতম${(u.user_metadata as any)?.full_name ? ', ' + (u.user_metadata as any).full_name : ''}! 🎂`);
          return true;
        }
        return false;
      }
      // Demo verify
      const pending = ls.get<{ identifier: string; code: string }>(DEMO_OTP_KEY, {} as any);
      if (pending.identifier === identifier && (code === '123456' || code === pending.code)) {
        const u = {
          id: 'demo-' + Math.random().toString(36).slice(2, 8),
          name: identifier.includes('@') ? identifier.split('@')[0] : 'Guest',
          email: mode === 'email' ? identifier : '',
          phone: mode === 'phone' ? identifier : '',
        };
        login(u);
        ls.remove(DEMO_OTP_KEY);
        toast.success(`Welcome, ${u.name}! 🎂`);
        return true;
      }
      toast.error('OTP সঠিক নয়');
      return false;
    } catch (e: any) {
      toast.error(e?.message || 'যাচাই করা যায়নি');
      return false;
    } finally {
      setLoading(false);
    }
  }

  // ============= Google OAuth =============
  async function signInWithGoogle() {
    if (!isSupabaseConfigured() || !supabase) {
      // Demo: just create a guest google user
      login({
        id: 'demo-google',
        name: 'Aanya Sharma',
        email: 'aanya@bakeartstyle.com',
        avatar: '',
      });
      toast.success('সাইন ইন হয়েছে (ডেমো মোড)');
      return;
    }
    try {
      await supabase.auth.signInWithOAuth({
        provider: 'google',
        options: { redirectTo: window.location.origin },
      });
    } catch (e: any) {
      toast.error(e?.message || 'Google সাইন ইন ব্যর্থ');
    }
  }

  // ============= Sign out =============
  async function signOut() {
    if (isSupabaseConfigured() && supabase) {
      await supabase.auth.signOut();
    }
    logout();
    toast.success('সাইন আউট হয়েছে');
  }

  return { user, loading, sendOTP, verifyOTP, signInWithGoogle, signOut };
}
```

### `src/hooks/useCustomers.ts`

```ts
import { useEffect, useState } from 'react';
import { supabase, isSupabaseConfigured } from '../lib/supabase';
import { useOrders } from './useOrders';

type Customer = {
  id: string;
  name: string;
  email: string;
  phone: string;
  avatar: string;
  totalSpent: number;
  orderCount: number;
  lastOrderDate: number;
  source: 'google' | 'otp' | 'guest';
};

export function useCustomers() {
  const { orders } = useOrders();
  const [customers, setCustomers] = useState<Customer[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Merge profiles from Supabase with order data
    if (!isSupabaseConfigured() || !supabase) {
      // Demo mode — aggregate from local orders only
      const agg = aggregateFromOrders(orders);
      setCustomers(agg);
      setLoading(false);
      return;
    }

    supabase
      .from('profiles')
      .select('*')
      .then(({ data: profiles }) => {
        const agg = aggregateFromOrders(orders, profiles || []);
        setCustomers(agg);
        setLoading(false);
      })
      .then(undefined, () => {
        setCustomers(aggregateFromOrders(orders));
        setLoading(false);
      });
  }, [orders]);

  return { customers, loading };
}

function aggregateFromOrders(orders: any[], profiles: any[] = []): Customer[] {
  const profileMap = new Map<string, any>();
  profiles.forEach((p) => profileMap.set(p.id, p));

  const map = new Map<string, Customer>();

  // From profiles (Google/OTP users)
  profiles.forEach((p) => {
    map.set(p.id, {
      id: p.id,
      name: p.name || p.email?.split('@')[0] || 'Anonymous',
      email: p.email || '',
      phone: p.phone || '',
      avatar: p.avatar || '',
      totalSpent: 0,
      orderCount: 0,
      lastOrderDate: 0,
      source: p.email?.endsWith('@gmail.com') ? 'google' : 'otp',
    });
  });

  // From orders (guests + link orders to profiles)
  orders.forEach((o) => {
    // If order has userId, link to profile
    if (o.userId && map.has(o.userId)) {
      const c = map.get(o.userId)!;
      c.totalSpent += o.total || 0;
      c.orderCount += 1;
      c.lastOrderDate = Math.max(c.lastOrderDate, o.createdAt || 0);
      return;
    }

    // Guest order — aggregate by phone
    const key = o.customer?.phone || `guest-${o.id}`;
    const prev = map.get(key);
    if (prev) {
      prev.totalSpent += o.total || 0;
      prev.orderCount += 1;
      prev.lastOrderDate = Math.max(prev.lastOrderDate, o.createdAt || 0);
      if (o.customer?.name) prev.name = o.customer.name;
      if (o.customer?.email) prev.email = o.customer.email;
    } else {
      map.set(key, {
        id: key,
        name: o.customer?.name || 'অতিথি',
        email: o.customer?.email || '',
        phone: o.customer?.phone || '',
        avatar: '',
        totalSpent: o.total || 0,
        orderCount: 1,
        lastOrderDate: o.createdAt || Date.now(),
        source: 'guest',
      });
    }
  });

  return Array.from(map.values()).sort((a, b) => b.totalSpent - a.totalSpent);
}
```

### `src/hooks/useGallery.ts`

```ts
import { useEffect, useState } from 'react';
import { supabase, isSupabaseConfigured } from '../lib/supabase';
import { ls } from '../lib/utils';
import type { GalleryItem } from '../types';

const LS_KEY = 'bakeart-gallery';

function rowToItem(r: any): GalleryItem {
  return {
    id: r.id,
    image: r.image,
    caption: r.caption || '',
    productId: r.product_id,
    createdAt: r.created_at ? new Date(r.created_at).getTime() : Date.now(),
  };
}

export function useGallery() {
  const [items, setItems] = useState<GalleryItem[]>(() => ls.get<GalleryItem[]>(LS_KEY, []));

  useEffect(() => {
    if (!isSupabaseConfigured() || !supabase) return;
    supabase
      .from('gallery_items')
      .select('*')
      .order('created_at', { ascending: false })
      .then(({ data, error }) => {
        if (!error && data) {
          const next = data.map(rowToItem);
          setItems(next);
          ls.set(LS_KEY, next);
        }
      });
  }, []);

  async function add(item: Omit<GalleryItem, 'id' | 'createdAt'>) {
    const it: GalleryItem = {
      ...item,
      id: 'g-' + Math.random().toString(36).slice(2, 8),
      createdAt: Date.now(),
    };
    if (isSupabaseConfigured() && supabase) {
      await supabase.from('gallery_items').insert({
        image: it.image, caption: it.caption, product_id: it.productId || null,
      });
    }
    const next = [it, ...items];
    setItems(next);
    ls.set(LS_KEY, next);
  }

  async function remove(id: string) {
    const next = items.filter((x) => x.id !== id);
    setItems(next);
    ls.set(LS_KEY, next);
    if (isSupabaseConfigured() && supabase) {
      await supabase.from('gallery_items').delete().eq('id', id);
    }
  }

  return { items, add, remove };
}
```

### `src/hooks/useLocationGate.ts`

```ts
import { useState } from 'react';
import toast from 'react-hot-toast';
import { useLocation, useSettings } from '../lib/store';
import { matchZone } from '../lib/zones';

type Status = 'idle' | 'requesting' | 'allowed' | 'blocked' | 'error';

export function useLocationGate() {
  const { setLocation, clearLocation, zone, verified } = useLocation();
  const { settings } = useSettings();
  const [status, setStatus] = useState<Status>(verified ? 'allowed' : 'idle');

  async function detect() {
    setStatus('requesting');
    if (!('geolocation' in navigator)) {
      setStatus('error');
      toast.error('Geolocation not supported');
      return;
    }
    try {
      const pos: GeolocationPosition = await new Promise((resolve, reject) => {
        navigator.geolocation.getCurrentPosition(resolve, reject, {
          enableHighAccuracy: true, timeout: 12000,
        });
      });
      const { latitude, longitude } = pos.coords;
      const addr = await reverseGeocode(latitude, longitude);
      const matched = matchZone(addr, settings.allowedZones);
      if (matched || !settings.deliveryZonesEnabled) {
        setLocation({ zone: matched, lat: latitude, lng: longitude, verified: true });
        setStatus('allowed');
        toast.success(matched ? `Delivering to ${matched}` : 'Location confirmed');
      } else {
        setLocation({ zone: null, lat: latitude, lng: longitude, verified: false });
        setStatus('blocked');
      }
    } catch (e: any) {
      setStatus('error');
      toast.error('Could not detect location');
    }
  }

  return { status, detect, clear: clearLocation, zone, verified };
}

async function reverseGeocode(lat: number, lng: number): Promise<string> {
  try {
    const res = await fetch(
      `https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}&zoom=10&addressdetails=1`,
      { headers: { 'Accept-Language': 'en' } }
    );
    const json = await res.json();
    return json.display_name || '';
  } catch {
    return '';
  }
}
```

### `src/hooks/useOrders.ts`

```ts
import { useEffect } from 'react';
import toast from 'react-hot-toast';
import { supabase, isSupabaseConfigured } from '../lib/supabase';
import { useOrders as useOrdersStore, useUI, useAuth } from '../lib/store';
import { genOrderId, playBeep } from '../lib/utils';
import type { Order } from '../types';

function rowToOrder(r: any): Order {
  return {
    id: r.id,
    userId: r.user_id,
    items: r.items || [],
    customer: r.customer || {},
    delivery: r.delivery || { date: '', time: '' },
    payment: r.payment || 'cash',
    subtotal: Number(r.subtotal) || 0,
    deliveryFee: Number(r.delivery_fee) || 0,
    discount: Number(r.discount) || 0,
    promoCode: r.promo_code || '',
    total: Number(r.total) || 0,
    status: r.status || 'placed',
    paymentScreenshot: r.payment_screenshot,
    zone: r.zone,
    gpsLat: r.gps_lat,
    gpsLng: r.gps_lng,
    locationVerified: r.location_verified,
    createdAt: r.created_at ? new Date(r.created_at).getTime() : Date.now(),
  };
}

export function useOrders() {
  const { orders, setOrders, addLocalOrder, updateStatus } = useOrdersStore();
  const { bumpNewOrders, pushNotification } = useUI();
  const { user } = useAuth();

  // Fetch + realtime subscribe
  useEffect(() => {
    if (!isSupabaseConfigured() || !supabase) return;
    let active = true;
    supabase
      .from('orders')
      .select('*')
      .order('created_at', { ascending: false })
      .then(({ data, error }) => {
        if (!active) return;
        if (!error && data) setOrders(data.map(rowToOrder));
      });

    const channel = supabase
      .channel('orders-changes')
      .on(
        'postgres_changes' as any,
        { event: 'INSERT', schema: 'public', table: 'orders' },
        (payload: any) => {
          const order = rowToOrder(payload.new);
          addLocalOrder(order);
          bumpNewOrders();
          pushNotification({
            title: 'নতুন অর্ডার এসেছে',
            body: `অর্ডার ${order.id} — ৳${order.total}`,
          });
          playBeep();
        }
      )
      .on(
        'postgres_changes' as any,
        { event: 'UPDATE', schema: 'public', table: 'orders' },
        (payload: any) => {
          const o = rowToOrder(payload.new);
          updateStatus(o.id, o.status);
        }
      )
      .subscribe();
    return () => {
      active = false;
      supabase!.removeChannel(channel);
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  async function placeOrder(
    data: Omit<Order, 'id' | 'createdAt' | 'status'>
  ): Promise<Order> {
    const o: Order = {
      ...data,
      id: genOrderId(),
      userId: user?.id,
      createdAt: Date.now(),
      status: 'placed',
    };
    addLocalOrder(o);
    if (isSupabaseConfigured() && supabase) {
      try {
        await supabase.from('orders').insert({
          id: o.id, user_id: o.userId || null,
          items: o.items, customer: o.customer, delivery: o.delivery,
          payment: o.payment, subtotal: o.subtotal, delivery_fee: o.deliveryFee,
          discount: o.discount || 0, promo_code: o.promoCode || null,
          total: o.total, status: o.status,
          payment_screenshot: o.paymentScreenshot || null,
          zone: o.zone || null, gps_lat: o.gpsLat || null, gps_lng: o.gpsLng || null,
          location_verified: !!o.locationVerified,
        });
      } catch (e: any) {
        toast.error('লোকালি সেভ হয়েছে — ক্লাউডে সিঙ্ক হয়নি');
      }
    }
    return o;
  }

  async function setOrderStatus(id: string, status: Order['status']) {
    updateStatus(id, status);
    if (isSupabaseConfigured() && supabase) {
      await supabase.from('orders').update({ status }).eq('id', id);
    }
  }

  return { orders, placeOrder, setOrderStatus };
}
```

### `src/hooks/useProducts.ts`

```ts
import { useEffect, useState } from 'react';
import { supabase, isSupabaseConfigured } from '../lib/supabase';
import { ls } from '../lib/utils';
import { products as SEED } from '../lib/data';
import type { Product } from '../types';

const LS_KEY = 'bakeart-products';

function rowToProduct(r: any): Product {
  return {
    id: r.id,
    name: r.name,
    tagline: r.tagline || '',
    description: r.description || '',
    price: Number(r.price) || 0,
    oldPrice: r.old_price ?? undefined,
    image: r.image || '',
    gallery: r.gallery || [],
    rating: Number(r.rating) || 0,
    reviews: Number(r.reviews) || 0,
    occasion: r.occasion || 'birthday',
    flavors: r.flavors || [],
    weights: r.weights || [],
    toppings: r.toppings || [],
    tags: r.tags || [],
    bestseller: !!r.bestseller,
    newArrival: !!r.new_arrival,
    approved: r.approved !== false,
  };
}

export function useProducts() {
  const [products, setProducts] = useState<Product[]>(() => ls.get<Product[]>(LS_KEY, SEED));
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (!isSupabaseConfigured() || !supabase) {
      setProducts(ls.get<Product[]>(LS_KEY, SEED));
      return;
    }
    setLoading(true);
    supabase
      .from('products')
      .select('*')
      .eq('approved', true)
      .order('created_at', { ascending: false })
      .then(({ data, error }) => {
        if (!error && data && data.length) {
          const list = data.map(rowToProduct);
          setProducts(list);
          ls.set(LS_KEY, list);
        } else {
          setProducts(ls.get<Product[]>(LS_KEY, SEED));
        }
        setLoading(false);
      });
  }, []);

  async function saveProduct(p: Product) {
    const next = products.find((x) => x.id === p.id)
      ? products.map((x) => (x.id === p.id ? p : x))
      : [p, ...products];
    setProducts(next);
    ls.set(LS_KEY, next);
    if (isSupabaseConfigured() && supabase) {
      await supabase.from('products').upsert({
        id: p.id, name: p.name, tagline: p.tagline, description: p.description,
        price: p.price, old_price: p.oldPrice ?? null, image: p.image,
        gallery: p.gallery || [], rating: p.rating, reviews: p.reviews,
        occasion: p.occasion, flavors: p.flavors, weights: p.weights,
        toppings: p.toppings || [], tags: p.tags || [],
        bestseller: !!p.bestseller, new_arrival: !!p.newArrival,
        approved: p.approved !== false,
      });
    }
  }

  async function deleteProduct(id: string) {
    const next = products.filter((x) => x.id !== id);
    setProducts(next);
    ls.set(LS_KEY, next);
    if (isSupabaseConfigured() && supabase) {
      await supabase.from('products').delete().eq('id', id);
    }
  }

  return { products, loading, saveProduct, deleteProduct };
}
```

### `src/hooks/useReviews.ts`

```ts
import { useEffect, useState } from 'react';
import { supabase, isSupabaseConfigured } from '../lib/supabase';
import { ls } from '../lib/utils';
import type { Review } from '../types';

const LS_KEY = 'bakeart-reviews';

function rowToReview(r: any): Review {
  return {
    id: r.id,
    productId: r.product_id,
    userId: r.user_id,
    userName: r.user_name || 'Anonymous',
    rating: r.rating,
    comment: r.comment || '',
    approved: !!r.approved,
    createdAt: r.created_at ? new Date(r.created_at).getTime() : Date.now(),
  };
}

export function useReviews(productId?: string) {
  const [reviews, setReviews] = useState<Review[]>(() => ls.get<Review[]>(LS_KEY, []));

  useEffect(() => {
    if (!isSupabaseConfigured() || !supabase) return;
    const q = supabase.from('reviews').select('*').eq('approved', true);
    (productId ? q.eq('product_id', productId) : q)
      .order('created_at', { ascending: false })
      .then(({ data, error }) => {
        if (!error && data) {
          const next = data.map(rowToReview);
          setReviews(next);
          ls.set(LS_KEY, next);
        }
      });
  }, [productId]);

  async function saveReview(r: Omit<Review, 'id' | 'createdAt' | 'approved'>) {
    const review: Review = {
      ...r,
      id: 'r-' + Math.random().toString(36).slice(2, 10),
      approved: !isSupabaseConfigured(),
      createdAt: Date.now(),
    };
    if (isSupabaseConfigured() && supabase) {
      await supabase.from('reviews').insert({
        product_id: review.productId,
        user_id: review.userId || null,
        user_name: review.userName,
        rating: review.rating,
        comment: review.comment,
        approved: false,
      });
    } else {
      const next = [review, ...reviews];
      setReviews(next);
      ls.set(LS_KEY, next);
    }
    return review;
  }

  const filtered = productId ? reviews.filter((r) => r.productId === productId) : reviews;
  const avgRating =
    filtered.length > 0
      ? filtered.reduce((s, r) => s + r.rating, 0) / filtered.length
      : 0;

  return { reviews: filtered, avgRating, count: filtered.length, saveReview };
}
```

### `src/index.css`

```css
@import "tailwindcss";

@theme {
  /* === Brand Coral === */
  --color-coral: #F25E73;
  --color-coral-50: #FFF1F3;
  --color-coral-100: #FFE2E7;
  --color-coral-200: #FFCAD2;
  --color-coral-300: #FFA7B5;
  --color-coral-400: #FF8597;
  --color-coral-500: #F25E73;
  --color-coral-600: #E04960;
  --color-coral-700: #B73A4D;

  /* === Pink surface === */
  --color-blush: #FCE4E6;
  --color-blush-50: #FFF7F8;
  --color-blush-100: #FCEFF1;
  --color-blush-200: #FCE4E6;
  --color-blush-300: #F8D2D7;

  /* === Neutral canvas === */
  --color-cream: #FBF7F5;
  --color-paper: #FFFFFF;

  /* === Ink === */
  --color-ink: #1A1311;
  --color-ink-50: #F5F0EE;
  --color-ink-100: #B6ADA9;
  --color-ink-200: #8C827E;
  --color-ink-300: #5C5250;

  /* === Accent === */
  --color-gold: #D9A15B;

  /* Typography */
  --font-display: "Fraunces", "Inter", serif;
  --font-body: "Inter", system-ui, -apple-system, sans-serif;
  --font-brand: "Great Vibes", cursive;
}

:root {
  font-family: "Inter", system-ui, -apple-system, sans-serif;
  color: #1A1311;
  background: #FBF7F5;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
  font-feature-settings: "ss01", "cv11";
}

html, body {
  margin: 0;
  padding: 0;
  background: #FBF7F5;
  overflow-x: hidden;
}

html { scroll-behavior: smooth; }

.font-display { font-family: "Fraunces", "Inter", serif; letter-spacing: -0.025em; font-feature-settings: "ss01"; }
.font-body    { font-family: "Inter", system-ui, sans-serif; }
.font-brand   { font-family: "Great Vibes", cursive; letter-spacing: 0; }

.tabular { font-variant-numeric: tabular-nums; }

/* === Scrollbar === */
::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: rgba(242,94,115,0.25); border-radius: 999px; }
::-webkit-scrollbar-thumb:hover { background: rgba(242,94,115,0.45); }

.no-scrollbar::-webkit-scrollbar { display: none; }
.no-scrollbar { scrollbar-width: none; -ms-overflow-style: none; }

/* === Focus ring (modern) === */
*:focus { outline: none; }
*:focus-visible {
  outline: 2px solid #F25E73;
  outline-offset: 3px;
  border-radius: 12px;
}

button { -webkit-tap-highlight-color: transparent; }

/* ===== Animations ===== */
@keyframes riseIn {
  from { opacity: 0; transform: translateY(14px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes scaleIn { from { opacity: 0; transform: scale(.96); } to { opacity: 1; transform: scale(1); } }
@keyframes slideInRight { from { opacity: 0; transform: translateX(24px); } to { opacity: 1; transform: translateX(0); } }
@keyframes slideUp { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: translateY(0); } }
@keyframes pop { 0%{transform:scale(.92)} 60%{transform:scale(1.04)} 100%{transform:scale(1)} }
@keyframes blob {
  0%, 100% { transform: translate(0,0) scale(1); }
  33%      { transform: translate(20px,-15px) scale(1.05); }
  66%      { transform: translate(-15px,10px) scale(.95); }
}
@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  50%      { transform: scale(1.06); }
}
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}
@keyframes confetti {
  0% { opacity: 0; transform: translateY(-20px) rotate(0); }
  20% { opacity: 1; }
  100% { opacity: 0; transform: translateY(120vh) rotate(720deg); }
}
@keyframes pulseRing {
  0% { box-shadow: 0 0 0 0 rgba(242,94,115,.45); }
  70% { box-shadow: 0 0 0 12px rgba(242,94,115,0); }
  100% { box-shadow: 0 0 0 0 rgba(242,94,115,0); }
}

.anim-rise    { animation: riseIn .55s cubic-bezier(.2,.7,.2,1) both; }
.anim-fade    { animation: fadeIn .45s ease-out both; }
.anim-scale   { animation: scaleIn .4s cubic-bezier(.2,.7,.2,1) both; }
.anim-right   { animation: slideInRight .5s cubic-bezier(.2,.7,.2,1) both; }
.anim-up      { animation: slideUp .55s cubic-bezier(.2,.7,.2,1) both; }
.anim-pop     { animation: pop .35s ease-out both; }
.anim-blob    { animation: blob 14s ease-in-out infinite; }
.anim-heartbeat { animation: heartbeat 1.6s ease-in-out infinite; }
.anim-ring    { animation: pulseRing 2.4s ease-out infinite; }

.delay-1 { animation-delay: .07s; }
.delay-2 { animation-delay: .14s; }
.delay-3 { animation-delay: .21s; }
.delay-4 { animation-delay: .28s; }
.delay-5 { animation-delay: .35s; }
.delay-6 { animation-delay: .42s; }

/* ===== Buttons ===== */
.btn-primary {
  background: linear-gradient(180deg, #F37085 0%, #E8526A 100%);
  color: #fff;
  box-shadow: 0 6px 16px -8px rgba(242,94,115,.55), inset 0 1px 0 rgba(255,255,255,.25);
  transition: transform .15s ease, box-shadow .15s ease, filter .15s ease;
}
.btn-primary:hover { filter: brightness(1.04); box-shadow: 0 10px 22px -8px rgba(242,94,115,.7); }
.btn-primary:active { transform: translateY(1px); }

.btn-secondary {
  background: #fff;
  color: #1A1311;
  border: 1px solid #ECDDDE;
  transition: all .15s ease;
}
.btn-secondary:hover { background: #FBF7F5; border-color: #D8C9CB; }

.btn-ghost {
  background: transparent;
  color: #F25E73;
  transition: background .15s ease;
}
.btn-ghost:hover { background: rgba(242,94,115,.08); }

/* ===== Surfaces ===== */
.card {
  background: #fff;
  border-radius: 24px;
  border: 1px solid #F1E5E5;
  box-shadow: 0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.08);
}

.card-flat {
  background: #fff;
  border-radius: 22px;
  border: 1px solid #F1E5E5;
}

.card-elevated {
  background: #fff;
  border-radius: 28px;
  box-shadow: 0 2px 6px rgba(26,19,17,.03), 0 24px 48px -28px rgba(26,19,17,.16);
}

/* ===== Glass ===== */
.glass {
  background: rgba(255,255,255,0.72);
  backdrop-filter: saturate(180%) blur(18px);
  -webkit-backdrop-filter: saturate(180%) blur(18px);
}

.glass-strong {
  background: rgba(255,255,255,0.92);
  backdrop-filter: saturate(180%) blur(22px);
  -webkit-backdrop-filter: saturate(180%) blur(22px);
}

/* ===== Decorative confetti for splash ===== */
.confetti-dots {
  background-image:
    radial-gradient(circle at 12% 18%, #F8D2D7 1.2px, transparent 1.5px),
    radial-gradient(circle at 88% 12%, #F25E73 1.4px, transparent 2px),
    radial-gradient(circle at 90% 60%, #F8D2D7 1px, transparent 1.5px),
    radial-gradient(circle at 8% 75%, #F25E73 1px, transparent 1.5px),
    radial-gradient(circle at 50% 92%, #F8D2D7 1.2px, transparent 1.5px),
    radial-gradient(circle at 25% 50%, #FCCBD3 .8px, transparent 1.2px),
    radial-gradient(circle at 75% 40%, #F8D2D7 1px, transparent 1.5px);
  background-size: 100% 100%;
}

/* ===== Modern mesh gradient (warm) ===== */
.mesh-warm {
  background:
    radial-gradient(circle at 18% 8%, #FCE4E6 0%, transparent 40%),
    radial-gradient(circle at 90% 90%, #FFE2E7 0%, transparent 45%),
    radial-gradient(circle at 50% 50%, #FFF7F8 0%, transparent 60%),
    #FBF7F5;
}

/* ===== Smooth gradient text ===== */
.text-gradient-coral {
  background: linear-gradient(135deg, #F37085 0%, #E8526A 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

/* ===== Pill chip ===== */
.chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 34px;
  padding: 0 14px;
  border-radius: 999px;
  background: #fff;
  border: 1px solid #ECDDDE;
  color: #1A1311;
  font-size: 13px;
  font-weight: 600;
  transition: all .15s ease;
}
.chip:hover { background: #FBF7F5; }
.chip-active {
  background: #F25E73;
  color: #fff;
  border-color: #F25E73;
  box-shadow: 0 6px 16px -8px rgba(242,94,115,.5);
}

/* ===== Section heading (modern minimal) ===== */
.section-eyebrow {
  font-size: 11px;
  font-weight: 700;
  letter-spacing: .14em;
  text-transform: uppercase;
  color: #F25E73;
}

.section-title {
  font-family: "Fraunces", "Inter", serif;
  font-weight: 700;
  font-size: 24px;
  letter-spacing: -0.025em;
  color: #1A1311;
}

/* ===== Hairline ===== */
.hairline {
  background: linear-gradient(to right, transparent, #ECDDDE 20%, #ECDDDE 80%, transparent);
  height: 1px;
}
```

### `src/lib/data.ts`

```ts
import type { Product, Category, Banner, SiteSettings } from '../types';
import { DEFAULT_ZONES } from './zones';
import { hashPass } from './utils';

export const categories: Category[] = [
  { id: 'birthday',    name: 'জন্মদিন',    icon: '🎂', color: '#FFE2E7' },
  { id: 'anniversary', name: 'বার্ষিকী',    icon: '❤️', color: '#FFE2E7' },
  { id: 'cupcakes',    name: 'কাপকেক',      icon: '🧁', color: '#FFE2E7' },
  { id: 'gift',        name: 'কাস্টম',      icon: '🎁', color: '#FFE2E7' },
];

const weights = [
  { size: '০.৫ কেজি', price: 0 },
  { size: '১ কেজি',   price: 100 },
  { size: '১.৫ কেজি', price: 250 },
  { size: '২ কেজি',   price: 400 },
];

const FLAVORS = ['চকলেট', 'ভ্যানিলা', 'রেড ভেলভেট', 'বাটারস্কচ', 'স্ট্রবেরি'];

export const products: Product[] = [
  { id: 'p1', name: 'চকলেট ট্রাফল', tagline: 'রিচ চকলেট স্পঞ্জ ও গানাশ',
    description: 'রিচ চকলেট স্পঞ্জ, সিল্কি চকলেট গানাশ লেয়ার এবং চকলেট ট্রাফল টপিং দিয়ে তৈরি।',
    price: 799, image: '/cakes/chocolate-truffle.png',
    rating: 4.8, reviews: 256, occasion: 'birthday',
    flavors: FLAVORS, weights,
    toppings: ['চকলেট ট্রাফল', 'স্ট্রবেরি', 'গোল্ড ডাস্ট'], bestseller: true, approved: true },
  { id: 'p2', name: 'রেড ভেলভেট', tagline: 'ক্লাসিক রেড ভেলভেট ও ক্রিম',
    description: 'নরম রেড ভেলভেট স্পঞ্জ, সিল্কি ক্রিম চিজ ফ্রস্টিং এবং ফ্রেশ স্ট্রবেরি দিয়ে তৈরি।',
    price: 849, image: '/cakes/red-velvet.png',
    rating: 4.9, reviews: 312, occasion: 'anniversary',
    flavors: FLAVORS, weights,
    toppings: ['ক্রিম চিজ রোজ', 'ফ্রেশ স্ট্রবেরি', 'হোয়াইট চকলেট'], bestseller: true, approved: true },
  { id: 'p3', name: 'বাটারস্কচ', tagline: 'ক্যারামেল প্রালিন স্বাদ',
    description: 'সিল্কি ভ্যানিলা স্পঞ্জ, প্রালিন ক্রাঞ্চ, স্মুথ বাটারস্কচ বাটারক্রিম এবং ক্যারামেল ড্রিজল।',
    price: 749, image: '/cakes/butterscotch.png',
    rating: 4.7, reviews: 184, occasion: 'birthday',
    flavors: FLAVORS, weights,
    toppings: ['ক্যারামেল ড্রিপ', 'ক্যান্ডিড নাটস', 'প্রালিন ক্রাঞ্চ'], bestseller: true, approved: true },
  { id: 'p4', name: 'পিঙ্ক স্ট্রবেরি', tagline: 'ড্রিমি স্ট্রবেরি ডিলাইট',
    description: 'লাইট ভ্যানিলা শিফন, ফ্রেশ স্ট্রবেরি, পিঙ্ক স্ট্রবেরি গ্লেজ এবং ডেলিকেট রোজেটস।',
    price: 899, image: '/cakes/strawberry-pink.png',
    rating: 4.9, reviews: 220, occasion: 'anniversary',
    flavors: FLAVORS, weights,
    toppings: ['পিঙ্ক রোজেটস', 'ফ্রেশ স্ট্রবেরি', 'গোল্ড স্প্রিংকলস'], newArrival: true, approved: true },
  { id: 'p5', name: 'ভ্যানিলা ড্রিম', tagline: 'ক্লাসিক ভ্যানিলা বিন কেক',
    description: 'ফ্লাফি ভ্যানিলা স্পঞ্জ ও ভ্যানিলা বিন বাটারক্রিম — একদম এলিগ্যান্ট স্বাদ।',
    price: 699, image: '/cakes/butterscotch.png',
    rating: 4.6, reviews: 145, occasion: 'birthday',
    flavors: FLAVORS, weights, approved: true },
  { id: 'p6', name: 'রোজ গার্ডেন', tagline: 'ফ্লোরাল রোজ ইনফিউজড কেক',
    description: 'রোজ ইনফিউজড স্পঞ্জ, রাস্পবেরি কুলি এবং হ্যান্ড-পাইপড রোজ বাটারক্রিম।',
    price: 949, image: '/cakes/strawberry-pink.png',
    rating: 5.0, reviews: 88, occasion: 'anniversary',
    flavors: FLAVORS, weights, newArrival: true, approved: true },
];

export const banners: Banner[] = [
  { id: 'b1', title: 'Bake Atr Style কালেকশন', subtitle: 'প্রতিটি উপলক্ষের জন্য প্রিমিয়াম কেক।',
    image: '/banners/banner1.jpg', tag: 'শপ করুন', color: '#FCEFF1' },
  { id: 'b2', title: 'জন্মদিন স্পেশাল', subtitle: 'এই সপ্তাহে ২০% পর্যন্ত ছাড়',
    image: '/banners/banner2.jpg', tag: 'অর্ডার করুন', color: '#FFE2E7' },
  { id: 'b3', title: 'নিজের কেক ডিজাইন করুন', subtitle: '৫ ধাপে আপনার স্বপ্নের কেক',
    image: '/banners/banner3.jpg', tag: 'কাস্টমাইজ', color: '#FCE4E6' },
];

export const ADDONS = [
  { id: 'candles', name: 'জন্মদিনের মোমবাতি',  price: 30 },
  { id: 'message', name: 'কেকের উপর মেসেজ',    price: 50 },
  { id: 'card',    name: 'গ্রিটিং কার্ড',       price: 40 },
  { id: 'knife',   name: 'কেক নাইফ সেট',        price: 80 },
];

export const DEFAULT_SETTINGS: SiteSettings = {
  adminPin: hashPass('1234'),
  adminEmail: 'admin@bakeartstyle.com',
  promoEnabled: true,
  promoCode: 'WELCOME10',
  promoPercent: 10,
  promoTitle: 'নতুন গ্রাহক? ১০% ছাড় নিন!',
  deliveryFee: 80,
  freeDeliveryThreshold: 1500,
  deliveryEstimate: 'ঢাকার মধ্যে ৬০–৯০ মিনিট',
  whatsappNumber: '+8801712345678',
  geminiApiKey: '',
  coupons: [
    { id: 'c1', code: 'CAKE20',  discount: 20, maxUses: 100, usedCount: 0, active: true },
    { id: 'c2', code: 'SWEET50', discount: 50, maxUses: 10,  usedCount: 0, active: true },
  ],
  allowedZones: DEFAULT_ZONES,
  deliveryZonesEnabled: false,
  outOfZoneMessage:
    'আপনার এলাকায় এখনো ডেলিভারি নেই — WhatsApp-এ অর্ডার করুন, আমরা সাহায্য করব!',
};
```

### `src/lib/store.ts`

```ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type {
  CartItem, Order, User, SiteSettings, AppNotification,
} from '../types';
import { DEFAULT_SETTINGS } from './data';

// ===== App view routing =====
export type Tab = 'home' | 'categories' | 'orders' | 'profile';
export type AdminTab =
  | 'dashboard' | 'orders' | 'products' | 'gallery'
  | 'reviews' | 'customers' | 'zones' | 'settings';

export type View =
  | { name: 'splash' }
  | { name: 'tabs'; tab: Tab }
  | { name: 'product'; productId: string }
  | { name: 'customize'; productId?: string }
  | { name: 'cart' }
  | { name: 'checkout' }
  | { name: 'success'; orderId: string }
  | { name: 'auth' }
  | { name: 'wishlist' }
  | { name: 'tracking'; orderId?: string }
  | { name: 'admin'; tab?: AdminTab };

type UIState = {
  view: View;
  tab: Tab;
  history: View[];
  darkMode: boolean;
  promoDiscount: number;    // %
  promoCode: string | null;
  newOrderCount: number;
  notifications: AppNotification[];
  setView: (v: View) => void;
  setTab: (t: Tab) => void;
  back: () => void;
  go: (v: View) => void;
  toggleDark: () => void;
  applyPromo: (pct: number, code: string) => void;
  clearPromo: () => void;
  bumpNewOrders: () => void;
  clearNewOrders: () => void;
  pushNotification: (n: Omit<AppNotification, 'id' | 'createdAt' | 'read'>) => void;
  markAllRead: () => void;
};

export const useUI = create<UIState>()(
  persist(
    (set, get) => ({
      view: { name: 'splash' },
      tab: 'home',
      history: [],
      darkMode: false,
      promoDiscount: 0,
      promoCode: null,
      newOrderCount: 0,
      notifications: [],
      setView: (v) =>
        set({
          view: v,
          tab: v.name === 'tabs' ? v.tab : get().tab,
          history: v.name === 'splash' ? [] : get().history,
        }),
      setTab: (tab) => set({ tab, view: { name: 'tabs', tab }, history: [] }),
      go: (v) => {
        const cur = get().view;
        set({
          view: v,
          tab: v.name === 'tabs' ? v.tab : get().tab,
          history: [...get().history, cur].slice(-12),
        });
        requestAnimationFrame(() => window.scrollTo({ top: 0, behavior: 'auto' }));
      },
      back: () => {
        const h = [...get().history];
        const prev = h.pop();
        set({
          view: prev ?? { name: 'tabs', tab: get().tab },
          tab: prev?.name === 'tabs' ? prev.tab : get().tab,
          history: h,
        });
        requestAnimationFrame(() => window.scrollTo({ top: 0 }));
      },
      toggleDark: () => set({ darkMode: !get().darkMode }),
      applyPromo: (pct, code) => set({ promoDiscount: pct, promoCode: code }),
      clearPromo: () => set({ promoDiscount: 0, promoCode: null }),
      bumpNewOrders: () => set({ newOrderCount: get().newOrderCount + 1 }),
      clearNewOrders: () => set({ newOrderCount: 0 }),
      pushNotification: (n) =>
        set({
          notifications: [
            { id: Math.random().toString(36).slice(2), createdAt: Date.now(), read: false, ...n },
            ...get().notifications,
          ].slice(0, 30),
        }),
      markAllRead: () =>
        set({ notifications: get().notifications.map((n) => ({ ...n, read: true })) }),
    }),
    {
      name: 'bakeart-ui',
      // Only persist a few keys — view should reset on reload
      partialize: (s) => ({
        tab: s.tab,
        darkMode: s.darkMode,
        notifications: s.notifications,
      }),
    }
  )
);

// ===== Cart =====
type CartState = {
  items: CartItem[];
  add: (item: CartItem) => void;
  remove: (idx: number) => void;
  setQty: (idx: number, qty: number) => void;
  clear: () => void;
};

export const useCart = create<CartState>()(
  persist(
    (set) => ({
      items: [],
      add: (item) =>
        set((s) => {
          const dup = s.items.findIndex(
            (i) =>
              i.productId === item.productId &&
              i.size === item.size &&
              i.flavor === item.flavor &&
              (i.topping ?? '') === (item.topping ?? '') &&
              (i.message ?? '') === (item.message ?? '')
          );
          if (dup >= 0) {
            const next = [...s.items];
            next[dup] = { ...next[dup], quantity: next[dup].quantity + item.quantity };
            return { items: next };
          }
          return { items: [...s.items, item] };
        }),
      remove: (idx) => set((s) => ({ items: s.items.filter((_, i) => i !== idx) })),
      setQty: (idx, qty) =>
        set((s) => ({
          items: s.items
            .map((it, i) => (i === idx ? { ...it, quantity: Math.max(0, qty) } : it))
            .filter((it) => it.quantity > 0),
        })),
      clear: () => set({ items: [] }),
    }),
    { name: 'bakeart-cart' }
  )
);

// ===== Orders (local cache; hooks/useOrders.ts adds Supabase) =====
type OrderState = {
  orders: Order[];
  setOrders: (orders: Order[]) => void;
  addLocalOrder: (order: Order) => void;
  updateStatus: (id: string, status: Order['status']) => void;
};

export const useOrders = create<OrderState>()(
  persist(
    (set) => ({
      orders: [],
      setOrders: (orders) => set({ orders }),
      addLocalOrder: (order) => set((s) => ({ orders: [order, ...s.orders] })),
      updateStatus: (id, status) =>
        set((s) => ({
          orders: s.orders.map((o) => (o.id === id ? { ...o, status } : o)),
        })),
    }),
    { name: 'bakeart-orders' }
  )
);

// ===== Wishlist =====
type UserState = {
  wishlist: string[];
  toggleWish: (id: string) => void;
};

export const useUser = create<UserState>()(
  persist(
    (set) => ({
      wishlist: [],
      toggleWish: (id) =>
        set((s) => ({
          wishlist: s.wishlist.includes(id)
            ? s.wishlist.filter((x) => x !== id)
            : [...s.wishlist, id],
        })),
    }),
    { name: 'bakeart-user' }
  )
);

// ===== Auth =====
type AuthState = {
  user: User | null;
  login: (u: User) => void;
  logout: () => void;
};

export const useAuth = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      login: (u) => set({ user: u }),
      logout: () => set({ user: null }),
    }),
    { name: 'bakeart-auth' }
  )
);

// ===== Settings =====
type SettingsState = {
  settings: SiteSettings;
  setSettings: (s: SiteSettings) => void;
  update: (patch: Partial<SiteSettings>) => void;
};

export const useSettings = create<SettingsState>()(
  persist(
    (set, get) => ({
      settings: DEFAULT_SETTINGS,
      setSettings: (s) => set({ settings: s }),
      update: (patch) => set({ settings: { ...get().settings, ...patch } }),
    }),
    { name: 'bakeart-settings' }
  )
);

// ===== Location =====
type LocationState = {
  zone: string | null;
  lat: number | null;
  lng: number | null;
  verified: boolean;
  setLocation: (data: { zone: string | null; lat: number; lng: number; verified: boolean }) => void;
  clearLocation: () => void;
};

export const useLocation = create<LocationState>()(
  persist(
    (set) => ({
      zone: null,
      lat: null,
      lng: null,
      verified: false,
      setLocation: ({ zone, lat, lng, verified }) =>
        set({ zone, lat, lng, verified }),
      clearLocation: () => set({ zone: null, lat: null, lng: null, verified: false }),
    }),
    { name: 'bakeart-location' }
  )
);

// ===== Helpers =====
export const formatINR = (n: number) => `৳${n.toLocaleString('en-BD')}`;

export const cartSubtotal = (items: CartItem[]) =>
  items.reduce((s, i) => s + i.price * i.quantity, 0);

export const freeDeliveryThreshold = 1500;     // legacy default
export const standardDeliveryFee = 80;         // legacy default
export const qualifiesForFreeDelivery = (sub: number, threshold = freeDeliveryThreshold) =>
  sub >= threshold;
```

### `src/lib/supabase.ts`

```ts
import { createClient } from '@supabase/supabase-js';

const url = (import.meta as any).env?.VITE_SUPABASE_URL as string | undefined;
const key = (import.meta as any).env?.VITE_SUPABASE_ANON_KEY as string | undefined;

if (!url || !key) {
  // eslint-disable-next-line no-console
  console.warn('[Bake Art Style] Supabase env vars not set — running in demo (localStorage) mode.');
}

export const supabase = (url && key)
  ? createClient(url, key, {
      auth: { autoRefreshToken: true, persistSession: true, detectSessionInUrl: true },
    })
  : null;

export const isSupabaseConfigured = (): boolean => !!(url && key);
```

### `src/lib/utils.ts`

```ts
export { isSupabaseConfigured } from './supabase';

// ===== localStorage helper =====
export const ls = {
  get<T>(key: string, fallback: T): T {
    try {
      const v = localStorage.getItem(key);
      return v ? (JSON.parse(v) as T) : fallback;
    } catch { return fallback; }
  },
  set<T>(key: string, value: T) {
    try { localStorage.setItem(key, JSON.stringify(value)); } catch {}
  },
  remove(key: string) {
    try { localStorage.removeItem(key); } catch {}
  },
};

// ===== Simple djb2 hash (for admin PIN, NOT for security) =====
export function hashPass(s: string): string {
  let h = 5381;
  for (let i = 0; i < s.length; i++) h = ((h << 5) + h) ^ s.charCodeAt(i);
  return (h >>> 0).toString(36);
}

// ===== Phone validator (international generic) =====
export function isValidPhone(p: string): boolean {
  const trimmed = p.replace(/[\s-]/g, '');
  // E.164: +<country><number> 8-15 digits
  if (/^\+\d{8,15}$/.test(trimmed)) return true;
  // Fallback: 10-digit India number
  if (/^[6-9]\d{9}$/.test(trimmed)) return true;
  return false;
}

// ===== WhatsApp link =====
export function waLink(number: string, message?: string): string {
  const num = (number || '').replace(/[^\d]/g, '');
  const msg = message ? `?text=${encodeURIComponent(message)}` : '';
  return `https://wa.me/${num}${msg}`;
}

// ===== Order ID =====
export function genOrderId(): string {
  return 'BAS' + Math.floor(100000 + Math.random() * 900000);
}

// ===== Clamp =====
export const clamp = (n: number, min: number, max: number) =>
  Math.max(min, Math.min(max, n));

// ===== CSV export =====
export function exportOrdersCSV(orders: any[]): void {
  if (!orders.length) return;
  const headers = ['Order ID', 'Date', 'Customer', 'Phone', 'Items', 'Total', 'Status', 'Payment'];
  const rows = orders.map((o) => [
    o.id,
    new Date(o.createdAt || o.created_at).toLocaleString('en-IN'),
    o.customer?.name || '',
    o.customer?.phone || '',
    (o.items || []).map((i: any) => `${i.name} x${i.quantity}`).join(' | '),
    o.total,
    o.status,
    o.payment,
  ]);
  const csv = [headers, ...rows]
    .map((r) => r.map((cell) => `"${String(cell ?? '').replace(/"/g, '""')}"`).join(','))
    .join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `bakeart-orders-${new Date().toISOString().slice(0, 10)}.csv`;
  a.click();
  URL.revokeObjectURL(url);
}

// ===== Web Audio beep =====
export function playBeep() {
  try {
    const AudioCtx = (window as any).AudioContext || (window as any).webkitAudioContext;
    if (!AudioCtx) return;
    const ctx = new AudioCtx();
    const o = ctx.createOscillator();
    const g = ctx.createGain();
    o.connect(g); g.connect(ctx.destination);
    o.type = 'sine'; o.frequency.value = 880;
    g.gain.setValueAtTime(0.001, ctx.currentTime);
    g.gain.exponentialRampToValueAtTime(0.18, ctx.currentTime + 0.04);
    g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.35);
    o.start(); o.stop(ctx.currentTime + 0.4);
  } catch {}
}

// ===== File → base64 =====
export function fileToBase64(file: File): Promise<string> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve(reader.result as string);
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}
```

### `src/lib/zones.ts`

```ts
// Bangladesh delivery zones — seller can edit these from admin.
export const DEFAULT_ZONES: string[] = [
  'Dhaka',
  'Gulshan',
  'Banani',
  'Dhanmondi',
  'Mirpur',
  'Uttara',
  'Bashundhara',
  'Mohammadpur',
  'Chattogram',
  'Sylhet',
  'Cumilla',
  'Narayanganj',
  'Gazipur',
];

/**
 * Lightweight match — case-insensitive, removes punctuation,
 * checks whether any allowed zone substring matches the geocoded address.
 */
export function matchZone(addr: string, allowed: string[]): string | null {
  const norm = (s: string) => s.toLowerCase().replace(/[^a-z0-9 ]/g, '').trim();
  const a = norm(addr);
  for (const z of allowed) {
    if (a.includes(norm(z))) return z;
  }
  return null;
}
```

### `src/main.tsx`

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>
);

// Service worker
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/sw.js').catch(() => {});
  });
}
```

### `src/screens/AdminScreen.tsx`

```tsx
import { useMemo, useState } from 'react';
import {
  ArrowLeft, LayoutDashboard, ClipboardList, Boxes, Image as ImageIcon, Star,
  Users, MapPin, Settings as SettingsIcon, Download, Plus, Trash2, X, Check, AlertCircle,
} from 'lucide-react';
import toast from 'react-hot-toast';
import { useUI, useSettings, formatINR } from '../lib/store';
import { useOrders } from '../hooks/useOrders';
import { useProducts } from '../hooks/useProducts';
import { useReviews } from '../hooks/useReviews';
import { useGallery } from '../hooks/useGallery';
import { useCustomers } from '../hooks/useCustomers';
import { exportOrdersCSV, hashPass, waLink } from '../lib/utils';
import type { Order, Product, OrderStatus } from '../types';
import type { AdminTab as TabType } from '../lib/store';

const TABS: { id: TabType; label: string; Icon: any }[] = [
  { id: 'dashboard', label: 'ড্যাশবোর্ড',  Icon: LayoutDashboard },
  { id: 'orders',    label: 'অর্ডার',      Icon: ClipboardList },
  { id: 'products',  label: 'প্রোডাক্ট',   Icon: Boxes },
  { id: 'gallery',   label: 'গ্যালারি',    Icon: ImageIcon },
  { id: 'reviews',   label: 'রিভিউ',       Icon: Star },
  { id: 'customers', label: 'কাস্টমার',    Icon: Users },
  { id: 'zones',     label: 'জোন',         Icon: MapPin },
  { id: 'settings',  label: 'সেটিংস',      Icon: SettingsIcon },
];

export default function AdminScreen() {
  const { view, back, setView } = useUI();
  const { settings } = useSettings();
  const [authed, setAuthed] = useState(false);
  const [pin, setPin] = useState('');
  const [shake, setShake] = useState(false);

  const initialTab: TabType = view.name === 'admin' && view.tab ? view.tab : 'dashboard';
  const [tab, setTab] = useState<TabType>(initialTab);

  function tryLogin() {
    if (hashPass(pin) === settings.adminPin) {
      setAuthed(true);
      toast.success('Welcome, admin');
    } else {
      setShake(true);
      setTimeout(() => setShake(false), 400);
      toast.error('Wrong PIN');
    }
  }

  if (!authed) {
    return (
      <div className="flex h-full flex-col items-center justify-center bg-cream px-7">
        <button onClick={back} className="absolute top-5 left-5 flex h-10 w-10 items-center justify-center rounded-full bg-white text-ink active:scale-90"
          style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 6px 16px -10px rgba(26,19,17,.2)' }}>
          <ArrowLeft className="h-[20px] w-[20px]" />
        </button>
        <div className={`w-full max-w-sm ${shake ? 'animate-pulse' : ''}`}>
          <div className="text-center">
            <div className="mx-auto flex h-16 w-16 items-center justify-center rounded-3xl bg-coral text-white">
              <SettingsIcon className="h-7 w-7" />
            </div>
              <h1 className="mt-4 font-display text-[24px] font-bold tracking-tight text-ink">অ্যাডমিন অ্যাক্সেস</h1>
            <p className="mt-1 text-[13px] text-ink-200">চালিয়ে যেতে ৪ সংখ্যার PIN দিন</p>
          </div>
          <input
            value={pin}
            onChange={(e) => setPin(e.target.value.replace(/\D/g, '').slice(0, 4))}
            placeholder="••••"
            inputMode="numeric"
            className="mt-5 h-14 w-full rounded-2xl border border-ink-50 bg-white px-4 text-center text-[28px] font-bold tracking-[0.6em] tabular outline-none focus:border-coral focus:ring-4 focus:ring-coral/10"
          />
          <button onClick={tryLogin} className="btn-primary mt-3 flex h-12 w-full items-center justify-center rounded-2xl text-[14px] font-bold">
            আনলক
          </button>
          <div className="mt-3 text-center text-[11px] text-ink-200">ডিফল্ট PIN <strong>1234</strong></div>
        </div>
      </div>
    );
  }

  return (
    <div className="flex h-full flex-col bg-cream">
      <header className="flex flex-shrink-0 items-center justify-between px-5 pt-3 pb-3">
        <button onClick={() => setView({ name: 'tabs', tab: 'home' })} className="flex h-10 w-10 items-center justify-center rounded-full bg-white text-ink active:scale-90"
          style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 6px 16px -10px rgba(26,19,17,.2)' }}>
          <ArrowLeft className="h-[20px] w-[20px]" />
        </button>
        <h1 className="font-display text-[16px] font-bold tracking-tight text-ink">Admin · {TABS.find(t=>t.id===tab)?.label}</h1>
        <div className="w-10" />
      </header>

      {/* Tab strip */}
      <div className="no-scrollbar flex flex-shrink-0 gap-2 overflow-x-auto px-5 pb-3">
        {TABS.map((t) => (
          <button
            key={t.id}
            onClick={() => setTab(t.id)}
            className={`chip flex-shrink-0 ${tab === t.id ? 'chip-active' : ''}`}
          >
            <t.Icon className="h-3.5 w-3.5" />
            {t.label}
          </button>
        ))}
      </div>

      <div className="no-scrollbar flex-1 overflow-y-auto px-5 pb-10">
        {tab === 'dashboard' && <DashboardTab />}
        {tab === 'orders'    && <OrdersTab />}
        {tab === 'products'  && <ProductsTab />}
        {tab === 'gallery'   && <GalleryTab />}
        {tab === 'reviews'   && <ReviewsTab />}
        {tab === 'customers' && <CustomersTab />}
        {tab === 'zones'     && <ZonesTab />}
        {tab === 'settings'  && <SettingsTab />}
      </div>
    </div>
  );
}

/* ───── Dashboard ───── */
function DashboardTab() {
  const { orders } = useOrders();
  const { products } = useProducts();
  const now = Date.now();
  const day = 86400000;
  const todayOrders = orders.filter((o) => now - o.createdAt < day);
  const weekOrders = orders.filter((o) => now - o.createdAt < 7 * day);
  const monthOrders = orders.filter((o) => now - o.createdAt < 30 * day);

  const sum = (list: Order[]) => list.reduce((s, o) => s + o.total, 0);

  const topProducts = useMemo(() => {
    const counts: Record<string, number> = {};
    orders.forEach((o) => o.items.forEach((i) => (counts[i.productId] = (counts[i.productId] || 0) + i.quantity)));
    return Object.entries(counts)
      .map(([id, qty]) => ({ product: products.find((p) => p.id === id), qty }))
      .filter((x) => x.product)
      .sort((a, b) => b.qty - a.qty)
      .slice(0, 5);
  }, [orders, products]);

  return (
    <div className="space-y-3">
      <div className="grid grid-cols-2 gap-2.5">
        <KPI label="Today's orders" value={String(todayOrders.length)} />
        <KPI label="Today's revenue" value={formatINR(sum(todayOrders))} />
        <KPI label="This week" value={formatINR(sum(weekOrders))} />
        <KPI label="This month" value={formatINR(sum(monthOrders))} />
      </div>

      <Card title="Top products">
        {topProducts.length === 0 ? (
          <Empty msg="No sales yet" />
        ) : (
          <div className="space-y-2">
            {topProducts.map(({ product, qty }) => (
              <div key={product!.id} className="flex items-center gap-2.5">
                <img src={product!.image} alt="" className="h-10 w-10 rounded-xl object-cover" />
                <div className="flex-1">
                  <div className="text-[12.5px] font-bold text-ink">{product!.name}</div>
                  <div className="text-[10.5px] text-ink-200">{qty} sold</div>
                </div>
                <div className="font-display text-[13px] font-bold text-coral tabular">{formatINR(product!.price * qty)}</div>
              </div>
            ))}
          </div>
        )}
      </Card>

      <Card title="Recent orders">
        {orders.slice(0, 5).map((o) => (
          <div key={o.id} className="flex items-center justify-between border-b border-ink-50 py-2 last:border-0">
            <div>
              <div className="text-[12.5px] font-bold text-ink">{o.id}</div>
              <div className="text-[10.5px] text-ink-200">{o.customer.name} · {o.items.length} items</div>
            </div>
            <div className="text-right">
              <div className="font-display text-[13px] font-bold tabular text-ink">{formatINR(o.total)}</div>
              <div className="text-[10px] font-semibold capitalize text-coral">{o.status}</div>
            </div>
          </div>
        ))}
      </Card>
    </div>
  );
}

/* ───── Orders ───── */
function OrdersTab() {
  const { orders, setOrderStatus } = useOrders();
  const [filter, setFilter] = useState<'all' | OrderStatus>('all');
  const filtered = filter === 'all' ? orders : orders.filter((o) => o.status === filter);
  const { settings } = useSettings();

  return (
    <div className="space-y-3">
      <div className="flex items-center justify-between">
        <div className="no-scrollbar flex flex-1 gap-1.5 overflow-x-auto">
          {(['all', 'placed', 'confirmed', 'baking', 'out', 'delivered'] as const).map((f) => (
            <button key={f} onClick={() => setFilter(f)}
              className={`chip flex-shrink-0 capitalize ${filter === f ? 'chip-active' : ''}`}>
              {f === 'all' ? 'All' : f}
            </button>
          ))}
        </div>
        <button onClick={() => exportOrdersCSV(orders)} className="btn-secondary ml-2 flex h-9 items-center gap-1 rounded-full px-3 text-[11px] font-bold">
          <Download className="h-3.5 w-3.5" /> CSV
        </button>
      </div>
      {filtered.length === 0 ? <Empty msg="No orders match" /> : filtered.map((o) => (
        <Card key={o.id} title={`#${o.id}`}>
          <div className="flex items-start justify-between gap-2">
            <div>
              <div className="text-[12.5px] font-bold text-ink">{o.customer.name}</div>
              <div className="text-[10.5px] text-ink-200">{o.customer.phone} · {o.items.length} items · {formatINR(o.total)}</div>
            </div>
            <a href={waLink(o.customer.phone, `Hi ${o.customer.name}, regarding your order ${o.id}`)} target="_blank" rel="noreferrer"
               className="flex h-8 items-center gap-1 rounded-full bg-emerald-50 px-2.5 text-[10.5px] font-bold text-emerald-700">
              <Check className="h-3 w-3" /> WhatsApp
            </a>
          </div>
          <select
            value={o.status}
            onChange={(e) => { setOrderStatus(o.id, e.target.value as OrderStatus); toast.success(`Status → ${e.target.value}`); }}
            className="mt-2 h-9 w-full rounded-xl border border-ink-50 bg-white px-3 text-[12px] font-semibold"
          >
            {['placed', 'confirmed', 'baking', 'ready', 'out', 'delivered', 'cancelled'].map((s) => (
              <option key={s} value={s}>{s}</option>
            ))}
          </select>
          <div className="mt-2 text-[10.5px] text-ink-200">
            {o.customer.address}, {o.customer.city} · {o.payment}
          </div>
        </Card>
      ))}
      {!settings.whatsappNumber && (
        <div className="flex items-center gap-2 rounded-2xl bg-amber-50 px-3 py-2 text-[11px] text-amber-700">
          <AlertCircle className="h-3.5 w-3.5" /> Set a WhatsApp number in Settings to contact customers
        </div>
      )}
    </div>
  );
}

/* ───── Products ───── */
function ProductsTab() {
  const { products, saveProduct, deleteProduct } = useProducts();
  const [editing, setEditing] = useState<Product | null>(null);
  const [creating, setCreating] = useState(false);

  return (
    <div className="space-y-3">
      <button onClick={() => { setCreating(true); setEditing({ id: 'p' + Date.now(), name: '', tagline: '', description: '', price: 0, image: '', rating: 0, reviews: 0, occasion: 'birthday', flavors: ['Vanilla'], weights: [{ size: '1 kg', price: 0 }], approved: true }); }}
        className="btn-primary flex h-11 w-full items-center justify-center gap-2 rounded-2xl text-[13px] font-bold">
        <Plus className="h-4 w-4" /> Add product
      </button>
      <div className="grid grid-cols-2 gap-2.5">
        {products.map((p) => (
          <div key={p.id} className="overflow-hidden rounded-2xl bg-white" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 6px 18px -14px rgba(26,19,17,.16)' }}>
            <img src={p.image} alt="" className="aspect-square w-full object-cover" />
            <div className="p-2.5">
              <div className="line-clamp-1 text-[12.5px] font-bold text-ink">{p.name}</div>
              <div className="text-[11px] font-bold text-coral tabular">{formatINR(p.price)}</div>
              <div className="mt-1.5 flex gap-1.5">
                <button onClick={() => { setEditing(p); setCreating(false); }} className="flex-1 rounded-lg bg-cream py-1.5 text-[10px] font-bold text-ink">Edit</button>
                <button onClick={() => { if (confirm('Delete?')) { deleteProduct(p.id); toast.success('Deleted'); } }} className="rounded-lg bg-red-50 px-2 py-1.5 text-red-600">
                  <Trash2 className="h-3 w-3" />
                </button>
              </div>
            </div>
          </div>
        ))}
      </div>
      {editing && (
        <ProductEditor
          product={editing}
          onClose={() => { setEditing(null); setCreating(false); }}
          onSave={(p) => { saveProduct(p); toast.success(creating ? 'Created' : 'Updated'); setEditing(null); setCreating(false); }}
        />
      )}
    </div>
  );
}

function ProductEditor({ product, onClose, onSave }: { product: Product; onClose: () => void; onSave: (p: Product) => void }) {
  const [p, setP] = useState(product);
  return (
    <div className="fixed inset-0 z-50 flex items-end justify-center bg-ink/40">
      <div className="max-h-[90%] w-full max-w-md overflow-y-auto rounded-t-[28px] bg-white p-5">
        <div className="flex items-center justify-between">
          <h2 className="font-display text-[18px] font-bold">Edit product</h2>
          <button onClick={onClose} className="flex h-9 w-9 items-center justify-center rounded-full bg-cream text-ink-200">
            <X className="h-[18px] w-[18px]" />
          </button>
        </div>
        <div className="mt-3 space-y-2.5">
          <Field label="Name" value={p.name} onChange={(v) => setP({ ...p, name: v })} />
          <Field label="Tagline" value={p.tagline} onChange={(v) => setP({ ...p, tagline: v })} />
          <Field label="Image URL" value={p.image} onChange={(v) => setP({ ...p, image: v })} />
          <div className="grid grid-cols-2 gap-2">
            <Field label="Price (₹)" value={String(p.price)} onChange={(v) => setP({ ...p, price: Number(v) || 0 })} type="number" />
            <Field label="Rating" value={String(p.rating)} onChange={(v) => setP({ ...p, rating: Number(v) || 0 })} type="number" />
          </div>
          <Field label="Description" value={p.description} onChange={(v) => setP({ ...p, description: v })} multi />
          <select value={p.occasion} onChange={(e) => setP({ ...p, occasion: e.target.value as any })}
            className="h-11 w-full rounded-xl border border-ink-50 bg-white px-3 text-[13px] font-semibold">
            {['birthday', 'anniversary', 'cupcakes', 'gift', 'premium', 'wedding'].map((o) => <option key={o}>{o}</option>)}
          </select>
          <div className="flex items-center gap-3">
            <label className="flex items-center gap-2 text-[12.5px] font-semibold">
              <input type="checkbox" checked={!!p.bestseller} onChange={(e) => setP({ ...p, bestseller: e.target.checked })} /> Bestseller
            </label>
            <label className="flex items-center gap-2 text-[12.5px] font-semibold">
              <input type="checkbox" checked={!!p.newArrival} onChange={(e) => setP({ ...p, newArrival: e.target.checked })} /> New
            </label>
            <label className="flex items-center gap-2 text-[12.5px] font-semibold">
              <input type="checkbox" checked={p.approved !== false} onChange={(e) => setP({ ...p, approved: e.target.checked })} /> Approved
            </label>
          </div>
        </div>
        <button onClick={() => onSave(p)} className="btn-primary mt-4 flex h-12 w-full items-center justify-center rounded-2xl text-[13.5px] font-bold">
          Save
        </button>
      </div>
    </div>
  );
}

/* ───── Gallery ───── */
function GalleryTab() {
  const { items, add, remove } = useGallery();
  const [image, setImage] = useState('');
  const [caption, setCaption] = useState('');

  return (
    <div className="space-y-3">
      <Card title="Upload">
        <Field label="Image URL" value={image} onChange={setImage} />
        <div className="mt-2">
          <Field label="Caption" value={caption} onChange={setCaption} />
        </div>
        <button onClick={() => { if (!image) return; add({ image, caption }); setImage(''); setCaption(''); toast.success('Added'); }}
          className="btn-primary mt-3 flex h-10 w-full items-center justify-center rounded-2xl text-[13px] font-bold">
          <Plus className="h-4 w-4" /> Add to gallery
        </button>
      </Card>
      {items.length === 0 ? <Empty msg="No gallery items yet" /> : (
        <div className="grid grid-cols-3 gap-2">
          {items.map((it) => (
            <div key={it.id} className="relative aspect-square overflow-hidden rounded-2xl">
              <img src={it.image} alt={it.caption} className="h-full w-full object-cover" />
              <button onClick={() => { remove(it.id); toast.success('Removed'); }} className="absolute top-1 right-1 flex h-7 w-7 items-center justify-center rounded-full bg-white/90 text-red-600">
                <Trash2 className="h-3.5 w-3.5" />
              </button>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

/* ───── Reviews ───── */
function ReviewsTab() {
  const { reviews } = useReviews();
  return (
    <div className="space-y-3">
      {reviews.length === 0 ? <Empty msg="No reviews yet" /> : reviews.map((r) => (
        <Card key={r.id} title={r.userName}>
          <div className="text-[12px] text-amber-500">{'★'.repeat(r.rating)}{'☆'.repeat(5 - r.rating)}</div>
          <p className="mt-1 text-[12.5px] text-ink-200">{r.comment}</p>
          <div className="mt-2 flex gap-1.5">
            <button className="flex-1 rounded-lg bg-emerald-50 py-1.5 text-[10.5px] font-bold text-emerald-700">Approve</button>
            <button className="rounded-lg bg-red-50 px-3 py-1.5 text-red-600"><Trash2 className="h-3 w-3" /></button>
          </div>
        </Card>
      ))}
    </div>
  );
}

/* ───── Customers ───── */
function CustomersTab() {
  const { customers, loading } = useCustomers();

  if (loading) return <Empty msg="গ্রাহক লোড হচ্ছে…" />;

  return (
    <div className="space-y-2">
      {customers.length === 0 ? <Empty msg="এখনো কোনো গ্রাহক নেই" /> : customers.map((c) => (
        <Card key={c.id} title={c.name}>
          <div className="flex items-start gap-2.5">
            {c.avatar ? (
              <img src={c.avatar} alt="" className="h-9 w-9 rounded-full object-cover flex-shrink-0" />
            ) : (
              <div className="flex h-9 w-9 flex-shrink-0 items-center justify-center rounded-full bg-coral-50 text-sm font-bold text-coral">
                {c.name.charAt(0)}
              </div>
            )}
            <div className="flex-1 min-w-0">
              <div className="flex items-center gap-2 flex-wrap">
                <span className="text-[11.5px] text-ink-200 truncate">{c.email}</span>
                {c.source === 'google' && (
                  <span className="rounded-full bg-blue-50 px-1.5 py-0.5 text-[9px] font-bold text-blue-600">Google</span>
                )}
                {c.source === 'otp' && (
                  <span className="rounded-full bg-emerald-50 px-1.5 py-0.5 text-[9px] font-bold text-emerald-600">OTP</span>
                )}
                {c.source === 'guest' && (
                  <span className="rounded-full bg-ink-50 px-1.5 py-0.5 text-[9px] font-bold text-ink-200">অতিথি</span>
                )}
              </div>
              {c.phone && <div className="text-[10.5px] text-ink-200 mt-0.5">{c.phone}</div>}
            </div>
          </div>
          <div className="mt-2 flex items-center justify-between text-[12px]">
            <span className="text-ink-200">{c.orderCount}টি অর্ডার</span>
            <span className="font-display text-[14px] font-bold text-coral tabular">{formatINR(c.totalSpent)}</span>
          </div>
          {c.lastOrderDate > 0 && (
            <div className="text-[10.5px] text-ink-200">শেষ অর্ডার: {new Date(c.lastOrderDate).toLocaleDateString('bn-BD')}</div>
          )}
        </Card>
      ))}
    </div>
  );
}

/* ───── Zones ───── */
function ZonesTab() {
  const { settings, update } = useSettings();
  const [newZone, setNewZone] = useState('');

  return (
    <div className="space-y-3">
      <Card title="Delivery zones">
        <label className="mb-2 flex items-center gap-2 text-[12.5px] font-semibold">
          <input type="checkbox" checked={settings.deliveryZonesEnabled} onChange={(e) => update({ deliveryZonesEnabled: e.target.checked })} />
          Enable zone gating
        </label>
        <div className="mb-2 flex flex-wrap gap-1.5">
          {settings.allowedZones.map((z) => (
            <span key={z} className="chip">
              {z}
              <button onClick={() => update({ allowedZones: settings.allowedZones.filter((x) => x !== z) })}>
                <X className="h-3 w-3" />
              </button>
            </span>
          ))}
        </div>
        <div className="flex gap-2">
          <input value={newZone} onChange={(e) => setNewZone(e.target.value)} placeholder="Add zone…"
            className="h-10 flex-1 rounded-xl border border-ink-50 bg-white px-3 text-[12.5px]" />
          <button onClick={() => { if (!newZone) return; update({ allowedZones: [...settings.allowedZones, newZone] }); setNewZone(''); }}
            className="btn-primary rounded-xl px-4 text-[12px] font-bold">Add</button>
        </div>
      </Card>
      <Card title="Out-of-zone message">
        <textarea value={settings.outOfZoneMessage} onChange={(e) => update({ outOfZoneMessage: e.target.value })} rows={3}
          className="w-full resize-none rounded-xl border border-ink-50 bg-white p-3 text-[12.5px]" />
      </Card>
    </div>
  );
}

/* ───── Settings ───── */
function SettingsTab() {
  const { settings, update } = useSettings();
  const [pin, setPin] = useState('');

  return (
    <div className="space-y-3">
      <Card title="Admin">
        <Field label="Admin email" value={settings.adminEmail} onChange={(v) => update({ adminEmail: v })} />
        <div className="mt-2">
          <Field label="New PIN (leave blank to keep)" value={pin} onChange={setPin} type="password" />
          {pin && (
            <button onClick={() => { update({ adminPin: hashPass(pin) }); setPin(''); toast.success('PIN updated'); }}
              className="btn-primary mt-2 h-10 w-full rounded-xl text-[12px] font-bold">Save new PIN</button>
          )}
        </div>
      </Card>
      <Card title="Delivery">
        <div className="grid grid-cols-2 gap-2">
          <Field label="Delivery fee (₹)" value={String(settings.deliveryFee)} onChange={(v) => update({ deliveryFee: Number(v) || 0 })} type="number" />
          <Field label="Free above (₹)" value={String(settings.freeDeliveryThreshold)} onChange={(v) => update({ freeDeliveryThreshold: Number(v) || 0 })} type="number" />
        </div>
        <div className="mt-2">
          <Field label="Delivery estimate" value={settings.deliveryEstimate} onChange={(v) => update({ deliveryEstimate: v })} />
        </div>
        <div className="mt-2">
          <Field label="WhatsApp number" value={settings.whatsappNumber} onChange={(v) => update({ whatsappNumber: v })} />
        </div>
      </Card>
      <Card title="Promo">
        <label className="mb-2 flex items-center gap-2 text-[12.5px] font-semibold">
          <input type="checkbox" checked={settings.promoEnabled} onChange={(e) => update({ promoEnabled: e.target.checked })} />
          Enable promo banner
        </label>
        <Field label="Promo title" value={settings.promoTitle} onChange={(v) => update({ promoTitle: v })} />
        <div className="mt-2 grid grid-cols-2 gap-2">
          <Field label="Promo code" value={settings.promoCode} onChange={(v) => update({ promoCode: v.toUpperCase() })} />
          <Field label="Discount %" value={String(settings.promoPercent)} onChange={(v) => update({ promoPercent: Number(v) || 0 })} type="number" />
        </div>
      </Card>
      <Card title="AI ChatBot">
        <Field label="Gemini API key (optional)" value={settings.geminiApiKey} onChange={(v) => update({ geminiApiKey: v })} type="password" />
        <p className="mt-1 text-[10.5px] text-ink-200">Without a key, BakeBot uses rule-based replies.</p>
      </Card>
    </div>
  );
}

/* ───── Helpers ───── */
function KPI({ label, value }: { label: string; value: string }) {
  return (
    <div className="rounded-2xl bg-white p-3" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 6px 18px -14px rgba(26,19,17,.16)' }}>
      <div className="text-[10px] font-bold tracking-wider text-ink-200 uppercase">{label}</div>
      <div className="mt-1 font-display text-[20px] font-bold tabular text-ink">{value}</div>
    </div>
  );
}

function Card({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <section className="overflow-hidden rounded-2xl bg-white p-3.5"
      style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 6px 18px -14px rgba(26,19,17,.16)' }}>
      <h3 className="mb-2 font-display text-[13.5px] font-bold tracking-tight text-ink">{title}</h3>
      {children}
    </section>
  );
}

function Field({ label, value, onChange, type = 'text', multi = false }: { label: string; value: string; onChange: (v: string) => void; type?: string; multi?: boolean }) {
  return (
    <label className="block">
      <span className="mb-1 block text-[10.5px] font-bold tracking-wider text-ink-200 uppercase">{label}</span>
      {multi ? (
        <textarea value={value} onChange={(e) => onChange(e.target.value)} rows={3}
          className="w-full resize-none rounded-xl border border-ink-50 bg-white p-2.5 text-[12.5px] outline-none focus:border-coral" />
      ) : (
        <input type={type} value={value} onChange={(e) => onChange(e.target.value)}
          className="h-10 w-full rounded-xl border border-ink-50 bg-white px-3 text-[12.5px] outline-none focus:border-coral" />
      )}
    </label>
  );
}

function Empty({ msg }: { msg: string }) {
  return (
    <div className="rounded-2xl bg-white py-10 text-center text-[12.5px] font-medium text-ink-200">{msg}</div>
  );
}
```

### `src/screens/CartScreen.tsx`

```tsx
import { useState } from 'react';
import { ArrowLeft, Plus, Minus, Trash2, Tag, ShoppingBag, Sparkles, Truck, Shield } from 'lucide-react';
import { useCart, useUI, formatINR, cartSubtotal, useSettings } from '../lib/store';
import toast from 'react-hot-toast';

export default function CartScreen() {
  const { items, setQty, remove } = useCart();
  const { back, go, promoDiscount, promoCode, applyPromo, clearPromo } = useUI();
  const { settings } = useSettings();
  const [code, setCode] = useState(promoCode || '');

  const subtotal = cartSubtotal(items);
  const discount = Math.round((subtotal * promoDiscount) / 100);
  const subAfter = subtotal - discount;
  const delivery = items.length === 0 ? 0 : (subAfter >= settings.freeDeliveryThreshold ? 0 : settings.deliveryFee);
  const total = subAfter + delivery;
  const remaining = Math.max(0, settings.freeDeliveryThreshold - subAfter);
  const progress = Math.min(100, (subAfter / settings.freeDeliveryThreshold) * 100);

  const handleApplyPromo = () => {
    const c = code.trim().toUpperCase();
    if (!c) return;
    if (!settings.promoEnabled) {
      toast.error('প্রোমো কোড বন্ধ আছে');
      return;
    }
    // Coupon list first
    const coupon = settings.coupons.find((x) => x.code === c && x.active);
    if (coupon) {
      if (coupon.expiresAt && coupon.expiresAt < Date.now()) {
        toast.error('এই কোডের মেয়াদ শেষ');
        return;
      }
      if (coupon.usedCount >= coupon.maxUses) {
        toast.error('এই কোডটি আর ব্যবহার করা যাবে না');
        return;
      }
      applyPromo(coupon.discount, coupon.code);
      toast.success(`${coupon.discount}% ছাড় যোগ হয়েছে — ${coupon.code}`);
      return;
    }
    if (c === settings.promoCode) {
      applyPromo(settings.promoPercent, c);
      toast.success(`${settings.promoPercent}% ছাড় যোগ হয়েছে — ${c}`);
      return;
    }
    toast.error('প্রোমো কোড সঠিক নয়');
  };

  const removePromo = () => {
    clearPromo(); setCode(''); toast.success('প্রোমো সরানো হয়েছে');
  };

  if (items.length === 0) {
    return (
      <div className="flex h-full flex-col bg-cream">
        <Header title="আমার কার্ট" onBack={back} />
        <div className="flex flex-1 flex-col items-center justify-center px-8 text-center">
          <div
            className="flex h-24 w-24 items-center justify-center rounded-3xl bg-coral-50 text-5xl"
            style={{ boxShadow: '0 12px 30px -18px rgba(242,94,115,.4)' }}
          >
            🛒
          </div>
          <h2 className="mt-5 font-display text-[22px] font-bold tracking-tight text-ink">
            আপনার কার্ট খালি
          </h2>
          <p className="mt-1.5 text-[13px] text-ink-200">
            শুরু করতে আপনার পছন্দের কেক যোগ করুন।
          </p>
          <button
            onClick={back}
            className="btn-primary mt-6 flex h-12 items-center gap-2 rounded-2xl px-7 text-[13px] font-bold"
          >
            <Sparkles className="h-4 w-4" /> কেক দেখুন
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="flex h-full flex-col bg-cream">
      <Header title="আমার কার্ট" onBack={back} badge={`${items.length}`} />

      <div className="no-scrollbar flex-1 overflow-y-auto px-5 pb-44 pt-1">
        {/* Free delivery nudge */}
        {remaining > 0 ? (
          <div className="mb-4 rounded-2xl bg-white p-3.5" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.16)' }}>
            <div className="flex items-center gap-2.5">
              <div className="flex h-9 w-9 items-center justify-center rounded-xl bg-coral-50 text-coral">
                <Truck className="h-4 w-4" strokeWidth={2} />
              </div>
              <div className="flex-1">
                <div className="text-[12.5px] font-bold text-ink">
                  ফ্রি ডেলিভারির জন্য আরও {formatINR(remaining)} যোগ করুন
                </div>
                <div className="mt-1.5 h-1.5 w-full overflow-hidden rounded-full bg-ink-50">
                  <div
                    className="h-full rounded-full bg-gradient-to-r from-coral-400 to-coral"
                    style={{ width: `${progress}%` }}
                  />
                </div>
              </div>
            </div>
          </div>
        ) : (
          <div className="mb-4 flex items-center gap-2.5 rounded-2xl bg-emerald-50 px-3.5 py-3 text-emerald-700">
            <Shield className="h-4 w-4" />
            <span className="text-[12.5px] font-bold">আপনি ফ্রি ডেলিভারি পেয়েছেন 🎉</span>
          </div>
        )}

        {/* Items */}
        <div className="space-y-3">
          {items.map((item, idx) => (
            <article
              key={idx}
              className="flex gap-3 rounded-2xl bg-white p-3 anim-up"
              style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.16)' }}
            >
              <div className="h-24 w-24 flex-shrink-0 overflow-hidden rounded-2xl bg-cream">
                <img src={item.image} alt="" className="h-full w-full object-cover" />
              </div>
              <div className="flex flex-1 flex-col">
                <div className="flex items-start justify-between gap-2">
                  <div className="flex-1">
                    <h4 className="line-clamp-1 text-[14px] font-bold text-ink">{item.name}</h4>
                    <div className="mt-0.5 text-[11px] text-ink-200">
                      {item.size} · {item.flavor}
                    </div>
                    {item.message && (
                      <div className="mt-0.5 line-clamp-1 text-[10.5px] italic text-coral">
                        "{item.message}"
                      </div>
                    )}
                  </div>
                  <button
                    onClick={() => remove(idx)}
                    className="flex h-7 w-7 items-center justify-center rounded-full text-ink-200 transition active:bg-rose-50 active:text-rose-600"
                  >
                    <Trash2 className="h-3.5 w-3.5" />
                  </button>
                </div>
                <div className="mt-auto flex items-center justify-between pt-1">
                  <div className="flex items-center rounded-full border border-ink-50 bg-white p-0.5">
                    <button
                      onClick={() => setQty(idx, item.quantity - 1)}
                      className="flex h-7 w-7 items-center justify-center rounded-full text-ink-200 transition hover:bg-cream"
                    >
                      <Minus className="h-3 w-3" />
                    </button>
                    <span className="w-7 text-center text-[12.5px] font-bold tabular text-ink">
                      {item.quantity}
                    </span>
                    <button
                      onClick={() => setQty(idx, item.quantity + 1)}
                      className="flex h-7 w-7 items-center justify-center rounded-full text-ink-200 transition hover:bg-cream"
                    >
                      <Plus className="h-3 w-3" />
                    </button>
                  </div>
                  <span className="font-display text-[15px] font-bold tabular text-ink">
                    {formatINR(item.price * item.quantity)}
                  </span>
                </div>
              </div>
            </article>
          ))}
        </div>

        {/* Promo */}
        <div className="mt-4 flex items-center gap-2.5 rounded-2xl border border-dashed border-coral-300 bg-coral-50/30 px-3.5 py-3">
          <Tag className="h-4 w-4 text-coral" />
          <input
            value={code}
            onChange={(e) => setCode(e.target.value.toUpperCase())}
            onKeyDown={(e) => e.key === 'Enter' && handleApplyPromo()}
            placeholder={settings.promoCode ? `${settings.promoCode} ব্যবহার করুন` : 'প্রোমো কোড'}
            className="flex-1 bg-transparent text-[13px] font-medium uppercase tracking-wider outline-none placeholder:text-ink-200 placeholder:normal-case"
          />
          {promoDiscount > 0 ? (
            <button onClick={removePromo} className="text-[11.5px] font-bold uppercase tracking-wider text-red-600">
              সরান
            </button>
          ) : (
            <button onClick={handleApplyPromo} className="text-[11.5px] font-bold uppercase tracking-wider text-coral">
              যোগ করুন
            </button>
          )}
        </div>

        {/* Bill */}
        <section
          className="mt-4 overflow-hidden rounded-2xl bg-white"
          style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.16)' }}
        >
          <div className="px-4 pt-4 pb-2">
            <div className="text-[10px] font-bold tracking-wider text-ink-200 uppercase">
              বিল বিস্তারিত
            </div>
          </div>
          <div className="space-y-2.5 px-4 py-3 text-[13px]">
            <Row label={`সাবটোটাল (${items.length} আইটেম)`} value={formatINR(subtotal)} />
            {discount > 0 && (
              <Row label={`প্রোমো (${promoCode})`} value={`− ${formatINR(discount)}`} positive />
            )}
            <Row
              label="ডেলিভারি"
              value={delivery === 0 ? 'ফ্রি' : formatINR(delivery)}
              positive={delivery === 0}
            />
            <div className="h-px bg-ink-50" />
            <div className="flex items-center justify-between pt-1">
              <span className="font-display text-[15px] font-bold tracking-tight text-ink">
                মোট
              </span>
              <span className="font-display text-[18px] font-bold tabular text-ink">
                {formatINR(total)}
              </span>
            </div>
          </div>
        </section>

        {/* Trust */}
        <div className="mt-4 flex items-center justify-center gap-2 text-[11px] text-ink-200">
          <Shield className="h-3.5 w-3.5" />
          নিরাপদ ২৫৬-বিট SSL চেকআউট
        </div>
      </div>

      {/* Sticky CTA */}
      <div className="absolute right-0 bottom-0 left-0 z-30 border-t border-ink-50/80 bg-white/95 px-5 pt-3 pb-6 backdrop-blur-xl">
        <button
          onClick={() => go({ name: 'checkout' })}
          className="btn-primary flex h-14 w-full items-center justify-center gap-2 rounded-2xl text-[14px] font-bold tracking-tight"
        >
          <ShoppingBag className="h-[18px] w-[18px]" strokeWidth={2.2} />
          চেকআউট · {formatINR(total)}
        </button>
      </div>
    </div>
  );
}

function Header({ title, onBack, badge }: { title: string; onBack: () => void; badge?: string }) {
  return (
    <header className="flex flex-shrink-0 items-center justify-between px-5 pt-3 pb-3">
      <button
        onClick={onBack}
        className="flex h-10 w-10 items-center justify-center rounded-full bg-white text-ink transition active:scale-90"
        style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 6px 16px -10px rgba(26,19,17,.2)' }}
      >
        <ArrowLeft className="h-[20px] w-[20px]" strokeWidth={2} />
      </button>
      <div className="flex items-center gap-2">
        <h1 className="font-display text-[16px] font-bold tracking-tight text-ink">{title}</h1>
        {badge && (
          <span className="rounded-full bg-coral-50 px-2 py-0.5 text-[11px] font-bold text-coral">
            {badge}
          </span>
        )}
      </div>
      <div className="w-10" />
    </header>
  );
}

function Row({ label, value, positive }: { label: string; value: string; positive?: boolean }) {
  return (
    <div className="flex items-center justify-between">
      <span className="text-ink-200">{label}</span>
      <span className={`tabular font-bold ${positive ? 'text-emerald-600' : 'text-ink'}`}>
        {value}
      </span>
    </div>
  );
}
```

### `src/screens/CategoriesScreen.tsx`

```tsx
import { useState } from 'react';
import { SlidersHorizontal } from 'lucide-react';
import { useUI, useUser } from '../lib/store';
import { useProducts } from '../hooks/useProducts';
import { categories } from '../lib/data';
import SearchBar from '../components/SearchBar';
import ProductCard from '../components/ProductCard';
import OccasionIcon from '../components/OccasionIcon';

const ALL_CAT = { id: 'all' as const, name: 'সব', icon: '✨' };

export default function CategoriesScreen() {
  const { go } = useUI();
  const { wishlist, toggleWish } = useUser();
  const { products } = useProducts();
  const [active, setActive] = useState<string>('all');
  const [search, setSearch] = useState('');

  const filtered = products
    .filter((p) => (active === 'all' ? true : p.occasion === active))
    .filter((p) =>
      search.trim() ? p.name.toLowerCase().includes(search.toLowerCase()) : true
    );

  return (
    <div className="flex h-full flex-col bg-cream">
      {/* Header */}
      <header className="flex-shrink-0 px-5 pt-3 pb-2">
        <div className="flex items-end justify-between">
          <div>
            <div className="section-eyebrow">এক্সপ্লোর</div>
            <h1 className="mt-1 font-display text-[28px] font-bold tracking-tight text-ink">
              সব কেক
            </h1>
          </div>
          <button className="flex h-10 w-10 items-center justify-center rounded-full bg-white text-ink-200 transition active:scale-90" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 8px 24px -16px rgba(26,19,17,.16)' }}>
            <SlidersHorizontal className="h-[18px] w-[18px]" />
          </button>
        </div>

        <div className="mt-3">
          <SearchBar value={search} onChange={setSearch} placeholder="কেক খুঁজুন…" />
        </div>
      </header>

      {/* Filter chips */}
      <div className="no-scrollbar mt-3 flex flex-shrink-0 gap-2 overflow-x-auto px-5 pb-3">
        {[ALL_CAT, ...categories].map((c) => {
          const isActive = active === c.id;
          return (
            <button
              key={c.id}
              onClick={() => setActive(c.id)}
              className={`chip flex-shrink-0 ${isActive ? 'chip-active' : ''}`}
            >
              <OccasionIcon id={c.id} size={15} />
              <span>{c.name}</span>
            </button>
          );
        })}
      </div>

      {/* Grid */}
      <div className="no-scrollbar flex-1 overflow-y-auto px-5 pb-32">
        <div className="mb-3 flex items-center justify-between">
          <p className="text-[12px] font-medium text-ink-200">
            <span className="font-bold text-ink">{filtered.length}</span>টি কেক
          </p>
          <p className="text-[12px] font-medium text-ink-200">জনপ্রিয় অনুযায়ী</p>
        </div>

        {filtered.length === 0 ? (
          <div className="flex flex-col items-center justify-center py-20 text-center">
            <div className="text-5xl">🔍</div>
            <p className="mt-2 text-[14px] font-medium text-ink-300">কোনো কেক পাওয়া যায়নি</p>
            <p className="text-[12px] text-ink-200">অন্য সার্চ বা ক্যাটাগরি চেষ্টা করুন</p>
          </div>
        ) : (
          <div className="grid grid-cols-2 gap-3">
            {filtered.map((p) => (
              <ProductCard
                key={p.id}
                product={p}
                wished={wishlist.includes(p.id)}
                onWish={toggleWish}
                onOpen={() => go({ name: 'product', productId: p.id })}
                variant="grid"
              />
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
```

### `src/screens/CheckoutScreen.tsx`

```tsx
import { useState } from 'react';
import { ArrowLeft, MapPin, Clock, Wallet, Check, Shield } from 'lucide-react';
import {
  useCart, useUI, formatINR, cartSubtotal, useUI as useUIRoot, useAuth, useSettings,
} from '../lib/store';
import { useOrders } from '../hooks/useOrders';
import { waLink } from '../lib/utils';
import toast from 'react-hot-toast';

const PAYMENTS = [
  { id: 'card',   label: 'কার্ড', sub: 'Visa · Mastercard · Amex', emoji: '' },
  { id: 'upi',    label: 'বিকাশ / নগদ', sub: 'মোবাইল পেমেন্ট', emoji: '' },
  { id: 'apple',  label: 'Apple Pay', sub: 'Express', emoji: '' },
  { id: 'cash',   label: 'ক্যাশ অন ডেলিভারি', sub: 'ডেলিভারির সময় পেমেন্ট', emoji: '' },
] as const;

const SLOTS = [
  { v: '10am - 12pm', hot: false },
  { v: '12pm - 2pm',  hot: false },
  { v: '4pm - 6pm',   hot: true },
  { v: '6pm - 8pm',   hot: false },
];

export default function CheckoutScreen() {
  const { items, clear } = useCart();
  const { placeOrder } = useOrders();
  const { back, go } = useUI();
  const { promoDiscount, promoCode, clearPromo } = useUIRoot();
  const { user } = useAuth();
  const { settings } = useSettings();

  const [form, setForm] = useState({
    name: user?.name || 'তানজিনা রহমান',
    phone: user?.phone || '+8801712345678',
    email: user?.email || 'tanzina@bakeartstyle.com',
    address: 'বাড়ি ১২, রোড ৭, ধানমন্ডি',
    city: 'ঢাকা',
    pin: '1209',
    date: new Date().toISOString().slice(0, 10),
    time: '4pm - 6pm',
    payment: 'apple' as typeof PAYMENTS[number]['id'],
  });

  const subtotal = cartSubtotal(items);
  const delivery = items.length === 0 ? 0 : (subtotal >= settings.freeDeliveryThreshold ? 0 : settings.deliveryFee);
  const discount = Math.round((subtotal * promoDiscount) / 100);
  const tax = Math.round((subtotal - discount) * 0.05);
  const total = subtotal - discount + delivery + tax;

  const handleSubmit = async () => {
    if (items.length === 0) return;
    const o = await placeOrder({
      items,
      customer: { name: form.name, phone: form.phone, email: form.email, address: form.address, city: form.city, pin: form.pin },
      delivery: { date: form.date, time: form.time },
      payment: form.payment,
      subtotal, deliveryFee: delivery, total,
      discount, promoCode: promoCode || undefined,
    });
    clear();
    clearPromo();
    toast.success('Order placed! 🎉');
    go({ name: 'success', orderId: o.id });
  };

  const waOrder = () => {
    const msg = `হ্যালো! আমি ${items.length}টি আইটেমের অর্ডার করেছি, মোট ${formatINR(total)}। অনুগ্রহ করে নিশ্চিত করুন।`;
    window.open(waLink(settings.whatsappNumber, msg), '_blank');
  };

  if (items.length === 0) {
    return (
      <div className="flex h-full flex-col bg-cream">
        <Header title="চেকআউট" onBack={back} />
        <div className="flex flex-1 flex-col items-center justify-center px-8 text-center">
          <div className="text-5xl">🛒</div>
          <h2 className="mt-4 font-display text-[20px] font-bold text-ink">চেকআউট করার কিছু নেই</h2>
          <p className="mt-1 text-[12px] text-ink-200">আগে একটি কেক যোগ করুন।</p>
          <button onClick={back} className="btn-primary mt-5 h-12 rounded-2xl px-6 text-[13px] font-bold">
            কেক দেখুন
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="flex h-full flex-col bg-cream">
      <Header title="চেকআউট" onBack={back} />

      <div className="no-scrollbar flex-1 overflow-y-auto px-5 pb-32 pt-1">
        {/* Items */}
        <Section icon={MapPin} title="এই অর্ডারের আইটেম">
          <div className="space-y-2.5">
            {items.slice(0, 3).map((it, i) => (
              <div key={i} className="flex items-center gap-3">
                <div className="h-12 w-12 flex-shrink-0 overflow-hidden rounded-xl bg-cream">
                  <img src={it.image} alt="" className="h-full w-full object-cover" />
                </div>
                <div className="flex-1">
                  <div className="line-clamp-1 text-[13px] font-bold text-ink">{it.name}</div>
                  <div className="text-[10.5px] text-ink-200">{it.size} · ×{it.quantity}</div>
                </div>
                <div className="font-display text-[13px] font-bold tabular text-ink">
                  {formatINR(it.price * it.quantity)}
                </div>
              </div>
            ))}
            {items.length > 3 && (
              <div className="text-center text-[11px] text-ink-200">
                আরও {items.length - 3}টি আইটেম
              </div>
            )}
          </div>
        </Section>

        {/* Delivery */}
        <Section icon={MapPin} title="ডেলিভারি ঠিকানা" badge="ডিফল্ট">
          <div className="space-y-1 text-[12.5px]">
            <div className="font-bold text-ink">{form.name} · {form.phone}</div>
            <div className="text-ink-200">{form.address}, {form.city} · {form.pin}</div>
          </div>
          <button className="mt-3 inline-flex items-center gap-1 rounded-full bg-coral-50 px-3 py-1.5 text-[11.5px] font-bold text-coral active:scale-95">
            ঠিকানা পরিবর্তন
          </button>
        </Section>

        {/* Date & time */}
        <Section icon={Clock} title="ডেলিভারি সময়">
          <input
            type="date"
            value={form.date}
            onChange={(e) => setForm({ ...form, date: e.target.value })}
            className="h-11 w-full rounded-xl border border-ink-50 bg-white px-3 text-[13px] font-medium text-ink outline-none transition focus:border-coral focus:ring-2 focus:ring-coral/15"
          />
          <div className="mt-2.5 grid grid-cols-2 gap-2">
            {SLOTS.map((s) => (
              <button
                key={s.v}
                onClick={() => setForm({ ...form, time: s.v })}
                className={`relative h-11 rounded-xl border-2 text-[12px] font-semibold transition active:scale-95 ${
                  form.time === s.v
                    ? 'border-coral bg-coral text-white shadow-[0_6px_16px_-8px_rgba(242,94,115,.5)]'
                    : 'border-ink-50 bg-white text-ink'
                }`}
              >
                {s.v}
                {s.hot && form.time !== s.v && (
                  <span className="absolute -top-1.5 -right-1.5 rounded-full bg-coral px-1.5 py-0.5 text-[8px] font-bold uppercase text-white">
                    জনপ্রিয়
                  </span>
                )}
              </button>
            ))}
          </div>
        </Section>

        {/* Payment */}
        <Section icon={Wallet} title="পেমেন্ট পদ্ধতি">
          <div className="space-y-2">
            {PAYMENTS.map((p) => (
              <button
                key={p.id}
                onClick={() => setForm({ ...form, payment: p.id })}
                className={`flex w-full items-center gap-3 rounded-xl border-2 p-3 text-left transition active:scale-[.99] ${
                  form.payment === p.id
                    ? 'border-coral bg-coral-50/50'
                    : 'border-ink-50 bg-white'
                }`}
              >
                <div className="flex h-10 w-12 items-center justify-center rounded-lg bg-ink">
                  <PaymentGlyph id={p.id} active={form.payment === p.id} />
                </div>
                <div className="flex-1">
                  <div className="text-[13px] font-bold text-ink">{p.label}</div>
                  <div className="text-[10.5px] text-ink-200">{p.sub}</div>
                </div>
                <div
                  className={`flex h-5 w-5 items-center justify-center rounded-full transition ${
                    form.payment === p.id ? 'bg-coral text-white' : 'border border-ink-50 bg-white'
                  }`}
                >
                  {form.payment === p.id && <Check className="h-3 w-3" strokeWidth={3} />}
                </div>
              </button>
            ))}
          </div>
        </Section>

        {/* Bill */}
        <Section title="বিল বিস্তারিত" className="!p-0">
          <div className="space-y-2 px-4 py-4 text-[13px]">
            <Row label={`সাবটোটাল (${items.length} আইটেম)`} value={formatINR(subtotal)} />
            {discount > 0 && (
              <Row label={`প্রোমো (${promoCode})`} value={`− ${formatINR(discount)}`} positive />
            )}
            <Row
              label="ডেলিভারি"
              value={delivery === 0 ? 'ফ্রি' : formatINR(delivery)}
              positive={delivery === 0}
            />
            <Row label="ভ্যাট (৫%)" value={formatINR(tax)} />
            <div className="h-px bg-ink-50" />
            <div className="flex items-center justify-between pt-1">
              <span className="font-display text-[15px] font-bold tracking-tight text-ink">মোট</span>
              <span className="font-display text-[20px] font-bold tabular text-ink">{formatINR(total)}</span>
            </div>
          </div>
        </Section>

        {settings.whatsappNumber && (
          <button onClick={waOrder} className="btn-secondary mt-3 flex h-11 w-full items-center justify-center gap-2 rounded-2xl text-[12.5px] font-bold">
            WhatsApp-এ নিশ্চিত করুন
          </button>
        )}
        <div className="mt-3 flex items-center justify-center gap-2 rounded-2xl bg-cream py-3 text-[11px] text-ink-200">
          <Shield className="h-3.5 w-3.5" />
          নিরাপদ ২৫৬-বিট SSL চেকআউট
        </div>
      </div>

      {/* Sticky CTA */}
      <div className="absolute right-0 bottom-0 left-0 z-30 border-t border-ink-50/80 bg-white/95 px-5 pt-3 pb-6 backdrop-blur-xl">
        <div className="flex items-center gap-3">
          <div>
            <div className="text-[10px] font-bold tracking-wider text-ink-200 uppercase">পেমেন্ট</div>
            <div className="font-display text-[20px] font-bold tabular text-ink">{formatINR(total)}</div>
          </div>
          <button
            onClick={handleSubmit}
            className="btn-primary ml-auto flex h-14 flex-1 items-center justify-center gap-2 rounded-2xl text-[14px] font-bold tracking-tight"
          >
            অর্ডার করুন
            <Check className="h-[18px] w-[18px]" strokeWidth={2.5} />
          </button>
        </div>
      </div>
    </div>
  );
}

function Header({ title, onBack }: { title: string; onBack: () => void }) {
  return (
    <header className="flex flex-shrink-0 items-center justify-between px-5 pt-3 pb-3">
      <button
        onClick={onBack}
        className="flex h-10 w-10 items-center justify-center rounded-full bg-white text-ink transition active:scale-90"
        style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 6px 16px -10px rgba(26,19,17,.2)' }}
      >
        <ArrowLeft className="h-[20px] w-[20px]" strokeWidth={2} />
      </button>
      <h1 className="font-display text-[16px] font-bold tracking-tight text-ink">{title}</h1>
      <div className="w-10" />
    </header>
  );
}

function Section({
  icon: Icon, title, badge, children, className = '',
}: {
  icon?: any;
  title: string;
  badge?: string;
  children: React.ReactNode;
  className?: string;
}) {
  return (
    <section
      className={`mt-3 overflow-hidden rounded-2xl bg-white ${className}`}
      style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.16)' }}
    >
      <div className="flex items-center gap-2.5 border-b border-ink-50 px-4 py-3">
        {Icon && (
          <div className="flex h-8 w-8 items-center justify-center rounded-full bg-coral-50 text-coral">
            <Icon className="h-4 w-4" strokeWidth={2} />
          </div>
        )}
        <h3 className="font-display text-[14px] font-bold tracking-tight text-ink">{title}</h3>
        {badge && (
          <span className="ml-auto rounded-full bg-coral-50 px-2 py-0.5 text-[10px] font-bold text-coral">
            {badge}
          </span>
        )}
      </div>
      <div className="px-4 py-3">{children}</div>
    </section>
  );
}

function Row({ label, value, positive }: { label: string; value: string; positive?: boolean }) {
  return (
    <div className="flex items-center justify-between">
      <span className="text-ink-200">{label}</span>
      <span className={`tabular font-bold ${positive ? 'text-emerald-600' : 'text-ink'}`}>
        {value}
      </span>
    </div>
  );
}

function PaymentGlyph({ id, active }: { id: string; active?: boolean }) {
  const color = active ? '#fff' : '#fff';
  if (id === 'apple') {
    return (
      <svg width="22" height="22" viewBox="0 0 24 24" fill={color}>
        <path d="M16.5 12.6c0-2.3 1.9-3.4 2-3.5-1.1-1.6-2.8-1.8-3.4-1.8-1.4-.1-2.8.9-3.5.9s-1.9-.9-3.1-.9c-1.6 0-3 .9-3.8 2.4-1.6 2.8-.4 7 1.2 9.3.8 1.1 1.7 2.4 2.9 2.4s1.6-.8 3-.8 1.8.8 3.1.8 2.1-.1 3.4-2.1c.9-1.3 1.3-2.5 1.3-2.6-.1 0-2.5-1-2.5-3.7zM14.4 5.6c.6-.8 1.1-1.9.9-3-.9.1-2.1.6-2.7 1.4-.6.7-1.1 1.8-1 2.9 1-.1 2.1-.5 2.8-1.3z" />
      </svg>
    );
  }
  if (id === 'card') {
    return (
      <svg width="22" height="16" viewBox="0 0 22 16" fill={color}>
        <rect x="0" y="0" width="22" height="16" rx="2" fill={color} />
        <rect x="0" y="4" width="22" height="3" fill="#1a1311" />
      </svg>
    );
  }
  if (id === 'upi') {
    return (
      <svg width="22" height="16" viewBox="0 0 22 16" fill={color}>
        <rect x="0" y="0" width="22" height="16" rx="2" fill={color} />
        <text x="11" y="11.5" textAnchor="middle" fill="#1a1311" fontSize="8" fontWeight="800" fontFamily="Inter">৳</text>
      </svg>
    );
  }
  return (
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2">
      <rect x="2" y="6" width="20" height="13" rx="2" />
      <circle cx="12" cy="12.5" r="2" fill={color} />
      <path d="M6 6V4a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v2" />
    </svg>
  );
}
```

### `src/screens/CustomizeScreen.tsx`

```tsx
import { useState } from 'react';
import {
  ArrowLeft, ArrowRight, Check, Cake, Droplet, Weight, Palette, MessageSquare, Eye,
} from 'lucide-react';
import { useUI, useCart, formatINR } from '../lib/store';
import { useProducts } from '../hooks/useProducts';

const STEPS = [
  { id: 'design',  label: 'ডিজাইন',  icon: Cake },
  { id: 'flavour', label: 'ফ্লেভার', icon: Droplet },
  { id: 'weight',  label: 'ওজন',     icon: Weight },
  { id: 'message', label: 'মেসেজ',   icon: MessageSquare },
  { id: 'review',  label: 'রিভিউ',   icon: Eye },
];

const SHAPES = ['রাউন্ড', 'স্কয়ার', 'হার্ট', 'টিয়ার্ড'];
const FLAVOURS = ['চকলেট', 'ভ্যানিলা', 'রেড ভেলভেট', 'বাটারস্কচ', 'স্ট্রবেরি', 'পিস্তাচিও'];
const WEIGHTS = [
  { size: '০.৫ কেজি', price: 599 },
  { size: '১ কেজি',   price: 899 },
  { size: '১.৫ কেজি', price: 1199 },
  { size: '২ কেজি',   price: 1499 },
];
const COLOURS = [
  { name: 'পিঙ্ক',  hex: '#F25E73' },
  { name: 'সাদা',   hex: '#FFFFFF' },
  { name: 'কোকো',   hex: '#5C3A2E' },
  { name: 'ক্রিম',  hex: '#F4D9B0' },
  { name: 'মিন্ট',  hex: '#A8D5BA' },
  { name: 'লাইলাক', hex: '#C9B2E8' },
];

export default function CustomizeScreen() {
  const { view, back, go } = useUI();
  const { add } = useCart();
  if (view.name !== 'customize') return null;
  const { products } = useProducts();
  const product = view.productId ? products.find((p) => p.id === view.productId) : products[3];
  const defaultProduct = product ?? products[3];

  const [step, setStep] = useState(0);
  const [config, setConfig] = useState({
    shape: 'রাউন্ড',
    flavour: 'চকলেট',
    weight: '১ কেজি',
    colour: 'পিঙ্ক',
    message: '',
  });

  const selectedWeight = WEIGHTS.find((w) => w.size === config.weight) ?? WEIGHTS[1];
  const price = selectedWeight.price;

  const next = () => {
    if (step < STEPS.length - 1) setStep((s) => s + 1);
    else handleFinish();
  };
  const prev = () => (step > 0 ? setStep((s) => s - 1) : back());

  const handleFinish = () => {
    add({
      productId: defaultProduct.id,
      name: `Custom ${defaultProduct.name}`,
      image: defaultProduct.image,
      size: config.weight,
      flavor: config.flavour,
      message: config.message,
      price,
      quantity: 1,
    });
    go({ name: 'cart' });
  };

  const nextLabel =
    step === 0 ? 'চালিয়ে যান · ফ্লেভার' :
    step === 1 ? 'চালিয়ে যান · ওজন' :
    step === 2 ? 'চালিয়ে যান · মেসেজ' :
    step === 3 ? 'চালিয়ে যান · রিভিউ' :
    'কার্টে যোগ করুন';

  return (
    <div className="flex h-full flex-col bg-cream">
      {/* Top bar */}
      <header className="flex flex-shrink-0 items-center justify-between px-5 pt-3 pb-2">
        <button
          onClick={prev}
          className="flex h-10 w-10 items-center justify-center rounded-full text-ink transition active:scale-90"
        >
          <ArrowLeft className="h-[20px] w-[20px]" strokeWidth={2} />
        </button>
        <h1 className="font-display text-[16px] font-bold tracking-tight text-ink">কেক কাস্টমাইজ</h1>
        <div className="w-10" />
      </header>

      {/* Stepper */}
      <div className="flex-shrink-0 px-5 pb-3 pt-1">
        <div className="flex items-start justify-between">
          {STEPS.map((s, i) => {
            const done = i < step;
            const active = i === step;
            return (
              <div key={s.id} className="flex flex-1 items-start">
                <div className="flex flex-col items-center gap-1.5">
                  <div
                    className={`flex h-9 w-9 items-center justify-center rounded-full border-2 text-[13px] font-bold transition ${
                      active
                        ? 'border-coral bg-coral text-white shadow-[0_8px_20px_-10px_rgba(242,94,115,.6)]'
                        : done
                        ? 'border-coral bg-white text-coral'
                        : 'border-ink-50 bg-white text-ink-200'
                    }`}
                  >
                    {done ? <Check className="h-4 w-4" strokeWidth={3} /> : i + 1}
                  </div>
                  <span className={`text-[10px] font-bold ${active ? 'text-ink' : 'text-ink-200'}`}>
                    {s.label}
                  </span>
                </div>
                {i < STEPS.length - 1 && (
                  <div className="-mt-3 mx-0.5 h-0.5 flex-1 rounded-full bg-ink-50" />
                )}
              </div>
            );
          })}
        </div>
      </div>

      {/* Scrollable */}
      <div className="no-scrollbar flex-1 overflow-y-auto pb-28">
        {/* Live preview */}
        <div className="px-5 anim-scale" key={step}>
          <div className="relative overflow-hidden rounded-[28px]" style={{ boxShadow: '0 18px 50px -28px rgba(242,94,115,.35)' }}>
            <div className="aspect-[4/4] w-full">
              <img src={defaultProduct.image} alt="" className="h-full w-full object-cover" />
            </div>
            <div
              className="absolute inset-0 mix-blend-multiply"
              style={{ background: COLOURS.find((c) => c.name === config.colour)?.hex + '33' }}
            />
          </div>
        </div>

        {/* Step content */}
        <div className="mt-6 space-y-3 px-5">
          {step === 0 && (
            <>
              <ChipGroup
                icon={Cake}
                label="শেপ"
                value={config.shape}
                options={SHAPES}
                onChange={(v) => setConfig({ ...config, shape: v })}
              />
              <ChipGroup
                icon={Droplet}
                label="ফ্লেভার"
                value={config.flavour}
                options={FLAVOURS}
                onChange={(v) => setConfig({ ...config, flavour: v })}
              />
              <ColourPicker
                value={config.colour}
                onChange={(v) => setConfig({ ...config, colour: v })}
              />
            </>
          )}

          {step === 1 && (
            <ChipGroup
              icon={Weight}
              label="ওজন"
              value={config.weight}
              options={WEIGHTS.map((w) => w.size)}
              onChange={(v) => setConfig({ ...config, weight: v })}
            />
          )}

          {step === 2 && (
            <div>
              <h3 className="px-1 text-[13px] font-bold text-ink">একটি সুন্দর মেসেজ লিখুন</h3>
              <div className="mt-2 overflow-hidden rounded-2xl bg-white p-3.5" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.18)' }}>
                <textarea
                  maxLength={40}
                  rows={3}
                  value={config.message}
                  onChange={(e) => setConfig({ ...config, message: e.target.value })}
                  placeholder="শুভ জন্মদিন, রিনা! 🎉"
                  className="w-full resize-none rounded-xl bg-cream px-3 py-2.5 text-[14px] outline-none placeholder:text-ink-100 focus:bg-blush-50"
                />
                <div className="mt-2 flex items-center justify-between text-[11px] text-ink-200">
                  <span>কেকের উপর লেখা হবে</span>
                  <span className="tabular">{config.message.length}/40</span>
                </div>
              </div>
              <div className="mt-3 rounded-2xl bg-blush-50 px-3.5 py-3 text-[11.5px] text-ink-300">
                💡 সুন্দর দেখাতে ছোট ও মিষ্টি মেসেজ দিন।
              </div>
            </div>
          )}

          {step === 3 && (
            <div className="space-y-3">
              <h3 className="px-1 text-[13px] font-bold text-ink">আপনার কাস্টমাইজেশন</h3>
              <Card>
                <Review label="শেপ" value={config.shape} />
                <Review label="ফ্লেভার" value={config.flavour} />
                <Review label="কালার" value={config.colour} />
              </Card>
              <h3 className="px-1 pt-1 text-[13px] font-bold text-ink">Size & message</h3>
              <Card>
                <Review label="ওজন" value={config.weight} />
                <Review label="মেসেজ" value={config.message || '— নেই —'} last />
              </Card>
            </div>
          )}

          {step === 4 && (
            <div className="overflow-hidden rounded-3xl bg-white" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 18px 50px -28px rgba(242,94,115,.25)' }}>
              <div className="bg-cream px-5 py-3.5">
                <div className="text-[10px] font-bold tracking-wider text-coral uppercase">আপনার কেক</div>
                <div className="mt-0.5 font-display text-[20px] font-bold tracking-tight text-ink">
                  {defaultProduct.name}
                </div>
              </div>
              <div className="space-y-2.5 px-5 py-4 text-[13.5px]">
                <Review label="শেপ" value={config.shape} />
                <Review label="ফ্লেভার" value={config.flavour} />
                <Review label="ওজন" value={config.weight} />
                <Review label="কালার" value={config.colour} />
                <Review label="মেসেজ" value={config.message || '— নেই —'} last />
              </div>
              <div className="border-t border-ink-50 bg-cream px-5 py-4">
                <div className="flex items-center justify-between">
                  <span className="text-[12px] font-semibold text-ink-200">Total</span>
                  <span className="font-display text-[22px] font-bold tabular text-coral">
                    {formatINR(price)}
                  </span>
                </div>
              </div>
            </div>
          )}
        </div>
      </div>

      {/* Sticky CTA */}
      <div className="absolute right-0 bottom-0 left-0 z-30 border-t border-ink-50/80 bg-white/95 px-5 pt-3 pb-6 backdrop-blur-xl">
        <button
          onClick={next}
          className="btn-primary flex h-14 w-full items-center justify-center gap-2 rounded-2xl text-[14px] font-bold tracking-tight"
        >
          {nextLabel}
          <ArrowRight className="h-[18px] w-[18px]" strokeWidth={2.2} />
        </button>
      </div>
    </div>
  );
}

function ChipGroup({
  icon: Icon, label, value, options, onChange,
}: {
  icon: any; label: string; value: string; options: string[]; onChange: (v: string) => void;
}) {
  return (
    <section className="rounded-2xl bg-white p-3.5" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 6px 18px -14px rgba(26,19,17,.16)' }}>
      <div className="mb-3 flex items-center gap-2.5">
        <div className="flex h-8 w-8 items-center justify-center rounded-full bg-coral-50 text-coral">
          <Icon className="h-4 w-4" strokeWidth={2} />
        </div>
        <h3 className="font-display text-[14px] font-bold tracking-tight text-ink">{label}</h3>
        <span className="ml-auto text-[11px] font-semibold text-ink-200">{value}</span>
      </div>
      <div className="flex flex-wrap gap-2">
        {options.map((o) => (
          <button
            key={o}
            onClick={() => onChange(o)}
            className={`flex h-9 items-center justify-center rounded-full border-2 px-3.5 text-[12.5px] font-semibold transition active:scale-95 ${
              value === o
                ? 'border-coral bg-coral text-white'
                : 'border-ink-50 bg-white text-ink'
            }`}
          >
            {o}
          </button>
        ))}
      </div>
    </section>
  );
}

function ColourPicker({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return (
    <section className="rounded-2xl bg-white p-3.5" style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 6px 18px -14px rgba(26,19,17,.16)' }}>
      <div className="mb-3 flex items-center gap-2.5">
        <div className="flex h-8 w-8 items-center justify-center rounded-full bg-coral-50 text-coral">
          <Palette className="h-4 w-4" strokeWidth={2} />
        </div>
        <h3 className="font-display text-[14px] font-bold tracking-tight text-ink">কালার থিম</h3>
        <span className="ml-auto text-[11px] font-semibold text-ink-200">{value}</span>
      </div>
      <div className="grid grid-cols-6 gap-2">
        {COLOURS.map((c) => (
          <button
            key={c.name}
            onClick={() => onChange(c.name)}
            className={`relative aspect-square overflow-hidden rounded-xl border-2 transition active:scale-95 ${
              value === c.name ? 'border-coral' : 'border-ink-50'
            }`}
            style={{ background: c.hex }}
          >
            {value === c.name && (
              <span className="absolute inset-0 flex items-center justify-center text-white">
                <Check className="h-4 w-4" strokeWidth={3} style={{ color: c.name === 'সাদা' ? '#F25E73' : '#fff' }} />
              </span>
            )}
          </button>
        ))}
      </div>
    </section>
  );
}

function Card({ children }: { children: React.ReactNode }) {
  return (
    <div
      className="overflow-hidden rounded-2xl bg-white p-3.5"
      style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 6px 18px -14px rgba(26,19,17,.16)' }}
    >
      <div className="space-y-2">{children}</div>
    </div>
  );
}

function Review({ label, value, last }: { label: string; value: string; last?: boolean }) {
  return (
    <div className={`flex items-center justify-between ${last ? '' : 'border-b border-ink-50 pb-2'}`}>
      <span className="text-[12.5px] text-ink-200">{label}</span>
      <span className="text-[12.5px] font-bold text-ink">{value}</span>
    </div>
  );
}
```

### `src/screens/HomeScreen.tsx`

```tsx
import { useEffect, useState } from 'react';
import { ArrowRight, Sparkles, ChevronLeft, ChevronRight } from 'lucide-react';
import { useUI, useUser, useCart } from '../lib/store';
import { useOrders } from '../hooks/useOrders';
import { useProducts } from '../hooks/useProducts';
import { categories, banners } from '../lib/data';
import toast from 'react-hot-toast';
import Header from '../components/Header';
import SearchBar from '../components/SearchBar';
import ProductCard from '../components/ProductCard';
import SectionHeader from '../components/SectionHeader';
import BrandLogo from '../components/BrandLogo';
import OccasionIcon from '../components/OccasionIcon';

const ALL_CAT = { id: 'all' as const, name: 'সব', icon: '✨', color: '#FFE2E7' };

export default function HomeScreen() {
  const { go } = useUI();
  const { wishlist, toggleWish } = useUser();
  const { orders } = useOrders();
  const { products } = useProducts();
  const { add } = useCart();

  const [bannerIdx, setBannerIdx] = useState(0);
  const [search, setSearch] = useState('');

  const trending = products
    .filter((p) => p.bestseller || p.newArrival)
    .slice(0, 8);

  const reorderLast = () => {
    const last = orders[0];
    if (!last) return;
    last.items.forEach((it) => add({ ...it }));
    toast.success(`শেষ অর্ডারের ${last.items.length}টি আইটেম কার্টে যোগ হয়েছে`);
    go({ name: 'cart' });
  };

  useEffect(() => {
    const t = setInterval(() => setBannerIdx((i) => (i + 1) % banners.length), 5500);
    return () => clearInterval(t);
  }, []);

  return (
    <div className="flex h-full flex-col bg-cream">
      <Header />

      <div className="no-scrollbar flex-1 overflow-y-auto pb-32">
        {/* Greeting + search */}
        <div className="px-5 pt-1 anim-up">
          <div className="text-[12px] font-medium tracking-[0.2em] text-ink-200 uppercase">
            স্বাগতম
          </div>
          <h1 className="mt-1 font-display text-[28px] font-bold leading-[1.1] tracking-tight text-ink">
            আজ কোন উপলক্ষের
            <br />
            <span className="text-gradient-coral">কেক চান?</span>
          </h1>
          <div className="mt-4">
            <SearchBar value={search} onChange={setSearch} />
          </div>
        </div>

        {/* Hero carousel */}
        <div className="mt-5 px-5 anim-up delay-1">
          <div
            className="relative overflow-hidden rounded-[28px] bg-white"
            style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 18px 50px -28px rgba(242,94,115,.35)' }}
          >
            <div className="relative aspect-[16/11] w-full overflow-hidden">
              {banners.map((b, i) => (
                <div
                  key={b.id}
                  className={`absolute inset-0 transition-opacity duration-700 ${
                    i === bannerIdx ? 'opacity-100 z-10' : 'opacity-0 z-0'
                  }`}
                >
                  <img
                    src={b.image}
                    alt={b.title}
                    className="absolute inset-0 h-full w-full object-cover"
                  />
                  <div className="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-black/10" />
                  <div className="absolute inset-0 flex flex-col justify-end p-5">
                    <span className="mb-2 inline-flex w-fit items-center gap-1 rounded-full bg-white/20 px-2 py-0.5 text-[10px] font-bold tracking-wider text-white uppercase backdrop-blur-md">
                      <Sparkles className="h-2.5 w-2.5" /> {b.tag}
                    </span>
                    <h3 className="font-display text-[24px] font-bold leading-tight tracking-tight text-white">
                      {b.title}
                    </h3>
                    <p className="mt-1 text-[12.5px] leading-snug text-white/85">{b.subtitle}</p>
                    <button
                      onClick={() => go({ name: 'product', productId: products[0].id })}
                      className="mt-3.5 inline-flex h-10 w-fit items-center gap-1.5 rounded-full bg-white px-4 text-[12.5px] font-bold text-coral transition active:scale-95"
                    >
                      অর্ডার করুন
                      <ArrowRight className="h-3.5 w-3.5" strokeWidth={2.5} />
                    </button>
                  </div>
                </div>
              ))}

              <button
                onClick={() => setBannerIdx((i) => (i - 1 + banners.length) % banners.length)}
                className="absolute top-1/2 left-3 z-20 hidden h-9 w-9 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-ink backdrop-blur transition active:scale-95 md:flex"
                aria-label="Previous"
              >
                <ChevronLeft className="h-4 w-4" strokeWidth={2.5} />
              </button>
              <button
                onClick={() => setBannerIdx((i) => (i + 1) % banners.length)}
                className="absolute top-1/2 right-3 z-20 hidden h-9 w-9 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-ink backdrop-blur transition active:scale-95 md:flex"
                aria-label="Next"
              >
                <ChevronRight className="h-4 w-4" strokeWidth={2.5} />
              </button>

              <div className="absolute right-0 bottom-3 left-0 z-20 flex justify-center gap-1.5">
                {banners.map((_, i) => (
                  <button
                    key={i}
                    onClick={() => setBannerIdx(i)}
                    className={`h-1.5 rounded-full transition-all ${
                      i === bannerIdx ? 'w-6 bg-white shadow' : 'w-1.5 bg-white/50'
                    }`}
                  />
                ))}
              </div>
            </div>
          </div>
        </div>

        {/* Quick action: order again */}
        {orders.length > 0 && (
          <div className="mt-5 px-5 anim-up delay-2">
            <button
              onClick={reorderLast}
              className="group flex w-full items-center gap-3 rounded-2xl border border-ink-50 bg-white p-3.5 text-left transition active:scale-[.98]"
              style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -18px rgba(26,19,17,.18)' }}
            >
              <div className="flex h-11 w-11 items-center justify-center rounded-xl bg-coral-50">
                <Sparkles className="h-5 w-5 text-coral" />
              </div>
              <div className="flex-1">
                <div className="text-[13px] font-bold text-ink">আবার অর্ডার করুন</div>
                <div className="text-[11.5px] text-ink-200">
                  শেষ অর্ডারের {orders[0].items.length}টি আইটেম যোগ করুন
                </div>
              </div>
              <ArrowRight className="h-4 w-4 text-ink-200 transition group-hover:translate-x-0.5" />
            </button>
          </div>
        )}

        {/* Categories */}
        <div className="mt-7 anim-up delay-2">
          <SectionHeader title="উপলক্ষ অনুযায়ী দেখুন" />
          <div className="no-scrollbar mt-3 flex gap-3 overflow-x-auto px-5 pb-1">
            {[ALL_CAT, ...categories].map((c) => (
              <button
                key={c.id}
                onClick={() => go({ name: 'tabs', tab: 'categories' })}
                className="group flex w-[78px] flex-shrink-0 flex-col items-center gap-2 transition active:scale-95"
              >
                <div
                  className="relative flex h-[64px] w-[64px] items-center justify-center overflow-hidden rounded-[22px] border border-white bg-gradient-to-br from-white via-coral-50 to-blush-100 text-coral shadow-[0_10px_24px_-16px_rgba(242,94,115,.55)] transition group-active:scale-95"
                  style={{
                    boxShadow: 'inset 0 1px 0 rgba(255,255,255,.9), 0 10px 24px -16px rgba(242,94,115,.55)',
                  }}
                >
                  <span className="absolute -right-4 -top-4 h-10 w-10 rounded-full bg-coral/10" />
                  <OccasionIcon id={c.id} size={28} className="relative" />
                </div>
                <span className="text-[12px] font-semibold text-ink">{c.name}</span>
              </button>
            ))}
          </div>
        </div>

        {/* Trending */}
        <div className="mt-7 anim-up delay-3">
          <SectionHeader
            eyebrow="ট্রেন্ডিং"
            title="এই সপ্তাহের জনপ্রিয়"
            action={{ label: 'সব দেখুন', onClick: () => go({ name: 'tabs', tab: 'categories' }) }}
          />
          <div className="no-scrollbar mt-3 flex gap-3 overflow-x-auto px-5 pb-2">
            {trending.map((p) => (
              <ProductCard
                key={p.id}
                product={p}
                wished={wishlist.includes(p.id)}
                onWish={toggleWish}
                onOpen={() => go({ name: 'product', productId: p.id })}
              />
            ))}
          </div>
        </div>

        {/* Personalized */}
        <div className="mt-7 px-5 anim-up delay-4">
          <div
            className="relative overflow-hidden rounded-[28px] p-5"
            style={{ background: 'linear-gradient(135deg, #2A1F1E 0%, #3D2D2C 100%)' }}
          >
            <div className="absolute -top-12 -right-12 h-40 w-40 rounded-full bg-coral/35 blur-2xl" />
            <div className="absolute bottom-0 -left-12 h-32 w-32 rounded-full bg-gold/15 blur-2xl" />

            <div className="relative flex items-center gap-4">
              <div className="flex-1">
                <div className="inline-flex items-center gap-1 rounded-full bg-white/10 px-2 py-0.5 text-[10px] font-bold tracking-wider text-coral-300 uppercase backdrop-blur">
                  <Sparkles className="h-2.5 w-2.5" /> আপনার জন্য
                </div>
                <h3 className="mt-2 font-display text-[20px] leading-tight font-bold tracking-tight text-white">
                  আপনার পছন্দ অনুযায়ী
                </h3>
                <p className="mt-1 text-[12px] text-white/70">
                  ট্রেন্ডিং কেক থেকে হাতে বাছাই করা।
                </p>
                <button
                  onClick={() => go({ name: 'customize' })}
                  className="mt-3.5 inline-flex h-9 items-center gap-1.5 rounded-full bg-coral px-3.5 text-[12px] font-bold text-white shadow-[0_8px_18px_-8px_rgba(242,94,115,.55)] transition active:scale-95"
                >
                  কাস্টমাইজ করুন <ArrowRight className="h-3 w-3" strokeWidth={2.5} />
                </button>
              </div>
              <div className="relative h-24 w-24 flex-shrink-0 overflow-hidden rounded-2xl shadow-lg">
                <img src={products[3].image} alt="" className="h-full w-full object-cover" />
              </div>
            </div>
          </div>
        </div>

        {/* Brand strip */}
        <div className="mt-6 px-5 pb-3">
          <div className="flex items-center justify-center gap-2 rounded-2xl bg-white/60 py-3 text-ink-200">
            <BrandLogo size={20} />
            <span className="text-[11.5px] font-medium tracking-wider uppercase">
              ২০১৮ থেকে ভালোবাসায় তৈরি
            </span>
          </div>
        </div>
      </div>
    </div>
  );
}
```

### `src/screens/OrdersScreen.tsx`

```tsx
import { Receipt } from 'lucide-react';
import { useUI, formatINR } from '../lib/store';
import { useOrders } from '../hooks/useOrders';
import OrderTimeline, { STATUSES } from '../components/OrderTimeline';

export default function OrdersScreen() {
  const { orders } = useOrders();
  const { setTab, go } = useUI();

  return (
    <div className="flex h-full flex-col bg-cream">
      <header className="flex-shrink-0 px-5 pt-3 pb-3">
        <div className="section-eyebrow">অ্যাক্টিভিটি</div>
        <h1 className="mt-1 font-display text-[28px] font-bold tracking-tight text-ink">
          আপনার অর্ডার
        </h1>
        <p className="mt-0.5 text-[12.5px] text-ink-200">
          {orders.length}টি অর্ডার · লাইভ ট্র্যাকিং
        </p>
      </header>

      <div className="no-scrollbar flex-1 overflow-y-auto px-5 pb-32">
        {orders.length === 0 ? (
          <div className="flex flex-col items-center justify-center pt-16 text-center anim-fade">
            <div
              className="flex h-24 w-24 items-center justify-center rounded-3xl bg-coral-50 text-5xl"
              style={{ boxShadow: '0 12px 30px -18px rgba(242,94,115,.4)' }}
            >
              📦
            </div>
            <h2 className="mt-5 font-display text-[22px] font-bold tracking-tight text-ink">
              এখনো কোনো অর্ডার নেই
            </h2>
            <p className="mt-1.5 max-w-xs text-[13px] text-ink-200">
              প্রথম অর্ডার করলে এখানে লাইভ ট্র্যাকিংসহ দেখা যাবে।
            </p>
            <button
              onClick={() => setTab('home')}
              className="btn-primary mt-6 flex h-12 items-center gap-2 rounded-2xl px-7 text-[13px] font-bold"
            >
              <Receipt className="h-4 w-4" />
              কেক দেখুন
            </button>
          </div>
        ) : (
          <div className="space-y-3">
            {orders.map((o) => {
              const currentIdx = STATUSES.findIndex((s) => s.key === o.status);
              return (
                <article
                  key={o.id}
                  className="overflow-hidden rounded-3xl bg-white anim-up"
                  style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.16)' }}
                >
                  {/* Header */}
                  <div className="flex items-center justify-between border-b border-ink-50 px-4 py-3.5">
                    <div>
                      <div className="text-[10px] font-bold tracking-wider text-ink-200 uppercase">
                        অর্ডার #{o.id}
                      </div>
                      <div className="mt-0.5 text-[12px] font-medium text-ink-200">
                        {new Date(o.createdAt).toLocaleDateString('bn-BD', { day: 'numeric', month: 'short', year: 'numeric' })}
                      </div>
                    </div>
                    <div className="font-display text-[18px] font-bold tabular text-ink">
                      {formatINR(o.total)}
                    </div>
                  </div>

                  {/* Items */}
                  <div className="space-y-2.5 px-4 py-3.5">
                    {o.items.slice(0, 2).map((it, i) => (
                      <div key={i} className="flex items-center gap-3">
                        <div className="h-12 w-12 flex-shrink-0 overflow-hidden rounded-xl bg-cream">
                          <img src={it.image} alt="" className="h-full w-full object-cover" />
                        </div>
                        <div className="flex-1">
                          <div className="line-clamp-1 text-[12.5px] font-bold text-ink">
                            {it.name}
                          </div>
                          <div className="text-[10.5px] text-ink-200">
                            {it.size} · ×{it.quantity}
                          </div>
                        </div>
                      </div>
                    ))}
                    {o.items.length > 2 && (
                      <div className="text-center text-[11px] font-medium text-ink-200">
                        আরও {o.items.length - 2}টি আইটেম
                      </div>
                    )}
                  </div>

                  {/* Progress */}
                  <div className="border-t border-ink-50 px-4 py-3.5">
                    <div className="mb-2 flex items-center justify-between">
                      <span className="text-[10px] font-bold tracking-wider text-coral uppercase">লাইভ স্ট্যাটাস</span>
                      <span className="text-[12px] font-bold capitalize text-ink">{STATUSES[currentIdx]?.label || 'Placed'}</span>
                    </div>
                    <OrderTimeline status={o.status} />
                    <button
                      onClick={() => go({ name: 'tracking', orderId: o.id })}
                      className="mt-3 w-full rounded-xl bg-cream py-2 text-[11.5px] font-bold text-coral active:scale-[.98]"
                    >
                      সম্পূর্ণ ট্র্যাকিং দেখুন
                    </button>
                  </div>
                </article>
              );
            })}
          </div>
        )}
      </div>
    </div>
  );
}
```

### `src/screens/ProductScreen.tsx`

```tsx
import { useState } from 'react';
import { ArrowLeft, Heart, Star, ShoppingBag, Check, Share2, Truck, Sparkles, Shield, MessageSquarePlus } from 'lucide-react';
import { useUI, useCart, useUser, useAuth, formatINR } from '../lib/store';
import { useProducts } from '../hooks/useProducts';
import { useReviews } from '../hooks/useReviews';
import { ADDONS } from '../lib/data';
import toast from 'react-hot-toast';

export default function ProductScreen() {
  const { view, back, go } = useUI();
  const { add } = useCart();
  const { wishlist, toggleWish } = useUser();

  if (view.name !== 'product') return null;
  const { products } = useProducts();
  const product = products.find((p) => p.id === view.productId);
  if (!product) {
    return (
      <div className="flex h-full flex-col items-center justify-center bg-cream px-6 text-center">
        <div className="text-5xl">🎂</div>
        <h2 className="mt-4 font-display text-[20px] font-bold text-ink">কেকটি পাওয়া যায়নি</h2>
        <p className="mt-1 text-[12px] text-ink-200">আইটেমটি সরানো হয়ে থাকতে পারে।</p>
        <button onClick={back} className="btn-primary mt-5 h-12 rounded-2xl px-6 text-[13px] font-bold">
          ফিরে যান
        </button>
      </div>
    );
  }

  const [size, setSize] = useState(product.weights[1]?.size ?? product.weights[0]?.size);
  const [addons, setAddons] = useState<Record<string, boolean>>({});
  const wished = wishlist.includes(product.id);

  const selectedWeight = product.weights.find((w) => w.size === size);
  const base = product.price + (selectedWeight?.price ?? 0);
  const addonsCost = ADDONS.reduce((s, a) => s + (addons[a.id] ? a.price : 0), 0);
  const total = base + addonsCost;
  const selectedAddons = ADDONS.filter((a) => addons[a.id]).map((a) => a.name);

  const handleAdd = () => {
    add({
      productId: product.id,
      name: product.name,
      image: product.image,
      size,
      flavor: product.flavors[0],
      topping: selectedAddons.length ? selectedAddons.join(', ') : undefined,
      price: total,
      quantity: 1,
    });
    go({ name: 'cart' });
  };

  return (
    <div className="relative flex h-full flex-col bg-blush-50">
      {/* Image header */}
      <div className="relative h-[420px] flex-shrink-0 overflow-hidden rounded-b-[28px] bg-blush-100">
        <img src={product.image} alt={product.name} className="absolute inset-0 h-full w-full object-cover" />

        {/* Soft top fade for control legibility */}
        <div className="absolute inset-x-0 top-0 h-24 bg-gradient-to-b from-blush-100/85 to-transparent" />

        {/* Floating controls */}
        <button
          onClick={back}
          className="absolute top-5 left-5 flex h-11 w-11 items-center justify-center rounded-full bg-white text-ink transition active:scale-90"
          style={{ boxShadow: '0 8px 22px -10px rgba(26,19,17,.35)' }}
          aria-label="Back"
        >
          <ArrowLeft className="h-[20px] w-[20px]" strokeWidth={2.2} />
        </button>
        <div className="absolute top-5 right-5 flex gap-2.5">
          <button
            className="flex h-11 w-11 items-center justify-center rounded-full bg-white text-ink transition active:scale-90"
            style={{ boxShadow: '0 8px 22px -10px rgba(26,19,17,.35)' }}
            aria-label="Share"
          >
            <Share2 className="h-[18px] w-[18px]" strokeWidth={2} />
          </button>
          <button
            onClick={() => toggleWish(product.id)}
            className="flex h-11 w-11 items-center justify-center rounded-full bg-white text-ink transition active:scale-90"
            style={{ boxShadow: '0 8px 22px -10px rgba(26,19,17,.35)' }}
            aria-label="Wishlist"
          >
            <Heart
              className={`h-[19px] w-[19px] ${wished ? 'fill-coral text-coral' : ''}`}
              strokeWidth={2}
            />
          </button>
        </div>

        {/* Pagination dots */}
        <div className="absolute right-0 bottom-5 left-0 flex justify-center gap-1.5">
          {[0, 1, 2].map((i) => (
            <span
              key={i}
              className={`h-1.5 rounded-full transition-all ${
                i === 0 ? 'w-5 bg-coral' : 'w-1.5 bg-white/60'
              }`}
            />
          ))}
        </div>
      </div>

      {/* Sheet */}
      <div className="relative flex-1 overflow-y-auto bg-white">
        <div className="px-5 pt-6 pb-28">
          {/* Title row */}
          <div className="flex items-start justify-between gap-3">
            <h1 className="flex-1 font-display text-[26px] font-bold leading-[1.1] tracking-tight text-ink">
              {product.name}
            </h1>
          </div>

          {/* Rating + meta */}
          <div className="mt-2 flex items-center gap-2 text-[12.5px]">
            <div className="flex items-center gap-0.5 text-gold">
              {[...Array(5)].map((_, i) => (
                <Star
                  key={i}
                  className={`h-3.5 w-3.5 ${i < Math.round(product.rating) ? 'fill-current' : 'opacity-30'}`}
                  strokeWidth={0}
                />
              ))}
            </div>
            <span className="font-bold text-ink">{product.rating}</span>
            <span className="text-ink-200">({product.reviews.toLocaleString('bn-BD')} রিভিউ)</span>
          </div>

          {/* Price */}
          <div className="mt-4 flex items-baseline gap-2">
            <span className="font-display text-[34px] font-bold leading-none text-coral tabular">
              {formatINR(base)}
            </span>
            {product.oldPrice && (
              <span className="text-[14px] text-ink-200 line-through">
                {formatINR(product.oldPrice)}
              </span>
            )}
          </div>

          {/* Description */}
          <p className="mt-4 text-[13.5px] leading-relaxed text-ink-200">{product.description}</p>

          {/* Trust row */}
          <div className="mt-5 flex items-center justify-between rounded-2xl bg-cream px-4 py-3">
            <Trust icon={Truck} label="ফ্রি ডেলিভারি" />
            <span className="h-5 w-px bg-ink-50" />
            <Trust icon={Sparkles} label="ফ্রেশলি বেকড" />
            <span className="h-5 w-px bg-ink-50" />
            <Trust icon={Shield} label="নিরাপদ পেমেন্ট" />
          </div>

          {/* Size selector */}
          <section className="mt-7">
            <div className="flex items-center justify-between">
              <h3 className="font-display text-[15px] font-bold tracking-tight text-ink">সাইজ বাছাই করুন</h3>
              <span className="text-[11px] text-ink-200">৮-১২ জনের জন্য</span>
            </div>
            <div className="mt-3 grid grid-cols-4 gap-2">
              {product.weights.map((w) => {
                const fullPrice = product.price + w.price;
                const active = size === w.size;
                return (
                  <button
                    key={w.size}
                    onClick={() => setSize(w.size)}
                    className={`flex min-h-[64px] flex-col items-center justify-center rounded-2xl border-2 bg-white transition active:scale-95 ${
                      active
                        ? 'border-coral bg-coral-50 text-coral'
                        : 'border-ink-50 text-ink'
                    }`}
                  >
                    <span className="text-[13px] font-bold">{w.size}</span>
                    <span className="mt-0.5 text-[11px] font-semibold tabular opacity-70">
                      {formatINR(fullPrice)}
                    </span>
                  </button>
                );
              })}
            </div>
          </section>

          {/* Add-ons */}
          <section className="mt-7">
            <h3 className="font-display text-[15px] font-bold tracking-tight text-ink">অ্যাড-অন</h3>
            <div className="mt-3 space-y-1.5">
              {ADDONS.map((a) => {
                const active = !!addons[a.id];
                return (
                  <button
                    key={a.id}
                    onClick={() => setAddons((s) => ({ ...s, [a.id]: !s[a.id] }))}
                    className={`flex w-full items-center gap-3 rounded-2xl bg-white p-3 text-left transition active:scale-[.99] ${
                      active ? 'ring-2 ring-coral/40 bg-coral-50' : ''
                    }`}
                    style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 4px 16px -10px rgba(26,19,17,.18)' }}
                  >
                    <div
                      className={`flex h-6 w-6 flex-shrink-0 items-center justify-center rounded-lg border-2 transition ${
                        active ? 'border-coral bg-coral' : 'border-ink-50 bg-white'
                      }`}
                    >
                      {active && <Check className="h-3.5 w-3.5 text-white" strokeWidth={3} />}
                    </div>
                    <span className="flex-1 text-[14px] font-bold text-ink">{a.name}</span>
                    <span className="text-[13.5px] font-extrabold text-ink tabular">
                      {formatINR(a.price)}
                    </span>
                  </button>
                );
              })}
            </div>
          </section>

          {/* Reviews */}
          <ReviewsSection productId={product.id} fallbackRating={product.rating} fallbackCount={product.reviews} />

          {/* Customise CTA */}
          <button
            onClick={() => go({ name: 'customize', productId: product.id })}
            className="mt-6 flex w-full items-center justify-center gap-2 rounded-2xl border-2 border-dashed border-coral-300 bg-coral-50/40 py-3.5 text-[13.5px] font-bold text-coral transition active:scale-[.98]"
          >
            <Sparkles className="h-4 w-4" />
            এই কেকটি কাস্টমাইজ করুন
          </button>
        </div>
      </div>

      {/* Sticky bottom CTA */}
      <div className="absolute right-0 bottom-0 left-0 z-30 border-t border-ink-50/80 bg-white/95 px-5 pt-3 pb-6 backdrop-blur-xl">
        <div className="flex items-center gap-3">
          <div>
            <div className="text-[10px] font-bold tracking-wider text-ink-200 uppercase">
              মোট
            </div>
            <div className="font-display text-[22px] font-bold text-coral tabular">
              {formatINR(total)}
            </div>
          </div>
          <button
            onClick={handleAdd}
            className="btn-primary ml-auto flex h-14 flex-1 items-center justify-center gap-2 rounded-2xl text-[14px] font-bold tracking-tight"
          >
            <ShoppingBag className="h-[18px] w-[18px]" strokeWidth={2.2} />
            কার্টে যোগ করুন
          </button>
        </div>
      </div>
    </div>
  );
}

function ReviewsSection({ productId, fallbackRating, fallbackCount }: { productId: string; fallbackRating: number; fallbackCount: number }) {
  const { reviews, avgRating, count, saveReview } = useReviews(productId);
  const { user } = useAuth();
  const [writing, setWriting] = useState(false);
  const [rating, setRating] = useState(5);
  const [comment, setComment] = useState('');

  const rating_ = count > 0 ? avgRating : fallbackRating;
  const count_ = count > 0 ? count : fallbackCount;

  return (
    <section className="mt-7">
      <div className="flex items-center justify-between">
        <h3 className="font-display text-[15px] font-bold tracking-tight text-ink">
          গ্রাহক রিভিউ
        </h3>
        <div className="flex items-center gap-1 text-[12.5px]">
          <Star className="h-3.5 w-3.5 fill-amber-400 text-amber-400" strokeWidth={0} />
          <span className="font-bold text-ink">{rating_.toFixed(1)}</span>
          <span className="text-ink-200">({count_.toLocaleString()})</span>
        </div>
      </div>

      {reviews.length === 0 ? (
        <div className="mt-3 rounded-2xl bg-cream py-6 text-center text-[12.5px] text-ink-200">
          এখনো কোনো রিভিউ নেই — প্রথম রিভিউটি দিন।
        </div>
      ) : (
        <div className="mt-3 space-y-2">
          {reviews.slice(0, 3).map((r) => (
            <article key={r.id} className="rounded-2xl bg-white p-3"
              style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 4px 16px -10px rgba(26,19,17,.18)' }}>
              <div className="flex items-center justify-between">
                <div className="text-[12.5px] font-bold text-ink">{r.userName}</div>
                <div className="text-[11px] text-amber-500">{'★'.repeat(r.rating)}{'☆'.repeat(5 - r.rating)}</div>
              </div>
              <p className="mt-1 text-[12.5px] leading-relaxed text-ink-200">{r.comment}</p>
              <div className="mt-1 text-[10px] text-ink-200">{new Date(r.createdAt).toLocaleDateString()}</div>
            </article>
          ))}
        </div>
      )}

      {!writing ? (
        <button
          onClick={() => {
            if (!user) { toast.error('রিভিউ লিখতে সাইন ইন করুন'); return; }
            setWriting(true);
          }}
          className="btn-secondary mt-3 flex h-10 w-full items-center justify-center gap-2 rounded-2xl text-[12.5px] font-bold"
        >
          <MessageSquarePlus className="h-4 w-4" /> রিভিউ লিখুন
        </button>
      ) : (
        <div className="mt-3 rounded-2xl bg-white p-3"
          style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 4px 16px -10px rgba(26,19,17,.18)' }}>
          <div className="flex items-center gap-1.5">
            {[1, 2, 3, 4, 5].map((n) => (
              <button key={n} onClick={() => setRating(n)}>
                <Star className={`h-6 w-6 ${n <= rating ? 'fill-amber-400 text-amber-400' : 'text-ink-100'}`} strokeWidth={0} />
              </button>
            ))}
          </div>
          <textarea
            value={comment}
            onChange={(e) => setComment(e.target.value)}
            rows={2}
            placeholder="আপনার অভিজ্ঞতা লিখুন…"
            className="mt-2 w-full resize-none rounded-xl border border-ink-50 bg-cream p-3 text-[13px] outline-none focus:border-coral"
          />
          <div className="mt-2 flex gap-2">
            <button onClick={() => setWriting(false)} className="btn-secondary flex-1 rounded-xl py-2 text-[12px] font-bold">বাতিল</button>
            <button
              onClick={async () => {
                if (!comment.trim()) return;
                await saveReview({
                  productId,
                  userId: user?.id,
                  userName: user?.name || 'Anonymous',
                  rating,
                  comment: comment.trim(),
                });
                setComment(''); setRating(5); setWriting(false);
                toast.success('রিভিউ জমা হয়েছে — অনুমোদনের অপেক্ষায়');
              }}
              className="btn-primary flex-1 rounded-xl py-2 text-[12px] font-bold"
            >
              জমা দিন
            </button>
          </div>
        </div>
      )}
    </section>
  );
}

function Trust({ icon: Icon, label }: { icon: any; label: string }) {
  return (
    <div className="flex items-center gap-1.5 text-[11px] font-medium text-ink-200">
      <Icon className="h-3.5 w-3.5 text-coral" strokeWidth={2} />
      {label}
    </div>
  );
}
```

### `src/screens/ProfileScreen.tsx`

```tsx
import {
  Heart, MapPin, CreditCard, Bell, HelpCircle, Settings as SettingsIcon,
  LogOut, ChevronRight, Star, Sparkles, Search, Moon,
} from 'lucide-react';
import { useUI, useUser, useOrders, useCart } from '../lib/store';
import { useAuth } from '../hooks/useAuth';
import { useProducts } from '../hooks/useProducts';
import BrandLogo from '../components/BrandLogo';
import toast from 'react-hot-toast';

export default function ProfileScreen() {
  const { go, setView, darkMode, toggleDark } = useUI();
  const { wishlist } = useUser();
  const { orders } = useOrders();
  const { items } = useCart();
  const { user, signOut } = useAuth();
  const { products } = useProducts();
  const wishlistItems = products.filter((p) => wishlist.includes(p.id));

  const menu = [
    { Icon: Heart,        label: 'উইশলিস্ট',          sub: `${wishlist.length}টি সেভ করা`, onClick: () => setView({ name: 'wishlist' }) },
    { Icon: Search,       label: 'অর্ডার ট্র্যাক',     sub: 'অর্ডার আইডি দিয়ে খুঁজুন',      onClick: () => setView({ name: 'tracking' }) },
    { Icon: MapPin,       label: 'ঠিকানা',            sub: 'ডেলিভারি ঠিকানা ম্যানেজ করুন', onClick: () => toast('শীঘ্রই আসছে') },
    { Icon: CreditCard,   label: 'পেমেন্ট পদ্ধতি',    sub: 'কার্ড ও মোবাইল পেমেন্ট',       onClick: () => toast('শীঘ্রই আসছে') },
    { Icon: Bell,         label: 'নোটিফিকেশন',        sub: 'অর্ডার ও প্রোমো আপডেট',        onClick: () => toast('হেডারের বেল আইকনে ট্যাপ করুন') },
    { Icon: HelpCircle,   label: 'হেল্প ও সাপোর্ট',   sub: 'FAQ এবং যোগাযোগ',              onClick: () => toast('শীঘ্রই আসছে') },
    { Icon: SettingsIcon, label: 'সেটিংস',            sub: 'অ্যাপ পছন্দসমূহ',              onClick: () => toast('শীঘ্রই আসছে') },
  ];

  return (
    <div className="flex h-full flex-col bg-cream">
      <header className="flex-shrink-0 px-5 pt-3 pb-2">
        <h1 className="font-display text-[28px] font-bold tracking-tight text-ink">প্রোফাইল</h1>
      </header>

      <div className="no-scrollbar flex-1 overflow-y-auto pb-32">
        {/* Member / signin */}
        <div className="px-5 anim-up">
          {user ? (
            <div
              className="relative overflow-hidden rounded-[28px] p-5"
              style={{ background: 'linear-gradient(135deg, #F25E73 0%, #B73A4D 100%)' }}
            >
              <div className="absolute -top-10 -right-10 h-32 w-32 rounded-full bg-white/10" />
              <div className="absolute -bottom-12 -left-12 h-40 w-40 rounded-full bg-amber-300/15" />
              <div className="relative flex items-center gap-3.5">
                <div className="flex h-16 w-16 flex-shrink-0 items-center justify-center rounded-2xl bg-white/25 text-[24px] font-bold text-white backdrop-blur"
                     style={{ boxShadow: 'inset 0 1px 0 rgba(255,255,255,.3)' }}>
                  {user.avatar ? <img src={user.avatar} alt="" className="h-full w-full rounded-2xl object-cover" /> : user.name.charAt(0).toUpperCase()}
                </div>
                <div className="flex-1">
                  <div className="font-display text-[18px] font-bold tracking-tight text-white">{user.name}</div>
                  <div className="text-[12px] text-white/80">{user.email || user.phone}</div>
                  <div className="mt-1.5 inline-flex items-center gap-1 rounded-full bg-white/20 px-2 py-0.5 text-[10px] font-bold tracking-wider text-white uppercase backdrop-blur">
                  <Star className="h-2.5 w-2.5 fill-white text-white" /> গোল্ড মেম্বার
                  </div>
                </div>
              </div>
            </div>
          ) : (
            <div
              className="relative overflow-hidden rounded-[28px] p-5"
              style={{ background: 'linear-gradient(135deg, #F25E73 0%, #B73A4D 100%)' }}
            >
              <div className="absolute -top-10 -right-10 h-32 w-32 rounded-full bg-white/10" />
              <h2 className="font-display text-[18px] font-bold text-white">সব সুবিধা পেতে সাইন ইন করুন</h2>
              <p className="mt-1 text-[12px] text-white/85">অর্ডার, উইশলিস্ট, রিওয়ার্ডস আরও অনেক কিছু</p>
              <button
                onClick={() => setView({ name: 'auth' })}
                className="mt-3 inline-flex h-10 items-center gap-1.5 rounded-full bg-white px-4 text-[12.5px] font-bold text-coral"
              >
                সাইন ইন
              </button>
            </div>
          )}
        </div>

        {/* Stats */}
        <div className="mt-4 grid grid-cols-3 gap-2.5 px-5 anim-up delay-1">
          <Stat label="অর্ডার" value={orders.length} />
          <Stat label="উইশলিস্ট" value={wishlist.length} />
          <Stat label="কার্টে" value={items.length} />
        </div>

        {/* Wishlist preview */}
        {wishlistItems.length > 0 && (
          <div className="mt-5 anim-up delay-2">
            <div className="flex items-center justify-between px-5">
              <h3 className="font-display text-[15px] font-bold tracking-tight text-ink">উইশলিস্ট</h3>
              <button onClick={() => setView({ name: 'wishlist' })} className="text-[12px] font-bold text-coral">সব দেখুন</button>
            </div>
            <div className="no-scrollbar mt-3 flex gap-2.5 overflow-x-auto px-5 pb-1">
              {wishlistItems.slice(0, 6).map((p) => (
                <button
                  key={p.id}
                  onClick={() => go({ name: 'product', productId: p.id })}
                  className="h-16 w-16 flex-shrink-0 overflow-hidden rounded-2xl active:scale-95"
                  style={{ boxShadow: '0 6px 14px -8px rgba(26,19,17,.3)' }}
                >
                  <img src={p.image} alt="" className="h-full w-full object-cover" />
                </button>
              ))}
            </div>
          </div>
        )}

        {/* Menu */}
        <div className="mt-5 px-5 anim-up delay-3">
          <div className="overflow-hidden rounded-2xl bg-white"
            style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.16)' }}>
            {menu.map((m, i) => (
              <button key={m.label} onClick={m.onClick}
                className={`flex w-full items-center gap-3 px-4 py-3.5 text-left transition active:bg-cream ${i !== menu.length - 1 ? 'border-b border-ink-50' : ''}`}>
                <div className="flex h-9 w-9 items-center justify-center rounded-xl bg-coral-50 text-coral">
                  <m.Icon className="h-[17px] w-[17px]" strokeWidth={2} />
                </div>
                <div className="flex-1">
                  <div className="text-[13.5px] font-bold text-ink">{m.label}</div>
                  <div className="text-[11px] text-ink-200">{m.sub}</div>
                </div>
                <ChevronRight className="h-4 w-4 text-ink-200" />
              </button>
            ))}
          </div>
        </div>

        {/* Dark mode toggle */}
        <div className="mt-3 px-5">
          <button onClick={toggleDark} className="flex w-full items-center gap-3 rounded-2xl bg-white px-4 py-3.5 text-left">
            <div className="flex h-9 w-9 items-center justify-center rounded-xl bg-coral-50 text-coral">
              <Moon className="h-[17px] w-[17px]" />
            </div>
            <div className="flex-1">
              <div className="text-[13.5px] font-bold text-ink">ডার্ক মোড</div>
              <div className="text-[11px] text-ink-200">{darkMode ? 'চালু' : 'শীঘ্রই আসছে'}</div>
            </div>
            <div className={`flex h-6 w-11 items-center rounded-full p-0.5 transition ${darkMode ? 'bg-coral' : 'bg-ink-50'}`}>
              <div className={`h-5 w-5 rounded-full bg-white transition ${darkMode ? 'translate-x-5' : ''}`} />
            </div>
          </button>
        </div>

        {/* Refer */}
        <div className="mt-4 px-5 anim-up delay-4">
          <div className="flex items-center gap-3 rounded-2xl border border-dashed border-coral-300 bg-coral-50/40 px-3.5 py-3">
            <div className="flex h-9 w-9 items-center justify-center rounded-xl bg-coral text-white">
              <Sparkles className="h-4 w-4" strokeWidth={2} />
            </div>
            <div className="flex-1">
              <div className="text-[13px] font-bold text-ink">বন্ধু আনুন, আয় করুন ৳২০০</div>
              <div className="text-[11px] text-ink-200">আপনার রেফারেল লিংক শেয়ার করুন</div>
            </div>
            <button className="rounded-full bg-coral px-3 py-1.5 text-[11px] font-bold text-white active:scale-95">আমন্ত্রণ</button>
          </div>
        </div>

        {/* Sign out */}
        {user && (
          <div className="mt-4 px-5 anim-up delay-4">
            <button
              onClick={signOut}
              className="flex w-full items-center justify-center gap-2 rounded-2xl border border-ink-50 bg-white py-3.5 text-[13px] font-bold text-coral transition active:scale-[.98]"
            >
              <LogOut className="h-4 w-4" />
              সাইন আউট
            </button>
          </div>
        )}

        <div className="mt-6 flex items-center justify-center gap-2 text-ink-200">
          <BrandLogo size={18} />
          <span className="text-[11px] font-medium tracking-wider uppercase">Bake Art Style · v1.0</span>
        </div>
      </div>
    </div>
  );
}

function Stat({ label, value }: { label: string; value: number }) {
  return (
    <div className="rounded-2xl bg-white p-3 text-center"
      style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 6px 18px -14px rgba(26,19,17,.16)' }}>
      <div className="font-display text-[20px] font-bold tabular text-ink">{value}</div>
      <div className="mt-0.5 text-[10.5px] font-semibold text-ink-200">{label}</div>
    </div>
  );
}
```

### `src/screens/SplashScreen.tsx`

```tsx
import { useUI } from '../lib/store';
import BrandLogo from '../components/BrandLogo';

export default function SplashScreen() {
  const { setView } = useUI();

  return (
    <div className="mesh-warm relative flex h-full w-full flex-col items-center justify-between overflow-hidden px-7 pt-12 pb-10">
      {/* Soft decorative shapes */}
      <svg
        className="absolute -top-16 -left-16 h-80 w-80 text-blush-200"
        viewBox="0 0 200 200"
        fill="currentColor"
      >
        <path d="M40,-60C50,-50,55,-35,60,-20C65,-5,70,10,65,25C60,40,45,55,28,62C11,69,-8,68,-25,60C-42,52,-57,37,-65,18C-73,-1,-74,-24,-65,-42C-56,-60,-37,-73,-18,-72C1,-71,18,-56,30,-46Z" transform="translate(100 100)" />
      </svg>
      <svg
        className="absolute right-0 -bottom-12 left-0 h-32 w-full text-blush-100"
        viewBox="0 0 400 100"
        preserveAspectRatio="none"
      >
        <path d="M0,80 Q100,20 200,60 T400,40 L400,100 L0,100 Z" fill="currentColor" />
      </svg>

      {/* Center logo + title */}
      <div className="relative z-10 mt-12 flex flex-1 flex-col items-center justify-center text-center anim-rise">
        <div className="relative mb-3">
          <div className="absolute inset-0 blur-2xl" />
          <BrandLogo size={96} showText stacked />
        </div>

        <p className="mt-2 max-w-[260px] text-[14.5px] leading-relaxed text-ink-200 anim-rise delay-3">
          ভালোবাসায় হাতে তৈরি।
          <br />
          আনন্দের সাথে ডেলিভারি।
        </p>

        <div className="mt-5 flex items-center gap-1 anim-rise delay-4">
          <span className="h-1 w-1 rounded-full bg-coral" />
          <span className="h-1 w-1 rounded-full bg-coral/40" />
          <span className="h-1 w-1 rounded-full bg-coral/40" />
        </div>
      </div>

      {/* CTAs */}
      <div className="relative z-10 w-full max-w-sm space-y-2.5 anim-up delay-4">
        <button
          onClick={() => setView({ name: 'tabs', tab: 'home' })}
          className="btn-primary h-14 w-full rounded-2xl text-[14.5px] font-bold tracking-tight"
        >
          Bake Art Style-এ স্বাগতম
        </button>
        <button
          onClick={() => setView({ name: 'tabs', tab: 'home' })}
          className="btn-secondary h-14 w-full rounded-2xl text-[14.5px] font-bold tracking-tight"
        >
          কেক দেখুন
        </button>
      </div>
    </div>
  );
}
```

### `src/screens/SuccessScreen.tsx`

```tsx
import { Check, Home, Receipt, Search } from 'lucide-react';
import { useUI } from '../lib/store';

export default function SuccessScreen() {
  const { view, setTab, go } = useUI();
  const orderId = view.name === 'success' ? view.orderId : '';

  return (
    <div className="mesh-warm relative flex h-full flex-col items-center justify-between overflow-hidden px-7 pt-12 pb-10">
      <svg
        className="absolute -top-16 -left-16 h-80 w-80 text-blush-200"
        viewBox="0 0 200 200"
        fill="currentColor"
      >
        <path d="M40,-60C50,-50,55,-35,60,-20C65,-5,70,10,65,25C60,40,45,55,28,62C11,69,-8,68,-25,60C-42,52,-57,37,-65,18C-73,-1,-74,-24,-65,-42C-56,-60,-37,-73,-18,-72C1,-71,18,-56,30,-46Z" transform="translate(100 100)" />
      </svg>

      <div className="relative z-10 flex flex-1 flex-col items-center justify-center text-center">
        <div className="relative mb-6">
          <span className="absolute inset-0 rounded-full bg-coral/30 blur-2xl anim-heartbeat" />
          <span className="absolute inset-0 rounded-full anim-ring" />
          <div
            className="relative flex h-24 w-24 items-center justify-center rounded-full bg-gradient-to-br from-coral-400 to-coral-600 text-white anim-pop"
            style={{ boxShadow: '0 18px 40px -12px rgba(242,94,115,.5)' }}
          >
            <Check className="h-12 w-12" strokeWidth={2.5} />
          </div>
        </div>

        <h1 className="font-display text-[36px] font-bold leading-tight tracking-tight text-ink anim-rise delay-1">
          অর্ডার সম্পন্ন!
        </h1>
        <p className="mt-3 max-w-[280px] text-[14px] leading-relaxed text-ink-200 anim-rise delay-2">
          আপনার Bake Art Style কেকটি ভালোবাসা দিয়ে প্রস্তুত হচ্ছে।
        </p>

        <div className="mt-6 rounded-2xl bg-white px-5 py-3 anim-rise delay-3"
             style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 12px 30px -16px rgba(26,19,17,.18)' }}>
          <div className="text-[10px] font-bold tracking-wider text-ink-200 uppercase">অর্ডার আইডি</div>
          <div className="font-display text-[18px] font-bold tabular text-coral">#{orderId}</div>
        </div>

        <div className="mt-6 flex items-center gap-1 anim-rise delay-4">
          {['🎂', '✨', '💝', '🚚', '🎉'].map((e, i) => (
            <span key={i} className="text-[18px]">{e}</span>
          ))}
        </div>
      </div>

      <div className="relative z-10 w-full max-w-sm space-y-2.5 anim-up delay-5">
        <button
          onClick={() => setTab('orders')}
          className="btn-primary flex h-14 w-full items-center justify-center gap-2 rounded-2xl text-[14px] font-bold tracking-tight"
        >
          <Receipt className="h-[18px] w-[18px]" />
          আমার অর্ডার
        </button>
        <div className="grid grid-cols-2 gap-2.5">
          <button
            onClick={() => go({ name: 'tracking', orderId })}
            className="btn-secondary flex h-14 items-center justify-center gap-2 rounded-2xl text-[13px] font-bold tracking-tight"
          >
            <Search className="h-4 w-4" />
            ট্র্যাক
          </button>
          <button
            onClick={() => setTab('home')}
            className="btn-secondary flex h-14 items-center justify-center gap-2 rounded-2xl text-[13px] font-bold tracking-tight"
          >
            <Home className="h-4 w-4" />
            হোম
          </button>
        </div>
      </div>
    </div>
  );
}
```

### `src/screens/TrackingScreen.tsx`

```tsx
import { useEffect, useState } from 'react';
import { ArrowLeft, Search, Package } from 'lucide-react';
import { useUI, formatINR } from '../lib/store';
import { useOrders } from '../hooks/useOrders';
import OrderTimeline from '../components/OrderTimeline';
import type { Order } from '../types';

export default function TrackingScreen() {
  const { view, back } = useUI();
  const initial = view.name === 'tracking' ? view.orderId ?? '' : '';
  const [query, setQuery] = useState(initial);
  const [match, setMatch] = useState<Order | null>(null);
  const { orders } = useOrders();

  useEffect(() => {
    if (!query.trim()) { setMatch(null); return; }
    const found = orders.find((o) => o.id.toLowerCase() === query.toLowerCase().trim());
    setMatch(found ?? null);
  }, [query, orders]);

  return (
    <div className="flex h-full flex-col bg-cream">
      <header className="flex flex-shrink-0 items-center justify-between px-5 pt-3 pb-3">
        <button onClick={back} className="flex h-10 w-10 items-center justify-center rounded-full bg-white text-ink active:scale-90"
          style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 6px 16px -10px rgba(26,19,17,.2)' }}>
          <ArrowLeft className="h-[20px] w-[20px]" strokeWidth={2} />
        </button>
        <h1 className="font-display text-[16px] font-bold tracking-tight text-ink">অর্ডার ট্র্যাক</h1>
        <div className="w-10" />
      </header>

      <div className="no-scrollbar flex-1 overflow-y-auto px-5 pb-20 pt-1">
        <div className="relative">
          <Search className="pointer-events-none absolute top-1/2 left-4 h-[18px] w-[18px] -translate-y-1/2 text-ink-100" />
          <input
            value={query}
            onChange={(e) => setQuery(e.target.value)}
            placeholder="অর্ডার আইডি দিন (যেমন BAS123456)"
            className="h-12 w-full rounded-2xl border border-ink-50 bg-white pr-4 pl-11 text-[14px] outline-none focus:border-coral focus:ring-4 focus:ring-coral/10"
          />
        </div>

        {match ? (
          <article
            className="mt-4 overflow-hidden rounded-3xl bg-white"
            style={{ boxShadow: '0 1px 2px rgba(26,19,17,.02), 0 8px 24px -16px rgba(26,19,17,.16)' }}
          >
            <div className="flex items-center justify-between border-b border-ink-50 px-4 py-3.5">
              <div>
                <div className="text-[10px] font-bold tracking-wider text-ink-200 uppercase">
                  অর্ডার #{match.id}
                </div>
                <div className="mt-0.5 text-[12px] font-medium text-ink-200">
                  {new Date(match.createdAt).toLocaleString('bn-BD')}
                </div>
              </div>
              <div className="font-display text-[18px] font-bold tabular text-ink">
                {formatINR(match.total)}
              </div>
            </div>
            <div className="border-t border-ink-50 px-4 py-3.5">
              <div className="mb-2 flex items-center justify-between">
                <span className="text-[10px] font-bold tracking-wider text-coral uppercase">লাইভ স্ট্যাটাস</span>
                <span className="text-[12px] font-bold capitalize text-ink">{match.status}</span>
              </div>
              <OrderTimeline status={match.status} />
            </div>
          </article>
        ) : query.trim() ? (
          <div className="mt-8 text-center">
            <div className="text-5xl">🔎</div>
            <p className="mt-2 text-[14px] font-medium text-ink-300">অর্ডার পাওয়া যায়নি</p>
            <p className="text-[12px] text-ink-200">আইডি চেক করে আবার চেষ্টা করুন</p>
          </div>
        ) : (
          <div className="mt-8 text-center">
            <div className="flex h-20 w-20 items-center justify-center rounded-3xl bg-coral-50 mx-auto">
              <Package className="h-10 w-10 text-coral" strokeWidth={1.8} />
            </div>
            <p className="mt-3 text-[13px] text-ink-200">
              লাইভ স্ট্যাটাস দেখতে অর্ডার আইডি দিন — লগইন লাগবে না।
            </p>
          </div>
        )}
      </div>
    </div>
  );
}
```

### `src/screens/WishlistScreen.tsx`

```tsx
import { ArrowLeft, Heart } from 'lucide-react';
import { useUI, useUser } from '../lib/store';
import { useProducts } from '../hooks/useProducts';
import ProductCard from '../components/ProductCard';

export default function WishlistScreen() {
  const { back, go } = useUI();
  const { wishlist, toggleWish } = useUser();
  const { products } = useProducts();
  const list = products.filter((p) => wishlist.includes(p.id));

  return (
    <div className="flex h-full flex-col bg-cream">
      <header className="flex flex-shrink-0 items-center justify-between px-5 pt-3 pb-3">
        <button onClick={back} className="flex h-10 w-10 items-center justify-center rounded-full bg-white text-ink active:scale-90"
          style={{ boxShadow: '0 1px 2px rgba(26,19,17,.03), 0 6px 16px -10px rgba(26,19,17,.2)' }}>
          <ArrowLeft className="h-[20px] w-[20px]" strokeWidth={2} />
        </button>
        <h1 className="font-display text-[16px] font-bold tracking-tight text-ink">উইশলিস্ট</h1>
        <div className="w-10" />
      </header>

      <div className="no-scrollbar flex-1 overflow-y-auto px-5 pb-32 pt-1">
        {list.length === 0 ? (
          <div className="flex flex-col items-center justify-center pt-16 text-center">
            <div className="flex h-24 w-24 items-center justify-center rounded-3xl bg-coral-50 text-5xl"
              style={{ boxShadow: '0 12px 30px -18px rgba(242,94,115,.4)' }}>
              <Heart className="h-12 w-12 text-coral" strokeWidth={1.8} />
            </div>
            <h2 className="mt-5 font-display text-[22px] font-bold tracking-tight text-ink">
              আপনার উইশলিস্ট খালি
            </h2>
            <p className="mt-1.5 max-w-xs text-[13px] text-ink-200">
              পরে দেখার জন্য যেকোনো কেকে ❤️ ট্যাপ করুন।
            </p>
            <button onClick={back} className="btn-primary mt-6 h-12 rounded-2xl px-7 text-[13px] font-bold">
              কেক দেখুন
            </button>
          </div>
        ) : (
          <>
            <p className="mb-3 text-[12px] font-medium text-ink-200">
              <span className="font-bold text-ink">{list.length}</span>টি সেভ করা কেক
            </p>
            <div className="grid grid-cols-2 gap-3">
              {list.map((p) => (
                <ProductCard
                  key={p.id}
                  product={p}
                  wished
                  onWish={toggleWish}
                  onOpen={() => go({ name: 'product', productId: p.id })}
                  variant="grid"
                />
              ))}
            </div>
          </>
        )}
      </div>
    </div>
  );
}
```

### `src/types/index.ts`

```ts
export type Occasion = 'birthday' | 'wedding' | 'anniversary' | 'cupcakes' | 'gift' | 'premium';

export type Product = {
  id: string;
  name: string;
  tagline: string;
  description: string;
  price: number;
  oldPrice?: number;
  image: string;
  gallery?: string[];
  rating: number;
  reviews: number;
  occasion: Occasion;
  flavors: string[];
  weights: { size: string; price: number }[];
  toppings?: string[];
  tags?: string[];
  bestseller?: boolean;
  newArrival?: boolean;
  approved?: boolean;
};

export type CartItem = {
  productId: string;
  name: string;
  image: string;
  size: string;
  flavor: string;
  topping?: string;
  message?: string;
  price: number;
  quantity: number;
};

export type PaymentMethod = 'card' | 'mada' | 'stcpay' | 'apple' | 'cash' | 'upi';

export type OrderStatus = 'placed' | 'confirmed' | 'baking' | 'ready' | 'out' | 'delivered' | 'cancelled';

export type Order = {
  id: string;
  userId?: string;
  items: CartItem[];
  customer: {
    name: string;
    phone: string;
    email: string;
    address: string;
    city: string;
    pin: string;
  };
  delivery: { date: string; time: string };
  payment: PaymentMethod;
  subtotal: number;
  deliveryFee: number;
  discount?: number;
  promoCode?: string;
  total: number;
  status: OrderStatus;
  paymentScreenshot?: string;
  zone?: string;
  gpsLat?: number;
  gpsLng?: number;
  locationVerified?: boolean;
  createdAt: number;
};

export type Banner = {
  id: string;
  title: string;
  subtitle: string;
  image: string;
  tag: string;
  color: string;
};

export type Category = {
  id: Occasion | 'all';
  name: string;
  icon: string;
  color: string;
};

// ===== New entities =====
export type User = {
  id: string;
  name: string;
  email: string;
  phone?: string;
  avatar?: string;
};

export type Review = {
  id: string;
  productId: string;
  userId?: string;
  userName: string;
  rating: number;
  comment: string;
  approved: boolean;
  createdAt: number;
};

export type GalleryItem = {
  id: string;
  image: string;
  caption: string;
  productId?: string;
  createdAt: number;
};

export type Coupon = {
  id: string;
  code: string;
  discount: number;   // percent
  maxUses: number;
  usedCount: number;
  expiresAt?: number;
  active: boolean;
};

export type SiteSettings = {
  adminPin: string;            // hashed
  adminEmail: string;
  promoEnabled: boolean;
  promoCode: string;
  promoPercent: number;
  promoTitle: string;
  deliveryFee: number;
  freeDeliveryThreshold: number;
  deliveryEstimate: string;
  whatsappNumber: string;
  geminiApiKey: string;
  coupons: Coupon[];
  allowedZones: string[];
  deliveryZonesEnabled: boolean;
  outOfZoneMessage: string;
};

export type ToastType = 'success' | 'error' | 'info';

export type AppNotification = {
  id: string;
  title: string;
  body: string;
  createdAt: number;
  read: boolean;
};
```

### `supabase-schema.sql`

```sql
-- Bake Art Style — Supabase schema
-- Run this in the Supabase SQL editor

-- ============ profiles ============
create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  name text,
  email text,
  phone text,
  avatar text,
  created_at timestamptz default now()
);
alter table public.profiles enable row level security;
drop policy if exists "profiles_self" on public.profiles;
create policy "profiles_self" on public.profiles for all
  using (auth.uid() = id) with check (auth.uid() = id);
-- Admin can read all profiles
create policy "profiles_read_all" on public.profiles for select
  to authenticated using (true);

-- ============ products ============
create table if not exists public.products (
  id text primary key,
  name text not null,
  tagline text,
  description text,
  price numeric not null default 0,
  old_price numeric,
  image text,
  gallery jsonb default '[]'::jsonb,
  rating numeric default 0,
  reviews integer default 0,
  occasion text default 'birthday',
  flavors jsonb default '[]'::jsonb,
  weights jsonb default '[]'::jsonb,
  toppings jsonb default '[]'::jsonb,
  tags jsonb default '[]'::jsonb,
  bestseller boolean default false,
  new_arrival boolean default false,
  approved boolean default true,
  created_at timestamptz default now()
);
alter table public.products enable row level security;
drop policy if exists "products_read" on public.products;
create policy "products_read" on public.products for select using (approved = true);
drop policy if exists "products_write_auth" on public.products;
create policy "products_write_auth" on public.products for all
  to authenticated using (true) with check (true);

-- ============ orders ============
create table if not exists public.orders (
  id text primary key,
  user_id uuid references auth.users(id),
  items jsonb not null default '[]'::jsonb,
  customer jsonb not null,
  delivery jsonb,
  payment text,
  subtotal numeric default 0,
  delivery_fee numeric default 0,
  discount numeric default 0,
  promo_code text,
  total numeric default 0,
  status text default 'placed',
  payment_screenshot text,
  zone text,
  gps_lat numeric,
  gps_lng numeric,
  location_verified boolean default false,
  created_at timestamptz default now()
);
alter table public.orders enable row level security;
drop policy if exists "orders_owner" on public.orders;
create policy "orders_owner" on public.orders for all
  using (auth.uid() = user_id or auth.role() = 'service_role')
  with check (auth.uid() = user_id);
drop policy if exists "orders_insert_any" on public.orders;
create policy "orders_insert_any" on public.orders for insert
  with check (true);
drop policy if exists "orders_read_any_admin" on public.orders;
create policy "orders_read_any_admin" on public.orders for select using (true);

-- ============ gallery ============
create table if not exists public.gallery_items (
  id uuid primary key default gen_random_uuid(),
  image text not null,
  caption text,
  product_id text references public.products(id) on delete set null,
  created_at timestamptz default now()
);
alter table public.gallery_items enable row level security;
drop policy if exists "gallery_read" on public.gallery_items;
create policy "gallery_read" on public.gallery_items for select using (true);
drop policy if exists "gallery_write_auth" on public.gallery_items;
create policy "gallery_write_auth" on public.gallery_items for all
  to authenticated using (true) with check (true);

-- ============ reviews ============
create table if not exists public.reviews (
  id uuid primary key default gen_random_uuid(),
  product_id text references public.products(id) on delete cascade,
  user_id uuid references auth.users(id) on delete set null,
  user_name text,
  rating integer not null default 5,
  comment text,
  approved boolean default false,
  created_at timestamptz default now()
);
alter table public.reviews enable row level security;
drop policy if exists "reviews_read_approved" on public.reviews;
create policy "reviews_read_approved" on public.reviews for select using (approved = true);
drop policy if exists "reviews_insert_auth" on public.reviews;
create policy "reviews_insert_auth" on public.reviews for insert
  to authenticated with check (user_id = auth.uid());
drop policy if exists "reviews_write_admin" on public.reviews;
create policy "reviews_write_admin" on public.reviews for all
  to authenticated using (true) with check (true);

-- ============ app_settings (singleton row id='global') ============
create table if not exists public.app_settings (
  id text primary key,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz default now()
);
alter table public.app_settings enable row level security;
drop policy if exists "settings_read" on public.app_settings;
create policy "settings_read" on public.app_settings for select using (true);
drop policy if exists "settings_write_auth" on public.app_settings;
create policy "settings_write_auth" on public.app_settings for all
  to authenticated using (true) with check (true);

-- ============ Storage buckets ============
insert into storage.buckets (id, name, public) values
  ('product-images',      'product-images',      true),
  ('payment-screenshots', 'payment-screenshots', true),
  ('gallery',             'gallery',             true)
on conflict (id) do nothing;
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "types": ["node"],

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",

    /* Path mapping */
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    },

    /* Linting */
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src", "vite.config.ts"]
}
```

### `vite.config.ts`

```ts
import path from "path";
import { fileURLToPath } from "url";
import tailwindcss from "@tailwindcss/vite";
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";
import { viteSingleFile } from "vite-plugin-singlefile";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss(), viteSingleFile()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"),
    },
  },
});
```

