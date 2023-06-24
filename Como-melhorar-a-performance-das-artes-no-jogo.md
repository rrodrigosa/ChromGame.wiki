**RESOLUÇÃO E POTÊNCIA DE 2**  
- Primeiramente é necessário deixar a resolução do arquivo em potência de 2 (2,4,8,16,32,64,etc.), pois o processador trabalha com esses números, se você não usá-los o processador irá primeiro arredondar para um desses números e depois processá-lo, o que irá adicionar um passo extra, diminuindo a performance.  
- Isso vale para a imagem inteira, como para as sprites dentro da imagem (porque elas vão ser recortadas)
- Procure uma tabela no google imagens, é fácil de achar.  
- Não é necessário ser quadrado, pode ser retangular (64x32,16x128,etc.), desde que seja em potência de 2.  
  
**TAMANHO DA IMAGEM**  
- O tamanho da imagem também influencia no processamento, então quanto menor o tamanho, melhor.  
  
**IMAGENS TRANSPARENTES**  
- Imagens que possuem pelo menos 1 pixel transparente, são mais pesadas para renderizar.  
    
```
**SPRITE SHEET**  ATENÇÃO: Nos sites que eu vi falaram isso, mas quando falei com o Cherubim ele disse que não concorda, que é necessário fazer uns testes. 
- Se for uma sprite sheet, a ordem das sprites dentro da sprite sheet também influencia, as sprites mais usadas devem aparecer primeiro, e as menos usadas por ultimo. O processador vai cortar a imagem de cima pra baixo, da esquerda para a direita, então se as mais usadas estiverem na parte de baixo da sprite sheet o processador irá ter que escanear a imagem inteira até chegar na sprite a ser recortada. Se estiver no inicio, ele vai escanear até encontrar ela, ela está no inicio, boom, não precisa escanear o resto.  
```
  
**SALVANDO**  
- Na hora de salvar, como estamos usando pixel art, dê preferência a png-8, ele é muito mais leve, e não é um formato "lossy", o que significa que não há perda de qualidade (e sim, jpeg mesmo colocando em qualidade máxima sofre com perdas de qualidade).  
- Png-8 possui um limite de 256 cores (o alpha conta, então são 255 cores + o alpha caso esteja sendo usado [alpha é transparência]) o que não é um problema, pois estamos usando pixel art e é muito difícil de usar mais de 256 cores em uma sprite.  
- Para otimizar o tamanho e a qualidade vá em File>Save For Web, e use estas configurações:  
![a3ae2c13-b697-49dd-a212-bd0d5ecbd1fb](https://github.com/rrodrigosa/ChromGame/assets/30303296/5790878b-070f-49ee-a47e-223fc9a768ef)  
- Alterar o numero máximo de cores não influencia no tamanho se você estiver usando menos que o máximo. Exemplo: se você está usando 100 cores, colocar o máximo como 256, ou 128, não irá mudar o tamanho. O tamanho só será alterado se você colocar o máximo para ser menor que as 100 cores usadas, como 64, ou 32, isto irá tirar cores da imagem, fazendo-a ser menor. Então pode deixar no 256 mesmo que não tem problema. Pois queremos usar todas as cores que foram usadas na pixel art criada, se os artistas quisessem menos cores eles teriam feito uma escolha melhor na paleta de cores na hora da criação da sprite.  
- "Web Snap" TEM QUE ESTAR EM 0%, caso contrário a imagem terá suas cores arredondadas para cores de Web. Somente browsers super antigos não suportam todo o espectro do sRGB, os atuais suportam tranquilo. Então essa função só servirá para tornar a imagem feia e com perda de cores.  
- Deixar a caixa "Interlaced" desmarcada, ou seja, deixá-la em Progressive.  
- Marque a caixa "Convert to sRGB" para garantir que a imagem estará em sRGB. Isso é importante pois os monitores do povão são sRGB, apenas profissionais usam monitores com um espectro de cores maior que o sRGB (adobeRGB por exemplo), e além do sRGB ser mais leve, não estamos fazendo o jogo para apenas 1% da população. E também caso seu photoshop tenha alguma configuração, isso já irá garantir que estará em sRGB. Outro ponto importante sobre isso é caso você passe a imagem para outra pessoa trabalhar, se você marcar ela como sendo sRGB a segunda pessoa irá saber em qual formato trabalhar com a imagem.  
- "MetaData" deverá ser "None", para diminuir o tamanho do arquivo e para remover informações do arquivo, como com qual programa foi feito, qual computador, etc. (Eu ainda preciso ver sobre copyright, se para manter uma assinatura na imagem se seria interessante deixá-la nas MetaData).  
- "Quality" para pixel art deverá ser "Nearest Neighbor", pois está é a unica opção que não causa antialiasing quando a imagem é transformada ou rotacionada.  
- As opções de dither são opcionais, isto só irá fazer um dither de transparência (sem pixels meio transparentes, será feito um dither entre pixels coloridos e pixels de alpha 0 [transparência maxima]), ou de cor (caso tenha algum degradê suave, oq ue não teremos pois estamos fazendo pixel art).  
  
**GIFS**  
- Estamos usando gifs no lugar de spritesheets para fazer as animações. é mais facil de trabalhar pois o gamemaker ja se encarrega de transformar gifs em animações.  
- Os gifs são mais pesados do que uma sprite sheet bonitinha em png-8. E não sei como o gamemaker trabalha por trás das cortinas com gifs, então não sei o quão ideal para a performance os gifs são em relação aos png-8, mas não deve causar uma difirença muito grande, então não tem problema usar gifs para as animações.  
- As configurações de gif são essas:  
![80eeae5244b8ebc29cd29db162c9fce0](https://github.com/rrodrigosa/ChromGame/assets/30303296/3fae2fd1-800e-49e3-8dfc-2977ca09e1cc)  

- É necessário deixar a opção "Lossy" em 0% para não houver perda de qualidade. O resto é idêntico ao png-8.  