# Modélisation de la base de données

## Diagramme

```mermaid
classDiagram
direction BT
class attendance {
   bigint unsigned student_id
   bigint unsigned lesson_id
   timestamp checked_at
   timestamp created_at
   timestamp updated_at
   bigint unsigned id
}
class course_student {
   bigint unsigned course_id
   bigint unsigned student_id
   timestamp created_at
   timestamp updated_at
   bigint unsigned id
}
class courses {
   varchar(255) name
   varchar(255) code
   tinyint unsigned hours
   bigint unsigned user_id
   timestamp created_at
   timestamp updated_at
   bigint unsigned id
}
class lessons {
   bigint unsigned course_id
   timestamp starts_at
   timestamp ends_at
   timestamp created_at
   timestamp updated_at
   bigint unsigned id
}
class students {
   varchar(255) first_name
   varchar(255) last_name
   varchar(255) email
   varchar(255) matricule
   date birth_date
   varchar(255) profile_photo
   timestamp created_at
   timestamp updated_at
   timestamp deleted_at
   bigint unsigned id
}
class users {
   varchar(255) name
   varchar(255) email
   timestamp email_verified_at
   varchar(255) password
   text two_factor_secret
   text two_factor_recovery_codes
   timestamp two_factor_confirmed_at
   varchar(100) remember_token
   timestamp created_at
   timestamp updated_at
   bigint unsigned id
}

attendance  -->  lessons : lesson_id:id
attendance  -->  students : student_id:id
course_student  -->  courses : course_id:id
course_student  -->  students : student_id:id
courses  -->  users : user_id:id
lessons  -->  courses : course_id:id
```

## Limite du modèle et précaution applicative

### Une incohérence possible

La table `attendance` relie un étudiant (`student_id`) à une leçon (`lesson_id`). Mais rien dans la base de données n'empêche techniquement d'enregistrer la présence d'un étudiant à une leçon **d'un cours auquel il n'est pas inscrit**.

**Exemple concret :** Lucas est inscrit au cours de JavaScript mais pas au cours de PHP. Le cours de PHP a une leçon avec l'id 12. Rien n'empêche la base d'accepter :

```
attendance(student_id=Lucas, lesson_id=12)
```

Ce serait une donnée incohérente — Lucas n'aurait pas dû pouvoir être marqué présent à cette leçon.

### Pourquoi la base ne peut pas l'empêcher seule

Pour vérifier cette cohérence, la base devrait croiser trois tables en même temps : `attendance`, `lessons` et `course_student`. Les clés étrangères simples ne permettent pas d'exprimer ce type de contrainte triangulaire.

### Ce que l'application doit garantir

Avant d'enregistrer une présence, le code doit vérifier que l'étudiant est bien inscrit au cours auquel appartient la leçon. En Laravel, cette vérification doit se faire dans le contrôleur ou dans une Policy, avant tout appel à `Attendance::create()`.

```php
// Vérifier que l'étudiant est inscrit au cours de la leçon
$lesson = Lesson::findOrFail($lessonId);
$isEnrolled = $lesson->course->students()->where('student_id', $studentId)->exists();

if (!$isEnrolled) {
    abort(403);
}
```

Cette vérification n'est pas optionnelle : c'est elle qui remplace la contrainte que la base de données ne peut pas exprimer.
