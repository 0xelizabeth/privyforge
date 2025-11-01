# 🔐 PrivyForge

**Rapid FHE DApp Development Platform**

> Visual Builder • Production-Ready Templates • Zero Config

[![Lovable](https://img.shields.io/badge/built_with-Lovable-ff69b4)](https://lovable.dev)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

---

## 🌟 Overview

**PrivyForge** is a rapid development platform for creating privacy-first decentralized applications using Zama's Fully Homomorphic Encryption technology.

### Tech Stack

```yaml
Frontend:
  - Vite: Ultra-fast build tool
  - TypeScript: Type safety
  - React 18: Modern UI framework
  - shadcn-ui: Beautiful components
  - Tailwind CSS: Utility-first styling

Privacy:
  - Zama FHEVM integration
  - Encrypted smart contract templates
  - FHE operation helpers
```

## 🚀 Quick Start

### Prerequisites

```bash
Node.js >= 18.0.0
npm >= 9.0.0
```

### Installation

```bash
# Clone
git clone [YOUR_REPO_URL]
cd PrivyForge

# Install
npm install

# Develop
npm run dev
```

Visit: http://localhost:5173

## 🎨 Features

### Rapid Prototyping

- ⚡ **Hot Module Replacement**: Instant updates
- 🎨 **Component Library**: Pre-built UI components
- 🔐 **FHE Templates**: Privacy-first smart contracts
- 📱 **Responsive**: Mobile-first design

### Developer Experience

```typescript
// Example: Privacy-preserving counter
import { useFHEVM } from './hooks/useFHEVM';

function PrivateCounter() {
  const { encrypt, decrypt } = useFHEVM();
  
  const incrementPrivate = async () => {
    const encrypted = await encrypt(1);
    await contract.increment(encrypted);
  };
  
  return <button onClick={incrementPrivate}>+1 (Private)</button>;
}
```

## 📦 Project Structure

```
PrivyForge/
├── src/
│   ├── components/    # React components
│   ├── hooks/         # Custom hooks
│   ├── lib/           # Utilities
│   └── pages/         # App pages
├── public/            # Static assets
└── package.json       # Dependencies
```

## 🔨 Development

### Available Scripts

```bash
npm run dev      # Start dev server
npm run build    # Production build
npm run preview  # Preview production
npm run lint     # Code linting
```

### Component Development

```tsx
// src/components/PrivateInput.tsx
import { Input } from '@/components/ui/input';

export function PrivateInput() {
  return (
    <div>
      <Input type="text" placeholder="Encrypted input..." />
    </div>
  );
}
```

## 🌐 Deployment

### Using Lovable

1. Open [Lovable Project](https://lovable.dev/projects/bb1ea279-47e6-4fb2-8c6c-76e6d7dd7805)
2. Click **Share → Publish**
3. Done! Your app is live

### Manual Deployment

```bash
npm run build
# Deploy 'dist' folder to:
# - Vercel
# - Netlify
# - GitHub Pages
```

## 🔗 Custom Domain

Navigate to **Project > Settings > Domains** in Lovable and click **Connect Domain**.

See: [Custom Domain Guide](https://docs.lovable.dev/tips-tricks/custom-domain)

## 🎯 Use Cases

- 🗳️ **Private Voting Systems**
- 💰 **Confidential Transactions**
- 📊 **Encrypted Analytics**
- 🎮 **Privacy-First Gaming**

## 🤝 Contributing

1. Fork repository
2. Create branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m "Add feature"`
4. Push: `git push origin feature/my-feature`
5. Submit PR

## 📄 License

MIT License - see [LICENSE](LICENSE)

## 🔗 Links

- 🌐 [Lovable Platform](https://lovable.dev)
- 📘 [Zama Documentation](https://docs.zama.ai)
- 💬 [Discord Community](#)

---

<div align="center">

**🔐 PrivyForge**

*Build privacy-first DApps in minutes*

Made with Lovable + Zama FHE

</div>
