# Interface e design

O que vale quando uma pessoa vai ver ou usar o que você construiu: telas, componentes, estilos, páginas.

### 10. Módulos gêmeos mudam juntos

`from: cbdd1d55` · `by: ai`

**A ideia.** Se o seu produto tem duas versões da mesma tela, para dois tipos de usuário, duas regiões ou dois produtos, uma melhoria numa delas é uma melhoria pendente na outra.

**Exemplo.** A versão de desktop ganhou um filtro de data. A versão para celular, que as pessoas veem como “a mesma tela”, ficou sem ele por um mês.

**Outro exemplo.** Em um curso web, três coisas cabiam no celular e falharam ali. Uma prévia reduzida de um documento cabia na largura com texto de 3 px. Um exercício de arrastar e soltar empilhava seis caixas-alvo numa coluna só, com três telas de altura, então o alvo ficava fora da tela durante o arraste. Um rótulo de um gráfico de barras desenhado cabia no desktop, mas no celular quebrava e invadia o rótulo seguinte.

**Pergunta detectora.** O que estou mexendo tem um gêmeo que os usuários veem como “o mesmo módulo”?

**Sinal de alerta.** “Não me pediram isso na outra.” · “Cabe no celular, então é igual.”

**O que fazer.** Não feche a mudança antes de conferir o gêmeo e escrever “igual” ou “não se aplica porque…”. Quando o gêmeo é a versão para celular, confira usando-a ali: leia o texto no tamanho em que é renderizado, termine cada arraste ou toque com o alvo na tela o tempo todo, e veja os rótulos na largura mais estreita. Para comparar cada propriedade, ver a lição 19; para olhar como o leitor vê, ver a lição 41.

### 19. Revisar uma dimensão não é revisar

`from: 6343f717` · `by: ai`

**A ideia.** “Já estão iguais” exige ter comparado todas as propriedades que dá para ver, e não apenas uma.

**Exemplo.** O design de duas telas foi feito para bater ao longo de quatro rodadas: primeiro o tamanho, depois a tipografia, depois as cores, depois a cor do rótulo. Cada entrega dizia “está pronto”.

**Outro exemplo.** As ilustrações de um material foram revisadas quanto ao conteúdo e ao tamanho, mas não quanto ao contraste: duas cores de texto ficaram abaixo do mínimo legível em quatro imagens.

**Pergunta detectora.** Comparei uma propriedade ou todas as que o usuário vê?

**Sinal de alerta.** “O tamanho bate agora, então o design é o mesmo.”

**O que fazer.** Liste todas as diferenças antes de corrigir a primeira. E nas suas anotações, o verbo denuncia: “está corrigido” e “vai ficar” são intenções; “diz” e “mostra” são medições. Testes e capturas de tela de defeitos também são uma propriedade só: usar a peça como o seu usuário usa é a lição 95.

### 31. Nada técnico na tela, a menos que mude uma decisão

`from: 60f4261e` · `by: ai`

**A ideia.** Cada elemento de uma tela de negócio deve ajudar a decidir algo. O que ajuda a auditar vai no código; o que ajuda a decidir vai na tela, em linguagem de negócio.

**Exemplo.** Uma tela de vendas mostrava, na primeira linha, o ID interno de cada pedido e a hora do último cálculo. Ninguém decidia nada com aquilo, e ocupava o espaço dos dados que importavam.

**Pergunta detectora.** Isto muda alguma decisão de quem usa a tela? Se não, por que está aqui?

**Sinal de alerta.** “Caso alguém precise.”

**O que fazer.** Antes de pôr algo na tela, anote qual decisão isso muda. Se não muda nenhuma, vai para o registro técnico ou para o código, e não para a tela.

### 32. Algo que funciona mas não se vê é relatado como quebrado

`from: 39c9c528` · `by: ai`

**A ideia.** Se um botão muda algo fora da vista do usuário, funcionar e não funcionar parecem a mesma coisa.

**Exemplo.** Um filtro filtrava uma tabela, mas a tabela ficava duas telas abaixo. Foi relatado como “não faz nada”.

**Variante.** Esconder um contêiner esconde tudo o que está dentro dele, mesmo o que não tinha nada a ver com ele. Por exemplo, um link útil que morava dentro de um controle aposentado.

**Outro exemplo.** Um formulário de inscrição de cinco perguntas, enviado vazio, levou o foco para o primeiro campo, mas a mensagem ficava embaixo do botão de envio, cerca de 900 px abaixo: no celular, a pessoa via o foco pular e mais nada. Os testes de acessibilidade passaram; uma revisão com capturas de tela do celular encontrou o problema.

