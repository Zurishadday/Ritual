# Git e processo

O que vale quando você salva, fecha, passa adiante ou coordena: commits, estados, pendências, trabalho em paralelo.

### 8. Liste os consumidores, não os lembre

`from: 9aa0b62b` · `by: ai`

**A ideia.** Quando você muda um dado que outros leem pelo nome, a lista de quem o lê precisa estar escrita. A memória sempre deixa um de fora.

**Exemplo.** Os rótulos de três telas foram atualizados depois que um modelo mudou. A quarta, que ninguém lembrou, continuou oferecendo opções do modelo anterior.

**Outro exemplo.** Ao escrever um capítulo, afirmou-se de memória que o leitor já conhecia três funções de um capítulo anterior. Uma busca mostrou que o capítulo ensinava só uma, e que outro capítulo já tinha explicado o tema apresentado como novo.

**Mais um exemplo.** Uma mudança foi salva com a lista de arquivos escrita de memória, e um ficou de fora: justamente o que fazia a coisa nova funcionar. A lista de mudanças pendentes, revisada depois, mostrou isso. Outra vez, um commit dizia que uma cópia de alguns arquivos estava “atualizada” enquanto três deles faltavam; outro revisor encontrou.

**Um quarto exemplo.** Uma conversa inteira era sobre a página inicial de um site. Chegou uma captura de tela de uma lista de blocos da programação com “melhore isto”. Buscar o texto da lista achou só o arquivo da página de um evento passado: a página inicial não continha o texto, ela importava a lista desse arquivo. A página do evento foi alterada e publicada, e a página inicial ficou como estava. A pessoa: “isto era para a página inicial; esse evento já passou há muito tempo”. Uma busca por quem importava a lista teria mostrado a página inicial de imediato.

**Pergunta detectora.** De onde tirei a lista de quem usa isto: de uma busca ou da memória? Um texto que a pessoa aponta: em quais telas ele aparece, e de qual delas estamos falando?

**Sinal de alerta.** “Já cobri os três lugares onde é usado” · “eles já viram isso” · “já adicionei tudo”. · Uma busca que acha o texto em um arquivo, e não é a tela da conversa.

**O que fazer.** Mantenha um mapa escrito de impactos por tipo de mudança. Percorra-o inteiro, dizendo “muda” ou “não se aplica porque…”, e se a mudança cria um novo consumidor, adicione-o na mesma mudança. Antes de citar uma fonte, copie a frase que você está afirmando dela: o que alguém diz que outra pessoa fez ou viu também precisa ser conferido. Antes de escrever que uma cópia está “completa” ou “atualizada”, compare a lista do que ela deveria ter com a lista do que ela tem. Quando a pessoa aponta para algo (“isto”, uma captura de tela), as telas que importam o texto dele são os seus leitores: busque quem usa o texto, e não só onde ele está escrito, abra a tela de que a conversa trata e veja ali o elemento antes de mudá-lo, e pergunte se mais de um se encaixa (ver as lições 41 e 38).

### 9. Um estado vive em vários registros: mova-os juntos

`from: 24d370c2` · `by: ai`

**A ideia.** Fechar uma pendência costuma envolver três lugares: a lista de pendências, o teste que a vigia e o documento que a descreve. Se você mexe em um, os outros contradizem.

**Exemplo.** Uma pendência foi marcada como fechada na lista, mas o teste que a vigiava ainda estava marcado como “esperado que falhe”, e o documento ainda a descrevia como aberta. Três lugares, três versões.

**Outro exemplo.** Uma caixa de texto era preenchida por ditado por voz, que mantinha o texto numa variável separada, e o botão de enviar mandava essa variável. A pessoa apagou a primeira metade à mão enquanto ainda ditava, e o texto inteiro foi enviado, com a parte apagada. Depois, enviar limpava a caixa, mas não a variável, então o ditado seguinte começava com a mensagem anterior.

**Mais um exemplo.** Uma caixa de pergunta perguntava se devia publicar um texto e mostrava o rascunho salvo como prévia. O script que publicava montava o próprio corpo a partir desse rascunho: um prefixo no título, campos que o rascunho não tinha. A pessoa teria dito sim a um texto que não era o que foi publicado; um revisor pegou isso antes do primeiro uso, e agora a prévia vem da mesma função que publica.

**Um quarto exemplo.** Para guardar três chaves de API, a pessoa recebeu só o comando do ambiente de staging. As chaves foram parar só lá, e ela precisou voltar à página do provedor para copiá-las de novo para a produção.

