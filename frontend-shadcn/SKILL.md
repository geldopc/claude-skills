---
name: frontend-shadcn
description: >
  Gera a estrutura completa de um projeto frontend com Vite + React + TypeScript + shadcn/ui,
  com tema customizado fixo (Zinc, Space Grotesk + Outfit, dark/light toggle) e componentes base prontos.
  Use esta skill sempre que o usuário pedir para criar um novo projeto frontend, app React, scaffold,
  boilerplate, estrutura de pastas, ou qualquer variação de "começar um projeto do zero" com React.
  Também acione quando mencionar shadcn, Vite + React, ou pedir um projeto com identidade visual padronizada.
---

# Skill: Frontend Scaffold com shadcn/ui

Gera passo a passo completo para montar um projeto Vite + React + TypeScript com shadcn/ui,
tema Zinc, fontes Oxanium (headings) + Space Grotesk (corpo), e toggle dark/light mode.

## Stack

- **Framework**: Vite + React 18
- **Linguagem**: TypeScript
- **Estilização**: Tailwind CSS v4
- **Componentes**: shadcn/ui (estilo "luma")
- **Tema**: Zinc — light/dark com toggle
- **Fontes**: Oxanium (headings) + Space Grotesk (corpo) via `@fontsource-variable`
- **Roteamento**: React Router v7
- **Ícones**: @phosphor-icons/react
- **Lint/Format**: Biome

---

## Convenções obrigatórias

### Diretórios

- Nomes de diretórios em **snakeCase**
- Todo código fica em `src/`
- Nunca repetir o nome do diretório pai no nome do filho — ex: `providers/Theme`, não `providers/ThemeProvider`

| Tipo | Pasta |
|------|-------|
| Componentes | `src/components/` |
| Páginas | `src/pages/` |
| Estilos globais | `src/styles/` |
| Hooks | `src/hooks/` |
| Utilitários | `src/utils/` |
| Providers | `src/providers/` |
| Rotas | `src/routes/` |

### Componentes

- Cada componente fica em seu próprio diretório **CamelCase** com **apenas `index.tsx`**
- Sub-componentes seguem a mesma regra (subdiretório CamelCase com `index.tsx`)
- Nunca definir mais de um componente no mesmo arquivo — separar em sub-componentes
- Sempre exportar com `export function`, nunca `export default`
- Seguir **Atomic Design**:

| Nível | Pasta | Descrição |
|-------|-------|-----------|
| Atoms | `components/elements/` | Botão, Input, Badge… |
| Molecules | `components/widgets/` | DropdownMenu, Sheet… |
| Organisms | `components/modules/` | Navbar, Sidebar, Menu… |
| Layouts | `components/templates/` | AppLayout, LandingLayout… |

- Componentes shadcn baixados via CLI devem ser reorganizados seguindo essas mesmas regras

### Phosphor Icons

- Importar sempre com sufixo `Icon`: `import { MoonIcon, SunIcon } from "@phosphor-icons/react"`

### Comentários

- Não comentar código. Comentários só são aceitos em casos de extrema complexidade.

---

## Estrutura de pastas gerada

```
src/
├── components/
│   ├── elements/           ← atoms (Button, Card, Tooltip…)
│   │   ├── Button/
│   │   │   └── index.tsx
│   │   └── Card/
│   │       ├── index.tsx       ← Card + re-exports
│   │       ├── Header/
│   │       │   └── index.tsx
│   │       └── Title/
│   │           └── index.tsx
│   ├── widgets/            ← molecules (Sheet, DropdownMenu…)
│   │   └── DropdownMenu/
│   │       ├── index.tsx       ← DropdownMenu + re-exports
│   │       ├── Content/
│   │       │   └── index.tsx
│   │       └── Item/
│   │           └── index.tsx
│   ├── modules/            ← organisms (Navbar, Sidebar…)
│   │   └── Navbar/
│   │       └── index.tsx
│   └── templates/          ← layouts
│       └── AppLayout/
│           └── index.tsx
├── hooks/
│   └── Theme/              ← useTheme (sem "use" no nome do dir)
│       └── index.ts
├── pages/
│   └── Home/
│       └── index.tsx
├── providers/
│   └── Theme/              ← ThemeProvider (sem "Provider" no nome do dir)
│       └── index.tsx
├── routes/
│   └── index.tsx           ← Router component com createBrowserRouter
├── utils/
│   └── css.ts              ← cn() helper
├── index.css
├── App.tsx
└── main.tsx
biome.json
vite.config.ts
```

