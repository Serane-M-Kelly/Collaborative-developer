# Collaborative Developer

**Développer avec l'IA, sans lui déléguer la compréhension, les décisions ni la responsabilité du résultat.**

Collaborative Developer est un skill autonome pour Claude Code. Il accompagne la création ou la refonte de fonctionnalités, en particulier lors d'un exercice de développement en temps limité ou sur un projet existant.

L'objectif n'est pas de produire le plus de code possible. Il est de comprendre le besoin, construire une solution proportionnée, avancer par résultats vérifiables et permettre à la personne qui développe de comprendre et de piloter le travail de l'IA.

[Consulter les instructions du skill](SKILL.md) · [Fichier brut à télécharger](https://raw.githubusercontent.com/Serane-M-Kelly/Collaborative-developer/main/SKILL.md) · [Documentation Claude Code](https://code.claude.com/docs/en/skills)

## Sommaire

- [Installation](#installation)
- [Première utilisation](#première-utilisation)
- [Principes de collaboration](#principes-de-collaboration)
- [Déroulement du travail](#déroulement-du-travail)
- [Backlog et notes](#backlog-et-notes)
- [Architecture et conventions](#architecture-et-conventions)
- [Conception visuelle et Art Director](#conception-visuelle-et-art-director)
- [Exemple de collaboration](#exemple-de-collaboration)
- [Gestion du temps](#gestion-du-temps)
- [Vérifications et livraison](#vérifications-et-livraison)
- [Reprise, mise à jour et dépannage](#reprise-mise-à-jour-et-dépannage)
- [Limites et état des expérimentations](#limites-et-état-des-expérimentations)

## Installation

### Prérequis

- Claude Code installé et utilisable dans l'environnement de travail.
- Permission de lire le projet et d'exécuter les commandes nécessaires.
- Accès à GitHub pour télécharger le fichier, ou une copie locale du fichier obtenue par un moyen autorisé.

Le skill ne nécessite ni installation npm, ni serveur MCP, ni Universal AI Project Starter, ni Art Director. Il est constitué d'un seul fichier Markdown avec un en-tête YAML. Aucun compte GitHub personnel n'est nécessaire pour télécharger ce fichier public.

### macOS, Linux ou Git Bash

Dans le terminal :

```bash
mkdir -p ~/.claude/skills/collaborative-developer

curl -fL https://raw.githubusercontent.com/Serane-M-Kelly/Collaborative-developer/main/SKILL.md \
  -o ~/.claude/skills/collaborative-developer/SKILL.md
```

La commande de téléchargement remplace une éventuelle version déjà présente. Sauvegarder ses adaptations personnelles avant de la relancer.

### Windows (PowerShell)

```powershell
$skillDir = Join-Path $HOME ".claude\skills\collaborative-developer"
New-Item -ItemType Directory -Force -Path $skillDir | Out-Null

Invoke-WebRequest -Uri "https://raw.githubusercontent.com/Serane-M-Kelly/Collaborative-developer/main/SKILL.md" -OutFile (Join-Path $skillDir "SKILL.md")
```

### Installation manuelle ou hors réseau GitHub

Télécharger [SKILL.md](https://raw.githubusercontent.com/Serane-M-Kelly/Collaborative-developer/main/SKILL.md) depuis un environnement autorisé, puis placer le fichier dans :

```text
~/.claude/
└── skills/
    └── collaborative-developer/
        └── SKILL.md
```

Une installation personnelle rend le skill disponible dans les projets locaux de Claude Code sur cette machine. Pour une installation limitée à un projet, le chemin équivalent est `.claude/skills/collaborative-developer/SKILL.md` à sa racine. Ne pas ajouter ce fichier à un dépôt d'entreprise sans accord. Si Claude Code utilise un répertoire de configuration personnalisé, adapter le chemin.

Sur un poste fourni par une organisation, respecter ses permissions et ses règles de sécurité. Demander l'autorisation avant l'installation ; ne pas contourner les restrictions réseau ou les politiques de Claude Code.

## Première utilisation

Ouvrir le terminal à la racine du **projet sur lequel travailler**, et non à la racine du dépôt du skill.

```bash
claude
```

Dans la conversation Claude Code :

```text
/collaborative-developer
```

L'invocation est volontairement manuelle : `disable-model-invocation: true` empêche Claude de déclencher ce skill de sa propre initiative. Il doit être choisi par l'utilisateur.

S'il ne dispose pas encore de la spécification, Claude demande celle-ci et le temps disponible, sans présenter longuement sa méthode.

Exemple de premier message :

> J'ai deux heures pour moderniser une fonctionnalité existante. La spécification se trouve dans le fichier de consignes fourni. Lis-la et explore uniquement les parties utiles du projet. Je veux comprendre les règles métier, les choix et le découpage avant toute modification.

Il est aussi possible de coller la spécification autorisée directement dans la conversation. Indiquer les contraintes connues : fonctionnalités indispensables, conventions, environnement, interdictions et temps disponible.

## Principes de collaboration

| La personne qui développe | Claude avec Collaborative Developer |
| --- | --- |
| Comprend la demande et fixe les priorités | Explore les sources autorisées et identifie les inconnues |
| Propose ses idées et arbitre les choix | Challenge les idées risquées et explique les compromis |
| Clarifie les règles avec le référent métier | N'invente pas de règle et signale les contradictions |
| Valide le périmètre et le plan | Implémente dans le mandat reçu |
| Participe aux vérifications | Exécute les contrôles possibles et distingue preuves et limites |
| Assume les décisions et la livraison | Rend compte des résultats sans inventer de contributions |

**L'accord n'est pas la compréhension.** Demander une explication, reformuler une décision avec ses propres mots, proposer une alternative ou examiner un fichier reste utile à tout moment.

Quand deux exigences entrent en conflit, l'ordre de priorité est :

1. Exactitude des règles métier et vérification côté serveur.
2. Fonctionnement du parcours principal de bout en bout.
3. Gestion des erreurs et prévention des faux succès.
4. Lisibilité et conventions du code.
5. Finition visuelle.

Une amélioration visuelle ne doit pas sacrifier une règle métier ou une fonctionnalité principale.

### Autorisations

Le premier plan doit être validé avant les modifications. Une fois une tranche autorisée, Claude ne doit pas demander à nouveau les mêmes autorisations, sauf changement significatif ou risque nouveau.

Une nouvelle dépendance, un commit, un push, un déploiement, une modification destructive, une refonte globale ou une action réelle sur un système externe exigent un accord explicite. Une règle ambiguë doit être tranchée par la source métier compétente, pas inventée par Claude.

Les instructions du skill ne constituent pas une barrière de sécurité technique. Les permissions de Claude Code et les règles de l'organisation restent applicables. Ne transférer aucun code, secret, capture ou donnée hors de l'environnement autorisé.

## Déroulement du travail

| Étape | Travail | Résultat attendu |
| --- | --- | --- |
| 1. Comprendre et explorer | Lire la spécification, les fichiers utiles, les contrats et conventions | Besoin compris, questions importantes identifiées |
| 2. Découper et décider | Construire les tranches, leurs critères et dépendances | Backlog validé, prochaine tranche compréhensible |
| 3. Concevoir l'architecture | Répartir les responsabilités, choisir les patterns nécessaires | Solution simple, cohérente avec l'existant |
| 4. Concevoir l'interface | Définir le parcours, la composition et les états utiles | Direction visuelle et interactions justifiées |
| 5. Réaliser et vérifier | Implémenter une tranche convenue, tester ses comportements | Résultat fonctionnel et état de vérification explicite |
| 6. Diagnostiquer et revoir | Chercher les preuves d'un bug, corriger, vérifier les régressions | Défauts traités ou limites documentées |
| 7. Tracer et livrer | Consolider les décisions et preuves réelles | Bilan factuel du travail |

Ces responsabilités s'adaptent à la tâche. Elles ne constituent pas sept cérémonies obligatoires pour une simple correction. Les décisions d'architecture et d'interface peuvent être approfondies au fil des tranches.

```mermaid
flowchart TD
    A["Comprendre le besoin et l'existant"] --> B["Construire le backlog"]
    B --> C{"Plan validé ?"}
    C -->|Non| B
    C -->|Oui| D["Concevoir la prochaine tranche"]
    D --> E["Implémenter dans le mandat convenu"]
    E --> F["Vérifier et actualiser le suivi"]
    F --> G{"Suite autorisée et temps disponible ?"}
    G -->|Oui| D
    G -->|Non| H["Revue finale et bilan"]
```

## Backlog et notes

Une **tranche** est un résultat fonctionnel cohérent et vérifiable. Elle n'est ni un fichier, ni systématiquement une couche technique entière. Une tranche peut contenir du front, du back, des données, une API et des tests.

Le backlog est inspiré du Starter, mais volontairement simplifié : aucun moteur de workflow, fichier JSON de planification ou fichier par tâche.

Avec l'accord de l'utilisateur, le suivi peut être conservé à la racine du projet de travail, ou dans le support imposé par l'équipe.

| Support | Rôle |
| --- | --- |
| `SKILL.md` | Instructions de collaboration, installées dans Claude Code |
| `BACKLOG.md` | Plan, tranches, tâches, dépendances, critères, avancement et vérifications |
| `NOTES.md` | Décisions significatives, auteurs, difficultés, corrections et preuves utiles |

Les deux derniers fichiers sont créés seulement avec accord. Ils ne sont pas fournis dans ce dépôt : leur contenu dépend du projet. Sans autorisation d'écriture, garder le plan dans la conversation. Éviter la duplication entre les deux fichiers.

### Exemple de vue d'ensemble

Exemple fictif d'un outil de suivi des dossiers, sans données réelles :

| Tranche | Objectif | Priorité | Dépendances | État |
| --- | --- | --- | --- | --- |
| 01 | Consulter la liste et le détail | indispensable | aucune | à faire |
| 02 | Relancer un dossier éligible | indispensable | 01 | à faire |
| 03 | Rechercher et filtrer | indispensable | 01 | à faire |
| 04 | Consulter l'historique | indispensable | 02 | à faire |
| 05 | Ajouter un filtre avancé | utile | 02, 03 | reportée |

Les priorités de cet exemple sont illustratives. Elles doivent être définies à partir de la spécification réelle.

### Détail de la prochaine tranche

```markdown
## 02 — Relancer un dossier
Objectif : permettre une relance conforme aux règles métier.
Priorité : indispensable
Dépendances : 01
État : à faire

### Tâches
- [ ] [Données] Conserver la date et l'auteur d'une relance.
- [ ] [Back] Vérifier le statut et le délai autorisé.
- [ ] [API] Exposer la demande de relance et ses réponses.
- [ ] [Front] Afficher le bouton, son indisponibilité et le résultat.
- [ ] [Test] Contrôler les relances autorisées et refusées.

### Critères d'acceptation
- Un dossier éligible peut être relancé.
- Un dossier non éligible est refusé côté serveur.
- Le statut métier est préservé.
- L'interface affiche le résultat confirmé par le serveur.

### Hors périmètre
- Envoi externe réel, non autorisé dans cette simulation.
- Affichage complet de l'historique, prévu en tranche 04.

### Vérifications
- Non exécutées à ce stade.
```

Pour chaque tâche importante de la tranche active, Claude doit rendre accessibles quatre éléments :

- **Quoi ?** Ce qui doit être construit.
- **Pourquoi ?** Le problème ou besoin auquel la tâche répond.
- **Comment ?** L'approche technique envisagée, expliquée simplement.
- **Résultat attendu ?** Ce qui permettra d'observer que la tâche fonctionne.

Exemple : une horloge injectable permet de fournir une date contrôlée au service pendant les tests, plutôt que d'attendre réellement plusieurs jours pour vérifier un délai.

Les catégories `[Front]`, `[Back]`, `[Données]`, `[API]` et `[Test]` aident à repérer les responsabilités. Un schéma Mermaid peut clarifier des dépendances ou un trajet de données. Les tranches futures restent sommaires jusqu'à ce qu'elles deviennent pertinentes.

### Suivre l'avancement

Les états prévus sont : **à faire**, **en cours**, **bloquée**, **réalisée à vérifier**, **vérifiée**, **reportée**.

Une tâche de développement terminée n'est pas une preuve de réussite des tests. Une vérification non exécutée ne doit pas être cochée. Conserver les identifiants des tranches, les acquis et les critères ; ne mettre à jour que les entrées concernées.

Ajouter une idée au backlog ne signifie pas la faire développer immédiatement.

## Architecture et conventions

Les conventions du projet et les instructions de l'environnement priment sur les recommandations du skill. Vue et Node.js sont les stacks pour lesquelles les défauts sont explicitement détaillés ; ils ne sont pas imposés aux autres projets.

| Domaine | Recommandations en l'absence de convention contraire |
| --- | --- |
| Général | Noms explicites, camelCase, PascalCase, constantes métier nommées, fonctions lisibles, commentaires utiles |
| Vue | Vue 3, Composition API, `<script setup>`, props et événements, `computed`, clés stables, appels HTTP centralisés |
| Node/API | Séparation proportionnée du transport HTTP, des règles métier et des données, validation serveur, erreurs stables |
| Données | Relire l'état faisant autorité avant une action ; examiner les répétitions et la concurrence lorsque nécessaire |
| Qualité | Utiliser les outils locaux disponibles, limiter les changements aux fichiers concernés, éviter les secrets dans le code et les logs |

Un pattern doit répondre à un problème identifié. Avant d'ajouter un service, un repository, un composable ou une abstraction, Claude doit expliquer le problème, la solution la plus simple, son bénéfice et son coût.

### Trajet des données : exemple indicatif

```mermaid
flowchart LR
    A["Composant Vue"] --> B["Module API"]
    B --> C["Route HTTP"]
    C --> D["Service métier"]
    D --> E["Données"]
    E --> D
    D --> C
    C --> B
    B --> A
```

Le front déclenche une action et affiche la réponse. Le serveur valide les règles à partir des données faisant autorité. Les couches représentées sont un exemple, pas une architecture imposée.

## Conception visuelle et Art Director

Collaborative Developer intègre des principes de direction artistique : partir de l'usage, formuler un parti pris, hiérarchiser l'information, préserver le contexte de travail et éviter les interfaces décoratives sans fonction.

Exemple : concevoir un écran de gestion comme une file de travail avec un panneau de détail, plutôt qu'un dashboard composé de grandes cartes statistiques.

Avant d'implémenter un choix spatial important, Claude peut proposer un croquis textuel. La conception tient compte de la charte, de la densité, des contenus longs, du clavier, du contraste, et des états chargement, vide, erreur, succès et indisponibilité.

### Utiliser Art Director en complément (facultatif)

[Art Director dans AI-Workflow](https://github.com/Serane-M-Kelly/AI-Workflow/tree/main/agents/ad) peut approfondir la composition et la critique visuelle. Consulter ses propres instructions et installer les références dont il dépend ; ce n'est pas une dépendance de Collaborative Developer ni une intégration automatique.

Pour un exercice court, utiliser Art Director de manière ciblée, seulement si le temps et le périmètre le permettent. Collaborative Developer reste responsable du backlog, de l'implémentation et des vérifications. L'utilisateur arbitre les propositions.

Exemple de demande à Art Director, après son invocation dans l'environnement autorisé :

> Examine l'interface actuelle et propose des améliorations de composition, de hiérarchie et de lisibilité, sans modifier les fonctionnalités, les règles métier ou les interactions existantes. Priorise les corrections selon leur impact et le temps restant. Ne code rien pour le moment. Travaille dans l'environnement autorisé, sans transfert vers un service externe.

Puis, dans le travail avec Collaborative Developer :

> Ajoute uniquement les corrections visuelles que nous avons retenues au backlog. Présente les fichiers concernés, les interactions à préserver et les contrôles à refaire avant de modifier le code.

Si aucun outil de visualisation n'est disponible, une inspection du code ne vaut pas une revue du rendu réel : effectuer les observations manuellement ou signaler les limites. Ne pas prétendre avoir vérifié visuellement un écran non observé.

## Exemple de collaboration

Les règles ci-dessous sont **fictives et établies pour l'exemple**, et ne représentent pas des règles universelles.

**Situation :** un dossier en attente peut être relancé une première fois immédiatement, puis après un délai de sept jours écoulés depuis sa dernière relance. La relance ne change pas le statut du dossier.

| Proposition humaine | Réponse attendue du binôme |
| --- | --- |
| « Je vérifie les sept jours seulement dans Vue. » | Expliquer qu'un appel direct à l'API peut contourner le front ; recommander la validation serveur. |
| « Je crée un statut Relancé. » | Détecter la contradiction avec le statut inchangé ; proposer un indicateur séparé si le besoin est visuel. |
| « Je veux comprendre le service avant de coder. » | Expliquer son rôle à partir du projet et présenter la tâche dans le backlog. |
| « Ajoute un filtre avancé, mais pas maintenant. » | Mettre à jour le backlog sans implémenter la tâche. |
| « Commence seulement la tranche 01. » | Réaliser et vérifier cette tranche, puis s'arrêter. |

### Messages pratiques à réutiliser

| Besoin | Message |
| --- | --- |
| Clarifier | « Quels éléments sont confirmés par la spécification, et lesquels restent des hypothèses ? » |
| Comprendre | « Explique-moi ce qu'on construit, pourquoi, comment et le résultat attendu. » |
| Proposer | « Je pensais utiliser cette approche. Quelles conséquences vois-tu ? » |
| Autoriser | « Je valide ce périmètre. Implémente uniquement la tranche 02. » |
| Contrôler | « Quels tests as-tu réellement exécutés ? Que reste-t-il à vérifier ? » |
| Diagnostiquer | « Ne corrige pas encore : explique le symptôme, l'hypothèse et la preuve. » |
| Prioriser | « Il me reste 30 minutes. Que peut-on reporter sans casser le parcours principal ? » |
| Livrer | « Prépare le bilan factuel à partir des fichiers, du backlog et des preuves disponibles. » |

## Gestion du temps

Pour un exercice de deux heures, le skill conseille environ 20 minutes de compréhension, exploration et planification, puis des tranches fonctionnelles, et une réserve finale de 15 à 20 minutes.

Exemple de répartition adaptable :

| Temps écoulé | Objectif |
| --- | --- |
| 0–20 min | Lire, explorer les fichiers utiles, clarifier et valider le plan |
| 20–100 min | Implémenter et vérifier les tranches prioritaires |
| 100–120 min | Vérifications finales, corrections ciblées, bilan |

Une revue visuelle complémentaire peut être intégrée au temps d'implémentation si les fonctionnalités indispensables sont déjà opérationnelles. Ne pas consommer la réserve finale pour une finition non indispensable.

Communiquer le temps restant à Claude : le skill ne dispose pas d'un chronomètre autonome. Si le temps manque, arbitrer explicitement les reports à partir des dépendances et des conséquences. Une fonctionnalité indispensable inachevée doit être signalée comme telle.

## Vérifications et livraison

Chaque tranche doit être vérifiée selon ses critères d'acceptation : parcours principal, refus pertinents, cas limites et erreurs. Utiliser les outils disponibles dans l'environnement : tests, build, lint, console, réseau, appels API, navigateur ou contrôle humain selon le projet.

Pour une relance avec délai, par exemple : tester le premier appel, un refus avant le délai, l'acceptation à la limite exacte, un statut interdit et des appels répétés. La stratégie contre les doublons dépend du stockage et de l'architecture réelle ; une garantie valable pour un seul processus en mémoire ne vaut pas automatiquement pour une base de données ou plusieurs processus.

### Rapport de fin de tranche

Claude résume en quelques lignes :

- Résultat obtenu et fichiers clés.
- Trajet des données ou décision technique significative.
- Contrôles réussis, en échec ou non exécutés.
- État du backlog, blocages et prochaine étape.

En cas de bug : partir du symptôme, formuler une hypothèse, chercher une preuve, appliquer une correction ciblée et vérifier à nouveau. Après deux tentatives infructueuses sur le même problème, réévaluer le diagnostic. Ne jamais masquer une erreur ou désactiver un contrôle pour faire passer un test.

### Bilan final

Sur demande, le skill prépare un bilan structuré :

1. Objectif et périmètre retenu.
2. Fonctionnalités réalisées et vérifiées, partielles et non réalisées.
3. Choix techniques, patterns et choix d'interface, avec leurs raisons.
4. Difficultés, solutions et blocages.
5. Contribution réelle de l'utilisateur et de l'IA.
6. Vérifications exécutées, résultats et cas non vérifiés.
7. Limites et prochaines étapes.

Ne pas inventer d'intervention humaine, de test ou de preuve. Une auto-revue n'est pas une revue indépendante.

## Reprise, mise à jour et dépannage

### Reprendre un projet

Réinvoquer le skill dans le projet et indiquer les sources de suivi disponibles :

> Reprends le code, la spécification, BACKLOG.md et NOTES.md s'ils existent. Identifie les décisions acquises et l'état réel du travail. Ne recommence pas le cadrage sans raison et ne modifie pas encore le code.

Les documents de suivi aident à reprendre le contexte, mais ne remplacent pas la lecture du code et les preuves. Une ancienne conversation n'est pas nécessairement accessible dans une nouvelle session.

### Mettre à jour

Relancer la commande de téléchargement adaptée au système après avoir sauvegardé toute version personnalisée. Redémarrer Claude Code si nécessaire et invoquer de nouveau le skill. Pour conserver une version reproductible, GitHub permet de consulter le fichier à un commit précis.

### Si la commande n'apparaît pas

| Symptôme | Vérification |
| --- | --- |
| `claude` introuvable | Vérifier l'installation et le terminal utilisé ; suivre les instructions de l'équipe |
| `/collaborative-developer` introuvable | Vérifier le chemin, le nom exact `SKILL.md`, l'en-tête YAML, puis relancer Claude Code |
| Téléchargement impossible | Vérifier l'accès réseau autorisé ou utiliser une copie locale autorisée |
| Claude ne peut pas écrire ou lancer les tests | Respecter les restrictions ; convenir d'une méthode de travail adaptée |
| Rendu inaccessible | Demander les points de contrôle manuels et signaler ce qui n'a pas été vérifié |

Voir la [documentation officielle des skills](https://code.claude.com/docs/en/skills) pour les emplacements et les particularités des différentes versions de Claude Code. Les commandes d'installation ci-dessus visent les sessions locales, pas les environnements cloud.

Après un exercice sur un poste partagé, suivre les instructions de l'équipe concernant le retrait du skill personnel et la conservation des fichiers de travail. Ne pas supprimer les configurations ou données d'entreprise.

## Limites et état des expérimentations

Collaborative Developer guide un modèle : il ne garantit pas mécaniquement que chaque instruction sera respectée. Il ne remplace ni les permissions techniques, ni les tests, ni le référent métier, ni une revue humaine.

Une première expérimentation locale sur une application fictive Vue/Node a permis d'observer le démarrage, l'analyse du besoin, la remise en question d'une validation uniquement côté front, la préservation des règles métier, une proposition d'interface, la réalisation d'une première tranche et la transparence sur les contrôles non effectués. L'amélioration du backlog a également été essayée lors d'une reprise du projet.

Ces observations sont qualitatives. Les rapports de tests de Claude n'ont pas fait l'objet d'une validation indépendante complète, toutes les tranches n'ont pas été réalisées et aucune comparaison contrôlée avec Claude sans skill n'a été effectuée. La compatibilité avec tous les environnements ou toutes les stacks n'est pas établie.

### Inspirations

- [Project Architect](https://github.com/Serane-M-Kelly/AI-Workflow/tree/main/agents/pa) : cadrage du besoin et arbitrages.
- [Art Director](https://github.com/Serane-M-Kelly/AI-Workflow/tree/main/agents/ad) : conception intentionnelle et revue visuelle.
- [Universal AI Project Starter](https://github.com/Serane-M-Kelly/Universal-Ai-Project-Starter) : découpage, architecture, backlog et vérification.

Ces projets inspirent la méthode. Ils ne sont pas requis pour faire fonctionner le skill.

---

**À retenir : comprendre, proposer, décider, développer, vérifier. L'IA est un binôme ; le pilotage reste humain.**
