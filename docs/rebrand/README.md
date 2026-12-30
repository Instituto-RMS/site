# Rebranding do Rio Maker Space

**Proposta para a branch `rebrand`** · Manter Zola e Tera. Extrair o documento compartilhado
do Kita e dar a cada página controle sobre a largura do conteúdo. A escolha entre Lism CSS
e Tailwind v4 fica aberta até comparar a página completa de Projetos nas duas opções.
Os oito projetos do desenho já existem no site.

## Prova de conceito disponível em `/projects/`

A listagem usa `templates/base.html`, parciais em `templates/partials/rms/` e CSS nativo
em `static/css/`. O tema, os blocos e as regiões do site ficam em `theme.css`, `blocks.css` e
`site.css`. A seção carrega `pages/projects.css` pelo campo `extra.stylesheet` de seu índice. O navegador carrega Lism 1.1.0 do jsDelivr e as fontes do Google.
A página segue a paleta clara do Stitch. Os detalhes dos projetos mantêm o tema anterior.

Para desenvolver essa página, basta `zola serve`. Para gerar o site, basta `zola build`.
O CSS legado já está versionado em `static/main.css`. O script `scripts/build.sh` e a CI
ainda executam o Tailwind para as páginas antigas. A comparação do redesign completo
com uma segunda versão em Tailwind segue em aberto.

## Referências do Stitch

Projeto **Rio Makerspace Rebrand Redesign** · `15701146040548343832` · 29/12/2026.
Os links abaixo abrem os HTMLs originais. A prévia no navegador depende do CDN do Tailwind
e do Google Fonts. O diretório `stitch/` fica fora do site publicado.

| Tela | Nó | Rota preservada | Entrada do Zola |
| --- | --- | --- | --- |
| [Home](stitch/screens/rms-home/RioMakerSpaceHome.html) | `node_1789288213891030793` | `/` | `content/_index.md` → `home.html` |
| [Projetos](stitch/screens/rms-projetos/RioMakerSpaceProjetos.html) | `node_17061888062701577938` | `/projects/` | `content/projects/_index.md` → `projects.html` |
| [Quem somos](stitch/screens/rms-quem-somos/RioMakerSpaceQuemSomos.html) | `node_9832871277531371155` | `/about/` | `content/pages/about.md` → `pages.html` |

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

## Estrutura proposta

A listagem de Projetos estende `base.html`, com seções de largura livre. As demais
páginas continuam em `index.html`, que aplica `prose`, `max-w-3xl` e espaço para o
sumário ao próprio `main`. Durante a migração, cada rota usa uma dessas duas bases.

```text
templates/
  base.html                 documento, head, header, injects, main e footer
  index.html                ponte para as páginas que ainda usam o layout do Kita
  home.html                 composição das seções de largura livre
  projects.html             abertura, catálogo e convite
  pages.html                páginas institucionais com sumário opcional
  project.html, event.html  detalhes existentes
  events.html, team.html    demais listagens existentes
  partials/
    head.html, header.html, footer.html
    side_toc.html           sumário gerado de page.toc
    rms/
      header.html, menu.html, logo.html, footer.html
      project_card.html     recebe project dentro do loop
    home/
      pillars.html          três cartões com foto
      activities.html       projetos e eventos
      community.html        parceiros e três formas de participar
  _components/              componentes usados no Markdown
  injects/                  integrações existentes, inclusive métricas
static/
  app.css                   entrada do Tailwind legado
  css/
    theme.css               tokens RMS, larguras e estilos globais
    blocks.css              componentes básicos reutilizáveis (b--)
    site.css                navegação e regiões compartilhadas (c--)
    pages/projects.css      regras exclusivas do catálogo
  main.css                  saída atual de bun run build
  images/                   fotos e ilustração usadas pelo site
```

1. Manter o documento em `base.html`, com um único `<main id="conteudo">`, o bloco
   `content`, metadados, idioma, injects e link de salto.
2. Preservar `index.html` enquanto os detalhes, eventos, equipe, taxonomias e 404
   dependerem do CSS do Kita.
3. Migrar `home.html` e `pages.html` para a nova base depois de adaptar os metadados
   para páginas e seções, os destinos de participação e os estilos de Markdown.
4. Manter a abertura e os trechos curtos no template da página. Extrair parciais quando
   houver repetição ou um conjunto de dados próprio. Preservar os componentes de conteúdo
   como `foto_responsiva`, `columns` e `gallery`. Revisar os arquivos herdados do Kita
   depois de verificar referências em templates, configuração e Markdown.

## Como montar cada tela

### Projetos

- Abertura centralizada de até 768 px com `section.title` e `section.content | safe`.
  Usar um contêiner para a descrição, pois o Zola já gera o parágrafo.
- Catálogo de até 1024 px com margens internas e intervalo de 24 px. A grade usa
  `l--autoColumns` com mínimo nativo de 20rem por cartão. Com a raiz em 16 px, duas
  colunas cabem a partir de 712 px. Iterar `section.pages` na ordem de `weight`. Manter o estado vazio.
  Se entrar paginação, usar `paginator.pages` com navegação entre páginas.
