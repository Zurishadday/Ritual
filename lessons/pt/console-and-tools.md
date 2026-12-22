# Console e ferramentas

O que vale quando você roda comandos, servidores, testes ou capturas, e quando a ferramenta fica entre você e o sistema.

### 27. Desconfie do instrumento antes de desconfiar do sistema

`from: 2de081bf` · `by: ai`

**A ideia.** Se um número não mudou quando devia, ou mudou justo enquanto você olhava, desconfie nesta ordem: o cache, outro processo escrevendo na mesma tabela, a ferramenta pela qual você está olhando, e só no fim o próprio sistema.

**Exemplo.** Uma tabela “perdeu metade das colunas”. Alguns minutos depois estava completa: você a olhava enquanto outro processo a reconstruía.

**Outro exemplo.** Uma imagem nova “não carregava” na página. O arquivo estava bem: o servidor de teste não enxergava pastas criadas depois que ele tinha subido. Um servidor que estava sendo medido continuava respondendo com o código antigo: parar a tarefa dele tinha deixado o processo anterior vivo na mesma porta. E um `git log` entre duas versões de um plugin instalado falhou com “unknown revision”: a cópia local era rasa, com um único commit, e o histórico estava só no remoto.

**Mais um exemplo.** Um script “calculava errado um padrão de texto”. O script estava bem: o console pelo qual o código era passado transformava cada `\n` numa quebra de linha de verdade antes de o script lê-lo. E num notebook em que as células compartilham memória, um erro que deveria aparecer não apareceu: a variável ainda estava guardada de uma célula anterior.

**Um quarto exemplo.** Logo depois que uma página foi publicada num servidor de homologação (staging), uma verificação automática relatou 528 px de estouro horizontal e avisos de acessibilidade; segundos depois, tudo passou. O site ainda servia a folha de estilo anterior. Isso aconteceu duas vezes, até a verificação passar a esperar pelo arquivo novo.

**Um quinto exemplo.** Na manhã seguinte a uma cadeia de build interrompida no meio, todo build falhava com “module not found” sobre fontes baixadas, o que parecia problema de rede. 3 execuções foram perdidas até que a pasta de cache do build fosse renomeada e tudo compilasse de novo: a interrupção a tinha deixado pela metade.

**Um sexto exemplo.** Uma pessoa enviou uma captura de tela com “Passo 3 de 7” e o botão Próximo desabilitado. No servidor local, essa lição tinha 8 passos e o Próximo estava habilitado, e a resposta foi “recarregue, sua aba está desatualizada”. A pessoa acabara de abrir a página. A captura não tinha o banner de “modo de revisão” que o servidor local sempre mostra: era o site publicado, dois dias atrasado. O instrumento com defeito era a cópia contra a qual o resultado foi conferido.

**Pergunta detectora.** Estou olhando o sistema, ou um cache, uma cópia, ou uma ferramenta que guardou um retrato antigo dele ou o alterou pelo caminho? O que eu interrompi no meio, logo antes de isso começar a falhar? A captura de alguém: qual marca nela indica de qual cópia ela é, e a minha é essa mesma cópia?

**Sinal de alerta.** “Já corrigi e continua igual” · “desta vez eu digitei certo, de verdade.” · “Acabei de publicar, posso verificar agora.” · “Sua aba está desatualizada” ou “na minha máquina funciona”, ditos sem comparar uma marca da captura com a minha cópia.

