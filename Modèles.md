# Les Modèles Eloquent

## Introduction théorique

**Eloquent** est l'ORM (*Object-Relational Mapper*) intégré à Laravel. Il permet de travailler avec la base de données en manipulant des objets PHP plutôt qu'en écrivant du SQL brut.

📖 Documentation officielle : [Eloquent ORM](https://laravel.com/docs/eloquent)

### Qu'est-ce qu'un modèle ?

Un modèle est une classe PHP qui représente une table de la base de données. Chaque **instance** du modèle correspond à une **ligne** de la table. Eloquent établit automatiquement la correspondance entre :

- le **nom de la classe** (singulier, PascalCase) → **nom de la table** (pluriel, snake_case) :
  - `Course` → `courses`
  - `Student` → `students`
  - `Lesson` → `lessons`

```php
// Récupérer tous les cours
$courses = Course::all();

// Trouver un étudiant par son ID
$student = Student::find(42);

// Créer un nouveau cours
$course = Course::create(['name' => 'Laravel', 'code' => 'LAR', 'hours' => 60, 'user_id' => 1]);
```

---

### Attributs protégés : `$fillable` et `#[Fillable]`

Par sécurité, Eloquent refuse par défaut l'assignation en masse (*mass assignment*) des attributs. C'est-à-dire qu'on ne peut pas écrire `Model::create($request->all())` sans déclarer explicitement quels champs sont autorisés.

Deux façons de le déclarer :

```php
// Façon classique (propriété de classe)
protected $fillable = ['first_name', 'last_name', 'email'];

// Façon moderne avec attribut PHP 8 (utilisée dans User)
#[Fillable(['name', 'email', 'password'])]
class User extends Authenticatable { ... }
```

À l'inverse, `$guarded` liste les champs *interdits* à l'assignation de masse.

📖 [Mass Assignment](https://laravel.com/docs/eloquent#mass-assignment)

---

### Attributs cachés : `$hidden` et `#[Hidden]`

Certains champs ne doivent jamais apparaître dans les réponses JSON (mots de passe, tokens). On les déclare comme *hidden* :

```php
#[Hidden(['password', 'remember_token'])]
class User extends Authenticatable { ... }
```

Ces champs sont toujours en base de données, mais exclus lors de la sérialisation du modèle en tableau ou JSON.

📖 [Hiding Attributes From Arrays](https://laravel.com/docs/eloquent-serialization#hiding-attributes-from-arrays)

---

### Les *casts* (conversions de type)

La méthode `casts()` (ou la propriété `$casts`) indique à Eloquent comment convertir certains attributs lors de la lecture ou de l'écriture :

```php
protected function casts(): array
{
    return [
        'email_verified_at' => 'datetime', // string SQL → objet Carbon
        'password'          => 'hashed',   // hache automatiquement le mot de passe
        'starts_at'         => 'datetime',
        'ends_at'           => 'datetime',
    ];
}
```

Grâce aux casts, `$lesson->starts_at` est un objet `Carbon` (une extension de `DateTime`) et non une simple chaîne, ce qui permet d'écrire `$lesson->starts_at->format('d/m/Y H:i')` ou `$lesson->starts_at->diffForHumans()`.

📖 [Attribute Casting](https://laravel.com/docs/eloquent-mutators#attribute-casting)

---

### Les timestamps automatiques

Par défaut, Eloquent gère les colonnes `created_at` et `updated_at` automatiquement. Si la table ne les possède pas, on désactive ce comportement :

```php
public $timestamps = false;
```

---

### La suppression douce (*Soft Deletes*)

Le trait `SoftDeletes` modifie le comportement de `delete()` : au lieu de supprimer la ligne, il positionne la colonne `deleted_at`. Les requêtes Eloquent filtrent automatiquement les enregistrements supprimés.

```php
use Illuminate\Database\Eloquent\SoftDeletes;

class Student extends Model
{
    use SoftDeletes;
}
```

Pour récupérer aussi les enregistrements supprimés : `Student::withTrashed()->get()`.
Pour restaurer : `$student->restore()`.
Pour supprimer définitivement : `$student->forceDelete()`.

📖 [Soft Deleting](https://laravel.com/docs/eloquent#soft-deleting)

---

### Les relations Eloquent

Les relations expriment les liens entre les modèles. Elles sont définies comme des **méthodes** sur le modèle. Eloquent propose six types de relations principales :

| Relation | Méthode | Exemple |
|---|---|---|
| Un-à-plusieurs | `hasMany()` | Un `User` a plusieurs `Course` |
| Inverse un-à-plusieurs | `belongsTo()` | Un `Course` appartient à un `User` |
| Plusieurs-à-plusieurs | `belongsToMany()` | Un `Course` a plusieurs `Student` via `enrolments` |
| Un-à-un | `hasOne()` | Un `User` a un `Profile` |
| Polymorphique | `morphMany()` | Commentaires sur plusieurs types d'entités |
| Via | `hasManyThrough()` | Un `User` a plusieurs `Lesson` via `Course` |

📖 [Eloquent Relationships](https://laravel.com/docs/eloquent-relationships)

#### `hasMany` — Un à plusieurs

```php
// Dans User
public function courses(): HasMany
{
    return $this->hasMany(Course::class);
    // Cherche dans la table 'courses' la colonne 'user_id'
}
```

#### `belongsTo` — Inverse de hasMany

```php
// Dans Course (implicite, non écrit dans l'application)
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
    // Cherche la colonne 'user_id' dans la table courante
}
```

#### `belongsToMany` — Plusieurs à plusieurs

```php
// Dans Course
public function students(): BelongsToMany
{
    return $this->belongsToMany(Student::class, 'enrolments');
    // Passe par la table pivot 'enrolments'
}
```

---

### Eager Loading

Par défaut, les relations sont chargées à la demande (*lazy loading*). Pour éviter le problème N+1 requêtes, on utilise le *eager loading* avec `with()` ou `load()` :

```php
// Charge les cours ET leurs leçons en 2 requêtes au lieu de N+1
$courses = Course::with('lessons')->get();

// Charge les relations après coup (sur un objet déjà récupéré)
$course->load('lessons');

// Ajoute un comptage : withCount ajoute lessons_count
$user->load(['courses' => fn($q) => $q->withCount('students')]);
```

📖 [Eager Loading](https://laravel.com/docs/eloquent-relationships#eager-loading)

---

## Les modèles de l'application

### `User`

```php
#[Fillable(['name', 'email', 'password'])]
#[Hidden(['password', 'remember_token'])]
class User extends Authenticatable
{
    use HasFactory, Notifiable;

    public function courses(): HasMany
    {
        return $this->hasMany(Course::class);
    }

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
        ];
    }
}
```

`User` hérite de `Authenticatable` (et non de `Model` directement) : cette classe de base fournie par Laravel ajoute tout le mécanisme d'authentification (sessions, tokens, remember me, etc.).

**Traits utilisés :**
- `HasFactory` : permet de générer des instances factices via `User::factory()`.
- `Notifiable` : permet d'envoyer des notifications (email, SMS…) à cet utilisateur.

**Attributs PHP 8 :**
- `#[Fillable]` déclare les champs autorisés à l'assignation de masse.
- `#[Hidden]` s'assure que `password` et `remember_token` n'apparaissent jamais dans les JSON.

**Cast `password => 'hashed'`** : quand on assigne `$user->password = 'secret'`, Laravel hache automatiquement la valeur avant de la stocker. Plus besoin d'appeler `Hash::make()` manuellement.

**Relation `courses()` :** un enseignant peut avoir plusieurs cours. La méthode renvoie un objet `HasMany` qui, une fois évalué, retourne une collection d'instances `Course` dont la colonne `user_id` correspond à l'`id` de cet utilisateur.

---

### `Course`

```php
class Course extends Model
{
    use HasFactory;

    public $timestamps = false;

    public function lessons(): HasMany
    {
        return $this->hasMany(Lesson::class);
    }

    public function students(): BelongsToMany
    {
        return $this->belongsToMany(Student::class, 'enrolments');
    }
}
```

**`$timestamps = false`** : la table `courses` a bien des colonnes `created_at` et `updated_at` dans la migration, mais le choix est fait de ne pas les gérer automatiquement ici (ce qui signifie qu'elles resteront à `NULL` si on ne les alimente pas explicitement).

**Relation `lessons()`** : un cours est découpé en plusieurs séances. Cette relation `hasMany` permet d'écrire `$course->lessons` pour obtenir toutes les leçons du cours.

**Relation `students()`** : les étudiants sont inscrits à un cours via la table pivot `enrolments`. La relation `belongsToMany` avec le deuxième argument `'enrolments'` indique explicitement le nom de la table pivot (sans ce paramètre, Laravel chercherait une table `course_student`). Cette relation permet :
- `$course->students` → collection d'étudiants inscrits
- `$course->students()->attach($studentId)` → inscrire un étudiant
- `$course->students()->detach($studentId)` → désinscrire un étudiant
- `$course->students()->sync([1, 2, 3])` → synchroniser la liste

---

### `Lesson`

```php
class Lesson extends Model
{
    use HasFactory;

    protected function casts(): array
    {
        return [
            'starts_at' => 'datetime',
            'ends_at'   => 'datetime',
        ];
    }
}
```

Ce modèle est volontairement minimal. Les deux attributs `starts_at` et `ends_at` sont des chaînes brutes dans MySQL, mais grâce aux casts, Eloquent les convertit en objets **Carbon** lors de la lecture.

Carbon est une bibliothèque de manipulation de dates très complète :
```php
$lesson->starts_at->format('l d F Y à H\hi');  // "lundi 06 avril 2026 à 08h30"
$lesson->ends_at->diffInHours($lesson->starts_at); // durée en heures
$lesson->starts_at->isPast();  // la séance est-elle passée ?
```

La relation inverse vers `Course` (`belongsTo`) n'est pas encore définie dans le modèle, mais serait :
```php
public function course(): BelongsTo
{
    return $this->belongsTo(Course::class);
}
```

---

### `Student`

```php
class Student extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'first_name',
        'last_name',
        'email',
        'matricule',
        'birth_date',
    ];
}
```

**Trait `SoftDeletes`** : quand on appelle `$student->delete()`, la colonne `deleted_at` est renseignée. L'étudiant disparaît des requêtes normales mais reste en base. Utile pour ne pas perdre l'historique des présences d'un étudiant retiré de l'application.

**`$fillable`** : déclare les champs que `Student::create()` et `$student->fill()` ont le droit de renseigner. Notez que `profile_photo` n'est pas dans la liste : il ne peut pas être rempli par assignation de masse, ce qui protège contre un upload malveillant via un formulaire.
