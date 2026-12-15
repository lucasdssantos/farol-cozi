# Handoff: tela "Oportunidades" do Farol (réplica funcional)

Estado em 15/12/2026. Leia junto com `CONTEXTO-FAROL.md` (visão geral do produto). Este arquivo cobre só a réplica da tela **Oportunidades**, o que foi decidido, como o código está organizado e como trabalhar com o usuário.

## 1. O que é e onde está

- Entregável único: `oportunidades.html` (HTML, CSS e JS em um arquivo, dados fictícios embutidos). Raiz do repositório `lucasdssantos/farol-cozi`, branch `claude/nifty-hypatia-md1dwu`.
- Publicado como artefato privado: slug `a96cee24-a907-43ba-807a-050fd632f025`, https://claude.ai/artifact/MvSY6kP4DoxdcNzfaW4Q12. **Última versão publicada: `1797361733-dc55` (seq 244).** Para republicar: `publish_files` com `base_version` = última versão. O usuário às vezes precisa de Ctrl+F5.
- Push: `git push -q origin claude/nifty-hypatia-md1dwu`. Não criar PR sem pedido.
- Commits terminam com `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` e `Claude-Session: https://claude.ai/code/session_01G9Yj4ydZwTZHc9r2qNGvuN`. Um hook de Stop cobra commit e push de arquivos soltos; apague `*.png` da raiz antes do `git add -A`.
- Privacidade: a página tem nomes de clientes reais; o artefato é privado.

## 2. Como trabalhar com este usuário (importante)

- Fala **português do Brasil**; responda sempre em pt-BR.
- Muito sensível a gosto visual: alinhamento, contraste, hierarquia, proporção. "Muito cuidado com coisas desalinhadas, com cara de erro." A meta é **melhor UX/UI**, não cópia literal do sistema antigo.
- **Compare antes de mudar.** Quando o pedido é amplo ou ambíguo ("não gostei", "melhore"), ele quer: comparar o antigo com o nosso, **definir um plano** (Plan Mode) e só então implementar. Respostas como "NÃO FAZ AINDA" ou "ESTAMOS DISCUTINDO" significam parar e discutir. Para feedback vago, pergunte com `AskUserQuestion` o que pesa.
- Cada pedido aprovado: implementar, testar no navegador, commitar, dar push, republicar, responder em pt-BR com o que mudou e o que **não** foi verificado.
- "Exagerou" = reduzir. Evite excesso de elementos.

### Regras fixas de estilo
- **Sem separadores tipográficos** (`·`, `|`, `•`) como divisor de layout.
- **Evite travessão (—) em textos escritos por mim.** "—" isolado como valor vazio é aceito.
- **Ícones Lucide**, embutidos como CSS mask em data-URI (`.ph-NOME`), traço 2.25, sem dependência externa. Fonte dos SVGs no scratchpad (`lu/node_modules/lucide-static/icons`). Para novos ícones: tirar comentários/width/height/class, `stroke-width='2.25'`, aspas simples, URL-encode, inserir antes do marcador `/* ajuste fino de proporção dos ícones Lucide */`.
- Controles com raio `--r-ctl` (10px). Vermelho é só erro/alerta/ação principal da marca, não decoração.
- Sem tooltip que só repete o texto visível. Sem dropdown ou scrollbar nativos.
- Gamificação foi **recusada** pelo usuário para a tela de rota.
- Tokens (`:root`): `--bg:#faf5ee --paper:#fffaf4 --card:#fffefc --ink:#2a1f1b --ink-2:#55453f --mute:#6f6159 --line:#eadfd4 --line-strong:#dccdbf --muted-bg:#f8eee2 --red:#dc2626 --red-soft --red-line --wine:#7f1d1d --green:#15803d --on-accent:#fff`, `--ctl:36px`, `--ctl-sm:32px`, `--s-1..--s-5`.

## 3. Arquitetura do `oportunidades.html`