**O que fazer.** Tire uma segunda foto alguns minutos depois, antes de declarar um desastre. Se um instrumento já te enganou do mesmo jeito, troque-o em vez de continuar olhando por ele: um erro repetido não é azar, é a ferramenta errada. Um console que transforma `\n` ou `\\` pelo caminho não serve para passar código a ele: o código vai num arquivo, escrito com uma ferramenta que não o toca, e roda a partir dali. E qualquer coisa mecânica (um comando que já falhou três vezes) é bloqueada por uma proteção, e não lembrada. Antes de medir um servidor, confira qual processo ocupa a porta dele. Antes de ler o histórico de uma cópia, confira se ela é rasa (`git rev-parse --is-shallow-repository`), e se for, pergunte ao remoto. Depois de um deploy, espere até o site servir uma marca que só esta versão tem (uma classe, um texto, um parâmetro `?v=`), em um laço com limite de tentativas, antes de medir. Depois de interromper um build, afaste o cache dele para o lado antes da próxima execução (ele pode ser refeito); diante de um erro estranho de build, compare a hora do cache com a última vez em que algo foi interrompido. Quando alguém manda a captura de uma falha, procure nela o que distingue as cópias (o endereço, um aviso de ambiente, a versão, uma contagem que mudou recentemente); se nada distinguir, peça o endereço antes de diagnosticar, e diga qual cópia a pessoa vê e o que cada cópia tem (ver as lições 8 e 86). O relato de uma ferramenta de que uma ação deu certo é a lição 97.

### 29. Confira o comando antes de entregá-lo a alguém

`from: c5211260` · `by: ai`

**A ideia.** Quem roda um comando de outra pessoa o faz às cegas. Cada comando quebrado gasta a confiança que a pessoa daria ao próximo.

**Exemplo.** Um comando de deploy tinha um nome de branch digitado de memória. A branch tinha outro nome, e quem rodou perdeu meia hora antes de perguntar.

**Outro exemplo.** Para ver uma mudança, uma pessoa recebeu `cd folder && npx next dev -p 3001`. O terminal dela era o Windows PowerShell 5.1, que rejeita `&&`. Corrigido e iniciado no próprio terminal dela, o servidor respondeu “not found”: as páginas em revisão só aparecem com uma variável de ambiente que o comando não definia.

**Mais um exemplo.** Para publicar em produção, uma pessoa recebeu dois comandos que tinham funcionado na sessão do assistente. Na janela dela, os dois falharam: um certificado exigido pelo antivírus da máquina estava definido, por duas variáveis de ambiente, só na sessão do assistente.

**Pergunta detectora.** Para cada nome neste comando, eu li do sistema hoje, ou digitei de memória? Em qual shell e em qual pasta a pessoa vai rodá-lo, e eu rodei assim? Depende de algo que só a minha sessão definiu (uma variável, um certificado, uma flag)?

**Sinal de alerta.** “É o mesmo comando de sempre.” · `&&`, `export` ou `$VAR` num comando para o Windows PowerShell. · “Rodou aqui para mim.”

**O que fazer.** Rode você mesmo antes de passar adiante, e copie cada nome (script, caminho, branch) do sistema, não da memória. Escreva no shell dela (no PowerShell 5.1: `;` e `$env:NAME = 'value'`), e antes de passar um link, peça exatamente esse endereço e veja a resposta que você espera. Se você o iniciar para ela, inicie-o no próprio terminal dela, e não como filho da chamada da sua ferramenta (lição 69). Escreva no mesmo bloco tudo o que a sua sessão tinha definido para ele, e rode uma vez numa janela nova, que não tenha nenhuma das suas variáveis.

### 44. O que você corta da saída pode ser o veredito

`from: c24ec5bb` · `by: ai`

**A ideia.** Olhar só as últimas linhas de um resultado, ou passá-lo por outro comando, pode jogar fora justamente a parte que dizia “falhou”. Uma saída cortada de um teste que falhou parece igual à de um teste que passou.

**Exemplo.** Uma página foi marcada como revisada porque o teste dela “terminou sem erros”. O resultado passou por um comando que mostrava só o fim, e o aviso de que o teste tinha falhado se perdeu no caminho.

**Outro exemplo.** Uma suíte de testes repetia automaticamente cada teste que falhava. Os testes que passavam na segunda tentativa não contavam como falhas, só como “instáveis”, e a causa ficava escondida: cada mudança de etapa pedia ao servidor a página de novo. Sem as novas tentativas, a falha aparecia e podia ser medida. Em outra suíte, uma verificação falhou uma vez e passou quando repetida: a repetição sobrescreveu o rastro da primeira falha, e a causa se perdeu. E uma suíte terminou com código de saída 0 e sem contagem de testes aprovados ou reprovados: a saída completa tinha sido salva dentro da pasta que o executor de testes esvazia ao começar, então a ferramenta que grava o veredito a tinha apagado.

