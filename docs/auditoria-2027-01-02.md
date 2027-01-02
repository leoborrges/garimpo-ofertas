# Auditoria operacional — 02/01/2027

## Estado confirmado

Projeto Supabase ativo: `garimpo-ofertas-br` (`wtmoeplmvzycqdswhlam`).
Repositório: `leoborrges/garimpo-ofertas`, branch `main`.

Consulta direta a `public.product_research_candidates`:
- 25 candidatos após o upsert do Moto G86 nesta execução.
- 15 registros com `product_url` preenchida.
- 0 registros com `image_url` preenchida.
- 0 com `verified_price`.
- 0 com `affiliate_url`.
- 0 com `availability = 'available'`.
- O Moto G86 5G 256GB Grafite foi inserido com `research_status = 'needs_affiliate_check'`; preço e avaliação ficaram em campos de observação, sem promover para preço verificado.
- O Moto G56 já existia e não foi duplicado.

Tabelas comerciais:
- `offers`: 0 registros.
- `pin_contents`: 0 registros.
- `performance_events`: consulta de eventos retorna 0.

## Pesquisa pública

Página individual oficial da Vivo para Motorola Moto G86 5G 256GB Grafite:
https://store.vivo.com.br/smartphone-motorola-moto-g86-5g-256gb-grafite-8-16gb-ram-tela-6-7-cam-traseira-50-8mp-frontal-32mp/p/TGMO5565

Observado em 02/01/2027:
- Preço anunciado: R$ 2.299,00 (de R$ 2.499,00).
- Parcelamento anunciado: até 12x de R$ 191,58 sem juros.
- Avaliação apresentada: 5,0/5 com 4 avaliações.
- Modelo XT2527-1; EAN 7892597355631.
- A página solicita CEP para prazo/entrega; estoque não foi marcado como confirmado.
- Não foi capturada URL direta de imagem individual verificável.
- Não há link afiliado ou comissão comprovados.

## Painel administrativo

Commit `db35a6529be79711bf81980dcdf0897e737ba9bb` adiciona a cada cartão de candidato a lista dos bloqueios comerciais derivados dos campos existentes: URL individual, imagem, preço verificado, disponibilidade, link afiliado, verificação do link, comissão e data de verificação do produto.

A alteração não aprova candidatos, não escreve no banco e não publica Pins. O diagnóstico é somente informativo.

## Segurança e políticas

Consulta a `pg_policies` confirmou políticas `garimpo_admin_all` para `authenticated` nas tabelas `product_research_candidates`, `offers` e `pin_contents`. Nenhuma política foi alterada.

## Pinterest

Documentação oficial consultada em 02/01/2027:
- Trial Access cria Pins e boards visíveis somente ao criador.
- Para criar boards e Pins em nome do usuário, a documentação indica `boards:read`, `boards:write`, `pins:read` e `pins:write`.
- Não foi confirmada nesta execução a existência de Standard Access, token válido, scopes concedidos ou board autorizado para este projeto.

Fontes:
- https://developers.pinterest.com/docs/key-concepts/access-tiers/
- https://developers.pinterest.com/docs/work-with-organic-content-and-users/create-boards-and-pins/
- https://developers.pinterest.com/docs/getting-started/set-up-authentication-and-authorization/

## Bloqueios atuais

- Amazon Creators API/PA API: acesso operacional e elegibilidade não confirmados nesta execução.
- Mercado Livre: nenhum link individual de afiliado confirmado por ferramenta oficial nesta execução.
- Shopee: método oficial e credenciais autorizadas não confirmados.
- Pinterest: Standard Access, token com os quatro scopes e board autorizado não confirmados.
- Sem eventos de clique, venda ou comissão registrados; não há métricas comerciais para reportar.

## Próximo trabalho

1. Recuperar imagens apenas de URLs de imagem oficiais verificáveis e respeitando permissões de uso.
2. Auditar os 10 candidatos sem URL individual e os candidatos com fonte de ranking em vez de página de produto.
3. Testar a nova apresentação dos bloqueios no painel e acompanhar o workflow de publicação.
4. Manter todos os candidatos pendentes até haver evidência comercial e autorização administrativa.