- Dados: `DATA` (clientes fictícios), `PROSPECTS` (6 prospects; campo `fan` = nome fantasia), `ALL = rows.concat(PROSPECTS)`, `GEO` (53 cidades com lat/lon), `mkData(x)` (dados de mercado derivados).
- Estado: `S={tab,sit,cons,city,q,sort,opp,conc,temp,grp,page,per,view,route(Set),chip}`. `CD` = estado do modal de cliente. `RT` = estado da tela de rota. `REQ` = afastamentos solicitados.
- Funções centrais: `filtered()`, `render()/draw()`, `rowCells(x)`, `whyHtml(x)`, `cdRender`, `cdRenderProspect`, `afOpen(x)`, `toast(m, undo)` (popover `#toast`, 6s com Desfazer), `clearF(k)`, `grpData/grpBase`, `OPG/OPL/OPS`.
- Mapa da aba Mapa: SVG próprio (`BR_D`, `proj`) com Leaflet quando disponível (`LMok()`, `mapPtsL`).
- Tooltips: sistema próprio (`AUTO`, `find/show/place`); os do menu recolhido (`.side.rail`) funcionam.

## 4. O que a tela Oportunidades faz hoje

**Lista**
- Abas: Para hoje, Ação agora, Toda a carteira, Prospects. Colunas com "Por que agora" (`whyHtml`), botão **Rota** por linha, contador (badge) de rota no topo.
- Filtros: Situação (Todos/Ativos/Inativos), Consultor, Cidade, busca, **Temperatura** (só com Inativos: Quente/Morno/Frio), **Mostrar só** dinâmico por situação (`OPS`), concorrentes, **grupo** (clicar no botão de grupo filtra a lista; ids de grupo demo em `x.gid`).
- Linha "Mostrando N clientes" à direita; **chips de filtros ativos** ("Filtros:" + chips + "Limpar tudo") só aparecem com filtro. Contagem empilhada (`.stk`) só em Toda a carteira + Inativos, para a linha não quebrar.
- Trocar de aba zera `opp, conc, temp, grp`.

**Modais**
- Cliente (`cdRender`): deixado como está por decisão do usuário.
- Prospect (`cdRenderProspect`): 880px; razão social, nome fantasia em itálico só se diferente, CNPJ clicável ("CNPJ: número" peso 600), pílulas Prospect e Dados de Mercado, "Cidade, UF"; botão "Ver no Google" alinhado à direita do cabeçalho; aviso de concorrentes diretos em uma linha (versão original, as redesenhadas foram rejeitadas).
- Afastamento (`afOpen`): 680px; alerta "O cliente continua comprando no mercado!" quando última compra ≤ 90 dias; "Dados de mercado" com aviso de concorrente; 3 estatísticas; 7 chips de motivo em 2 linhas; texto opcional com chip padrão, mínimo 10 caracteres para "Outro motivo" ou sem chip.

**Tela de Rota (`#rview`, bloco JS "tela de rota")**
- Abre pelo botão Rota do topo; esconde o cabeçalho do app. Sem paradas mostra estado vazio com **"Montar rota de exemplo"** (clientes até 260 km de Botucatu).
- Cabeçalho: Voltar, "Rota ativa", "0/6 visitados"; Salvar rota, Limpar, Encerrar rota; menu "⋯" com **Otimizar ordem** e **Abrir no Google Maps** (e as 3 ações no mobile). Barra fina com "N paradas" e "X km e Y min restantes".
- Lista estreita (300px): nº, nome, endereço, km/tempo do trecho. Selecionada (padrão: primeira pendente) abre com borda vermelha: **Check-in** (verde, **qualquer ordem**), Navegar, Enriquecer, **lixeira** (remover, com Desfazer). Alça para arrastar e Alt+↑/↓. Concluídas recolhidas com Desfazer. Toast "Visita registrada" com Desfazer.
- **Otimizar** (vizinho mais próximo, mantém feitos): mostra a nova ordem e a barra "Esta ordem economiza X km e Y min" com Aplicar/Descartar; se não houver ganho, só avisa.
- Mapa: Leaflet. **Base embutida** (27 estados IBGE simplificados `BR_ST`, grade, ~100 cidades `RC_CIDADES`) que funciona sem internet; ao carregar o primeiro tile CARTO a base sai. Trajeto azul-violeta (`#5b5bd6`) com contorno branco, feitos em cinza; pins 24px, selecionado com anel e rótulo.
- Trajeto: OSRM público (`rGetRoute`, cache `RC`, debounce 300ms, timeout 8s). Falha ou bloqueio: curva estimada (`rEstLegs`/`rCurve`) e pílula vermelha **"Recalcular rota"** no rodapé do mapa. **O OSRM público recebe as coordenadas dos clientes: trocar por serviço contratado em produção** (nota no código).
- Mobile (≤900px): mapa em cima, lista embaixo, barra fixa Check-in/Navegar (≥44px), toast sobe (`body.inrota`).

