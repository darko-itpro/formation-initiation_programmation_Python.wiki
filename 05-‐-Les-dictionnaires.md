Fichiers de travail
Pour les exercices de cet énoncé, vous allez travailler avec les fichiers suivants :
* `exos/exo_05.py`qui vous est fourni.

Nous allons travailler sur une notion d’épisode plus *complexe*. Un épisode contiendra un titre, une durée et une information si il a été vu ou non.

Nous avons déjà vu un exemple de donnée structurée sous forme de liste dans les exercices précédents.

Il s’agit d’un type de représentation de données que vous obtiendrez dans certains cas comme lors de la lecture de fichiers CSV ou l’interrogation de bases de données. Mais cette structure est « peu pratique ». Aussi, nous allons travailler sur des données structurées en dictionnaires.

Le fichier `exos/exo_05.py` vous propose quelques données dont, par exemple, 

```python
episode_viewed = {"title":"The new Project",
                  "duration":98,
                  "viewed":True}
```

## Rappels
### Accéder à une valeur
`my_dict[key]` retourne la valeur associée à `key`

### Vérifier si une clef existe dans le dictionnaire
`key in my_dict` retourne `True` si `key` est une clef du dictionnaire, sinon `False`.

### Modifier la valeur associée à une clef ou créer le couple clef/valeur
`my_dict[key] = value`, si `key` est une clef du dictionnaire, sa valeur est modifiée sinon le coule est créé.

## Prise en main des dictionnaires
Commencez par prendre en main le dictionnaire en accédant aux différents champs.

## Une fonction pour savoir si l’épisode est vu
Nous allons devoir adapter notre fonction. Créez une nouvelle fonction `is_viewed(épisode)` dans ce fichier. Cette fonction doit retourner `True`si l’épisode est vu sinon `False`. Testez avec les variables `episode_viewed` et `episode_not_viewed`.