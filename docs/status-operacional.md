# Estado operacional — Garimpo de Ofertas

Atualizado em 17/12/2026 — auditoria de continuidade.

Este documento separa o que está implantado do que ainda depende de aprovação, credenciais ou teste real.

## Infraestrutura

- Supabase: projeto ativo em São Paulo.
- Banco: tabelas `stores`, `affiliate_profiles`, `products`, `offers`, `pin_contents`, `performance_events` e `product_research_candidates`.
- RLS habilitado nas tabelas públicas, incluindo `product_research_candidates`. A auditoria atual não encontrou políticas RLS nas tabelas operacionais consultadas; sem políticas, o acesso via roles comuns permanece negado por padrão.
- As tabelas de produtos, ofertas e Pins estão vazias neste momento.
- Repositório e site institucional: https://github.com/leoborrges/garimpo-ofertas
- Site: https://leoborrges.github.io/garimpo-ofertas/

## Funções implantadas

| Função | Estado | Limite conhecido |
|---|---|---|
| `garimpo-site` | Ativa | Site/integração anterior |
| `ingest-offer` | Ativa, versão 3 | Recebe dados; não pesquisa ofertas sozinha |
| `search-mercadolivre` | Ativa | Busca pública testada anteriormente e recusada com HTTP 403 |
| `mercadolivre-oauth-callback` | Ativa, placeholder | Ainda não troca o código OAuth por token |
| `generate-amazon-link` | Ativa | Monta URL com tracking ID; não consulta produto |
| `save-amazon-product` | Ativa, versão 2 | Salva dados informados; não consulta catálogo/preço |
| `generate-pin-draft` | Ativa | Prepara rascunho; não gera arte nem publica |

## Programas de afiliados

### Amazon Brasil
- Tracking ID cadastrado: `garimpotechla-20`.
- Link de afiliado pode ser montado a partir de ASIN.
- A Creators API exige conta Amazon Associates aceita e pelo menos 10 vendas qualificadas nos últimos 30 dias, além de solicitação e credenciais.
- Acesso à API de produtos não está disponível/confirmado.
- Preço, estoque, imagem e comissão precisam ser conferidos na fonte antes da publicação.

### Mercado Livre
- Perfil de afiliado cadastrado.
- Aplicativo de desenvolvedor estava em análise na última confirmação.
- Busca pública retornou HTTP 403 no teste anterior.
- A documentação oficial consultada em 17/12/2026 informa que as APIs de gestão de afiliados não estão disponíveis. A geração do link individual deve continuar pelo Gerador de Links do painel de afiliados, sem automatizar sessão ou contornar o painel.
- O aplicativo de desenvolvedor comum não libera, por si só, geração de links afiliados.

### Shopee
- Perfil cadastrado.
- A solicitação de acesso à API foi enviada, sem aprovação confirmada.
- Identificador de rastreamento não está preenchido no banco.
- Não há integração oficial de coleta confirmada.

## Pinterest
- Conta Business e boards configurados.
- Aplicativo criado e solicitação de acesso Trial enviada.
- A solicitação Trial ainda está pendente no último estado conhecido. Pela documentação oficial, Pins criados com Trial ficam em sandbox e só são visíveis ao criador; para publicação pública em produção, será necessário Standard Access.
- A criação de Pins exige escopos `boards:read`, `boards:write`, `pins:read` e `pins:write`.
- Nenhum Pin foi publicado pela integração.

## Próximas etapas bloqueantes

1. Aguardar aprovação Trial do Pinterest, validar criação em sandbox e solicitar Standard Access com vídeo demonstrativo e escopos de leitura/escrita.
2. Manter a geração do link do Mercado Livre pelo painel oficial até existir API oficial de afiliados disponível.
3. Confirmar acesso oficial à API da Shopee.
4. Definir fonte oficial disponível para catálogo e preço Amazon.
5. Executar teste ponta a ponta com um produto real e conferir o link de afiliado na plataforma.
6. Só então ativar geração de arte, publicação, agendamento e acompanhamento de métricas.

## Segurança e publicação

- Não colocar service-role keys, client secrets ou tokens em arquivos do GitHub ou no navegador.
- Não publicar produto com preço, disponibilidade, comissão ou link não conferidos.
- Status `pending` significa aguardando revisão; não significa oferta aprovada.
- As funções foram implantadas, mas a integração completa ainda não foi validada ponta a ponta.

## Operação semiautomática

Foi criado o guia `docs/operacao-semiautomatica.md` para iniciar com pesquisa e conferência manual de ofertas, preparação assistida de Pins e publicação manual enquanto as APIs não são liberadas. A primeira rodada recomendada é de 5 a 10 produtos, sem anúncios pagos, com revisão após 2 a 4 semanas.


## Fila de pesquisa e rotina automática — 17/12/2026

- Criada a tabela `public.product_research_candidates`, com RLS habilitado e sem grants para anon/authenticated.
- A tabela aceita múltiplos produtos encontrados na mesma página de pesquisa e guarda fonte, preço observado, nota, volume reportado, data e status de validação.
- Primeiros 5 candidatos públicos foram registrados com status `needs_affiliate_check`. Esses registros não são ofertas afiliadas e não devem ser publicados sem validação.
- Criada a rotina diária **Garimpo diário de produtos**, às 8h (horário de Brasília), para pesquisar candidatos públicos, evitar duplicatas, atualizar a fila no Supabase e reportar somente novidades relevantes.
- A rotina não confirma comissão nem gera links afiliados sem acesso oficial aos painéis/APIs.


## Pesquisa e validação de candidatos — 17/12/2026