**Pergunta detectora.** Que outros lugares afirmam este estado? Nomeie-os antes de salvar. E o que eu envio ou salvo: vem da cópia que a pessoa vê, ou de uma guardada à parte? Um valor que a pessoa me entrega: para quantos lugares ele vai?

**Sinal de alerta.** “Atualizo o outro lado depois.” · “A variável já tem o texto, vou enviar essa.” · “Primeiro o staging, depois a produção.”

**O que fazer.** A unidade de trabalho é o conjunto completo, na mesma mudança. O que é enviado ou salvo vem do que a pessoa vê, e todo envio ou reset limpa todas as cópias de uma vez, numa só linha de código. Um valor que vai para vários ambientes recebe os comandos de todos os ambientes juntos, enquanto a pessoa tem o valor à vista.

### 30. Explique antes de agir, e espere o sim

`from: a2c8ffe9` · `by: ai`

**A ideia.** Andar rápido na direção errada não é progresso.

**Exemplo.** A estrutura de pastas de um projeto inteiro foi reorganizada sem aviso. A mudança estava correta em si, e foi desfeita por completo, porque outra pessoa já tinha decidido aquela estrutura por motivos que não estavam no código.

**Outro exemplo.** Pediram a uma pessoa que escolhesse entre desligar uma verificação automática por padrão ou mantê-la ligada. A pergunta mostrava só os ganhos e chamava a verificação pelo nome que ela tem no código. A pessoa disse sim; a mudança foi feita e publicada. Depois ela perguntou o que isso poderia prejudicar, e passaram mais quatro explicações até ela conseguir dizer o que tinha sido desligado.

**Pergunta detectora.** Este bloco é grande, difícil de desfazer, ou muda algo que outra pessoa já decidiu? Se sim, explique e espere. Se não, diga o que vai fazer e siga em frente: pedir permissão para cada passo também tem custo. Ao pedir um sim: eu disse, com as palavras da pessoa, o que poderia dar errado?

**Sinal de alerta.** “Já sei o que eles querem.” · “Opção 1 (recomendada)” só com as vantagens.

**O que fazer.** Antes de cada bloco grande de trabalho, explique em linguagem simples o que vai fazer e por quê, e espere a confirmação. Ao oferecer opções, dê a cada uma uma linha sobre o que pode dar errado e o quão fácil é desfazer, e nomeie as coisas pelo que fazem, e não pelo nome que têm no código. Se a resposta for uma pergunta, a decisão ainda não foi tomada.

### 35. Uma lista de pendências escrita de passagem fica velha

`from: 6deec922` · `by: ai`

**A ideia.** O que você anotou como “para depois” enquanto fazia outra coisa pode não existir mais, ou pode ter sido uma decisão deliberada.

**Exemplo.** Uma nota dizia “remover o filtro de data”. Quando finalmente foi trabalhada, o filtro já era uma decisão escrita da equipe, e removê-lo quebrou um relatório.

**Pergunta detectora.** Eu verifiquei este item hoje, ou vou trabalhar nele só porque está escrito?

**Sinal de alerta.** “Estava na lista.”

**O que fazer.** Antes de trabalhar numa pendência, verifique-a hoje e procure uma decisão escrita dizendo que ela foi deixada assim de propósito.

### 40. O registro diz o que ficou e por quê, não uma crônica de erros

`from: 8309d6b7` · `by: ai`

**A ideia.** Um histórico de mudanças serve para entender o produto, não para narrar os erros já resolvidos de quem fez a mudança.

**Exemplo.** Um histórico dizia “A foi tentado e falhou; B foi tentado e falhou; C ficou”. Quem lesse meses depois só precisava de C e do motivo, e tinha de ler três parágrafos para achá-lo.

**Pergunta detectora.** Esta linha ajuda a entender o produto ou a não repetir um erro, ou só registra o que aconteceu comigo?

**Sinal de alerta.** “Vamos guardar registro de tudo o que aconteceu.”

**O que fazer.** Escreva o estado final e o motivo. O que foi tentado e falhou só entra se ensina algo que alguém precisa para não repetir.

### 47. O que se trabalha em paralelo colide no que é compartilhado

`from: ab294366` · `by: ai`

**A ideia.** Quando várias pessoas trabalham ao mesmo tempo, cada uma vê bem a sua parte. O que elas compartilham (os testes, os dados, os documentos do projeto inteiro) combina as mudanças de todas: nomes que colidem, cópias que ficam para trás, testes que leem um trabalho de outra pessoa ainda incompleto. Integrar é trabalho, não é colar.

