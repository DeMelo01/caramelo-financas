# Caramelo Finanças

Organizador financeiro do canal **Sempre no Azul**. Site estático, sem build e sem banco de dados.

- `/` → página de vendas (`index.html`)
- `/app/` → o app (PWA: dá pra adicionar à tela inicial e funciona sem internet)
- Os dados de cada pessoa ficam salvos só no navegador dela (localStorage). Tem backup por copiar e colar em Ajustes.

## Antes de vender

Em `index.html`, no fim do arquivo, troque:

```js
const LINK_CHECKOUT = "https://pay.kiwify.com.br/SEU-LINK-AQUI";
const PRECO = "27";
```

## Publicar na Vercel

1. vercel.com → Add New → Project → importe este repositório.
2. Framework Preset: **Other**. Não precisa de build command nem output directory.
3. Deploy. Depois, em Settings → Domains, dá pra colocar um domínio próprio.

Obs.: o plano Hobby (grátis) da Vercel é só para uso não comercial. Se as vendas crescerem, passe para o Pro ou mova o mesmo repositório para Netlify ou Cloudflare Pages (funciona igual, é só importar).

## Entrega na Kiwify

No produto da Kiwify, em "Entrega", use o link `https://SEU-DOMINIO/app/` e anexe a planilha bônus. O link do app não aparece no Google (`noindex`), mas quem tiver o link consegue abrir. A versão 2 pode ter login para fechar isso.
