# Prise de présences 

## Flow normal

Un utilisateur (un professeur typiquement), se connecte à l'application. Il est alors dirigé vers la liste de ses cours. Il en choisit un. Il voit alors les séances passées et à venir pour ce cours. La prochaine est mise en évidence. Il choisit une séance pour laquelle il veut prendre les présences. Il voit alors la liste des étudiants inscrits au cours avec des cases à cocher. Il encode ainsi les présences. 

On peut ensuite imaginer diverses évolutions (par exemple, afficher des statistiques pour diverses situations). Mais la base est celle-là. Le prof n'a pas la possibilité de gérer les étudiants, les cours ou les leçons. C’est fait en amont par l'école, et notre application ne prévoit pas encore ce cas.

## Stack

- [Laravel](https://laravel.com/docs/13.x)
- [laravel/fortify](https://laravel.com/docs/13.x/fortify)
- [Pest](https://pestphp.com/) pour les [tests](https://laravel.com/docs/13.x/testing)
- CSS de base
- pas de javascript
- [laravel-debugbar](https://github.com/fruitcake/laravel-debugbar) (vous pouvez aussi installer [Laradumps](https://laradumps.dev/) qui est très pratique)

[Un exemple de flow](https://www.figma.com/make/MaTPcI2Wwjn5QJhfBacVc6/Web-application-with-login?t=BHCuK4yqSvj7fOCr-20&fullscreen=1&preview-route=%2Fcourses) - attention, le prototype est réalisé comme si js était dispo, vous ne ferez pas ça ainsi mais bien avec des checkboxes