**Mais um exemplo.** `npm test 2>&1 | tail -4 && git commit …`: um script falhou ao carregar, o teste terminou com erro, e mesmo assim o commit foi feito, porque o `&&` viu o código de saída do `tail`, que é sempre zero. Em outro caso, `Select-Object -First 1` cortou um script assim que ele tinha a primeira linha, então ele nunca chegou à própria limpeza, e uma cópia modificada de um arquivo ficou para trás.

**Pergunta detectora.** Estou lendo o veredito (quantos passaram, quantos falharam, como terminou), ou só um pedaço da saída? E o que decide o próximo passo: o código de saída do teste, ou o do comando que corta a saída?

**Sinal de alerta.** “Não apareceu erro na tela” · “as últimas linhas bastam” · “eu encadeio tudo para ser um único comando”.

**O que fazer.** Encontre a linha do veredito antes de mudar um status. Se você encadeia comandos, garanta que a falha do primeiro chegue até o fim. Se a saída não tem veredito, isso significa “não sei”, e não “passou” (ver a lição 1). E salve a saída completa num arquivo e procure o veredito ali: assim você não precisa decidir de antemão quanto ler. Em um shell, `set -o pipefail` faz o pipe falhar quando o teste falha; nunca corte antes do fim um script que faz a própria limpeza. Guarde o arquivo com a saída completa fora de qualquer pasta que a ferramenta esvazia ao começar. Antes de rodar de novo um teste que falhou, copie o rastro e a captura de tela da primeira falha para um lugar que a próxima execução não toca.

### 53. O código passa pelo editor, não pelo tratamento de texto do shell

`from: 34503dce` · `by: ai`

**A ideia.** Reescrever um arquivo de código com as ferramentas de texto do shell (ler, substituir, gravar de volta) faz o código passar por regras feitas para outra coisa: uma codificação padrão, precedência de operadores, aspas e escapes. A mudança parece certa no comando, e o arquivo sai diferente do que o comando parece dizer.

**Exemplo.** Duas edições numa mesma sessão, ambas no Windows PowerShell 5.1. Um ler-substituir-gravar de um script (`Get-Content`, `-replace`, `Set-Content -Encoding utf8`) leu o arquivo na página de código ANSI do sistema e o gravou de volta em UTF-8: cada ✓ e · nele virou `âœ“` e `Â·`, e a autoverificação do script imprimiu a marca estragada. Depois, uma lista de substituições escrita como ``@('old', 'new' + "`n" + 'more')`` perdeu linhas: no PowerShell a vírgula tem precedência maior que `+`, então cada par virou quatro itens e só o primeiro pedaço do texto novo foi gravado.

**Pergunta detectora.** Esta mudança no código está passando pelo editor, ou pelo ler, substituir e gravar do shell, com as regras de codificação, precedência e aspas dele?

**Sinal de alerta.** “É só um replace rápido, faço num comando só” · “trocar vários de uma vez é mais rápido”.

**O que fazer.** Mude o código com as ferramentas de editar e gravar do próprio editor. Quando a mudança precisar ser feita por script, escreva o script num arquivo e rode-o com um interpretador que lê e grava UTF-8 e tem literais de string simples (`node fix.mjs`, `python -I fix.py`). Depois, olhe o diff: uma mudança que tocou mais linhas do que você queria, ou caracteres que você não tocou, é culpa do shell.

### 60. O que viaja como argumento de processo tem um limite que você só vê quando o conteúdo cresce

`from: c0be3e59` · `by: ai`

**A ideia.** Uma biblioteca que inicia outro programa pode passar o seu texto a ele como argumentos de linha de comando. O sistema operacional limita essa linha (no Windows, cerca de 32 mil caracteres), e o erro que aparece ao ultrapassá-la quase nunca diz isso.