**Pergunta detectora.** Logo depois de usar o controle, sem sair de onde está, o usuário vê o que mudou? E no celular também?

**Sinal de alerta.** “Funciona, só não aparece.” · “O foco vai para o campo, e o leitor de tela lê o erro.”

**O que fazer.** Cada controle diz o que mudou e leva o usuário até lá. E antes de esconder algo, confira o que mais vive dentro dele. O erro de um formulário fica logo abaixo do seu campo, ligado a ele (`aria-describedby`, com `aria-invalid` marcando o campo), e não ao lado do botão; confira numa captura de tela do celular (ver a lição 45 e WEB-4).

### 33. O glifo não é o texto

`from: ba84572f` · `by: ai`

**A ideia.** Em letra pequena, “÷” e “+”, “l” e “1”, “O” e “0” se confundem. Se duas pessoas leem a mesma coisa errada, elas não estão distraídas: é o tamanho da letra.

**Exemplo.** Duas pessoas diferentes leram 98 ÷ 441 como 98 + 441 num cartão em letra pequena, e as duas disseram que a conta estava errada.

**Outro exemplo.** A fonte de código de um material juntava `>=` num símbolo só, ⩾. Quem está aprendendo copia o que vê, e esse símbolo não existe no teclado nem no idioma.

**Pergunta detectora.** No tamanho e na fonte em que será lido, este símbolo pode ser confundido com outro, ou parece algo que não se consegue digitar?

**Sinal de alerta.** “Na minha tela está ótimo.”

**O que fazer.** Quando um símbolo se presta a confusão, troque-o por uma palavra: “98 sobre 441” em vez de “98 ÷ 441”.

### 41. Confira no formato que o leitor de fato vê

`from: 2ea94f41` · `by: ai`

**A ideia.** Encontrar uma palavra no texto não prova que ela aparece. O texto pode estar em algum lugar do documento enquanto o formato que deveria exibi-lo sai vazio.

**Exemplo.** Três passos numerados saíram como marcadores vazios. A verificação automática passou porque aquelas palavras apareciam em outro lugar do documento.

**Outro exemplo.** Um aviso de “há mais colunas à direita” foi adicionado e dado como pronto porque o código estava lá. Ele nunca apareceu: um estilo geral de tabela removeu a condição que o ativava. Outra pessoa viu numa captura de tela.

**Mais um exemplo.** Uma opção de resposta dizia “Total: {2 * 78}” no arquivo. Quando a página foi desenhada, o sistema calculou o que estava entre as chaves e mostrou “Total: 156”: duas opções idênticas. Só quem olhou a tela viu.

**Variante.** As capturas de tela que um revisor julga podem mostrar uma tela que ninguém alcança. A ferramenta de captura de um curso respondia cada exercício de código com uma linha de preenchimento só para seguir em frente, então a captura “depois” mostrava essa linha e a mensagem “resultado não esperado”: os revisores nunca viram o que o estudante vê ao acertar. No desktop, as capturas também pegavam o cabeçalho e o menu lateral, e a lição saía como uma faixa ilegível. Ao capturar para revisão, responda cada passo como um usuário bem-sucedido responderia, e capture apenas a parte em revisão.

**Pergunta detectora.** Eu vi o elemento exato como o leitor o vê, ou só encontrei a palavra (ou o código) na fonte?

**Sinal de alerta.** “A palavra está no arquivo” · “é uma correção de uma linha”.

**O que fazer.** Confira o elemento exato, como “estes três passos, como marcadores”, e veja a página como o leitor vai vê-la pelo menos uma vez. Uma correção pequena também é conferida: é onde outra regra menos se espera que a sobrescreva. E na primeira vez que usar um recurso novo na página (um bloco de código, um cabeçalho fixo), veja também no celular, antes de ele ir para um segundo lugar (ver a lição 93).

### 45. Alguém também percorre o caminho do erro

`from: 93409a9c` · `by: ai`

**A ideia.** Se você testa só o que acontece quando tudo dá certo, quem comete um erro encontra a falha. E, ao aprender, cometer erros é a coisa mais comum.

**Exemplo.** Uma célula de consulta contava uma tentativa só quando a consulta rodava. Com um erro de digitação, o botão para avançar nunca era ativado, e a pessoa ficava presa. Os testes passavam, porque sempre rodavam a consulta inicial, que não tinha erros.

**Pergunta detectora.** Se o usuário faz o erro mais provável (um erro de digitação, uma resposta vazia, dois cliques), o que ele vê, e consegue continuar?

**Sinal de alerta.** “Funciona com a resposta certa.”

