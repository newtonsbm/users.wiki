Welcome to the users wiki!

Como instalar o plugin Users

1. Clonar os plugins search, utils e users para app/Plugin
2. Configurar banco de dados e carregar o schema do plugin users
   `./Console/app cake schema update -s 2 --plugins Users
3. Load dos plugins no arquivo bootstrap.php e principalmente carregar as rotas do plugin de usuários
  `CakePlugin::load('Search');
   CakePlugin::load('Utils');
   CakePlugin::load('Users', array('routes' => true));`

4. Configurar o email lembrando de especificar no arquivo bootstrap.php: 
  `Configure::write('App.defaultEmail', 'email@email.com')`

Exemplo de como configurar Email para utilizar Gmail:
    `public $gmail = array(`
        `'host' => 'ssl://smtp.gmail.com',`
        `'port' => 465,`
        `'username' => 'my@gmail.com',`
        `'password' => 'secret'`
    `);`