# Les Migrations

## Introduction théorique

Une **migration** est un fichier PHP qui décrit une modification du schéma de la base de données. Les migrations jouent pour la base de données le même rôle que le contrôle de version (Git) joue pour le code source : elles permettent de faire évoluer la structure de la base de données de façon incrémentale, répétable et partageable entre développeurs.

📖 Documentation officielle : [Database Migrations](https://laravel.com/docs/migrations)

### Pourquoi des migrations ?

Sans migrations, chaque développeur devrait appliquer manuellement des modifications SQL sur sa base locale. Avec les migrations :

- la structure de la base est **versionnée** dans Git avec le reste du code ;
- n'importe qui peut recréer la base depuis zéro en une seule commande ;
- on peut **revenir en arrière** (rollback) si une migration introduit un problème.

### Structure d'une migration

Chaque fichier de migration contient une classe anonyme qui hérite de `Migration`. Elle expose deux méthodes :

```php
return new class extends Migration
{
    // Applique la modification (ajout de table, colonne…)
    public function up(): void { ... }

    // Annule la modification
    public function down(): void { ... }
};
```

### Commandes artisan utiles

| Commande | Effet |
|---|---|
| `php artisan migrate` | Exécute toutes les migrations en attente |
| `php artisan migrate:rollback` | Annule la dernière série de migrations |
| `php artisan migrate:fresh` | Supprime toutes les tables puis réexécute toutes les migrations |
| `php artisan migrate:fresh --seed` | Idem, puis lance le seeder |
| `php artisan make:migration create_xxx_table` | Crée un nouveau fichier de migration |

### Le façade `Schema` et le `Blueprint`

À l'intérieur des méthodes `up()` et `down()`, on utilise la façade `Schema` pour créer, modifier ou supprimer des tables. La structure de la table est décrite via un objet `Blueprint` passé en closure :

```php
Schema::create('articles', function (Blueprint $table) {
    $table->id();           // Entier auto-incrémenté, clé primaire
    $table->string('title');
    $table->text('body')->nullable();
    $table->foreignId('user_id')->constrained();
    $table->timestamps();   // created_at + updated_at
});
```

Les types courants disponibles sur `Blueprint` :

| Méthode | Type SQL généré |
|---|---|
| `$table->id()` | `BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY` |
| `$table->string('col')` | `VARCHAR(255)` |
| `$table->text('col')` | `TEXT` |
| `$table->integer('col')` | `INT` |
| `$table->unsignedTinyInteger('col')` | `TINYINT UNSIGNED` |
| `$table->timestamp('col')` | `TIMESTAMP` |
| `$table->date('col')` | `DATE` |
| `$table->boolean('col')` | `TINYINT(1)` |
| `$table->foreignId('user_id')->constrained()` | Clé étrangère vers `users.id` |
| `$table->timestamps()` | Colonnes `created_at` et `updated_at` |
| `$table->softDeletes()` | Colonne `deleted_at` (pour la suppression douce) |
| `->nullable()` | Rend la colonne nullable |
| `->unique()` | Ajoute un index unique |
| `->default(value)` | Définit une valeur par défaut |

---

## Les migrations de l'application

Le nom de chaque fichier commence par un horodatage qui détermine l'ordre d'exécution.

### `0001_01_01_000000_create_users_table.php`

Cette migration est générée automatiquement par Laravel. Elle crée trois tables liées à l'authentification :

- **`users`** : les comptes utilisateurs (enseignants dans notre application).
  - `id`, `name`, `email` (unique), `email_verified_at`, `password`, `remember_token`, `created_at`, `updated_at`.
- **`password_reset_tokens`** : jetons temporaires pour réinitialiser un mot de passe.
- **`sessions`** : sessions utilisateur stockées en base (alternative aux fichiers).

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamp('email_verified_at')->nullable();
    $table->string('password');
    $table->rememberToken();   // ajoute la colonne remember_token (VARCHAR 100, nullable)
    $table->timestamps();
});
```

`rememberToken()` est un raccourci Blueprint spécifique à Laravel qui ajoute la colonne nécessaire pour la fonctionnalité *"Se souvenir de moi"*.

---

### `2026_04_10_143406_create_students_table.php`

Crée la table `students` pour les étudiants.

```php
Schema::create('students', function (Blueprint $table) {
    $table->id();
    $table->string('first_name');
    $table->string('last_name');
    $table->string('email')->unique();
    $table->string('matricule')->unique();
    $table->date('birth_date')->nullable();
    $table->string('profile_photo')->nullable();
    $table->timestamps();
    $table->softDeletes();   // ajoute la colonne deleted_at
});
```

Points notables :
- `email` et `matricule` sont uniques : deux étudiants ne peuvent pas partager la même adresse mail ni le même numéro de matricule.
- `birth_date` et `profile_photo` sont nullables : l'école peut ne pas disposer de ces informations.
- `softDeletes()` : au lieu de supprimer physiquement la ligne, Laravel positionne `deleted_at` à la date courante. Les requêtes Eloquent excluent automatiquement les lignes ainsi marquées. Cela permet de récupérer un enregistrement supprimé par erreur.

---

### `2026_04_23_144021_create_courses_table.php`

Crée la table `courses` pour les cours (UE).

```php
Schema::create('courses', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('code')->unique();
    $table->unsignedTinyInteger('hours')->default(30);
    $table->foreignId('user_id')->constrained();
    $table->timestamps();
});
```

Points notables :
- `code` est unique : chaque cours a un identifiant court unique (ex. `PW`, `DCS`).
- `hours` est un `TINYINT UNSIGNED` (valeurs de 0 à 255) avec une valeur par défaut de 30.
- `foreignId('user_id')->constrained()` : ajoute une colonne `user_id` et une contrainte de clé étrangère vers `users.id`. Si l'utilisateur référencé n'existe pas, la base refuse l'insertion.

---

### `2026_04_24_212828_create_lessons_table.php`

Crée la table `lessons` pour les séances de cours.

```php
Schema::create('lessons', function (Blueprint $table) {
    $table->id();
    $table->timestamp('starts_at');
    $table->timestamp('ends_at');
    $table->string('name')->nullable();
    $table->foreignId('course_id')->constrained();
    $table->timestamps();
});
```

Points notables :
- `starts_at` et `ends_at` sont des `TIMESTAMP` : ils stockent date et heure.
- `name` est nullable : une leçon peut ne pas avoir de nom particulier.
- `course_id` lie chaque leçon à son cours.

---

### `2026_05_06_210019_create_enrolments_table.php`

Crée la table pivot `enrolments` qui relie les étudiants aux cours (inscriptions).

```php
Schema::create('enrolments', function (Blueprint $table) {
    $table->id();
    $table->foreignId('course_id')->constrained();
    $table->foreignId('student_id')->constrained();
    $table->timestamps();
});
```

Points notables :
- C'est une **table pivot** : elle ne représente pas une entité propre mais *l'association* entre deux entités (`Course` et `Student`).
- Le choix de lui donner un `id` propre et des `timestamps` (plutôt que de n'utiliser que `course_id` + `student_id` comme clé composite) facilite l'ajout futur de données supplémentaires sur l'inscription (date d'inscription, statut, etc.).
- Dans la convention Laravel, cette table se serait appelée `course_student`. Ici, le nom `enrolments` est expressif : il décrit le *sens métier* de la relation.
