# Entrada de ofertas — Garimpo de Ofertas

A Edge Function `ingest-offer` recebe um produto e, opcionalmente, uma oferta de afiliado e grava os dados no Supabase.

## Endpoint

`POST https://wtmoeplmvzycqdswhlam.supabase.co/functions/v1/ingest-offer`

A função exige JWT válido do projeto no cabeçalho `Authorization: Bearer <JWT>`. Não coloque a service-role key no navegador, no Pinterest ou em arquivos públicos.

## Corpo JSON

```json
{
  "store_slug": "amazon-brasil",
  "external_product_id": "B0XXXXXXXX",
  "title": "Nome do produto",
  "product_url": "https://www.amazon.com.br/dp/B0XXXXXXXX",
  "image_url": "https://exemplo.com/imagem.jpg",
  "brand": "Marca",
  "category": "Informática",
  "current_price": 499.90,
  "previous_price": 599.90,
  "availability": "in_stock",
  "affiliate_url": "https://www.amazon.com.br/dp/B0XXXXXXXX?tag=garimpotechla-20",
  "commission_rate": 5.0,
  "commission_amount": null
}
```

Campos obrigatórios: `store_slug` e `title`. Para Amazon, informe ASIN válido; para Mercado Livre e Shopee, `product_url` é obrigatório.
Lojas cadastradas: `amazon-brasil`, `mercado-livre`, `shopee-brasil`.

## Regras

- Atualiza o produto existente quando encontra o mesmo ID externo (ou URL, se não houver ID).
- Cria ou atualiza o produto na tabela `products`.
- Se receber `affiliate_url`, cria um registro em `offers` com status `pending`.
- Calcula o desconto somente quando o preço anterior é maior que o atual.
- Não busca preços sozinho nem confirma comissão. Os dados recebidos precisam ser conferidos na loja antes de publicar.
- A função usa a service-role key apenas no ambiente seguro do Supabase; ela não deve ser exposta ao cliente.

Estado: função implantada; teste ponta a ponta ainda pendente.
