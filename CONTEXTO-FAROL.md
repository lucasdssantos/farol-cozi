# Contexto: Farol Cozimax

Copiado da sessão `session_01G9Yj51fxcGQy4JFnxnxNVz` ("Farol Cozimax platform overview"). A base foram 19 prints das telas (os arquivos `/home/user/telas/*.png` ficaram no container da outra sessão e **não** foram copiados). Tudo abaixo é leitura dos prints, não do sistema rodando. O **Copiloto | IA** não veio no material e não foi analisado.

## Em uma frase

Painel que pega os dados do ERP e responde: quem abordar, como está cada consultor, o que está pendente, como está o estoque e como está o atendimento por WhatsApp.

Menu lateral: **Gestão Comercial**, **S&OP**, **CX & Marketing** e rodapé (Instalar, Notificações, Configurações, Sair).

## Vocabulário

- **Carteira / carteira viva:** clientes (lojas) de cada consultor; os ativos (7.736 no print).
- **Consultor / supervisor:** representante comercial e seu gestor.
- **Meta do mês/ano, ritmo esperado:** quanto deveria estar vendido hoje (dia 11 de 31 = 35%).
- **Cobertura (carteira):** % da carteira que comprou no período (604/7.736 = 7,8%).
- **Ativação:** clientes que voltaram a comprar (novos + reativações).
- **Cliente frio/morno/quente:** tempo desde a última compra (frio = mais de 1 ano).
- **Ruptura / Excesso:** falta / sobra de estoque.
- **Cobertura (estoque):** semanas que o estoque aguenta a demanda. Conceito diferente da cobertura de carteira.
- **Curva ABC:** importância do produto (A vende mais).

## Telas

### Gestão Comercial
1. **Panorama da Carteira:** "quem abordar primeiro". Oportunidades em R$: Expandir mix (R$ 5,5 mi/ano) e Recuperar ambiente perdido (R$ 2,31 mi/ano). Lista de 1.003 clientes ordenada por valor, com painel "O que oferecer".
2. **Oportunidades:** lista de trabalho do dia. Abas Para hoje, Ação agora, Toda a carteira, Prospects. Campo "Por que agora" traz o gatilho; botão Rota adiciona o cliente a uma rota de visita.
3. **Previsão por Cidade:** previsto (R$ 19,2 mi) x realizado (R$ 5,4 mi) por cidade; "Desvio" parcial até o mês fechar.
4. **Resultado da Carteira:** visão de diretoria. Vendido R$ 5,38 mi (+5,9% a/a), meta 35,1%, mapa, vendas por estado, mix por material, 12 meses x ano anterior x meta. "Sem classificação" +999% é problema de cadastro.
5. **Gestão de Consultores:** ranking (122 consultores, 83 com meta) com cobertura, % meta mês/ano, lacuna em R$, tendência, ativação. Exporta XLSX.
6. **Painel da Equipe:** pendências: pedidos em aberto (R$ 8,69 mi), orçamentos sem retorno (444), débito vencido, desconto extra. Chave "Só com pendência".
7. **Relatórios:** ranking de metas do mês (83) e relatório individual compartilhável (abas Metas e Clientes, por aglutinador: aço, sintético, madeira, injetado, porcelanato, espelhos).
8. **Fechamento de Cargas:** cargas (caminhões) perto de fechar e quem contatar para completar; % ocupação e m³ livres.
9. **Afastamentos:** fila de aprovação de pedido de afastar cliente. Abas Pendentes, Aprovados (fila ERP), Histórico. Tela de decisão.
10. **Controle de Rotas:** 27 rotas de visita (Planejada, Em andamento, Encerrada). Há rotas de teste ("teste cidao", "TESTE", "fred").

### S&OP
11. **Previsão de Demanda x Estoque:** fluxo em 4 etapas (Comercial, Áreas, Revisão, Fechar). Cobertura: Ruptura, Baixo, OK, Excesso. Tendência: Subindo, Estável, Caindo. Tela de ação.
12. **Saída de linha:** kanban Mapear, Planejar, Escoar, Encerrar. 216 itens; 29 componentes sem acompanhamento. Tela de ação.
13. **Capital de giro congelado:** R$ 4,82 mi congelados de R$ 5,88 mi em estoque (Parado R$ 1,76 mi, Excesso R$ 3,06 mi).
14. **Configurações de cobertura:** semanas de estoque por curva ABC, com exceções por material/produto. Altera alertas das telas 11 e 13.

### CX & Marketing
15. **Atendimento:** kanban de conversas de WhatsApp atendidas primeiro pela IA ("Aline"). Colunas: Sharktank IA, Aguardando humano (6), Em atendimento (9), Aguardando cliente (43), Concluído. Muitas conversas são de cliente final buscando "loja próxima".
16. **Campanhas:** disparo em massa por WhatsApp; vazia no print.
17. **Analytics WhatsApp:** 5.273 conversas em 30 dias, motivos (maioria "Busca de loja"), picos, regiões, custo da IA (média US$ 0,099/conversa). Abas Performance Marketing, Performance Atendimento, Auditoria do bot.
18. **Perfil de Clientes:** 5.799 leads em 30 dias, 82% vêm de Meta/Instagram/Facebook, 36 qualificados; só 1% com motivo informado.
19. **Mercado Livre:** ranking por tema (cozinha, banheiro, cubas) com concorrentes (Itatiaia, Madesa, Maxi do Brasil…); Cozimax aparece com 0 em todos os cartões (coleta incipiente ou ausência real; confirmar).

## Pontos de atenção

- Dados atualizados em 11/12 às 12h34 (não são em tempo real); números do mês corrente são parciais.
- Dados de teste em Controle de Rotas.
- "Sem classificação" e "Sem motivo" indicam cadastro incompleto no ERP.
- Telas de ação (Afastamentos, Configurações de cobertura, Previsão de Demanda, Saída de linha) alteram dados.

## Leitura rápida

Quase toda tela: cartões de resumo em cima, lista/tabela de detalhe embaixo. Vermelho = atenção, verde = bom, laranja = meio-termo. Se for ver só 3 telas: Panorama da Carteira, Gestão de Consultores, Painel da Equipe.

## Outras coisas da sessão original

- O usuário achou a primeira explicação complexa; foi pedida uma versão simples ("painel de um carro").
- A outra sessão tentou `npx impeccable install` e falhou por `impeccable.style` bloqueado. Nesta sessão isso já foi resolvido e o impeccable está instalado em `.claude/`.

## Padrão visual: bordas

- **Controles e campos** (campo de busca, botões, chips de filtro, abas, seletores, popovers) usam o mesmo raio moderado: token `--r-ctl` (10px). Itens dentro de um popover usam 6px.
- **Pílula total** (`border-radius:99px`) fica restrita a rótulos informativos que não são clicáveis (tag de oportunidade, status, badges, contadores), a barras de progresso e a barras de rolagem.
- Nunca misturar pílula e canto moderado em controles vizinhos; novos componentes interativos nascem com `--r-ctl`.
