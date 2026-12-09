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

_À venir._

## 5. Ce que j'ai appris

_À venir._
