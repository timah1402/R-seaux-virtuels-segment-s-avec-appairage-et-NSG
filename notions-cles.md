# Notions clés — à maîtriser pour la soutenance

## 1. Réseau virtuel (VNet)

Un **VNet** est un réseau privé, isolé, que l'on crée dans Azure. C'est l'équivalent cloud du réseau local d'une entreprise.
Par défaut, **deux VNet ne peuvent pas communiquer** entre eux, même s'ils sont dans le même abonnement. C'est cette isolation qui permet de séparer dev et prod.

> Analogie : deux immeubles différents. Les personnes d'un immeuble ne peuvent pas entrer dans l'autre.

## 2. Espace d'adresses et notation CIDR

`10.10.0.0/16` signifie : les 16 premiers bits sont fixes (`10.10`), le reste est libre.
- `/16` → 65 536 adresses (de 10.10.0.0 à 10.10.255.255)
- `/24` → 256 adresses (de 10.10.1.0 à 10.10.1.255)

Azure **réserve 5 adresses** par sous-réseau (la 1re, les 3 suivantes, et la dernière). Dans `10.10.1.0/24`, la première VM reçoit donc **10.10.1.4**.

On utilise des plages privées (RFC 1918 : 10.x, 172.16–31.x, 192.168.x) qui ne sont pas routées sur Internet.

## 3. Sous-réseau (subnet)

Un VNet est découpé en **sous-réseaux**. On y place les ressources (VM…) et on peut y attacher un NSG.

> Analogie : les étages d'un immeuble.

## 4. Appairage de VNet (VNet peering)

Le **peering** relie deux VNet pour qu'ils communiquent comme s'ils n'en formaient qu'un, via le réseau interne de Microsoft (pas par Internet).

Points à retenir :
- Les espaces d'adresses **ne doivent pas se chevaucher**.
- Le peering se crée **dans les deux sens** (le portail crée les deux liens en une fois).
- Il est **non transitif** : si A↔B et B↔C, A ne parle pas à C.
- ⚠️ **Une fois le peering actif, TOUT le trafic passe** entre les deux VNet. Le peering ouvre la porte ; c'est le NSG qui filtre.

> Analogie : on construit une passerelle entre les deux immeubles.

## 5. Groupe de sécurité réseau (NSG)

Un **NSG** est un pare-feu de base : une liste de règles qui autorisent ou refusent le trafic. On l'associe à un **sous-réseau** ou à une **carte réseau (NIC)** de VM.

Chaque règle contient : **priorité, source, destination, port, protocole, action (Allow/Deny)**, direction (entrant/sortant).

### Priorité
Nombre de 100 à 4096. **Plus le nombre est petit, plus la règle est prioritaire.** Azure lit les règles dans l'ordre et **s'arrête à la première qui correspond**.

### Règles par défaut (impossibles à supprimer, priorité 65000+)

| Priorité | Nom | Effet |
|---|---|---|
| 65000 | AllowVnetInBound | Autorise tout le trafic venant du « VirtualNetwork » |
| 65001 | AllowAzureLoadBalancerInBound | Autorise les sondes du load balancer |
| 65500 | DenyAllInBound | Refuse tout le reste |

⚠️ **Point crucial du projet :** le tag `VirtualNetwork` inclut **les VNet appairés**. Donc après le peering, la règle `AllowVnetInBound` laisse passer tout le trafic de l'autre environnement. Il faut **ajouter nos propres règles Deny** avec une priorité plus faible que 65000 pour bloquer.

### NSG « stateful » (avec état)
Si une connexion est autorisée dans un sens, la **réponse revient automatiquement**. Pas besoin de règle pour le retour. Exemple : dev → prod sur le port 80 autorisé ⇒ la réponse prod → dev passe, même si prod → dev est bloqué pour les nouvelles connexions.

> Analogie : le vigile à l'entrée de la passerelle, avec une liste de qui a le droit de passer.

## 6. Principe du moindre privilège

On n'autorise **que le strict nécessaire** (ici : HTTP de dev vers prod) et on bloque tout le reste. C'est exactement ce que demande l'étape 4 du sujet.

## 7. Questions probables du jury

| Question | Réponse courte |
|---|---|
| Pourquoi deux VNet et pas deux sous-réseaux ? | Isolation forte par défaut, gestion et droits séparés, limite claire entre environnements. |
| Le peering suffit-il à sécuriser ? | Non, il ouvre tout. Ce sont les NSG qui filtrent. |
| Pourquoi des règles Deny explicites ? | Parce que `AllowVnetInBound` (65000) autorise le VNet appairé. |
| Pourquoi la réponse HTTP revient-elle alors que prod → dev est bloqué ? | Les NSG sont stateful. |
| NSG sur sous-réseau ou sur NIC ? | Sous-réseau : une seule règle s'applique à toutes les VM du sous-réseau, plus simple à gérer. |
| Peut-on appairer des VNet qui se chevauchent ? | Non. |
