# Mente em Expansão — Streetwear

Loja Hemparia de demonstração com catálogo, carrinho, login e fluxo de checkout.

- **Demonstração publicada:** https://streetwear-store-mu.vercel.app/
- **Stack:** React 18, Vite, React Router, Firebase Authentication, Firestore, Firebase Storage e lucide-react.

## Funcionalidades

- Catálogo local das coleções Hemparia e Raposo.
- Carrinho e produtos persistidos no `localStorage` do navegador.
- Login e cadastro por e-mail/senha ou Google com Firebase Authentication.
- Checkout que grava pedidos no Firestore quando o Firebase está configurado; sem configuração, grava apenas no navegador.
- Painel `/admin` para editar produtos e enviar imagens para o Firebase Storage.

## Executar localmente

Requer Node.js e npm.

```powershell
npm install
Copy-Item .env.example .env.local
npm run dev
```

No macOS/Linux, use `cp .env.example .env.local`. Preencha as variáveis Firebase no `.env.local`; os valores `VITE_*` são incluídos no JavaScript público e não podem conter chaves privadas. Use `npm run build` para gerar a versão de produção.

## Segurança e limites

O bloqueio do painel `/admin` usa uma senha validada no navegador e uma marca em `sessionStorage`; não é autorização real. O painel também usa autenticação anônima para enviar imagens. O repositório não contém regras Firebase que comprovem autorização adequada para os uploads e operações administrativas.

Este projeto é demonstrativo: não use dados reais de clientes, pedidos ou contas administrativas. Antes de uso real, implemente autorização no servidor, regras restritivas de Firestore e Storage, e valide o fluxo de pedidos. Não há gateway de pagamento online confirmado no checkout.