**Exemplo.** Quatro pessoas escreviam cada uma uma peça ao mesmo tempo e deixavam as partes compartilhadas como entrega. Na integração, duas entregas usaram um nome que já existia no teste compartilhado, e o teste parou de rodar. Outro teste guardava uma cópia do que verificava; a peça mudou e a cópia não. Uma rodada de testes falhou por causa de uma imagem que outra pessoa ainda estava desenhando. E no fim, cada peça não podia ser salva separadamente: os arquivos compartilhados já carregavam mudanças de todos.

**Outro exemplo.** Duas conversas trabalhavam na mesma pasta, que compartilha mais do que arquivos: uma branch ativa, uma saída de build, uma porta de servidor de testes. Uma conversa trocou a pasta para outra branch; o próximo commit da outra caiu nessa branch, e o push para main disse “everything up to date” sem enviar nada. Voltar a pasta para main então levou junto as mudanças não commitadas da primeira conversa.

**Mais um exemplo.** Os testes de uma branch davam “404” numa página nova que existia. A porta de teste, fixada na configuração, estava ocupada pelo servidor da pasta principal, que rodava os próprios testes; esperar não liberou a porta. A correção foi uma porta que cada pasta pode escolher com uma variável de ambiente, com a usual como padrão.

**Um quarto exemplo.** 6 lições de uma mesma história foram escritas ao mesmo tempo, e cada autor decidia de memória o que um personagem tinha ou fazia. Um dizia que uma personagem “não tem martelo” depois de a lição anterior tê-la procurando o martelo na caixa de ferramentas; outro tinha um personagem cansado demais para remar e um quiz cuja resposta certa era que ele remou. Revisores encontraram os dois como perguntas de quiz com duas respostas defensáveis. No mesmo tipo de trabalho, 6 agentes desenharam ao mesmo tempo as ilustrações de um módulo, cada um inventando as suas convenções: o quadro de uma personagem saiu pontilhado enquanto a legenda de uma lição dizia que pontilhado significa seta. E um curso novo que reaproveitou módulos de outro deu ao seu mentor o nome de um personagem que um dos módulos reaproveitados já tinha.

**Pergunta detectora.** Quais duas peças estão tocando ao mesmo tempo (um arquivo, fatos compartilhados), e quem as integra? Meu teste está lendo um trabalho de outra pessoa ainda incompleto? Em qual branch esta pasta está antes do commit, e quem mais a usa? Qual recurso fixo (uma porta, um banco) cópias separadas ainda compartilham?

**Sinal de alerta.** “Cada um testou a sua” · “a falha está na outra peça” · “cada um mexe em arquivos diferentes, não colidem.” · “Dá 404, mas carrega no meu navegador.” · “Cada um faz a sua lição, a gente unifica depois.”

**O que fazer.** Tenha uma pessoa integrando o que é compartilhado, com uma etapa que pare se um nome colidir. Faça os testes lerem o original, e não uma cópia. Rode a suíte de testes completa uma vez, quando todos terminarem, ou sem as peças que ainda estão mudando, e diga quais ficaram de fora. E salve juntas as peças que compartilham arquivos, para que cada versão salva funcione por inteiro. Dê a cada sessão a sua própria pasta (`git worktree`), leia `git status -sb` antes de cada commit, e depois de um push confira se a branch remota tem o commit. Pastas separadas ainda compartilham o que a configuração fixa: torne cada recurso fixo escolhível com uma variável, com o valor usual como padrão, e quando um teste falhar com “not found”, descubra quem ocupa a porta antes de mexer no código (ver a lição 27). O que as peças compartilham sem ser um arquivo (os fatos de uma história, uma legenda, os nomes já usados) vai numa folha escrita antes de o trabalho ser dividido: cada autor a lê primeiro e acrescenta o que cria, e antes de usar um nome procura-o ali e em toda parte emprestada (ver a lição 6).

### 65. Uma regra sobre como trabalhar não tem exceção para passos pequenos

`from: 1f76d0cd` · `by: ai`

**A ideia.** Uma instrução permanente sobre como trabalhar (quem faz o quê, onde roda, com qual ferramenta) não tem exceção de tamanho. “É só uma verificação rápida” é justamente o caso que a regra pretendia cobrir.

**Exemplo.** O usuário tinha pedido, e isso estava salvo na memória, que todo trabalho mecânico (instalações, rodar scripts, transcrever) fosse para um subagente de modelo mais barato, ficando o modelo principal só com o raciocínio. Diante de três arquivos de áudio longos, o modelo principal escreveu e rodou ele mesmo uma transcrição de amostra “para ver o que eles continham”; falhou por causa de uma biblioteca ausente, tentou de novo, e o usuário o interrompeu para lembrar a regra.

