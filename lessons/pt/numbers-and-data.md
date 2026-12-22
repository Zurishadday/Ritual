# Números e dados

O que vale quando você calcula, mede ou mostra um número: painéis, relatórios, modelos, métricas.

### 1. “Não consegui ler” não é “não há nada”

`from: 854879ca` · `by: ai`

**A ideia.** Todo dado tem três estados: eu tenho, realmente não havia nada, e eu não sei. Os dois últimos são desenhados do mesmo jeito num gráfico, como zero, e significam o oposto.

**Exemplo.** Uma consulta falha por causa de uma permissão expirada, e o painel mostra “0 vendas” para a região. Ninguém questiona: um zero parece um dado.

**Outro exemplo.** Um avaliador de IA de ligações de venda para treino disse que a pessoa tinha inventado a história de um cliente anterior, e listou “preenche lacunas com provas que não existem” entre os hábitos dela. O cliente era real; a história só não estava no manual que o avaliador leu. Depois, outro juiz de IA marcou como inventado um número que estava no próprio arquivo de perfil da pessoa, arquivo que ele nunca abriu. Nas duas vezes a pessoa teve de corrigir: “não está na minha referência” tinha sido avaliado como “falso”.

**Mais um exemplo.** Para redesenhar a janela de envio de um aplicativo para um vídeo tutorial, foi conferido um único quadro da gravação de tela do usuário. Ele mostrava uma lista de arquivos recentes, então o roteiro dizia “não há botão Procurar”. Um segundo depois, depois de clicar em uma aba, o botão apareceu. O agente que desenhava as cenas o encontrou; do contrário, o vídeo teria ensinado um caminho que não existe.

**Um quarto exemplo.** Um laço contava os arquivos que cada branch alterou com `git diff --name-only <base> $branch`. Uma branch tinha o mesmo nome de uma pasta; o git parou com “ambiguous argument: both revision and filename”, ninguém leu o erro, e a contagem dizia “0 files” para uma branch com trabalho recente. Escrito como `refs/heads/$branch --`, deu 17.

**Um quinto exemplo.** Uma revisão citou um aviso de “em breve”. Só os textos das lições foram pesquisados, sem nenhuma ocorrência, e foi dito à pessoa dona que quem revisou tinha visto uma versão antiga. A frase é escrita pelo componente de vídeo quando um arquivo está faltando: quem revisou tinha visto exatamente a versão no ar.

**Pergunta detectora.** O número que estou prestes a mostrar, ou o “está tudo bem” em que estou prestes a acreditar, pode vir de uma consulta que falhou, de uma tabela vazia, de uma permissão negada ou de uma saída que não li por completo (ver a lição 44)? E o que estou prestes a chamar de falso ou de ausente é mesmo, ou só falta na fonte ou no momento em que eu li?

**Sinal de alerta.** “Se falhar, eu coloco zero e sigo em frente.” · “Não está no manual, então foi inventado.” · “Não existe”, a partir de uma única captura de tela · “0 arquivos alterados” numa branch com commits recentes. · “Não está no conteúdo, então eles viram uma versão antiga.”

**O que fazer.** Se a leitura falhar, mostre o erro no próprio cartão, e não uma lacuna nem um zero. E um contador que diz “0 problemas” só é confiável se antes encontrou um problema que você plantou de propósito. As instruções de um juiz listam todas as fontes que contam e dizem o que fazer com um fato que não está em nenhuma delas: marcá-lo como “não verificado” e perguntar, nunca avaliá-lo como falso. Um fato que a pessoa confirma entra na referência logo. Marcar o que você não sabe ao escrever é a lição 38. Antes de dizer que algo não está lá, olhe a sequência inteira em volta daquele momento (quadros a cada meio segundo, o log completo, a página depois que carrega); se não conseguir, escreva “não vi no segundo 30”, e não “não existe” (ver a lição 27). Em um laço de comandos, confira o código de saída de cada chamada, e não só o da última, e confirme um 0 de outra forma antes de confiar nele; um nome que pode significar duas coisas recebe uma chave que só o certo tem (lição 2: para o git, `refs/heads/<branch>` e `--`). Uma frase que alguém cita e que a busca não encontra é procurada em tudo o que constrói o que a pessoa viu, código e componentes incluídos, ou na página no ar, antes de dizer que ela viu outra versão (ver a lição 16).

