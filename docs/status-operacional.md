# Garimpo de Ofertas — estado operacional

Última auditoria: 17/12/2026 (revisão complementar). Este documento é a referência consolidada do estado conhecido do projeto. Distingue implementação, implantação, testes e dependências externas.

## Resumo executivo

- Infraestrutura Supabase e repositório GitHub ativos.
- Há 11 candidatos de pesquisa no banco; todos seguem como `needs_affiliate_check`.
- Ainda não há produtos comerciais, ofertas, Pins nem eventos de desempenho registrados.
- As Edge Functions estão implantadas, mas a operação completa não foi validada ponta a ponta.
- A rotina diária do ChatGPT está configurada para 08:00 (America/Sao_Paulo). Na consulta de 17/12/2026, não havia execução registrada.
- A publicação automática depende de aprovações, credenciais e integrações oficiais ainda não confirmadas.

## Infraestrutura e dados

- Supabase: projeto ativo, região São Paulo (`sa-east-1`).
- Repositório: https://github.com/leoborrges/garimpo-ofertas
- Site: https://leoborrges.github.io/garimpo-ofertas/
- Painel: https://leoborrges.github.io/garimpo-ofertas/admin.html

Tabelas públicas com RLS habilitado:
`stores`, `affiliate_profiles`, `products`, `offers`, `pin_contents`, `performance_events` e `product_research_candidates`.

### Contagem confirmada no banco em 17/12/2026

| Registro | Quantidade |
|---|---:|
| Candidatos de pesquisa | 11 |
| Candidatos `needs_affiliate_check` | 11 |
| Produtos | 0 |
| Ofertas | 0 |
| Pins | 0 |
| Eventos de desempenho | 0 |

Os 11 candidatos seguem sem link afiliado e validação comercial registrados. Preço, avaliação e volume observados em páginas públicas são apenas sinais de pesquisa; não comprovam preço atual, estoque, comissão ou validade de link afiliado.

#### Pesquisa manual executada em 17/12/2026\n\n- Foi pesquisada uma página pública de produto no Mercado Livre e incluído um novo candidato: Logitech M170 branco.\n- Dados observados na página: R$ 50,19 no Pix, nota 4,9, 13.541 opiniões e indicação de mais de 10 mil vendidos. Esses dados são observações da página, não validação de afiliado.\n- O registro foi gravado no Supabase como `needs_affiliate_check`, sem link afiliado, comissão ou preço comercial verificado.\n- A pesquisa também encontrou referências recentes ao Redmi Buds 6 Play, mas eram páginas comparadoras/monitoras; não foram usadas para marcar preço oficial nem criar nova oferta.\n\n## Acesso e segurança do banco

- As sete tabelas têm a política `garimpo_admin_all` para `authenticated`, condicionada à função de autorização administrativa.
- Grants SELECT/INSERT/UPDATE/DELETE estão concedidos a `authenticated`; grants não substituem RLS.
- A consulta de grants não encontrou privilégios diretos para `anon` nas tabelas operacionais.
- O bucket Storage `pin-creatives` permite leitura pública e gravação/alteração/exclusão somente pelo administrador autenticado.
- O alerta de segurança remanescente é a proteção contra senhas vazadas desativada no Supabase Auth: https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection

### Ajuste de desempenho aplicado em 17/12/2026

- O linter apontou dois índices UNIQUE idênticos em `product_research_candidates`, ambos sobre `(source_name, source_url, product_title)`.
- Foi removido o índice redundante `product_research_candidates_source_product_uidx`; foi preservado `product_research_candidates_source_page_product_key`.
- A consulta posterior confirmou que resta apenas um índice UNIQUE com essa definição.
- Após a correção, a auditoria do Supabase não apontou mais o alerta de índice duplicado. O alerta de proteção contra senhas vazadas continua ativo.

## Edge Functions implantadas

Consulta de implantação em 17/12/2026:

| Função | Versão | JWT | O que faz / limite conhecido |
|---|---:|---|---|
| `garimpo-site` | 2 | Não | Endpoint público do site; não representa fluxo de afiliados completo. |
| `ingest-offer` | 6 | Sim | Recebe dados de oferta; não pesquisa nem comprova dados por conta própria. |
| `search-mercadolivre` | 2 | Sim | Acesso restrito ao administrador; não infere estoque a partir de `available_quantity`. A consulta upstream ainda pode retornar HTTP 403. |
| `mercadolivre-oauth-callback` | 1 | Não | Placeholder; ainda não troca código OAuth por token. |
| `generate-amazon-link` | 2 | Sim | Agora exige JWT válido e claim `app_metadata.garimpo_admin=true`; monta URL com ASIN e tracking ID, sem consultar catálogo, preço ou comissão. |
| `save-amazon-product` | 5 | Sim | Salva dados fornecidos; não consulta catálogo automaticamente. |
| `generate-pin-draft` | 4 | Sim | Prepara rascunho a partir de oferta verificada; não publica no Pinterest. Em 17/12, foi corrigida a extração do token Bearer no código. |
| `approve-candidate` | 2 | Sim | Valida os campos comerciais exigidos e cria produto/oferta; não descobre nem confirma os dados sozinho. |

