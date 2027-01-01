# Rebranding do Rio Maker Space

## Retomada na branch `rebrand`

A arquitetura escolhida é Zola 0.23.6+, Tera e Lism CSS 1.1.0 via jsDelivr.
O Lism entra como CSS pronto com as fontes Orbitron e Poppins. As rotas em migração
usam o tema claro do Stitch. As demais ainda carregam o Kita com Tailwind.

| Rota | Estado | Entrada e template |
| --- | --- | --- |
| `/` | Migrada desde o commit `babd5c4` | `content/_index.md`, `templates/home.html` |
| `/projects/` | Migrada desde o commit `9bf9d12` | `content/projects/_index.md`, `templates/projects.html` |
| `/about/` | Migrada desde o commit `babd5c4` | `content/pages/about.md`, `templates/institutional.html` |
| `/events/` | Migrada desde o commit `babd5c4` | `content/events/_index.md`, `templates/events.html` |
| `/projects/<slug>/` e `/events/<slug>/` | Migradas na árvore de trabalho | `templates/project.html` e `templates/event.html` estendem `templates/detail.html` |
| `/sobre/nossa-historia/` e `/sobre/missao-valores/` | Migradas na árvore de trabalho | `content/pages/`, `templates/institutional.html` |
| `/sobre/equipe/` | Migrada na árvore de trabalho | `content/pages/equipe.md`, `templates/team.html`, `content/data/team.toml` |
| Taxonomias e 404 | Legado | Templates que estendem `templates/index.html` |

Confira `git status` e `git diff` antes de retomar. O commit `a37365f` guarda os
primeiros arquivos de referência. Use este guia e o [AGENTS.md](../../AGENTS.md) como
referência. `.agents/` e `.lism/` contêm skills e anotações locais, e o guia
independe desses diretórios ou de arquivos em `/tmp`.

## Referências do Stitch

Projeto **Rio Makerspace Rebrand Redesign** · `15701146040548343832` · 29/12/2026.
Os links abaixo abrem os HTMLs originais. A prévia no navegador depende do CDN do Tailwind
e do Google Fonts. O diretório `stitch/` fica fora do site publicado.

| Tela | Nó | Rota preservada | Entrada do Zola |
| --- | --- | --- | --- |
| [Home](stitch/screens/rms-home/RioMakerSpaceHome.html) | `node_1789288213891030793` | `/` | `content/_index.md` → `home.html` |
| [Projetos](stitch/screens/rms-projetos/RioMakerSpaceProjetos.html) | `node_17061888062701577938` | `/projects/` | `content/projects/_index.md` → `projects.html` |
| [Quem somos](stitch/screens/rms-quem-somos/RioMakerSpaceQuemSomos.html) | `node_9832871277531371155` | `/about/` | `content/pages/about.md` → `institutional.html` |

Para consultar as telas novamente, dentro de `docs/rebrand/stitch/` e com login ativo, use
o comando abaixo. Ele imprime o resultado em JSON. A configuração e as imagens podem ser
consultadas com o mesmo comando usando os caminhos relativos de `stitch/`.

```sh
npx @google/stitch batch-get file \
  screens/rms-home/RioMakerSpaceHome.html \
  screens/rms-projetos/RioMakerSpaceProjetos.html \
  screens/rms-quem-somos/RioMakerSpaceQuemSomos.html \
  --project 15701146040548343832 --json
```

## Arquitetura aplicada

- `templates/base.html` é o documento das páginas Lism. O bloco `content` fica
  dentro de `main#conteudo`. O head compartilhado identifica o layout, resolve
  metadados de página ou seção, e lê `extra.stylesheet` quando presente.
- `templates/partials/rms/` contém cabeçalho, menu, marca, rodapé, cartão de
  catálogo e sumário. O menu móvel usa popover nativo, o submenu Sobre usa
  `details` e a rota atual recebe `aria-current="page"`.
- `static/css/theme.css` guarda tokens de marca, medidas e tipografia.
  `blocks.css` define blocos reutilizáveis como `b--btn`, e `site.css` cuida
  de regiões compartilhadas, incluindo o texto e o sumário das páginas de leitura.
  `catalog.css` atende Projetos e Eventos. `pages/home.css` guarda as exceções da Home.
- Preferir primitiva e Property Class à declaração própria, e token existente a
  valor ad hoc. Reservar `c--` para seletores com função. Manter o arranjo e os
  blocos principais do Stitch, mesmo quando for possível simplificar a composição
  responsiva no código. Conferir a tela inteira além de testar os breakpoints.
- A ação “Quero participar” aponta para `extra.contact.whatsapp_url` em todas as
  instâncias. O cabeçalho tem um botão de participação. Contato de escola e
  proposta de projeto usam e-mail. Perfis, contato e ano do rodapé vêm da
  configuração ou da data do build. Os créditos usam `-ta:right`.

## Padrões por página

### Projetos

- Os cartões usam `section.pages`, na ordem de `weight`, e `l--autoColumns` com
  mínimo nativo de 20rem. O layout responde ao espaço disponível. O catálogo
  oferece estado vazio e usa `project.permalink` em cada “Ver detalhes”, com
  o título no nome acessível.
- O convite “Tem uma ideia para construir junto?” mantém o link de e-mail
  “Propor um projeto”. A âncora antiga `#propor` foi removida a pedido do usuário.

