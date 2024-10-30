# Abaixo segue a descrição dos widgets apresentados no projeto, cada um possui um número que será usado na descrição das telas:

***

### 1 – Text
Usado para exibir texto na interface do usuário. Ele aparece em quase todos os elementos, um widget de grande importância para o app.

Principais parâmetros:
* data: Texto a ser exibido.
* style: Define o estilo do texto (fonte, cor, tamanho).

***


### 2 – Image
Utilizado para exibir imagens na interface do usuário, esse widget é essencial para conteúdos visuais, como fotos, ícones e logotipos. A partir dele temos uma maneira simples e eficaz de adicionar esses elementos.

Principais parâmetros:
* image: Um objeto do tipo ImageProvider que define a imagem a ser exibida.
* fit: Define como a imagem se adapta ao tamanho do container (cobertura, repetição, etc).


***


### 3 – AppBar
AppBar é uma barra personalizável que permite a exibição de um título, ícones de ação e menus de navegação. Será usado no Scaffold para exibir uma barra de navegação na parte superior da tela.

Principais parâmetros:
* title: Exibe o título do AppBar. Geralmente widget Text, para o texto do título.
* actions: Adiciona uma lista de widgets (ícones ou botões) à direita do AppBar. Dá a possibilidade de adicionar ícones de ação, como busca e notificações.


***


### 4 – IconButton
Exibe um ícone clicável, usado para abrir um menu no app. Ele pode ser personalizado em termos de ícone e comportamento ao tocar. Aparecerá no canto direito da AppBar, contendo um ícone de menu, dando acesso à várias seções do app.

Principais parâmetros:
* icon: Define o ícone que vai ser exibido no botão.
* onPressed: Função executada quando o botão é pressionado.


***


### 5 – TextButton
Botão que exibe um texto e pode ser utilizado para executar ações ao ser pressionado. Melhor opção para botões que não precisam de um estilo elevado como o ElevatedButton. No app, ele será usado abaixo de imagens e em lugares específicos, redirecionando para o lugar desejado.

Principais parâmetros:
* onPressed: Função que é chamada quando o botão é pressionado. Se for definida como null, o botão fica desabilitado.
* child: O widget filho, provavelmente um Text, que vai ser exibido dentro do botão.


***


### 6 – GestureDetector
Detecta gestos de toque, permitindo que você adicione interatividade a qualquer widget dentro dele. No caso do app, ele deixará as imagens clicáveis, permitindo tanto o usuário ser levado para nossas redes sociais, quanto as imagens dos itens serem clicáveis. 

Principais parâmetros:
* onTap: Função chamada quando o widget é tocado.
* child: O widget filho que ficará dentro do GestureDetector.


***

### 7 - Container
Um container que organiza outros widgets, permitindo alterar dimensões e decorações.
