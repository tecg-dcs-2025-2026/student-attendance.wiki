# Les Contrôleurs

## Introduction théorique

Un **contrôleur** est une classe PHP qui regroupe la logique de traitement des requêtes HTTP. Dans l'architecture MVC (*Model-View-Controller*) de Laravel :

- le **Modèle** gère les données et la base de données ;
- la **Vue** affiche les données ;
- le **Contrôleur** fait le lien : il reçoit la requête, interroge les modèles, et retourne une vue.

📖 Documentation officielle : [Controllers](https://laravel.com/docs/controllers)

---

### Structure d'un contrôleur

Un contrôleur hérite de la classe de base `Controller` et expose des **méthodes d'action** correspondant chacune à une requête HTTP :

```php
class ArticleController extends Controller
{
    public function index()
    {
        $articles = Article::all();
        return view('articles.index', compact('articles'));
    }
}
```

---

### Contrôleurs de ressources (*Resource Controllers*)

Laravel propose une convention pour les opérations CRUD classiques. Un contrôleur de ressource expose jusqu'à 7 actions :

| Méthode HTTP | URI | Action | Nom de route |
|---|---|---|---|
| GET | `/articles` | `index` | `articles.index` |
| GET | `/articles/create` | `create` | `articles.create` |
| POST | `/articles` | `store` | `articles.store` |
| GET | `/articles/{article}` | `show` | `articles.show` |
| GET | `/articles/{article}/edit` | `edit` | `articles.edit` |
| PUT/PATCH | `/articles/{article}` | `update` | `articles.update` |
| DELETE | `/articles/{article}` | `destroy` | `articles.destroy` |

---

### Le *Route Model Binding*

Quand une méthode d'action type-hint un modèle Eloquent, Laravel résout automatiquement l'instance correspondante à partir du paramètre de l'URL :

```php
// Dans les routes : Route::get('/courses/{course}', [...])
// Dans le contrôleur :
public function show(Course $course)
{
    // $course est déjà l'instance Course avec l'id de l'URL
    // Si l'id n'existe pas en base, Laravel retourne automatiquement une 404
}
```

Sans route model binding, il faudrait écrire `$course = Course::findOrFail($id)` manuellement.

📖 [Route Model Binding](https://laravel.com/docs/routing#route-model-binding)

---

### Retourner une vue

La fonction `view()` crée une réponse HTML à partir d'un fichier Blade :

```php
return view('courses.index', compact('user', 'title'));
```

- Premier argument : chemin vers le fichier Blade (`resources/views/courses/index.blade.php`).
- Second argument : tableau de données à transmettre à la vue. `compact('user', 'title')` est un raccourci PHP qui crée `['user' => $user, 'title' => $title]`.

---

### Rediriger

```php
return redirect()->route('students.show', $student);
```

Retourne une réponse de redirection HTTP (code 302). `route()` génère l'URL à partir du nom de route et de l'instance (dont Laravel extrait l'`id`).

---

### La validation des données

Avant de créer ou mettre à jour un enregistrement, il faut valider les données reçues via `$request->validate()` :

```php
$validated = $request->validate([
    'first_name' => 'required|max:255',
    'email'      => 'required|email|unique:students,email',
    'matricule'  => 'required|integer|digits:10',
    'birth_date' => 'nullable|date',
]);
```

Si la validation échoue, Laravel redirige automatiquement en arrière avec les erreurs dans la session. Si elle réussit, `$validated` ne contient que les champs déclarés dans les règles (protection contre la sur-soumission).

📖 [Validation](https://laravel.com/docs/validation)

---

## Les contrôleurs de l'application

### `CourseController`

```php
class CourseController extends Controller
{
    public function index()
    {
        $title = ucfirst(__('headings.my-courses'));
        $user = auth()->user()->load([
            'courses' => function ($query) {
                $query->withCount('students');
            }
        ]);

        return view('courses.index', compact('user', 'title'));
    }

    public function show(Course $course)
    {
        $title = $course->name;
        $course->load(['lessons' => fn ($query) => $query->orderBy('starts_at', 'asc')]);

        return view('courses.show', compact('course', 'title'));
    }
}
```

**`index()`** — Liste des cours de l'enseignant connecté

- `auth()->user()` : récupère l'utilisateur authentifié. Ne fonctionne que si la route est protégée par le middleware `auth`.
- `->load([...])` : *eager loading* après coup. Charge la relation `courses` de l'utilisateur déjà récupéré.
- `withCount('students')` : ajoute une colonne virtuelle `students_count` à chaque cours, qui contient le nombre d'étudiants inscrits. Cela se traduit par une sous-requête SQL `COUNT(*)` et évite de charger tous les étudiants juste pour compter.
- `__('headings.my-courses')` : fonction de traduction. Elle cherche la clé `my-courses` dans le groupe `headings` des fichiers de traduction (`lang/`).

**`show(Course $course)`** — Détail d'un cours et de ses leçons

- Le *route model binding* injecte automatiquement l'instance `Course` correspondant à `{course}` dans l'URL.
- `->load(['lessons' => fn ($query) => $query->orderBy('starts_at', 'asc')])` : charge les leçons du cours triées par date de début. La syntaxe avec *arrow function* (`fn`) est une syntaxe PHP 7.4+ équivalente à `function ($query) use (...) {}`.

---

### `AttendanceController`

```php
class AttendanceController extends Controller
{
    public function index(): Factory|View
    {
        $title = 'Prendre les présences';
        $students = Student::all();

        return view('attendances.index', compact('title', 'students'));
    }
}
```

Ce contrôleur est en cours de développement. L'action `index()` récupère tous les étudiants et les passe à la vue. Il manque encore la logique pour lier les présences à une leçon spécifique.

Le type de retour `Factory|View` est une union de types PHP 8 : la méthode peut retourner soit un objet `Factory` (contrat d'interface de Laravel), soit un objet `View`. En pratique, `view()` retourne toujours l'un ou l'autre selon le contexte.

---

### `StudentController`

Ce contrôleur implémente le CRUD complet pour les étudiants. Il est accessible via les routes définies dans `web_old.php`.

**`index()`** — Liste de tous les étudiants

```php
$students = Student::all();
return view('students.index', compact('title', 'students'));
```

`Student::all()` génère `SELECT * FROM students WHERE deleted_at IS NULL` (la condition `deleted_at IS NULL` est ajoutée automatiquement grâce au trait `SoftDeletes`).

**`create()`** — Formulaire de création

Retourne simplement la vue du formulaire, sans données supplémentaires.

**`store(Request $request)`** — Enregistrement d'un nouvel étudiant

```php
$validated = $request->validate([
    'first_name' => 'required|max:255',
    'last_name'  => 'required|max:255',
    'email'      => 'required|email|unique:students,email',
    'matricule'  => 'required|integer|digits:10',
    'birth_date' => 'nullable|date',
]);

$student = Student::create($validated);

return redirect()->route('students.show', $student);
```

- La règle `unique:students,email` vérifie que l'email n'existe pas déjà dans la colonne `email` de la table `students`.
- La règle `digits:10` vérifie que le matricule est un nombre entier de 10 chiffres.
- `Student::create($validated)` crée et persiste l'étudiant en une seule ligne.

**`show(Student $student)`** / **`edit(Student $student)`** — Affichage et formulaire d'édition

Route model binding : Laravel injecte l'instance `Student` correspondant à l'`{student}` dans l'URL.

**`update(Student $student)`** — Mise à jour

```php
$student->first_name = $_POST['first_name'];
// ...
$student->save();
```

⚠️ Note : cette méthode utilise `$_POST` directement au lieu de l'objet `$request`. C'est une approche fonctionnelle mais moins élégante et moins sécurisée que d'utiliser `$request->validate()` comme dans `store()`. La version idéale utiliserait `$request->validate()` puis `$student->update($validated)`.

**`destroy(Student $student)`** — Suppression douce

```php
$student->delete();
return redirect()->route('students.index');
```

Grâce au trait `SoftDeletes`, `delete()` ne supprime pas la ligne mais positionne `deleted_at` à la date courante.

---

### `PageController`

```php
class PageController extends Controller
{
    public function home(): Factory|View
    {
        $title = 'Page d'accueil';
        return view('home', compact('title'));
    }
}
```

Contrôleur simple qui retourne la vue d'accueil. Ce contrôleur n'est plus utilisé dans les routes actuelles (`web.php`) : la route d'accueil utilise désormais `Route::view()`, un raccourci qui évite de créer un contrôleur pour les vues sans logique.
