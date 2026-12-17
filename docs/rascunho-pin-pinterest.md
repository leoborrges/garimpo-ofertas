# Rascunho de Pin do Pinterest

Endpoint: `POST https://wtmoeplmvzycqdswhlam.supabase.co/functions/v1/generate-pin-draft`

Autenticação: JWT válido no cabeçalho Authorization e chave publicável no cabeçalho apikey.

Corpo:
```json
{ "offer_id": "UUID_DA_OFERTA" }
```

A função lê produto e oferta, prepara título, descrição, palavras-chave, destino afiliado e imagem cadastrada. Cria ou atualiza um rascunho em `pin_contents`.

Importante: não cria imagem, não valida preço, não publica no Pinterest. O status permanece `draft` até revisão e publicação autorizada.