### 2. Duas coisas com o mesmo nome não são a mesma coisa

`from: 4113e719` · `by: ai`

**A ideia.** “Cliente ativo”, “data”, “o chefe”, “o limite”: a mesma palavra muitas vezes esconde duas definições. Quando dois relatórios não batem, quase sempre é isso.

**Exemplo.** “Data” pode ser a data do evento, a data de carga ou a data da partição. Ou “o chefe”: o chefe atual da pessoa, ou o chefe que ela tinha na época em que aconteceu o que você está medindo.

**Outro exemplo.** Uma tabela de campanhas tinha o gasto da empresa inteira, mas a receita vinha de uma amostra de uma compra em cada cem. As duas colunas estavam rotuladas como “reais”, e o retorno saiu negativo para todas as campanhas.

**Mais um exemplo.** O custo de alguns subagentes foi tirado de uma contagem de tokens no resumo de cada um, e saiu muito baixo: essa contagem deixava de fora parte do uso. Somar o uso de cada resposta nas transcrições deu o custo real. E um log dizia que uma proteção tinha deixado “23 linhas”, quando tinha deixado 19 blocos.

**Um quarto exemplo.** Um script que publica uma nota primeiro procurava outra já publicada com o mesmo título e, se encontrasse uma, marcava a nota como enviada e apagava o rascunho. Duas pessoas podem escrever o mesmo título: a nota de outra pessoa tomaria o lugar desta, e o rascunho se perderia. Quem diz de quem é a nota é o autor, e não o título.

**Um quinto exemplo.** Seis scripts de lição diziam “o portal embaralha a ordem das opções”. Era verdade para o quiz, mas não para o exercício de ordenação, que mostra os cartões na ordem em que foram escritos, agrupados por resposta, então podiam ser adivinhados pela posição. E o exercício de ordenação toma a ordem escrita como resposta: blocos copiados embaralhados do script deixavam sem conseguir terminar um aluno que montou a frase certa. Um revisor que leu o código de cada componente encontrou os dois problemas.

**Um sexto exemplo.** Uma turma foi dividida em 2 sessões semanais, quarta e sábado. A página de inscrição, os cartões das opções e o formulário diziam “Começa na segunda, dia 14”, o dia em que o primeiro módulo é liberado, junto com o horário de cada sessão, mas em lugar nenhum “primeira sessão: quarta, 16 / sábado, 19”. O dono do curso precisou apontar.

**Pergunta detectora.** Existe uma regra verdadeira para uma das duas coisas e falsa para a outra? E, se eu combino dois números, eles vêm do mesmo universo, da mesma escala e do mesmo período? Quando “o sistema” faz algo: em qual componente, e nos componentes irmãos? A data exibida é a que a pessoa usa para se planejar?

**Sinal de alerta.** “É a mesma data” · “a visão já filtra isso” · “as duas estão em reais.” · “O portal embaralha.” · “A data de início já está na página.”

**O que fazer.** Dê um nome diferente para cada variante no código e na tela, mesmo que fique feio. E antes de dividir ou subtrair dois números de fontes diferentes, anote de onde vem cada um: se um resultado sai igual em todos os casos (todos perdem, todos ganham), suspeite da escala antes do negócio. Quando um número vem de um campo ou de uma contagem, leia como ele é calculado (a documentação ou o código dele) e escreva a unidade ao lado do número: “19 blocos”, não “23 linhas”. Quando é um nome que casa com dois registros (um título, um rótulo), acrescente uma chave que só o registro certo pode ter, como o autor ou o id, antes de agir sobre a correspondência. Para obter o número de outra forma, ver a lição 12. Uma frase sobre o que “o sistema” faz nomeia o componente, conferido no código (“o quiz embaralha; a ordenação não”; ver a lição 38). Onde a pessoa escolhe entre opções, cada opção mostra a data em que a pessoa se planeja (a primeira sessão, não o início do curso), tirada do cronograma que o sistema usa, em todo lugar que a oferece (ver a lição 8). Quando alguém pergunta por que vê uma data, leia o registro dela antes de mudá-la (ver a lição 38).