**O que fazer.** Para cada controle, teste três caminhos: o bom, o erro mais comum e o vazio. Os três dizem o que aconteceu e deixam o usuário continuar.

### 46. O que roda a cada requisição não pode crescer com o conteúdo

`from: b7ad7ec2` · `by: ai`

**A ideia.** Algo feito em toda página, como ler todo o conteúdo ou recalcular um índice, custa pouco com dez páginas e muito com cem. Cresce aos poucos e ninguém percebe, até que algo comece a falhar “de vez em quando”.

**Exemplo.** Toda página de um site lia e processava todo o conteúdo para montar o sumário. Sozinha, uma página levava 0.4 s. Mas a barra lateral pedia cerca de 40 de uma vez, e juntas levavam 16 s. Meses depois, os testes começaram a falhar ao trocar de página, e a falha parecia um problema do próprio teste.

**Pergunta detectora.** Este código que roda em toda requisição percorre todo o conteúdo? Quanto tempo leva hoje, quanto leva com o dobro, e quanto leva com muitas requisições ao mesmo tempo?

**Sinal de alerta.** “Carrega rápido localmente” · “é uma falha intermitente”.

**O que fazer.** Meça no servidor compilado e no jeito como as pessoas o usam, com todas as requisições juntas, e não uma página isolada. Guarde em cache o que não muda enquanto o servidor roda, e deixe um teste que meça isso com o caso que de fato deixou tudo lento.

### 49. Uma regra geral não pode vencer em silêncio as específicas

`from: 36aff09b` · `by: ai`

**A ideia.** Uma regra que vale para tudo (um estilo global, um valor padrão) pode sobrescrever o que cada peça decidiu para si mesma, sem que nada avise. Também falha ao contrário: um estilo definido numa caixa não chega às peças de dentro que têm o seu próprio, e botões, campos de texto e listas de seleção pegam a fonte do navegador.

**Exemplo.** O estilo de foco do teclado, escrito para o site inteiro, vinha com seu próprio raio de borda. Como ficava acima dos estilos de cada componente, um botão em formato de pílula mudava de forma ao receber foco pelo teclado. Ninguém notou, porque com o mouse o foco não aparece.

**Outro exemplo.** Um site de aprendizado trazia `noindex` no layout raiz, escolhido quando ele só rodava localmente. Quando a página de inscrição e a página inicial foram para o ar, as duas herdaram a marcação e não podiam aparecer nos resultados de busca até alguém pedir um trabalho de busca.

**Mais um exemplo.** Um jogo de navegador usava uma fonte pixelada com quase nenhum espaço entre as palavras, então a caixa de diálogo recebeu um `word-spacing` maior. As falas dos personagens ficaram bem; as opções de resposta, que eram botões, saíram como “Whereareyoufrom?”. O dono percebeu jogando.

**Pergunta detectora.** Esta regra geral mexe em algo que cada peça já decide para si? Se elas entram em conflito, qual vence? Ou uma peça nova herda um padrão escolhido para um trabalho que não é o dela? Um estilo que eu defino numa caixa chega a todo tipo de filho, inclusive os controles?

**Sinal de alerta.** “Deixei global para não ter que repetir.” · “A página está em produção, então está visível.” · “Defini na caixa, tudo herda.”

**O que fazer.** Deixe a regra geral mexer só no que é dela (o contorno do foco, e não a forma). Se ela deve vencer de propósito, escreva isso ao lado. E teste na peça mais diferente, e não só na comum. Uma página pública nova declara o próprio valor (`index, follow`) e é conferida no HTML e nos cabeçalhos que o site no ar entrega (ver as lições 7 e 18). Um estilo de texto pensado para os controles dentro de uma caixa é definido neles, ou repassado com `font: inherit` e `word-spacing: inherit`; confira numa captura de tela de cada tipo de filho (o texto, cada opção, cada campo).

### 57. Uma tecla chega de forma diferente em cada sistema

`from: 13762f96` · `by: ai`

**A ideia.** O que um programa recebe de uma tecla depende do sistema e do layout do teclado. No Windows, AltGr chega como Ctrl e Alt juntos; no Mac, muitos símbolos são digitados com Option; a mesma posição de tecla digita outro símbolo em outro layout. Código que filtra teclas pelos modificadores, testado só com a tecla que o teste envia, rejeita quem fez tudo certo.

**Exemplo.** Um exercício web pedia que os alunos digitassem símbolos um a um, e ignorava toda tecla que viesse com Ctrl, para que atalhos não fossem contados. Num teclado com layout espanhol no Windows, o @ é digitado com AltGr, que chega como Ctrl e Alt: ninguém nessa configuração conseguia terminar. O teste enviava o @ sem modificador e passava. Um revisor encontrou o problema ao ler o código.

