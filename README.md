# Projet 4 — Réseaux virtuels segmentés avec appairage et NSG

**Cours :** Microsoft Azure (AZ-104) · **Classe :** E3 · **Soutenance :** vendredi 11 décembre 2026

## Objectif

Séparer l'environnement de **développement** (dev) et celui de **production** (prod) dans Azure, tout en laissant passer uniquement les échanges nécessaires.

## Architecture

```
        vnet-dev (10.10.0.0/16)                 vnet-prod (10.20.0.0/16)
     ┌──────────────────────────┐            ┌──────────────────────────┐
     │                          │            │                          │
     │    vm-dev  10.10.1.4     │◄══════════►│    vm-prod  10.20.1.4    │
     │                          │  peering   │    (serveur web)         │
     │    NSG : nsg-dev         │            │    NSG : nsg-prod        │
     └──────────────────────────┘            └──────────────────────────┘

     dev  → prod : HTTP (port 80)  ✅ autorisé
     dev  → prod : tout le reste   ❌ bloqué
     prod → dev  : tout            ❌ bloqué
```

## Rendus

- Jour 1 : [création des réseaux virtuels](jour-1.md)
- Jour 2 : [machines virtuelles de test](jour-2.md)
- Jour 3 : [appairage et règles NSG](jour-3.md)
- Jour 4 : [tests et validation](jour-4.md)

Les notions théoriques sont expliquées dans [notions-cles.md](notions-cles.md).
