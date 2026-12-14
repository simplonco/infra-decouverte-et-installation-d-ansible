---
title: "Découverte et installation d'Ansible"
description: "Découvrir le fonctionnement d'Ansible (control node, managed nodes, playbooks, mode ad hoc, become), l'installer sur Linux avec Python, venv et pip, puis tester son bon fonctionnement en local."
show_toc: true
---

## Introduction

Cette ressource a pour objectif de te guider dans l'installation d'Ansible sur Linux en utilisant Python et les modules `venv` ainsi que `pip`.

![](images/logo-ansible.png)

## 📚 Pré-requis

Avant de commencer cet atelier, assure-toi d'avoir les éléments suivants :

- Une machine sous Linux (debian de préférence, locale ou distante peu importe)
- Un terminal avec des droits super utilisateur (sudo ou root directement)

## 🤓 Objectifs

- ✅ Installer Python3
- ✅ Installer le module virtual env (`venv`)
- ✅ Installer Ansible via `pip`
- ✅ Tester le bon fonctionnement d'Ansible sur l'environnement local

## 📖 Ansible c'est quoi ?

[Ansible](https://www.ansible.com/) est une plateforme open source de gestion de configuration et d'automatisation, conçue pour simplifier les tâches répétitives liées à l'administration système, au déploiement d'applications et à la gestion des infrastructures informatiques.

En utilisant un langage déclaratif simple et lisible par l'homme, cet outil permet aux administrateurs système et aux développeurs de décrire l'état désiré de leur système cible, puis d'automatiser le déploiement et la maintenance de cette configuration.

## 📖 Comment fonctionne Ansible ?

Dans le contexte d'Ansible, on distingue deux types d'ordinateurs : le **nœud de contrôle** (control node) et les **nœuds administrés** (managed nodes).

Le control node est l'ordinateur sur lequel Ansible est exécuté.

Les managed nodes représentent tous les dispositifs sous la supervision du control node.

Dans les pré-requis, il est nécessaire d'avoir Python installé sur le control node mais également sur les managed nodes. En revanche, sur les managed nodes, il n'y a pas nécessité d'installer Ansible. Il est **agentless**.

Le control node se connecte aux managed nodes en mode `push` (via ssh par défaut) et va exécuter un ou des **modules** via un **playbook** ou directement en mode **ad hoc**.

![](images/schema-fonctionnement-ansible.png)

Un `playbook` est un fichier YAML qui décrit les tâches à effectuer sur les machines cibles. Il peut contenir une ou plusieurs tâches, chacune étant associée à un ensemble d'hôtes définis dans l'inventaire.

**Ansible playbooks**  
Les Playbooks Ansible offrent un système de gestion de configuration et de déploiement multi-machines répétable, réutilisable et simple, qui convient bien au déploiement d'applications complexes [...]  
[https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)
{:.alert-info}

Dans le contexte d'Ansible, en plus du mode de gestion classique via des playbooks, il existe également un mode dit `ad hoc`. Ce mode est utilisé pour exécuter des commandes ou des tâches simples et immédiates, sans nécessiter l'écriture d'un playbook complet. Cela permet aux utilisateurs d'Ansible d'effectuer des tâches ponctuelles rapidement et facilement sur un ou plusieurs managed nodes.

**Ansible mode ad hoc**  
Introduction aux commandes ad hoc.  
[https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html](https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html)
{:.alert-info}

Ansible utilise des `modules` pour effectuer des actions spécifiques sur les machines cibles. Ces derniers sont des scripts exécutables qui peuvent être appelés à partir d'un playbook. Ansible fournit un grand nombre de modules par défaut pour effectuer des actions telles que la copie de fichiers, l'installation de logiciels, la gestion des utilisateurs, etc.

**Ansible modules**  
Listing des modules Ansible.  
[https://docs.ansible.com/ansible/2.9/modules/list_of_all_modules.html](https://docs.ansible.com/ansible/2.9/modules/list_of_all_modules.html)
{:.alert-info}

Pour se connecter à un serveur Windows, il est possible de le faire en SSH mais il est préférable et plus confortable d'utiliser [WinRM](https://learn.microsoft.com/fr-fr/windows/win32/winrm/installation-and-configuration-for-windows-remote-management) (windows remote management).

## 🐚 Installation de Python3

Il existe différentes façons d'installer Ansible sur le control node.

Une première méthode consiste à passer par le gestionnaire de paquet de la distribution, c'est la méthode qui est normalement recommandée mais pour Ansible, il est préférable de passer par Python car la version du gestionnaire de paquet de Linux n'est pas forcément à jour.

Ansible est développé en Python et ce dernier possède son propre gestionnaire de paquet qui s'appelle [pip](https://pypi.org/project/pip/). On va pouvoir installer Ansible via ce dernier.

On va donc tout d'abord installer python3. Pour ça on va ouvrir un terminal et lancer :

```bash
sudo apt update
sudo apt install python3
```

Une fois installé, on teste que ça fonctionne :

```bash
python3 --version
```

Ce qui doit renvoyer le numéro de version installée (normalement la dernière en date présente sur le gestionnaire de paquet).

## 🐚 Installation du module virtual env (venv)

Il est recommandé d'installer le module "virtual env" (aka [venv](https://docs.python.org/fr/3/tutorial/venv.html)). Cela permet d'avoir un environnement virtuel par projet et ainsi éviter d'avoir des conflits de version tout en limitant l'installation de dépendances qui ne seront pas forcément utiles sur un système d'exploitation :

```bash
sudo apt install python3-venv
```

On va ensuite créer un environnement virtuel dans lequel on va pouvoir installer le gestionnaire de paquet `pip` :

```bash
mkdir .venv
python3 -m venv .venv/atelier_ansible
source .venv/atelier_ansible/bin/activate
```

On devrait voir apparaitre `(atelier_ansible)` sur le terminal, comme suit :

```shell-session
(atelier_ansible) $
```

Une fois dans l'environnement virtuel, pour en sortir il te suffit de saisir `deactivate`. Cela te fait retourner dans le shell original.
{:.alert-info}

## 🐚 Installation de Ansible

Une fois l'environnement virtuel activé, on peut utiliser le gestionnaire de paquets `pip` pour installer Ansible en exécutant la commande suivante :

```bash
pip install ansible
```

Cela téléchargera et installera la dernière version d'Ansible.

Une fois l'installation terminée, on peut vérifier que l'installation s'est bien déroulée en exécutant la commande suivante :

```bash
ansible --version
```

## 🧪 Vérification de l'installation

On va maintenant pouvoir manipuler Ansible et lancer un premier test.

Créons un dossier `atelier-ansible` dans le répertoire d'accueil de notre compte utilisateur :

```bash
cd ~ && mkdir atelier-ansible/ && cd atelier-ansible/
```

Dans ce dossier, on crée un fichier nommé `inventory.ini` avec le contenu suivant :

```text
localhost ansible_connection=local
```

Ensuite, on crée un fichier nommé `playbook.yml` avec le contenu suivant :

```yml
- name: Test Ansible
  hosts: localhost
  tasks:
    - name: Print a message
      debug:
        msg: "Ansible is installed successfully!"
```

On enregistre le contenu et on lance la commande suivante dans le terminal :

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Si tout s'est bien passé, on doit avoir le message indiquant que "Ansible is installed successfully!".

Voici quelques explications sur le playbook créé :

- `name` : C'est la déclaration d'une nouvelle tâche ou d'un nouveau rôle. Ici, "Test Ansible" est une description qui sera affichée lors de l'exécution du playbook. Ça aide à savoir ce que le playbook ou la tâche spécifique est censé accomplir.  
  C'est aussi le début d'une liste de tâches, marquée par le tiret `-`.

- `hosts` : Indique sur quel(s) hôte(s) le playbook doit s'exécuter. Dans ce cas, localhost signifie que le playbook va s'exécuter sur la machine locale d'où tu lances le playbook. Tu peux remplacer "localhost" par un nom de groupe ou un nom d'hôte défini dans ton inventaire Ansible pour viser d'autres hôtes ou groupes.

- `tasks` : Ici commence une liste des tâches à réaliser dans le playbook. Chaque tâche est un module ou une action qu'Ansible va exécuter. Tu peux ajouter plusieurs tâches sous cette section.

  - `name` : Print a message: C'est le début d'une tâche spécifique dans la liste. Tout comme pour le nom du playbook, "Print a message" est une description de ce que fait la tâche. Ceci est fait pour comprendre rapidement le rôle de chaque tâche et pour le débogage.

  - `debug` : C'est un module Ansible. Le module debug est utilisé pour imprimer des messages dans la console pendant l'exécution d'un playbook. Pratique pour le débogage ou simplement afficher des informations.

    - `msg` : C'est un paramètre du module debug. Ici, il définit le texte du message qui sera affiché quand cette tâche s'exécutera. "Ansible is installed successfully!" est donc le message qui apparaîtra dans ta console.

Il est possible de réaliser la même chose mais sans playbook, c'est à dire en mode `ad hoc`. Voici comment s'y prendre :

```bash
ansible localhost -m debug -a "msg='Ansible is installed successfully!'"
```

## 📖 Les binaires Ansible

Gravitant autour d'Ansible, d'autres outils sont disponibles après installation.

Voici la liste des outils disponibles :

- `ansible-community` : utilisé pour gérer, configurer et contribuer à la communauté Ansible, notamment pour gérer les collections et les contributions
- `ansible-config` : utilisé pour gérer la configuration d'Ansible. Avec il est possible de voir, modifier ou lister les configurations d'Ansible
- `ansible-connection` : utilisé en interne par Ansible pour gérer les types de connexions aux hôtes distants
- `ansible-console` : fournit une console interactive d'Ansible pour exécuter des commandes ad hoc
- `ansible-doc` : permet d'afficher la documentation sur les modules Ansible disponibles, y compris des exemples d'utilisation et des informations sur les paramètres
- `ansible-galaxy` : utilisé pour gérer les rôles et les collections Ansible. On peut également l'utiliser pour créer de nouveaux rôles, télécharger des rôles depuis Ansible Galaxy, ou gérer les dépendances
- `ansible-inventory` : permet de travailler avec les inventaires Ansible. Il peut afficher, lister ou créer des graphes de l'inventaire
- `ansible-playbook` : utilisé pour exécuter des playbooks Ansible. C'est l'outil le plus couramment utilisé pour appliquer des configurations ou déployer des applications sur des serveurs distants
- `ansible-pull` : inverse du fonctionnement habituel d'Ansible (push mode). ansible-pull est utilisé pour tirer les configurations depuis un dépôt distant sur les nœuds cibles
- `ansible-test` : utilisé pour tester les collections Ansible, notamment les modules, plugins et rôles. C'est un outil crucial pour le développement et l'assurance qualité des collections Ansible
- `ansible-vault` : permet de chiffrer des fichiers de données sensibles pour les garder sécurisés. Il peut également être utilisé pour modifier, visualiser ou déchiffrer ces fichiers chiffrés

La présence de ceux-ci s'explique par la nécessité d'offrir une suite complète et modulaire pour la gestion de configurations et d'automatisations à travers divers environnements et scénarios.

## 📖 Utilisateur Ansible, privilèges et become

Dans le contexte d'Ansible, l'utilisateur employé pour se connecter aux managed nodes a un impact significatif sur les opérations à effectuer.

Par défaut, Ansible utilise **le compte utilisateur sous lequel on exécute la commande Ansible** (ansible-playbook, ansible, etc.) pour se connecter aux nœuds administrés.

Mais il peut y avoir des situations où il est nécessaire d'avoir **des privilèges d'administration** pour effectuer certaines tâches, comme l'installation de logiciels, la gestion des utilisateurs, etc. C'est là que l'option `become` entre en jeu.

### 📖 L'option become

L'option `become` permet à Ansible d'exécuter des tâches avec les privilèges d'un autre utilisateur, généralement un utilisateur avec des droits d'administration (`root` ou un autre utilisateur avec des privilèges `sudo`).

L'option `become` implique que `sudo` soit installé sur les managed nodes et que l'utilisateur possède bien les droits `sudo`, avec ou sans mot de passe. Si mot de passe, il faudra donc utiliser l'option `--ask-become-pass`.  
Une autre option permet de se passer de `sudo` : `--become-method`. Cela permet de passer par `su` à la place de `sudo` et donc de devenir `root`. Cela nécessite de connaître le mot de passe du compte `root` de chaque managed nodes.

Il est préférable de pouvoir passer par `sudo` car cela permet d'appliquer le principe de moindres privilèges.
{:.alert-info}

Par exemple, si on veut créer un fichier sur un managed node en mode ad hoc et que cela nécessite des privilèges de type `sudo`, on s'y prend ainsi :

```bash
ansible all -i inventory.ini -m shell -a 'touch /opt/ansible_test_file' --become
```

Si le compte `sudo` nécessite un mot de passe, il est possible de faire comme suit :

```bash
ansible all -i inventory.ini -m shell -a 'touch /opt/ansible_test_file' --become --ask-become-pass
```

Et si on doit spécifier une autre clé ssh que celle qui figure dans l'inventaire :

```bash
ansible all -i inventory.ini -m shell -a 'touch /opt/ansible_test_file' --become --private-key=/chemin/vers/private-key
```

Il est également possible de spécifier un utilisateur précis. Il faut juste s'assurer au préalable que celui-ci existe bien sur le managed node et possède les droits nécessaires à l'exécution de la tâche :

```bash
ansible all -i inventory.ini -m shell -a 'touch /opt/ansible_test_file' --become --become-user=adminsys
```

## ☝️ Résumé

Ansible est un outil simple et puissant permettant de déployer facilement une configuration, des fichiers ou des instructions à exécuter. Attention à bien privilégier l'installation via le gestionnaire de paquet `pip` plutôt que par le biais d'`apt`.

---

## 📝 Quiz

{% capture quiz_data %}
[
  {"question": "Il est obligatoire d'installer Ansible sur les managed nodes", "options": ["Oui, sinon ça ne fonctionne pas", "Non, il suffit d'avoir Python", "Cela dépend si le managed node est sous Windows ou Linux"], "correct": 1},
  {"question": "Quel mode de connexion utilise Ansible ?", "options": ["Pull", "Push", "Commit"], "correct": 1},
  {"question": "En quel langage est développé Ansible ?", "options": ["NEW USER", "C++", "Perl", "Python"], "correct": 3},
  {"question": "Quelle option permet d'exécuter une tâche Ansible avec une élévation des privilèges ?", "options": ["--sudo", "--su", "--as-root", "--become"], "correct": 3}
]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

Maintenant qu'Ansible est prêt à l'emploi, à toi de jouer !

En utilisant le mode "ad hoc", crée plusieurs commandes exploitant différents modules :

- Ping Test : Vérifier la connectivité de tous les managed nodes d'un inventaire
- Information Gathering : Collecter et afficher la version de l'OS de chaque managed nodes d'un inventaire
- File Operations : Créer un fichier nommé "challenge.txt" avec le contenu "Hello Ansible" dans un répertoire /tmp sur tous les managed nodes d'un inventaire
- Custom Script Execution : Écrire et exécuter un script Bash qui va récupérer l'état des paquets installés sur chacun des managed nodes d'un inventaire

### 🧐 Critères d'acceptation

Tu as écrit le contenu du script bash et le contenu des commandes ad hoc.

Exemple ci-dessous 👇

**Script Bash :**

```bash
#!/usr/bin/bash
echo 'ok'
```

**Ad hoc commands Ansible :**

```bash
ansible <inventory> <target> -m <module>
```