**Pergunta detectora.** Testei esta tecla do jeito que ela chega no Windows, no Mac e em outro layout, com os modificadores, ou só do jeito que o teste a envia?

**Sinal de alerta.** “No teste ela passa.”

**O que fazer.** Antes de filtrar uma tecla pelos modificadores, liste como ela chega em cada sistema (AltGr: Ctrl e Alt no Windows, que `getModifierState("AltGraph")` distingue; Option: `altKey`; Command: `metaKey`), ou aceite a tecla quando `event.key` for o caractere esperado, seja lá o que tenha vindo junto. Escreva o teste com o evento que cada sistema envia, não com o caractere puro (ver a lição 13). O que não pode ser simulado (um atalho que o próprio sistema reserva) ganha outro caminho na mesma tela, e uma pessoa o testa numa máquina real.

### 59. Um evento de algo já substituído não pode agir

`from: 7847058f` · `by: ai`

**A ideia.** Quando algo pode ser iniciado de novo antes de o anterior terminar (um microfone, uma busca, uma conexão, um temporizador), o callback atrasado do anterior chega enquanto o novo está rodando. Se ele não verificar que ainda é o atual, age sobre o novo estado: reinicia, envia ou sobrescreve.

**Exemplo.** Um botão de ditado iniciava um reconhecedor de voz; no evento de “fim” ele enviava o texto ou, se a escuta ainda estivesse ativa, reiniciava. Entre o “pronto” e esse evento havia meio segundo com o botão já de volta a “falar”. Um clique rápido iniciou um novo reconhecedor, e o evento de fim do antigo viu “ainda ouvindo” e se reiniciou. O microfone ficou ligado enquanto a voz sintetizada do outro lado respondia, e transcreveu essa voz como se a pessoa tivesse falado.

**Pergunta detectora.** Se isto for iniciado de novo antes de o anterior terminar, o callback atrasado do anterior pode agir sobre o novo? O que impede que ele seja iniciado de novo enquanto o anterior ainda está fechando?

**Sinal de alerta.** “Quando termina, ele verifica a flag e decide”.

**O que fazer.** Cada callback verifica primeiro se a sua instância ainda é a atual (`if (current !== me) return`), e o controle continua desativado (ou `aria-disabled`, ver a lição WEB-4) enquanto o anterior termina de fechar. Para testar, dê duplo clique, ou dispare duas buscas seguidas em que a primeira é mais lenta.

### 73. Uma página que precisa convencer é desenhada a partir do que ela mostra

`from: a71c6a9e` · `by: ai`

**A ideia.** Uma página que precisa convencer alguém (se inscrever, comprar, participar) é construída a partir das imagens e das peças que as pessoas veem; as palavras vêm junto com elas. Escrita primeiro como texto e decorada depois, ela se lê como um documento, não como um convite.

**Exemplo.** Uma página de inscrição para uma aula ao vivo gratuita saiu correta (acessível, honesta, arrumada), mas feita de parágrafos e um cartão de data. O responsável achou que estava “simples demais, sem imagens”. Refeita a partir do que mostra (uma peça única que ninguém mais tem na primeira tela, cada seção sustentada por uma imagem ou por uma peça pesada, cerca de 80 palavras por tela), foi aprovada de imediato.

**Pergunta detectora.** Se eu apagar cada palavra da página, o que cada seção ainda diz com o que sobra? A primeira tela mostra o resultado prometido, ou só o descreve?

**Sinal de alerta.** “O conteúdo está pronto; as imagens a gente põe depois.”

**O que fazer.** Antes do primeiro parágrafo, liste o que a página pode mostrar (fotos reais da pessoa, o produto funcionando, dados inventados que somam certo, desenhados com código) e decida qual peça sustenta cada seção. Desenhe imagens de dados ou de telas com código, para que cada número e rótulo nelas seja real; imagens de pessoas são fotos reais. Depois escreva o texto, o mínimo que funciona.

### 77. Um gráfico animado não pode mentir no meio do caminho

`from: d65db198` · `by: ai`

**A ideia.** Enquanto uma barra de gráfico cresce, cada quadro também é lido como gráfico. Se cada barra avança no próprio relógio, no meio da animação a ordem e as proporções diferem dos dados, e alguém pode ler a mentira antes de ela terminar.

