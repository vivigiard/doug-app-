# Doug Training - Instructions

Bonjour ! Ce fichier vous explique comment faire fonctionner l'application.

## Comment ajouter votre Clé API Google

Cette application a besoin d'une clé API de Google pour fonctionner. Pour la garder en sécurité, nous utilisons les "Variables d'Environnement" (ou "Secrets").

**Instructions :**

1.  **Ne modifiez pas le code.** Vous n'avez pas besoin de créer de nouveau fichier ou de coller votre clé directement dans le code.
2.  **Utilisez l'interface de votre hébergeur (comme la plateforme sur laquelle vous êtes) :**
    *   Cherchez une section "Settings" (Paramètres).
    *   À l'intérieur, trouvez "Environment Variables" (Variables d'environnement) ou "Secrets".
    *   Créez une nouvelle variable :
        *   **Nom :** `API_KEY`
        *   **Valeur :** Collez votre clé API ici (celle qui commence par `AIza...`)
3.  **Sauvegardez.** L'application devrait se mettre à jour et utiliser la clé automatiquement.

C'est la méthode la plus simple et la plus sécurisée.