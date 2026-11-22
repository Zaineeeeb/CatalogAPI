# TP n°1 - Culture DevOps & Conteneurisation avec Docker (`ProductCatalog.Api`)

## 1. Mesure et Observation (Pilier *Measurement* de CALMS)

![Observation docker stats](image.png)
### Comparaison de la consommation des deux conteneurs (`docker stats`)

| Métrique | Conteneur API (`catalog-api`) | Conteneur BD (`catalog-db`) |
| :--- | :--- | :--- |
| **CPU %** | `0.01 %` | `3.55 %` |
| **Mémoire utilisée** | `138.3 MiB` (`3.66 %`) | `878.4 MiB` (`42.89 %` / limite `2 GiB`) |
| **Réseau (NET I/O)** | `98.8 kB / 621 kB` | `1.7 MB / 374 kB` |
| **Disque (BLOCK I/O)** | `106 MB / 0 B` | `1.41 GB / 47.8 MB` |
| **Nombre de processus (PIDS)** | `25` | `179` |

Le conteneur SQL Server (`catalog-db`) consomme nettement plus de ressources que l’API : environ **6,3 fois plus de mémoire vive** (~`878.4 MiB` contre ~`138.3 MiB`), un trafic disque (`BLOCK I/O`) beaucoup plus élevé (`1.41 GB` lus contre `106 MB`) et près de **7 fois plus de processus/threads** (`179` PIDS contre `25`). Cela s’explique par le fonctionnement d’un SGBD qui maintient un *buffer pool* en RAM, gère les journaux de transactions et effectue des accès disque persistants, tandis que la Minimal API ASP.NET Core reste légère et *stateless*.

### Importance de la mesure dans une démarche DevOps
Dans le modèle CALMS, la mesure (*Measurement*) permet de piloter l’infrastructure et le cycle de vie applicatif par des **données factuelles** :
* Détecter rapidement les dérives de performance (fuites mémoire, pics CPU) avant la mise en production.
* Dimensionner efficacement les ressources (limites mémoire/CPU, *autoscaling*) pour maîtriser les coûts.
* Mesurer l’impact réel de chaque déploiement sur la stabilité et la réactivité du service.

### Trois métriques clés à suivre dans une chaîne DevOps
1. **Latence des endpoints et taux d’erreurs HTTP** : mesure la qualité de service perçue par les utilisateurs.
2. **Durée des pipelines CI/CD et fréquence de déploiement (métrique DORA)** : évalue l’efficacité de l’automatisation et la vélocité de livraison.
3. **Utilisation mémoire/CPU et IOPS de la base de données** : permet d’anticiper la saturation du stockage et du SGBD avant une panne.

### Pourquoi dissocier un simple ping de port d’un healthcheck applicatif ?
Un test de port TCP (ex. port `1433` ou `8080`) vérifie uniquement qu’un processus écoute sur le réseau, **sans garantir que le service est opérationnel** :
* SQL Server ouvre son port avant d’avoir terminé l’initialisation ou la récupération des bases de données.
* L’API peut répondre sur son port HTTP alors que sa connexion vers la base de données est rompue.

Un **healthcheck applicatif** (ex. `sqlcmd -Q "SELECT 1"` pour la BD ou `GET /health` pour l’API) vérifie le bon fonctionnement interne du moteur et de ses dépendances avant d’autoriser le démarrage des services dépendants (`condition: service_healthy`) ou l’envoi du trafic utilisateur.

---

## 2. Automatisation et Lean

![Dockerfile multi-stage et USER app](image-1.png)

Le **multi-stage build** sépare l’étape de compilation (`FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build`) de l’étape d’exécution (`FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base`) dans un même `Dockerfile` :
* **Suppression des dépendances locales :** Toute la restauration NuGet et la compilation s’exécutent dans un conteneur SDK isolé. Ni le poste développeur ni l’agent CI/CD n’ont besoin d’installer le SDK .NET spécifique en local, garantissant des builds reproductibles.
* **Réduction du gaspillage disque et réseau (*Lean*) :** L’image finale ne récupère que les binaires publiés (`COPY --from=publish /app/publish .`), en éliminant le SDK, les sources, les caches NuGet et les fichiers intermédiaires (`obj/`, `bin/`). Les images poussées vers le registre Docker et téléchargées lors des déploiements sont beaucoup plus légères, ce qui réduit la bande passante, le stockage et le temps de déploiement en CI/CD.

---

## 3. Sécurité

L’instruction `USER app` exécute le processus applicatif (`dotnet ProductCatalog.Api.dll`) avec un **compte utilisateur non privilégié** (principe du moindre privilège), au lieu de l’utilisateur `root` par défaut.

**Risque limité en cas d’exploitation d’une faille :**
Si une vulnérabilité applicative (ex. exécution de code à distance / RCE) est exploitée dans l’API, l’attaquant est confiné aux droits restreints de l’utilisateur `app`. Cela l’empêche d’installer des outils système, de modifier les fichiers protégés du conteneur ou de faciliter une élévation de privilèges vers l’hôte en cas d’évasion de conteneur (*container escape*).

---

## 4. Analyse d’images

![Taille image docker images](image-2.png)
![Taille image Docker Desktop](image-3.png)
![Taille image Docker Desktop](image-4.png)

### Comparaison des tailles
* **Image SDK de référence (`mcr.microsoft.com/dotnet/sdk:8.0`) :** ~**800 à 900 Mo**
* **Image finale obtenue (`productcatalog-api:1.0`) :**
  * **`125 MB`** en taille de contenu OCI
  * **`454 MB`** 

### Justification de cet écart
L’image `sdk:8.0` intègre l’ensemble de l’outillage de développement et de compilation (compilateur Roslyn, MSBuild, CLI `dotnet`, NuGet, bibliothèques de build).
Grâce au **multi-stage build**, l’image finale s’appuie uniquement sur `mcr.microsoft.com/dotnet/aspnet:8.0`, qui ne contient que le **runtime .NET et ASP.NET Core** nécessaires pour exécuter l’application déjà compilée (`/app/publish`). Toutes les couches liées au SDK sont écartées de l’image finale, ce qui réduit fortement sa taille et sa surface d’attaque.

---