- Cartão branco com borda, raio de 16 px, título, descrição e faixa verde no rodapé.
  Usar `project.permalink` nos oito links “Ver detalhes” e incluir o título no nome
  acessível. No protótipo todos apontam para `#propor`, uma seção com link de e-mail.
  Reservar essa âncora para o convite “Tem uma ideia para construir junto?”.
- Manter tags no detalhe. O sync em `scripts/sync_notion/sections/projects.py` e o Sveltia
  em `static/admin/config.yml` produzem `extra.external_link`, enquanto o detalhe lê
  `extra.links`. Tratar a compatibilidade separadamente e validar os links antigos.
  O catálogo precisa apenas do Markdown atual, sem cadastro paralelo em TOML.

### Home

| Ordem | Composição | Fonte proposta |
| --- | --- | --- |
| 1 | Foto de abertura com sobreposição e “Onde curiosidade vira criação.”, altura mínima de 540/620 px | `extra.home.hero_image` e `hero_headline` |
| 2 | Dois parágrafos e botões para participar e explorar | Novo `extra.home.intro` e links internos |
| 3 | Comunidade & Juventude, Criação Aberta e Imersão Maker, em grafite, verde e azul | Substituir `pillar_images` e texto fixo por `[[extra.home.pillars]]` com título, texto, foto, alt e destino |
| 4 | Faixa ilustrada “Cultura de quem pensa com as próprias mãos” | Reaproveitar `practice_heading` e `practice_support` com a nova redação |
| 5 | Projetos e eventos em duas linhas com texto e foto na proporção 7/5 | `practice_projects` e `practice_events` com links para as seções do Zola |
| 6 | Parceiros e três convites para comunidade, escolas e apoio | `content/data/partners.toml`, `extra.home.community` e `final_ctas` com título e ícone |

As seis fotos `real_*.jpg` são idênticas, byte a byte, às de `static/images/` com nomes
sem `real_` e com hífens. Reutilizar essas fotos. Apenas a [faixa ilustrada](stitch/images/divider_maker_vector.jpg)
é nova. Na implementação, usar texto alternativo vazio se ela for apenas decorativa.

A Home desenhada omite os indicadores e a agenda dinâmica. Proponho ocultar esses blocos
na nova Home e manter os dados e a página de Eventos. Confirmar com a equipe se a agenda
deve continuar visível antes de retirar a lógica de próximos encontros.

### Quem somos

Manter “Sobre” como H1 e os sete H2 de `content/pages/about.md`, inclusive Espaço Memória.
Em telas a partir de 1024 px, dividir o contêiner de 1024 px em 8/12 para leitura e 4/12
para o sumário fixo durante a rolagem. Em telas menores, oferecer o sumário recolhível
antes do texto. Usar `page.extra.side_toc`, `page.toc` e seus filhos com os IDs gerados
pelo Zola. Por exemplo, o link para a equipe no texto atual usa `#quem-faz-o-rms`,
enquanto o desenho usa `#quem-faz`. Reservar espaço acima das âncoras para o cabeçalho.

Manter o conteúdo institucional existente até revisão editorial. O protótipo encurta
a história e a missão. Preservar as rotas próprias de história, missão e equipe no
submenu e os links internos em Markdown.

## Marca e navegação

Usar os mesmos valores do [tema do Stitch](stitch/tailwind.config.js) nas duas versões.
Mapeá-los para variáveis CSS no Lism e para `@theme` no Tailwind v4. Os scripts de CDN
ficam restritos às referências.

| Papel | Valor de referência |
| --- | --- |
| Marca e títulos | Orbitron 600/700, título principal 32/38 px no celular e 52/60 px no desktop |
| Texto e controles | Poppins 400/600, corpo 16/24 px e rótulos 14/20 px |
| Marca | Verde `#009946`, azul `#236192`, laranja `#FF671F`, grafite `#25282A` |
| Superfícies | Branco, fundo suave `#EFF1F3`, borda `#C5C7C9` |
| Ação principal | Verde `#006D30` e texto branco |
| Estrutura | Cabeçalho de 80 px, largura ampla de 1280 px, seções com 64 px verticais |

- Extrair o SVG repetido da marca para um parcial após validar a versão com a equipe.
  Trocar as fontes no `head` junto com os tokens. Conferir quebras de títulos longos.
