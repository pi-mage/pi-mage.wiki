# Développement avec IntelliJ

## Automatiser la compilation SCSS

Pour éviter d'avoir à tapper la commande `npm run dev` à chaque modification du style, on peut utiliser un plugin.
Dans les paramètres de IntelliJ :
1. dans l'onglet `Plugins > Marketplace` : Installer le plugin `File Watchers`
2. dans l'onglet `Tools > File Watchers` : Cliquer sur `+`, remplir comme suit, puis cliquer sur OK, puis OK
    * dans le champ `Program` mettre `npm`
    * dans le champ `Arguments` mettre `run dev`