As funções administrativas exigem sessão/JWT e verificações de autorização conforme sua implementação. Em 17/12, `generate-amazon-link` recebeu também checagem explícita do claim administrativo; `search-mercadolivre` passou a exigir o mesmo claim. Estarem ativas não significa que o fluxo ponta a ponta foi testado.

### Correção adicional de autenticação em 17/12/2026

- A auditoria do código encontrou a mesma duplicação de escape no regex de leitura do cabeçalho Bearer em `ingest-offer` e `save-amazon-product`.
- As duas funções foram corrigidas e redeployadas: `ingest-offer` v6 e `save-amazon-product` v5.
- A consulta posterior ao código implantado confirmou `Bearer\\s+` corretamente escrito como regex.
- As funções continuam com `verify_jwt=true`. O teste ponta a ponta com sessão administrativa não foi realizado; a correção foi confirmada por inspeção do código implantado.

## Painel administrativo

- O painel foi simplificado para acompanhamento da fila e dos registros existentes.
- Não deve exigir que o usuário preencha manualmente preço, comissão, disponibilidade ou links.
- O painel autentica o administrador, exibe contadores e fila de candidatos. Foi adicionada interface para registrar dados comerciais confirmados, chamar `approve-candidate`, gerar rascunho via `generate-pin-draft` e criar arte PNG no navegador/Storage. O fluxo depende de dados comerciais reais e ainda precisa de teste com sessão administrativa e oferta válida.
- Login depende da conta administrativa do Supabase e de um JWT atualizado com o claim administrativo.
- O painel não deve ser tratado como sistema de publicação automática.
- Auditoria do código em 17/12: o HTML usa uma chave publishable no cliente, autenticação por e-mail/senha e consulta à função `is_garimpo_admin()` antes de exibir os dados. Não foi realizado login nem teste visual autenticado nesta auditoria.

## Programas de afiliados e dependências

### Amazon Brasil

- Tracking ID cadastrado: `garimpotechla-20`.
- É possível montar URL de produto a partir de ASIN, mas isso não comprova que o item está elegível, que a comissão existe ou que o link converte.
- A Creators API exige conta Associates aceita, ao menos 10 vendas qualificadas nos últimos 30 dias, solicitação e credenciais.
- Acesso à API de produtos não está confirmado.
- Referência oficial: https://associados.amazon.com.br/creatorsapi/docs/en-us/introduction

### Mercado Livre

- Perfil de afiliado cadastrado.
- A busca pública retornou HTTP 403 no teste anterior.
- O callback OAuth implantado é placeholder, sem troca de código por token.
- A documentação oficial consultada informa que APIs de gestão de afiliados não estão disponíveis; links individuais devem ser gerados pelo painel oficial. Um link comum ou um tracking ID isolado não deve ser tratado como link afiliado validado.
- Referência: https://developers.mercadolivre.com.br/pt_br/publicacao-de-produtos/crie-uma-aplicacao-no-mercado-livre

### Shopee

- Perfil de afiliado cadastrado.
- Solicitação de Open API enviada; aprovação e credenciais não confirmadas.
- Não há integração oficial de coleta nem identificador de rastreamento preenchido no banco.
- Não gerar links afiliados sem método oficial e credenciais.

### Pinterest

- Conta Business e boards configurados.
- Aplicativo criado; acesso Trial estava pendente na última confirmação.
- Trial cria Pins em sandbox, não visíveis ao público. Publicação de produção exige Standard Access e escopos de escrita.
- Escopos necessários para criação incluem `boards:read`, `boards:write`, `pins:read` e `pins:write`.
- Nenhum Pin foi publicado pela integração.
- Referências oficiais: https://developer.pinterest.com/docs/key-concepts/access-tiers/ e https://developer.pinterest.com/docs/work-with-organic-content-and-users/create-boards-and-pins/

## Rotina automática diária

- Automação “Garimpo diário de produtos” ativa, diariamente às 08:00, fuso `America/Sao_Paulo`.
- A rotina deve pesquisar fontes públicas legítimas, deduplicar candidatos e tentar registrar evidências no Supabase quando houver acesso de escrita.
- Deve separar explicitamente pesquisado, gravado, validado, oferta criada, Pin preparado e publicado.
- Não pode inventar preço, estoque, comissão ou link afiliado; não pode contornar login, CAPTCHA, bloqueios ou termos das plataformas.
- A consulta ao histórico em 17/12/2026 retornou zero execuções registradas, inclusive após uma solicitação de execução imediata; a execução manual desta conversa foi feita separadamente e não gera registro de histórico da automação. Portanto, não há evidência de execução agendada bem-sucedida.
- A rotina do ChatGPT não deve ser confundida com um agendador independente no Supabase.

## Critérios para avançar sem intervenção manual do usuário

1. Continuar pesquisa e deduplicação somente em fontes públicas legítimas e acessíveis.
2. Registrar candidatos apenas quando houver evidência suficiente e acesso de escrita confirmado.
3. Validar preço, disponibilidade, comissão e link afiliado somente por fonte oficial ou evidência confiável e rastreável.
4. Converter candidato em oferta apenas quando todos os campos exigidos por `approve-candidate` estiverem comprovados.
5. Gerar rascunho de Pin apenas para oferta verificada.
6. Não publicar no Pinterest até Standard Access, escopos de escrita e credenciais estarem efetivamente liberados e testados.
7. Não pedir ao usuário para fazer pesquisa, preencher formulários ou validar produtos manualmente. Solicitações de aprovação externa ou acesso que só o titular pode conceder devem ser reportadas como bloqueios, sem fingir que foram resolvidas.

