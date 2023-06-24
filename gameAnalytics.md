# **GameAnalytics**

**Primeiros cinco minutos**  
&nbsp;&nbsp;&nbsp;&nbsp;Após apertar o botão de novo jogo será iniciado uma pequena cutscene do inicio do jogo.  
&nbsp;&nbsp;&nbsp;&nbsp;Logo após o jogador irá iniciar o jogo na primeira fase que continua da onde a cutscene parou, essa primeira fase é um pequeno tutorial explicativo de como funcionam os comandos do jogo de movimentação.  
&nbsp;&nbsp;&nbsp;&nbsp;No final ocorre uma segunda cutscene que mostra o personagem voltando ao inicio da primeira fase e então o jogador irá se deparar com um segundo tutorial que o ensinará sobre o combate.

**O que deve ser testado nos primeiros cinco minutos?**  
- Movimentação
 - Andar para frente, trás e pulo.
 - Obstáculos (troncos, pedras, penhasco).
- Combate
 - Espada: o mesmo botão para realizar o combo 3 ataques.
 - Arco: caso carregue o arco o dano é aumentado, caso não carregue o dano é o padrão.
Dodge: durante o dodge o personagem ficará invencível não tomando dano durante um pequeno tempo.
 - Dodge: durante o dodge o personagem ficará invencível não tomando dano durante um pequeno tempo.

**GameAnalytics**  
&nbsp;&nbsp;&nbsp;&nbsp; Será implementado no projeto o GameAnalytics para ajudar no rastreamento das ações do jogador durante o gameplay. Foi optado por utilizar a ferramenta por ela ser de graça e multiplataforma, já que o projeto será posteriormente desenvolvido para mais de uma plataforma.  
Serão implementadas variáveis para:
- Caso o jogador falhe em certas tarefas no início do jogo, será contabilizado a quantidade de mortes/falhas para identificar o nível de dificuldade no design implementado.
- Para a movimentação, checar se o jogador a partir de determinada posição, executa os comandos corretos para passar aquela parte do cenário. Variáveis para checar a movimentação padrão (para os lados) quando for indicado que ele pode andar, pular sobre pedras, troncos e obstáculos em geral. Essas variáveis indicarão quais os controles de movimentação que o usuário esperava ou já está acostumado com outros tipos de jogos ou de gêneros semelhantes.
- Para o ataque também será utilizado o mesmo padrão da movimentação descrito anteriormente. Seria ideal gravar esse tipo de informação de ataque quando o jogador estiver perto dos inimigos, para checar se os controles de ataque são esperados pelo jogador e não estão difíceis.