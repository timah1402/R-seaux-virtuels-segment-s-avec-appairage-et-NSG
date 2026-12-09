# Jour 3 — Appairage (peering) et règles NSG

**Date :** mercredi 9 et jeudi 10 décembre 2026
**Étapes du sujet couvertes :** 3. Configurer un appairage de VNet · 4. Définir des règles NSG limitant les flux au strict nécessaire.

## 1. Objectif

- Relier vnet-dev et vnet-prod par un appairage (peering).
- Constater qu'après le peering, **tout** le trafic passe entre les deux environnements.
- Ajouter des NSG pour n'autoriser que le strict nécessaire.

## 2. Appairage des réseaux virtuels

Le peering est créé depuis vnet-dev (Settings → Peerings → Add). Le portail crée **les deux liens en une seule fois**, un dans chaque sens :

| Lien | Sur le réseau | Vers | Accès autorisé |
|---|---|---|---|
| `peer-dev-to-prod` | vnet-dev | vnet-prod | ✅ |
| `peer-prod-to-dev` | vnet-prod | vnet-dev | ✅ |

Options laissées **désactivées** : trafic transféré (forwarded traffic) et passerelle (gateway). Elles servent à des architectures avec routeur ou VPN central, inutiles ici. Les désactiver respecte le principe du moindre privilège.

![Formulaire de peering — lien distant](captures/jour3-01-peering-formulaire.png)

![Formulaire de peering — lien local](captures/jour3-01b-peering-formulaire-suite.png)

### Statut du peering

Le peering est actif : **Peering state : Connected** et **Peering sync status : Fully Synchronized**.

![Peering connecté](captures/jour3-02-peering-connected.png)

## 3. Test après peering (sans NSG)

Le même script que le jour 2 est relancé depuis vm-dev :

![Test après peering depuis vm-dev](captures/jour3-03-test-apres-peering.png)

| Test depuis vm-dev | Avant peering (jour 2) | Après peering |
|---|---|---|
| Ping vers vm-prod (10.20.1.4) | ❌ 100 % packet loss | ✅ 0 % packet loss (~2 ms) |
| HTTP vers vm-prod (10.20.1.4) | ❌ Pas de connexion | ✅ « Serveur web de vm-prod » |

**Conclusion :** le peering ouvre **tout** le trafic entre les deux environnements. Dev peut joindre n'importe quel service de prod, ce qui ne respecte pas le besoin de l'entreprise. Il faut donc ajouter des NSG pour filtrer.

## 4. Règles NSG

### 4.1 Principe

Chaque NSG contient des **règles par défaut** impossibles à supprimer. La règle **AllowVnetInBound** (priorité 65000) autorise tout le trafic venant du tag `VirtualNetwork`, et **ce tag inclut les VNet appairés**. Pour bloquer l'autre environnement, il faut donc une règle **Deny explicite** avec une priorité plus faible (plus prioritaire) que 65000.

Azure lit les règles de la **plus petite priorité à la plus grande** et s'arrête à la **première qui correspond** :

1. Le HTTP venant de dev correspond à la règle 100 : il est autorisé.
2. Tout le reste venant de dev (ping, SSH, autres ports) correspond à la règle 4000 : il est bloqué.
3. La règle 65000 n'est jamais atteinte par le trafic venant de dev.

Les NSG sont **stateful** (avec état) : la réponse d'une connexion autorisée revient automatiquement, sans règle supplémentaire.

### 4.2 nsg-prod — associé à snet-prod-app

| Priorité | Nom | Source | Destination | Port | Protocole | Action |
|---|---|---|---|---|---|---|
| 100 | Allow-Dev-HTTP | 10.10.1.0/24 | 10.20.1.0/24 | 80 | TCP | ✅ Allow |
| 4000 | Deny-Dev-All | 10.10.0.0/16 | 10.20.1.0/24 | Any | Any | ❌ Deny |

**Autoriser étroit, bloquer large :** le HTTP n'est autorisé que depuis le sous-réseau applicatif de dev (/24), mais le blocage couvre tout le VNet dev (/16), y compris d'éventuels futurs sous-réseaux.

![nsg-prod — création](captures/jour3-04-nsg-prod-creation.png)

![nsg-prod — règles de sécurité](captures/jour3-05-nsg-prod-regles.png)

![nsg-prod — association au sous-réseau snet-prod-app](captures/jour3-06-nsg-prod-subnet.png)

### 4.3 nsg-dev — associé à snet-dev-app

| Priorité | Nom | Source | Destination | Port | Protocole | Action |
|---|---|---|---|---|---|---|
| 4000 | Deny-Prod-All | 10.20.0.0/16 | 10.10.1.0/24 | Any | Any | ❌ Deny |

La production n'a aucune raison d'initier une connexion vers le développement : tout est bloqué. Cette règle n'empêche pas le HTTP de dev vers prod, car les NSG sont stateful : la réponse de vm-prod est reconnue comme faisant partie d'une connexion ouverte par vm-dev.

![nsg-dev — règles de sécurité](captures/jour3-07-nsg-dev-regles.png)

![nsg-dev — association au sous-réseau snet-dev-app](captures/jour3-08-nsg-dev-subnet.png)

### 4.4 Erreur rencontrée et corrigée

Lors de la création de la règle `Deny-Dev-All`, le champ **Service** est resté sur « HTTP » : la règle ne concernait donc que le **TCP 80**. Le ping et le SSH venant de dev passaient encore, grâce à la règle par défaut `AllowVnetInBound`. Correction : Service **Custom**, port `*`, protocole **Any**. Une règle de blocage doit couvrir tous les ports et tous les protocoles.

## 5. Ce que j'ai appris

- Le **peering** relie deux VNet, mais il ouvre **tout** le trafic : ce n'est pas un outil de sécurité.
- Le peering crée **deux liens**, un dans chaque sens. Son état doit être « Connected » et « Fully Synchronized ».
- La règle par défaut **AllowVnetInBound** inclut le VNet appairé. Il faut donc une règle **Deny explicite** pour bloquer l'autre environnement.
- Azure applique la **première règle qui correspond**, par ordre de priorité croissant : on place l'autorisation précise avant le blocage général.
- Un NSG **ne fait rien tant qu'il n'est pas associé** à un sous-réseau ou à une carte réseau.
