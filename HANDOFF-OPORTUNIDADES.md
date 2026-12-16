# Handoff completo: tela "Oportunidades" do Farol (réplica funcional)

Estado em 15/12/2026. Leia junto com `CONTEXTO-FAROL.md` (visão geral do produto). Este arquivo cobre **tudo** que foi feito na réplica da tela Oportunidades desde o primeiro pedido: decisões do usuário, regras, arquitetura, cada área da tela, modais, rota, restrições e testes. A sessão de origem é `session_01G9Yj4ydZwTZHc9r2qNGvuN`; o transcrito completo está em `/root/.claude/projects/-home-user-farol-cozi/0d219a1f-ca7e-5040-9c62-8e79ec745bd4.jsonl` (só existe naquele container).

## 1. O que é e onde está

- Pedido original: "replicar a tela Oportunidades do Farol, criando um HTML funcional via artefatos". Material enviado: prints, vídeos do sistema antigo, o zip `farol.cozimax.online` e protótipos HTML (`cards-dashboard-v2`, `seletor-compacto`, `afastamento-v8`).
- Entregável único: `oportunidades.html` (HTML, CSS e JS em um arquivo, ~2.500 linhas, dados fictícios embutidos). Raiz do repositório `lucasdssantos/farol-cozi`, branch `claude/nifty-hypatia-md1dwu`.
- Artefato privado: slug `a96cee24-a907-43ba-807a-050fd632f025`, https://claude.ai/artifact/MvSY6kP4DoxdcNzfaW4Q12. **Última versão: `1797361733-dc55` (seq 244).** Republicar com `publish_files` (`as: index.html`, `path: /home/user/farol-cozi/oportunidades.html`) e `base_version` = última versão. O usuário às vezes precisa de Ctrl+F5.
- Push: `git push -q origin claude/nifty-hypatia-md1dwu`. **Não criar PR** sem pedido.
- Commits terminam com `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` e `Claude-Session: https://claude.ai/code/session_01G9Yj4ydZwTZHc9r2qNGvuN`. Hook de Stop cobra commit/push de arquivos soltos; apague `*.png` da raiz antes do `git add -A`.
- Privacidade: a página tem nomes de clientes reais; o artefato é privado. Não mandar dados do usuário a serviços externos.

## 2. Como trabalhar com este usuário (leia antes de mexer)

- Fala **português do Brasil**; responda sempre em pt-BR.
- Muito sensível a gosto: alinhamento, contraste, hierarquia, proporção ("Muito cuidado com coisas desalinhadas, com cara de erro. É pra ter bom gosto."). A meta é **UX/UI melhor**, não cópia literal do sistema antigo ("não precisamos fazer uma cópia"), mas ele compara tudo com prints/vídeos do antigo e reclama quando a hierarquia piora.
- **Hierarquia é indispensável em todo o sistema** (títulos, subtítulos, texto, notas com peso e cor diferentes). Já houve varredura geral.
- **Compare antes de mudar.** Pedido amplo ou "não gostei": comparar antigo x nosso, **definir plano (Plan Mode)**, só depois implementar. "NÃO FAZ AINDA" e "ESTAMOS DISCUTINDO" = parar e discutir. Feedback vago: `AskUserQuestion`. Quando eu "só copiei" ou "chutei", ele reclama ("faça o que eu peço", "Mas aí só copiamos...").
- Ciclo de cada pedido: implementar, **testar no navegador** (Playwright), commitar, push, republicar, responder em pt-BR dizendo o que mudou e o que **não** foi verificado.
- "Exagerou" = reduzir. "Tem coisas que se autodescrevem e não precisam de tooltip."
- Ele manda prints marcados e vídeos; extraia quadros com `ffmpeg -i video.mp4 -vf fps=1/3 f%02d.png` para ver o antigo.

