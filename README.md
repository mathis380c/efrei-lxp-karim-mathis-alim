# Agentic Payments - Equipe karim-mathis-alim

Ce dépôt est le dépôt d'équipe de la semaine Agentic Payments à l'EFREI. Il est fondé sur le kit de démarrage public et contient ce que l'équipe écrit elle-même : son service payant, son acheteur, son agent et sa documentation.

## But du projet

Le but est de faire aboutir des paiements entre un acheteur et un vendeur, d'abord sur le réseau local du kit (sans connexion), puis sur le réseau de test `base-sepolia` (jetons sans valeur). Le protocole utilisé est x402 : le vendeur expose une ressource payante qui répond 402 si elle n'est pas payée, l'acheteur signe une autorisation de paiement avec son portefeuille de test, et le facilitator vérifie et règle le paiement.

## Notre service

Ce que vend notre vendeur, à quelle adresse et à quel prix, et à qui il peut servir.

Le vendeur de l'équipe expose une route gratuite et une route payante. Le prix, le port et l'adresse du facilitator se règlent dans `equipe/reglages.toml` sans toucher au code. Le vendeur n'écoute que sur la machine (`127.0.0.1`).

## Notre agent

La mission que l'on confie à l'agent, ses outils, et ce que l'on a changé dans `equipe/agent.py`.

L'agent est un modèle de langage auquel l'équipe prête deux outils : `consulter` (demande une ressource sans jamais payer) et `payer` (obtient une ressource et la paie si elle est payante). Le modèle choisit l'outil, l'adresse et le moment de s'arrêter. Il ne voit ni la clé du modèle ni la clé du portefeuille.

## Ce que coûte une mission

Pour une mission type, ce que dit la ligne de bilan de `uv run kit agent` : requêtes au modèle, jetons d'entrée et de sortie, montant payé.

Chaque requête au modèle se paie sur la cagnotte de l'équipe, tenue par l'animateur hors du dépôt. Le modèle et les deux bornes (`tours_max`, `jetons_de_sortie_max`) se règlent dans la rubrique `[agent]` de `equipe/reglages.toml`.

## Rejouer notre démonstration

Les commandes, dans l'ordre, qui rejouent la démonstration depuis un clone neuf de ce dépôt, et ce qu'elles doivent afficher.

```
uv run kit installer
uv run kit portefeuille creer acheteur
uv run kit portefeuille creer vendeur
uv run kit portefeuille doter acheteur 5 --reseau local
uv run kit controle --hors-ligne
uv run kit essai
```

Pour l'agent :

```
uv run kit cle
uv run kit essai --agent
```

## Démarrer rapidement

1. Cloner ce dépôt dans ton dossier personnel, hors d'un dossier synchronisé (OneDrive, iCloud).
2. Depuis le dossier du dépôt : `uv run kit installer`.
3. Créer les deux portefeuilles : `uv run kit portefeuille creer acheteur` et `uv run kit portefeuille creer vendeur`.
4. Doter l'acheteur sur le réseau local : `uv run kit portefeuille doter acheteur 5 --reseau local`.
5. Vérifier : `uv run kit controle --hors-ligne` (dernière ligne : `RÉUSSITE`).
6. Voir un paiement aboutir : `uv run kit essai`.

## Règles de ce dépôt

- Tout en français : code, noms, commentaires, messages. Les noms de fichiers, de dossiers, de fonctions et de variables sont en minuscules, sans accent ni espace.
- Ne pas modifier `kit/` : il appartient au kit et est gelé.
- `equipe/`, `equipe.toml`, `README.md` et `JOURNAL.md` appartiennent à l'équipe.
- Un commit par chantier, message en français à l'infinitif. `git add` avec des chemins explicites, jamais `-A`, jamais `-a`, jamais `.`.
- Aucun secret dans le dépôt : la clé du modèle et les clés des portefeuilles vivent hors du dépôt.