### 3. O período atual está sempre incompleto

`from: 23269694` · `by: ai`

**A ideia.** Um mês que ainda não terminou sempre parece pior que um mês fechado. Não é tendência: é o calendário.

**Exemplo.** A curva de vendas “cai” no último ponto, que é o mês que só está na metade.

**Pergunta detectora.** Este cálculo inclui um período que ainda não terminou?

**Sinal de alerta.** “Já dá para ver a tendência.”

**O que fazer.** Corte os indicadores no último período fechado, ou marque na tela o período parcial. E mantenha os dois relógios separados: números de grupo usam meses fechados; pessoas nomeadas usam o dia atual.

### 4. Um campo que a origem sobrescreve não é histórico

`from: 89a9e01d` · `by: ai`

**A ideia.** Muitos sistemas guardam só o valor de hoje. Se você constrói uma variável “histórica” em cima desse campo, está medindo o presente e vestindo-o como passado.

**Exemplo.** O sistema guarda apenas o chefe atual de cada pessoa. Para quem já saiu, esse chefe fica congelado, então “rotatividade da equipe de cada chefe” acaba medindo “esta equipe não existe mais”.

**Pergunta detectora.** Este campo guarda o valor anterior quando muda, ou substitui?

**Sinal de alerta.** “A coluna está ali, eu só uso ela.”

**O que fazer.** Pergunte à origem se os dados são uma foto do momento ou um histórico antes de usá-los para olhar para trás.

### 5. Resultado perfeito é um alerta, não uma vitória

`from: 44986978` · `by: ai`

**A ideia.** Se uma única variável separa quem saiu de quem ficou quase sem erros, muito provavelmente ela tem o próprio desfecho escondido dentro dela.

**Exemplo.** Um modelo de repente fica muito melhor. Descobre-se que uma variável vale 1 para todos que saíram e 0 para todos que ficaram, porque a origem preenche cada grupo de um jeito. Outra variante: o modelo aprende em que ano algo aconteceu, e não com quem aconteceu.

**Pergunta detectora.** Pode ser que minha medida de qualidade esteja subindo porque o modelo está adivinhando quando algo aconteceu, em vez de com quem aconteceu?

**Sinal de alerta.** “Ficou quase perfeito!” · “vamos só ajustar pelo ano e seguir”.

**O que fazer.** Teste para frente: treine com o passado e avalie num período posterior. E antes de ajustar por algo, pergunte se esse algo é o que decide o resultado que você quer prever.

### 12. Rodar a consulta não prova que o número está certo

`from: 69c26b3f` · `by: ai`

**A ideia.** “Não deu erro” não é “está correto”. Compare com algo independente do seu próprio cálculo.

**Exemplo.** Uma questão de múltipla escolha afirmava que comparar um número com um texto entre aspas gera erro. Em alguns outros motores gera; no que as pessoas de fato usavam, a consulta rodou e devolveu linhas.

**Outro exemplo.** Um texto explicava corretamente que um bloco nomeado só vive dentro da própria consulta, mas o próprio exemplo supunha que três consultas separadas o compartilhavam. Ao rodar, a segunda consulta gerou erro: a tabela não existia.

**Mais um exemplo.** Todos os exemplos de uma página foram executados, e ainda assim três frases se revelaram falsas: a explicação de uma opção, escrita no fim, descrevia o que uma linha faz sem que ninguém tivesse executado; uma regra para ler erros (“se disser isto, então falta aquilo”) era contradita por outro passo da mesma página; e a introdução dizia que uma função “devolve um resultado” quando não devolve.