**Exemplo.** Um servidor chamava um modelo de linguagem por meio de uma biblioteca que inicia uma ferramenta de linha de comando e lhe entrega um texto de configuração longo como uma flag. Com textos curtos funcionava. O texto de configuração de um dos papéis incluía um arquivo de regras com várias páginas: no Windows falhou com “o nome do arquivo ou a extensão é muito longo”, e a biblioteca relatou isso como “ferramenta não encontrada”. Foi corrigido passando esse texto num arquivo temporário.

**Pergunta detectora.** Este texto que cresce com o conteúdo (um texto de configuração, uma lista, uma consulta): como ele chega ao outro processo — linha de comando, variável de ambiente, URL? O que acontece quando ele fica dez vezes mais longo?

**Sinal de alerta.** “Já funcionava com o exemplo curto”.

**O que fazer.** Tudo o que pode crescer viaja num arquivo, pela entrada padrão ou no corpo de uma requisição, nunca como argumentos, variáveis de ambiente ou na URL. Teste uma vez com o texto mais longo que você espera, no sistema mais restritivo em que ele vai rodar.

### 62. Parar trabalho em segundo plano é parar quem o lança, e depois provar que nada sobrou

`from: 6ce10c02` · `by: ai`

**A ideia.** Trabalho longo em segundo plano geralmente tem um lançador (um script que roda as etapas uma após a outra) e processos filhos (cada etapa). Se você mata só o filho, o lançador inicia a etapa seguinte; a GPU, o disco ou a rede continuam ocupados enquanto você diz que está “parado”.

**Exemplo.** Um usuário pediu para parar um treinamento de modelo que rodava durante a noite. O agente que o tinha lançado foi parado, depois o processo Python que treinava. Uma verificação encontrou outro processo Python treinando com um PID novo: o script lançador tinha passado para a etapa seguinte. Foi preciso encontrar a árvore inteira de processos, fechar o lançador e um `tail -f` que ainda seguia o log, e confirmar com `nvidia-smi` o que ainda usava a GPU.

**Outro exemplo.** Uma cadeia em segundo plano de “build, rodar as verificações, tirar capturas de tela” para várias seções foi parada para não rodar sobre arquivos que estavam sendo editados. A porta foi conferida e o servidor, morto. Mesmo assim, os processos de captura continuaram e terminaram mais 2 seções.

**Pergunta detectora.** Quem lançou este processo, e ele vai lançá-lo de novo se eu o fechar? Depois de pará-lo, qual comando prova que nada meu continua rodando?

**Sinal de alerta.** “Matei o processo, ele está parado.” · “Conferi a porta.” · Arquivos gravados depois da parada.

**O que fazer.** Feche a árvore inteira a partir do lançador (`taskkill /t /f` no Windows, matar o grupo de processos no Unix). Depois, procure entre os processos em execução, pela linha de comando, qualquer coisa que tenha sobrado daquele trabalho, e confira o recurso (GPU, porta, trava de arquivo) até que esteja livre; diga “parado” só depois dessa verificação (ver a lição 38). Na concepção, dê ao trabalho uma parada limpa (um arquivo `STOP` que ele verifica antes de cada etapa), e faça o lançador parar quando uma etapa for morta, em vez de passar para a seguinte.

### 69. Um processo iniciado por uma ferramenta de vida curta morre quando a ferramenta termina

`from: 7870a42f` · `by: ai`

**A ideia.** Um servidor ou um programa de longa duração iniciado a partir de um comando que termina (uma chamada de ferramenta de um assistente, uma etapa de CI, uma sessão remota) costuma virar filho desse comando. Quando o comando termina, a ferramenta ou o executor normalmente fecha tudo o que ele abriu (o grupo de processos, o job, a sessão). Você viu o processo iniciar e responder; um minuto depois ele já não está lá, e nada avisa.

**Exemplo.** O aplicativo local de uma pessoa ainda rodava uma versão antiga. Para entregar a nova, o script de início do aplicativo foi relançado a partir da ferramenta de comando do assistente; viu-se o servidor respondendo na sua porta, e a pessoa foi informada de que “agora está na versão nova”. A chamada da ferramenta terminou, o sistema fechou os processos que ela tinha aberto, e a pessoa ficou sem aplicativo nenhum. O problema apareceu meia hora depois, quando um agente não encontrou nada escutando nas portas.

