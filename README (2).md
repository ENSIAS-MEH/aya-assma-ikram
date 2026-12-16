# Carnet du Hanout

Application web fintech qui remplace le cahier de crédit de l’épicier.

> **État du projet :** en cours de conception.

## Table des matières
1. [Équipe](#équipe)
2. [Description](#description)
3. [Fonctionnalités](#fonctionnalités)
4. [Architecture](#architecture)
5. [Base de données](#base-de-données)
6. [Technologies](#technologies)
7. [Maquettes](Maquettes.md)

## Équipe
- Assma BEN BAICH
- Aya BEN KHADAH
- Ikram MOUKADDEM

## Description
L’épicier enregistre les crédits et les remboursements de ses clients. Chaque client consulte son solde et son historique. Des donateurs peuvent régler une partie d’une dette, de façon anonyme. Tous les paiements sont **simulés**.

## Fonctionnalités
- **Épicier :** gérer les clients, les produits, les plafonds, les crédits et les remboursements.
- **Client :** consulter son solde et son historique, signaler une erreur, accepter ou refuser la solidarité.
- **Donateur :** faire un don sur un compte anonyme.
- **Bonus :** scanner le code-barres d’un produit pour retrouver son prix.

## Architecture
Une application web en trois parties. Le back-end est organisé en couches (contrôleurs, services, accès aux données).

![Architecture](images/architecture.png)

## Base de données
| Table | Contenu |
|---|---|
| utilisateur | Nom, téléphone, mot de passe haché, rôle |
| compte_credit | Épicier, client, plafond, accord de solidarité |
| operation | Compte, type, montant, description, date |
| produit | Épicier, code-barres, nom, prix |
| ligne_operation | Opération, produit, quantité, prix unitaire |
| don | Donateur, compte, montant, date |

**Solde dû = crédits − remboursements − dons**

## Technologies
| Partie | Outils prévus |
|---|---|
| Front-end | React |
| Back-end | Spring Boot, Spring Security |
| Base de données | MySQL |
| Build et versions | Maven, Git et GitHub |
| Tests | JUnit |