### GitHub Pages — verificação de 17/12/2026\n\n- O workflow `.github/workflows/pages.yml` concluiu o upload do artefato, mas a etapa Deploy falhou ao consultar os metadados e reportou zero artefatos encontrados.\n- A etapa de deploy foi reenfileirada; no momento da consulta, estava em `queued`. Ainda não há confirmação de publicação bem-sucedida do commit mais recente.\n\n## O que ainda não foi comprovado

- Execução bem-sucedida e recorrente da rotina diária.
- Pesquisa automática gravada no Supabase.
- Validação automática de link e comissão afiliada.
- Criação de uma oferta real aprovada.
- Teste ponta a ponta do novo fluxo de validação, conversão em oferta e geração de Pin.\n- Geração de arte a partir de oferta comercial validada.
- Publicação de Pin em conta pública.
- Captura de cliques, vendas e comissões.

**Conclusão:** a base técnica e a fila de pesquisa existem, mas o Garimpo ainda não está operando como uma máquina afiliada autônoma de ponta a ponta. Os bloqueios principais são acesso oficial às plataformas, validação comercial e histórico de execução comprovado.


## Adendo de execução — 19/12/2026

### Pesquisa e gravação

- Consulta realizada em páginas públicas atuais de varejistas brasileiros, priorizando tecnologia e eletrônicos.
- Novo candidato registrado em `product_research_candidates`: **Smartphone Samsung Galaxy A57 5G 256GB Cinza, 8GB RAM**, loja Vivo, URL individual https://store.vivo.com.br/smartphone-samsung-galaxy-a57-5g-256gb-cinza-8gb-ram-tela-6-7-cam-traseira-50-12-5mp-frontal-12mp/p/TGSA609C/.
- A página individual da Vivo apresentou R$ 2.459,00 (de R$ 2.999,00), em até 12x de R$ 204,91 sem juros. Outra página promocional da própria Vivo exibiu R$ 2.399,00; os valores foram mantidos como observações de URLs/contextos diferentes, sem consolidar o menor valor como preço verificado.
- A disponibilidade depende de CEP e não foi confirmada. A busca não apresentou avaliações verificáveis para esse SKU. Não foi encontrado link afiliado nem comissão oficial.
- Registro inserido com status `needs_affiliate_check`; nenhum campo de preço verificado, disponibilidade ou afiliado foi preenchido.
- Outros achados públicos não foram adicionados: página de ranking do Magalu tinha vendedor marketplace (Negociun Oficial), e resultados de listagem do Mercado Livre não substituem confirmação de link afiliado individual.

### Contagem confirmada no Supabase em 19/12/2026

| Registro | Quantidade |
|---|---:|
| Candidatos | 14 |
| Candidatos `needs_affiliate_check` | 14 |
| Candidatos aprovados | 0 |
| Produtos | 0 |
| Ofertas | 0 |
| Pins | 0 |
| Eventos de desempenho | 0 |

### Auditoria técnica desta execução

- A chave única `(source_name, source_url, product_title)` continua presente; o upsert do novo candidato foi executado com `ON CONFLICT` sobre essa chave.
- Foram inspecionadas as funções `approve-candidate`, `generate-amazon-link`, `generate-pin-draft` e `search-mercadolivre`. A aprovação exige dados comerciais e datas de verificação; a geração de Pin exige oferta verificada e URL afiliada; a função Amazon monta URL por ASIN e tracking ID, mas não confirma elegibilidade nem comissão.
- As sete políticas RLS operacionais consultadas continuam condicionadas a `is_garimpo_admin()` para `authenticated`. Os índices consultados incluem a chave única de deduplicação.
- A consulta de logs de Edge Functions não pôde ser feita porque a tabela solicitada não existe no conjunto de logs consultado; foram identificadas fontes `pgbouncer_logs` e `postgres_logs`. Não se afirma auditoria de logs de execução das funções.
- Nenhuma alteração de código de aplicação foi feita nesta execução. Este adendo atualiza a documentação operacional com os números e evidências atuais; não altera dados históricos das seções anteriores.

### Resultado de afiliados e Pinterest

- Nenhuma oferta foi aprovada, nenhum rascunho de Pin foi criado e nenhuma arte foi gerada ou publicada.
- Amazon: tracking ID cadastrado, mas não foi confirmada API de catálogo ou comissão para o produto pesquisado.
- Mercado Livre: resultados públicos de produto não são links afiliados; não foi confirmado endpoint oficial de geração de link individual.
- Shopee: não há credencial/API autorizada nem tracking ID operacional disponível no banco.
- Pinterest: Standard Access e permissões `pins:write`/`boards:write` não foram confirmadas; não houve publicação.

### Próximo avanço autônomo

Continuar buscando páginas individuais com produto e preço observáveis, sem promover preço público a preço comercial validado. Investigar caminhos oficiais de afiliados e preparar conteúdo somente depois de obter uma oferta que satisfaça todos os critérios de validação.


## Execução autônoma — 20/12/2026

### Pesquisa e gravação no Supabase