## 5. Restrições do ambiente (aprenderam-se caro)

- O artefato roda com CSP: **imagens e fetch externos são bloqueados**. Dentro do artefato nunca aparecem mapa de ruas nem OSRM; só funciona Leaflet (scripts do unpkg são permitidos) e o desenho embutido. Para o usuário avaliar o mapa real, ele precisa **abrir o `oportunidades.html` localmente** (já enviado a ele).
- Sandbox do Claude: `unpkg.com`, cartocdn e OSRM bloqueados. Nos testes, Leaflet vem do tarball local em `/tmp/claude-0/s/324354263230/scratchpad/lf/package/dist/` e tiles/OSRM são simulados com `page.route`.
- Demo: clientes fictícios espalhados pelo Brasil geram totais enormes; por isso existe a rota de exemplo regional.

## 6. Testes (Playwright, rodar de dentro do scratchpad `/tmp/claude-0/s/324354263230/scratchpad/`)

Scripts não estão no repositório (scratchpad pode ser limpo). Os principais e o resultado esperado:
- `sp.js`: `grep -c "covered 0"` deve dar **2**. `sp3.js`: deve imprimir `ov 0 []`. `ft2.js`: fluxo de filtros, `err []`. `st2.js`: contagem empilhada (altura 16 em Todos/Ativos, 32 em Inativos).
- `rt3.js`: rota (artefato sem rede, rede liberada, mobile), `rm.js`: remover com Desfazer. `af9.js`: modal de afastamento. `pk2.js`: modal de prospect.
- Depois de mexer em UI: `.claude/skills/impeccable/scripts/impeccable detect --json --changed`. Os achados atuais (padding de `.dh`, paleta creme, `rmenu` dentro de `.app` com overflow) são antigos/aceitos.

## 7. Pendências e ideias não pedidas (não fazer sem perguntar)

- Remover o `#dlg` antigo "Rota de visitas" (não usado).
- Dados reais no lugar dos fictícios; nome fantasia na lista e na busca; id do grupo na busca.
- Mapa de ruas dentro do artefato é **impossível** (CSP). Se for essencial, hospedar a página fora do artefato.
- Impeccable: há versão nova (v4.13.16, instalada 4.13.8). Mencionar uma vez ao usuário ("Update now? Roda `npx impeccable update`") e **não** rodar sem ele pedir. Não existe `PRODUCT.md`: oferecer `/impeccable init` depois de entregas.
- O usuário ainda disse que o mapa/rota "não estava convencendo" em rodadas anteriores; a última rodada (seq 244) aproximou do antigo e ele respondeu "OK". Aguardar o feedback ao abrir o arquivo local.

## 8. Linha do tempo resumida das decisões

1. Réplica das telas e do fluxo; modais de cliente, prospect e afastamento refinados contra vídeos/prints do sistema antigo.
2. Filtros: plano aprovado (contagem à direita, chips só com filtro, Mostrar só por situação, grupo filtra, temperatura em Inativos).
3. Rota: v1 com OSRM, card da próxima parada e prévia de otimização; v2 com mapa embutido e lista única; v3 (atual) mais próxima do antigo: lista estreita, cabeçalho enxuto, trajeto azul-violeta, botão Recalcular, extras no menu, lixeira no lugar do "×".
