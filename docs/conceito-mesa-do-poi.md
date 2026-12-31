# Conceito: Mesa do POI

> Todos os números do protótipo são **fictícios**, na mesma estrutura do relatório do POI. Os dados reais da empresa não ficam no protótipo nem no repositório.

> Protótipo navegável: https://claude.ai/artifact/7EF9MUmoHhztHvHTLC6m3A (privado; compartilhe pelo menu Share)

## Estrutura atual (dezembro de 2026)

As seções abaixo contam a história das versões. Hoje o protótipo está assim:

| Área | Quando | Quem usa |
|---|---|---|
| **Planejamento** | Antes da reunião | Cada diretor, só para si: jogo completo, Conferência de dados, cards sugeridos pela IA, Montar card, pauta em ordem, o que ficou da reunião anterior, Minhas perguntas |
| **Reunião** | Terça | A diretoria: Dados gerais, Pautas dos diretores, Semanas anteriores e Encerrar reunião |
| **Relatórios** | A qualquer momento | Cada um com os relatórios do seu jogo: dados sinalizados, perguntar à IA sobre um número, criar card a partir de linhas |
| **Configuração (admin)** | Quando precisar | Regras da IA, Acessos (quem vê o quê), Fontes do ERP e as preferências de cada diretor. O dono do admin ainda não está definido |

Decisões tomadas com a diretoria do projeto:

- **Não existe mais o perfil Controladoria.** As áreas lançam os dados no ERP, inclusive o RH, e a plataforma puxa tudo por API. O sistema monta sozinho o jogo de cada diretor. O que cada um vê é configurado no admin, em **Acessos**.
- **Fotografia da semana:** o sistema fecha os números na **segunda às 18h**, e a reunião usa essa fotografia, para todos discutirem os mesmos valores. O que a área corrigir depois aparece como "atualizado depois do fechamento".
- **Fonte atrasada:** a plataforma avisa a área responsável e a reunião segue com o último dado, marcado como **desatualizado**. A situação de cada fonte aparece para todos ("Ver situação das fontes") e, completa, no admin em **Fontes do ERP**.
- Quem conduz a reunião é **sempre o Rodrigo**.
- Os diretores montam os próprios cards a partir do que a IA gera. Os cards vão à reunião **sem validação**.
- **Versão enxuta (oficial desde 31/12).** O Planejamento é um roteiro de 3 passos com progresso: justificar o que a IA apontou, escolher os cards e ordenar a pauta. Relatórios completos, sua parte na pauta e suas perguntas ficam em "Mais do seu jogo".
- **Um jeito de dizer "isto importa":** "Levar à reunião" antes, "Quero falar" durante. Saíram "Fixar no meu jogo", as marcas rápidas ✓ ? ! nos números, "Selecionar linhas", "Levar à Mesa" nas respostas da IA, a aposta na previsão, "Novos insights" e "Gravar a conversa".
- **Nomes:** "Entrar na reunião", "Mostrar minha tela", "Abrir na TV".
- **Ajustar a IA** fica no menu do perfil e num link junto das sugestões. O painel mostra primeiro o que a empresa definiu (só leitura) e depois o foco do diretor.
- **Levar à reunião é um toque só**, com "Desfazer" logo em seguida. A observação ("por que levar") é opcional e se escreve depois, no próprio card da pauta.
- **O Planejamento acompanha a pessoa, não o aparelho.** No protótipo, aberto pelo link do Claude, ele é salvo na conta e aparece no computador e no tablet. No produto, fica no servidor, ligado ao login de cada diretor.
- Todo card traz a **tag da tabela** de onde vem o dado e abre aquela parte do relatório.
- **Card preto = só para você.** O preto marca só as peças ligadas para um único diretor em Acessos. "Onde está a queda" deixou de ser preto e virou card largo.
- **"Quero falar"**, no canto do card, avisa a mesa que você quer discutir aquele card, e ele entra na ata. Não é favorito: o privado é "Fixar no meu jogo".
- Anotações em duas categorias: **Combinado** e **Pendência**. A pendência tem responsável e **não tem prazo**.
- A ata é gerada pela IA no encerramento; quem conduz confere e encerra, e a **ata completa** vai automaticamente para os **e-mails do cadastro de login**, sem escolher destinatários.
- As surpresas do negócio podem ser justificadas por **qualquer diretor**, não só o da área. **Erros de dado vão direto para a área dona da fonte**, que corrige no ERP.

