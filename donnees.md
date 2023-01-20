# Données de Collectif Objets

## Schéma d'infrastructure général

![Schéma d'infrastructure général](https://github.com/betagouv/collectif-objets/raw/main/doc/infrastructure.drawio.svg)

[éditer](https://app.diagrams.net/#Uhttps%3A%2F%2Fgithub.com%2Fbetagouv%2Fcollectif-objets%2Fraw%2Fmain%2Fdoc%2Finfrastructure.drawio.svg)

## Données produites et stockées

La plupart des données stockées sur Collectif Objets sont publiques. Les exceptions sont :

- Les infos personnelles des conservateurs (email, numéro de téléphone)
- Les données de recensements. avant d'être validées et republiées sur POP, elles peuvent contenir des données à ne pas publier.

## Données importées et utilisées

Les données sur les communes (email de la mairie, numéro de téléphone etc…) proviennent de [service-public.fr](https://www.service-public.fr/).

Les données sur les objets monuments historiques sont celles de Palissy, la base patrimoniale hébergée sur la [Plateforme Ouverte du Patrimoine (POP)](https://www.pop.culture.gouv.fr/). 

Les données sur les conservateurs nous ont été transmises personnellement via un annuaire national en PDF.

### Récupération des données

Pour les données de service-public.fr nous utilisons [BaseAdresseNationale/annuaire-api](https://github.com/BaseAdresseNationale/annuaire-api). C'est un outil qui récupère et parse les exports XML de service-public.fr.

Pour les données de POP (Palissy) nous devons pour l'instant les scrapper. L'export publié sur data.gouv.fr n'est pas assez complet pour nos besoins, il manque beaucoup de colonnes. Il n'est pas mis à jour fréquemment. Le code du scraper POP est disponible sur le repo GitHub [pop-scraper](https://github.com/adipasquale/pop-scraper).

### Republication des données sources

Pour simplifier la réutilisation des données, notamment leur synchronisation vers l'appli Rails Collectif Objets, nous avons déployé une plateforme publique. Elle utilise la librairie [datasette](https://github.com/simonw/datasette/) qui permet de publier très simplement une base de données SQLite et de fournir une interface visuelle web avec des filtres, et une API JSON sans aucune configuration.

Cette application est hébergée sur Fly.io car le déploiement y est très simple. Elle est accessible sur https://collectif-objets-datasette.fly.dev/. Son code est disponible sur le repo Github [collectif-objets-datasette](https://github.com/adipasquale/collectif-objets-datasette)

### Processus technique de mise à jour

1. depuis `pop-scraper` lancer un scrap des bases palissy et merimee 

```sh
poetry run scrapy crawl pop_api -a base_pop=palissy -s LOG_LEVEL=INFO
poetry run scrapy crawl pop_api -a base_pop=merimee -s LOG_LEVEL=INFO

# optional to follow progress : 
# total_lines=327695; while true; do lines=$(wc -l tmp/merimee.csv | awk '{print $1}'); printf "Progress: %.2f%%\n" $(echo "$lines/$total_lines*100" | bc -l); sleep 1; done

ls tmp/
# should look like
# 826M Jan 20 08:55 merimee.csv
# 269M Jan 20 08:55 merimee_to_memoire.csv
# 367M Jan 20 08:44 palissy.csv
#  81M Jan 20 08:44 palissy_to_memoire.csv
# 2.0M Jan 20 08:44 palissy_to_merimee.csv
```

2. reimporter les données des mairies

TODO

2. depuis `collectif-objets-datasette` 

importer les données scrappées dans data_scrapped

```sh
make prepare_sqlite
make deploy
```

3. depuis `collectif-objets`

```sh
scalingo --app collectif-objets-prod --region osc-secnum-fr1 run \ 
  rails runner "Synchronizer::SynchronizeObjetsJob.perform_inline({'interactive' => true})"
```

TODO edifices