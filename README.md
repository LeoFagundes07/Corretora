# Site da corretora Anne Carvalho

Site de imóveis com catálogo, captação de contatos e painel administrativo, feito para uma corretora autônoma de Sorocaba e Votorantim.

## O que tem

- Catálogo de lançamentos, venda e locação, com filtros
- Favoritos, comparação de imóveis e simulador de financiamento
- Painel com cadastro de imóveis, contatos, visitas, depoimentos e construtoras
- Exportação dos contatos

## Tecnologias

- **Frontend:** React, TypeScript, Vite e Tailwind CSS
- **Backend:** Python, FastAPI e MongoDB

## Como rodar

O backend precisa de um MongoDB e destas variáveis de ambiente em `backend/.env`: `MONGO_URL`, `DB_NAME` e `APP_SECRET` (use uma chave longa e só sua).

```bash
cd backend
pip install -r requirements.txt
uvicorn server:app --port 8001 --reload
```

Em outro terminal:

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

O site abre em `http://localhost:3000`.

## Sobre o desenvolvimento

Projeto desenvolvido com apoio de ferramentas de inteligência artificial.
