# Calculadora RPA — Deploy no Vercel

## Como publicar em 3 passos

### Opção A: Via GitHub (recomendado)

1. **Suba o projeto para o GitHub**
   ```bash
   git init
   git add .
   git commit -m "feat: calculadora RPA 2026"
   git remote add origin https://github.com/SEU_USUARIO/calculadora-rpa.git
   git push -u origin main
   ```

2. **Importe no Vercel**
   - Acesse [vercel.com/new](https://vercel.com/new)
   - Clique em "Import Git Repository"
   - Selecione o repositório `calculadora-rpa`
   - As configurações de build já estão no `vercel.json` — clique em **Deploy**

3. **Pronto!** O Vercel vai:
   - Rodar `npm run build`
   - Servir o frontend de `dist/client/`
   - Usar `api/server.js` para SSR

---

### Opção B: Deploy direto via CLI

```bash
npm install -g vercel
vercel --prod
```

---

## Estrutura do projeto

```
calculadora-rpa/
├── api/
│   └── server.js       ← Adaptador Vercel (SSR)
├── src/
│   ├── routes/
│   │   └── index.tsx   ← Página principal da calculadora
│   ├── lib/
│   │   ├── rpa-calculator.ts  ← Lógica de INSS, IRRF, ISS
│   │   └── pdf-generator.ts   ← Export PDF e CSV
│   └── components/ui/  ← Componentes shadcn/ui
├── vercel.json          ← Configuração de deploy
└── vite.config.ts       ← Build config (TanStack Start)
```

## Variáveis de ambiente

Nenhuma variável de ambiente é necessária — o app é 100% client-side para os cálculos.

## Tecnologias

- **TanStack Start** + React 19
- **Tailwind CSS v4**
- **shadcn/ui**
- **jsPDF** (geração de PDF no browser)
- Tabelas INSS/IRRF atualizadas para **2026**
