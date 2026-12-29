# Plateforme qualité ISO/IEC 17025 sous Notion et n8n

Une plateforme qui transforme chaque échéance qualité d'un laboratoire d'essais en tâche attribuée, suivie, puis archivée.

Retrouver le projet sur mon portfolio : **[QMS Platform](https://sebastienoger.ca/projets/quality-management-system)**

> **Statut : non retenue.** J'ai présenté la plateforme à la direction, puis aux équipes. Elle n'a pas été retenue pour déploiement, pour des raisons budgétaires. Ce dépôt en documente la conception et en publie les automatisations.

![Vue des tâches récurrentes : type, responsable, fréquence, équipe et priorité](screenshots/master-taches_automatisation-de-taches.png)

**38 bases Notion reliées · 16 workflows n8n · 302 heures de développement en 5 mois**

[▶ Présentation en vidéo](https://youtu.be/8AHTXgseMW4) · [Architecture](docs/01-architecture-back-end.md) · [Workflows](docs/02-workflows-n8n.md) · [Correspondance ISO/IEC 17025](docs/04-iso-17025-mapping.md) · [Exports JSON](exports/workflows/README.md)

## Le problème

Un appareil de mesure arrive à sa date d'étalonnage. L'échéance est dans un tableur, le certificat du fournisseur dans un courriel, la procédure dans un dossier partagé. Une seule personne sait relier les trois. Si elle est absente, l'échéance passe.

Dans un laboratoire accrédité de 15 à 20 personnes, la même situation se répète pour les certificats, les audits, les achats et les formations. Il faut pourtant pouvoir montrer, à tout moment, qui a fait quoi et quand.

## La solution

Tout ce qui demande une action arrive au même endroit : une base unique, *Master Tâches*. Un étalonnage, un certificat à vérifier, un audit ou une formation y devient une tâche, avec un responsable, une équipe, un approbateur et une date.

Prenons l'étalonnage :

1. n8n lit la base des équipements et repère l'échéance qui approche.
2. Il crée la tâche et l'attribue selon le type de poste, pas selon le nom d'une personne.
3. L'équipe réalise l'étalonnage, l'approbateur le valide.
4. La clôture recalcule la prochaine échéance de l'appareil.
5. La tâche terminée est archivée avec son contenu.

Les certificats, le calendrier qualité et les tâches récurrentes passent par la même base, avec les mêmes statuts et le même archivage. Il n'y a donc qu'un cycle de vie à comprendre et à maintenir. Seule la clôture varie : pour un certificat, elle rouvre la fiche au prochain contrôle, sans calculer de date.

![Workflow 06 : à la clôture d'une tâche, un aiguillage par catégorie met à jour la fiche d'origine](screenshots/workflow-n8n_wf06-remise-a-jours-des-plannings.png)

## Mon rôle

J'ai lancé ce projet de ma propre initiative, comme solution de transition en attendant un logiciel métier. J'ai :

- défini le modèle de données et la règle centrale : une seule base pour toutes les actions ;
- construit les bases, les vues par rôle et les formulaires dans Notion ;
- construit les workflows et hébergé n8n sur un serveur privé ;
- relié chaque composant aux exigences de la norme, manques compris ;
- chiffré les coûts, les gains attendus et les risques pour la direction.

L'IA m'a aidé à écrire le code des workflows et la documentation. J'ai défini la logique et validé le résultat.

## Comment c'est construit

**Notion** porte les données et les écrans : 38 bases réparties en 9 domaines, et 6 menus. Chacun voit ce qui concerne son rôle.

![Bibliothèque : les normes se filtrent par métal, alliage ou accréditation](screenshots/documentation_bibliotheque-de-la-compagnie.png)

**n8n** fait circuler l'information, de deux façons :

- **à date fixe**, pour ce qu'on oublie : équipements, certificats, tâches récurrentes, calendrier qualité, archivage ;
- **au clic**, pour ce qu'on décide : bon de commande, réception, nouvelle version d'un document, inscription à une formation.

J'ai choisi n8n parce qu'une automatisation Notion ne pouvait pas en déclencher une autre. Avec n8n, un workflow en appelle un autre et les étapes s'enchaînent sans reprise manuelle.

Deux **agents Notion AI** complètent l'ensemble : l'un aide à planifier les tâches, l'autre à retrouver un document. Le premier n'agit que sur les tâches où l'utilisateur a un rôle ([détail](docs/06-agents-ia.md)).

## Vérification et données

- Sept workflows écrivent un journal d'exécution : durée, actions réussies, actions en échec et étapes concernées.
- Les 25 exports ne contiennent ni donnée d'exécution ni secret. Les identifiants de bases et les adresses d'appel y sont remplacés par des repères, comme `{{WEBHOOK_PATH_WF06_NAMED}}`.
- Le sous-workflow de journalisation, commun à ces sept workflows, n'est pas exporté.

## Limites

- La plateforme contribue à la maîtrise d'un système qualité. Elle ne garantit ni la conformité à la norme ni l'accréditation.
- Trois exigences restent à formaliser : travail non conforme (§7.10), actions correctives (§8.7) et registre de risques (§8.5).
- Notion n'offre pas de SQL. Des indicateurs de direction demanderaient un outil d'analyse externe.
- Les gains financiers présentés à la direction sont des [projections](docs/07-analyse-valeur.md), pas des résultats mesurés.

## Explorer le dépôt

Les exports s'importent dans n8n, mais ne fonctionnent pas seuls : il faut recréer les bases Notion, les accès et les repères. Ils servent surtout à lire la logique, nœud par nœud.

- En vidéo : [tâches](https://youtu.be/NJMF1m_C7qQ), [formations](https://youtu.be/NXGGmjdkIiE), [documents](https://youtu.be/EjH6szkbJ3w), [achats](https://youtu.be/TiAE6TcnOb0).
- [Processus clés](docs/03-processus-cles.md) : achats, documents, équipements, formation.
- [Formation et accueil des employés](docs/05-formation-rh.md).
- [Suivi du projet](docs/08-suivi-du-projet.md) : heures et répartition de la charge.
- [Diagrammes](diagrams/) des principaux cycles.

---

## Contact

[Sébastien Oger sur LinkedIn](https://www.linkedin.com/in/s%C3%A9bastien-oger-49009382)

*Notion et n8n sont des marques de leurs détenteurs respectifs. Ce projet est indépendant de ces sociétés.*