**Pergunta detectora.** Antes do primeiro comando de um pedido: existe uma regra permanente (memória, instruções do projeto, o que o usuário disse) sobre quem faz este tipo de passo, ou como? Estou pulando-a porque o passo é “pequeno”?

**Sinal de alerta.** “Primeiro dou uma olhada rápida e delego depois” · “isto é curto demais para valer a pena delegar”.

**O que fazer.** Classifique o passo pelo tipo, e não pelo tamanho: se for mecânico, ele segue o caminho que a regra diz desde o primeiro comando. Se uma exceção fizer sentido de fato, diga isso antes de fazê-la e deixe o usuário decidir.

### 70. Um pedido aberto deriva para o que é mais fácil de criticar: o objetivo e o escopo devem estar no pedido

`from: c5a61b04` · `by: ai`

**A ideia.** Quando você pede a um revisor (uma pessoa ou um agente) “o que estamos deixando de fora?” ou “onde está a maior alavanca?”, ele responde o que é mais fácil de ver ou criticar a partir do lugar em que está, e não o que você queria melhorar. Se o objetivo só existe na sua cabeça, o revisor não tem como saber que deixou isso de fora.

**Exemplo.** O dono de um assistente ao vivo para ligações de vendas queria melhorar o que o vendedor diz durante a ligação. Foram lançadas quatro revisões com a pergunta aberta “onde está a maior alavanca para vender mais?”. Três delas foram para o que acontece antes e depois da ligação (agendamento, acompanhamento, pagamentos): conselhos válidos, mas não o que se buscava. O dono disse isso: elas se concentraram em tudo, exceto no que ele queria melhorar. Uma segunda rodada, com o escopo escrito (“só o que dizer dentro da ligação; nada sobre o funil ou o acompanhamento”), trouxe exatamente o que faltava.

**Pergunta detectora.** Se este revisor me trouxer dez ótimas ideias sobre outra coisa, meu pedido teria evitado isso? Escrevi o que está fora do escopo?

**Sinal de alerta.** “Vou dar total liberdade para que eles vejam o que ainda não vimos.”

**O que fazer.** Escreva no pedido o objetivo de quem pediu o trabalho, nas palavras dessa pessoa, mais uma linha com o que está fora do escopo. Se você quiser liberdade para encontrar pontos cegos, conceda-a dentro desse escopo, e deixe uma única linha para o que for achado fora dele. Dizer ao pedido onde fica cada fato de negócio é a lição 6; um “encontre tudo” virado em “os N principais” é a lição 16.

### 76. Uma aprovação vale para a peça para a qual foi dada

`from: 66dc161d` · `by: ai`

**A ideia.** A aprovação de um dono vale para uma peça, com o trabalho dela e o público dela. Levar esse texto ou esse padrão para outra peça, com outro trabalho, não o torna aprovado: pergunte, ou decida de novo a partir das referências dessa outra peça.

**Exemplo.** Uma página de inscrição para uma aula gratuita (uma página de anúncio: uma única ação, sem menu, o especialista no topo) e o título de uma página de vendas foram aprovados. Ao montar a página inicial do site, os dois foram copiados “porque já estavam aprovados”. O dono recusou: a aprovação valia só para a página da aula. Uma página inicial precisa de navegação, da lista do que o site oferece e de uma entrada para quem já está matriculado.

**Pergunta detectora.** O que estou reutilizando: para qual peça isso foi aprovado, e esta peça tem o mesmo trabalho e o mesmo público?

**Sinal de alerta.** “Isto já foi aprovado.”

**O que fazer.** Antes de reutilizar um texto ou um padrão aprovado, diga para qual peça ele foi aprovado. Se a nova peça tem outro trabalho, trate o reaproveitamento como proposta: decida a partir das referências dessa peça e diga em uma linha o que reaproveita e por quê. Pergunte só o que pertence ao dono (dados, preços, promessas).

### 92. O que o dono aprova na conversa vira tarefa escrita no mesmo dia

`from: 2ed94491` · `by: ai`

**A ideia.** Quando o dono diz sim a algo para construir (uma demonstração, uma maquete, “sim, assim”, com que frequência cada peça deve aparecer), isso é um acordo, não uma ideia de passagem. Se ele não é anotado como tarefa, com o que prova que ficou pronto, o trabalho escorrega para o que foi escrito, e o acordo se perde sem que ninguém decida largá-lo. Um documento aprovado (um programa de curso, um plano, um padrão de produção) também é esse tipo de acordo, em qualquer dia em que tenha sido aprovado.

