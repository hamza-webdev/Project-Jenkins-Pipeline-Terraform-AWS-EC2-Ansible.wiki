**Molecule** est un outil dédié au développement et aux tests de rôles Ansible. L’idée est d’encourager une approche industrielle du développement des rôles Ansible, afin d’avoir un code :
* propre
* bien écrit
* facile à comprendre
* facile à maintenir 
**Molecule permet :**

* de tester des instances multiples
* sur des systèmes de virtualisation différents (Docker, Vagrant…)
* avec des frameworks de tests différents (Test infra, GOSS…)
## Installation
Molecule est un outil fait en Python, la meilleure solution d’installation passe par PIP : 
````
pip install --user molecule
````
## Initialisation d’un rôle :
> Un rôle peut et doit être développé en dehors d’un projet complet Ansible : le 
  développement d’un rôle est un projet à part entière.
  De cette manière, on rendra le rôle indépendant et réutilisable.
  Pour initialiser un rôle avec Molecule, on donne au minimum 3 paramètres :
````
$> molecule init role --role-name test_molecule --driver-name vagrant --verifier-name goss
````
1. role-name : nom du rôle
2. driver-name : driver de virtualisation (Docker, Vagrant, EC2…)
3. verifier-name : framework de test (Goss, Test Infra…)
> Par défaut, si on ne donne pas un — driver-name et/ou un — verifier-name, le rôle est créé avec Docker et Test Infra.
> Goss est un outil de test d’infrastructure simple et friendly, comme on le verra

***
> L’initialisation d’un rôle avec Molecule fait intervenir ansible-galaxy pour la partie génération automatique des répertoires et fichiers, et rajoute un répertoire molecule dans le projet :
````
.
├── README.md
├── defaults
│   └── main.yml
├── handlers
│   └── main.yml
├── meta
│   └── main.yml
├── molecule
│   └── default
│       ├── INSTALL.rst
│       ├── molecule.yml
│       ├── playbook.yml
│       ├── prepare.yml
│       ├── tests
│       │   └── test_default.yml
│       └── verify.yml
├── tasks
│   └── main.yml
└── vars
    └── main.yml
````
> Cette commande devrait exécuter les tests Molecule en se basant sur ce qui existe dans le répertoire molecule du projet.
````
$ molecule test
````
### Matrice de test :

````
└── default
    ├── lint
    ├── destroy
    ├── dependency
    ├── syntax
    ├── create
    ├── prepare
    ├── converge
    ├── idempotence
    ├── side_effect
    ├── verify
    └── destroy
````
* dependency : installe les dépendances ansible-galaxy nécessaires à l’exécution du rôle
* create : création de la VM
* prepare : exécution du playbook prepare.yml sur la VM (préparation de l’environnement, comme les prérequis)
* converge : exécution du playbook playbook.yml sur la VM (exécution du rôle)
* verify : exécution du playbook verify.yml sur la VM (tests unitaire, vérification de la bonne exécution du rôle)
* destroy : destruction de l’environnement et de la VM
### Répertoire molecule :
> Lors de l’initialisation d’un rôle avec Molecule, on constate la présence d’un répertoire molecule.

> Ce répertoire contient tout ce qu’il faut pour que Molecule puisse passer les tests, grâce à la commande “molecule test” 👍 
````
└── default
    ├── INSTALL.rst
    ├── molecule.yml
    ├── playbook.yml
    ├── prepare.yml
    ├── tests
    │   └── test_default.yml
    └── verify.yml
````
### INSTALL.rst
> Contient des informations d’installation de packages supplémentaires selon le Driver de virtualisation sélectionné (dans notre cas, Vagrant) :
````
*******
Vagrant driver installation guide
*******

Requirements
============

* Vagrant
* Virtualbox, Parallels, VMware Fusion, VMware Workstation or VMware Desktop
* python-vagrant

Install
=======

.. code-block:: bash

    $ sudo pip install python-vagrant
````
### molecule.yml
> Contient le paramétrage de Molecule. On y retrouve notamment les informations concernant le Driver de virtualisation et l’outil de test :
````
---
dependency:
  name: galaxy
driver:
  name: vagrant
  provider:
    name: virtualbox
lint:
  name: yamllint
platforms:
  - name: instance
    box: centos/7
    ### ON rajoute quelques options afin que la VM ne prenne pas trop de ressources
    memory: 512
    cpus: 1
provisioner:
  name: ansible
  lint:
    name: ansible-lint
scenario:
  name: default
verifier:
  name: goss
  lint:
    name: yamllint
````
### playbook.yml
> Défini le playbook “Converge”, qui permet de tester le rôle en lui-même. (s’il y a des paramètres pour faire fonctionner le rôle, on pourra les mettre ici)
````
---
- name: Converge
  hosts: all
  roles:
    - role: role_sample
````
### prepare.yml
> Défini le playbook “Prepare”, qui permet de préparer l’environnement de la VM AVANT que le playbook “Converge” soit exécuté. (Par exemple, installer Java ou bien créer des users/groups)
````
---
- name: Prepare
  hosts: all
  gather_facts: false
  tasks:
    - name: Install python for Ansible
      raw: test -e /usr/bin/python || (apt -y update && apt install -y python-minimal)
      become: true
      changed_when: false
````
### tests/test_default.yml
> Contient les tests qui seront exécutés lors de la phase “Verify”.
````
# Molecule managed
---
file:
  /etc/hosts:
    exists: true
    owner: root
    group: root
````

## Pour acceder aux containers:
````
$> molecule login # affiche list de ts les containers
$> molecule login -h ubuntu-18.04 
````