**Pergunta detectora.** De quem é filho o que acabei de iniciar, e ele continua vivo quando esse pai termina? Eu conferi depois que a ferramenta terminou, ou só enquanto ela rodava?

**Sinal de alerta.** “Reiniciei, ele responde na porta.”

**O que fazer.** O que uma pessoa usa todo dia, ela mesma inicia, com o próprio atalho ou serviço. Se for preciso iniciá-lo, desprenda-o do processo pai (um modo em segundo plano que sobrevive ao comando, um serviço do sistema) e confira, numa chamada separada, depois, que ele continua vivo. Se não puder garantir isso, não diga que está pronto: peça à pessoa que o abra. Parar esse tipo de trabalho é a lição 62; iniciá-lo duas vezes, a lição 22.

### 78. O que o shell encontra, um programa pode não encontrar

`from: 8b07c6d7` · `by: ai`

**A ideia.** Um nome de comando que funciona no shell pode falhar quando um programa o executa: o shell resolve atalhos (arquivos batch, aliases, funções) que uma chamada direta ao sistema não conhece, e então roda outro programa com o mesmo nome, ou nenhum.

**Exemplo.** Um script Node chamava `python` para gerar áudio. No shell, `python` era um shim de um gerenciador de versões (um arquivo `.bat`); a partir do Node, sem shell, o sistema operacional abria um alias da loja de aplicativos que só imprime "Python was not found".

**Pergunta detectora.** O programa que eu inicio pelo código: é resolvido pelo shell (um shim, um arquivo batch, um alias) ou é um executável de verdade? Eu testei iniciado pelo código, e não pelo shell?

**Sinal de alerta.** “Mas roda no terminal.”

**O que fazer.** Rode o passo uma vez pelo mesmo programa que vai iniciá-lo. Se o comando for um shim, inicie-o pelo shell (no Node, `shell: true` no Windows, com argumentos que não tenham espaços nem aspas) ou pelo caminho completo, e faça o erro dizer qual comando não foi encontrado. Outra máquina é a lição 55; a configuração de outro script, a lição 66.

### 79. Um gerador que não encontra o que já fez refaz tudo

`from: ae59e617` · `by: ai`

**A ideia.** Um processo que pula trabalho já feito (por uma impressão digital de cada parte, um cache, uma pasta de trabalho) só é barato na máquina ou no checkout onde esse estado existe. Iniciado em outro lugar, ele não vê nada feito e recomeça: trabalho caro, de novo, que ninguém pediu.

**Exemplo.** A narração de uma lição era gravada passo a passo com um modelo de voz lento (sem cronometragem), e o gerador pulava os passos não alterados graças à pasta de trabalho, que não está no git. Um agente, para regenerar um passo, o iniciou em outro checkout do repositório que não tinha essa pasta: ele começou a gravar a lição inteira na GPU compartilhada. Foi interrompido à mão.

**Pergunta detectora.** Onde está o estado que permite pular trabalho já feito? Ele existe na pasta e na máquina onde vou rodar? Se não existe, o processo para, ou refaz tudo em silêncio?

**Sinal de alerta.** “Só um passo mudou” num checkout novo · uma pasta de trabalho no .gitignore · um agente instruído a “rodar o gerador” sem saber onde fica o cache dele.

**O que fazer.** Faça o gerador recusar começar do zero quando um resultado já existe e o estado dele está faltando, e diga onde rodá-lo (com uma opção explícita, como `--all`, para quem realmente quer refazer tudo). Nas instruções para agentes, nomeie a pasta onde o processo roda. Estado ausente lido como “nada feito” é o “não consegui ler” da lição 1, em outra forma.

### 82. Uma ferramenta que esvazia a pasta ao iniciar leva o que outros salvaram ali

`from: b6b0c760` · `by: ai`

**A ideia.** Muitas ferramentas apagam a pasta de saída a cada início, para que as execuções não se misturem. Se outros processos salvam os próprios arquivos ali porque “é a pasta de resultados”, a próxima execução os apaga sem aviso, e ninguém percebe até alguém procurar o arquivo.

