# Geração de links de afiliado da Amazon

## Função implantada

Endpoint: `POST https://wtmoeplmvzycqdswhlam.supabase.co/functions/v1/generate-amazon-link`

Autenticação: exige JWT válido no cabeçalho `Authorization: Bearer <access_token>` e a chave publicável no cabeçalho `apikey`.

## Corpo

```json
{
  "asin": "B09B8VGCR8"
}
```

## Comportamento

- Valida se o ASIN tem 10 caracteres alfanuméricos.
- Busca o identificador ativo da Amazon cadastrado em `affiliate_profiles`.
- Monta a URL `https://www.amazon.com.br/dp/{ASIN}?tag={tracking_id}`.
- Não consulta preço, estoque, comissão ou disponibilidade do produto.
- Não garante atribuição de comissão; confirme o link no painel da Amazon antes de publicar.

## Estado

Implantada no Supabase. Ainda não testada ponta a ponta.