**Um quarto exemplo.** Em um módulo de um curso de idioma, cinco regras práticas dadas aos alunos, escritas de memória, falhavam em casos parecidos: “você ouviu um *n* no final?” diferenciava *thirteen* de *thirty*, mas *seventy-one* também termina em *n*; “uma sílaba é acrescentada com *-es*” falha em *nurses*, escrito com *-s*. Foram os revisores que encontraram, e não o autor.

**Pergunta detectora.** Contra o que, fora do meu próprio código, vou verificar este resultado? E, em tudo o que o texto diz que o sistema faz, seja num exemplo, numa regra ou na explicação de uma opção, eu executei no motor real? E uma regra prática que dou a um aluno: em quais casos parecidos eu a testei?

**Sinal de alerta.** “Na minha máquina funciona” · “não deu erro” · “é assim que funciona, só expliquei.” · “A pista mais segura é…”

**O que fazer.** Reconcilie com um número conhecido, com o sistema de origem ou com o período anterior. Teste no ambiente real: com as suas permissões, as suas bibliotecas e a cópia do código que de fato roda. Toda afirmação sobre como o sistema se comporta é executada uma vez antes de ser escrita, inclusive a que aparece de passagem num exemplo ou é escrita por último. Se a afirmação é uma regra geral (“só”, “sempre”, “nunca”), encontre o caso que a quebraria e execute também: “converter para inteiro só lê inteiros” foi checado com um texto que tinha decimais, e se revelou falso para um número com decimais. Ao afirmar uma fração (“cinco em seis”), diga de qual todo ela é fração; e um cenário inventado também é checado: o tamanho, a diferença e o valor-p precisam ser coerentes entre si. Uma regra prática dada a um aluno é uma verificação que ele fará sozinho: abaixo dela, escreva três casos parecidos que você não usou para desenhá-la e aplique a regra a cada um (ver a lição 13).

### 36. Meça antes de escrever

`from: 7f939dd3` · `by: ai`

**A ideia.** Todo número num documento vem de uma medição com data e fonte, não da memória nem de uma versão anterior do documento.

**Exemplo.** Uma explicação dizia que um bug fazia perder “quase um em cada cinco” chamados. Medido, eram mais de um em cada cinco: a frase veio de conta de cabeça, e não dos dados.

**Outro exemplo.** Um texto dizia que um grupo de coortes “estava acima de 50 %”; cinco das doze estavam abaixo. Em outro, a ilustração mostrava um cálculo feito à mão que não batia: a porcentagem vezes o total não dava o número desenhado.

**Um terceiro exemplo: o alcance, não o número.** Num curso escrito a partir de um arquivo de pesquisa com fontes citadas, todo número estava certo, e as frases ao redor deles não estavam: “a documentação de dois sistemas descreve três mecanismos” quando documentava um; “nenhum artigo proíbe” depois de ler dois; uma enquete que perguntou “o que você faz para aumentar suas chances quando se candidata?” foi recontada como “adapta o currículo a cada vaga”; “ninguém mediu” e “não há estudo” quando a pesquisa só não tinha encontrado um; “os guias concordam” sem nenhum guia entre as fontes. Cada uma foi escrita ao lado da sua fonte; os revisores as pegaram uma a uma.

**Um quarto exemplo: o que a fonte diz contra ele.** Um parágrafo do README deu o resultado favorável de um teste, com todos os números certos, enquanto o arquivo de resultados ao qual ele linkava dizia que, nos totais, não havia diferença. No mesmo dia, o parágrafo foi levado para o topo da página e seus números foram para imagens de uma publicação, em cada vez sem reler o arquivo. Um revisor de fora abriu o arquivo e chamou a manchete de exagero do próprio resultado nulo.

**Um quinto exemplo: um número de outro lugar.** Num curso, “a soma está na casa dos milhares” foi copiada de uma lição gêmea que usava outra tabela; na tabela desta lição, era falso. Um custo de geração de voz foi dado como o número de créditos vezes um preço por crédito, quando cada geração tinha sido cobrada pela sua própria tarifa. E num curso, uma estudante fictícia recontou seu projeto final com números que não vinham dos dados daquele projeto: quem fez o projeto veria números que não são seus.

