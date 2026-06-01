# Number Book

Application Android de gestion de contacts avec synchronisation serveur via API REST.

## Architecture

```
lab20/
├── numberbook-api/          # Backend PHP
│   ├── config/Database.php
│   ├── model/Contact.php
│   ├── service/ContactService.php
│   ├── api/
│   │   ├── insertContact.php
│   │   ├── getAllContacts.php
│   │   └── searchContact.php
│   └── database.sql
├── NumberBook/               # Application Android
│   ├── app/src/main/java/com/example/numberbook/
│   │   ├── MainActivity.java
│   │   ├── Contact.java
│   │   ├── ApiResponse.java
│   │   ├── ContactApi.java
│   │   ├── RetrofitClient.java
│   │   └── ContactAdapter.java
│   └── app/src/main/res/layout/activity_main.xml
└── README.md
```

## Prérequis

- **Serveur** : PHP 7.4+ avec PDO MySQL, MySQL 5.7+
- **Android** : Android Studio, SDK 34, Gradle 8.2
- **Émulateur/Appareil** : Android 5.0+ (API 21)

## Installation — Backend

1. Placer le dossier `numberbook-api/` dans le répertoire web (ex: `htdocs/`, `/var/www/html/`).

2. Créer la base de données :
```sql
mysql -u root -p < numberbook-api/database.sql
```

3. Adapter les identifiants MySQL dans `numberbook-api/config/Database.php` si nécessaire.

4. Vérifier que l'API répond :
```
http://192.168.1.10/numberbook-api/api/getAllContacts.php
```

> **Note** : Remplacer `192.168.1.10` par l'IP de votre serveur.

## Installation — Android

1. Ouvrir le dossier `NumberBook/` dans Android Studio.

2. Modifier `RetrofitClient.java` avec l'IP de votre serveur :
```java
private static final String BASE_URL = "http://192.168.1.10/numberbook-api/api/";
```

3. Synchroniser Gradle et lancer l'application.

## Utilisation

1. **Charger les contacts** — L'application demande la permission `READ_CONTACTS`, puis affiche la liste des contacts du téléphone.

2. **Synchroniser** — Envoie tous les contacts affichés vers le backend via Retrofit.

3. **Rechercher** — Saisir un nom ou numéro pour interroger la base distante.

## Fonctionnement technique

### Backend

| Fichier | Endpoint | Méthode | Description |
|---------|----------|---------|-------------|
| `insertContact.php` | `insertContact.php` | POST | Insère un contact (JSON) |
| `getAllContacts.php` | `getAllContacts.php` | GET | Récupère tous les contacts |
| `searchContact.php` | `searchContact.php?keyword=` | GET | Recherche par nom/téléphone |

### Android

| Classe | Rôle |
|--------|------|
| `Contact.java` | Modèle Java mappé sur le JSON du backend |
| `ApiResponse.java` | Réponse JSON de l'insertion |
| `ContactApi.java` | Interface Retrofit (définit les endpoints) |
| `RetrofitClient.java` | Singleton Retrofit avec Gson |
| `ContactAdapter.java` | Adapter RecyclerView |
| `MainActivity.java` | Point d'entrée et logique métier |

### Flux de données

```
[Android] → ContentResolver → ContactsContract → List<Contact>
         → Retrofit (POST JSON) → insertContact.php → PDO → MySQL
         → Retrofit (GET) → searchContact.php ← PDO ← MySQL
```

## Dépendances Android

```gradle
retrofit:2.11.0 + converter-gson:2.11.0   # Appels HTTP + JSON
recyclerview:1.3.2                        # Liste performante
material:1.11.0                           # Material Design
appcompat:1.6.1                           # Compatibilité AndroidX
```

## Permissions

```xml
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.INTERNET" />
```

`android:usesCleartextTraffic="true"` est activé dans le manifest pour autoriser HTTP en local.

## Structure de la base

```sql
CREATE TABLE contact (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    phone VARCHAR(50) NOT NULL,
    source VARCHAR(50) DEFAULT 'mobile',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## Questions de compréhension

1. **ContentResolver** — Point d'accès unifié aux données système Android (contacts, calendrier, etc.).
2. **READ_CONTACTS** — Permission dangereuse nécessaire pour lire les données personnelles des contacts.
3. **RecyclerView vs ListView** — RecyclerView est plus performant (ViewHolder pattern obligatoire, animations natives).
4. **Retrofit** — Bibliothèque de typage sécurisé pour les appels HTTP REST, avec conversion JSON automatique.
5. **enqueue() vs synchrone** — enqueue() est asynchrone et évite de bloquer le thread UI.
6. **JSON** — Format d'échange léger, universellement supporté entre mobile et serveur.
7. **Numéro en chaîne** — Un numéro peut contenir `+`, `(`, `)`, espaces, tirets.
8. **Requêtes préparées** — Protection contre les injections SQL et meilleures performances.

## Extensions possibles

- Suppression / mise à jour d'un contact distant
- Authentification utilisateur
- Sauvegarde locale avec Room
- Synchronisation bidirectionnelle
- Recherche instantanée avec filtrage local
- Détection des doublons
- ProgressBar et feedback utilisateur

## Licence

Projet pédagogique — Lab 20 : Programmation Mobile Android avec Java.
