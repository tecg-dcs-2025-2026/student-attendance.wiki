# Les Routes

## Introduction théorique

Les **routes** définissent les points d'entrée de l'application : elles associent une URL et une méthode HTTP à une action à exécuter (contrôleur, closure ou vue).

📖 Documentation officielle : [Routing](https://laravel.com/docs/routing)

---

### Les méthodes HTTP

| Méthode | Usage conventionnel |
|---|---|
| `GET` | Lire une ressource (afficher une page) |
| `POST` | Créer une ressource (soumettre un formulaire) |
| `PUT` / `PATCH` | Modifier une ressource |
| `DELETE` | Supprimer une ressource |

Dans un formulaire HTML, seules `GET` et `POST` sont nativement disponibles. Pour les autres méthodes, Laravel fournit la directive Blade `@method('PUT')` qui ajoute un champ caché `_method` dans le formulaire.

---

### Déclarer une route

```php
// Route GET vers une closure
Route::get('/bonjour', function () {
    return 'Bonjour !';
});

// Route GET vers une action de contrôleur
Route::get('/courses', [CourseController::class, 'index']);

// Route avec paramètre dynamique
Route::get('/courses/{course}', [CourseController::class, 'show']);

// Raccourci pour les vues sans logique
Route::view('/accueil', 'home', ['title' => 'Accueil']);
```

---

### Nommer les routes

```php
Route::get('/courses', [CourseController::class, 'index'])->name('courses.index');
```

Un nom de route permet de générer l'URL correspondante dans le code ou dans les vues Blade sans coder l'URL en dur :

```php
// Dans un contrôleur
return redirect()->route('courses.index');

// Dans une vue Blade
<a href="{{ route('courses.show', $course) }}">Voir le cours</a>
```

Si l'URL change, il suffit de modifier la route ; tous les `route('nom')` restent valides.

📖 [Named Routes](https://laravel.com/docs/routing#named-routes)

---

### Les groupes de routes et les middlewares

Un **middleware** est un mécanisme qui s'intercale entre la requête et l'action. Il peut accepter ou refuser la requête, la modifier, etc.

Le middleware `auth` vérifie que l'utilisateur est connecté. S'il ne l'est pas, il le redirige vers la page de connexion.

On regroupe les routes qui partagent le même middleware :

```php
Route::middleware('auth')->group(function () {
    Route::get('/courses', [CourseController::class, 'index'])->name('courses.index');
    Route::get('/courses/{course}', [CourseController::class, 'show'])->name('courses.show');
    // Toutes ces routes nécessitent d'être authentifié
});
```

📖 [Middleware](https://laravel.com/docs/middleware)  
📖 [Route Groups](https://laravel.com/docs/routing#route-groups)

---

### Le *Route Model Binding*

Quand un paramètre de route a le même nom que le type-hint d'un argument du contrôleur, Laravel résout automatiquement l'instance Eloquent :

```php
// Route : /courses/{course}
// Contrôleur :
public function show(Course $course)
{
    // $course est l'instance Course dont l'id correspond à {course}
    // Si aucun cours n'existe avec cet id, Laravel retourne une 404
}
```

📖 [Implicit Binding](https://laravel.com/docs/routing#implicit-binding)

---

### `Route::view()` — Raccourci pour les vues sans logique

```php
Route::view('/chemin', 'nom.vue', ['variable' => 'valeur'])->name('nom');
```

Quand une route doit simplement afficher une vue sans aucune logique de contrôleur, `Route::view()` évite de créer un contrôleur dédié.

---

## Les routes de l'application

### `routes/web.php` — Routes actuelles

```php
Route::view('/', 'home', ['title' => 'Gestion des présences'])
    ->name('home');

Route::middleware('auth')->group(function () {

    Route::get('/courses', [CourseController::class, 'index'])
        ->name('courses.index');

    Route::get('/courses/{course}', [CourseController::class, 'show'])
        ->name('courses.show');

    Route::view('/lessons/{lesson}/attendances', 'attendances.edit', ['title' => 'Gestion des présences'])
        ->name('attendances.edit');
});
```

**Route `/`** — Page d'accueil

`Route::view()` est utilisé ici car la page d'accueil n'a pas besoin de données dynamiques. Le tableau `['title' => 'Gestion des présences']` passe une variable `$title` directement à la vue.

**Groupe `middleware('auth')`** — Routes protégées

Ces trois routes sont regroupées sous le middleware `auth`. Sans authentification, l'utilisateur est redirigé vers la page de connexion (gérée par Laravel Fortify).

**Route `GET /courses`** → `CourseController@index`

Affiche la liste des cours de l'enseignant connecté. Nommée `courses.index` selon la convention Laravel pour les contrôleurs de ressources.

**Route `GET /courses/{course}`** → `CourseController@show`

Affiche le détail d'un cours. Le paramètre `{course}` est résolu par *route model binding* : Laravel cherche en base un `Course` dont l'`id` correspond à la valeur dans l'URL.

**Route `GET /lessons/{lesson}/attendances`** → vue `attendances.edit`

Route imbriquée : les présences (`attendances`) sont liées à une leçon (`lesson`). L'URL reflète cette hiérarchie. Cette route utilise encore `Route::view()`, ce qui signifie que la logique de prise de présences n'est pas encore implémentée.

---

### `routes/web_old.php` — Routes historiques

Ce fichier contient les routes d'une version précédente de l'application, désormais remplacée. Il n'est pas chargé par Laravel et sert uniquement de référence.

Il contient les routes pour le CRUD complet des étudiants (`StudentController`) ainsi que des routes pour `AttendanceController` et `PageController`.

Ces routes montrent la correspondance classique méthodes HTTP / actions CRUD :

```
GET    /etudiants            → students.index   (liste)
GET    /etudiants/create     → students.create  (formulaire de création)
POST   /etudiants            → students.store   (enregistrement)
GET    /etudiants/{student}  → students.show    (détail)
GET    /etudiants/{student}/edit → students.edit  (formulaire d'édition)
PUT    /etudiants/{student}  → students.update  (mise à jour)
DELETE /etudiants/{student}  → students.destroy (suppression)
```

Cette structure de 7 routes pour une ressource est la convention que `Route::resource('etudiants', StudentController::class)` génèrerait automatiquement.

📖 [Resource Controllers](https://laravel.com/docs/controllers#resource-controllers)

---

### Les routes d'authentification — Laravel Fortify

Les routes de connexion (`/login`, `/logout`, `/register`, etc.) ne sont pas visibles dans `web.php` : elles sont enregistrées automatiquement par **Laravel Fortify**, le paquet d'authentification utilisé dans ce projet.

Fortify gère :
- l'affichage du formulaire de connexion
- la vérification des identifiants
- la déconnexion
- la réinitialisation du mot de passe
- (optionnellement) l'authentification à deux facteurs

📖 [Laravel Fortify](https://laravel.com/docs/fortify)
