# RESPIRA+ — E-commerce (Front-end)

Projeto inicial Next.js + Tailwind para a marca **RESPIRA+** (CPAP, máscaras e acessórios).

## Features
- Layout moderno, 100% responsivo
- Catálogo com busca e filtro por categoria
- Carrinho simples no estado (subtotal)
- Seções: Hero, Benefícios, Categorias, Produtos, Sobre, Suporte/Contato
- Logo SVG embutida
- Ponto de integração para checkout (PIX/cartão/boleto) via gateway (Mercado Pago, Pagar.me, Stripe)

## Stack
- Next.js 14 (pasta `src/pages`)
- React 18
- Tailwind CSS 3
- TypeScript

## Como rodar local
```bash
npm install
npm run dev
# abra http://localhost:3000
```

## Deploy rápido (Vercel)
1. Faça login em https://vercel.com
2. **New Project** → importe este repositório do GitHub
3. Framework detectado: Next.js
4. Deploy. Pronto.

## Estrutura
```
src/
  pages/
    _app.tsx
    index.tsx
  components/
    Logo.tsx
  styles/
    globals.css
public/
  favicon.ico
tailwind.config.ts
postcss.config.js
next.config.mjs
tsconfig.json
package.json
README.md
```

## Integração de Pagamento
- Substitua os `alert()` nos botões de checkout por chamadas ao seu backend.
- Backends comuns: Next API routes, serverless functions (Vercel), ou servidor próprio.
- Gateways indicados no Brasil: Mercado Pago, Pagar.me, Iugu, Stripe.

## Licença
Você pode usar, editar e publicar este projeto para sua marca **RESPIRA+**.