**Pergunta detectora.** De quais dados e de que data veio este número, ou esta comparação (“mais de mil”, “mais da metade”, “quase todos”)? A frase ao redor de um número com fonte diz mais do que a fonte: mais ampla (“todos”, “nenhum”, “só”, “a lei”), mais certa, ou sobre evidências que eu não procurei (“ninguém mediu”, “os guias concordam”)? Ela deixa de fora o que a fonte diz contra ela?

**Sinal de alerta.** “É o número que a gente já tinha” · “dá mais ou menos isso” · “dá para ver que todos passam” · “é o que a fonte diz, mais ou menos” · Uma afirmação levada a um lugar mais visível (o topo de uma página, um gráfico, uma publicação) sem ser relida contra a fonte.

**O que fazer.** Antes de escrever um número, meça de novo e anote ao lado de que dados e de que data ele veio. Palavras de quantidade (“quase”, “mais de”, “a maioria”) são números disfarçados: meça-as do mesmo jeito. E se uma imagem tem contas dentro, faça o mesmo script que a desenha fazer a conta. Ao lado de uma afirmação com fonte, copie também o alcance da fonte: quem mediu, em que população, quando e, para uma enquete, a pergunta que foi feita; uma palavra absoluta que a fonte não tem é tirada. O que você não encontrou é dito como seu (“não encontramos nenhum estudo”), e uma recomendação sem fonte é assinada (“recomendamos”). Um número copiado de um texto gêmeo, ou contado por uma personagem inventada, é medido de novo nos dados deste próprio texto; um custo é somado a partir do registro de cada item, e não de uma tarifa única para todos. Uma busca limitada a “os principais” e apresentada como completa é a lição 16.

### 50. Se duas explicações preveem a mesma coisa, seu exemplo não escolhe entre elas

`from: db3075db` · `by: ai`

**A ideia.** Um exemplo só confirma a sua explicação se a explicação rival daria um resultado diferente. Se as duas preveem o mesmo, o exemplo faz você acreditar na que lhe ocorreu primeiro.

**Exemplo.** Uma lição comparou subir em cinco pontos o primeiro passo de um funil com subir o último. O primeiro venceu, e o texto dizia: “eles valem mais onde há mais visitas”. Mas o primeiro passo também era o que menos convertia, e essa era a causa: em um funil em que o primeiro passo converte melhor, o último vence apesar de ter menos visitas. Em outro projeto, uma página foi culpada por carregar em 2.7 s; um teste que requisitava as páginas uma por uma passava mesmo sem a correção, porque a causa real eram quarenta requisições ao mesmo tempo.

**Outro exemplo.** Um vídeo de demonstração gerado dizia “funcionou porque você removeu os espaços antes”, mas nenhuma das células da sua planilha de exemplo tinha espaços extras: sem remover, a substituição dava o mesmo resultado. Um revisor apontou isso. Uma célula com espaço no fim, que só bate depois de remover os espaços, fez os dados mostrarem a causa, e um assert no script que monta a demonstração agora falha se ela deixar de mostrá-la.

**Mais um exemplo.** Um turno de um assistente de IA levou 16 segundos no início de uma chamada e 55 no fim. A culpa foi atribuída à conversa, que era enviada inteira a cada turno e que cresce; a mensagem foi cortada pela metade, e o tempo não mudou. Ao longo da mesma chamada, a carga da máquina também tinha crescido: um benchmark pesado usava o processador. Uma execução posterior, com outro modelo e uma máquina mais tranquila, levou 21 segundos constantes, mas mudou duas coisas ao mesmo tempo, então ainda não diz qual foi a causa.

**Pergunta detectora.** Que outra explicação daria este mesmo resultado? Meu exemplo a descarta? Se o passo que considero responsável for pulado, o resultado muda? Antes de corrigir uma causa que cresce com o tempo: o que mais cresce no mesmo tempo?

