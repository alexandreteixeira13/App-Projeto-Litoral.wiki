 Função dos widgets apresentados na [página de telas do APP ](https://github.com/alexandreteixeira13/App-Projeto-Litoral/wiki/Telas-do-aplicativo)

## Text:

 * Função: Exibe um texto formatado

* Parametros:

Data: string a ser exibida

Style: estilo do texto

Textalign: alinhamento do texto

Maxlines: número maximo de linhas

* Exemplo:

`Text(
  'App GIT!',
  style: TextStyle(
    color: Colors.blue,
    fontSize: 20.0
  ),
)`

## Image:

 * Função: Exibe uma imagem

* Parametros:

Image: objeto do tipo imageprovider
Fit: como a imagem se ajusta ao espaço disponivel

* Exemplo:

`Image(
image:networkimage('https://www.infraestruturameioambiente.sp.gov.br/wp-content/uploads/sites/233/2018/05/Mapa_Risco_Erosao_Costeira-2017.jpg'),
fit: boxfit.cover,
)`

## Icon:

 * Função: Material de decoração

* Parametros:

icon: icon a ser exibido

color: cor do icone

* Exemplo:

`icon(
icon.star,
color:colors:red,)`


## Appbar:

 * Função: Um container que carrega conteudo no topo da tela

* Parametros:

Title: primeiro widget apresentado na appbar


* Exemplo:

`appbar(
Title: text('Appbar'),
)`

## Container:

 * Função: Contém outros widgets

* Parametros:

Child: widget a ser contindo

Color: cor de fundo

Padding: Espaço interno

Margin: Espaço externo

Decoration: Bordas, sombras e outros efeitos

* Exemplo:

`Container(
  child: Text('Exemplo de Container'),
  color: Colors.amber,
  padding: Const EdgeInsets.all(10),
  margin: Const EdgeInsets.only(top: 15),
  decoration: BoxDecoration(
    borderRadius: BorderRadius.circular(10),
  ),
)`

## Navigation bar:

 * Função: Widget usado para criar uma barra de navegação na parte inferior da tela

* Parametros:

onDestinationSelected: Função chamada quando o usuário seleciona um item da barra de navegação.

destinations: lista de destinations (normalmente NavigationDestination) que define os itens dessa NavigationBar


* Exemplo:

`NavigationBar(
        onDestinationSelected: (int index) {
          setState(() {
            currentPageIndex = index;
          });
        },
        destinations: const <Widget>[
          NavigationDestination(
            icon: Icon(Icons.home_outlined),
            label: 'Home',
          ),
         ],
        )`

## Stack:

 * Função: é utilizado para posicionar e sobrepor elementos na interface do usuário com flexibilidade e precisão.

* Parametros:

children: lista obrigatiria de widgets que serão posicionados dentro do Stack. A ordem dos widgets na lista define a ordem de sobreposição, com o primeiro widget na lista ficando na base e o último no topo.

fit: como os Widgets filhos devem se adaptar ao espaço disponivel.

* Exemplo:

`Stack(
  children: <Widget>[
    Container(
      width: 100,
      height: 100,
      color: Colors.red,
    ),
    const Text('APP GIT'),
  ]
 )`

## Scaffold:

 * Função: Estrutura basica para a tela do aplicativo

* Parametros:

body: Conteúdo da tela.

* Exemplo:

`scaffold(
appbar: appbar(title: text('appbar')),
body: center(
             child: const Text('conteudos da tela'),
),
)`