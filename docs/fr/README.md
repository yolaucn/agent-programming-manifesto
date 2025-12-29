# Manifeste de Programmation d'Agents
## Agent Programming Manifesto

> **Ce n'est pas la programmation orientée objet, c'est la programmation orientée agent.**

---

## Article 1 : Priorité aux objectifs, pas aux processus

### Ancien Monde (OOP)
- Je te dis chaque étape comment faire

### Nouveau Monde (Agent)
- Je te dis seulement "quoi faire"

**Transformation Centrale :**
- Le processus n'est plus le cœur du code
- L'objectif devient citoyen de première classe
- Le code passe de "décrire les étapes" à "contraindre l'espace"

> Écrire du code n'est plus écrire un processus, mais écrire "objectif + frontière".

---

## Article 2 : L'incertitude n'est pas un bug, mais une caractéristique système

### Ancien Monde
- Même entrée → doit même sortie
- Inconsistance = erreur

### Monde Agent
- Même entrée → possiblement différents chemins
- La sortie est distribution, pas valeur

**Le paradigme d'ingénierie change en conséquence :**
- Les tests ne sont plus `assert ==`
- Mais **si cela satisfait les contraintes**

> La stabilité vient du feedback, pas de la certitude.

---

## Article 3 : La décision migre de l'appelant à l'intérieur du système

### Dans OOP
```javascript
user.sendEmail()
```

### Dans Système Agent
```
Objectif : notifier l'utilisateur
Jugement : faut-il envoyer un email ?
Choix : email / push / ne rien faire
```

**Changements Clés :**
- Les méthodes ne sont plus "appelées"
- Le comportement est déclenché de manière autonome par l'Agent
- Le contrôle passe de développeur → système

> Tu ne commandes plus le programme, tu entraînes un décideur.

---

## Article 4 : Le Prompt est la nouvelle interface (Nouvelle API)

Dans la programmation Agent :
- **Prompt ≠ texte**
- **Prompt = interface de comportement + injection de vision du monde**

### Le Prompt détermine :
- Limites de capacité
- Cohérence de style
- Tendances de décision

> Le Prompt est la "personnalité + constitution" de l'Agent.

---

## Article 5 : Les outils ne sont pas des fonctions, ce sont des "capacités d'action"

### Ancien Monde
```javascript
fetchData()
```

### Monde Agent
```
Je peux rechercher
Je peux calculer
Je peux écrire des fichiers
```

### L'Outil est :
- Les "membres" de l'Agent
- Extension des capacités
- Peut être raisonné, choisi, combiné

> Les fonctions sont seulement appelées, les outils sont "décidés à utiliser".

---

## Article 6 : Le système est boucle, pas pile d'appels

### La structure centrale n'est plus :
```
appel → retour
```

### Mais :
```
Observer → Penser → Agir → Observer
```

**Caractéristiques :**
- Pas de "fonction de fin"
- Seulement conditions de convergence
- Le programme pense en "courant"

> Le programme a pour la première fois "conscience de processus".

---

## Article 7 : L'échec est information, pas terminaison

### Dans le système Agent :
- Échec d'appel ≠ crash
- Sortie médiocre ≠ arrêter

### L'échec devient :
- Nouvelle observation
- Base pour replanifier

> Les erreurs sont consommées par le système, pas lancées.

---

## Article 8 : Le logiciel commence à avoir une "personnalité"

### Quand tu ajoutes à l'Agent :
- Mémoire à long terme
- Préférences
- Stratégies
- Fonctions de valeur

### Tu obtiens pas un programme, mais :
**Une entité en évolution continue**

C'est pourquoi :
> Deux Agents, même utilisant le même modèle, le comportement divergera graduellement

---

## Article 9 : L'Agent ne remplace pas le code, l'Agent se pose sur le code

### Article très important :
- **Agent ≠ omnipotent**
- Les systèmes déterministes sont toujours importants
- OOP est toujours infrastructure

### L'Agent est :
- Couche d'intention / Couche de décision / Couche d'orchestration

> Le code gère "fiabilité", l'Agent gère "intelligence".

---

## Article 10 : Le logiciel futur est système multi-agent

L'Agent unique est juste le début.

### La vraie forme est :
- Collaboration multi-agent
- Division claire du travail
- Vérification mutuelle

### Comme :
- Un responsable de planification
- Un d'exécution
- Un d'audit
- Un de correction d'erreurs

> Le logiciel évolue de programme à société.

---

## Manifeste Final

### Nous n'écrivons plus les étapes d'exécution, mais concevons les espaces de décision.

### Ce n'est pas la programmation orientée objet, c'est la programmation orientée agent.