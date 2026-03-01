# TP 1.1 – Configuration initiale

**Objectif** : Configurer Git correctement sur votre machine.

## Tâches

1. Vérifier la version de Git installée
2. Configurer votre nom et email (global)
3. Configurer l'éditeur par défaut (VS Code ou VS Codium)
4. Créer des alias pour les commandes fréquentes : `st`, `co`, `br`, `ci`, `lg`

## Vérification finale

```bash
git config --list
```

→ `user.name`, `user.email`, `core.editor` et les alias doivent être présents.

## Commandes à taper

```bash
# 1. Vérifier la version
git --version

# 2. Configurer l'identité
git config --global user.name "Votre Nom"
git config --global user.email "votre@email.com"

# 3. Configurer l'éditeur
git config --global core.editor "code --wait"
# ou VS Codium : git config --global core.editor "codium --wait"

# 4. Créer des alias
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --graph --oneline --all"
```

> Ce TP ne nécessite pas de cloner ce dépôt — tout se passe en ligne de commande globale.
