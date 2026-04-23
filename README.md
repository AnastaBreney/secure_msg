# Mini Messagerie Sécurisée en Python

## Description
Ce projet consiste à implémenter une messagerie sécurisée en Python dans le cadre du cours de Sécurité et Cryptographie (L2 Informatique, UPA / ESPA).

Le système utilise une cryptographie hybride combinant :
- AES-256-GCM pour le chiffrement des messages
- RSA-2048 pour le chiffrement des clés AES
- RSA-PSS pour la signature numérique

---

## Installation

### Prérequis
- Python 3.10 ou supérieur
- pip

### Installer les dépendances

```bash
pip install cryptography
Structure du projet

secure_msg/
├── keygen.py # Génération des clés RSA
├── load_keys.py # Chargement des clés
├── encrypt.py # Chiffrement AES + RSA
├── sign.py # Signature des messages
├── verify.py # Vérification des signatures
├── decrypt.py # Déchiffrement sécurisé
├── main.py # Interface CLI
└── README.md

Utilisation
1. Générer les clés
python main.py --action keygen

Cela génère :

private.pem
public.pem
2. Envoyer un message
python main.py --action send --msg "Bonjour Bob" > msg.json

Cela crée un fichier JSON contenant :

le message chiffré
la clé AES chiffrée
le nonce
la signature
3. Recevoir un message
python main.py --action receive --packet msg.json

Résultat attendu :
Message reçu : Bonjour Bob

Sécurité

Ce projet garantit :

Confidentialité grâce à AES-256-GCM
Échange sécurisé des clés avec RSA-OAEP
Authenticité et intégrité avec RSA-PSS
Vérification de la signature avant déchiffrement
Limites et améliorations
Pas de protection contre les attaques par rejeu (replay attack)
Pas de Perfect Forward Secrecy (PFS)
Amélioration possible avec ajout de timestamp et échange de clé éphémère
Auteurs

MANARINTSOA Anastabreney
JHONNY Françis

L2 Informatique — UPA / ESPA
Année universitaire 2024–2025