**Exemplo.** Barras de salário por país cresciam com a rolagem da página, cada uma guiada pela própria posição na tela. No meio da descida, a barra “nível de entrada” parecia maior que a barra “todos os níveis”, porque a barra de baixo estava mais atrasada. Isso apareceu numa captura de tela tirada no meio da animação, e não na final.

**Pergunta detectora.** No meio da animação, cada barra está na mesma porcentagem do seu tamanho final? Eu medi um quadro intermediário, ou só olhei o final?

**Sinal de alerta.** “Fica certo quando termina.”

**O que fazer.** Dê a todas as barras um único relógio compartilhado: o mesmo início e a mesma duração, ou uma linha do tempo para a lista inteira em vez de uma por barra. Meça a largura atual de cada barra dividida pela largura final, em três momentos (antes, no meio e no fim): cada barra precisa dar o mesmo número em cada momento. Com movimento reduzido, mostre-as completas desde o início.

### 80. A aparência de um personagem não vem do rótulo do seu grupo

`from: 247fa72e` · `by: ai`

**A ideia.** Quando a aparência de uma pessoa (pele, cabelo, traços, roupas) é desenhada ou escolhida a partir do país ou do grupo dela, o resultado é o traço que o rótulo sugere, e não o que as pessoas reais têm. Parece representação, mas impõe uma aparência padrão que a maioria daquele grupo não tem, e quem é de lá lê como estereótipo.

**Exemplo.** Em um curso com personagens de vários países, a personagem de uma região saiu com a pele mais escura e o cabelo crespo que o rótulo sugeria, embora ninguém tivesse pedido isso, só por causa de onde ela era. O responsável, dessa região, observou que a maioria das pessoas de lá não tem essa aparência. A regra que ficou: a aparência é decidida por personagem; um tom que é real no país dela é aceitável, e não é aceitável uma aparência imposta ou falsa, nem uma fantasia ou símbolos do país.

**Pergunta detectora.** Por que este personagem tem esta aparência: por quem ele é, ou pelo rótulo do grupo dele? Se eu mudasse o país dele, eu mudaria o desenho? Ele usa algo cuja única função é dizer de onde ele é?

**Sinal de alerta.** “É assim que alguém de lá é” · “assim fica claro de qual país ele é.”

**O que fazer.** Escreva a ficha de cada personagem (personalidade, idade, o que faz) antes da aparência, e decida a aparência pela ficha, não pelo país. Revise o elenco inteiro junto: deve haver variedade, e nenhum grupo deve ter uma aparência única. Peça que alguém que não seja o autor revise, com esta pergunta nos critérios de avaliação.

### 85. O que aparece ao passar o ponteiro tem que sumir quando ele sai

`from: 1b955f77` · `by: ai`

**A ideia.** Um aviso que aparece quando o ponteiro entra (uma tradução, um balão de ajuda, um menu) e não tem saída fica na tela cobrindo o resto. Para a pessoa, passar o ponteiro é o pedido; afastar é o sinal de “pronto”.

**Exemplo.** Em um jogo com diálogos em inglês, passar o ponteiro sobre uma palavra mostrava a tradução acima da caixa de diálogo. Quando o ponteiro saía, a tradução ficava, e o dono pediu que ela sumisse sozinha. O código tinha a entrada (`pointerenter`) e não a saída (`pointerleave`).

**Pergunta detectora.** O que eu mostro quando o ponteiro entra: o que esconde isso quando ele sai? E no celular, onde não há ponteiro, o que mostra e o que esconde?

**Sinal de alerta.** Um `onMouseEnter` ou `onPointerEnter` sem o par de saída · “ele some quando a pessoa seguir em frente”.

**O que fazer.** Escreva cada estado junto com a sua entrada e a sua saída. Distinga o que é pedido de propósito (um botão, uma tecla: fica até ser pedido de novo) do que aparece ao passar (sai ao afastar). No toque, um segundo toque remove. Teste: entre, saia e confira que sumiu. Testar o outro caminho também é a lição 45; um reset que limpa todas as cópias é a lição 9.

### 89. Cada regra que rejeita diz o próprio nome

`from: 88493ceb` · `by: ai`

**A ideia.** Quando uma resposta pode falhar em várias regras e todas mostram a mesma mensagem, quem errou não sabe o que mudar. Tenta às cegas, se frustra e trava, mesmo que tenha entendido o que está sendo ensinado.

**Exemplo.** Um exercício pedia que o aluno escrevesse uma pergunta completa. Por dentro, ela exigia pontos de interrogação e pelo menos 10 palavras, e as duas falhas diziam a mesma coisa: “Escreva como uma frase completa, com suas 4 partes”. O dono, testando, não conseguia passar. A correção: uma mensagem por regra (“comece com ¿ e termine com ?”, “use pelo menos 10 palavras”) e, a partir da segunda tentativa, a forma da resposta, sem a resposta em si.

