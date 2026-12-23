# Escrita e documentação

O que vale quando você escreve para outras pessoas: documentação, manuais, textos de tela, conteúdo, prompts.

### 11. Remover um gráfico não remove a afirmação que ele fazia

`from: cafdc80a` · `by: ai`

**A ideia.** Se você tirou algo porque os dados não eram confiáveis, a mesma afirmação provavelmente ainda está em outros textos, escrita com outras palavras.

**Exemplo.** Um gráfico não confiável foi retirado, mas um cartão de “principais conclusões” e um plano de ação ainda recomendavam o que o gráfico dizia.

**Outro exemplo.** Um plano de capítulos foi renumerado do 7 para o 15. Duas listas em outro documento ainda apontavam para “7.4” e “7.7” do plano antigo, que agora eram outros temas. Quando você substitui um plano, os números antigos também são afirmações.

**Mais um exemplo.** Um projeto mantinha a sua própria lista de lições, e uma biblioteca tinha incorporado essas lições à sua própria lista. As duas numeravam igual até 44 e diferente a partir de 45. As instruções do projeto e os agentes revisores dele continuavam citando “46”, que na biblioteca é outra lição. Isso só apareceu quando o dono pediu uma segunda revisão.

**Um quarto exemplo.** Enquanto uma história era planejada com uma pessoa, ela mudou uma premissa central do mundo da história. Na mesma resposta, foi recomendada uma opção de enredo redigida sob a premissa antiga, que contradizia a nova; a pessoa teve de apontar isso.

**Um quinto exemplo.** Um curso passou de um tocador web passo a passo, com áudio, para um jogo sem áudio e sem passos numerados. Dicas e retornos foram copiados como estavam: 73 delas diziam “ouça de novo” ou “confira o calendário no passo 5”. Nenhum teste percebeu por 4 módulos; um revisor percebeu, e então um teste que procurava essas palavras em todos os textos do jogo encontrou todas. Em outro projeto, um curso novo reaproveitou 10 de 12 módulos de um existente, e 4 lições reaproveitadas diziam “como você viu no módulo 4” ou “módulo 6”, que não tinham vindo junto.

**Pergunta detectora.** Quais outros textos dizem a mesma coisa que acabei de remover? Quando duas numerações coexistem, cada citação diz qual lista usa? Quando uma premissa muda, quais opções redigidas com base na antiga ainda estou recomendando? O que a mudança deixou para trás que textos antigos ainda citam?

**Sinal de alerta.** “Eu já tirei o gráfico.” · “Os números são os mesmos.” · “Aquela opção já estava bem pensada, só estou adaptando.” · “Eu copio como está, já foi revisado.”

