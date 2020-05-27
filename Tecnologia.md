# Vue.Js

O Vue.Js foi uma ferramenta escolhida pela equipe por ser fácil de ser implementada e bem ágil no desenvolvimento, pois ela não precisa de muita burocracia, e utilizando o Vue CLI tornou o projeto ainda mais fácil e avançado.

Caso tenha interesse sobre este framework, acesse [sua documentação](https://vuejs.org/v2/guide/).

## Estrutura de pastas

Nós utilizamos a base que o Vue CLI nos oferece, mas com algumas melhorias que decidimos implementar.

```
- .circleci
- public
- src
  | - assets
  | - components
  | - helpers
  | - router
  | - scss
  | - sercices
  | - store
  | - views
```

- **.circleci**: Esta pasta é responsável pelo CI do projeto, que será melhor explicado na parte de [DevOps](https://github.com/antena-dream-team/AntenasClient/wiki/DevOps#circleci).

- **public**: É onde fica a base do projeto, o *index.html*, porém, não é nesta pasta onde fica o conteúdo do site em si, neste diretório é apenas onde fica a base para o Vue CLI, na hora de buildar o projeto, pegue e junte ao conteúdo.

- **src**: Neste diretório é onde fica todo o conteúdo do site em si.

- **src/assets**: Todos os arquivos estáticos (imagens, fontes, ...) se encontram neste diretório.

- **src/components**: Todos os componentes Vue do projeto ficam localizados neste diretório. Esta é uma das pastas que precisam de uma atenção maior, por isso será desenvolvida em breve na parte de [Components](https://github.com/antena-dream-team/AntenasClient/wiki/Tecnologia#components).

- **src/helpers**: Neste pasta é localizado algumas funcionalidades globais que ajudam no desenvolvimento e no funcionamento da plataforma.

- **src/router**: É onde é feita a configuração de rotas do projeto.

- **src/scss**: Neste diretório é onde é localizado os estilos globais do projeto, ou seja, reset css, variáveis do sass, entre outros. Será explicado mais em outra parte da Wiki [o que é o Sass e como ele é aplicado no projeto](https://github.com/antena-dream-team/AntenasClient/wiki/Tecnologia#scss).

- **src/services**: Este é outro diretório importante do projeto, onde ficam as integrações com o back-end, e ele será desenvolvido na parte de [Services](https://github.com/antena-dream-team/AntenasClient/wiki/Tecnologia#services).

- **src/store**: Neste diretório é onde ficam as stores e mutations utilizados pelo VueX. Para saber mais sobre VueX, [acesse sua documentação](https://vuex.vuejs.org/guide/).

- **src/views**: Nesta pasta é onde esta localizado as páginas do projeto, e será explicado melhor na parte de [Views](https://github.com/antena-dream-team/AntenasClient/wiki/Tecnologia#views)

## Views

Neste projeto há apenas 2 páginas em toda a plataforma, a *Landing*, que é a landing page do site (primeira página que um usuário vai ver quando acessar o site) e a a *Home*, página que o usuário cairá quando fazer log-in.

A *Landing* será sempre a mesma, uma página para o usuário fazer log-in, mas a *Home* é dinâmica e muda de acordo com o usuário logado; Por exemplo: Se o usuário for um professor, ela será exibida com todas as funcionalidades e layout necessário para um professor, se o usuário for um aluno, a mesma tela se adapta para que o uso seja focado no aluno, etc.

A *Home* foi feita desta maneira pois os componentes de todos os tipos de usuário são muito semelhantes, e pensando em arquitetura, era melhor fazer variações destes componentes do que duplicar o codigo e mudar um pouco de cada um.

## Components

Os componentes do projeto foram divididos em grupos que fizessem sentido com seu contexto, como *Forms* (componentes de formulários), *Logo* (todos relacionados a logo), *Project* e *Toolbar*.

Todos seguem os mesmos padrões sugeridos pela documentação do Vue, cada um em um arquivo .vue e contendo 3 tags dentro deles, *template* (responsável pela estrutura HTML do componente), *script* (responsável pela lógica do Javascript) e *style* (responsável pela estilização do componente).

## Services

Todos os arquivos de *Services* seguem o padrão de ser um modulo que exporta uma série de funções que se responsabilizam pelo acesso à api e pelo retorno do dado prometido através de uma *Promise*.

Por exemplo, no arquivo *UserServices.js* existe um método chamado *getUserInfo*, que recebe um token como parâmetro e retorna as informações básicas de um usuário em específico através de uma *Promise*.

## Scss

Foi escolhido o uso de *Sass* nesse projeto, com a sintasse *Scss*, pois ele é um pré-compilador *CSS* que torna o desenvolvimento do estilo menos verboso e mais eficiente, com a adição de variáveis e funções, que com as novas atualizações do CSS até existem mas não são suportadas por navegadores antigos.

Para saber mais sobre Sass, [visite o site e a documentação deles](https://sass-lang.com/).

## Node.Js e arquivos de suporte

No projeto é notável a existencia do arquivo *package.json*, que é um arquivo que lista as dependencias que uma aplicação node possui, isto é porque o Vue CLI precisa do Node para funcionar. No final, quando o projeto é buildado, o site se torna um site estático comum, sem a necessidade deste framework de back-end, mas enquanto o desenvolvedor está trabalhando no Antenas, é necessário a presença do Node para compilar, minimizar e fazer todo o trabalho de automatização necessário.

Junto ao *package.json* é possível ver também outros arquivos na raiz como:

- **.browserslistrc**: Responsável por listar a partir de quais versões de browsers que o projeto dará suporte.

- **.env**: Responsável por configurar as variáveis de ambiente utilizadas no build.

- **.gitignore**: Uma instrução para o Git informando quais arquivos devem ser ignorados.

- **babel.config.js**: Este arquivo possui uma série de instruções para o *Babel*, modulo do node, sobre como ele deve pegar o javascript moderno que foi escrito para o desenvolvedor e transpilar para um javascript mais acessível e compativel com navegadores antigos.

- **vue.config.js**: Reponsável por configurações globais do Vue como adição de estilos globais no projeto.

## Scripts

Para o desenvolvimento do projeto é sempre necessário que o terminal do computador esteja aberto, pois nele é rodado diversos scripts necessários para trabalhar no antenas, como:

- `npm install`: Script nativo do Node que instala todas as dependencias listadas no arquivo package.json e as coloca numa pasta chamada node_modules, que pode ser ignorada. É necessário rodar este comando sempre que o projeto é clonado e sempre que é adicionada uma nova dependencia no arquivo package.json. 

- `npm run serve`: Script rodado no terminal para iniciar o desenvolvimento do projeto. Ele trava o terminal e espera por alterações em algum arquivo do projeto. Quando um arquivo é alterado, ele faz todo o processo de compilação por baixo dos panos e oferece a visão no navegador (atualizando a página sozinho utilizando a ferramenta BrowserSync) para o desenvolvedor.

- `npm run build`: O Vue CLI pega todo o conteúdo do projeto e o compila para um site estático que será localizado na pasta *dist*, que fica na raiz. O conteúdo desta pasta é o que entrará em produção e que o usuário do seu site vai realmente ver.