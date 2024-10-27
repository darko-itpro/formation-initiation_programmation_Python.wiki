Nous allons lancer un service de streaming vidéo, PyFlix, un peu comme Netflix mais en Python. Nous allons donc gérer un catalogue.

Le module `pyflix.datasource`  contient une fonction nommée `get_season()` qui retourne la liste des épisodes de la saison 12 de Big Bang Theory. Nous allons extraire des informations de cette liste.

## Utiliser une fonction d’un autre module
Pour utiliser cette fonction, ajoutez au début du module qui contiendra votre code la ligne :
```python
import pyflix.datasource as ds
```

Vous pourrez maintenant utiliser la fonction avec l’instruction :
```python
ds.get_season()
```

## Créez une référence de la donnée
Affectez le retour de cette fonction à une variable `bbt_s12`. Il s’agit de la donnée de référence de la saison chargée en mémoire dans votre module.

Nous considérons que **chaque épisode dure 23 minutes**, combien de temps dure la saison ? Vous pouvez conserver cette durée en minutes, il n’est pas demandé de la formater. 

## Gérez votre playlist du soir
Il faudra aller au lit dans **2 heures** maximum, je voudrai créer une liste des épisodes que je regarderai.
Pour cela, commencez par déterminer le nombre d’épisodes qu’il sera possible de visionner à la suite en entier.
À partir de `bbt_s12` , créez une liste à partir du début de `bbt_s12` et de ce nombre d’épisodes.

Quel est le titre du dernier épisode que nous allons regarder ?