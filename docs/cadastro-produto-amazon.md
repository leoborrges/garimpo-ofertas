# Cadastro de produto Amazon

## Função implantada

`POST https://wtmoeplmvzycqdswhlam.supabase.co/functions/v1/save-amazon-product`

Exige JWT válido em `Authorization: Bearer <access_token>` e chave publicável em `apikey`.

## Exemplo de corpo

```json
{
  "asin": "B09B8VGCR8",
  "title": "Título conferido do produto",
  "current_price": 299.90,
  "previous_price": 349.90,
  "image_url": "https://...",
  "brand": "Marca",
  "category": "Eletrônicos"
}
```

ASIN e título são obrigatórios. Preço, preço anterior, imagem, marca e categoria são opcionais e devem ser informados somente quando conferidos na fonte.

## O que faz

- Busca o perfil ativo de afiliado Amazon no banco.
- Monta o link com o tracking ID cadastrado.
- Insere ou atualiza o produto pelo ASIN.
- Cria uma oferta com status `pending_review`.

## Limitações

- Não consulta a Amazon automaticamente.
- Não confirma preço, estoque, comissão ou atribuição.
- A oferta fica pendente de revisão e não deve ser publicada sem conferência.

Estado: função implantada; teste ponta a ponta pendente.