### Regras fixas de estilo
- **Sem separadores tipográficos** (`·`, `|`, `•`) como divisor. Em linhas como código e cidade usa-se divisor de UI ou `Cidade/UF`.
- **Sem travessão (—) desnecessário** em textos escritos por mim (inclusive nos tooltips de definição). "—" isolado como valor vazio é aceito.
- **Ícones Lucide** (trocou de Phosphor/Tabler para Lucide a pedido), embutidos como CSS mask em data-URI (`.ph-NOME`), traço 2.25, sem dependência externa. Cuidado com proporção e alinhamento (ele já reclamou de ícones "desproporcionais", "desalinhados", relógio, "i"). Fonte dos SVGs: `/tmp/claude-0/s/324354263230/scratchpad/lu/node_modules/lucide-static/icons`. Receita: tirar comentários/width/height/class, `stroke-width='2.25'`, aspas simples, URL-encode, inserir antes do marcador `/* ajuste fino de proporção dos ícones Lucide */`. Nada de ícone fora do pacote.
- Tipografia **Figtree**. Controles com raio padrão `--r-ctl` (10px), sem mistura de pílulas e cantos suaves; "pontas bicudas" foram corrigidas. Alvos de toque e alturas consistentes (`--ctl:36px`, `--ctl-sm:32px`; "em desktops menores os botões estão mais altos sem motivo" foi corrigido).
- Layout desktop-first: validar em 1366×768 e 1440×900, sem quebra a partir de 1280×720.
- Vermelho é erro/alerta/ação principal da marca, não decoração (nem gráfico todo vermelho, nem asterisco). Verde bom, laranja meio-termo.
- **Tooltips rápidas em todo o sistema (regra)**: espera de 70 ms (`TIP_DELAY`) e troca instantânea entre tooltips vizinhas (<500 ms). Nunca voltar a 350 ms.
- **Cabeçalho (regra)**: título da página sem ícone; o conteúdo do cabeçalho alinha com as margens do conteúdo (esquerda e direita). A largura da barra de rolagem (`--sbw`) é medida na área visível (`#main` ou `#admMain`); telas novas devem ser incluídas em `sbwUpdate`.
- Sem tooltip que repete texto visível, sem dropdown nem scrollbar nativos (tudo customizado com o visual do sistema, com busca nos dropdowns longos).
- Gamificação da tela de rota foi **recusada**.
- Tokens (`:root`): `--bg:#faf5ee --paper:#fffaf4 --card:#fffefc --ink:#2a1f1b --ink-2:#55453f --mute:#6f6159 --line:#eadfd4 --line-strong:#dccdbf --muted-bg:#f8eee2 --red:#dc2626 --red-soft --red-line --wine:#7f1d1d --green:#15803d --on-accent:#fff`, `--r-sm/--r-md/--r-ctl`, `--s-1..--s-5`. O visual dos cards segue o protótipo `cards-dashboard-v2` aplicado ao design system (usuário sentia tudo "frio e quadrado" e pediu cantos mais arredondados e calor).

## 3. Arquitetura do `oportunidades.html`

- Dados: `DATA` (clientes fictícios, ~56), `PROSPECTS` (6, com `fan` = nome fantasia), `ALL = rows.concat(PROSPECTS)`, `GEO` (53 cidades, lat/lon), `mkData(x)` e `cdData(x)` (dados de mercado/cliente estáveis por semente `rngf`), `CONSULTORES`, `CITIES`, `TAB_COUNTS`.
- Estado: `S={tab,sit,cons,city,q,sort,opp,conc,temp,grp,page,per,view,route(Set),chip}`; `CD` (modal de cliente: período, comparar com rede, etc.); `RT` (rota); `REQ` (afastamentos solicitados); `MV` (mapa SVG).
- Núcleo: `filtered()`, `render()/draw()`, `rowCells(x)`, `whyHtml(x)`, `tabsHtml()`, `citiesHtml()`, `clearF(k)`, `toast(m, undo)`, `grpData/grpBase`, `OPG/OPL/OPS`.
- Preferências em `localStorage` (com try/catch): `farol-menu` (menu aberto/recolhido), `farol-onde` (painel "Onde ir"), `farol-rota` (rota salva).

## 4. Tela principal (lista)

**Layout geral**
- Menu lateral: ícones Lucide; **a pessoa escolhe aberto ou recolhido** (o botão alterna e mostra estado ativo/inativo); recolhido (rail) mostra tooltips dos ícones; clicar na borda do menu recolhido abre; scroll do menu fino e discreto, parte inferior (instalar, notificações, configurações, sair) fixa; espaço entre logo e topo ajustado. Em telas pequenas vira gaveta com scrim e o botão de menu fica junto do campo de busca; **em telas grandes o botão de menu fica perto do menu, não colado à busca**.
- Cabeçalho: busca (`Cidade, CNPJ, nome ou código…`, sem brilho vermelho ao focar, borda no mesmo raio dos controles), botão **Rota** com contador, usuário. Busca e conteúdo alinhados às laterais da área útil.
- Conteúdo usa mais espaço da tela (largura útil ampliada), com `scroll-padding` e sem rolagem dupla.