- Tabela `product_research_candidates` criada para separar pesquisa pública de ofertas comerciais.
- Há 10 candidatos registrados na auditoria de 17/12/2026.
- Foi criada chave única para evitar duplicatas por fonte, página e produto.
- Foram adicionados campos para loja afiliada, URL do produto, URL afiliada, preço e comissão verificados, disponibilidade, datas de validação e referências aos registros operacionais de produto/oferta.
- A tabela mantém RLS habilitado e sem acesso público para anon/authenticated.
- A rotina diária “Garimpo diário de produtos” está ativa, com próxima execução prevista para 18/12/2026 às 08:00 (America/Sao_Paulo). Ainda não há execução registrada.
- Auditoria do banco em 17/12/2026: 10 candidatos; 0 com link afiliado e validação registrados; 0 produtos; 0 ofertas; 0 Pins.
- Nenhuma política RLS foi encontrada nas tabelas `product_research_candidates`, `products`, `offers` e `pin_contents` consultadas. Isso mantém o bloqueio padrão para `anon`/`authenticated`, mas também significa que uma interface administrativa ainda precisa de uma estratégia explícita de autorização antes de receber permissões.
- Não foi criada conversão automática de candidato em oferta: ainda não há candidatos comerciais validados.
- A pesquisa pública não confirma comissão nem link afiliado. Os 10 candidatos permanecem pendentes de validação.


## Painel administrativo e segurança — 17/12/2026

- Criado `admin.html` no GitHub Pages, com login Supabase, consulta da fila, edição de campos de validação, rejeição, conversão de candidato em oferta e geração de rascunho de Pin.
- A conta administrativa existente no Supabase recebeu o metadado privado `app_metadata.garimpo_admin=true`. O painel exige esse claim e a sessão autenticada.
- Criada a função `public.is_garimpo_admin()` como SECURITY INVOKER; execução concedida apenas a `authenticated`.
- Criadas políticas RLS de administrador nas sete tabelas operacionais. O restante dos usuários autenticados e anônimos não recebe acesso por essas políticas.
- Criado bucket público `pin-creatives`: leitura pública dos arquivos de arte; gravação/alteração/exclusão somente para administrador autenticado.
- Criada Edge Function `approve-candidate` (JWT obrigatório), que valida os dados comerciais preenchidos, cria produto e oferta verificada e relaciona os IDs ao candidato.
- Funções `ingest-offer`, `save-amazon-product` e `generate-pin-draft` agora exigem JWT e verificam `app_metadata.garimpo_admin=true`. A geração de Pin também exige oferta com status `verified`.
- O painel cria arte PNG vertical em modelo de marca, tenta usar a imagem do produto quando a origem permite CORS, envia a arte ao Storage e associa a URL ao rascunho.
- A auditoria de segurança após os ajustes deixou de apontar execução pública da função de autorização. Permanece o alerta de proteção contra senhas vazadas desativada no Supabase Auth.
- Ainda não foi realizado teste de login no navegador nem conversão de um candidato real. A conta precisa entrar novamente para receber um JWT com o claim administrativo atualizado.


## Dependências externas confirmadas em documentação oficial — 17/12/2026

- Pinterest: [níveis de acesso](https://developer.pinterest.com/docs/key-concepts/access-tiers/) — Trial cria Pins em sandbox, visíveis somente ao criador; Standard Access é recomendado para produção. [Escopos para criar Pins](https://developer.pinterest.com/docs/work-with-organic-content-and-users/create-boards-and-pins/).
- Amazon: [Creators API](https://associados.amazon.com.br/creatorsapi/docs/en-us/introduction) — exige ao menos 10 vendas qualificadas nos últimos 30 dias, aceitação no programa e credenciais.
- Mercado Livre: [documentação oficial de aplicações](https://developers.mercadolivre.com.br/pt_br/publicacao-de-produtos/crie-uma-aplicacao-no-mercado-livre) — informa que APIs de gestão de afiliados não estão disponíveis. Links afiliados devem ser gerados no painel oficial.
- Shopee: perfil afiliado está ativo, mas a Open API e suas credenciais ainda não foram liberadas/confirmadas.


## Ajuste de operação autônoma — 17/12/2026

- O painel administrativo foi simplificado para acompanhamento: a fila exibe candidatos, fonte, preço observado e data da pesquisa, sem formulários para o usuário preencher preço, comissão, disponibilidade ou links.
- A interface não oferece mais botões para conversão manual, rejeição manual ou geração manual de Pins a partir de candidatos. Isso evita sugerir que o usuário deve executar a etapa operacional.
- As permissões SQL para o papel `authenticated` foram concedidas nas sete tabelas operacionais; o acesso continua condicionado às políticas RLS de administrador já existentes. A verificação de grants confirmou SELECT/INSERT/UPDATE/DELETE para `authenticated`; grants não substituem RLS.
- A automação diária foi atualizada para tentar pesquisar, deduplicar, gravar e validar automaticamente apenas com evidência pública/oficial disponível. Ela deve separar o que foi pesquisado, gravado, validado e publicado e não pode inventar comissões ou links afiliados.
- A automação diária permanece ativa para 08:00 (America/Sao_Paulo), mas a consulta de histórico em 17/12/2026 ainda não mostrava nenhuma execução registrada. Portanto, não há evidência de que a rotina já tenha executado com sucesso.
- Bloqueios externos que não podem ser removidos por alterações no código: acesso Amazon Creators/PA API; geração oficial de links individuais do Mercado Livre; credenciais/API da Shopee; aprovação Pinterest Standard Access e escopos de escrita.
- Ainda não há teste ponta a ponta que comprove pesquisa automática gravada, validação afiliada, criação de oferta, geração de arte, publicação Pinterest e captura de vendas. Esses itens permanecem não comprovados.
