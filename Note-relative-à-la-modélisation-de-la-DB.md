# Le modèle de l'application

## Diagramme

## Entités

- `User` représente un utilisateur qui a un compte. En pratique, à ce stade l'application, uniquement des profs
- `Student` représente un étudiant
- `Course` représente un cours (une UE dans le jargon que nous connaissons)
- `Enrolment` lie les deux comme un pivot. Ça exprime l'inscription d'un étudiant à un cours.
- `Lesson` représente une séance de cours (de 8h30 à 10h30 le lundi 06-04-2026 par exemple). Fait référence à un cours.
- `Attendance` représente la présence d'un étudiant à une leçon. C’est aussi un pivot.

## Relations

- Un `User` a plusieurs `Course`
- Un `Course` appartient à un `User`
- Un `Student` est inscrit (via `Enrolment`) à plusieurs `Course`
- Un `Course` a plusieurs `Student` inscrits (via `Enrolment`)
- Une `Lesson` appartient à un `Course`
- Un `Course` à plusieurs `Lesson`
- Une `Lesson` est suivie par plusieurs `Student` (via `Attendance`)
- Un `Student` suit plusieurs `Lesson` (via `Attendance`)

### Où sont passés mes pivots ?

Dans Laravel, une convention pratique consiste à nommer les pivots en prenant le nom des deux tables liées dans l'ordre alphabétique, au singulier, séparés par un `_`. C’est une convention, mais rien n'oblige à la suivre. Ma préférence est de nommer les pivots avec un nom qui représente le sens de l'association et me permet de penser un modèle de manière plus expressive aussi pour le pivot. Ainsi :

- `Enrolment` aurait pu s'appeler `course_student`
- `Attendance` aurait pu s'appler `lesson_student`
 
## Limite du modèle et précaution applicative

### Une incohérence possible

La table `attendances` relie un étudiant (`student_id`) à une leçon (`lesson_id`), mais rien dans la base de données n'empêche techniquement d'enregistrer la présence d'un étudiant à une leçon **d'un cours auquel il n'est pas inscrit**.

### Pourquoi la base ne peut pas l'empêcher seule&nbsp;?

Pour vérifier cette cohérence, la base devrait croiser trois tables en même temps : `attendances`, `lessons` et `enrolments`. Les clés étrangères simples ne permettent pas d'exprimer ce type de contrainte triangulaire.

### Ce que l'application doit garantir

Avant d'enregistrer une présence, le code doit vérifier que l'étudiant est bien inscrit au cours auquel appartient la leçon. En Laravel, cette vérification peut se faire dans le contrôleur, avant tout appel à `Attendance::create()`.

```php
// Vérifier que l'étudiant est inscrit au cours de la leçon
$lesson = Lesson::findOrFail($lessonId);
$isEnrolled = $lesson->course->students()->where('student_id', $studentId)->exists();

if (!$isEnrolled) {
    abort(403);
}
```

Cette vérification n'est pas optionnelle : c'est elle qui remplace la contrainte que la base de données ne peut pas exprimer.