**"Onde ir"** (painel recolhível, preferência salva): título + resumo ("As 5 primeiras cidades concentram N dos M clientes com ação"), ordenar por (chips), carrossel de cidades com cards (cada um mostra o valor **"Em jogo"** e indicador de parado, entendendo que "parado" é o cliente mais parado da cidade e não a cidade toda), última card com continuidade visual no carrossel, legenda "Mostrando as X cidades com mais clientes pedindo ação. Use o filtro de consultor ou a busca por cidade para estreitar." Não aparece em Prospects nem no modo mapa.

**Abas:** Para hoje, Ação agora (N), Toda a carteira (N), Prospects (N). Cada aba tem comportamento e colunas diferentes (o usuário insistiu, "olhe principalmente 'por que agora'"):
- **Para hoje:** linha 1 do "por que agora" com tag do orçamento em aberto + valor + data; depois severidade e ritmo habitual.
- **Ação agora:** só dois tipos de status; texto direto ("sem compra" + compra prevista), severidade fixa alta quando sem compra; **não mudar para laranja**.
- **Toda a carteira:** todos os status (inclusive sem status/sem oportunidade, "—"); débito vencido só aparece aqui ou na busca; texto "compra prevista em N dias/hoje/amanhã".
- **Prospects:** sem Situação, com filtro "Só quem compra da concorrência"; tags Prospect e Concorrência; modal mais enxuto.
- Observou-se que o botão Rota e os 3 pontinhos mudavam de lugar ao trocar de aba: as colunas foram estabilizadas.

**Filtros** (`.filt`): Situação (Todos/Ativos/Inativos), Temperatura (Quente/Morno/Frio, só com Inativos), Consultor (dropdown customizado com busca, mostra nome e código com reticências), Cidade (via card ou busca), "Mostrar só" dinâmico por situação (`OPS`), Refinar concorrência (prospects), grupo econômico (o botão do prédio na linha **filtra a lista** pelos CNPJs do grupo; ids demo `x.gid`). Linha "**Mostrando N clientes** aba" à direita (empilhada só em Toda a carteira + Inativos). **Chips de filtros ativos** com "Limpar tudo" só aparecem quando há filtro. Trocar de aba zera `opp, conc, temp, grp`. A faixa fixa de "Mostrando" foi rejeitada.

**Tabela** (visões Lista, Cards e Mapa; seletor de ordenação):
- Colunas: Empresa (nome clicável, botão de grupo, `cód. X`, `Cidade UF` com divisor; nome fantasia só no modal), **Status** (bolinha colorida + `Frio/Morno/Quente/Ativo`, sem pílula nem `·`, texto de tempo embaixo sem repetir "sem compra", alinhado), **Oportunidade** (tag), **Por que agora** (hierarquia em 2 ou 3 linhas, **não encurtar a informação**; ele rejeitou barras e versões "perdidas"), Última compra (com nota do grupo e selo), valor "Em jogo", **Rota** e menu de 3 pontos (Ver cliente = mesmo que clicar a linha; Copiar código; copiar só se houver código em prospect).
- Status/Oportunidade/Por que agora foram puxadas à direita para dar espaço ao nome. Colunas com alinhamento à esquerda do título. Nota e valor secundário têm peso e cor menores que a informação principal (`nota`).
- Paginação com "N a M de T clientes". Exportar: botão **Exportar** com menu (Planilha copia TSV, PDF abre impressão); ícones uniformes.
- Botão "i" ao lado de Oportunidade abre **modal** longo ("Sobre as oportunidades") com botão Fechar, incluindo "Débito vencido" (status ativado) e nota sobre o ritmo.

**Rota na lista:** clicar "Rota" na linha só alterna `S.route` e ativa o botão Rota do cabeçalho com a contagem (sem minimenu).

**Mapa** (visão Mapa): SVG do Brasil (`BR_D`) ou Leaflet se disponível, pins por cidade, popover do cliente (`mpop`), legenda, filtros respeitados. Houve bug de deslocamento da tela ao alternar lista/mapa, corrigido.

## 5. Componentes transversais

- **Tooltips** (sistema próprio, `AUTO`, `find/show/place`): dois tipos definidos pelo usuário. (1) **Clássico**: balãozinho com "perninha", curto e direto, para botões de ícone sem descrição. (2) **De definição**: para termos (ex.: "Reativar", "Comprou recentemente"), texto explicativo (`TAGS`), sem travessão. Não colocar tooltip onde o texto já se explica. Funcionam sobre modais (popover top-layer) e nos ícones do menu recolhido.
- **Popover de informação** (ícones "i", abrem por **clique**, não hover; `ipop`, textos em `TXT`). No perfil do cliente os "i" seguem os prints.
- **Toast**: bottom-center, popover, cores por tipo (sucesso/erro/info via `--tc-*`), com Desfazer opcional, acima de modais.
- **Fechar de modais**: mesmo botão do modal "Sobre as oportunidades", padronizado.
- Estados vazios, foco visível, `aria-*`, responsividade até celular (cards no lugar da tabela ≤700px).

