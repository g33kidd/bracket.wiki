The default page templates are setup in a way that allows you to easily change the entire look, feel and functionality of your application. Since there is an API, JS Helpers and the blade templating engine, you have all the power in the world do build what you want.

Here are some of the default templates available (though, you can add more and plug them into the controllers):

* home.blade.php – your applications landing page, the page all users will see first.
* teams.blade.php – a page that lists all of the teams in the community.
* team-view.blade.php – team profile view. Team owners will see more things, if you desire.
* players.blade.php – a page that lists all of the members in the community.
* tournaments.blade.php –

Again, these are just some default templates that might be helpful to you – the developer – when learning what you can do with the framework; as well as tells you what kind of data might be available in templates.

### Data in Templates

Laravel renders views from the controllers. Most of the time you would pass in the information you need to a specific template, but with this you have access to all of the data you could need. Granted, some controllers add their own data, but by default you have access to everything listed in the `app/Http/Controller.php` index action. `PlayerController.php` should give you a good idea on how to pass in any other data you might need.