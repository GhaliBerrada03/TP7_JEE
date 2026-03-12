# 🎓 Student Management API

API REST Spring Boot pour la gestion des étudiants.

## ✅ Prérequis
- ☕ Java 17
- 📦 Maven
- 🐬 MySQL (XAMPP)

## 🚀 Lancement
1. ▶️ Démarrer MySQL dans XAMPP
2. ▶️ Lancer l'application via `Start.java`
3. 🌐 L'API est accessible sur `http://localhost:8081`

## 📡 Endpoints

| Méthode | URL | Description |
|--------|-----|-------------|
| 🟢 GET | /students/all | 📋 Liste tous les étudiants |
| 🟢 GET | /students/count | 🔢 Compte les étudiants |
| 🟢 GET | /students/byYear | 📅 Étudiants par année de naissance |
| 🟡 POST | /students/save | ➕ Ajouter un étudiant |
| 🔴 DELETE | /students/delete/{id} | 🗑️ Supprimer un étudiant |

## 📝 Exemple POST /students/save
```json
{
  "nom": "BERRADA",
  "prenom": "Ghali",
  "dateNaissance": "2003-06-27"
}
```

## 🗂️ Structure du projet
- 🎮 `controllers/` - StudentController
- 🏷️ `entities/` - Student
- 🗄️ `repositories/` - StudentRepository
- ⚙️ `services/` - StudentService

## Test Start
![img.png](img.png)

## Test des endpoints REST

![img_1.png](img_1.png)

## Test du comptage des étudiants (GET)
![img_4.png](img_4.png)
![img_2.png](img_2.png)

## Test du nombre d’étudiants par année de naissance (GET)
![img_3.png](img_3.png)
## Tests unitaires avec JUnit 5 et Mockito
![img_5.png](img_5.png)
## Intégration de Swagger

![img_6.png](img_6.png)