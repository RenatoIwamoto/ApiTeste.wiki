Script para criação do banco:

CREATE DATABASE TesteApi
GO

CREATE TABLE Categoria(

	IdCategoria INT PRIMARY KEY IDENTITY,

	NomeCategoria VARCHAR(100) NOT NULL,

	DataCriacao DATETIME

)

GO

CREATE TABLE Produto(

	IdProduto INT PRIMARY KEY IDENTITY,

	NomeProduto VARCHAR(100) NOT NULL,

	DataCadastro DATETIME,

	Quantidade INT NOT NULL,

	IdCategoria INT NOT NULL,

)

GO


ALTER TABLE Produto ADD CONSTRAINT FK_Categoria_Produto

FOREIGN KEY (IdCategoria) REFERENCES Categoria(IdCategoria)

GO



--------------------------------------------------------------------

Para rodar o projeto, abra o Visual Studio Community

Clique com o botão direito na solução (ApiTeste)

Clique em propriedades

Na caixa que se abrirá, selecione o radio Button "Vários projetos de inicialização"

Selecione a Ação "INICIAR" para ambos os projetos (ApiTeste e WebApplicationTeste)

Clique em OK.

Em seguida, clique com o botão direito em cima do projeto "WebApplicationTeste" e selecione a opção "Definir como projeto de inicialização".

Após isso, rode o projeto, apertando F5 ou clicando em Iniciar.

O banco de dado foi mapeado com o ORM Entity Core. Certifique-se de tê-lo instalado na máquina.

Caso dê algum erro de execução, basta limpar a solução, dar um rebuild na mesma e rodar novamente.