### Eventos

- A listagem usa Projetos como referência visual. As duas páginas compartilham
  `partials/rms/catalog_card.html`, `css/catalog.css` e a grade `l--autoColumns`.
  Eventos acrescenta a data, preserva `extra.cta_label` quando definido e
  inclui um convite pelo WhatsApp.
- O Zola ordena do mais recente para o mais antigo e entrega dez eventos por
  página. Os links de navegação aparecem quando há mais de uma página. Cada
  cartão leva ao detalhe do evento. Registros com a sentinela `2099-12-31`
  mostram o texto editorial ou “Data a marcar”.

### Detalhes de projetos e eventos

- `detail.html` concentra o cabeçalho, as tags, a leitura do Markdown e o
  sumário. Reaproveita o layout de leitura de Quem somos, com sumário acima do
  texto em contêineres estreitos e ao lado a partir de 800 px.
- Eventos exibem data e local. O detalhe e a listagem compartilham a formatação
  de data, inclusive para registros sem data definida. Nas galerias, as fotos
  lado a lado têm colunas iguais e recorte quadrado com `l--frame`. A composição
  empilha quando falta espaço, seguindo o limite nativo de `l--switchColumns`.
  As fotos de largura inteira mantêm o enquadramento original.
- Projetos usam `extra.links` quando preenchido e recorrem a
  `extra.external_link` nos itens do CMS. Eventos priorizam `extra.cta_url`
  e recorrem a `extra.external_link`, usando `extra.cta_label` quando definido.
  Os endereços antigos de BEC, UIARA e Arduino Day 2025 retornam 404 e foram
  limpos no Markdown. Se ainda estiverem cadastrados no Notion, o próximo sync
  pode reintroduzi-los.

### Home

| Seção | Padrão aplicado |
| --- | --- |
| Abertura | Foto escurecida da comunidade e título centralizado |
| Apresentação | Dois parágrafos em uma seção própria, com links para o WhatsApp e para `#projetos` |
| Pilares | Cartões em grafite, verde e azul. Texto acima da foto e links para `#comunidade`, `#projetos` e `#eventos` |
| Cultura maker | Faixa verde com `static/images/maker-divider.jpg`, copiada da referência |
| Projetos e eventos | Uma linha por tema, com texto à esquerda e foto à direita quando houver espaço. Os botões abrem as seções reais |
| Comunidade | Parceiros, depoimentos opcionais e ações para participar, levar o RMS à escola e conversar com a equipe |

`zola.toml` guarda o conteúdo editável em `extra.home`. Os parceiros e
depoimentos vêm de `content/data/partners.toml`. As fotos dos pilares e das
linhas de Projetos e Eventos são geradas com
`resize_image(..., width=752, height=423, op="fill", format="webp", quality=85)`.
Cada quadro tem `l--frame -ar:16/9` e a imagem declara as dimensões retornadas
pelo Zola. Esse recorte deixa as fotos alinhadas e encurta as linhas de atividade.
As imagens derivadas aparecem no build e os arquivos de origem ficam em
`static/images/`.

A Home consulta a seção Eventos e mostra os três próximos encontros por ordem
cronológica, quando existirem, usando o dia atual em São Paulo e excluindo a
sentinela `2099-12-31` dos eventos com data a marcar. O arquivo de
métricas `content/data/stats.toml` permanece para consulta. A tela preserva a
foto da abertura do Stitch, mesmo que ela apareça escura ou ausente em algumas
capturas da referência. O contato de cocriação usa “Conversar com o RMS”.

### Sobre

- Quem somos, Nossa história e Missão e valores usam `institutional.html`.
  Quem somos apresenta o RMS e aponta para as páginas específicas. Nossa
  história e Missão e valores ativam o sumário com `page.extra.side_toc`.
  Os IDs dos títulos vêm do Zola.
- O sumário aparece antes do texto em larguras estreitas. A partir de 800 px
  de largura interna do contêiner, ocupa a coluna lateral e fica fixo durante
  a rolagem. Os links de âncora têm espaço acima para o cabeçalho.
- Equipe usa `team.html` e a mesma grade responsiva dos catálogos.
  Títulos e descrições dos grupos ficam em `content/pages/equipe.md`, e os
  perfis continuam no arquivo `content/data/team.toml` do Sveltia.
  O template omite grupos vazios e mostra iniciais quando falta foto.

## Próxima rota e pontos em aberto

Migrar taxonomias e 404. Remover o caminho de build do Tailwind após verificar
que todas as rotas foram migradas.

## Validação

Para Lism, rodar `zola build`, `zola check --skip-external-links` e
`git diff --check`. Conferir a prévia local com Browse MCP quando o usuário
tiver iniciado o servidor. Testar layout estreito e largo, navegação por teclado,
links, cabeçalho fixo, imagens e estados vazios. O build validado tem 20 páginas
e 3 seções. Ao mexer no CSS legado, rodar `bun run build` antes de Zola.

O CSS Tailwind gerado em `static/main.css` segue versionado. O script
`scripts/build.sh` e o workflow de Pages ainda usam Bun para essas rotas.
Durante a migração, conferir também um detalhe, `/events/`, `/sobre/equipe/`
e 404 depois de alterar a base ou o head.
