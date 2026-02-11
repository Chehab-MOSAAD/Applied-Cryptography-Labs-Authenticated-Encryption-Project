# Applied Cryptography Labs & Authenticated Encryption Project
La traduction française est ci-dessous. 👇

## Cryptography Practical Work & Final Project

This repository contains a series of applied cryptography labs (TP1 to TP4) and a final project focused on authenticated encryption techniques. These works cover classical cryptography, stream ciphers, OpenSSL usage, hashing mechanisms, and modern authenticated encryption schemes.

---

## TP1: Classical Cryptography and Cryptanalysis

In this lab, I explored classical cryptographic algorithms and basic cryptanalysis techniques.

I implemented and analyzed several historical ciphers including Caesar, Vigenère, and affine ciphers. I performed frequency analysis and applied cryptanalytic methods such as the Kasiski test and index of coincidence to recover secret keys and plaintexts.

I also studied the Enigma machine, its key space, and the cryptanalytic techniques that allowed it to be broken.

Additionally, I analyzed weaknesses of one-time pad misuse by recovering plaintexts when the same key is reused.

This TP provided a strong foundation in encryption principles and classical attack methods.

---

## TP2: Pseudorandom Generators and Stream Ciphers

This lab focused on pseudorandom number generation and stream cipher security.

I implemented Linear Feedback Shift Registers (LFSR), analyzed their periodicity, and studied their vulnerabilities to correlation and linear attacks. I generated random sequences using RC4 and evaluated randomness quality using NIST statistical tests.

I studied RC4 weaknesses in WEP and analyzed how attackers can recover session keys. I also explored Linux entropy sources, /dev/random vs /dev/urandom behavior, and entropy exhaustion DoS scenarios.

Finally, I exploited weak key generation based on time-seeded randomness to brute-force an AES-128-CBC encrypted PDF file.

This TP highlighted the importance of entropy, secure randomness, and modern cryptographic practices.

---

## TP3: Symmetric Encryption with OpenSSL

In this lab, I used OpenSSL to experiment with symmetric encryption algorithms and modes.

I tested DES, AES, and RC4 with different key sizes and modes (ECB, CBC, CFB, OFB). I analyzed initialization vectors, salt usage, and key reuse impacts.

I also encrypted bitmap images using ECB and CBC modes to visually demonstrate information leakage in ECB.

Additionally, I worked with Base64 encoding and evaluated encryption strength depending on key size.

This TP emphasized practical encryption implementation and common configuration pitfalls.

---

## TP4: Hashing, Password Security, and Blockchain Concepts

This lab focused on cryptographic hashing and integrity mechanisms.

I measured hashing and encryption performance with OpenSSL, studied rainbow tables, Linux password storage (/etc/shadow), OTP systems, and authenticated encryption modes (CCM, GCM).

I implemented SHA-256 hashing in C, demonstrated MD5 collision exploitation, performed length extension attacks, and simulated blockchain nonce mining.

This TP strengthened my understanding of integrity, authentication, and cryptographic vulnerabilities.

---

## Final Project: Authenticated Encryption – Principles and Use Cases

In this project, I studied authenticated encryption techniques that ensure confidentiality, integrity, and authenticity simultaneously.

I analyzed encryption constructions such as Encrypt-then-MAC, Encrypt-and-MAC, and MAC-then-Encrypt, and modern algorithms including AES-GCM and ChaCha20-Poly1305.

I detailed their internal mechanisms, nonce management, MAC generation, and verification workflows. I also implemented an authenticated encryption example in C using OpenSSL.

Real-world applications such as TLS, VPNs, and secure storage were discussed, highlighting why authenticated encryption is essential in modern systems.

This project demonstrates advanced understanding of cryptographic security design.

---

### Technologies Used:
- OpenSSL  
- C Programming  
- Linux  
- AES / DES / RC4  
- SHA256 / MD5  
- AES-GCM / ChaCha20-Poly1305  
- Cryptanalysis techniques  
- NIST randomness tests  

---

# TP Cryptographie Appliquée & Projet de Chiffrement Authentifié

Ce dépôt contient une série de travaux pratiques (TP1 à TP4) ainsi qu’un projet final portant sur le chiffrement authentifié.

---

## TP1 : Cryptographie Classique et Cryptanalyse

Dans ce TP, j’ai étudié les chiffrements classiques (César, Vigenère, affine) ainsi que leurs méthodes de cryptanalyse.

J’ai utilisé l’analyse fréquentielle, le test de Kasiski et l’indice de coïncidence pour retrouver des clés secrètes. J’ai également étudié la machine Enigma et les techniques ayant permis de casser son chiffrement.

Enfin, j’ai démontré la vulnérabilité du masque jetable lorsque la clé est réutilisée.

---

## TP2 : Générateurs Pseudo-aléatoires et Chiffrement par Flot

Ce TP portait sur les générateurs LFSR, RC4 et l’entropie système sous Linux.

J’ai analysé la périodicité des LFSR, étudié les failles de RC4 dans WEP, utilisé les tests NIST, observé le fonctionnement de /dev/random, et exploité une génération de clés faible basée sur time() pour casser un chiffrement AES.

Ce TP met en évidence l’importance de l’aléatoire en sécurité.

---

## TP3 : Chiffrement Symétrique avec OpenSSL

J’ai expérimenté différents algorithmes et modes (AES, DES, RC4 – ECB, CBC, CFB, OFB) avec OpenSSL.

J’ai chiffré des images BMP afin d’illustrer les failles du mode ECB, travaillé avec Base64, et analysé l’impact des IV, graines et tailles de clés.

---

## TP4 : Hashage, Sécurité des Mots de Passe et Blockchain

Ce TP couvre les fonctions de hashage, les rainbow tables, les OTP, SHA256, MD5, les attaques par extension de longueur, ainsi que le minage de nonces blockchain.

J’ai également étudié CCM/GCM et implémenté SHA256 en C.

---

## Projet Final : Chiffrement Authentifié – Principes et Cas d’Usage

Dans ce projet, j’ai étudié le chiffrement authentifié (AES-GCM, ChaCha20-Poly1305) et les constructions Encrypt-then-MAC, Encrypt-and-MAC et MAC-then-Encrypt.

J’ai détaillé leur fonctionnement interne, la gestion des nonces, la génération des MAC, et implémenté un exemple AES-GCM en C avec OpenSSL.

Les usages réels (TLS, VPN, stockage sécurisé) ont été analysés afin de démontrer l’importance du chiffrement authentifié dans les systèmes modernes.

---

### Technologies utilisées :
- OpenSSL  
- Langage C  
- Linux  
- AES / DES / RC4  
- SHA256 / MD5  
- AES-GCM / ChaCha20-Poly1305  
- Cryptanalyse  
- Tests NIST  
