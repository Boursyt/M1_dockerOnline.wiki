# Welcome to the M1_dockerOnline wiki!
## Demo du 22 octobre 2024


https://github.com/user-attachments/assets/b561751d-2cdb-4925-ba43-0b7feba0862f


## Technologies utilisées

- Django, un framework web pour Python
- Module API Docker SDK pour Python
- Base de données SQLite
- Serveur Docker externe (Fedora 40 dans un Proxmox)
- HTML/CSS/JS avec templates Django pour l'interface utilisateur.

### Pourquoi Django ?
Django est une technologie moderne, sécurisée et complète, hautement scalable. Il possède des outils intégrés comme l'authentification et le panneau d'administration. De plus, j'ai choisi Django car je souhaitais découvrir ce framework et le projet s'y prête bien.

## Processus de développement
Plutôt agile, afin de pouvoir intégrer de nouvelles idées ou des changements d'architecture. Le développement sera local, avec une infrastructure locale (serveur pour Docker, serveur de test pour le déploiement de l'application). Pendant le développement, il y aura des commits réguliers. Une fois l'application utilisable, j'aimerais intégrer les outils CI/CD de GitHub pour la maintenance et la correction de bugs.  
Tests unitaires et fonctionnels
Mise en place de tests automatisés pour s'assurer que les différentes fonctionnalités (lancement de conteneurs, gestion des utilisateurs, etc.) fonctionnent comme prévu.  
Configuration CI/CD

Le fichier de workflow GitHub Actions (.github/workflows/django.yml) est configuré pour exécuter les tests à chaque push ou pull request sur la branche master.

```yml
name: Django CI

on:
  push:
    branches: [ "master" ]
  pull_request:
    branches: [ "master" ]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      max-parallel: 4
      matrix:
        python-version: ["3.12"]
```
## Fonctionnalités à implémenter

### Authentification & comptes

- Utilisation des outils intégrés à Django, stockage en base de données. Django permet de facilement gerer et interagire avec les utilisateur, avec des outils predefinie comme: ```user.is_authenticated``` ou ```user.is_superuser``` pour le gestion des fonctionnalité administrateurs. 
- La gestion de l'authentification (login et register) est egalement integrer a django. exemple avec ma view qui gère le "login"
```python
def loginForm(request):
    if request.method == 'POST':
        form = AuthenticationForm(request, data=request.POST)
        if form.is_valid():
            username = form.cleaned_data.get('username')
            password = form.cleaned_data.get('password')
            user = authenticate(request, username=username, password=password)
            if user is not None:
                login(request, user)
                return redirect('home')  # Redirect to a home page or dashboard
            else:
                return HttpResponse('Erreur de connexion, essayez encore.')
        else:
            return HttpResponse('Formulaire invalide, essayez encore.')

    form = AuthenticationForm()
    return render(request, 'login.html', {'form': form})
```


### Gestion de Docker

- Lancer un conteneur avec plusieurs options (nom, nom de l'image [DockerHub], redirection de ports, commande, volumes, réseau, etc.).
![Capture d’écran du 2024-10-22 11-44-50](https://github.com/user-attachments/assets/b0983539-52f8-450b-8063-3162fd01710b)
- Lancer un conteneur à partir d'un Dockerfile, ou à partir d'un Docker Compose.
![Capture d’écran du 2024-10-22 11-53-24](https://github.com/user-attachments/assets/2037eb1d-0539-4706-aa4f-65fd05cb8771)

- Accéder au terminal du conteneur, fournir un lien web vers le conteneur (Apache ou Nginx, service web, etc.).


### Interface utilisateur

- Lister les conteneurs lancés ou stoppés (uniquement ceux de l'utilisateur).
- Arrêter/lancer un conteneur, supprimer un conteneur.
![Capture d’écran du 2024-10-22 11-48-40](https://github.com/user-attachments/assets/90e72aa5-63f8-4b20-b2c4-e37a773aab85)
- afficher les ereurs docker en cas de problème de dockerfile/compose ou de mauvais parametres et afficher les logs du conteneurs
![Capture d’écran du 2024-10-22 11-49-17](https://github.com/user-attachments/assets/3ea2c49b-6ccd-4dd5-b9c3-299ed925be89)
![Capture d’écran du 2024-10-22 11-49-43](https://github.com/user-attachments/assets/efea162e-67d8-486f-8c12-073564e2e329)
- raccourcis pour acceder au conteneur "http://moncontainer34.ledomaine.ovh"

### Interface administrateur

- Lister les conteneurs lancés ou stoppés, les volumes (pour tous les utilisateurs).
- Lancer les actions définies dans la partie gestion de Docker.
- Lister les utilisateurs inscrits, en ajouter, en supprimer.

### Monitoring serveur

- Monitoring du serveur Docker via le déploiement d'un service Grafana sur le Proxmox.

### Manipulation des services réseaux

pour le services web utilisant les port 80, on fait une redirection vers les ports 808X. si plus de 10 container, on passes en 8X8X

- Manipuler le DNS pour ajouter en temps réel les URL du type : "http://moncontainer34.ledomaine.ovh". Cela peut poser des problèmes de gestion de la propagation et du cache DNS, il faut donc trouver une autre solution.

- reverse proxy nginx pour redirigé les port 8080 vers le port 80 pour l'utilisateur.

### FrontEnd (UI/UX)
- HTML/CSS/js pour offrir une interface conviviale et ergonomique aux utilisateurs.
- choix darkmod ou lightmod avec JS adapté a l'ensemble du site 

![1](https://github.com/user-attachments/assets/5c677777-2067-47e4-a94a-67ab25677eb5)
![2](https://github.com/user-attachments/assets/0fcdd416-737a-4ebd-be20-fb3bee5c6916)
