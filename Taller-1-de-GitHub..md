# Taller de Git/Github

## Configura la teva identitat:

* $ git config --global user.name "UserName" 
* $ git config --global user.email user@email.com

**Comprova la teva identitat:**

* $ git config --list


***

## Crear un repositori Git a partir d'un directori existent.

**Ens baixem el paquet .tar:**
* $ wget http://www.princeton.edu/~luet/GitWorkshop/\git_cheatsheet_init.tar

**Descomprimim:**
* $ tar xf git_cheatsheet_init.tar

**Entrem al directori nou:**
* $ cd git_cheatsheet
* $ ls

**Inicialitzem el repositori:**
* $git init

**Comprovem els fitxers que hi han dins:**
* $ ls -a

***

## Estat de la repo.

**Comprovem l'estat de Git:**
* $ git status

***

## Afegir fitxers: staging fitxers per a commit.

**Utilitzem la comanda "add":**
* $ git add getting_repo.md index.md tohtml.sh

**Comprovem l'estat de Git:**
* $ git status

***

## Fent commit de fitxers.

**Utilitzem la comanda "commit":**
* $ git commit -m "Primer commit"