**Exemplo.** Numa rodada, o dono aprovou, por meio de demonstrações clicáveis, cinco redesenhos de tipos de exercício existentes em um curso (uma pergunta de múltipla escolha feita por um personagem que reage, uma previsão mostrada em cartões grandes com uma ficha, um exercício de ordenação como um baralho de cartas, um arrastar-para-caixas mais visual, e um “?” com um exemplo de como se joga cada jogo), e combinou que o exercício de previsão apareceria em só uma aula do curso a cada três. O briefing escrito cobria apenas encurtar as aulas do curso e os jogos novos. 140 aulas foram encurtadas e publicadas, e o dono encontrou os exercícios antigos em produção: nenhum dos cinco redesenhos foi feito, e o exercício de previsão estava em 81 lugares.

**Outro exemplo.** Perguntado sobre o que vinha depois num curso, a resposta saiu do registro de progresso: aprovar vídeos, tirar fotos, publicar. O programa aprovado onze dias antes terminava com um módulo de busca de emprego que nunca foi feito, e o padrão de produção exigia uma leitura guiada em cada aula, e só 2 de 88 aulas tinham. A pessoa dona precisou perguntar duas vezes para isso aparecer.

**Pergunta detectora.** O que o dono disse sim nesta conversa, e onde cada coisa está anotada como tarefa? Antes de fechar ou publicar: cada uma está feita, ou marcada como pendente? Perguntado sobre o que vem depois: contei o que existe em cada documento aprovado, ou li só o registro?

**Sinal de alerta.** Um briefing ou registro de progresso que não cita algo que o dono aprovou · um “pronto” conferido só contra o briefing escrito, e não contra a conversa. · Um “o que vem depois” que cita só os itens pendentes da pessoa dona.

**O que fazer.** No dia em que o dono aprova algo para construir, escreva isso no registro de progresso como tarefa, com a propriedade que prova que ficou pronto (“checkout: uma página, cartão salvo primeiro; pronto quando parecer com a maquete aprovada no endereço real”, ver a lição 86). Um briefing para quem constrói carrega cada uma dessas tarefas (ver a lição 70). Antes de publicar, percorra os acordos da conversa um a um, a partir da conversa e não da memória (ver a lição 8), e marque cada um como feito, pendente ou abandonado pelo dono. Um item escrito que ficou desatualizado é a lição 35; o que uma aprovação cobre é a lição 76. Perguntado sobre o que vem depois, liste as peças de cada documento aprovado e conte quantas existem hoje; o que faltar vai primeiro na resposta, com a data em que foi aprovado.

### 100. O deploy envia só o que a pasta de build tem: arquivos fora do git precisam de envio e verificação próprios

`from: 795610c8` · `by: ai`

**A ideia.** Um deploy empacota o que houver na pasta de onde roda. Arquivos mantidos fora do git (vídeos, áudios, imagens geradas, dados) ficam numa máquina e têm um caminho de envio próprio. Se ninguém os envia e confere no site no ar, o site vai sem eles, e ninguém percebe até que um usuário perceba.

**Exemplo.** Um curso foi publicado, e a pessoa dona confirmou “sim, estou vendo” abrindo as páginas. Os 64 vídeos existiam só na pasta de um branch: nunca foram enviados para o armazenamento de vídeo, e o deploy foi empacotado em outra pasta que não os tinha. Todo vídeo mostrava um aviso de “em breve”, e alguém de fora criticou o curso sem ter visto nenhum deles.

**Pergunta detectora.** O que o usuário vê que não está no git (vídeos, áudios, imagens geradas, dados)? A pasta que empacota o deploy tem cada um desses arquivos, e abri um de cada tipo no site no ar, ou só vi as páginas carregarem?

**Sinal de alerta.** “Está no ar” dito porque as rotas respondem 200, sem ter tocado um vídeo nem aberto um arquivo dos tipos que não estão no git.

**O que fazer.** Antes de publicar, liste o que não está no git, qual pasta o guarda e o comando que o envia, e confirme que a pasta que empacota tem esses arquivos (ver as lições 47 e 79). Depois de publicar, abra uma página de cada tipo novo no site no ar e confirme que o recurso carrega, e não o aviso (ver as lições 18 e 86). Se algo não foi enviado, diga isso na mesma mensagem que diz que está no ar. Um aviso na etapa de empacotamento que lista páginas publicadas cujo recurso está faltando pega isso antes de alguém ver.