> As seções mais abaixo são o histórico das versões e ainda citam a Controladoria, que montava e publicava a edição nas versões antigas.

Mapas da estrutura: [EAP](https://claude.ai/artifact/3JAx52Y9Vop7CYxWgS3K6k) (menus, blocos e ações) e [Jornada da semana](https://claude.ai/artifact/NhMPbrZTnxuV5WPr6RYLQ3) (o caminho por etapas e papéis). Cópias em [prototipos/](../prototipos/).

## A ideia

Digitalizar as tabelas só muda o problema de lugar: a diretoria continuaria lendo linha a linha, agora numa tela. A Mesa do POI muda **o que a reunião faz**:

| Hoje | Na Mesa |
|---|---|
| Ler a grade e descobrir o que importa | **A semana chega lida**: 5 ou 6 frases com o que mudou, cada uma com o número principal e um gráfico mínimo de prova |
| Pergunta sem resposta ("o pedido X faturou?") | **Pergunta à IA na hora**, falando ou escrevendo. A resposta vira um cartão na mesa |
| Anotação no papel, perdida na semana seguinte | **Marcar, anotar e editar** a própria frase. Tudo fica guardado |
| A reunião termina sem registro | **Anotações da reunião**: decisões e pendências num bloco único, cada uma com um responsável, escritas ou gravadas. O que fica aberto volta na semana seguinte |
| Promessas ditas na mesa se perdem | **"Promessa da semana passada"**: a Mesa confere o que foi dito contra o que aconteceu (ex.: uma filial que ia recuperar com pedidos a liberar: recuperou ou não?) |
| Mudança de layout pedida na segunda de manhã | Pedir à IA ("separa bolsas de produção e revenda") em vez de abrir manutenção de report |

## Princípios

1. **Frase antes de número, número antes de tabela.** A tabela continua existindo, mas a um toque, como prova.
2. **Editável por quem lê.** O diretor corrige a frase quando sabe mais que o dado ("vai superar: tem pedido a liberar").
3. **Rápido e direto.** Uma tela, sem menus. Fonte grande, com controle de tamanho.
4. **Funciona sem internet.** A edição da semana (frases, números, gráficos) é gerada na publicação e fica no tablet. Só a IA precisa de rede; sem rede, as perguntas sugeridas continuam respondendo.
5. **A reunião produz decisões, não leitura.**

## O que o protótipo já faz

- 6 cartões gerados a partir de dados fictícios, na estrutura do GER5003 (pedidos, onde está a queda, produção, carteira, promessa da semana passada, mês até o dia 25).
- Frase editável (toque e reescreva), com opção de voltar ao original.
- Marcar, anotar, "Por quê?" (pede à IA a explicação) e "Virar pendência".
- Barra de pergunta com ditado por voz. A IA responde com um cartão no mesmo formato ou registra itens ("anota que…").
- Painel de saídas: decisões, pendências e perguntas, com responsável e check.
- Respostas locais para as perguntas sugeridas, que funcionam sem IA.

## Simulação da arquitetura (versão 2)

O protótipo agora reproduz o fluxo descrito em [arquitetura.md](arquitetura.md):

- **Entrar como:** escolha o diretor. As permissões mudam conforme quem está logado: o fluxo de caixa detalhado aparece só para o Sr. Roberto, e os demais veem o resumo.
- **Backend simulado:** a IA não recebe os dados de uma vez. Ela chama consultas (`consultar_pedidos`, `consultar_producao`, `consultar_carteira`, `buscar_pedido_cliente`, `consultar_fluxo_caixa`), como faria no servidor real.
- **"Como chegou nessa resposta":** cada resposta mostra as consultas feitas e se alguma foi negada.
- **Online / Sem internet:** sem conexão, as frases da semana e as perguntas sugeridas continuam funcionando, e as outras perguntas entram numa fila respondida quando a conexão volta.
- Pedidos de clientes e fluxo de caixa usam **dados fictícios**, porque não estão no GER5003.

Código do protótipo: [`prototipos/mesa-poi.html`](../prototipos/mesa-poi.html), um fragmento de página publicado como artifact.

## Reunião ao vivo e novos insights (versão 3)

**Reunião ao vivo:** um botão coloca todos na mesma mesa.

- Barra "Na mesa" mostra quem está na reunião.
- Marcações, frases editadas, comentários, insights e anotações da reunião aparecem para todos na hora, com o nome de quem fez.
- **Mostrar a todos:** quem está falando leva a mesa para um cartão. Quem marcou "Seguir quem está mostrando" vai junto; quem quiser continua lendo no próprio ritmo.
- Fora do modo ao vivo, tudo continua individual, só no aparelho.

**Insights:**

- **A IA procura novos insights:** a IA consulta pedidos, produção e carteira e procura cruzamentos que a tabela esconde. Exemplos (com dados fictícios):
  - o previsto desta semana é bem menor que o da anterior, então o "% do previsto" parece melhor do que é;
  - uma filial produz no plano, mas os pedidos e a carteira despencaram.
- **Meu insight:** cada diretor publica a própria leitura como um cartão. Os outros podem marcar e comentar.

**Para testar com outra pessoa:** compartilhe o artifact pelo menu Share. A pessoa precisa de permissão para usar (Contributor ou acima) para escrever na mesa.

## Meu jogo: uma página por diretor (versão 5)

**Regra de nomes:** "meu jogo" é meu, "mesa" é de todos. Até a versão 9 esta camada se chamava "Minha mesa"; foi renomeada para não confundir com a Mesa compartilhada. Pelo mesmo motivo, "Mesa desta reunião" passou a ser "Lugares da reunião" (bloco retirado depois, na versão 14). "Mesa" ficou como o nome do momento em que todos olham a mesma coisa: "Abrir a Mesa na TV" (antes "modo TV") e "Levar minha tela à Mesa" (antes "modo apresentação").

Três camadas, cada uma com um papel:

| Camada | Para quê | Quem vê |
|---|---|---|
| **Meu jogo** | Preparar-se antes e acompanhar depois | Só o diretor |
| **Semana / Relatórios / Anotações da reunião** | A leitura comum da semana | Todos |
| **Reunião ao vivo** | Discutir e decidir juntos, na hora | Todos, ao mesmo tempo |

O Meu jogo de cada diretor tem:

- **Sua parte na pauta:** os blocos que ele apresenta.
  - Maribel: pedidos e carteira.
  - João: produção e a promessa da semana anterior.
- **Um cartão exclusivo:**
  - Clóvis: devoluções em transportadora.
  - João: matéria-prima.
  - Maribel: carteira por mês de entrega.
  - Sr. Roberto: fluxo de caixa detalhado (fictício).
  - Rodrigo: o que está aberto na mesa, por responsável.
- **Fixados por você:** qualquer cartão da semana ou insight que ele queira acompanhar.
- **Minha pauta para terça:** os pontos que ele quer levar. A IA sugere itens a partir dos números da parte dele, e "Levar à mesa" transforma um item em pergunta aberta para todos.
- **Minhas pendências:** os itens das anotações da reunião em nome dele.
- **Compartilhar com a mesa:** a pauta é privada por padrão. Se o diretor quiser, ele a compartilha, e ela aparece para todos em "Pautas da reunião", no topo da aba Anotações da reunião. Na reunião ao vivo, a pauta sincroniza na hora e pode voltar a ser privada a qualquer momento.

No protótipo, troque o papel no menu do topo para ver a página de cada um.

## Decisões acompanhadas e ata automática (versão 6)

**Decisões com indicador:**

- Em Saídas, cada decisão pode acompanhar um indicador, por exemplo "Pedidos · Teutônia, % do previsto". O board guarda o valor do dia da decisão e, nas edições seguintes, mostra o antes e o depois.
- O cartão **"Decisões em acompanhamento"**, na aba Semana, mostra quantas decisões melhoraram o indicador desde que foram tomadas.
- Exemplo no protótipo (dados fictícios): "Liberar os pedidos travados de Candelária FL10", decidida na semana de 12 a 18, mostra o indicador antes e depois.

**Ata automática:**

- O botão **"Gerar ata da reunião"** monta a ata com resumo da semana, decisões (com responsável e indicador), pendências, destaques (cartões marcados, comentários e insights) e pautas compartilhadas.
- A IA escreve só o resumo e os destaques. Decisões e responsáveis vêm direto do que foi registrado, sem reescrita.
- Na reunião ao vivo, a ata fica publicada para todos. O botão "Copiar texto" leva a ata para um e-mail. Na versão final, ela será enviada automaticamente.

## Respostas ao briefing do Design (versão 7)

As perguntas do briefing ([briefing-design.md](briefing-design.md)) viraram funcionalidades:

- **Data de corte em cada cartão:** "Operação até dom" ou "Pessoas até qui".
- **Selo de conferência:** "Conferido com a base", "Excel do RH", "Excel do Financeiro" ou "E-mail do Comercial", com a explicação no detalhe.
- **Peça que chega por último:** o fluxo de caixa aparece como "Aguardando o Financeiro" até chegar, e todos são avisados.
- **Núcleo completo:** faturamento (MI e ME), pessoas, ranking com volume e margem, e caixa resumido para todos; o Informativo do caixa é só da Presidência.
- **Anotação "Só eu" ou "Mesa",** guardando o valor do número no momento em que foi escrita.
- **Levar minha tela à Mesa:** ao mostrar o tablet aos outros, as anotações pessoais e o Meu jogo ficam ocultos. "Sair da Mesa" volta ao normal.

## Leveza como regra (versão 8)

**Regra:** nada novo entra na tela principal do diretor. Ele continua vendo frases, números e a barra para perguntar. O resto fica em lugares próprios:

- **Cartão mais limpo:** o selo de conferência virou um ícone ao lado do título (✓ conferido com a base, ⓘ chega por Excel ou e-mail), com a explicação no detalhe. A data de corte só aparece quando é diferente do normal (Pessoas, até quinta).
- **Perfil da Controladoria:** o Meu jogo dela é a bancada da edição (ordem das peças, incluir e retirar, status de cada peça, mesa da reunião e "Publicar edição"). Os diretores veem só o resultado e a linha "Edição publicada pela Controladoria às…".
- **Busca:** lupa no topo; procura em cartões, anotações, decisões e ata.
- **Mesa na TV:** tela separada para a TV da sala, com um cartão por vez em letra grande. Ao vivo, acompanha quem está mostrando.

**Teste de leveza:** a primeira tela responde "como foi a semana?" em 10 segundos, sem rolar.

## O número vivo (versão 9)

O problema por trás de anotar, explicar, prever e alertar é um só: **a relação do diretor com um número**. Diante de qualquer número, ele se pergunta: posso confiar? Por que está assim? O que eu acho disso? E daqui para frente?

Por isso, todo número virou um objeto com um gesto só: **tocar no número**, na frase do cartão, no número grande, numa barra ou no detalhe.

**1. Anotar em um valor ("marca-texto digital")**
- O balão do número traz as marcas rápidas **✓ ok**, **? perguntar** e **! atenção**, mais uma nota opcional, "Só eu" ou "Mesa".
- O número ganha um pontinho da cor da marca, e cada nota guarda o valor da época.
- As marcas aparecem no detalhe do cartão e na busca.

**2. Gráficos que explicam e deixam aprofundar**
- **Legenda "o que olhar"** em cada gráfico do detalhe, por exemplo "o previsto desta semana é menor que o da anterior".
- **Ponte** em "Onde está a queda": do total da semana em 2025 ao de 2026, filial por filial.
- **Explodir:** tocar numa filial abre a filial (as quatro semanas, produção e carteira), com o caminho de volta no topo e "Ver os números" só daquele recorte.

**3. Próximas semanas (previsão)**
- Uma faixa provável para a semana que falta, o quanto falta para o previsto do mês e onde o mês tende a fechar.
- **Como calculamos:** ritmo por dia útil aplicado aos dias que faltam, e o acerto recente da faixa.
- **Sugestões de venda:** linhas com boa MC para empurrar, filiais com carteira curta, dezembro descoberto, marcas para rever preço ou mix.
- **Sua aposta:** o diretor registra o valor que espera, para comparar com a previsão e com o realizado.

**4. Para verificar (inconsistências)**
- Conferências automáticas: variação fora do normal, soma que não fecha, dado zerado, diferenças da conferência Mapa × POI, item do ranking sem foto.
- **Erro de dado** fica com a Controladoria (conferido, corrigir ou explicar), antes da mesa. **Surpresa do negócio** vai à mesa.
- **Orçamento de alertas:** o diretor vê no máximo três, como um ⚠ discreto no número e no cartão.

## Semanas passadas (versão 10)

Ao lado do título da semana, setas ‹ › e a fileira de semanas do mês (01–04, 05–11, 12–18, 19–25) deixam voltar e avançar.

- **Em pauta × Arquivo:** a semana da reunião leva a etiqueta "Em pauta". Uma semana passada leva "Arquivo" e uma faixa diz que ela aparece como foi para a mesa, com o botão "Voltar para a semana em pauta".
- **O resumo acompanha:** as barras do mês passam a contar "até o dia 18" (ou 11, ou 4), e os números do topo são os daquela semana.
- **Para a frente, só até a semana em pauta:** a próxima aparece apagada, com "26–31 · segunda": ela só existe quando a Controladoria publicar.
- **Anotações por semana:** marcas e notas feitas num número do arquivo ficam presas àquela semana e não se misturam com as da semana em pauta.
- **O que não muda:** o que foi trazido para a mesa, as Anotações da reunião e o Meu jogo seguem na semana em pauta. O arquivo serve para olhar e comparar, não para refazer a reunião.
- **Limite do protótipo:** só pedidos, produção e faturamento guardam as quatro semanas de outubro, e um cartão avisa isso. Na versão real, cada edição fica guardada inteira, com as anotações e as decisões daquela terça.

## Quem recebe o quê (versão 11)

Na bancada da Controladoria, um bloco define o jogo de cada pessoa. A regra fica explícita:

**Jogo de cada diretor = edição da semana (base comum) + o que a Controladoria liga só para ele.**

- **Uma pessoa por vez:** a Controladoria escolhe a pessoa (Rodrigo, Sr. Roberto, João, Maribel, Clóvis, Luiz, Miran). Ao lado de cada nome aparece quantas peças ela recebe.
- **Peças da edição:** um interruptor por peça. Desligada, a peça some da aba Semana e do Meu jogo daquela pessoa, e uma linha discreta avisa: "Fora do seu jogo, por escolha da Controladoria".
- **Peças só dela:** o que não está na edição comum (informativo do caixa, matéria-prima, devoluções em transportadora, carteira por mês de entrega, o que está aberto na mesa). O padrão repete o que cada um já recebe hoje.
- **Nível do fluxo de caixa:** resumo ou detalhado, linha a linha. Vale também para a IA: quem está no resumo pergunta sobre o caixa e recebe só o resumo.
- **Ver como:** mostra a tela exatamente como aquela pessoa vai ver, antes de publicar.
- **Vale até mudar:** a configuração acompanha as próximas edições; a Controladoria não refaz o jogo toda semana.

Substitui a lista fixa de "quem pode ver o caixa detalhado" que estava no código. Quem decide passa a ser a Controladoria, como no papel.

## Relatórios e Anotações da reunião (versão 12)

### Relatórios: os números separados, em tabela

Uma aba nova, **Relatórios**, com um submenu: **POI · Lucro líquido · POI de funcionários · Ranking · Fluxo de caixa**. São os mesmos números dos cartões, separados como no jogo de papel, para quem quer ler linha a linha.

- **POI:** faturamento (MI, ME e total), entrada de pedidos, produção e carteira por filial, com previsto, realizado, % do previsto, 2025 e variação. Um seletor troca entre **a semana** e **o mês até o dia**.
- **Lucro líquido:** LL % por marca, mercado interno e externo, com total, acumulado do ano e 2025.
- **POI de funcionários:** diretos, indiretos, total, afastados e variação na semana por unidade; áreas de apoio; afastados por motivo.
- **Ranking:** linhas por pares, com marca, categoria e margem.
- **Fluxo de caixa:** resumo (saldo inicial, entradas, saídas, saldo final) e, para quem a Controladoria liberou, linha a linha.
- **Continua tudo ligado:** cada número da tabela é um número vivo (marca, nota). O seletor de semana vale aqui também. Um relatório que a Controladoria tirou do jogo de alguém aparece com o aviso "não está no seu jogo".
- **Por que tabela aqui:** os cartões continuam sendo a porta de entrada. A tabela é a lupa: atende o hábito de anos de leitura linha a linha, sem obrigar ninguém a começar por ela.

### Anotações da reunião: um bloco único + ata

"Saídas da reunião" virou **Anotações da reunião**. Em vez de três colunas, um bloco só:

- **Duas categorias:** **Decisão** e **Pendência**. Perguntas abertas passam a ser pendências (alguém precisa trazer a resposta). Um toque na etiqueta troca a categoria.
- **Escrever:** escolhe a categoria, escreve, escolhe o responsável.
- **Gravar a conversa:** o microfone transcreve a fala. Ao parar, a IA separa o que foi decisão e o que ficou pendente, com responsável quando a fala indica. Ninguém anota nada sem conferir: os itens aparecem como sugestão, com categoria e responsável editáveis, e só entram com "Anotar".
- **Filtros:** Tudo · Decisões · Pendências. Os itens concluídos descem para o fim.
- **Ata ao lado:** o resumo da ata fica visível ao lado das anotações, com "Abrir ata" e "Gerar de novo".
- **Sem microfone** (por exemplo, numa visualização sem permissão de áudio), dá para colar a transcrição e a IA separa do mesmo jeito.

## Insights: o que é meu no Meu jogo, o que é da Mesa na Semana (versão 13)

A aba Insights deixou de existir. O conteúdo dela foi dividido pela regra de nomes ("meu jogo" é meu, "Mesa" é de todos):

- **Minhas perguntas (no Meu jogo):** as respostas da IA às minhas perguntas e os insights que ela encontrou quando eu pedi. Só eu vejo, com a etiqueta "Só você".
- **Levar à Mesa:** um botão em cada resposta. Com um toque, ela vai para todos.
- **Trazido para a mesa (no fim da Semana):** as respostas levadas à mesa e os insights publicados pelos diretores. Todos veem. Um atalho no topo da Semana mostra quantos são ("3 trazidos para a mesa ↓").
- **Quando a tela está na Mesa** (apresentando), a resposta já vai direto para todos.
- **A ata** usa só o que está na Mesa; o que ficou em "Minhas perguntas" não entra.
- **Por quê:** antes, na reunião ao vivo, toda pergunta aparecia para todos na hora. Agora o diretor pode testar uma pergunta e só mostrar o que vale a pena, o que deve deixar a diretoria mais à vontade para usar a IA. E as abas caem para quatro, que cabem no tablet sem rolar.

## Sem posição das pessoas na mesa (versão 14)

O bloco "Lugares da reunião" (quem senta em cada lugar da Filial 20) saiu do perfil da Controladoria. Quem senta onde não muda nada no que cada diretor recebe ou vê, e era mais uma coisa para a Controladoria manter a cada reunião. O que define o jogo de cada um continua em "Quem recebe o quê". A edição da semana passou a ocupar a largura toda.

## Três áreas por momento da semana (versão 15, fase 1)

As quatro abas viraram três áreas no cabeçalho, uma para cada momento:

- **Planejamento** (antes da reunião, só você vê): o antigo Meu jogo. Ganhou "Seu jogo completo", com atalhos para cada relatório que a pessoa recebe, e "Da reunião anterior", com o que está em seu nome e o que segue aberto com os colegas. Para a Controladoria, é onde ela monta e publica a edição.
- **Reunião**: junta o que era Semana ("Dados da semana") e Anotações da reunião ("Pautas e anotações"), com um atalho para o relatório completo.
- **Relatórios**: as tabelas completas, como antes.

**Origem em todo card:** cada card mostra de qual tabela vem o dado (por exemplo, "POI › Entrada de pedidos por filial"). Tocar na etiqueta, ou em "Abrir na tabela" no detalhe, abre o relatório naquela tabela, com as linhas do card em destaque. Nas respostas da IA, a origem é deduzida do assunto da resposta.

**Papéis:** a Controladoria monta e publica, mas não participa da reunião; quem conduz é sempre o mesmo diretor. Próximas fases: cards sugeridos e montados pelos diretores, a área da Reunião com encerramento e ata por e-mail, e a configuração da IA.

## Cards da pauta montados pelos diretores (versão 16, fase 2)

No Planejamento, cada diretor decide o que leva à reunião:

- **Conferência de dados:** as surpresas do negócio que a IA sinalizou aparecem para o diretor justificar (qualquer diretor pode justificar; erros de dado continuam com a Controladoria).
- **Sugeridos pela IA:** até 3 cards por página do relatório do seu jogo, com filtro por página. Cada um pode ser levado à reunião (com justificativa opcional) ou descartado, e o descartado pode voltar.
- **Montar card**, de três jeitos: conversando com a IA, juntando números (o "Usar num card" do número vivo) ou selecionando linhas no relatório. O diretor revisa a frase antes de levar à pauta ou guardar como rascunho.
- **Sua pauta** fica ordenada (sobe e desce, tira da pauta) e mostra de onde veio cada card: sugerido pela IA, card seu ou da sua pergunta.
- Respostas da IA às perguntas do diretor têm "Usar na pauta".

No protótipo, quando a IA real não responde, o card é montado localmente a partir dos dados fictícios.

## Reunião, encerramento e ata por e-mail (versão 17, fase 3)

A área Reunião tem quatro partes:

- **Dados gerais:** os cards da semana, como antes.
- **Pautas dos diretores:** os cards que cada diretor levou, na ordem em que vai apresentar, com o "por que importa" e a tag da tabela de origem. Levar um card à reunião já compartilha a pauta. No protótipo, João, Maribel e Clóvis têm pautas de exemplo.
- **Semanas anteriores:** a ata de cada reunião com resumo, números-chave, combinados e pendências. Abre a ata completa ou volta aos dados daquela semana.
- **Encerrar reunião:** anotações em duas categorias, **Combinado** e **Pendência** (substitui "Decisão"); a pendência tem responsável e não tem prazo. Quem conduz (sempre o Rodrigo) toca em "Encerrar e gerar a ata"; a IA escreve a ata completa (resumo, números da semana, combinados, pendências, destaques e pautas); ele confere, ajusta o resumo e toca em "Encerrar reunião e enviar ata". A ata vai para os e-mails do cadastro de login, sem escolher destinatários. No protótipo o envio é simulado.

Os outros diretores veem o andamento ("Rodrigo está conferindo a ata") e recebem a ata. A Controladoria não participa: na Reunião ela vê só Dados gerais e Semanas anteriores.

## Configuração da IA (versão 18, fase 4)

Uma área de admin, aberta pelo menu do perfil ("Configuração da IA"). Ainda não está definido quem vai configurar; no protótipo, qualquer perfil abre.

**Regras da empresa** (valem para todos os diretores, e o efeito aparece na hora):

- **Sinalização:** quanto uma filial precisa variar contra a média das duas semanas anteriores para ser "fora do normal" (padrão 30%), o limite de "abaixo do previsto" (padrão 80%) e o máximo de sinalizações por diretor (padrão 3).
- **Cards sugeridos:** quantos a IA sugere por página do relatório (padrão 3).
- **Contexto da empresa:** um texto que vai junto em toda pergunta à IA.
- **Modelo da ata:** liga ou desliga números da semana, destaques e pautas. Resumo, combinados e pendências sempre entram. O resumo pode ser completo ou curto.
- **Regras fixas** (só leitura): números só do jogo publicado, permissões do jogo valem para a IA, perguntas privadas até ir à Mesa, erros de dado com a Controladoria, ata só depois de quem conduz conferir.

**Suas preferências** (cada diretor; também abre por "Ajustar a IA para você" no Planejamento): respostas bem curtas ou com mais detalhe, menos sugestões por página e quais páginas a IA analisa para você.

No protótipo as regras ficam neste aparelho; na versão real, ficam no servidor e valem para todos.

## Limites do protótipo

- Anotações e decisões ficam só no navegador de quem usa. Na versão real, elas são compartilhadas entre os diretores, com o que é privado separado do que é da mesa.
- Só pedidos, produção e carteira. Faltam faturamento, matéria-prima, produto pronto, pessoas, caixa e mix.
- Sem permissões por diretor (ex.: o fluxo de caixa completo só para o Sr. Roberto).

## Para validar com a diretoria

- O Rodrigo usaria isso no lugar do papel? O que ele sentiria falta?
- As frases geradas soam como a diretoria fala? Quem revisa antes de publicar (a Controladoria)?
- Tablet individual, TV compartilhada ou os dois?
- Quais perguntas surgem de verdade na reunião? (Ótimo material para treinar e testar a IA.)
