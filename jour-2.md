# Jour 2 — Machines virtuelles de test et preuve de l'isolement

**Date :** mercredi 9 décembre 2026
**Étape du sujet couverte :** 2. Déployer une ressource de test dans chaque VNet.

## 1. Objectif

- Déployer une machine virtuelle de test dans chaque réseau : `vm-dev` et `vm-prod`.
- Démarrer sur chaque VM un petit serveur web (port 80) pour pouvoir tester les flux.
- Prouver que, sans peering, les deux machines **ne peuvent pas communiquer**.

## 2. Configuration des machines virtuelles

| Paramètre | vm-dev | vm-prod |
|---|---|---|
| Réseau / sous-réseau | vnet-dev / snet-dev-app | vnet-prod / snet-prod-app |
| Adresse IP privée attendue | 10.10.1.4 | 10.20.1.4 |
| Image | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04 LTS |
| Taille | Standard_B2ts_v2 (2 vCPU, 1 Go) | Standard_B2ts_v2 (2 vCPU, 1 Go) |
| Disque | Standard SSD, supprimé avec la VM | Standard SSD, supprimé avec la VM |
| IP publique | Aucune | Aucune |
| NSG sur la carte réseau | Aucun | Aucun |
| Arrêt automatique | 19:00 | 19:00 |

### Justification des choix

| Choix | Pourquoi |
|---|---|
| Pas d'IP publique | La VM n'est pas exposée sur Internet. Les tests sont lancés depuis le portail Azure (« Run command »). |
| Pas de NSG sur la carte réseau | Le filtrage se fera au niveau du **sous-réseau** (jour 3). Un seul point de filtrage rend les règles plus simples à comprendre et à tester. |
| Taille B2ts_v2 + Standard SSD | Suffisant pour un test, et peu coûteux (environ 0,01 $/heure). |
| Arrêt automatique | Aucun coût la nuit. |

> « Public inbound ports : SSH (22) » apparaît dans le récapitulatif mais n'a aucun effet : ce réglage s'applique au NSG de la carte réseau et à l'IP publique, qui n'existent pas ici.

### Serveur web de test (Custom data)

Le sous-réseau est un **private subnet** : les VM n'ont pas d'accès Internet et ne peuvent pas installer de logiciel. Le serveur web utilise donc Python, déjà présent dans Ubuntu. Ce script s'exécute au premier démarrage :

```yaml
#cloud-config
write_files:
  - path: /etc/systemd/system/web.service
    content: |
      [Unit]
      Description=Serveur web de test
      After=network.target
      [Service]
      WorkingDirectory=/var/www
      ExecStart=/usr/bin/python3 -m http.server 80
      Restart=always
      [Install]
      WantedBy=multi-user.target
runcmd:
  - mkdir -p /var/www
  - echo "Serveur web de $(hostname)" > /var/www/index.html
  - systemctl daemon-reload
  - systemctl enable --now web.service
```

## 3. Réalisation

### 3.1 vm-dev

![vm-dev — récapitulatif avant création](captures/jour2-01-vm-dev-review.png)

### 3.2 vm-prod

![vm-prod — récapitulatif avant création](captures/jour2-02-vm-prod-review.png)

vm-prod est en fonctionnement (Running), avec l'adresse privée **10.20.1.4** et **aucune adresse IP publique** :

![vm-prod — vue d'ensemble](captures/jour2-03-vm-prod-overview.png)

## 4. Test : les deux réseaux sont isolés

Le test est lancé depuis **vm-dev** avec *Run command* (vm-dev → Operations → Run command → RunShellScript) :

```bash
echo "Machine : $(hostname) - IP : $(hostname -I)"
echo "--- 1. Serveur web local ---"
curl -s -m 5 http://localhost
echo "--- 2. Ping vers vm-prod (10.20.1.4) ---"
ping -c 3 -W 2 10.20.1.4 || echo "ECHEC : vm-prod injoignable"
echo "--- 3. HTTP vers vm-prod (10.20.1.4) ---"
curl -s -m 5 http://10.20.1.4 || echo "ECHEC : pas de connexion HTTP"
```

![Test d'isolement depuis vm-dev](captures/jour2-04-test-isolement.png)

| Test | Résultat | Signification |
|---|---|---|
| Serveur web local (vm-dev) | ✅ « Serveur web de vm-dev » | Le serveur web de test fonctionne |
| Ping vers vm-prod (10.20.1.4) | ❌ 100 % packet loss | vm-prod est injoignable |
| HTTP vers vm-prod (10.20.1.4) | ❌ Pas de connexion | Le port 80 de vm-prod est injoignable |

**Conclusion :** sans peering, les deux réseaux virtuels sont **totalement isolés**. Aucun NSG n'est en place : ce blocage vient uniquement du fait que les deux VNet ne sont pas reliés.

## 5. Ce que j'ai appris

- Une VM de test **n'a pas besoin d'IP publique** : on peut lancer des commandes depuis le portail Azure, ce qui évite d'exposer la machine sur Internet.
- Le filtrage peut se faire sur la **carte réseau** ou sur le **sous-réseau**. J'ai choisi le sous-réseau pour n'avoir qu'un seul point de contrôle.
- Un **private subnet** n'a pas d'accès Internet sortant : il faut prévoir des outils déjà présents dans la VM (ici Python pour le serveur web).
- Le **Custom data** (cloud-init) permet de configurer automatiquement une VM dès son premier démarrage.
- Le test l'a prouvé : sans peering, deux VNet ne communiquent pas du tout, même sans aucune règle de sécurité.

## 6. Prochaine étape

Créer l'appairage (peering) entre vnet-dev et vnet-prod, puis vérifier que les machines communiquent.
