# Busca de produtos — Mercado Livre

Foi implantada a Edge Function `search-mercadolivre`.

## Endpoint

`POST https://wtmoeplmvzycqdswhlam.supabase.co/functions/v1/search-mercadolivre`

Requer JWT válido do projeto no cabeçalho `Authorization: Bearer <JWT>`.

## Exemplo de corpo

```json
{
  "query": "fone bluetooth",
  "limit": 20
}
```

- `query`: termo de busca (mínimo 2 caracteres).
- `limit`: quantidade de resultados, de 1 a 50 (padrão 20).

## O que faz

1. Consulta a busca de itens do site brasileiro MLB na API do Mercado Livre.
2. Normaliza título, ID, URL, imagem, categoria, preço atual e preço original.
3. Salva/atualiza os produtos na tabela `products` do Supabase.
4. Retorna os produtos encontrados e quantidade gravada.

## Limitações importantes

- Esta integração é apenas para descoberta e cadastro de produtos.
- O permalink retornado pelo Mercado Livre é um link comum, não um link de afiliado validado.
- Não publica Pins nem cria ofertas afiliadas.
- A função foi implantada, mas ainda precisa de teste autenticado de ponta a ponta. Se o Mercado Livre exigir autenticação para a busca, a resposta indicará o status retornado pela API.
