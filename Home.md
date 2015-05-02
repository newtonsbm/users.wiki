Welcome to the users wiki!

Installing the plugin Users

1. Clone search plugins, utils and users in app/Plugin
2. Set up the database and load the schema plugin users
   `app/console/cake schema create --plugin Users
3. Load the plugins in bootstrap.php file and upload the users mainly plugin routes
  `CakePlugin::load( 'Search');
   CakePlugin::load( 'Utils');
   CakePlugin::load( 'Users' , array('routes' => true ));`

4. Correctly configure email in app/Config

Example of how to configure Email to use Gmail:
    `public $gmail = array(
        'host' => 'ssl://smtp.gmail.com'
        'port' => 465,
        'username' => 'my@gmail.com'
        'password' => 'secret'
    );`

Make sure to enable "less secure apps" if you have trouble with gmail:

thats all!