---

## Passo a passo

### 1. Criar o projeto com o preset shadcn

```bash
npx shadcn@latest init --preset b1wXWUssyo --template vite --pointer
```

Entre na pasta e remova o ESLint (o projeto usa Biome):

```bash
cd <nome-do-projeto>
npm remove eslint @eslint/js eslint-plugin-react-hooks eslint-plugin-react-refresh typescript-eslint globals prettier prettier-plugin-tailwindcss
rm eslint.config.js
npm install
```

### 2. Instalar dependências extras

```bash
npm install react-router-dom @phosphor-icons/react @fontsource-variable/oxanium @fontsource-variable/space-grotesk
npm install -D @types/node @biomejs/biome
```

Adicione componentes shadcn base:

```bash
npx shadcn@latest add button card dropdown-menu separator sheet tooltip
```

### 3. Reorganizar componentes shadcn

O CLI do shadcn gera arquivos planos em `components/ui/`. Após o download, mover cada componente para a estrutura correta:

- `components/ui/button.tsx` → `components/elements/Button/index.tsx`
- `components/ui/card.tsx` → `components/elements/Card/index.tsx` + sub-componentes em `Card/Header/`, `Card/Title/`, etc.
- `components/ui/tooltip.tsx` → `components/elements/Tooltip/index.tsx` + sub-componentes em `Tooltip/Trigger/`, `Tooltip/Content/`
- `components/ui/sheet.tsx` → `components/widgets/Sheet/index.tsx` + sub-componentes
- `components/ui/dropdown-menu.tsx` → `components/widgets/DropdownMenu/index.tsx` + sub-componentes

Cada sub-componente de um shadcn composto (ex: `CardHeader`, `SheetContent`) ganha seu próprio diretório sem repetir o prefixo do pai.

### 4. Configurar path aliases no vite.config.ts

```ts
import path from "path";
import tailwindcss from "@tailwindcss/vite";
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
      "@elements": path.resolve(__dirname, "./src/components/elements"),
      "@widgets": path.resolve(__dirname, "./src/components/widgets"),
      "@modules": path.resolve(__dirname, "./src/components/modules"),
      "@templates": path.resolve(__dirname, "./src/components/templates"),
      "@pages": path.resolve(__dirname, "./src/pages"),
      "@utils": path.resolve(__dirname, "./src/utils"),
      "@hooks": path.resolve(__dirname, "./src/hooks"),
    },
  },
});
```

Espelhar os mesmos aliases no `tsconfig.app.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@elements/*": ["./src/components/elements/*"],
      "@widgets/*": ["./src/components/widgets/*"],
      "@modules/*": ["./src/components/modules/*"],
      "@templates/*": ["./src/components/templates/*"],
      "@pages/*": ["./src/pages/*"],
      "@utils/*": ["./src/utils/*"],
      "@hooks/*": ["./src/hooks/*"]
    }
  }
}
```

### 5. Criar utils/css.ts

```ts
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Importar sempre como `from "@utils/css"`.

### 6. Criar providers/Theme

`src/providers/Theme/index.tsx` — contém o `ThemeProvider` e exporta o `ThemeProviderContext` para o hook consumir:

```tsx
import * as React from "react";

type Theme = "dark" | "light" | "system";

type ThemeProviderProps = {
  children: React.ReactNode;
  defaultTheme?: Theme;
  storageKey?: string;
  disableTransitionOnChange?: boolean;
};

