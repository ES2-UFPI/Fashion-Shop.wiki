## Ferramentas Necessárias
### Visual Studio Code (IDE)
<img src="https://code.visualstudio.com/assets/docs/getstarted/tips-and-tricks/getstarted_page.png" width="700"><br>
- O Visual Studio Code é um editor de código-fonte criado pela Microsoft, incluindo vários recursos que facilitam o processo de desenvolvimento.  
O VScode pode ser baixado [neste link](https://code.visualstudio.com/)

### Node.js
<img src="https://nodejs.org/static/images/logo.svg" width="300"><br>
- O Node.js é um ambiente de execução Javascript _server-side_. Com ele é possível criar e executar aplicações Javascript sem dependendência de um _browser_.
- O Node.js pode ser instalado em Windows, Linux ou Mac através [desse tutorial](https://www.treinaweb.com.br/blog/instalacao-do-node-js-windows-mac-e-linux/#:~:text=js%20em%20Windows%2C%20Mac%20e,baixar%20(LTS%20e%20Current).)  

### Insomnia
<img src="https://cms-react-testing.cdn.prismic.io/cms-react-testing/a4d48577-1b35-408c-b79c-5fab4a61a5bf_collection-sidebar-small.svg" width="400"><br>
- O Insomnia é uma ferramenta muito útil para os testes das rotas desenvolvidas na construção da API rest (GET, POST, PUT, DELETE, etc.), e pode ser baixada seguindo [este tutorial](https://blog.cod3r.com.br/testes-de-api-rest-com-o-insomnia/)


## React
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a7/React-icon.svg/2300px-React-icon.svg.png" width="300"><br>

### Visão Geral
* React é uma biblioteca javascript para a construção de interface de usuário.
* É baseada em componentes. 
### Componentes
Componentes em React são classes ou funções javascript. Eles aceitam entradas arbitrárias (chamadas “props”) e retornam elementos React que descrevem o que deve aparecer na tela. Componentes permitem você dividir a UI em partes independentes, reutilizáveis e pensar em cada parte isoladamente. Por exemplo, um botão, um header, um footer, uma lista, o item da lista, todos esses podem ser componentes a atuarem de forma isolada um do outro.
https://drive.google.com/file/d/1NMdsoSWQsxbm40ApWuIrZxTYvKOunIMh/view
#### JSX
JSX é uma extensão de sintaxe para JavaScript. Possui grande parte da sintaxe do HTML, como div, h1, spam, no entanto difere em muitos fatores.Por exemplo, para nomear um elemento como sendo uma classe, no HTML apenas acrescenta-se o atributo _class_, já no JSX a sistaxe é _className_. Os criadores do React recomendam usar JSX com o React para descrever como a UI deve parecer.

Exemplo de componente utilizando JSX.

![image](https://user-images.githubusercontent.com/35118969/159290741-afeba009-bf56-478a-9950-43476308b679.png)

### Estados
Cada componente React pode ter um estado. Isso significa que ...

#### Exemplo de estados no React
Hooks são uma adição relativamente recente ao React, que nos permite ter acesso a vários recursos da biblioteca sem necessidade de escrevermos classes.
Um dos hooks mais utilizados no React chama-se useState, que é destinado a manipular estados na nossa aplicação dinamicamente. Ilustraremos a utilização do useState no exemplo a seguir.

![exemplo inicial](https://user-images.githubusercontent.com/32960040/159264358-3b78c2a4-66ab-433e-8896-d6b32480ffc7.JPG)  

A função **useState** retorna um array de dois valores, sendo o primeiro a variável, e o segundo a função responsável pela alteração da mesma. Também configuramos o valor inicial de counter como 0 (zero).
Além disso, temos dois botões que, ao serem clicados, aumentam ou diminuem o valor de counter em 1 (um), através das funções **handlePlus** e **handleMinus**, respectivamente.
Porém, essa ainda não é a melhor abordagem. Demonstraremos através da função **setTimeout**, que executa o trecho de código definido após um tempo determinado.

![setTimeout](https://user-images.githubusercontent.com/32960040/159265173-b4b45a54-84c6-4538-a74f-8574cc587c3f.JPG)

Nesse exemplo, o valor de **counter** é acrescido de um dois segundos após o clique. Se clicarmos mais de uma vez no botão antes dos dois segundos decorridos, a variável **counter** será acrescida apenas de um, e não da quantidade de cliques que fizemos.
Isso acontece porque nesse exemplo, o novo estado sempre depende do estado anterior. Logo, precisamos fazer uma correção para que execute perfeitamente. A alteração está exibida a seguir.
 
![Abordagem correta](https://user-images.githubusercontent.com/32960040/159265643-8193cbf0-9a6a-4bcf-8caa-d720a17ad1cc.JPG)

Nessa abordagem, enviamos uma função como parâmetro de **setCounter**, que recebe o estado prévio, e assim pode modificá-lo sem problemas. Executando o código, agora podemos ver que o problema anterior foi resolvido.

Este tutorial também pode ser visto em vídeo: [Exemplo de useState em ReactJS](https://youtu.be/XzjjSK7Ycwo)

## Express
<img src="https://upload.wikimedia.org/wikipedia/commons/6/64/Expressjs.png" width="500"><br>
- O express é um framerork para Node.js que facilita a criação de APIs.
- Criamos um tutorial explicando seu uso junto a outras ferramentas: [Criando um middleware para explicar sobre express, axios e json-server](https://youtu.be/nidAKmBTiwc)

## MongoDB
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/MongoDB_Logo.svg/1024px-MongoDB_Logo.svg.png" width="500"><br>

## Firebase
<img src="https://seeklogo.com/images/F/firebase-logo-402F407EE0-seeklogo.com.png" width="150"><br>

- O Firebase é um serviço de backend as a service (BaaS) e fornece desde banco de dados a host de páginas. 
- Para instalar e consumir seus serviços, seguir o tutorial a seguir: [Como usar o Firebase com nodejs](https://youtu.be/YbuzLCOZrDg)

## Stripe
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/ba/Stripe_Logo%2C_revised_2016.svg/2560px-Stripe_Logo%2C_revised_2016.svg.png" width=300><br>

- Para o processamento das transações financeiras realizadas na aplicação, utilizaremos a API do Stripe, cujos serviços são bastante utilizados por diversas startups e grandes corporações em todo o mundo.

### Utilizando o Stripe
- Antes de tudo, é necessário o cadastro no site, que pode ser feito [aqui](https://dashboard.stripe.com/register), além da confirmação do cadastro pelo endereço de email informado.  
- Após criada a conta, clique na opção **ignorar por enquanto**, como destacado na imagem a seguir.

![ignorar por enquanto](https://user-images.githubusercontent.com/32960040/159140377-baae75e1-6166-4369-a1e7-9a7438470bf6.JPG)

- A seguir, clique na opção **desenvolvedores**, e em seguida, na opção **chaves da API**, na barra lateral.  

![chaves da API](https://user-images.githubusercontent.com/32960040/159140386-bcf20d74-2d4d-45eb-9c49-e97fa9b9e679.JPG)

- As duas chaves (publicável e secreta) serão as utilizadas na aplicação, no front-end e back-end, respectivamente.
