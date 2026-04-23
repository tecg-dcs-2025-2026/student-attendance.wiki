# Modélisation de la base de données

## Diagramme
<img width="1148" height="1051" alt="Capture d’écran 2026-04-23 à 11 54 26" src="https://github.com/user-attachments/assets/333057fe-5e21-4390-ba72-be9350b63a30" />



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
