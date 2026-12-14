# Infrastructure Active Directory, DNS & DHCP — Windows Server 2022 (`form-serena.loc`)

## 🎯 Objectif du projet
Mise en place d'une infrastructure Windows Server 2022 virtualisée comprenant deux contrôleurs de domaine (`DC-01` et `DC-02`) sous le domaine `form-serena.loc`, la configuration des services DNS et DHCP sur le sous-réseau `192.168.11.0/24`, et l'intégration d'un poste client au domaine.

---

## 🏗️ Architecture & Environnement technique

* **Hyperviseur :** VMware Workstation
* **Systèmes d'exploitation :** Windows Server 2022 Datacenter (`DC-01`, `DC-02`), Windows client (`PC--001`)
* **Services & Rôles :** AD DS, DNS, DHCP

![Vue d'ensemble de DC-01](./images/01-architecture-dc01.png)
![Vue d'ensemble de DC-02](./images/02-architecture-dc02.png)

---

## 🌐 Plan d'adressage

| Équipement / VM | Rôle | Adresse IPv4 | Masque | Passerelle | DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC-01` | Contrôleur de domaine / DNS / DHCP | `192.168.11.240` | `255.255.255.0` | `192.168.11.254` | `192.168.11.240`, `192.168.11.241` |
| `DC-02` | Contrôleur de domaine / DNS / DHCP | `192.168.11.241` | `255.255.255.0` | `192.168.11.254` | `192.168.11.240`, `192.168.11.241` |
| `PC--001` | Poste client membre du domaine | DHCP (`192.168.11.x`) | `255.255.255.0` | `192.168.11.254` | `192.168.11.240`, `192.168.11.241` |

---

## ⚙️ Étapes de mise en œuvre

### 1. Adressage IP statique et promotion des contrôleurs de domaine
Configuration des adresses IP fixes sur `DC-01` et `DC-02`, déploiement d'Active Directory (`form-serena.loc`) et structuration de l'annuaire (dont l'OU `LYON`).

### 2. Configuration du service DHCP
Création de l'étendue `192.168.11.0/24` avec exclusion des plages réservées (`192.168.11.1–10` et `192.168.11.230–254`) et définition des options d'étendue :
* **Option 003 (Routeur) :** `192.168.11.254`
* **Option 006 (Serveurs DNS) :** `192.168.11.240`, `192.168.11.241`
* **Option 015 (Nom de domaine DNS) :** `form-serena.loc`

![Étendue DHCP et plages d'exclusion](./images/03-dhcp-plage-exclusions.png)
![Options d'étendue DHCP](./images/04-dhcp-options-etendue.png)

### 3. Configuration DNS et intégration du poste client
Vérification des enregistrements DNS (NS, zone de recherche inversée / PTR) et jonction du poste `PC--001` au domaine `form-serena.loc`.

![Zone de recherche inversée DNS](./images/05-dns-zone-inversee.png)
![Appartenance du poste client au domaine](./images/06-ad-jonction-pc001.png)

---

## ✅ Tests et validation
* Vérification de la résolution DNS directe et inversée sur `form-serena.loc`.
* Validation de l'appartenance de `PC--001` au domaine `form-serena.loc` et de sa présence dans Active Directory.

---

## 🛠️ Difficultés rencontrées & Résolutions
* **Problème :** [Ajoute ici un point précis rencontré lors du TP, par exemple un souci de résolution DNS ou de réplication/DHCP].
* **Diagnostic & Solution :** [Explique comment tu l'as résolu].