Foram consultadas páginas individuais da loja oficial Vivo. Dois candidatos novos foram inseridos por upsert na chave única `(source_name, source_url, product_title)`:

1. **Tablet Lenovo Tab M9 Wi-Fi, 4 GB RAM, 64 GB, 9 pol., prata** — URL https://store.vivo.com.br/tablet-lenovo-tab-m9-wi-fi-4gb-ram-64gb-tela-9-octa-core-android-cam-traseira-8mp-frontal-2mp-prata/p/22022057. Preço observado R$ 599,00 (de R$ 1.099,00), em até 6x de R$ 99,83 sem juros. Avaliação exibida 4,8/5 em 4 avaliações. A página pede CEP para verificar disponibilidade; estoque não confirmado. Observado em 20/12/2026. Fonte: página individual oficial da Vivo.
2. **Tablet Samsung Galaxy Tab A9+ Wi-Fi, 4 GB RAM, 64 GB, 11 pol., cinza** — URL https://store.vivo.com.br/tablet-samsung-galaxy-tab-a9-wi-fi-4gb-ram-64gb-tela-11-android-cam-traseira-8mp-frontal-8mp-cinza/p/22022072. Preço observado R$ 849,00 (de R$ 1.399,00), em até 6x de R$ 141,50 sem juros. Avaliação exibida 5,0/5 em 5 avaliações. A página solicita CEP para prazo/entrega; estoque não confirmado. Há comentário de cliente datado de 23/10/2026. Observado em 20/12/2026. Fonte: página individual oficial da Vivo.

Os dois registros foram gravados como `needs_affiliate_check`. Imagens não foram extraídas nesta consulta. Não foram preenchidos `verified_price`, `availability`, URLs afiliadas, comissão ou datas de validação comercial.

### Contagem confirmada no banco após a gravação

- Candidatos: 16; todos `needs_affiliate_check`.
- Produtos: 0; ofertas: 0; Pins: 0; eventos de desempenho: 0.
- RLS habilitado nas sete tabelas operacionais verificadas, cada uma com uma política.
- A chave única de deduplicação `(source_name, source_url, product_title)` está presente. Não foi necessário criar nem remover índices.

### Código e integrações

- Confirmado no código atual do painel o botão de revalidação de candidatos do Mercado Livre, chamando `revalidate-mercadolivre-candidate` com o ID do candidato.
- Confirmadas como ACTIVE as Edge Functions listadas pelo Supabase, incluindo `search-mercadolivre` v4, `generate-pin-draft` v5, `approve-candidate` v3 e `revalidate-mercadolivre-candidate` v1. Status ACTIVE não equivale a teste autenticado ponta a ponta.
- A função `generate-pin-draft` exige JWT, claim administrativo, oferta com status `verified` e URL afiliada; cria ou atualiza um rascunho, sem publicar no Pinterest.
- Não foi feita alteração de código nesta execução: a inspeção não demonstrou defeito seguro a corrigir sem teste autenticado. Não foi possível verificar logs de invocação nem fazer teste com sessão administrativa nesta execução.

### Resultado comercial e publicação

Nenhuma oferta, rascunho de Pin, arte ou publicação foi criada. A disponibilidade dos dois tablets depende de CEP. Não há link afiliado individual nem comissão comprovados para esses produtos. O acesso à Creators API Amazon, geração oficial de link individual no Mercado Livre, credenciais Shopee e Standard Access/permissões de escrita Pinterest continuam sem confirmação nesta execução.

### Próximo avanço

Priorizar a confirmação do caminho oficial de link afiliado por plataforma e o teste autenticado da busca Mercado Livre/revalidação. Não promover candidatos a ofertas até haver evidência de preço, disponibilidade, link e comissão exigidos pelo fluxo.


## Execução autônoma — 21/12/2026

### Pesquisa e gravação no Supabase

Foram consultadas páginas individuais da loja oficial Vivo a partir da listagem pública de Natal/tecnologia. Cinco candidatos foram inseridos por upsert na chave única `(source_name, source_url, product_title)`, todos preservados como `needs_affiliate_check`:

1. **Samsung Galaxy Tab A11 Wi-Fi 64GB, 4GB RAM, 8,7 pol., prata** — https://store.vivo.com.br/tablet-samsung-galaxy-tab-a11-tela-8-7-wi-fi-prata-64gb-android-octa-core-4gb-ram-cam-traseira-8mp-frontal-5mp/p/22024301 — R$ 1.199,00 (de R$ 1.499,00), até 12x de R$ 99,91; 5,0/5 em 1 avaliação.
2. **Lenovo Idea Tab Wi-Fi 128GB, 8GB RAM, 11 pol., cinza** — https://store.vivo.com.br/tablet-lenovo-idea-tab-tela-11-wi-fi-cinza-128gb-android-mediatek-8gb-ram-cam-traseira-8mp-frontal-5mp/p/22024496 — R$ 1.999,00, até 12x de R$ 166,58; sem avaliações.
3. **Samsung Galaxy Tab S10 Lite Wi-Fi 128GB, 6GB RAM, 10,9 pol., cinza** — https://store.vivo.com.br/tablet-samsung-galaxy-tab-s10-lite-tela-10-9-wi-fi-cinza-128gb-android-6gb-cam-traseira-8mp-frontal-5mp/p/22024185 — R$ 2.599,00 (de R$ 3.099,00), até 12x de R$ 216,58; 5,0/5 em 3 avaliações.
4. **Acer Aspire Go 15 Intel Core i3-1305U, SSD 256GB, 8GB RAM, 15,3 pol.** — https://store.vivo.com.br/notebook-acer-aspire-go-15-intel-i3-1305u-256gb-8gb-ram-tela-15-3-windows-11-cinza/p/22024075 — R$ 3.399,00, até 15x de R$ 226,60; sem avaliações.
5. **Acer Aspire Go 15 Intel Core i5-13420H, SSD 256GB, 8GB RAM, 15,6 pol.** — https://store.vivo.com.br/notebook-acer-aspire-go-15-intel-i5-13420h-256gb-8gb-ram-tela-15-6-windows-11-cinza/p/22024085 — R$ 4.199,00 (de R$ 4.999,00), até 15x de R$ 279,93; 5,0/5 em 1 avaliação.

