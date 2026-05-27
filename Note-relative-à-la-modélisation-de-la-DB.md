# Le modèle de l'application

<img width="993" height="852" alt="Capture d’écran 2026-05-27 à 21 09 36" src="https://github.com/user-attachments/assets/56cc3f08-d96f-403f-854b-bd0532d21235" />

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