**Sinal de alerta.** “Os números confirmam.”

**O que fazer.** Antes de ensinar ou relatar por que algo acontece, escreva a explicação rival e monte um caso em que as duas prevejam coisas diferentes. Compare partes de mesmo tamanho, teste outro tamanho de exemplo e meça uma afirmação geral em dados simulados antes de escrevê-la. Se não conseguir separá-las, diga que o exemplo é compatível com as duas. Quando o código monta o exemplo (uma demonstração, um conjunto de dados de amostra), deixe nele um assert que falhe se a explicação rival der o mesmo resultado. Antes de corrigir, meça variando só a variável suspeita (a mesma mensagem, longa e curta, na máquina no mesmo estado), anote o que mais estava rodando e meça de novo depois da correção (ver a lição 34).

### 75. Uma economia medida em uma unidade que não é a que você paga pode ficar perto de zero

`from: cf5a2f7f` · `by: ai`

**A ideia.** Ao calcular quanto uma mudança economiza, o número sai na unidade que você tem à mão: tokens, requisições, linhas, minutos. Mas a conta vem em outra unidade, com descontos, caches e custos fixos. Medida na unidade errada, uma economia grande pode ser pequena, ou até um custo, quando você soma o que a alternativa custa.

**Exemplo.** Uma análise de uma sessão longa com um assistente de IA concluiu: “começar uma nova sessão depois de 200 mil tokens economizaria 76%”. Ela precificava cada token do mesmo jeito, mas 98.7% deles eram leituras de cache, que a tabela de preços cobra por algo como um décimo. Uma sessão nova também precisa reconstruir o cache e reler os arquivos. O número foi repassado sem ser conferido; um revisor independente o corrigiu. A economia real, em dinheiro, não foi medida.

**Pergunta detectora.** Em que unidade isto é realmente pago, e meu número está nessa unidade? Eu descontei o que a alternativa custa?

**Sinal de alerta.** “Economiza 76% dos tokens” (ou das requisições, ou das linhas), sem dizer quanto isso vale em dinheiro ou no limite que importa.

**O que fazer.** Converta a economia para a unidade em que se paga (dinheiro, o limite do plano, o tempo da pessoa), com os descontos e os caches, e subtraia o custo da alternativa. Se não conseguir converter, diga isso: “em tokens; custo não medido”. Somar um custo a partir do preço de cada item é a lição 36; dois números em escalas diferentes, a lição 2.

### AI-3. Um modelo ajustado também aprende as bordas e o fundo de seus exemplos

`from: 381ee3d8` · `by: ai`

**A ideia.** Um modelo treinado com exemplos copia tudo o que esses exemplos têm em comum, e não só o que você quis ensinar. Se todo clipe termina de repente ou traz o mesmo ruído de fundo, o modelo gera finais abruptos e esse mesmo ruído.

**Exemplo.** Para clonar uma voz, os clipes de treinamento foram cortados 0.1 s depois da última palavra, e as gravações de origem tinham ruído de ambiente em torno de −48 dB. O modelo ajustado terminava cada frase na última sílaba (−23 dB na última amostra) e punha esse ruído em todas as frases, mesmo com uma voz de referência limpa. O usuário ouviu (“termina seco”); a verificação automática de transcrição disse que o texto estava completo, e por isso não pegou (uma revisão de uma só dimensão, ver a lição 19).

**Pergunta detectora.** Além do que quero ensinar, o que quase todos os meus exemplos têm em comum: como começam e terminam, o fundo deles, o formato? Eu quero que o modelo produza isso também?

**Sinal de alerta.** “O texto confere, então o conjunto de dados está bom” · “o ruído é fraco, o modelo aprende a voz, não o ambiente”.

**O que fazer.** Meça no conjunto de dados as mesmas propriedades que você vai exigir da saída (no áudio: o nível no fim de cada clipe, o piso de ruído, o comprimento da cauda) e imponha-as como filtros antes do treinamento. Se a saída tem um defeito que não está no código, procure-o primeiro nos dados.
