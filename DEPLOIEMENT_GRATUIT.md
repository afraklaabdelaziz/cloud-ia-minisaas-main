# Déployer CLIA gratuitement pour une démonstration

Ce guide concerne le portail de démonstration fourni dans `services/api-gateway/local_server.py`.
Il permet de publier le portail `/demo`, le studio `/3d` et les API de démonstration sur Render.

## 1. Ce que couvre cette version

- Portail web CLIA et studio 3D servis par le même processus Python.
- API de démonstration et modules ML/FinOps utilisés par le portail.
- Démarrage compatible avec le port dynamique fourni par Render (`PORT`).
- Contrôle de santé sur `/healthz`.

## 2. Déploiement Render

1. Déposer le projet dans un dépôt GitHub privé ou public (sans fichier `.env`, mot de passe réel ni facture réelle).
2. Ouvrir https://render.com/ et connecter le dépôt GitHub.
3. Dans Render, choisir **New → Blueprint** et sélectionner le dépôt qui contient `render.yaml`.
4. Vérifier le service `clia-demo`, puis lancer le déploiement.
5. À la fin, ouvrir l'URL `onrender.com` fournie par Render.
6. Vérifier `/healthz`, `/demo` et `/3d`.

Le service gratuit Render peut s'endormir après une période d'inactivité et prendre un moment à redémarrer. Son système de fichiers est éphémère : les fichiers déposés et données écrites localement ne doivent pas être considérés comme persistants. Cette configuration est pour une démonstration pédagogique, pas pour des données réelles ni un SaaS de production.

## 3. Dépendances

Le fichier `deploy/requirements-render.txt` regroupe les dépendances nécessaires au portail de démonstration et aux modules ML chargés par `CLIAGatewayService`. Le benchmark INT8 fourni est calculé avec NumPy ; ONNX Runtime n'est pas nécessaire au démarrage actuel du portail.

## 4. Important : Keycloak et SSO

Cette configuration ne branche pas encore le portail sur Keycloak. Le serveur `local_server.py` génère des JWT locaux de démonstration ; les variables `CLIA_OIDC_ISSUER` et `CLIA_OIDC_CLIENT_ID` ne sont pas lues par ce serveur. Ajouter ces deux variables dans Render ne suffit donc pas à activer le SSO.

Pour un vrai SSO, il faut une instance Keycloak joignable publiquement en HTTPS, un client OIDC correctement configuré (URL de redirection et origine web), puis remplacer le flux de connexion local du portail par le flux Authorization Code avec PKCE et valider les JWT côté API via l'émetteur/JWKS Keycloak. Il faut également une base persistante pour Keycloak. Ne pas exposer le compte admin Keycloak ni utiliser le mode `start-dev` en production.

## 5. Données et sécurité

- Utiliser uniquement les comptes et documents fictifs fournis pour la démonstration.
- Ne pas téléverser de vraies factures, pièces d'identité ou données personnelles.
- Ne pas committer `.env`, secrets, certificats ou clés privées.
- Le stockage local du service gratuit n'est pas persistant ; une base et un stockage objet persistants sont nécessaires pour une vraie exploitation.

## 6. Lancement local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r deploy/requirements-render.txt
python services/api-gateway/local_server.py --host 127.0.0.1 --port 8000
```

Puis ouvrir `http://127.0.0.1:8000/demo` et `http://127.0.0.1:8000/3d`.
