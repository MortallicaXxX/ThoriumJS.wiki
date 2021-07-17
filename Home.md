Welcome to the ThoriumJS wiki!

Thorium c'est quoi ?
C'est un framework dont le but est de réaliser plus facilement des interfaces web / app web / pwa / apk (ionic).

Comment on l'utilise ?
Thorium peut être utiliser en javascript client-side ou en javascript || php en serveur-side.

Pourquoi c'est intéressant.
Le but de thorium est d'avoir une plus grande facilitée d'interaction entre les éléments html en les rendant self-listener , c'est à dire qu'il peuvent intégrer leurs propre processus / variables afin d'établir une meilleur interaction vis à vis de leurs environnements.

Comment thorium se met en place ?
Le seul besoin est le cdn disponible à l'adresse : https://thoriumcdn.herokuapp.com/cdn/thorium.js
Qu'est ce qui se met en place avec le cdn ?
Thorium offre des outils qui sont les suivants : 
- THORIUM_ENGINE qui est le "moteur" de thorium
 - initialise => processus d'initialisation de la chaine thorium
 - update => processus d'update de la chaine thorium
 - resize => processus de resize de la chaine thorium
 - addTemplate => ajout d'un template pour le GUI (général user interface) de thorum
 - setUI => processus d'ajout d'un ui à un template
 - frameUpdate => processus d'updateFrame de la chaine thorium
 - vec2 => (params 1=x , 2=y) return vecteur 2D
 - lerp => (params 1=vec2D , 2=vec2D , pourcentage ) return interpolation de lerp entre point 1 et 2 à x%
 - cssStyle => retourne les prop css d'un élément déclarer dans une feuille css.
 - cssToValue => retourne la valeur int de la propriete css.
 - addCss => ajoute une feuille css à l'application ( majoritairement utiliser avec une déclaration de component)
 - get => requete get xmlhttmp à l'adresse choisie
 - post => requete post xmlhttmp à l'adresse choisie
 - components => retourne un component thorium sur base de la normalisation de son parametre
 - entity => retourne les entitées thorium déclarée
 - addEntity => ajoute une entitée au gestionaire d'entitée de thorium
 - animation => ajoute une animation à une entitée
 - GUI => set du général user interface ( à faire une seule fois ) 
 - log => utilisation de la console thorium affin de remonter des messages
- ModelAnimation
- ThoriumCaches
- ThoriumComponent
- ThoriumConsole
- ThoriumDialog
- FILTRES
- MobileApp
- Widget
- PLATFORM
- STATS
- THORUS
- ThoriumMath
- KeyStat
- MouseStat
- Controls
- ScreenStat
- DATASTORAGE
- UIelement
- UI
- ID_UIelements
- GUI