**Exemplo.** Um executor de testes de navegador esvaziava a pasta de resultados a cada início. Agentes revisores salvavam ali os seus relatórios, e um script salvava arquivos de passos por lição. Em um dia, dois relatórios longos se perderam, um deles pedido pelo dono do projeto, e um revisor informou que um desses arquivos de passos não existia, porque uma execução de testes o tinha apagado minutos antes. Eles foram recuperados a partir das transcrições dos agentes.

**Pergunta detectora.** Qual ferramenta escreve nesta pasta, e alguma delas a esvazia ao iniciar ou ao terminar? O que eu salvo aqui sobrevive à próxima execução dessa ferramenta? Eu conferi isso com um arquivo de teste?

**Sinal de alerta.** “Deixo na pasta de resultados.” · “o arquivo não existe” para algo escrito minutos antes · uma pasta ignorada que guarda, ao mesmo tempo, artefatos descartáveis e entregas.

**O que fazer.** Dê a cada ferramenta que apaga uma subpasta própria (no Playwright, `outputDir`) e mantenha as entregas fora dela, ou em algum lugar versionado. Confira: deixe um arquivo de teste, rode a ferramenta e veja se ele continua ali. O teste completo de saída guardado nessa pasta é o caso da lição 44; editar um arquivo que um gerador escreve, a lição 48.

### 83. Um programa iniciado pelo código com a entrada aberta pode ficar esperando uma entrada que nunca chega

`from: 5616491e` · `by: ai`

**A ideia.** Quando o código inicia outro programa e deixa a entrada padrão (standard input) como um pipe aberto no qual nunca escreve nem fecha, o programa pode ficar esperando essa entrada antes de fazer o trabalho: alguns segundos, ou para sempre. Nada falha; cada chamada só fica mais lenta, e o tempo parece ser a inicialização do próprio programa.

**Exemplo.** Um auxiliar em segundo plano iniciava um assistente de linha de comando a cada pedido, com a entrada padrão deixada aberta. Cada chamada levava de 9 a 22 segundos, e o atraso era atribuído à inicialização do assistente. A saída de erro dele dizia que tinha esperado 3 s por uma entrada que nunca chegou; com a entrada ignorada, a mediana de quatro chamadas caiu de 22.1 s para 12.3 s, alternando os dois modos.

**Pergunta detectora.** Quando meu código inicia um programa, o que a entrada padrão dele recebe: um pipe aberto no qual eu nunca escrevo, meu terminal ou nada? Eu li o que o programa imprime na saída de erro ao iniciar?

**Sinal de alerta.** “É só a inicialização” · os mesmos segundos perdidos em cada chamada.

**O que fazer.** Dê ao processo filho a entrada de que ele precisa e feche-a, ou ignore-a (`stdio: ["ignore", "pipe", "pipe"]` no Node, `stdin=subprocess.DEVNULL` no Python, `< /dev/null` em um shell). Leia a saída de erro dele uma vez antes de medir a velocidade. Fixe as opções de inicialização em um teste, para que uma mudança futura não abra a entrada de novo. Um comando que funciona no shell e falha no código é a lição 78.

### 88. No Windows e no macOS, “AR.txt” e “ar.txt” são o mesmo arquivo

`from: 3ceae570` · `by: ai`

**A ideia.** Os discos do Windows, e os do macOS por padrão, ignoram a diferença entre maiúsculas e minúsculas nos nomes dos arquivos. 2 nomes que diferem só nisso apontam para o mesmo arquivo: apagar um apaga o outro, e gravar um sobrescreve o outro.

**Exemplo.** Um comando salvou 2 URLs em `AR.txt` e `PE.txt`, e no fim apagou alguns arquivos temporários antigos chamados `ar.txt` e `pe.txt`. Quando as URLs foram lidas em seguida, os arquivos tinham sumido: o apagamento os tinha levado. Foi preciso gerá-los de novo.

