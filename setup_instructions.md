# React Project Setup Instructions

Your codebase is currently using a Vanilla HTML/JS structure. To use the provided `EtherealShadow` React component, you would need to set up a modern React environment.

## 1. Initialize a Next.js Project
The easiest way to get started with React, Tailwind, and TypeScript is using Next.js:

```bash
npx create-next-app@latest my-neumeric-site --typescript --tailwind --eslint
```
*Choose "Yes" for App Router and "Yes" for Tailwind CSS during setup.*

## 2. Initialize shadcn/ui
Once your project is created, initialize shadcn:

```bash
npx shadcn-ui@latest init
```

### Why `/components/ui`?
The default path for shadcn components is `/components/ui`. It is important to keep this structure because:
- **Consistency**: It follows the industry standard for shared UI primitives.
- **CLI Integration**: The shadcn CLI automatically installs new components into this folder.
- **Clean Architecture**: It separates low-level UI components (buttons, inputs) from high-level page features.

## 3. Install Dependencies
The `EtherealShadow` component requires `framer-motion`:

```bash
npm install framer-motion
```

## 4. Integrate the Component
I have already created the file for you at `components/ui/etheral-shadow.tsx`. You can now import it into any page:

```tsx
import { EtherealShadow } from "@/components/ui/etheral-shadow";

export default function Home() {
  return (
    <main className="h-screen w-full">
      <EtherealShadow 
        color="rgba(128, 128, 128, 1)"
        animation={{ scale: 100, speed: 90 }}
        noise={{ opacity: 1, scale: 1.2 }}
        sizing="fill"
      />
    </main>
  );
}
```