**Pergunta detectora.** Em quantas condições esta resposta pode falhar? Cada uma tem uma mensagem própria que a nomeia, e alguma regra que rejeita está faltando nas instruções?

**Sinal de alerta.** Um `if (a || b)` que rejeita com um único texto, ou uma regra de validação que as instruções nunca mencionam.

**O que fazer.** Separe as condições e dê a cada uma uma mensagem que diga qual falhou e o que fazer. Toda regra que rejeita também está dita nas instruções. Teste quebrando cada regra sozinha. Percorrer o caminho do erro é a lição 45; uma dica que aponta a causa, e não a resposta, é a EDU-5.

### 90. Trabalho agendado depois do fim do que o contém não acontece, e nada avisa

`from: eb2765bd` · `by: ai`

**A ideia.** Trabalho programado para rodar mais tarde (uma ação numa cena, um callback atrasado, uma asserção que espera) vive dentro de algo que tem fim: a cena, o processo, o teste. Se o seu horário cai depois desse fim, seja porque o contêiner encurtou, seja porque o horário foi encadeado depois de outra etapa, ele simplesmente nunca roda. Nada falha, e o que sobra quase parece certo.

**Exemplo.** Um vídeo de tutorial, gerado por código, marcou 5 caixas de uma lista de verificação enquanto mostrava um post de fórum sendo preenchido. A primeira caixa era marcada quando a digitação do título terminava, mas a digitação terminava depois do fim da cena: a caixa nunca foi marcada, e o script tinha passado por duas revisões. Só foi percebido ao revisar quadros: menos caixas marcadas do que a narração contava.

**Pergunta detectora.** Para cada coisa programada para acontecer depois, o horário dela cai antes do fim do que a contém (a cena, o processo, o teste)? Se o horário é calculado a partir de outra etapa, o que acontece quando essa etapa ou o contêiner encurta?

**Sinal de alerta.** Um horário calculado como “quando a anterior terminar” · uma cena ou uma execução encurtada depois de os horários terem sido definidos · um estado final com menos marcas do que o plano conta.

**O que fazer.** Limite cada horário calculado ao fim do seu contêiner (o que vier primeiro: o horário, ou o fim menos uma margem), ou faça o contêiner esperar pelo trabalho pendente. Depois confira o estado final contra o que o plano diz que já deveria ter acontecido: num vídeo, o último quadro de cada cena contra a narração. Pôr cada ação na palavra que a nomeia é a lição VIDEO-1; um teste que se desliga sem avisar é a lição 15.

### 94. Ajuda pedida abre ao lado do que explica, nunca por cima

`from: 62e56760` · `by: ai`

**A ideia.** Ajuda que o usuário pede (uma tradução, uma explicação, uma dica) vai para um lugar que não cubra o que ele está vendo nem o que a ajuda explica. Quando a regra “nada por cima da visão principal” existe só num comentário de código ou na memória de alguém, o próximo painel reaproveita o espaço que já fica por cima, porque é a mudança mais curta. Uma regra de posicionamento que importa vira um teste que mede as caixas.

**Exemplo.** Um jogo de aprender idiomas ganhou um botão “mostrar tradução”. O novo painel foi desenhado no mesmo lugar da sobreposição de dicas, por cima do mapa. A captura de tela foi conferida só para “o botão funciona”, não para o que ela cobria, e o dono percebeu que ela escondia o mapa, depois de o mesmo problema já ter sido corrigido uma vez.

**Pergunta detectora.** Quando este novo painel aparece, o que ele cobre, em cada tamanho de tela? A regra de posicionamento está num teste que mede a caixa, ou só num comentário? Ao olhar a captura de tela, conferi o que ela cobre ou só que funciona?

**Sinal de alerta.** “Vou colocar onde a dica já aparece” · uma camada flutuante nova (uma sobreposição, uma janela modal; em CSS `absolute` ou `fixed`) por cima da área principal · uma captura de tela aprovada porque “aparece”.

**O que fazer.** Coloque a ajuda pedida ao lado ou abaixo da área principal, ou numa barra de ferramentas em telas pequenas. No teste de ponta a ponta, abra o painel e compare a caixa dele com a da visão principal: as duas não podem se sobrepor. Veja o teste falhar com a posição antiga antes de confiar nele (ver a lição 13). Uma mudança que o usuário não vê é o caso gêmeo, a lição 32; uma captura de tela julgada por uma só propriedade é a lição 19.