Fonte de todos os cinco: páginas individuais da Vivo Loja Oficial, observadas em 21/12/2026. As páginas solicitam CEP para prazo/entrega ou disponibilidade regional; estoque não foi confirmado. As avaliações são sinais de demanda limitados e não equivalem a volume de vendas. Não foram extraídas imagens individuais nesta consulta. Nenhum preço foi promovido a `verified_price`; não foram preenchidos links afiliados, comissão ou datas de validação comercial.

### Estado do banco e deduplicação

- Os cinco upserts retornaram IDs de candidatos e status `needs_affiliate_check`.
- A chave única `product_research_candidates_source_page_product_key` continua presente sobre `(source_name, source_url, product_title)`.
- A consulta confirmou o índice único; contagens completas de todas as tabelas não foram retornadas pelo conector nesta consulta composta, portanto não são reproduzidas aqui como número confirmado.

### Auditoria de integrações

- Supabase listou as nove Edge Functions como `ACTIVE`: `revalidate-mercadolivre-candidate` v1, `save-amazon-product` v6, `generate-pin-draft` v5, `mercadolivre-oauth-callback` v3, `ingest-offer` v7, `search-mercadolivre` v4, `approve-candidate` v3, `garimpo-site` v3 e `generate-amazon-link` v3. Isso confirma implantação, não teste ponta a ponta.
- Inspeção do código de `search-mercadolivre` confirmou verificação de JWT e claim administrativo, renovação OAuth quando o token está próximo do vencimento, persistência de tokens renovados e anotação explícita de que os resultados são URLs normais, não links afiliados. A consulta real autenticada não foi executada nesta sessão.
- O workflow GitHub Pages continua configurado para publicar a raiz do repositório em push para `main`; nenhuma mudança de código da aplicação foi necessária nesta execução.

### Ofertas, Pins e bloqueios

- Nenhuma oferta foi aprovada; nenhum Pin, arte ou publicação foi criado.
- Amazon: tracking ID previamente cadastrado, mas acesso à Creators API/PA API e comissão dos produtos não confirmados.
- Mercado Livre: OAuth e funções implantadas; falta teste autenticado de execução e confirmação de link individual de afiliado pelo recurso oficial disponível.
- Shopee: método oficial/credenciais autorizadas e tracking ID operacional não confirmados.
- Pinterest: Standard Access e permissões `pins:write`/`boards:write` não confirmadas; publicação bloqueada corretamente.

### Próximo passo autônomo

Testar o caminho autenticado de busca e renovação OAuth do Mercado Livre quando houver sessão administrativa disponível no ambiente de execução; continuar priorizando ofertas com página individual, preço e evidência de demanda. Não criar oferta nem Pin antes da validação comercial e afiliada exigida pelo fluxo.


## Execução autônoma — 22/12/2026

### Pesquisa pública e gravação

Consulta atualizada em páginas individuais da Vivo Loja Oficial. Dois produtos não presentes na lista de candidatos consultada foram inseridos via upsert pela chave única `(source_name, source_url, product_title)`:

1. **Samsung Galaxy Tab A11+ Wi-Fi, 128GB, 6GB RAM, 11 pol., cinza** — https://store.vivo.com.br/tablet-samsung-galaxy-tab-a11-tela-11-wi-fi-cinza-128gb-android-6gb-ram-cam-traseira-8mp-frontal-5mp/p/22024765 — preço observado R$ 1.499,00 (de R$ 1.899,00), até 12x de R$ 124,91. Página individual informa 4,7/5 em 3 avaliações e comentários de clientes datados de 05/10/2026. Prazo de entrega depende de CEP; disponibilidade não confirmada.
2. **Lenovo IdeaPad 1i, Intel Core i3-1315U, SSD 256GB, 8GB RAM, 15,6 pol., cinza** — https://store.vivo.com.br/notebook-lenovo-ideapad-1i-intel-core-i3-256gb-8gb-ram-tela-15-6-intel-uhd-graphics-windows-11-cinza/p/22024530 — preço observado R$ 3.499,00 (de R$ 3.699,00), até 15x de R$ 233,26. Página individual informa 5,0/5 em uma avaliação, datada de 05/05/2026. Prazo de entrega depende de CEP; disponibilidade não confirmada.

