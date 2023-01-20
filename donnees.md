# Données de Collectif Objets

## Schéma d'infrastructure général

![Schéma d'infrastructure général](https://github.com/betagouv/collectif-objets/raw/main/doc/infrastructure.drawio.svg)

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

Pour les données de POP (Palissy) nous devons pour l'instant les scrapper. L'export publié sur data.gouv.fr n'est pas assez complet pour nos besoins, il manque beaucoup de colonnes. Il n'est pas mis à jour fréquemment. Le code du scraper POP est disponible sur le repo GitHub [pop-scraper](https://github.com/adipasquale/pop-scraper). Il tourne sur la plateforme SaaS [Zyte](https://app.zyte.com/)

### Republication des données sources

Pour simplifier la réutilisation des données, notamment leur synchronisation vers l'appli Rails Collectif Objets, nous avons déployé une plateforme publique. Elle utilise la librairie [datasette](https://github.com/simonw/datasette/) qui permet de publier très simplement une base de données SQLite et de fournir une interface visuelle web avec des filtres, et une API JSON sans aucune configuration.

Cette application est hébergée sur Fly.io car le déploiement y est très simple. Elle est accessible sur https://collectif-objets-datasette.fly.dev/. Son code est disponible sur le repo Github [collectif-objets-datasette](https://github.com/adipasquale/collectif-objets-datasette)

### Processus technique de mise à jour

1. depuis `pop-scraper` lancer un scrap de la base palissy : `poetry run scrapy crawl pop_api -a base_pop=palissy -s LOG_LEVEL=INFO`
2. depuis `pop-scraper` lancer un scrap de la base merimee : `poetry run scrapy crawl pop_api -a base_pop=merimee -s LOG_LEVEL=INFO`
3. depuis `collectif-objets-datasette` reconstruire la base sqlite : ``