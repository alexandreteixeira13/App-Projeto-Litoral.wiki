Para começar o desenvolvimento, utilizamos o comando a baixo na barra de comandos (a qual é acessada através do comando ctrl + shift + p)

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/285b3df2-62a9-4462-ab8d-8a294ee822f6)

Após isso, selecionamos "Empty Application"

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/db31b226-8825-4ee7-a579-e13c7b199a45)


# Main.dart


Em seguida, na pagina "Main.dart" é primeiro importado as dependências que serão necessárias na pagina

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/bc46e988-33fb-4376-bc62-2e0a93f31618)

Após isso buildamos o app como stateful:

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/60f0c7fd-b126-4d62-9b3e-62ecc609c6ce)

com isso construímos a NavBar e a app bar:

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/dc820fea-dc1d-407a-960a-7443aeda281c)

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/2d486703-2a76-4a36-a5da-b42d9b994753)


Neste app, o "body" puxa um indexedStack que puxa o index dos botoes da NavigationBar e com isso constroi o body com a classe que é indicada:

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/b5b01d46-1062-46e8-965a-344678901088)




# Home.dart

Nessa tela, iremos criar a classe "HomePage" com stateful e inicar a construção da tela que será invocada no 'body' da MainApp. Nessa parte também, criamos as variaveis 'altura' e 'largura' que pegam o tamanho da tela do dispositivo em que a aplicação esta sendo executada

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/29f805af-24a0-4ebd-9380-ef886dc1288b)

Então, retornamos um singleChildScrollView para que seja possivel scrollar a tela para baixo caso os itens não caibam no tamanho base. Dentro desse singlechildscrollview, nos colocamos de fato o que terá na tela homepage, como por exemplo, as imagens com as cidades do protótipo e o nível de risco:

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/19985f93-062a-4001-ad08-8d6fd320a0a5)

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/649007bc-0601-441b-b793-065d904a0c3b)

(o processo acima se repete para as 3 imagens que existem nessa tela)

## Alterações

nesta parte, houve mudanças em relação ao protótipo, como por exemplo, a não utilização do widget 'Stack' para colocar o texto por cima da imagem, neste caso usamos apenas um container que tem um texto no centro dele a imagem dentro de uma BoxDecoration.

Outra adição/alteração, foi na declaração do nível de risco, onde agora é utilizado um Row dentro de um Container para o texto consiga ter as duas cores como indicado no protótipo e para que fique alinhado com a imagem acima


# Map.dart

Nessa tela, iremos criar a classe "MapPage" com stateful e assim como na Home.dart, ela irá inicar a construção da tela que será invocada no 'body' da MainApp. Nessa parte também, criamos as variaveis 'altura' e 'largura' que pegam o tamanho da tela do dispositivo em que a aplicação esta sendo executada:

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/f6d795a4-b432-49ad-951a-47c445784f27)

Em seguida iremos criar um SingleChildScrollView para que possa ser scrollado caso o tamanho dos elementos acabe sendo maior que o tamanho da tela do celular. Dentro desse SingleChildScrollView é feito um Text com o titulo, um container com outro Text dentro e por fim, um ultimo container com bordas que dentro dele possui a imagem do mapa com as principais áreas risco:

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/8210c1bd-60d6-490a-ac15-87151d463439)

## Alterações:

Nessa tela apenas o mapa de risco foi alterado, colocando um que tenha maior facilidade de se identificar as áreas de risco.


# Signs.dart

Tela não solicitada, sendo colocada nela apenas um Text, que está escrito "EM PRODUÇÃO"

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/5d7cefe9-b91c-4169-8f69-e99625208359)


# Care.dart

Tela não solicitada, sendo colocada nela apenas um Text, que está escrito "EM PRODUÇÃO"

![image](https://github.com/alexandreteixeira13/App-Projeto-Litoral/assets/131816895/41a1878e-e9f4-4f28-913f-0af730aa4488)

# Links:

[Telas do aplicativo e caminho de navegação - produto minimo](https://github.com/alexandreteixeira13/App-Projeto-Litoral/wiki/Telas-do-aplicativo-e-caminho-de-navegação-‐-produto-minimo)
