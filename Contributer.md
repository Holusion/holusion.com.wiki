# installation

Nécessite un terminal. Pour windows, [windows subsystem for linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) est conseillé.

## Dépendances

**Note** : avec WSL, suivre les procédures "installations pour Ubuntu"

Certains paquets sont disponibles dans le "package manager" : 
```
sudo apt install imagemagick xcftools libav-tools git
```

D'autres nécessitent une installation manuelle : 

* [rvm](https://rvm.io/rvm/install)
* [nodejs](https://github.com/nodesource/distributions#deb) (version >=8)
* [git lfs](https://github.com/git-lfs/git-lfs/wiki/Installation)

## Mise en place

Cloner le dépôt (prévoir une [clé ssh](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) ) : 
```
git clone git@github.com:holusion/holusion.com
```
La copie peut être relativement longue (~3Go)...

Ensuite, se déplacer dans le nouveau répertoire
```
cd holusion.com
```

si `rvm` est correctement installé, il devrait prévenir que `ruby-x.x` n'est pas installé. Lancer la commande proposée, puis `cd ../holusion.com` pour actualiser rvm.

Enfin, installer les dernières dépendances :
```
gem install bundler
bundle
npm install
```
Si ces commandes ne fonctionnent pas, vérifier l'installation des dépendances.

Vous êtes prêt à [Contribuer](Contribuer)

