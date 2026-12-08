# eFood — Exercício EBAC

Clone de app de delivery de restaurantes (estilo iFood), exercício do curso de Front-End da EBAC. Lista restaurantes, exibe perfil com cardápio, modal de produto, carrinho (sidebar) e checkout com validação de formulário (Formik + Yup), usando React Router e Redux Toolkit.

> **Atenção:** o app consome a API `https://fake-api-tau.vercel.app/api/efood/restaurantes`, que estava fora do ar (404) em 08/12/2026 — com a API indisponível, a tela inicial exibe "Erro: Falha ao carregar". Verificar/republicar a fake API antes de demonstrar o projeto.

## Tecnologias

- React 18 + TypeScript (Create React App)
- Redux Toolkit, React Router 7
- styled-components, Formik + Yup
- Testes: Testing Library / Jest

## Como rodar

```bash
npm install
npm start        # http://localhost:3000
npm run build    # build de produção
```

## Deploy

Ainda sem deploy público — subir na Vercel (`vercel --prod` ou importar o repositório no painel da Vercel).