Os dois candidatos foram retornados pelo Supabase com IDs e status `needs_affiliate_check`. Os preços são observações públicas da página da loja, não preços comerciais verificados. Não foram preenchidos disponibilidade, link afiliado, comissão ou timestamps de validação comercial.

### Contagem e qualidade dos dados

Antes dos novos upserts, consulta ao banco confirmou 21 candidatos, todos pendentes, zero produtos, zero ofertas, zero Pins e zero eventos de desempenho. Após os dois upserts, o total esperado passa a 23 candidatos; os dois registros retornados confirmam a gravação. A chave única foi respeitada. Os registros antigos de páginas comparadoras/rankings permanecem identificáveis como fontes não individuais; não foram apagados nem promovidos.

### Auditoria de Supabase e Edge Functions

- As nove Edge Functions foram listadas como `ACTIVE`: `revalidate-mercadolivre-candidate` v1, `save-amazon-product` v6, `approve-candidate` v3, `ingest-offer` v7, `garimpo-site` v3, `generate-pin-draft` v5, `generate-amazon-link` v3, `search-mercadolivre` v4 e `mercadolivre-oauth-callback` v3.
- As sete tabelas operacionais têm uma política RLS `garimpo_admin_all` para `authenticated`. A existência da política não substitui testes com sessão administrativa; não foi realizado teste autenticado ponta a ponta nesta execução.
- A consulta de métricas confirmou zero registros em `performance_events`. Não há evidência de integração operacional de cliques, vendas ou comissões.
- A renovação OAuth do Mercado Livre e o endpoint de revalidação estão implantados, mas não foi possível confirmar uma chamada autenticada nesta execução. Não foi afirmado que o token foi renovado ou que um produto foi revalidado.

### Afiliados e Pinterest

Nenhuma oferta foi criada, nenhum rascunho ou arte foi gerado e nenhum Pin foi publicado. Amazon: tracking ID já cadastrado, mas API de catálogo e comissão não confirmadas. Mercado Livre: OAuth implantado, porém sem teste autenticado e sem link individual afiliado confirmado. Shopee: credenciais/método oficial e tracking ID operacional não confirmados. Pinterest: Standard Access e permissões `pins:write` e `boards:write` não comprovadas.

### Fontes públicas consultadas

- Página de notebooks e tablets Vivo: https://store.vivo.com.br/notebooks-e-tablets-crm/c/
- Página individual Galaxy Tab A11+: URL registrada acima.
- Página individual Lenovo IdeaPad 1i: URL registrada acima.

### Próximo avanço

Priorizar teste autenticado da renovação OAuth e da função de revalidação do Mercado Livre; em paralelo, investigar a obtenção oficial de links afiliados individuais e preservar o bloqueio de aprovação/publicação enquanto não houver evidência comercial completa.


## Correção de interpretação e auditoria — 23/12/2026

### Mercado Livre: API de catálogo não é API de afiliados

- A documentação oficial do Mercado Livre, atualizada em 14/12/2026, informa expressamente que as APIs de gestão de compras e de afiliados não estão disponíveis: https://developers.mercadolivre.com.br/crie-uma-aplicacao-no-mercado-livre.
- Portanto, o OAuth e as funções `search-mercadolivre` / `revalidate-mercadolivre-candidate` não devem ser descritos como integração oficial de afiliados nem como método de geração de links especiais. O callback OAuth conectado não comprova acesso ao Programa de Afiliados.
- A função de revalidação apenas tenta consultar dados de catálogo e atualizar `observed_price`; não valida `verified_price`, estoque comercial, link afiliado ou comissão. A função pode ainda falhar se o endpoint upstream bloquear a consulta. Nenhum teste autenticado foi confirmado nesta auditoria.
- O painel foi ajustado para chamar essa ação de “Reconsultar preço observado (não valida afiliado)”, evitando sugerir que o botão valida preço comercial ou link de afiliado.
- A geração de Links Especiais do Mercado Livre deve permanecer no ambiente oficial do Programa de Afiliados. Não usar scraping, cookies, automação de navegador ou APIs de terceiros não autorizadas para contornar a ausência de API pública de afiliados.

### Pinterest: requisitos oficiais de publicação

- A documentação oficial exige token OAuth do usuário com `boards:read`, `boards:write`, `pins:read` e `pins:write` para o fluxo documentado de criação/gestão de boards e Pins: https://developers.pinterest.com/docs/work-with-organic-content-and-users/create-boards-and-pins/.
- Pins e boards criados com Trial Access são visíveis apenas ao criador; Standard Access é recomendado para uso de produção: https://developers.pinterest.com/docs/key-concepts/access-tiers/.
- Não há token, escopos ou board de produção confirmados no projeto nesta auditoria. Nenhuma publicação foi tentada.

### Amazon: elegibilidade da Creators API

- A documentação oficial confirma que o acesso exige conta de Associado aceita e elegibilidade por vendas qualificadas; a condição atual indicada para a Creators API é 10 vendas qualificadas nos 30 dias anteriores: https://associados.amazon.com.br/creatorsapi/docs/en-us/troubleshooting/error-codes-and-messages.
- O tracking ID cadastrado, isoladamente, não comprova acesso à Creators API. Não foram encontrados nesta execução credenciais nem confirmação de elegibilidade. Links montados manualmente não devem ser tratados como comissão ou oferta verificada.

### Auditoria de dados — 23/12/2026

