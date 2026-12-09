# Jour 1 — Conception et création des réseaux virtuels

**Date :** lundi 7 décembre 2026
**Étape du sujet couverte :** 1. Créer deux VNet représentant les environnements dev et prod.

## 1. Objectif du jour

- Définir l'architecture et le plan d'adressage.
- Créer le groupe de ressources qui contiendra tout le projet.
- Créer les deux réseaux virtuels `vnet-dev` et `vnet-prod` avec leur sous-réseau.

## 2. Choix de conception

| Élément | Choix | Justification |
|---|---|---|
| Région | Sweden Central | Même région pour les deux VNet : latence minimale, pas de coût de peering inter-régions |
| Groupe de ressources | `rg-projet4-vnet` | Regroupe toutes les ressources ; suppression en une fois à la fin |
| Convention de nommage | `<type>-<env>-<rôle>` | Recommandation Microsoft (Cloud Adoption Framework) |
| Espaces d'adresses | 10.10.0.0/16 et 10.20.0.0/16 | Plages privées, **sans chevauchement** (obligatoire pour le peering) |
| Sous-réseaux | /24 | 251 adresses utilisables : largement suffisant, laisse de la place pour d'autres sous-réseaux |

## 3. Réalisation

### 3.1 Groupe de ressources

![Création du groupe de ressources](captures/jour1-01-resource-group.png)

### 3.2 Réseau virtuel dev

| Paramètre | Valeur |
|---|---|
| Nom | `vnet-dev` |
| Espace d'adresses | 10.10.0.0/16 |
| Sous-réseau | `snet-dev-app` — 10.10.1.0/24 |

![vnet-dev — vue d'ensemble](captures/jour1-02-vnet-dev-overview.png)

![vnet-dev — sous-réseaux](captures/jour1-02b-vnet-dev-subnets.png)

### 3.3 Réseau virtuel prod

| Paramètre | Valeur |
|---|---|
| Nom | `vnet-prod` |
| Espace d'adresses | 10.20.0.0/16 |
| Sous-réseau | `snet-prod-app` — 10.20.1.0/24 |

![vnet-prod — récapitulatif avant création](captures/jour1-03-vnet-prod-review.png)

### 3.4 Résultat

![Contenu du groupe de ressources](captures/jour1-04-rg-contenu.png)

## 4. Vérification

- [x] Les deux VNet apparaissent dans `rg-projet4-vnet` (Sweden Central)
- [x] Les espaces d'adresses ne se chevauchent pas (10.10.0.0/16 et 10.20.0.0/16)
- [x] Chaque VNet contient son sous-réseau (251 adresses utilisables : Azure en réserve 5 par sous-réseau)
- [x] Aucun peering configuré, aucun NSG associé (état de départ voulu)

À ce stade, les deux VNet sont **totalement isolés** : aucune communication n'est possible entre eux (sera démontré au jour 2).

## 5. Ce que j'ai appris

- Un **groupe de ressources** sert de dossier : il regroupe toutes les ressources du projet et permet de tout supprimer en une seule fois à la fin.
- Deux VNet sont **isolés par défaut** : sans configuration supplémentaire, aucune communication n'est possible entre eux.
- Pour pouvoir appairer deux VNet plus tard, leurs plages d'adresses **ne doivent pas se chevaucher** (10.10.0.0/16 et 10.20.0.0/16).
- Azure **réserve 5 adresses** dans chaque sous-réseau : un /24 offre donc 251 adresses utilisables au lieu de 256.

## 6. Prochaine étape (jour 2)

Déployer une machine virtuelle de test dans chaque VNet et vérifier qu'elles ne communiquent pas.