- O branco sobre o verde da ação tem contraste de 6,50:1. No hover verde da marca cai
  para 3,72:1. Usar um verde mais escuro no hover para manter ao menos 4,5:1 nos rótulos
  conforme [WCAG 2.2, 1.4.3](https://www.w3.org/TR/2023/REC-WCAG22-20231005/#contrast-minimum).
- O Stitch oculta a navegação abaixo de 768 px. Manter menu móvel operável por teclado,
  foco visível e o submenu Sobre disponível sem depender do mouse. Conferir se logo,
  menu e dois botões cabem antes de exibir tudo na mesma linha.
- Manter `extra.menu` e `extra.contact`. Apontar “Explorar projetos” e “Ver eventos” das
  linhas da Home para `/projects/` e `/events/`. O desenho leva ambos a `#participar`.
  No rodapé, usar os perfis reais e ano dinâmico. O protótipo volta ao topo e fixa 2027.
- Preservar o WhatsApp configurado para participar até confirmar a mudança para e-mail
  sugerida no desenho. Manter e-mails distintos para escolas, parcerias e propostas.
- As três telas só especificam o tema claro. Preservar a preferência de tema atual
  durante a transição e validar uma paleta escura antes de aplicá-la às novas páginas.

## Estudo de Lism CSS

O [Lism](https://lism-css.com/en/docs/overview/) funciona com HTML e Tera sem React ou
Astro. Sua vantagem aqui seria padronizar composições com `l--stack`, `l--cluster` e
`l--columns`. O [pacote CSS](https://lism-css.com/en/docs/css-files/) permite testar apenas
as primitivas de layout, sem carregar outra base global junto do Tailwind.

Teste isolado no Chromium com Lism 1.1.0 e Tailwind 4.3.5. Usei os oito cartões do HTML
exportado, contêiner de até 1024 px incluindo 24 px de cada lado, intervalo de 24 px e
fonte de sistema. A tabela mostra o número de colunas. Nenhum caso teve rolagem horizontal.

| Estratégia | 360 px | 720 px | 767 px | 768 px | 1024 px | 1440 px |
| --- | --- | --- | --- | --- | --- | --- |
| Stitch e Tailwind `grid grid-cols-1 md:grid-cols-2` | 1 | 1 | 1 | 2 | 2 | 2 |
| Lism [AutoColumns](https://lism-css.com/en/docs/primitives/l--autoColumns/) com mínimo padrão de 20rem | 1 | 2 | 2 | 2 | 2 | 2 |
| Lism [Columns](https://lism-css.com/en/docs/primitives/l--columns/) com `--cols: 1` abaixo de 768 px | 1 | 1 | 1 | 2 | 2 | 2 |

A listagem atual usa AutoColumns com o mínimo nativo. Isso elimina a regra específica
de 768 px do protótipo. O rodapé também se adapta ao espaço disponível com `l--cluster`.
O e-mail e as redes sociais podem ocupar linhas distintas sem outra regra responsiva.

**Escolha em aberto** · As duas opções reproduzem a grade. Ajustar colunas, espaçamento
e pontos de quebra à mão faz parte da implementação em ambas.

### Próximo teste com a página completa de Projetos

Montar duas versões isoladas com os mesmos dados do Zola, fontes e destinos. Incluir
cabeçalho, menu móvel, descrição em Markdown, cartões, convite e rodapé. Cada versão
carrega só o CSS da sua opção e os estilos próprios do RMS.

- **Manutenção** · Alterar o espaçamento dos cartões e a cor de ação em cada versão.
  Comparar quantos arquivos precisam mudar, quais regras se repetem e se os parciais
  Tera continuam fáceis de ler.
- **Experiência** · Conferir as mesmas larguras, títulos longos, foco por teclado,
  contraste, tema escuro e fidelidade ao Stitch.
- **Integração** · Medir o CSS comprimido entregue pela página em condições equivalentes.
  Estimar separadamente o trabalho de migrar `@apply`, `prose`, componentes de Markdown
  e os scripts de build das páginas antigas.

## Ordem de implementação e aceite

0. **Comparação de CSS** · Executar o teste de Projetos e registrar a escolha antes de
   aplicar os estilos globais. Aproveitar a versão escolhida nas etapas seguintes.
1. **Base e marca** · Extrair o documento, manter a ponte do Kita e introduzir tokens
   sem alterar as cores das páginas antigas. Testar cabeçalho, submenu, rodapé e tema.
2. **Projetos** · Validar as oito páginas de destino, a grade, o estado vazio e a proposta
   por e-mail. Conferir títulos longos e alinhamento das faixas verdes.
3. **Home** · Validar fotos, contraste sobre as imagens, destinos de cada botão, parceiros
   e eventos de analytics. Aprovar textos e canais de contato.
4. **Quem somos** · Conferir todos os links do sumário, histórico, equipe, memória e as
   demais páginas que usam `pages.html`.
5. **Demais rotas** · Migrar detalhes, eventos, equipe e 404. Remover a ponte do Kita
   quando nenhuma página depender dela e revisar as instruções de manutenção.

Rodar `zola build` a cada etapa. Ao alterar o tema legado, executar também `bun run build` antes do Zola. Comparar com as referências a 360,
768, 1024 e 1440 px, inclusive com teclado e zoom a 200%. Verificar `/events/`,
`/sobre/equipe/`, um detalhe de cada seção e 404. O build inicial gera 20 páginas e
3 seções. A publicação fica fora deste plano.