**O que fazer.** Busque por assunto, não por identificador. Ecos não têm nome de variável. Quando duas numerações coexistem, cite com um prefixo que nomeie a lista (“v2 #46”, “biblioteca #46”), e busque toda citação da faixa alterada em todos os arquivos, e não só no que você renumerou (ver a lição 8). Quando a base de uma proposta muda, escreva a nova premissa em uma linha e, abaixo dela, cada peça construída sobre a antiga com “encaixa” ou “não encaixa”; recomende só as que encaixam, e refaça as demais a partir da nova premissa. Quando um conteúdo passa para outro meio ou para um todo novo, liste o que o antigo tinha e o novo não tem (áudio, passos numerados, botões, os módulos deixados de fora), transforme essa lista numa busca em todos os textos, e rode-a no que já foi passado (ver a lição 76). Quem cita depois uma decisão de um texto que a mudança deixou passar é a lição 42.

### 37. Documente o que existe, não o que você gostaria que existisse

`from: 928f7db8` · `by: ai`

**A ideia.** Uma revisão de documentação melhora o documento; ela não redesenha o sistema. Se o sistema tem um limite, o documento o declara. Não o esconde nem promete corrigi-lo.

**Exemplo.** Um manual dizia que os dados sincronizavam sozinhos. O sistema só sincronizava quando o app era aberto. A revisão “corrigiu” o manual para prometer que logo seria automático, em vez de declarar o limite como ele era.

**Pergunta detectora.** O que estou prestes a escrever descreve como funciona hoje ou como deveria funcionar?

**Sinal de alerta.** “Deveria funcionar assim” · “eles vão consertar isso”.

**O que fazer.** Separe os achados sobre o documento (“está mal escrito”) dos achados sobre o sistema (“funciona diferente do ideal”). O segundo tipo é declarado como limitação.

### 38. O que você não sabe fica marcado, não inventado

`from: 30af6d48` · `by: ai`

**A ideia.** Um documento oficial afirma tudo com a mesma autoridade. Um detalhe inventado, como um responsável, um prazo ou um tempo de resposta, parece igual a um real.

**Exemplo.** Um procedimento tinha um tempo de resposta de 24 horas que ninguém tinha combinado. Foi escrito porque soava razoável, e depois de publicado virou um compromisso.

**Outro exemplo.** Uma mensagem de commit explicava por que duas revisões não tinham executado nada: o revisor tinha digitado certos comandos. Ninguém tinha visto esses comandos; o registro só dizia “denied”. A mensagem já era pública, e o commit seguinte precisou corrigi-la.

**Mais um exemplo.** Alguém perguntou sobre uma ferramenta por um nome que não lhe era familiar. Esse nome foi confundido com outro, bem conhecido e parecido, que foi pesquisado e explicado longamente. A pessoa queria dizer um produto novo com aquele nome exato; pesquisá-lo como estava escrito teria achado de imediato.

**Variante.** O detalhe pode ser o estado atual de uma ferramenta, ou o que aconteceu antes. Em dois dias, duas afirmações sobre ferramentas vieram de memória e estavam erradas: que um comando de atualização reconstruía um índice inteiro (ele lê só o que mudou), e que as atualizações automáticas de um plugin estavam “provavelmente” desligadas (o próprio comando `doctor` do plugin dizia que estavam ligadas). Uma olhada em cada ferramenta teria respondido. E quando as regras de um projeto foram passadas para um formato novo, vários de seus exemplos foram refeitos de memória e não batiam com o que tinha acontecido; um deles contava um erro que nunca ocorreu. Foram corrigidos abrindo o registro antigo.

**Um quarto exemplo.** Uma página do curso dizia “Começa: segunda, dia 14”, o dia em que a primeira semana é liberada, enquanto as aulas são na quarta e no sábado. O dono perguntou por que dizia segunda, dia 14, se a data tinha mudado. Todos os registros diziam dia 14, com as primeiras aulas na quarta, dia 16, e no sábado, dia 19, como estava decidido. Mesmo assim, o agente ofereceu “a data mudou” como causa e depois uma “segunda, dia 21” inventada como opção, que o dono escolheu, e o calendário de produção foi movido uma semana. O dono: “combinamos o dia 16; por que você mudou?”. Foi revertido.

**Pergunta detectora.** Eu conheço este detalhe, ou estou assumindo porque soa razoável? Uma causa, um nome, um número, o que uma ferramenta faz, como ela está configurada: eu vi, ou é o meu melhor palpite? De qual registro copiei este exemplo? Uma opção que eu ofereço: de qual registro vem o seu valor?

**Sinal de alerta.** “Certamente é assim.” · “Deve ser por isso.” · “Devem querer dizer…” · “Foi mais ou menos assim que aconteceu.” · Uma opção com uma data ou um número que não li em lugar nenhum.

**O que fazer.** Marque o que falta de forma visível, como “Pendente” em vermelho, e pergunte a quem sabe. Redação neutra é melhor que redação falsa. Numa mensagem de commit, uma causa que ninguém viu numa saída é escrita como palpite (“provavelmente”). Um nome que você não reconhece é pesquisado exatamente como foi escrito; se nada aparecer, pergunte qual deles a pessoa quis dizer. Antes de dizer o que uma ferramenta faz ou como ela está configurada, rode a verificação mais barata (o `doctor` dela, o `--help`, a configuração, uma busca) e diga o que ela mostrou, ou marque a afirmação como não verificada (ver a lição 29 e a lição 52). O “correto” de um revisor também é palpite, a menos que ele tenha olhado (ver a lição 28). Um exemplo do que aconteceu é copiado do seu registro (o log, o commit), nunca refeito de memória. Antes de mudar um valor sobre o qual alguém pergunta (“por que eu vejo X?”), leia o registro dele e repita para a pessoa (“gravado: primeira aula quarta, dia 16”); se bater com a última decisão dela, o que confunde é a forma como está mostrado (ver a lição 2). Não ofereça nenhuma opção cujo valor não venha de nenhum registro: peça o novo valor com as palavras da pessoa e liste o que se move junto antes de aplicar (ver a lição 8).

**Não confundir com.** A marca serve para quem decide, não para o leitor final. Um “aguardando confirmação” dentro de um texto publicado é mais um dado que não deveria estar lá. Se o documento sair antes de ser confirmado, use uma redação neutra que não afirme o que falta, e deixe o item pendente no relatório ou no registro do projeto.

### 39. Versione à vista de todos

`from: 778c3988` · `by: ai`

**A ideia.** Toda mudança traz um novo número de versão na capa e uma linha no histórico, com a data, o que mudou e quem mudou. Quando duas cópias circulam ao mesmo tempo, a versão é a única coisa que diz qual é a boa.

**Exemplo.** Duas cópias de um manual circulavam por e-mail. A antiga dizia que a ferramenta “abre com um duplo clique”, o que já não era verdade, e ninguém conseguia saber qual das duas era a boa.

**Pergunta detectora.** Se alguém tem a cópia da semana passada, como vai saber que ela já não é a boa?

**Sinal de alerta.** “É uma mudança pequena, não precisa de versão.”

**O que fazer.** Atualize o número da versão e escreva a linha do histórico na mesma mudança que altera o documento.

### 42. Trabalhe na versão atual

`from: 87c21750` · `by: ai`

**A ideia.** Uma revisão feita sobre uma cópia antiga traz de volta erros que já tinham sido corrigidos. O mesmo vale para uma decisão: um texto que ainda afirma a anterior também é uma cópia antiga, e quem o cita afirma algo falso com total confiança.

**Exemplo.** Uma reorganização do manual foi feita sobre uma versão de semanas antes. Ela voltou a dizer que a ferramenta “abre com um duplo clique”, o que já não era verdade.

**Outro exemplo.** Ao explicar por que faltavam vídeos no site no ar, o agente disse “eles vão para o provedor de streaming, na fase 2”, lendo as instruções do projeto e um comentário de componente. O plano técnico dizia, havia semanas, “armazenamento de objetos, não o provedor de streaming”, e o script de upload já existia. A explicação estava errada e atrasou a correção.

**Pergunta detectora.** A versão que estou editando é a mais recente ou a que eu tinha aberto? Uma decisão que eu cito: o texto que li é a declaração mais recente dela, e o sistema bate com ela?

**Sinal de alerta.** “Estou com a versão aberta desde ontem.” · Uma decisão citada a partir de um arquivo, sem data.

**O que fazer.** Pegue a estrutura que a revisão propõe e despeje nela o conteúdo mais recente, e não o contrário. Antes de citar uma decisão, busque todo texto que a afirma (documentação, instruções, comentários de código), veja qual deles o sistema segue (um script que existe, a configuração em execução), cite esse com a data, e corrija o texto desatualizado na hora ou anote-o para quem cuida dele (ver as lições 9 e 11).

### 43. Releia do início ao fim depois de muitas correções

`from: b956a885` · `by: ai`

**A ideia.** Depois de várias rodadas de correções pontuais, um documento pode se contradizer. Cada correção era verdadeira na sua seção, mas ninguém releu as outras.

**Exemplo.** Uma seção dizia que nada era salvo sem conexão. O FAQ ainda dizia que tudo o que é capturado fica guardado no aparelho.

**Outro exemplo.** Um projeto final de uma disciplina de estatística chegou em três partes. A segunda parte aceitou como correta “a segunda parcela continuou igual” com um valor-p de 0.875; a terceira ensinava que um valor-p alto não prova que não há efeito. Depois que isso foi corrigido, a mesma afirmação voltou em três outros lugares: uma frase de transição (“ao ser lançado, não mudou nada”), um título de passo e o que uma personagem dizia numa reunião simulada.

**Pergunta detectora.** Quantas correções este documento recebeu desde a última vez que alguém o leu inteiro? Alguma frase, títulos e diálogos incluídos, quebra uma regra que este documento ensina?

**Sinal de alerta.** “Conferi cada correção no seu lugar.”

**O que fazer.** Ao terminar cada rodada, busque por assunto tudo o que o documento diz sobre o que você corrigiu. Depois, liste as regras que o documento ensina e busque cada uma por assunto, também nas partes que não são sobre ela: títulos, transições, exemplos e diálogos.

### 51. O que parece óbvio para você é a primeira coisa a ensinar

`from: b8305fdc` · `by: ai`

**A ideia.** Quem já sabe não percebe os passos que dá sem pensar. Por isso o primeiro exemplo traz várias coisas novas de uma vez, e um iniciante se perde na primeira linha.

**Exemplo.** Um curso de programação para iniciantes abriu com uma célula que trazia seis coisas novas ao mesmo tempo, e o plano nunca ensinava o que é um tipo de dado, nem que o `=` guarda e lê da direita para a esquerda. O responsável pelo curso disse em uma frase: “você presume muito sobre os estudantes”. Depois, três lições diziam “como arrastar uma fórmula”; nenhuma tinha ensinado a arrastar, só “copiar a fórmula para baixo”.

**Outro exemplo.** Em um módulo para iniciantes, a mesma palavra curta nomeava uma célula da planilha num passo e o quadradinho no canto dela em outro. Os avisos de uma prática usavam uma referência de célula e o nome de uma ferramenta de captura de tela antes de o texto ter apresentado qualquer uma delas.

**Mais um exemplo.** Uma lição para iniciantes pedia, em uma frase, que se selecionasse uma coluna, se clicasse na sua letra e se escolhesse um comando de ordenação no menu Dados da planilha, do maior para o menor: quatro ações, e nenhum vídeo ou imagem desse menu em todo o curso. O revisor aprovou: um caminho de menu escrito contava como ensinado. O responsável pelo curso encontrou o problema; com a regra mudada, o mesmo revisor marcou mais doze passos naquele módulo.

**Um quarto exemplo.** 5 protótipos de jogos de prática para um curso de dados para iniciantes não foram entendidos pelo dono do curso: cada um pedia ao estudante que usasse um controle desconhecido para fazer um cálculo novo sobre uma ideia nova. Refeitos com um objetivo visível, uma ação por fase, um controle deslizante com o resultado atualizando ao vivo e uma visão antes e depois da tabela, foram entendidos de imediato.

**Um quinto exemplo.** Um vídeo para iniciantes explicava por que duas datas podem ser subtraídas. Dizia que a planilha conta dias a partir de uma data de origem no século XIX e mostrava que uma data deste ano é “o dia 45 mil e pouco”. 2 revisores aprovaram. O dono do curso assistiu e disse que ele respondia uma dúvida criando outra. Foi reescrito só com a ideia: por dentro, uma data é um contador de dias; do dia 15 ao 20 ele sobe 5 vezes, então a subtração dá 5.

**Pergunta detectora.** No meu primeiro exemplo ou fase, quantas coisas são novas para um iniciante, os controles inclusive? Cada símbolo, cada palavra, cada nome de botão e cada ação que eu peço já foi ensinado (uma ação numa ferramenta: vista)? Uma palavra nomeia duas coisas? Um aviso nomeia algo ainda não ensinado?

**Sinal de alerta.** “Qualquer um entende” · “é só uma linha” · “é a palavra de sempre.” · “O aviso explica.” · “Já dá o caminho do menu.” · “As instruções explicam.” · Um número grande e exato que “parece real”.

**O que fazer.** Antes de escrever, liste o que o seu exemplo dá por certo (símbolos, palavras, cliques, coisas que o estudante já deveria ter construído) e ensine essas coisas primeiro: uma ideia nova por vez, cada símbolo explicado na primeira vez em que aparece. Procure cada palavra igual ao nome de um botão, e cada ação que você pede, do mesmo jeito que procura um símbolo. Se possível, deixe uma verificação automática comparar o que cada exemplo usa com o que já foi ensinado. Leia os avisos e as dicas da interface na ordem em que o estudante os encontra, e busque cada nome que eles usam do mesmo jeito que busca um símbolo. Dê a cada coisa um nome só e mantenha-o (ver a lição 2). Uma ação numa ferramenta real só conta como ensinada depois que o estudante a viu (um vídeo, um desenho ou uma imagem daquela tela): cite onde, e peça uma ação por linha, com o que ele vai ver depois dela (ver a lição 58). Num exercício ou jogo, conte o que é novo em cada fase, os controles inclusive; se for mais de uma coisa, acrescente uma fase antes, mantenha o objetivo à vista e faça cada ação mudar algo na tela na hora (ver a lição 32). Um número exato ou um detalhe interno (uma data de origem, um código) que a ideia não precisa é mais uma coisa nova: mostre a ideia com números pequenos que o estudante possa conferir, e dê ao detalhe um passo próprio com o motivo, ou deixe-o de fora.

### 52. Escreva sobre uma ferramenta que muda rápido a partir da prática de hoje, não da memória

`from: 15098a47` · `by: ai`

**A ideia.** Uma lição ou um guia sobre uma ferramenta que muda a cada poucos meses fica desatualizado enquanto é escrito, se vier do que o autor lembra. A premissa pode estar errada antes de o primeiro leitor chegar a ela.

**Exemplo.** Um plano para um módulo de “análise com IA” começou com “a IA não consegue ver seus dados, então descreva sua tabela em vez de colá-la”. O responsável pelo curso observou que agentes agora se conectam ao banco de dados, executam as consultas sozinhos e devolvem o número. Uma pesquisa com fontes e datas confirmou: copiar código de um chat era a forma de fazer dois anos antes. Várias lições foram reescritas em torno do que ainda vale: definir a pergunta, supervisionar o agente e conferir o número.

**Pergunta detectora.** Quais premissas deste texto dependem do que a ferramenta faz hoje? Quando eu as verifiquei pela última vez, e em qual fonte?

**Sinal de alerta.** “É assim que funciona” · “todo mundo faz assim.”

**O que fazer.** Antes de escrever sobre uma ferramenta que muda rápido, pesquise a prática atual com fontes e datas: o que a ferramenta faz agora, o que é gratuito, o que as pessoas de fato usam. Construa o texto em torno da habilidade que sobrevive à próxima versão (enquadrar, supervisionar, verificar) e mantenha os passos específicos da ferramenta em um só lugar, que possa ser atualizado. Marque o que você não conseguiu verificar e teste à mão antes de publicar.

### 54. “O X no início e no fechamento”: todo tradutor escolhe a mesma leitura errada

`from: 96bbb4cc` · `by: ai`

**A ideia.** Um qualificador antes de dois itens ligados por “e” pode se aplicar aos dois ou só ao primeiro. O autor sabe qual é o sentido pretendido; quem lê precisa adivinhar, e os tradutores adivinham igual.

**Exemplo.** Uma página de resultados dizia “o que mudou isso são as lições do início e do fechamento”, referindo-se a duas partes de uma ferramenta: as lições mostradas no início, e uma etapa final de verificação. As seis traduções leram como uma coisa só, lições mostradas no início e no fim. Dois dias depois, a mesma construção entrou em um parágrafo novo, e as traduções a leram errado de novo.

**Outro exemplo.** Um parágrafo nomeou um tipo de erro como “(o caminho de erro, o foco do teclado, um arquivo de dados danificado, uma divisão anotada antes das execuções)”, querendo dizer que o próprio tipo já tinha sido definido antes das execuções. As seis traduções o listaram como um quarto erro. A pergunta desta lição tinha sido mostrada ao autor naquele mesmo dia.

**Pergunta detectora.** Nesta frase, algum “o X no A e B” tem duas leituras? Traduzida palavra por palavra, a outra leitura aparece? Numa lista, uma nota sobre a lista fica onde se lê como mais um item?

**Sinal de alerta.** Uma lista de dois itens em que um é uma coisa e o outro é um momento ou um lugar. Uma nota sobre a lista escrita dentro dela, como seu último item.

**O que fazer.** Deixe a divisão visível. Conte-a (“duas partes: …”), dê a cada item o seu próprio artigo (“as lições do início, e o fechamento”), ou ponha o item curto primeiro (“o fechamento, e as lições do início”). Uma nota sobre uma lista fica fora dela, em oração própria. Depois, leia a tradução dessa frase e confira se ela tem o sentido que você pretendia.

### 58. Uma instrução feita de várias peças é vista antes de ser montada

`from: a9b819ef` · `by: ai`

**A ideia.** Quando o que você ensina é montado a partir de várias peças (uma fórmula com cinco argumentos, um comando com várias opções), ditá-las uma após a outra enquanto são digitadas faz o aluno se perder: ele precisa entender cada peça e a montagem ao mesmo tempo. Primeiro cada peça é mostrada fazendo o seu trabalho nos dados, com o nome e o significado à vista; depois ela é montada.

**Exemplo.** Um vídeo tutorial de uma fórmula com duas condições ditava cada intervalo e cada condição enquanto eram digitados. O responsável: cada parâmetro não era entendido, e com muitos parâmetros a pessoa se perde. Refeito com a pergunta em palavras, cada peça pintada nos dados com sua cor, a contagem feita à mão, a fórmula montada em peças com as mesmas cores e a única coisa nova por último, funcionou muito melhor.

**Pergunta detectora.** Antes do primeiro caractere ser digitado, o aluno já viu nos dados o que cada peça faz? Cada peça traz o seu nome e o que significa à vista, e não só a sua cor?

**Sinal de alerta.** “A voz nomeia cada argumento à medida que ele aparece.”

**O que fazer.** Primeiro a pergunta em palavras. Depois cada peça mostrada nos dados, uma cor para cada, com o nome e o significado ao lado. Depois o resultado calculado à mão. Só então a instrução, montada em partes com as mesmas cores e uma pausa entre elas, com a novidade por último. Não é o mesmo que a lição 51: aqui cada peça pode já ser conhecida, e o que falha é a ordem. Qual canal leva a aritmética, a tela ou a voz, é a lição 99.

### 64. Ancore um conceito em algo que o leitor já viveu, e não em como ele é calculado

`from: 176d3db0` · `by: ai`

**A ideia.** Para apresentar um conceito difícil a quem ainda não o conhece (um aluno, um gerente lendo um relatório, um usuário lendo uma dica de ferramenta), ancore a intuição em algo que a pessoa já viveu, usando os próprios dados reais do caso. O procedimento que o calcula (uma simulação, um embaralhamento, a fórmula) vem depois, ou nunca (para quem vai encontrar o conceito em outro lugar, o nome e a definição vêm depois, não nunca: ver a lição 98). O procedimento é exato para quem já entende o conceito; quem está chegando o sente como um truque e deixa de confiar no resultado.

**Exemplo.** Uma lição ensinou o valor-p por meio de um teste de permutação: embaralhar os rótulos de grupo dos mesmos dados 300 vezes e contar quantas vezes a diferença aparece. Ela também usava um teste bicaudal para uma pergunta unicaudal (“será que vende mais?”). Três revisores aprovaram-na em várias rodadas: estava correta e bem construída. O responsável pelo curso a rejeitou, porque ninguém faz embaralhamentos imaginários. A versão que funcionou começou com os dias reais de venda (um dia tão alto já tinha acontecido; um tão alto nunca), acrescentou uma comparação que todos já viveram (dar de cara com a mãe na rua é normal se ela mora a um quarteirão de você), derivou o limite a partir dos mesmos dados e usou uma cauda só, porque a pergunta real só olhava para um lado.

**Pergunta detectora.** Em que repousa a intuição deste conceito: em algo que o leitor já viveu, com dados reais, ou no procedimento que o calcula? A pergunta que o exemplo faz é a que uma pessoa faria na vida real (sua direção, sua escala, suas palavras), ou a que é conveniente para o método?

**Sinal de alerta.** “É a forma mais honesta de calcular” · “os revisores dizem que está correto” · “imagine que você repete o experimento mil vezes”.

**O que fazer.** Antes do script ou do texto, escreva em uma linha a experiência cotidiana que tem o mesmo formato do conceito. Se nenhuma vier à mente, pergunte a quem conhece o público. Construa a abertura a partir dessa experiência e dos dados do caso, e deixe o método como “como é calculado” no fim. Pergunte a um revisor “em que repousa a intuição?”, além de “está correto?”. O que o leitor precisa já saber é o tema da lição 51.

### 81. Cada peça é lida sozinha: revise na unidade em que o usuário vive

`from: 1a270349` · `by: ai`

**A ideia.** Quem escreve e quem revisa lê o documento inteiro e, sem perceber, preenche cada peça com o que outra peça disse. A pessoa que usa vive uma peça de cada vez (um passo, uma tela, uma seção) e não se lembra do resto.

**Exemplo.** Em um curso passo a passo, um passo dizia “Em «trabalho», nesta ordem…” sem dizer que «trabalho» era uma aba de um arquivo baixado em uma lição anterior. Levou três rodadas: primeiro “cada lição oferece o seu arquivo”, depois “o arquivo vem antes da primeira previsão”; as duas regras ficaram verdes e a lacuna continuou ali, passo a passo. O prompt do revisor já dizia “revise como o aluno vive, passo a passo”, mas ele recebia a lição inteira. Lendo cada passo sozinho, encontrou 184 lacunas em 8 módulos, cinco delas falhas em que o aluno iria tropeçar.

**Pergunta detectora.** Eu li cada peça sozinha, como o usuário a vê, ou o documento inteiro? A minha regra verifica a peça ou o documento?

**Sinal de alerta.** “Já disse isso dois passos antes.” · “a lição já tem o arquivo.” · “revise passo a passo” escrito num prompt que recebe o documento inteiro.

**O que fazer.** Divida o documento em suas peças com um script e entregue ao revisor cada peça sozinha, antes do documento inteiro. Peça uma tabela por peça: onde o trabalho acontece, o que ela dá por certo e se a peça diz isso. Pronto significa que cada peça lida sozinha passa, e não que uma regra de nível de documento ficou verde (ver a lição 13). Reler o todo depois de muitas correções é a lição 43, a outra metade disso; ver na tela como o leitor vê é a lição 41, e quem revisa não é quem escreveu (lição 28).

### 86. Ao mostrar o progresso, separe o que se pode usar do que só está escrito

`from: 8969af22` · `by: ai`

**A ideia.** “Pronto” significa coisas diferentes para quem constrói e para quem vai usar. Se um relatório de progresso mistura o que está escrito (planos, roteiros, especificações) com o que está construído (o que abre e pode ser usado), a pessoa acredita que vê algo que ainda não existe, e se perde quando não consegue encontrá-lo.

**Exemplo.** Depois de vários dias de trabalho, um relatório dizia “todos os 16 capítulos, aprovados”. O dono pediu para ver o jogo desses capítulos e foi mostrada uma página antiga e uma única fase protótipo. Ele se perdeu (“quanto vocês trabalharam? Quero ver o jogo”): o que foi aprovado eram roteiros no papel, e só aquela fase tinha sido construída.

**Outro exemplo.** 12 vídeos foram aprovados, colocados em suas lições, e a branch foi mesclada; o relatório dizia “pronto”. O comando de deploy, rodado sem opções, tinha publicado no ambiente de teste, e no site real a seção que tinha os vídeos estava fechada de propósito. O dono disse: “se não está em produção, não me ajuda; não está pronto, vai para pendente”.

**Pergunta detectora.** Do que eu chamo de “pronto”, o que pode ser aberto e usado hoje, e o que está só escrito? Eu disse isso com essas palavras antes de me pedirem para ver? Abri no endereço que a pessoa usa, no ambiente que meu deploy imprimiu?

**Sinal de alerta.** “Todos os 16 estão prontos” · “está aprovado” sem dizer em que forma · mostrar uma versão antiga para ilustrar uma nova · “pronto” logo depois de mesclar uma branch · um comando de deploy sem nome de ambiente.

**O que fazer.** Em cada relatório de progresso, uma linha por camada: o que está escrito, o que está construído e o que pode ser usado, com o link para o que pode ser usado. Se uma versão antiga for mostrada para dar uma ideia, diga isso antes de mostrá-la. Descrever um sistema como ele funciona hoje é a lição 37; uma palavra com dois sentidos é a lição 2; o verbo que separa uma intenção de uma medição é a lição 19. Para um site publicado, “pode ser usado” quer dizer visto funcionando no endereço real: leia o ambiente que o deploy imprimiu e peça a página ali. Qualquer coisa aquém disso é “parcial”, anotada como pendente no mesmo turno, com o que a bloqueia (ver as lições 18 e 27). Arquivos fora do git que o deploy precisa levar são a lição 100.

### 98. Mostrar um conceito não é explicá-lo: cada conceito central ganha seu nome real, sua definição e quando usar

`from: ff3a10d7` · `by: ai`

**A ideia.** Algo que mostra ou usa um conceito (uma história, um exemplo resolvido, um exercício, um jogo, uma demonstração) é tomado como se fosse a explicação. O aluno faz o cálculo, ou brinca com a ideia, sem nunca ver o nome dela, sua definição formal, nem quando usar e quando não usar. Os conceitos centrais, que sempre têm um exercício ou uma história, são exatamente os que ficam sem explicação. O erro contrário é igualmente real: o nome e a definição vão para onde o aluno vai usar o conceito, não para toda peça que o menciona.

**Exemplo.** Um curso para público técnico teve a camada de histórias removida (personagens com pedidos), mas a regra “conceito antes da definição” continuou. Uma aula de agrupamento ensinava a medir a diagonal entre dois clientes e nunca dizia “distância euclidiana” nem mostrava a fórmula. A revisão não apontou, porque a lista dela nunca pedia fórmulas; a pessoa dona do curso viu na primeira captura e chamou aquilo de enchimento. Os nomes de pessoas que ficaram nos arquivos de dados e nos jogos do curso são a lição 11.

**Outro exemplo.** O plano de vídeos de um curso técnico de 88 aulas dispensou o vídeo de quase todo modelo com “o jogo já é o visual” ou “o simulador já mostra isso”. Sobraram cerca de 22 vídeos distintos, metade deles tutoriais de ferramenta, e nenhum para regressão, árvores de decisão, boosting, k-means ou uma rede neural completa. A pessoa dona percebeu ao revisar a lista de vídeos.

**Mais um exemplo.** Num mesmo curso, uma regra escrita depois da primeira correção dizia, em essência, “todo conceito com seu nome técnico e sua fórmula”. Ela foi então aplicada aos vídeos introdutórios, que se encheram de termos e fórmulas que o aluno ainda não conseguia usar, e a próxima reclamação da pessoa dona foi a oposta.

**Pergunta detectora.** Para cada conceito central: onde ele é nomeado e declarado por inteiro (sua fórmula, esquema ou assinatura; o que resolve; quando não usar), e não só mostrado ou usado? Se uma explicação foi deixada de fora, o motivo é que um exercício ou uma história já a mostra?

**Sinal de alerta.** “Já tirei os personagens”, dito só sobre a prosa · uma aula de matemática sem fórmula · uma lista de “sem vídeo, por quê” cujo motivo mais repetido é que outra peça já mostra a ideia · uma introdução ou um primeiro vídeo cheio de termos e fórmulas que o aluno ainda não consegue usar.

**O que fazer.** Escreva cada conceito central em quatro partes: seu nome real, sua definição formal (uma fórmula com cada símbolo explicado, um esquema, uma assinatura), um exemplo mínimo com rótulos neutros (Cliente A, Cliente B), e sua armadilha. Deixe uma explicação de fora só se ela responder a uma pergunta que o material levanta depois, e então mova-a para lá; nunca a tire de um conceito central só porque um exercício já o mostra. Antes de fechar um plano, conte os conceitos centrais sem explicação e mostre a lista à pessoa dona. Coloque nome ou definição faltando na lista de verificação do revisor (ver a lição 91), e confira se cada fórmula renderiza. Uma intuição antes é a lição 64; o nome e a definição ainda vêm depois dela. O limite do outro lado: uma peça que só apresenta um conceito ou mostra por que ele importa, no máximo, nomeia o conceito, sem defini-lo, e a fórmula espera pelo passo em que o aluno a usa (ver a lição 99).

### 99. O que a tela mostra, a voz não lê em voz alta: ela diz o que aquilo significa

`from: 3287d1ab` · `by: ai`

**A ideia.** Quando uma regra pede que cada número mostre de onde vem, o jeito fácil num conteúdo narrado é fazer a voz ler cada operação em voz alta (“dezessete vezes dois mais vinte e sete vezes oito…”). A aritmética falada consome o tempo e a atenção que o significado precisa. O cálculo vai para a tela, completo e rápido; a voz diz o que está sendo calculado, o resultado e o que ele significa, e o tempo economizado vai para a interpretação e para mais exemplos. O mesmo vale para quem apresenta e lê cada número de um slide.

**Exemplo.** Um conjunto de vídeos curtos sobre métricas de classificação foi reescrito sob a regra “cada número mostra sua origem”, já equilibrada com “um cálculo completo, devagar; só resultados para o resto”. A voz ainda ditava um cálculo completo por vídeo. Assistindo sem som e com legendas, a pessoa dona disse que os vídeos gastavam mais tempo em cálculos do que em significado: uma passada rápida bastava, e ela queria mais interpretação e mais exemplos. A regra dizia “devagar”, mas não dizia se na tela ou em voz alta. Era a segunda oscilação: dois dias antes, a reclamação tinha sido o contrário, números sem origem.

**Pergunta detectora.** Neste roteiro, a voz lê algum cálculo número por número, ou só diz o que é calculado e o resultado? Ela gasta mais segundos com aritmética do que com o que o resultado significa e com os exemplos?

**Sinal de alerta.** Uma linha de narração com dois operadores seguidos (“vezes… mais… vezes…”) · uma regra que diz como um cálculo é feito sem dizer por qual canal ele vai: ouvido ou visto.

**O que fazer.** Separe os canais: a aritmética é escrita na tela; a voz leva a ideia, o resultado e a interpretação. Isso não desfaz a lição VIDEO-1: a voz nomeia o que o quadro mostra, não lê em voz alta o que o quadro já traz. Ao corrigir uma regra que passou do ponto para um lado, escreva também o limite para o outro lado, nomeando o canal, e faça a revisão checar se há aritmética ditada. A ordem em que as peças são vistas é a lição 58.

### AI-1. Se você restringe onde o modelo pode escrever, ele escreve onde você deixar

`from: abeb61b2` · `by: ai`

**A ideia.** Quando o prompt ou o código proíbe um campo de saída em que o modelo tem algo a dizer, o modelo não fica calado: ele coloca isso no campo que você permitiu, mesmo que não pertença ali. Cada campo precisa dizer o que pode conter e que deixá-lo vazio é aceitável (ver a lição 38).

**Exemplo.** Um assistente ao vivo tinha três zonas: alertas, fatos sobre o cliente e a fala seguinte. O prompt dizia “nos primeiros 2 minutos, use só alertas”, e o código descartava todo o resto. O modelo queria sugerir uma pergunta e a pôs na zona de alertas (“Não explique mais: pergunte ‘o que você gostaria de tirar disto?’”). Quando enviou a fala na zona própria, o código a descartou e o painel ficou vazio. A pessoa relatou com uma captura de tela.

**Pergunta detectora.** Se o modelo tem algo a dizer e o campo certo está proibido neste momento, onde ele vai pôr isso? Cada campo diz o que cabe e o que não cabe, e que pode ficar vazio? O código descarta algo sem que o prompt saiba que isso será descartado?

**Sinal de alerta.** “Nessa fase, faça ele usar só o campo X”.

**O que fazer.** Defina cada campo pelo conteúdo (“só alertas; nunca uma fala”), e não pelo momento. Se uma fase não deve mostrar algo, o prompt e o código precisam dizer a mesma coisa (ver a lição 9). Teste com um caso em que o modelo tenha algo a dizer no campo proibido.

### AI-2. Uma regra escrita como lista de verificação é executada como lista de verificação, mesmo depois de a outra pessoa ter respondido

`from: 23040433` · `by: ai`

**A ideia.** Se o prompt lista o que precisa ser coberto (os pontos de uma abertura, os campos de um formulário), o modelo os pede um a um mesmo quando a pessoa já os deu com outras palavras, e deixa de responder ao que ela acabou de dizer.

**Exemplo.** Um assistente de vendas tinha de cobrir quatro pontos de abertura no primeiro minuto; um deles era “o que eles querem tirar da ligação”. O cliente tinha acabado de dizer “trabalho com contabilidade e queria ver do que se trata essa coisa de dados”. O assistente sugeriu “Se não for para você, é só me dizer. O que você gostaria de tirar de hoje?”: ignorou o que o cliente disse e perguntou algo já respondido. A pessoa percebeu (“não encaixa com o que o cliente está me perguntando agora”).

**Pergunta detectora.** Se a pessoa já deu este ponto com outras palavras, o prompt diz ao modelo para contá-lo como coberto? A resposta parte do último que a pessoa disse, ou pula para o próximo item da lista?

**Sinal de alerta.** “Faça ele cobrir os quatro pontos”.

**O que fazer.** Ao lado de cada lista, escreva: “um ponto dito com outras palavras já está coberto”, “o que faltar entra como ponte dentro da resposta que segue o fio da conversa” e “nunca ignore a última coisa que a pessoa disse”. Teste com uma conversa real em que a pessoa responde a um ponto antes de ser perguntada.

### AI-4. As instruções de um modelo não trazem o próprio changelog

`from: 7f441538` · `by: ai`

**A ideia.** Quando você versiona as instruções de um modelo, é natural anotar no topo “mudanças desde a versão anterior”. Mas esse texto viaja para o modelo em toda chamada: custa tokens e tempo a cada vez, e descreve regras que a versão já tinha removido, e que o modelo pode voltar a seguir.

**Exemplo.** As instruções de um assistente chamado a cada turno de uma conversa traziam nove parágrafos de “mudanças desde vN”, cerca de 4,800 caracteres (por volta de 1,600 tokens por turno, estimados a partir dos caracteres). Vários descreviam regras que a versão já tinha removido por piorarem os resultados.

**Pergunta detectora.** O que fica no topo destas instruções ajuda o modelo a responder, ou é o histórico do arquivo para as pessoas?

**Sinal de alerta.** “Mudanças desde a v14…” no início de um prompt que é enviado em toda chamada.

**O que fazer.** O histórico vai para o controle de versões ou para um registro de decisões, e não dentro das instruções. Se quem edita precisa de uma nota, ponha-a em um comentário que o código remove antes de enviar o texto. Um documento para pessoas guarda o histórico ao lado dele (lição 39); um texto enviado a um modelo em toda chamada o guarda do lado de fora.

### EDU-2. O que o estudante vê antes de responder não pode conter a resposta

`from: 2ffd5c1e` · `by: ai`

**A ideia.** Uma pergunta deixa de medir alguma coisa quando a resposta já apareceu: em uma imagem, na ideia principal, na explicação de outro exercício, no título de um passo ou em uma lição anterior. Quem acerta pode ter acabado de ler a resposta.

**Exemplo.** Uma ilustração com a figura certa ficou acima da prática que pedia essa figura. Uma lição perguntava o que acontece quando você guarda um novo valor em uma variável, em um passo intitulado “Guardar de novo substitui”. Um resumo colocado abaixo do questionário final era lido antes de responder ao questionário. Uma caixa de feedback que aparece depois da primeira tentativa, mesmo quando errada, já dava a direção da resposta.

**Outro exemplo.** Um exercício pedia que o estudante digitasse uma fórmula caractere por caractere, com a fórmula mostrada logo acima da caixa e com colagem permitida: ele media copiar e colar.

**Mais um exemplo.** Num curso com interfaces desenhadas, quatro componentes carregavam no código-fonte os números que um exercício posterior pedia. A verificação automática de respostas vazadas nunca procurava ali; revisores encontraram. Em cinco de sete passos de um módulo, a pergunta ficava logo abaixo do texto que a respondia: um título “Clique duplo: abrir” em cima da pergunta “o que abre uma pasta?”.

**Pergunta detectora.** O estudante vê esta figura, imagem ou frase antes de responder, aqui ou em uma lição anterior? Não só o número exato: também uma aproximação (“cerca de 25”), a conclusão escrita em uma legenda, um título, um “você acabou de ver que…”, ou o que a resposta errada mais provável de um exercício anterior mostra na tela.

**Sinal de alerta.** “É só contexto” · “é só o título” · “é a legenda.”

**O que fazer.** Procure cada resposta em tudo que é mostrado antes da pergunta, inclusive o que aparece depois de uma primeira tentativa errada, o que o código inicial imprime ao rodar, os arquivos para baixar e o que pode ser contado em um desenho. Escreva por último o título do passo e os objetivos de aprendizagem, e leia-os ao lado do resultado de cada previsão. Uma verificação automática encontra números exatos; aproximações e paráfrases só são encontradas por alguém que leia com a resposta em mente. Quando um exercício pedir que o estudante digite o que está na tela, bloqueie a colagem e explique o motivo. Estenda a verificação a todo arquivo que desenha a tela do estudante, inclusive o código dos componentes (ver a lição 16). Em um passo que explica e depois pergunta, a explicação que dá a resposta vem depois da pergunta, ou a pergunta pergunta sobre um caso que a explicação não cobre.

### EDU-3. Uma pergunta com duas respostas defensáveis não mede nada

`from: 3f95b2da` · `by: ai`

**A ideia.** Se, com o que o enunciado diz, outra opção também pode ser defendida, quem escolhe a “errada” por um bom motivo é marcado como errado, e quem acerta pode ter tido sorte. A pergunta mede a frase que faltou, não a ideia.

**Exemplo.** Uma questão perguntava o que fazer com um desconto vazio “quando a venda não teve desconto”. A lição tinha ensinado que um campo em branco que é um fato continua em branco, então “deixar como está” era defensável; a resposta esperada, preencher com zero, dependia de algo que o enunciado nunca disse: que o objetivo era a média de todas as vendas. Em outra, “a métrica principal é a proporção que paga o segundo mês” não dizia proporção de quem, e as duas versões empatavam ou davam resultados diferentes, conforme a leitura.

**Pergunta detectora.** Com o que o enunciado diz e o que a lição ensinou, consigo defender outra opção? Que fato eu precisaria para descartá-la, e ele está escrito?

**Sinal de alerta.** “Isso está subentendido” · “obviamente quer dizer…”

**O que fazer.** Para cada opção errada, escreva uma linha dizendo por que ela está errada, usando apenas o enunciado e a lição. Se descartá-la exige um fato que não está escrito, acrescente-o ao enunciado: a finalidade do cálculo, a regra do sistema, o denominador de uma proporção, o que se sabe sobre os dados. Em um exercício de classificação, teste cada item contra todas as categorias, e não só contra a sua.

### EDU-5. Uma dica aponta para a causa do erro, não para a resposta

`from: 9e6528f3` · `by: ai`

**A ideia.** A dica aparece depois de uma tentativa errada. Se ela dá a resposta, a linha que resolve o exercício, ou o que separa a solução do erro mais provável, a segunda tentativa mede cópia.

**Exemplo.** Uma revisão das 277 práticas verificadas de um curso mudou 82 dicas em 49 arquivos. Algumas davam a linha que resolve (“o segundo é o…”). Algumas ditavam a ordem que separa a solução do erro comum. Em exercícios de “confira com um resultado anterior”, a dica dizia “deve bater com o que você obteve na lição 2.2”: quem lembrasse o número anterior podia digitá-lo sem fazer o passo.

**Outro exemplo.** Em três lições de um curso de idioma, 16 feedbacks de opções erradas nomeavam a resposta certa. Eles foram escritos como explicações, sem conferir se o quiz permite escolher de novo depois de verificar; uma segunda revisão encontrou isso no código do componente.

**Pergunta detectora.** Alguém que lê esta dica consegue passar na próxima tentativa sem a habilidade? Ela nomeia a resposta, a linha que resolve, os passos que o exercício mede, ou o número anterior com o qual deveria bater? Se o aluno pode tentar de novo depois de lê-la, então ela é uma dica.

**Sinal de alerta.** “É só um empurrãozinho” · “eles já tentaram uma vez.” · “É a explicação, não a dica.”

**O que fazer.** Escreva a dica sobre a causa do erro provável (“as posições começam em 0, não em 1”), e cite apenas o que já foi ensinado. Guarde o “deve bater com o número anterior” para a explicação mostrada depois de responder, onde ensina que dois métodos que dão o mesmo número são uma verificação. Revise as dicas contra o erro mais provável do exercício, e não isoladamente. Antes de escrever o feedback de uma opção errada, abra o componente e confira se ele permite escolher de novo: se permite, o feedback diz onde olhar ou ouvir, e a explicação vai com a opção certa ou depois da última tentativa (ver EDU-2).