**Pergunta detectora.** Este comando usa dois nomes que diferem só em maiúsculas e minúsculas? No disco onde ele roda, eles são o mesmo arquivo?

**Sinal de alerta.** Um arquivo que você “acabou de criar” some depois de um `rm` ou `mv` com um nome parecido.

**O que fazer.** Use nomes que diferem por mais que maiúsculas e minúsculas, ou imprima a saída direto em vez de salvá-la. Se um arquivo sumiu depois de um apagamento, verifique primeiro se o nome dele diferia só em maiúsculas e minúsculas. Uma diferença entre máquinas, maiúsculas incluídas, é a lição 55; duas coisas sob um mesmo nome, o erro inverso, é a lição 2.

### 96. Uma execução que passa do turno precisa de máquina acordada e de um sinal de que avança

`from: 1b96031b` · `by: ai`

**A ideia.** Uma tarefa que passa do turno (uma hora de testes, uma renderização, um download grande) depende de a máquina continuar acordada e de o processo que a lançou continuar vivo. Se a máquina suspende, a tarefa não falha nem avisa: simplesmente fica parada, e a notificação de “terminou” nunca chega. Ficar esperando ser avisado não é acompanhar.

**Exemplo.** Uma suíte de testes de navegador, com duração de uma hora, foi iniciada em segundo plano num notebook à noite, sem nada que mantivesse a máquina acordada. Na manhã seguinte, o arquivo de saída ainda tinha a hora de início, 18 horas antes, e nada tinha sido escrito desde então; ninguém percebeu até a pessoa perguntar “já terminou?”. Não se verificou se o notebook dormiu ou se a execução morreu junto com o processo pai (lição 69): de qualquer jeito, nada mostrava que ela estava avançando.

**Pergunta detectora.** Esta execução vai passar do meu turno? O que a mantém acordada enquanto isso, e como vou vê-la avançando (um arquivo crescendo, uma hora de modificação), em vez de esperar ser avisado?

**Sinal de alerta.** “Ainda está rodando” sem ter olhado quando foi a última escrita · uma tarefa de uma hora sem notícia no dia seguinte.

**O que fazer.** Antes de iniciá-la, peça para a máquina ficar acordada (a opção de manter ativo do host, ou a configuração do sistema operacional). Se a execução só escreve o resultado no fim, faça-a deixar também um sinal de progresso. Antes de dizer que ainda está rodando, confira a hora da última escrita e se o processo está vivo (ver as lições 38 e 62); uma notificação que deveria disparar sozinha é a lição 25.

### 97. O “clicado” de uma ferramenta não é o estado da página: leia a escolha de volta antes do passo que não se desfaz

`from: 1e2408ac` · `by: ai`

**A ideia.** Quando a automação escolhe uma opção num menu, o clique pode não ser aplicado (o menu fechou, o elemento mudou) enquanto a ferramenta ainda informa sucesso. Se o passo seguinte é difícil de desfazer, leia na página o que de fato está selecionado antes de dar esse passo.

**Exemplo.** Ao criar um repositório de testes, a automação escolheu “Privado” no menu de visibilidade, e a ferramenta informou o clique como feito; a página ainda dizia “Público”. Foi percebido só porque uma captura de tela foi conferida antes de apertar o botão de criar; mais um clique e o repositório ficaria público.

**Pergunta detectora.** Antes deste clique que cria, publica, apaga ou envia algo, eu li na própria página (e não no relatório do clique) que a opção que escolhi é a que está selecionada agora?

**Sinal de alerta.** “Clicou no elemento” tomado como prova de que a opção mudou · escolher e confirmar no mesmo lote de ações.

**O que fazer.** Separe a escolha da confirmação: escolha, leia de volta o valor selecionado na página (texto ou captura de tela), e só então confirme. Se não mudou, abra o menu de novo e escolha outra vez. Fora do navegador vale o mesmo: uma API que responde 200 a uma configuração pode tê-la ignorado, então leia a configuração de volta antes do passo que depende dela. Pedir a aprovação da pessoa antes de um passo difícil de desfazer é a lição 30; desconfiar da ferramenta pela qual você olha é a lição 27.
