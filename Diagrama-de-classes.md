
![image](https://github.com/user-attachments/assets/eab7078f-44f5-4260-a068-dbb6c97c5bde)

Em nosso aplicativo, retratamos tendências de moda, marcas e seus fundadores, artistas/designers e suas peças. Após nossa análise, fizemos um diagrama com 3 classes: Peças, Marca e Artista.

## Classe Peças com seus atributos e métodos: 
* nomePeca: string para receber o nome das peças; 
* tendencia: boolean para verificar se a peça é uma tendência ou não; 
* tipo: string para receber o tipo de peça, ex: calça, tênis, camisa e etc; 
* imagem: string que recebe o asset da imagem da peça;
* artista: atributo para associar uma peça ao artista que criou ela;
* marca: atributo para associar uma peça a marca que fabricou ela;
* getDescricao() para abrir a descrição da peça.

## Classe Artista com seus atributos e métodos:
* nomeArtista: string para receber o nome do artista;
* dataNasc: date para receber a data de nascimento do artista;
* biografia: string que recebe a biografia do artista;
* imagem: string que recebe o asset da imagem do artista;
* listarPecas() método para listar as peças criadas pelo artista.

## Classe Marca com seus atributos e métodos:
* nomeMarca: string que recebe o nome da marca;
* imagem: string que recebe o asset da imagem da marca;
* fundador: atributo que remete a classe Artista;
* getFundador() para mostrar o fundador da marca;
* listarPecas() método para listar as peças fabricadas pela marca.

## Relacionamentos e Cardinalidade:

* Relacionamento Artista-Pecas: É um relacionamento de agrecação, pois Pecas é uma classe independente que pode existir sem o Artista.
* Relacionamento Marca-Pecas: É um relacionamento de agrecação, pois Pecas é uma classe independente que pode existir sem a Marca.
* Cardinalidade Artista-Pecas e Pecas-Artista: Um Artista pode ter várias Pecas, porém uma peca tem somente um Artista.
* Cardinalidade Marca-Pecas e Pecas-Marca: Uma Marca pode ter várias Pecas, porém uma peca tem somente uma marca.