## 6. Modais

**Cliente (`cdRender`)** — a versão com mais iteração:
- Cabeçalho: razão social (copiar razão social), CNPJ formatado (copiar CNPJ), código, cidade/UF, consultor, classe (selo **S/A/B/C** com cores do sistema antigo), rede/grupo com **switcher** (loja / rede) e modo **"comparar com a rede"** que faz **todos os cards trazerem insight comparativo** (ticket médio, participação no faturamento, último faturamento da rede, etc.). Rótulos com `:` ("Rede:", "Consultor:", "CNPJ:"); menu "copiar resumo" com o mesmo padrão. Ícone de loja (não de pessoa).
- **Seletor de período** compacto (conceito `seletor-compacto`): atalhos, relativo (N dias/meses), intervalo por datas, "tudo"; mexeu em "dia/mês" com botões proporcionais e sem clique extra.
- Cards (crédito "Crédito", "Loja"), **Evolução mensal** (gráfico de colunas com base reta, linhas pontilhadas de fundo, ano anterior, sem tudo vermelho), comparativo **Ano x Ano** com insight, pedidos/itens com desconto ("Desc.") em coluna própria e **valor unitário líquido**, abas Metas/notas, **"Por dimensão" em accordion** (Material, Segmento, Tipo, linhas e top produtos), barras retangulares altas, "X% do total" ao lado do valor.
- Deixado como está por decisão do usuário quando perguntei sobre aplicar o novo padrão de cabeçalho: **"DEIXA DO JEITO QUE TÁ"**.

**Prospect (`cdRenderProspect`):** largura 880px; razão social e nome fantasia (itálico, só se diferente), CNPJ clicável ("CNPJ: número" peso 600), pílulas Prospect e Dados de Mercado, "Cidade, UF"; botão **Ver no Google** à direita do cabeçalho; aviso de **compras de concorrentes diretos** em linha única (a versão original; as redesenhadas foram rejeitadas); modal bem mais enxuto que o de cliente. Copiar código só se houver código.

**Solicitar afastamento (`afOpen`)**, reconstruído a partir do `afastamento-v8.html`: 680px; alerta "O cliente continua comprando no mercado!" quando última compra ≤ 90 dias; seção "Dados de mercado" (3 estatísticas com divisores, aviso de concorrente à direita); dois estados (com e sem dados de mercado); 7 chips de motivo em 2 linhas; texto opcional com chip padrão, **mínimo de 10 caracteres** para "Outro motivo" ou sem chip; foco do campo limpo (uma borda só); rodapé com fundo `--paper`; mobile 2 colunas.

## 7. Tela de Rota (`#rview`, bloco JS "tela de rota")

Referência: vídeo antigo `9ee47b80-Rota.mp4` (Mapbox de ruas, lista estreita, selecionada com borda vermelha + Check-in/Enriquecer, botão flutuante "Traçar/Recalcular Rota"). Evolução: v1 (card da próxima parada, OSRM, prévia) → v2 (mapa embutido, lista única) → **v3 atual, mais próxima do antigo**.
- Abre pelo botão Rota; esconde o cabeçalho do app. Sem paradas: estado vazio com **"Montar rota de exemplo"** (clientes até 260 km de Botucatu).
- Cabeçalho: Voltar, "Rota ativa", "0/6 visitados"; Salvar rota, Limpar (confirma), Encerrar rota (confirma, e se há pendentes avisa); menu "⋯" com **Otimizar ordem** e **Abrir no Google Maps** (no mobile também as 3 ações). Barra fina com "N paradas" e "X km e Y min restantes".
- Lista (300px): nº, nome, endereço, km/tempo do trecho. Parada selecionada (padrão: primeira pendente) abre com borda vermelha: **Check-in** (qualquer ordem), Navegar, Enriquecer, **lixeira** (remover com Desfazer; antes era "×" e confundia com fechar). Arrastar pela alça ou Alt+↑/↓. Concluídas recolhidas com Desfazer. Toast "Visita registrada" com Desfazer.
- **Otimizar:** vizinho mais próximo mantendo os visitados; mostra nova ordem + barra "Esta ordem economiza X km e Y min" com Aplicar/Descartar; sem ganho só avisa.
- Mapa Leaflet: **base embutida** (27 estados IBGE simplificados `BR_ST`, grade, ~100 cidades `RC_CIDADES`) que funciona sem internet; ao carregar o primeiro tile CARTO a base sai. Trajeto azul-violeta (`#5b5bd6`) com contorno branco, feitos em cinza, pins 24px, selecionado com anel e rótulo.
- Trajeto: OSRM público (`rGetRoute`, cache `RC`, debounce 300 ms, timeout 8 s). Sem rede: curva estimada e pílula vermelha **"Recalcular rota"** no rodapé do mapa. **O OSRM público recebe as coordenadas dos clientes: trocar por serviço contratado em produção** (nota no código).
- Mobile (≤900px): mapa em cima, lista embaixo, barra fixa Check-in/Navegar (≥44px), toast sobe (`body.inrota`).
- Check-in é simulado (sem GPS). Gamificação recusada.

