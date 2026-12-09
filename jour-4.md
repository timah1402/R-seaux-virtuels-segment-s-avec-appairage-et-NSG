# Jour 4 — Tests et validation des flux

**Date :** mercredi 9 décembre 2026
**Étape du sujet couverte :** 5. Tester et documenter les flux autorisés et bloqués.

## 1. Objectif

Prouver, dans les deux sens, que seul le flux nécessaire passe entre les environnements : **HTTP (TCP 80) de dev vers prod**. Tout le reste doit être bloqué.

## 2. Méthode

Les tests sont lancés depuis le portail Azure avec **Run command** (VM → Operations → Run command → RunShellScript), sans IP publique ni connexion SSH.

Trois types de flux sont testés :

| Flux | Outil | Pourquoi |
|---|---|---|
| HTTP (TCP 80) | `curl` | Le seul service autorisé : les applications dev consomment le site web de prod |
| ICMP (ping) | `ping` | Test réseau de base : doit être bloqué |
| SSH (TCP 22) | `bash /dev/tcp` | Prise de contrôle à distance d'une machine : doit être bloqué |

## 3. Test depuis vm-dev (10.10.1.4) vers vm-prod (10.20.1.4)

```bash
echo "Depuis $(hostname) ($(hostname -I))"
echo "--- 1. HTTP vers vm-prod : doit PASSER ---"
curl -s -m 5 http://10.20.1.4 || echo "BLOQUE"
echo "--- 2. Ping vers vm-prod : doit etre BLOQUE ---"
ping -c 3 -W 2 10.20.1.4 > /dev/null && echo "PASSE" || echo "BLOQUE"
echo "--- 3. SSH (port 22) vers vm-prod : doit etre BLOQUE ---"
timeout 5 bash -c "</dev/tcp/10.20.1.4/22" 2>/dev/null && echo "PASSE" || echo "BLOQUE"
```

![Test depuis vm-dev](captures/jour4-01-test-depuis-dev.png)

## 4. Test depuis vm-prod (10.20.1.4) vers vm-dev (10.10.1.4)

```bash
echo "Depuis $(hostname) ($(hostname -I))"
echo "--- 1. HTTP vers vm-dev : doit etre BLOQUE ---"
curl -s -m 5 http://10.10.1.4 || echo "BLOQUE"
echo "--- 2. Ping vers vm-dev : doit etre BLOQUE ---"
ping -c 3 -W 2 10.10.1.4 > /dev/null && echo "PASSE" || echo "BLOQUE"
echo "--- 3. SSH (port 22) vers vm-dev : doit etre BLOQUE ---"
timeout 5 bash -c "</dev/tcp/10.10.1.4/22" 2>/dev/null && echo "PASSE" || echo "BLOQUE"
```

![Test depuis vm-prod](captures/jour4-02-test-depuis-prod.png)

## 5. Synthèse des résultats

| # | Source | Destination | Flux | Attendu | Obtenu | Règle responsable |
|---|---|---|---|---|---|---|
| 1 | vm-dev | vm-prod | HTTP TCP 80 | ✅ Autorisé | ✅ « Serveur web de vm-prod » | nsg-prod · 100 Allow-Dev-HTTP |
| 2 | vm-dev | vm-prod | Ping ICMP | ❌ Bloqué | ❌ Bloqué | nsg-prod · 4000 Deny-Dev-All |
| 3 | vm-dev | vm-prod | SSH TCP 22 | ❌ Bloqué | ❌ Bloqué | nsg-prod · 4000 Deny-Dev-All |
| 4 | vm-prod | vm-dev | HTTP TCP 80 | ❌ Bloqué | ❌ Bloqué | nsg-dev · 4000 Deny-Prod-All |
| 5 | vm-prod | vm-dev | Ping ICMP | ❌ Bloqué | ❌ Bloqué | nsg-dev · 4000 Deny-Prod-All |
| 6 | vm-prod | vm-dev | SSH TCP 22 | ❌ Bloqué | ❌ Bloqué | nsg-dev · 4000 Deny-Prod-All |

**6 tests sur 6 conformes.**

## 6. Évolution de la connectivité au fil du projet

| Étape | Ping dev → prod | HTTP dev → prod | SSH dev → prod | HTTP prod → dev |
|---|---|---|---|---|
| Sans peering (jour 2) | ❌ | ❌ | ❌ | ❌ |
| Peering sans NSG (jour 3) | ✅ | ✅ | ✅ | ✅ |
| Peering + NSG (final) | ❌ | ✅ | ❌ | ❌ |

## 7. Points clés à retenir

- Le test n°1 fonctionne alors que nsg-dev bloque tout ce qui vient de prod : la **réponse** HTTP de vm-prod revient quand même, car les NSG sont **stateful**.
- Les tests 2 et 3 prouvent que la règle `Deny-Dev-All` passe **avant** la règle par défaut `AllowVnetInBound` (65000), qui aurait sinon tout autorisé depuis le VNet appairé.

## 8. Ce que j'ai appris

- On teste toujours **dans les deux sens** : un flux autorisé dans un sens ne l'est pas forcément dans l'autre.
- Il faut tester aussi ce qui **doit être bloqué**, pas seulement ce qui doit fonctionner.
- Grâce à l'état « stateful » des NSG, on n'écrit des règles que pour le sens qui **initie** la connexion.
