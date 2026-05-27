# Les Seeders

## Introduction théorique

Un **seeder** est une classe PHP qui insère des données initiales dans la base de données. Il complète les migrations : là où les migrations définissent la *structure* (les tables et colonnes), les seeders alimentent le *contenu*.

📖 Documentation officielle : [Database Seeding](https://laravel.com/docs/seeding)

### Quand utiliser un seeder ?

- **En développement** : peupler la base avec des données de test réalistes pour travailler sans saisie manuelle.
- **En production** : insérer des données de référence indispensables au fonctionnement de l'application (rôles, catégories, pays, etc.).

### Commandes artisan

| Commande | Effet |
|---|---|
| `php artisan db:seed` | Exécute le `DatabaseSeeder` |
| `php artisan db:seed --class=NomDuSeeder` | Exécute un seeder spécifique |
| `php artisan migrate:fresh --seed` | Recrée toute la base puis lance le seeder |

### Structure d'un seeder

Un seeder hérite de `Seeder` et implémente la méthode `run()` :

```php
class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        User::factory()->count(10)->create();
    }
}
```

### Le trait `WithoutModelEvents`

```php
use WithoutModelEvents;
```

Ce trait désactive les observateurs (*model observers*) pendant l'exécution du seeder. Si des observers déclenchent des effets de bord (envoi d'emails, mise à jour de compteurs…) lors de la création de modèles, ce trait les court-circuite pour que le seeding soit plus rapide et sans effets indésirables.

---

## Le `DatabaseSeeder` de l'application

```php
class DatabaseSeeder extends Seeder
{
    use WithoutModelEvents;

    public function run(): void
    {
        // 1. Créer les enseignants
        $dominique = User::factory()->create([
            'name'     => 'Dominique',
            'email'    => 'd@d.com',
            'password' => 'password',
        ]);
        $daniel = User::factory()->create([
            'name'     => 'Daniel',
            'email'    => 'd2@d.com',
            'password' => 'password',
        ]);

        // 2. Créer les cours avec leurs leçons
        $pw = Course::factory()
            ->has(Lesson::factory()->count(random_int(5, 10)))
            ->create([
                'name'    => 'Projets Web',
                'code'    => 'PW',
                'hours'   => 240,
                'user_id' => $dominique->id,
            ]);

        $dcs = Course::factory()
            ->has(Lesson::factory()->count(random_int(5, 10)))
            ->create([
                'name'    => 'Développement côté serveur',
                'code'    => 'DCS',
                'hours'   => 60,
                'user_id' => $dominique->id,
            ]);

        $mmi = Course::factory()
            ->has(Lesson::factory()->count(random_int(5, 10)))
            ->create([
                'name'    => 'Multimédia Interactif',
                'code'    => 'MMI',
                'hours'   => 60,
                'user_id' => $daniel->id,
            ]);

        // 3. Créer les étudiants depuis un fichier de données
        $students = require __DIR__ . '/data/students.php';
        foreach ($students as $student) {
            Student::create($student);
        }

        // 4. Inscrire les 3 premiers étudiants au premier cours
        Course::first()->students()->attach([1, 2, 3]);
    }
}
```

### Décomposition pas à pas

**Étape 1 — Créer les enseignants**

```php
$dominique = User::factory()->create([
    'name'     => 'Dominique',
    'email'    => 'd@d.com',
    'password' => 'password',
]);
```

On utilise `User::factory()->create()` plutôt que `User::create()` directement pour bénéficier de la logique de la factory (notamment le hachage automatique du mot de passe via le cast `'password' => 'hashed'` défini dans le modèle). Les attributs passés en paramètre *surchargent* ceux de la factory.

La variable `$dominique` reçoit l'instance `User` créée, ce qui permet de récupérer son `id` pour l'assigner aux cours dans l'étape suivante.

**Étape 2 — Créer les cours avec leurs leçons**

```php
Course::factory()
    ->has(Lesson::factory()->count(random_int(5, 10)))
    ->create([
        'name'    => 'Projets Web',
        'code'    => 'PW',
        'hours'   => 240,
        'user_id' => $dominique->id,
    ]);
```

La méthode `has()` sur une factory crée automatiquement les modèles liés et les associe via la relation Eloquent correspondante. Ici, entre 5 et 10 leçons sont créées et leur colonne `course_id` est renseignée automatiquement avec l'id du cours.

`random_int(5, 10)` est une fonction PHP native qui retourne un entier aléatoire entre 5 et 10 inclus. Cela rend le jeu de données légèrement différent à chaque exécution du seeder.

**Étape 3 — Charger les étudiants depuis un fichier**

```php
$students = require __DIR__ . '/data/students.php';
foreach ($students as $student) {
    Student::create($student);
}
```

Plutôt que d'utiliser la factory (qui génère des données aléatoires), les étudiants sont ici chargés depuis un fichier `database/seeders/data/students.php`. Ce fichier retourne un tableau PHP de tableaux associatifs représentant de vrais (ou vraisemblables) étudiants, ce qui rend les données de développement plus représentatives de la réalité.

`__DIR__` est une constante PHP magique qui contient le chemin absolu du répertoire du fichier courant.

**Étape 4 — Inscrire des étudiants à un cours**

```php
Course::first()->students()->attach([1, 2, 3]);
```

- `Course::first()` récupère le premier cours en base (ici `Projets Web`).
- `->students()` accède à la relation `belongsToMany` définie dans `Course`.
- `->attach([1, 2, 3])` insère trois lignes dans la table pivot `enrolments`, liant les étudiants 1, 2 et 3 au cours.

Cette ligne montre comment utiliser une relation plusieurs-à-plusieurs pour insérer des données dans la table pivot sans écrire de SQL manuel.
