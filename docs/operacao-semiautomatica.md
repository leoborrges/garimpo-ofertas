# Operação semiautomática — Garimpo de Ofertas

Atualizado em 17/12/2026 — auditoria de continuidade.

## Objetivo

Começar a publicar e medir ofertas no Pinterest sem depender da liberação das APIs da Amazon, Mercado Livre e Shopee. A operação começa pequena, sem anúncios pagos, e automatiza as tarefas internas que já são possíveis.

## Regra principal

Nenhuma oferta vai para publicação sem conferência humana de:
- preço atual e moeda;
- disponibilidade;
- comissão ou condição de remuneração exibida no painel de afiliados;
- link de destino e identificação de afiliado;
- imagem autorizada/disponível para uso;
- data e hora da conferência.

Não estimar comissão, desconto, estoque ou preço. Se um dado não estiver disponível, deixar vazio e não apresentar como confirmado.

## Fluxo operacional

1. **Encontrar oportunidade:** consultar os painéis oficiais de afiliados e páginas dos produtos. Priorizar tecnologia e eletrônicos, conforme a linha inicial do projeto.
2. **Registrar dados:** preencher a ficha de entrada abaixo. Guardar a URL normal do produto e o link de afiliado separadamente.
3. **Cadastrar no Garimpo:** usar a função de ingestão/cadastro disponível, ou inserir pelo fluxo administrativo seguro quando estiver disponível. Não expor chaves de serviço no navegador.
4. **Revisar:** manter a oferta como pendente até validar todos os dados e abrir o link final.
5. **Preparar Pin:** usar `generate-pin-draft` para criar título, descrição, palavras-chave, destino e board a partir da oferta cadastrada.
6. **Criar arte:** produzir uma imagem própria para o Pin, sem alegações de preço/desconto não verificadas e sem usar imagens sem autorização.
7. **Publicar:** enquanto a API do Pinterest não estiver aprovada e testada, publicar manualmente pela conta Business.
8. **Medir:** registrar data, URL do Pin e métricas disponíveis no Pinterest e nos painéis de afiliados. Não atribuir venda a um Pin sem evidência da plataforma.
9. **Revisar validade:** conferir novamente preço e disponibilidade antes de republicar ou manter uma oferta ativa.

## Ficha de entrada de produto

| Campo | Preenchimento |
|---|---|
| Loja | Amazon / Mercado Livre / Shopee |
| Nome do produto | Nome exibido na fonte |
| Categoria | Ex.: informática, celular, eletrodoméstico |
| URL do produto | Página original |
| Link de afiliado | Link gerado no painel oficial |
| ID do produto | ASIN / MLB / ID Shopee, se disponível |
| Preço atual | Valor conferido |
| Preço anterior | Somente se exibido pela fonte |
| Comissão | Valor ou percentual exibido no painel |
| Imagem | URL/fonte autorizada |
| Disponibilidade | Disponível / indisponível / não confirmada |
| Conferido em | Data e hora |
| Observações | Restrições, cupom, prazo ou condição |

## Situação por plataforma

- **Amazon:** pode-se montar o link com a tag cadastrada a partir de um ASIN válido. Isso não fornece preço, estoque ou comissão. Conferir esses dados na conta/fonte antes de cadastrar.
- **Mercado Livre:** usar somente links e dados obtidos legitimamente no painel de afiliados. A busca pública testada retornou 403; não contar com coleta automática.
- **Shopee:** usar link de afiliado obtido no painel. A integração oficial segue pendente; não usar scraping nem presumir acesso à API.

## Primeira rodada de validação

- Começar com um lote pequeno de 5 a 10 produtos, não centenas.
- Misturar apenas produtos que tenham dados comerciais conferidos e link afiliado funcional.
- Publicar manualmente e observar cliques, salvamentos e vendas disponíveis.
- Não investir em anúncios nesta fase.
- Ao final de 2 a 4 semanas, revisar quais categorias e formatos tiveram sinais reais de interesse. Esse período é um teste inicial, não uma garantia estatística de resultado.

## Critérios para avançar

Avançar para maior volume somente se:
- os links estiverem sendo atribuídos corretamente;
- houver dados de desempenho acessíveis;
- o processo de atualização de preço não gerar retrabalho excessivo;
- houver sinais de tráfego qualificado ou vendas.

Se não houver resultado, ajustar seleção de produtos, criativos e palavras-chave antes de ampliar a operação.

## Limites atuais

- A entrada de ofertas ainda depende de pesquisa e conferência manual.
- A função de rascunho não gera a arte final nem publica no Pinterest.
- Publicação automática e coleta automática de métricas dependem de acesso e testes das integrações.
- O banco ainda não tem produtos, ofertas ou Pins reais cadastrados na última verificação.


## Validação de candidato antes de virar oferta

A tabela `product_research_candidates` agora também possui campos separados para:
- loja do programa afiliado;
- URL específica do produto;
- URL afiliada;
- preço verificado;
- comissão percentual ou em valor;
- disponibilidade;
- datas de verificação do produto e do vínculo afiliado;
- observações da revisão;
- referências ao produto e à oferta criados no catálogo operacional.

A pesquisa pública continua sendo apenas uma fila de candidatos. Um candidato só pode avançar para oferta quando os dados do programa afiliado forem confirmados e registrados. O preço observado em ranking externo não deve ser copiado como preço verificado.

Não há ainda uma interface administrativa autenticada para essa revisão nem conversão automática validada. A auditoria de 17/12/2026 confirmou que as tabelas consultadas não possuem políticas RLS específicas; portanto, não liberar acesso de escrita para `authenticated` sem antes definir e validar uma regra de administrador. A inclusão desses campos prepara o fluxo e mantém a separação entre pesquisa e oferta comercial.


## Painel administrativo

Acesse o painel em https://leoborrges.github.io/garimpo-ofertas/admin.html e entre com a conta administrativa do Garimpo.

Fluxo disponível:
1. Abrir um candidato da fila.
2. Conferir o produto e preencher loja, URL original, link afiliado, preço, comissão, disponibilidade e datas de verificação com dados do painel oficial da loja.
3. Salvar a validação.
4. Converter em oferta. O backend exige preço positivo, disponibilidade, URLs HTTPS, as duas datas de verificação e comissão positiva confirmada.
5. Gerar o rascunho do Pin e a arte PNG vertical. A arte é salva no Storage e também baixada no navegador.
6. Publicar manualmente no Pinterest enquanto o app não tiver Standard Access.

A conta administrativa precisa fazer novo login para receber o token com a permissão atualizada. Não compartilhe senha, token ou credenciais de API.
