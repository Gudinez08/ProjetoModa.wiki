
![diagrama classe 2](https://github.com/user-attachments/assets/82cd6404-9bfd-44fd-b192-2d8d669c01cd)

Em nosso aplicativo, retratamos tendências de moda, marcas e seus fundadores, artistas/designers e suas peças. Após nossa análise, fizemos um diagrama com 3 classes: Peças, Marca e Artista.

## Classe Peças com seus atributos e métodos: 
* nomePeca: string para receber o nome das peças; 
* tendencia: boolean para verificar se a peça é uma tendência ou não; 
* tipo: string para receber o tipo de peça, ex: calça, tênis, camisa e etc; 
* imagem: string que recebe o asset da imagem da peça
* getDescricao() para abrir a descrição da peça
* getArtista() para mostrar o artista que fez a peça
* getMarca() para mostrar a marca que fez

## Classe Artista com seus atributos e métodos:
* nomeArtista: string para receber o nome do artista;
* dataNasc: date para receber a data de nascimento do artista;
* biografia: string que recebe a biografia do artista;
* imagem: string que recebe o asset da imagem do artista
* getDescricao() para abrir a descrição do artista
* getPecas() para mostrar as peças do artista

## Classe Marca com seus atributos e métodos:
* nomeMarca: string que recebe o nome da marca
* imagem: string que recebe o asset da imagem da marca
* fundador: atributo que remete a classe Artista
* getDescricao() para abrir a descrição da marca
* getFundador() para mostrar o fundador da marca

## Relacionamentos e Cardinalidade:

* Relacionamento Marca-Peça: É um relacionamento de dependência, pois a Marca depende da Peça.
* Relacionamento Artista-Peça: É um relacionamento de dependência, pois o Artista depende da Peça.
* Cardinalidade Marca-Peça e Peça-Marca: É 1 pra N e 1 pra N, pois uma marca pode ter várias peças e várias peças podem ter uma marca.
* Cardinalidade Artista-Peça e Peça-Artista: 1 pra N e 1 pra 1, pois um artista pode ter várias peças e várias peças só podem ter um artista.

