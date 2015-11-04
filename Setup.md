1. Faça uma cópia do repositório: `git clone git@github.com:seomaster/eboss.js.git`
1. Na pasta do projeto instale o grunt-cli como superusuário: `sudo npm install -g grunt-cli`
1. Instale os pacotes npm e bower: `npm install && bower install`
1. Para salvar o arquivo JS editado no tema: `grunt minor; cp dist/eboss-js.js ../eboss/app/assets/javascripts/checkout/eboss-js.js; cp dist/eboss-js.js ../eboss_themes/<PASTA-DO-TEMA>/assets/javascripts/libs/eboss-js.js`