## 8. Restrições do ambiente (aprendidas caro)

- O artefato roda sob CSP: **imagens e fetch externos são bloqueados**. Dentro do artefato nunca aparecem mapa de ruas nem OSRM; só Leaflet (scripts do unpkg são permitidos) e o desenho embutido. Para o usuário ver o mapa real, ele abre o `oportunidades.html` localmente (já enviado).
- Sandbox do Claude: `unpkg.com`, cartocdn e OSRM bloqueados. Em testes, Leaflet vem do tarball local `/tmp/claude-0/s/324354263230/scratchpad/lf/package/dist/` e tiles/OSRM são simulados com `page.route`.
- Dados demo espalhados pelo Brasil geram totais enormes; a rota de exemplo regional contorna isso.

## 9. Testes (Playwright, rodar de dentro do scratchpad `/tmp/claude-0/s/324354263230/scratchpad/`)

Os scripts não estão no repositório (scratchpad pode ser limpo). Esperados:
- `sp.js`: `grep -c "covered 0"` = **2**. `sp3.js`: `ov 0 []`. `ft2.js`: fluxo de filtros, `err []`. `st2.js`: contagem empilhada (16 em Todos/Ativos, 32 em Inativos).
- Rota: `rt3.js` (artefato sem rede, rede liberada, mobile), `rm.js` (remover + Desfazer). Modais: `af9.js` (afastamento), `pk2.js` (prospect). Menu: `tp.js` (tooltips do rail).
- Depois de mexer em UI: `.claude/skills/impeccable/scripts/impeccable detect --json --changed`. Achados atuais (padding de `.dh`, paleta creme, `rmenu` em `.app` com overflow) são antigos e aceitos.
- Skills do projeto: `impeccable` (auditorias, modo Operate) e `web-design-guidelines`. As auditorias já foram feitas e os itens P1 a P3 aplicados.

## 10. Pendências e ideias não pedidas (não fazer sem perguntar)

- Remover o `#dlg` antigo "Rota de visitas" (não usado).
- Dados reais no lugar dos fictícios; nome fantasia na lista e na busca; id do grupo na busca.
- Mapa de ruas dentro do artefato é **impossível** (CSP); se essencial, hospedar a página fora do artefato.
- Impeccable: há versão nova (v4.13.16; instalada 4.13.8). Mencionar uma vez ("Update now? Roda `npx impeccable update`") e **não** rodar sem pedido. Não existe `PRODUCT.md`: oferecer `/impeccable init` depois de entregas.
- Aguardar o feedback do usuário ao abrir o arquivo local da rota (última resposta dele: "OK").

## 11. Linha do tempo resumida

1. Réplica inicial + pacote de ícones (Phosphor) + restaurar o visual de conteúdo inicial; auditorias Impeccable e web-design-guidelines com correções P1 a P3; tipografia Figtree; layout desktop-first; menu lateral recolhível e preferência.
2. Cabeçalho, busca, alinhamentos e raios; chips de filtro ativo; "Onde ir", carrossel, cards no estilo `cards-dashboard-v2`.
3. Tabela: Status, Oportunidade, Por que agora (várias iterações), colunas por aba, Prospects; exportar, dropdown de consultor com busca, paginação.
4. Tooltips (clássico e de definição), popover/modal de informação, toasts, tema de ícones Lucide.
5. Modal de cliente (período, gráficos, rede/grupo, insights, dimensões), modal de prospect, solicitar afastamento.
6. Filtros (temperatura, mostrar só, grupo, chips), contagem "Mostrando".
7. Tela de Rota em três rodadas (ver seção 7).