type ThemeProviderState = {
  theme: Theme;
  setTheme: (theme: Theme) => void;
};

export const ThemeProviderContext = React.createContext<ThemeProviderState | undefined>(undefined);

export function ThemeProvider({
  children,
  defaultTheme = "system",
  storageKey = "theme",
  ...props
}: ThemeProviderProps) {
  // ... implementação completa com localStorage, matchMedia e keyboard shortcut "D"
}
```

### 7. Criar hooks/Theme

`src/hooks/Theme/index.ts` — importa o context do provider:

```ts
import * as React from "react";
import { ThemeProviderContext } from "@/providers/Theme";

export const useTheme = () => {
  const context = React.useContext(ThemeProviderContext);
  if (context === undefined) throw new Error("useTheme must be used within a ThemeProvider");
  return context;
};
```

### 8. Criar routes/index.tsx

```tsx
import { Home } from "@pages/Home";
import { AppLayout } from "@templates/AppLayout";
import { createBrowserRouter, RouterProvider } from "react-router-dom";

const router = createBrowserRouter([
  {
    path: "/",
    element: <AppLayout />,
    children: [{ index: true, element: <Home /> }],
  },
]);

export function Router() {
  return <RouterProvider router={router} />;
}
```

### 9. Criar templates/AppLayout

```tsx
import { Outlet } from "react-router-dom";
import { TooltipProvider } from "@/providers/Tooltip";

export function AppLayout() {
  return (
    <TooltipProvider>
      <div className="flex h-screen overflow-hidden bg-background">
        <Outlet />
      </div>
    </TooltipProvider>
  );
}
```

> `TooltipProvider` segue o mesmo padrão: `providers/Tooltip/index.tsx`

### 10. Atualizar main.tsx

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import { ThemeProvider } from "@/providers/Theme";

import "./index.css";
import App from "./App.tsx";

const rootElement = document.getElementById("root");
if (!rootElement) throw new Error("Root element not found");

createRoot(rootElement).render(
  <StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </StrictMode>
);
```

### 11. App.tsx

```tsx
import { Router } from "@/routes";

export default function App() {
  return <Router />;
}
```

### 12. Configurar Biome

```bash
npx @biomejs/biome init
```

Configuração recomendada para `biome.json`:

```json
{
  "$schema": "https://biomejs.dev/schemas/2.4.15/schema.json",
  "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true },
  "files": { "ignoreUnknown": false, "includes": ["**", "!**/node_modules", "!**/dist"] },
  "formatter": { "enabled": true, "indentStyle": "space", "indentWidth": 2, "lineWidth": 100 },
  "assist": { "actions": { "source": { "organizeImports": "on" } } },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "a11y": { "useAltText": "warn" }
    }
  },
  "css": { "parser": { "tailwindDirectives": true } },
  "javascript": {
    "formatter": { "quoteStyle": "double", "trailingCommas": "es5", "semicolons": "always" }
  }
}
```

Scripts em `package.json`:

```json
{
  "scripts": {
    "lint": "biome lint ./src",
    "format": "biome format ./src --write",
    "check": "biome check ./src --write"
  }
}
```

### 13. Rodar o projeto

```bash
npm run dev
```

---

## Adicionando novos componentes shadcn

```bash
npx shadcn@latest add <nome>
```

Após o download, mover de `components/ui/` para a pasta correta conforme o nível atômico e separar sub-componentes em seus próprios diretórios.

## Adicionando novas páginas

1. Criar `src/pages/NomeDaPagina/index.tsx`
2. Adicionar a rota em `src/routes/index.tsx`
3. Adicionar o link de navegação no módulo de menu/sidebar correspondente

## Adicionando novos providers

1. Criar `src/providers/NomeDoContexto/index.tsx` — exporta o context e o Provider
2. Criar `src/hooks/NomeDoContexto/index.ts` — importa o context e exporta o hook
3. Envolver na árvore de providers em `main.tsx` ou no layout correspondente
