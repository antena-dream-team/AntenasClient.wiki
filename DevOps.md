# CircleCi

Para a parte de DevOps do projeto foi escolhido, tanto para o AntenasCliente quanto para o AntenasService, o CircleCi, pois esta é uma ferramenta gratuita e fácil de configurar e integrar com o projeto do Github.

Ela possui uma plataforma online super intuitiva e integrada com grande parte dos serviços mais famosos de desenvolvimento como a AWS, Google Cloud e Github. Para saber mais sobre o CircleCi, [acesse seu site e documentação](https://circleci.com/).

## .circleci

No projeto existe esta pasta na raiz, ela é a responsável pela integração com o CircleCi.

Dentro da plataforma do CircleCi você associa um repositório do seu Github com um projeto interno deles. Ao fazer isso, o sistema analisa cada commit novo feito no repositório, e todo commit feito na master ele roda uma série de passos para verificar a saúde do projeto, e estes passos são descritos dentro desta pasta com o arquivo *config.yml*.

Dentro deste arquivo *.yml*, é possivel encontrar algumas informações e intruções que valem a pena serem citadas como:

- **version**: Versão do circleci que estamos usando para executar estes passos.

- **orbs**: Imagens dockers que a maquina virtual usará como base. No caso queremos uma máquena que já tenha node instalado.

- **jobs**: São os passos que serão executados.

- **steps**: Descrição dos passos da job, como instalção de dependencia (`npm install`), build do projeto (`npm run build`), instalação do serviço da AWS, comando para deploy para o serviço de storage da AWS (S3) e a invalidação do cache atual do Cloudfront (serviço para otimizar o acesso ao site).

- **workflows**: Uma espécie de passo a passo para a ordem das jobs que devem ser executadas.