### VIDEO-1. Em um vídeo, cada ação cai quando a narração a nomeia

`from: 724d163f` · `by: ai`

**A ideia.** Quando a tela faz algo antes ou depois de a voz dizer, o espectador olha para o que não está ouvindo e ouve o que não está vendo. Um clique que acontece antes da palavra que o nomeia ensina o clique sem o nome.

**Exemplo.** Em uma série de vídeos narrados de planilhas, feitos com código, cada clique era posicionado como uma fração da sua cena. Um revisor pedagógico encontrou cliques que aconteciam antes de a voz nomear a opção (uma cor no painel lateral), e uma frase que abria com contexto enquanto o cursor já fazia o primeiro clique. A regra que saiu disso: se uma frase abre com contexto, esse trecho não tem cliques, e cada clique cai sobre a palavra que o nomeia.

**Outro exemplo.** Na mesma série, o dono do curso disse que um vídeo passava de uma ideia para a outra depressa demais. Uma pausa parada de 1 a 1,5 segundos no fim de cada ideia nova resolveu.

**Mais um exemplo.** Em vídeos do mesmo tipo, a voz dizia “deixamos aberto, C2:C” enquanto a tela mostrava C1:C1000. Outra frase dizia “envolvemos em IFERROR” sem dizer onde o cursor vai, e sem nomear as aspas que são digitadas. O revisor pedagógico marcou as duas como obrigatórias.

**Pergunta detectora.** Para cada clique e cada tecla pressionada nesta cena, em qual palavra da narração ele cai? Essa palavra o nomeia? A narração diz o que o quadro mostra, e diz onde cada movimento é feito? Cada ideia nova termina com um momento parado antes de começar a próxima?

**Sinal de alerta.** “Diz isso mais ou menos aí” · “é uma fração da cena, encaixa” · “a imagem deixa claro”.

**O que fazer.** Se a voz não dá a marcação de tempo de cada palavra, posicione cada ação pelo lugar que a palavra dela ocupa na frase (os caracteres antes dela), e confira no vídeo completo, na velocidade real, e não em quadros parados. Se o motor de voz dá marcações de tempo por palavra, posicione as ações nelas. Trocar a voz ou reescrever uma frase desloca todas as palavras: confira a cena de novo. Feche cada ideia nova com uma pausa parada curta, de cerca de um segundo, e julgue também na velocidade real. O que a voz diz é conferido contra o quadro em que ela toca (renderize exatamente esse quadro); quando cada ação cai é conferido na velocidade real. Onde a voz e o quadro não batem, mude um dos dois. A narração diz onde cada movimento novo é feito, e nomeia cada símbolo na primeira vez em que aparece. Nomear o que o quadro mostra não é ler em voz alta os números que ele já traz (lição 99).

### VIDEO-2. Em um vídeo, o que muda sem aparecer é marcado

`from: c7d1a08d` · `by: ai`

**A ideia.** Quando o efeito de um passo não aparece na tela (tirar um espaço extra no fim do texto, transformar uma fórmula no seu valor), um vídeo que mostra esse passo parece não fazer nada. O espectador não pode clicar à vontade para descobrir, então o vídeo precisa marcar o que mudou e ficar parado tempo suficiente para a marca ser vista.

**Exemplo.** Um vídeo gerado ensinava a remover espaços extras de uma coluna de planilha e depois colar o resultado só como valores. A coluna limpa parecia exatamente igual à suja, e colar valores não mudava nada visível. O dono do curso assistiu e disse que a mudança não era perceptível e que não ficava claro por que colar só valores importava. Foi corrigido com um ponto laranja em cada espaço extra, uma cena lado a lado com as duas colunas e uma seta da célula de origem até a fórmula que a lê, cada uma mantida parada por um momento.

**Pergunta detectora.** Com o som desligado, a tela mostra o que este passo mudou, e fica nisso tempo suficiente para ser visto?

**Sinal de alerta.** “A narração explica” · “a mudança é sutil, mas está lá”.

**O que fazer.** Para cada passo do roteiro, anote o que muda na tela. Se nada visível muda, acrescente uma marca (um ponto, a barra de fórmulas, uma seta, um antes e depois lado a lado), mantenha o quadro nela por um momento e diga na narração que aquela é a marca do vídeo, e não a do programa.

### WEB-2. Um formulário público recebe robôs desde o primeiro dia

`from: 6a05ed7d` · `by: ai`

**A ideia.** Um formulário aberto na internet não é preenchido só por pessoas. Se nada impede envios automáticos e quem lê as mensagens não consegue limpá-las, a primeira onda de lixo enterra os clientes de verdade.