Consulta SQL ao Supabase confirmou:

- 23 candidatos, todos `needs_affiliate_check`.
- 0 chaves duplicadas na combinação `(source_name, source_url, product_title)`.
- 0 registros sem `source_url`.
- 0 registros sem `researched_at`.
- 0 candidatos com `affiliate_url` preenchido.
- 0 candidatos com `verified_price` preenchido.
- 0 ofertas, 0 Pins e 0 eventos de desempenho.

Nenhuma linha foi alterada no banco nesta auditoria; os dados já refletem a ausência de validação comercial. Não foi encontrado produto novo com página individual e evidência suficiente sem repetir itens já registrados na pesquisa pública desta execução.

### GitHub Pages

- O workflow 47, referente ao commit `5a5b8d99a7d0c5c44b746bb8d344925bffe7061f`, concluiu com sucesso em 23/12/2026. O workflow 46 havia falhado, mas a execução seguinte publicou com sucesso.
- Esta correção documental e de rótulo será publicada em novo workflow acionado pelo push; ainda não se afirma que o novo workflow terminou.

### Conclusão operacional

O principal bloqueio do Mercado Livre é de produto/plataforma, não de OAuth: a documentação oficial não oferece API pública de afiliados. O caminho seguro para links especiais é o gerador do programa. Para Amazon falta confirmação de elegibilidade/credenciais Creators API; para Pinterest faltam OAuth, escopos e acesso de produção. Até esses requisitos existirem, manter candidatos pendentes e não gerar oferta nem Pin comercial.


## Execução autônoma — 24/12/2026

### Consulta pública de regras oficiais

- Amazon Brasil: a documentação atual de Creators API confirma que é necessário ter conta Associates com aceitação final, realizar vendas qualificadas e solicitar acesso; o troubleshooting oficial especifica atualmente 10 vendas qualificadas nos 30 dias anteriores para elegibilidade. O tracking ID `garimpotechla-20` já cadastrado não comprova elegibilidade, credenciais nem acesso à API. Fontes: https://associados.amazon.com.br/creatorsapi/docs/en-us/onboarding/register-for-creators-api e https://associados.amazon.com.br/creatorsapi/docs/en-us/troubleshooting/error-codes-and-messages.
- Amazon: a licença oficial restringe o uso do conteúdo do programa a seus fins autorizados e veda uso de Creators API/feeds para agregação, análise ou redefinição de conteúdo em software destinado a terceiros vendedores, salvo aprovação prévia e expressa. Não ampliar o coletor usando conteúdo de API fora do escopo da licença. Fonte: https://associados.amazon.com.br/help/operating/policies/.
- Mercado Livre: documentação de aplicações, atualizada em 14/12/2026, declara que APIs de gestão de compras e de afiliados não estão disponíveis. A resposta pública do Mercado Livre de 03/12/2026 no Reclame Aqui também informa que geração de links rastreados ocorre pelas ferramentas oficiais do próprio programa e não há API aberta para envio/geração automatizada de links. Fontes: https://developers.mercadolivre.com.br/pt_br/publicacao-de-produtos/crie-uma-aplicacao-no-mercado-livre e https://www.reclameaqui.com.br/mercado-livre/falta-de-api-oficial-para-afiliados-limita-o-crescimento-do-programa-do-mercado-livre_msMGLhLzOGCM-0Ex/.
- Mercado Livre: termos e resposta pública reforçam que não devemos usar scraping, robôs ou extensões para extrair dados do Site ou gerar links. A integração OAuth existente deve ser tratada somente como integração de catálogo/API de desenvolvedor, não como integração afiliada. Nenhum método alternativo não oficial será implementado.
- Pinterest: documentação oficial confirma que Pins e boards criados em Trial Access ficam visíveis apenas ao criador; Standard Access é o caminho para uso de produção. Para criação e gestão orgânica, o fluxo documentado requer `boards:read`, `boards:write`, `pins:read` e `pins:write`. Standard Access exige app aprovado em Trial, conformidade com Developer Guidelines e demonstração em vídeo do fluxo OAuth e de uma ação real via API. Fontes: https://developer.pinterest.com/docs/key-concepts/access-tiers/ e https://dev.pinterest.com/docs/work-with-organic-content-and-users/create-boards-and-pins/.

### Auditoria atual do Supabase — 24/12/2026

Consulta SQL somente leitura confirmou:

| Indicador | Quantidade |
|---|---:|
| Candidatos | 23 |
| `needs_affiliate_check` | 23 |
| Chaves duplicadas | 0 |
| Sem URL de origem | 0 |
| Sem data de pesquisa | 0 |
| Com `affiliate_url` | 0 |
| Com `verified_price` | 0 |
| Produtos | 0 |
| Ofertas | 0 |
| Pins | 0 |
| Eventos | 0 |

Nenhuma linha foi alterada nesta execução. A consulta confirma que o banco está íntegro quanto à chave única e rastreabilidade básica, mas ainda não há conversão comercial nem métricas.

### Auditoria de implantação

