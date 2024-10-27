## La playlist utilisateur
Nous allons reprendre saison de Big Bang Theory.

Les utilisateurs souhaitent suivre leur avancée dans une série, nous allons gérer ça sous forme d’une *playlist* qui sera une copie de la saison. Le prochain épisode à regarder est le premier de la playlist. Dès qu’il est vu, il est supprimé de la playlist.

Commencez par créer un nouveau module dans lequel vous faites appel à la fonction `pyflix.datasource.get_season()` et affectez le retour à une variable `bbt_s12`.

Créez  une copie de la liste de la saison 12 (`bbt_s12`) dans une variable `playlist` .

Pour simuler la vision d’un épisode (le premier de la playlist), affichez simplement son titre. En même temps, supprimez-le de la playlist.

La playlist ne contient que les épisodes restant à voir (actuellement un de moins que la série complète). Utilisez cette liste pour calculer la durée des épisodes restant **et calculez à nouveau, à partir de la liste de la saison**, sa durée totale pour comparer les deux valeurs.

Que remarquez-vous ?