**Exemplo.** Nas duas execuções da simulação Web, o formulário de contato aceitou 650 mensagens de um script em poucos segundos, todas dizendo “obrigado”. O administrador não tinha páginas nem botão de apagar: a página de administração cresceu entre um e seis milhões de pixels de altura, e no celular o texto da mensagem saía da tela. Nas duas vezes, quem construiu anotou como pendência.

**Pergunta detectora.** Se amanhã chegarem mil mensagens falsas, como o dono encontra a única real, e como apaga o resto?

**Sinal de alerta.** “É um site pequeno, ninguém vai atacar” · “a gente põe o limite depois”.

**O que fazer.** Desde o início, um freio barato: um campo oculto que as pessoas não preenchem, e um limite de envios por endereço por minuto. E um administrador com páginas, as mais recentes primeiro, e uma forma de apagar ou marcar como lixo. Teste enviando centenas de mensagens com um script e abrindo a administração no celular.

### WEB-3. Um fallback que ninguém testou não é fallback

`from: c0e4cb66` · `by: ai`

**A ideia.** Um formulário com `method` e `action` promete um plano B que funciona mesmo se o JavaScript falhar. Se o servidor só responde o que o JavaScript espera, a promessa é falsa e a pessoa acaba olhando para código.

**Exemplo.** Nas duas execuções da simulação Web, o formulário enviava com JavaScript e declarava `method="post"`. Sem JavaScript, numa versão o servidor rejeitava o envio com uma linha de JSON e a mensagem se perdia; na outra salvava a mensagem e mostrava só `{"ok":true}` numa página em branco. O resumo desta segunda versão dizia que ela não enviaria sem JavaScript.

**Pergunta detectora.** Se este arquivo de JavaScript não carregar, o que a pessoa vê quando envia?

**Sinal de alerta.** “Todo mundo tem JavaScript mesmo” · “deixo o `action` aí, por precaução”.

**O que fazer.** Decida por uma de duas opções e teste: ou o servidor aceita o envio normal e responde com uma página (ou redireciona para uma página de agradecimento), ou o formulário não declara um fallback que não tem. Envie uma vez com JavaScript desligado.

### WEB-4. Se você desabilita o botão, o foco vai junto

`from: 4dc9e2b6` · `by: ai`

**A ideia.** Desabilitar o botão durante o envio evita o duplo envio, mas o botão perde o foco e o navegador passa o foco para o documento. Quem usa o teclado, depois do aviso, recomeça do início.

**Exemplo.** Nas duas execuções da simulação Web, o envio desabilitava o botão. Com um e-mail que o servidor rejeitou, o aviso apareceu abaixo do botão, o foco caiu no documento, e o próximo Tab levou o usuário ao primeiro link da página, longe do campo que precisava de correção.

**Pergunta detectora.** Depois do envio, dê certo ou não, para onde vai o foco e para onde vai o próximo Tab?

**Sinal de alerta.** “Desabilito para ninguém enviar duas vezes.”

**O que fazer.** Quando o envio terminar, coloque o foco onde a pessoa precisa continuar: no campo com erro (marcado com `aria-invalid` e a mensagem ao lado) ou no aviso de sucesso. Ou evite o duplo envio sem desabilitar, usando `aria-disabled` e uma flag. Percorra o erro usando só o teclado.

### WEB-5. Login com senha sem limite de tentativas só é tão forte quanto a senha mais fraca

`from: 0e974320` · `by: ai`

**A ideia.** Um login que responde a cada senha errada em velocidade máxima permite que qualquer um tente milhares por minuto. Uma senha padrão forte esconde o problema até o dono definir a sua, e nada impede que essa seja curta.

**Exemplo.** Nas duas execuções da repetição da simulação Web, a página administrativa pedia uma senha e nunca limitava as tentativas erradas: 200 senhas erradas seguidas receberam 200 recusas em menos de um segundo, nenhuma bloqueada. A senha padrão era longa e aleatória, mas o resumo de quem construiu o site explicava ao dono como definir uma nova, e nada exigia que ela fosse longa.

**Pergunta detectora.** Quantas senhas erradas alguém consegue testar nesse login em um minuto, e o que acontece depois da quinta?

**Sinal de alerta.** “A senha padrão é forte” · “é só a página administrativa”.

**O que fazer.** Desacelere ou bloqueie as falhas repetidas, por endereço e por conta, com uma espera que cresce a cada falha. Exija um tamanho mínimo quando o dono definir uma senha. Teste: envie vinte senhas erradas seguidas e confira que as últimas são recusadas.