- Supabase listou nove Edge Functions como ACTIVE: `mercadolivre-oauth-callback` v3, `save-amazon-product` v6, `garimpo-site` v3, `ingest-offer` v7, `approve-candidate` v3, `generate-amazon-link` v3, `search-mercadolivre` v4, `generate-pin-draft` v5 e `revalidate-mercadolivre-candidate` v1. ACTIVE significa implantada, não testada ponta a ponta.
- GitHub Actions: workflow 49, commit `3a13996c0ef0d91c7f0fcab5e6432a70e93af1b1`, concluiu com sucesso; workflow 48 foi cancelado; workflow 47 concluiu com sucesso. Portanto, a correção documental anterior já foi publicada pelo GitHub Pages.
- O arquivo atual do painel contém o botão de reconsulta do preço observado do Mercado Livre, com aviso explícito de que isso não valida afiliado.

### Alterações nesta execução

- Nenhum produto novo foi gravado: não foi encontrada nesta consulta evidência pública nova, individual e suficientemente forte que justificasse inserir candidato sem duplicar ou degradar a qualidade da fila.
- Nenhuma alteração de código ou banco foi necessária. Esta auditoria é registrada para manter o estado atual e as regras oficiais rastreáveis.

### Resultado comercial e próximos passos

- Nenhum preço comercial, estoque, link afiliado ou comissão foi validado nesta execução.
- Nenhuma oferta foi criada; nenhum rascunho/arte de Pin foi criado; nenhum Pin foi publicado.
- Bloqueios: elegibilidade/credenciais da Amazon Creators API não confirmadas; geração de link Mercado Livre deve continuar no ambiente oficial, sem automação de scraping ou API não autorizada; Shopee sem credenciais/método oficial comprovados; Pinterest sem confirmação de Standard Access, token OAuth e escopos de escrita.
- Próximo avanço autônomo: preparar a camada de conteúdo/arte somente com dados de produtos cujas imagens e informações possam ser usadas legitimamente; revisar o fluxo de rascunho e a política de divulgação de afiliados; continuar a auditoria de permissões Pinterest sem publicar enquanto o acesso de produção não estiver comprovado.

Este adendo de 24/12/2026 prevalece sobre contagens e estados anteriores nas seções históricas deste documento.


### Monitoramento de candidato existente — 24/12/2026

- A categoria oficial Vivo https://store.vivo.com.br/esquenta-black-notebook-e-tablet-ssg/c/ exibe o item **Samsung Galaxy Tab A9+ Wi-Fi 64GB cinza** com a mensagem “Poxa, esse produto acabou”.
- O produto corresponde ao SKU/URL individual já registrado no candidato `87e72583-5f87-440e-88e6-7fa7944603fc`.
- A nota de rastreabilidade desse candidato foi atualizada no Supabase com a fonte, data e interpretação. O status permanece `needs_affiliate_check`; `availability` e `verified_price` não foram preenchidos. O preço observado de R$ 849,00 fica registrado apenas como histórico, não como oferta disponível.
- Fonte: https://store.vivo.com.br/esquenta-black-notebook-e-tablet-ssg/c/ (consulta pública em 24/12/2026).


### Auditoria de prontidão — 26/12/2026

Consulta read-only ao Supabase: 23 candidatos, todos needs_affiliate_check; 23 pesquisas com mais de 24 horas; 17 sem product_url; 23 sem image_url, disponibilidade, preço verificado ou link afiliado. Não preencher esses campos a partir de listagens. A idade da pesquisa é sinal de reconsulta, não prova de esgotamento.

Consulta diagnóstica reproduzível (somente leitura):

```sql
select id, product_title, research_status, researched_at,
  (researched_at < now() - interval '24 hours') as research_old,
  (product_url is not null) as has_product_url,
  (image_url is not null) as has_image,
  (affiliate_url is not null) as has_affiliate,
  (verified_price is not null) as has_verified_price,
  (availability is not null) as has_availability
from public.product_research_candidates
order by researched_at nulls first, id;
```

Prioridade: recuperar URL individual e imagem com evidência legítima; depois revalidar preço e estoque. Não usar preço de categoria como preço comercial. Pinterest permanece bloqueado sem autorização de produção comprovada. Pesquisa pública de 26/12 encontrou preços divergentes entre páginas da Vivo para os mesmos modelos; não cadastrar preço ambíguo nem promover candidato.


## Recuperação de URLs — 27/12/2026

Auditoria no projeto Supabase ativo: sete candidatos da Vivo tinham source_url individual e product_url nulo. Copiadas as URLs já armazenadas para product_url, sem alterar preços, disponibilidade, timestamps comerciais ou links afiliados. Oito candidatos continuam sem URL individual; não inferir destinos a partir de agregadores. Há dois registros Cloo com mesma URL, título e preço, mas source_name diferente; manter histórico e investigar antes de qualquer fusão. Listagens promocionais da Vivo consultadas novamente; preço exibido em categoria não equivale a estoque confirmado nem a preço verificado.

## Auditoria de 28/12/2026

Consulta somente leitura no projeto ativo wtmoeplmvzycqdswhlam: 23 candidatos, todos needs_affiliate_check; 23 com source_url, 13 com product_url, nenhum com image_url, affiliate_url ou verified_price. Um grupo duplicado por source_url e product_title, sem considerar source_name. RLS habilitado na tabela de candidatos. As métricas de product_url diferem do relato anterior (10 pendentes atuais versus oito anteriormente); não presumir correção sem evidência. Pesquisa pública: listagem Vivo sem confirmação de estoque ou link afiliado. Não promover candidatos.
