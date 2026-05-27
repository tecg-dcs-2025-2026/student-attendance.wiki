# Les Factories

## Introduction théorique

Une **factory** est une classe qui sait générer des instances factices d'un modèle Eloquent, remplies de données aléatoires mais cohérentes. Les factories sont indispensables pour :

- **peupler la base de données de développement** avec des données réalistes sans saisie manuelle ;
- **écrire des tests** qui nécessitent des données en base.

📖 Documentation officielle : [Eloquent Factories](https://laravel.com/docs/eloquent-factories)

---

### Structure d'une factory

Chaque factory hérite de la classe abstraite `Factory<ModelClass>` et implémente au minimum la méthode `definition()` qui retourne un tableau associatif `[nom_colonne => valeur]` :

```php
class ArticleFactory extends Factory
{
    public function definition(): array
    {
        return [
            'title'   => fake()->sentence(),
            'body'    => fake()->paragraphs(3, true),
            'user_id' => User::factory(),   // crée aussi un User si nécessaire
        ];
    }
}
```

---

### Le helper `fake()` et Faker

`fake()` retourne une instance de la bibliothèque **Faker**, qui génère toutes sortes de données aléatoires réalistes :

| Méthode Faker | Exemple de résultat |
|---|---|
| `fake()->name()` | `"Jane Doe"` |
| `fake()->email()` | `"user@example.com"` |
| `fake()->safeEmail()` | `"user@example.org"` (domaine sûr) |
| `fake()->unique()->email()` | Email garanti unique dans la session |
| `fake()->sentence()` | `"Lorem ipsum dolor sit amet."` |
| `fake()->paragraphs(3, true)` | Trois paragraphes sous forme de chaîne |
| `fake()->numerify('TECG-#####')` | `"TECG-83471"` (# remplacé par un chiffre) |
| `fake()->bothify('????-##-??')` | `"abcd-42-ef"` (? = lettre, # = chiffre) |
| `fake()->firstName()` | `"Marie"` |
| `fake()->lastName()` | `"Dupont"` |
| `fake()->dateTimeBetween('-1 year', 'now')` | Date aléatoire dans l'année passée |

📖 [Faker documentation](https://fakerphp.org/)

---

### Utiliser une factory

On appelle la factory via la méthode statique `factory()` disponible sur tout modèle qui utilise le trait `HasFactory` :

```php
// Crée et persiste 1 étudiant en base
$student = Student::factory()->create();

// Crée 5 étudiants en base
Student::factory()->count(5)->create();

// Instancie sans persister (utile pour les tests unitaires)
$student = Student::factory()->make();

// Surcharge certains attributs
$student = Student::factory()->create(['email' => 'test@example.com']);

// Crée un cours avec 8 leçons associées
Course::factory()
    ->has(Lesson::factory()->count(8))
    ->create(['name' => 'Laravel avancé']);
```

---

### Les *states* (états)

Une factory peut exposer des méthodes qui modifient l'état par défaut pour des cas particuliers :

```php
// Dans UserFactory
public function unverified(): static
{
    return $this->state(fn (array $attributes) => [
        'email_verified_at' => null,
    ]);
}

// Utilisation
$user = User::factory()->unverified()->create();
```

---

## Les factories de l'application

### `UserFactory`

```php
class UserFactory extends Factory
{
    protected static ?string $password;

    public function definition(): array
    {
        return [
            'name'               => fake()->name(),
            'email'              => fake()->unique()->safeEmail(),
            'email_verified_at'  => now(),
            'password'           => static::$password ??= Hash::make('password'),
            'remember_token'     => Str::random(10),
        ];
    }

    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }
}
```

Points notables :

- **`fake()->unique()->safeEmail()`** : `unique()` garantit que deux utilisateurs générés dans la même session de factory n'auront jamais le même email.
- **`static::$password ??= Hash::make('password')`** : le mot de passe est haché une seule fois et mis en cache dans la propriété statique. Si on génère 100 utilisateurs, le hachage ne se fait qu'une fois, ce qui améliore les performances lors des tests.
- **`Str::random(10)`** : génère une chaîne aléatoire de 10 caractères pour le jeton *remember me*.
- **`unverified()`** : état secondaire pour créer un utilisateur dont l'email n'est pas encore vérifié (utile pour tester le flux de vérification).

---

### `StudentFactory`

```php
class StudentFactory extends Factory
{
    public function definition(): array
    {
        return [
            'email'      => fake()->email(),
            'first_name' => fake()->firstName(),
            'last_name'  => fake()->lastName(),
            'matricule'  => fake()->unique()->numerify('TECG-#####'),
        ];
    }
}
```

Points notables :

- **`fake()->firstName()` / `fake()->lastName()`** : génère un prénom et un nom selon la locale configurée (par défaut `en_US`, mais configurable en `fr_BE` dans `config/app.php`).
- **`fake()->unique()->numerify('TECG-#####')`** : `numerify` remplace chaque `#` par un chiffre aléatoire ; `unique()` garantit que les matricules générés sont tous différents au sein d'une même exécution. Le format `TECG-XXXXX` imite la structure d'un vrai matricule étudiant.
- `birth_date` et `profile_photo` ne sont pas dans la définition : ils seront `null` par défaut.

---

### `LessonFactory`

```php
class LessonFactory extends Factory
{
    public function definition(): array
    {
        $starts_at = CarbonImmutable::now()
            ->addDays(random_int(10, 100))
            ->startOfDay()
            ->addHours(8)
            ->addMinutes(random_int(0, 10) * 30);

        $ends_at = $starts_at->addHours(random_int(1, 6));

        return [
            'name'      => fake()->bothify('????-##-??'),
            'starts_at' => $starts_at,
            'ends_at'   => $ends_at,
        ];
    }
}
```

Cette factory illustre une logique de génération plus élaborée.

**Construction de `$starts_at` :**

1. `CarbonImmutable::now()` — on part de maintenant. `CarbonImmutable` (par opposition à `Carbon`) crée un objet immuable : chaque opération retourne un *nouvel* objet plutôt que de modifier l'original. C'est une bonne pratique pour éviter les effets de bord.
2. `->addDays(random_int(10, 100))` — la leçon est dans 10 à 100 jours.
3. `->startOfDay()` — on revient à minuit (00:00:00).
4. `->addHours(8)` — la leçon commence au plus tôt à 08:00.
5. `->addMinutes(random_int(0, 10) * 30)` — on ajoute 0, 30, 60, … 300 minutes (soit 0 à 10 créneaux de 30 minutes). Les leçons commencent donc à l'heure pile ou à la demie.

**Construction de `$ends_at` :**
`$starts_at->addHours(random_int(1, 6))` — la leçon dure entre 1 et 6 heures.

**`fake()->bothify('????-##-??')`** : génère un nom de type `abcd-42-ef`. `?` est remplacé par une lettre aléatoire, `#` par un chiffre. Ce n'est pas un vrai nom de cours, mais c'est suffisant pour du contenu factice.

---

### `CourseFactory`

```php
class CourseFactory extends Factory
{
    protected $model = Course::class;

    public function definition(): array
    {
        return [];
    }
}
```

La définition est vide : les cours ne sont jamais créés avec des données aléatoires dans ce projet — ils sont toujours créés dans le seeder avec des attributs explicites (`name`, `code`, `hours`, `user_id`). La factory existe néanmoins pour profiter de la syntaxe `Course::factory()->has(Lesson::factory()->count(8))->create([...])`.
