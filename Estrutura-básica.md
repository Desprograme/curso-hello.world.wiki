## 10 – Estrutura básica 

A gente encontra uma estrutura básica em muitos sites na internet. Porém quando é novato mal sabemos o que é HTML quem dirá que existe uma estrutura a seguir.
Copie e cole o código a seguir dentro do bloco de notas. Ainda não terá um site, mas já tens o primeiro caminho.

<html>

<head>

<title></title>
 
</head>

<body></body>

</html>

O elemento HTML

É a raiz do documento. Todos os outros elementos de um site fica entre suas tags.

**O elemento HEAD**

É onde se encontra informações importantes sobre o documento como scripts, estilos e metas informações. Estes dados são interpretados pelos navegadores e motores e busca como o Google. Essas informações não são vistas no site, porém e de fundamental importância para funcionamento do site.

Todos os elementos que pertencem a HEAD ficam entre as tags.

**O elemento TITLE**

Serve para definir um título para o documento HTML. Você consegue ver o título na barra e abas situadas no topo dos navegadores. O elemento TITLE fica sempre entre as tags. Esse comportamento define que HEAD é o elemento pai ou ancestral e TITLE o elemento filho ou descendentes. Em relação ao elemento HTML tanto HEAD, como TITLE são descendentes.
Para inserir o título basta colocar um texto que reflita o conteúdo da página entre as tags de TITLE.

 Exemplo:

<title> Aqui colocamos um título para página </title>

**O elemento BODY**

É um dos mais importantes do HTML. Ele é responsável pelo corpo do site, local este onde abriga todos os conteúdos, textos, links, imagens, vídeos. Enfim, tudo que vemos em um site.
Então já dá para imaginar que a maioria dos elementos HTML existentes ficam entre as tags.
Pronto. Estrutura inicial básica de HTML apresentada.
11 – Que você não precisa estar online para visualizar sua primeira página
Estamos acostumados a ver páginas em endereços que é comum esta dúvida quando estamos em nosso primeiro contato com a linguagem. Como poderemos ver o que acabamos de criar?

Simples Galuchos. Copie a estrutura básica apresentada no código anterior e cole dentro do bloco de notas. Coloque um texto qualquer entre a as tags de abertura e fechamento do elemento BODY. Depois salve em algum lugar do seu computador seguindo estas pequenas etapas:

Vá a no menu arquivo e depois sem Salvar como;
Abrirá um caixa onde com o campo você colocará um nome qualquer para o arquivo. Após colocar o nome não se esqueça de nunca de colocar a extensão .html;
Ficará algo do tipo: nome-qualquer.html;
Antes de clicar no botão salvar, vá ao campo tipo que fica abaixo do campo onde você colocou o nome, e escolha a opção Todos os arquivos;
Logo em seguida, vá ao campo mais abaixo de codificação e escolha a opção UTF-8;
Agora sim você pode clicar no botão Salvar;
Para encerrar vá ao local que você salvou o arquivo, abra-o e veja o resultado.

## 12 – Que eu deveria organizar meu código

Pode apostar. Isso é muito útil! Facilita a vida de quem vai fazer à manutenção do código porque podemos encontrar os elementos mais rapidamente e entender a hierarquia deles.

Você pode usar duas formas para organizar:

A primeira é a Indentação. Que é o recuo de uma linha de código em relação a sua margem do editor. Se você reparar no tópico anterior o código está grudado com a margem. Com auxílio da tecla “tabs” do seu teclado você pode efetuar recuos que mostra a hierarquia dos elementos (nota: alguns editores e serviços onlines tem opções e plugins que otimizam essa ação).

Veja o código agora com indentação.

<html>
	<head>

	<title></title>

	</head>

	<body>

	</body>

</html>


Lógico que você encontrará sites com “códigos fonte comprimidos”. Muitas vezes é proposital para melhorar o tempo de carregamento do site. Mas isso é assunto para ouro artigo.

A segunda forma é explicar o que você fez através de comentários “”. Indicado quando seu código e imenso. Fique tranquilo que os comentários não aparecem nos navegadores modernos.

Veja a sintaxe:

<!--Aqui dentro vai o comentário-->

E você não precisa usar somente uma delas. O ideal é que você as duas formas juntas.

## 13 – Quais os elementos HTML mais básicos para um iniciante usar dentro do corpo do site

Quando a gente está aprendendo fica louco para ver logo como ficará uma página comum feita por nós, porém a estrutura básica só mostra uma página em branco.

Então é bom conhecer os elementos comuns amplamente usados já que é complicado entender e decorar os mais de 100 elementos existentes.

Você já conheceu o parágrafo <p></p>. Seguem outros elementos muitos usados para você treinar:


Cabeçalhos:

São indicados para inserir títulos e subtítulos no corpo do site. Veja as tags abaixo:

<h1></h1>

<h2></h2>

<h3></h3>

<h4></h4>

<h5></h5>

<h6></h6>


Eles possuem uma hierarquia de importância sendo o elemento H1 usado para os títulos mais importantes e o H6 para os menos importantes. Veja exemplo:

<body>

	<h1>Eu sou o titulo mais importante da página</h1>

	 <h2>Depois de H1 eu tenho mais importância entre os cabeçalhos</h2>

</body>

É indicado usar o H1 apenas uma vez em cada página. Os outros podem ser repetidos conforme necessidade. Os elementos H4, H5 E H6 geralmente são pouco usados em relação aos outros. O uso depende, é lógico, da necessidade do projeto.

Quebras de linha:

O nome já diz tudo. Ele efetua uma quebra de linha no documento. Porém não é indicado como estilização de página com espaços. O CSS* é responsável por isso. Sua sintaxe é simplesmente <br/>.

Ele pode ser usado em descrição de um endereço ou até poemas.

 Veja um exemplo:

<p>Avenida Paulista, 1578 - Cerqueira César<br/>
São Paulo - SP<br/>
CEP: 01310-200</p>

Blocos

Blocos montados com o elemento DIV são úteis para delimitar blocos que não tem valor semântico. É muito utilizado para estrutura layouts em conjunto com propriedades do CSS*.

<div></div>

Ênfase
É utilizado quando você quer dar ênfase a um trecho de um texto. Isso faz com que ele mostre ao navegador e aos buscadores que aquele trecho é importante. Ele fica com aspecto negrito quando aplicado, apesar de não ser sua função semântica.

<strong></strong>
Links
Qual é uma das primeiras coisas que uma pessoa faz quando vê a primeira página web na vida? Resposta: Ela quer clicar!! É fato!

Quando criamos nossa primeira página queremos que ela nos leve para outros lugares na web ao clicar nos links. Então, vamos para as estrutura básica:

<a href="http://www.desprograme.com.br/">Um link para  página do Desprograme</a>
Para entender melhor vamos quebrar em partes.
Primeiro as tags de abertura e fechamento: <a></a>;
Segundo você insere o atributo href=””: < href=””></a>;
Terceiro você coloca a url da página que quer “linkar” entre as aspas de href: http://www.desprograme.com.br; 
E para encerrar entre as tags você coloca o texto do link. No caso: Um link para outra página do Desprograme.


Uma observação importante: Quando a página de destina pertencer a mesmo domínio do seu site não é necessário colocar o endereço completo e sim endereços relativos. 

Veja como fica o endereço anterior usado em href:
Este é o domínio do Desprograme: http://www.desprograme.com.br/. Portanto ao linkar para uma página interna deste domínio colocamos somente a parte após o domínio e a barra “/”. 

Veja no código abaixo:

<a href="desprograme.com/hello-world/">Um link para outra página do Desprograme</a>


