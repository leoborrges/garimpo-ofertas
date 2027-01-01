# Auditoria operacional — 01/01/2027

## Estado confirmado

Projeto Supabase ativo: `garimpo-ofertas-br` (`wtmoeplmvzycqdswhlam`, região `sa-east-1`).

Consulta somente leitura em `public`:

| Indicador | Resultado |
|---|---:|
| Candidatos | 23 |
| `needs_affiliate_check` | 23 |
| Com `product_url` | 13 |
| Com `image_url` | 0 |
| Com `verified_price` | 0 |
| Com `availability='available'` | 0 |
| Com `affiliate_url` | 0 |
| Com `product_verified_at` | 0 |
| Com `affiliate_verified_at` | 0 |
| Ofertas | 0 |
| Pins | 0 |
| Eventos | 0 |

A chave única de pesquisa continua sendo `(source_name, source_url, product_title)`. O schema expõe `source_url` e `product_url` como campos distintos; portanto, a contagem de URLs acima refere-se especificamente a `product_url`. Não inferir esgotamento a partir de ausência de preço ou data de pesquisa.

## Infraestrutura

- `product_research_candidates`, `products`, `offers`, `pin_contents` e `performance_events` estão com RLS habilitado, conforme inspeção de schema.
- O projeto secundário `garimpo-ofertas` está INACTIVE; o projeto de produção `garimpo-ofertas-br` está ACTIVE_HEALTHY.
- O repositório principal ainda contém em `docs/status-operacional.md` um resumo de 17/12 com 11 candidatos. Esse documento está desatualizado em relação ao banco atual. Este adendo registra a fotografia de 01/01 sem reescrever o histórico anterior.
- Não foi feita alteração de dados nesta auditoria.

## Pinterest — requisitos oficiais atuais consultados em 01/01/2027

A documentação oficial informa que Pins e boards criados em Trial Access ficam visíveis apenas ao criador. Para criação via API, a documentação de Create Pin lista os escopos `boards:read`, `boards:write`, `pins:read` e `pins:write`. Standard Access é necessário para o uso de produção com visibilidade pública; a aprovação requer Trial já aprovado e demonstração em vídeo do fluxo OAuth e de uma ação via API.

Fontes:
- https://developers.pinterest.com/docs/key-concepts/access-tiers/
- https://developer.pinterest.com/docs/api/v5/pins-create/
- https://developer.pinterest.com/docs/work-with-organic-content-and-users/create-boards-and-pins/

Nenhum token, nível Standard, escopos concedidos ou board autorizado foi comprovado nesta auditoria. Nenhum Pin foi publicado.

## Próxima prioridade técnica

1. Corrigir a defasagem do resumo operacional principal após revisar os adendos históricos.
2. No painel, distinguir `source_url` de `product_url` e exibir bloqueios comerciais por campo sem marcar disponibilidade inferida.
3. Recuperar imagens apenas de páginas individuais acessíveis e com URL de imagem legítima.
4. Não gerar oferta ou Pin até haver preço/disponibilidade e link afiliado comprovados por fonte oficial.
5. Não contar ausência de eventos como zero vendas: significa apenas que a tabela de eventos está vazia.

## Limitações desta execução

Não foram consultados painéis autenticados da Amazon, Mercado Livre, Shopee ou Pinterest. Nenhuma comissão, link afiliado ou autorização foi validada. Não houve deploy de aplicação nem publicação comercial.


## Atualização da pesquisa — 01/01/2027

Após a fotografia inicial, foi consultada uma página individual da loja oficial Vivo e inserido por upsert um candidato novo:

- Produto: Smartphone Motorola Moto G56 5G 256GB Cinza, 8GB RAM, tela 6,7".
- URL individual: https://store.vivo.com.br/smartphone-motorola-moto-g56-5g-256gb-cinza-8gb-ram-tela-6-7-cam-traseira-50mp-8mp-frontal-32mp/p/TGMO501C
- Preço observado: R$ 1.799,00 (de R$ 1.999,00), até 12x de R$ 149,91 sem juros.
- Avaliação exibida: 5,0/5, uma avaliação; comentário datado de 06/08/2025.
- Vendedor/fonte: Loja Vivo oficial.
- Identificadores de produto na página: Motorola XT2529-1; EAN 7892597355488.
- A página solicita CEP para informar prazo/entrega. Disponibilidade não foi confirmada.
- Imagem direta não foi recuperada nesta pesquisa.
- Nenhum link afiliado ou comissão foi comprovado.
- Registro Supabase: `88685bf8-5921-46bd-9cee-800ed9d60178`, status preservado como `needs_affiliate_check`.
- `observed_price` e sinais observados foram registrados; `verified_price`, `availability`, `affiliate_url` e campos de verificação permaneceram sem preenchimento.

A contagem de candidatos passa a 24; os demais indicadores comerciais permanecem sem evidência até nova consulta.
