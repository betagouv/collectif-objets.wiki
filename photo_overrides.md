# Photos Overrides

Les overrides de photos permettent d'intégrer des photos de bases locales non reversées dans POP.

## Processus général

### Travail préliminaire en local

- récupérer les photos et le lien avec la référence palissy depuis le département
- s'assurer que les noms de fichiers sont corrects et présents
- isoler les photos qui nous concernent
- les uploader sur S3 public
- lancer le script pour importer les ObjetsOverrides dans la db
- resynchroniser les objets

### En prod

`scalingo --app collectif-objets-prod --region osc-secnum-fr1 run bash`

```sh
curl csv > tmp.csv`
rake objet_overrides:import[tmp.csv]
rails runner "SynchronizeObjetsJob.perform_inline('52')"
```

## Détails par département

## 52 Haute Marne ipamela

```
mysql -u root
CREATE DATABASE hautemarne;
mysql -u root --database hautemarne < ipamela.sql
```

```sql
select
	Illustration.FNU AS "filename",
	palissy.REF
from Illustration
left join sysLinks on
	sysLinks.BASE1 = "palissy" and sysLinks.BASE2 = "Illustration"
	and sysLinks.Handle2 = Illustration.Handle
left join palissy on
	sysLinks.Handle1 = palissy.Handle
WHERE palissy.REF LIKE 'PM%'
	;
```

export to `2022_11_ipamela_hautemarne.csv` with TablePlus

- j'ai environ 7000 photos pour 1500 objets dans la base ipamela de la haute marne
- actuellement on a deja 1305 objets avec des photos de palissy sur les 1927 de la haute marne = 68%
- on ajoute des photos pour 438 objets parmi les 622 sans photos
- on passera donc a un total de 1743/1927 objets avec photos soit 90%

exemple d'objets qui gagnent des photos :

- https://www.pop.culture.gouv.fr/notice/palissy/PM52001945
- https://www.pop.culture.gouv.fr/notice/palissy/PM52001706
- https://www.pop.culture.gouv.fr/notice/palissy/PM52001629

exemple d'objets parmi les 184 qui resteront sans photo :

- https://www.pop.culture.gouv.fr/notice/palissy/PM52000168
- https://www.pop.culture.gouv.fr/notice/palissy/PM52001731
- https://www.pop.culture.gouv.fr/notice/palissy/PM52001419

⚠️ abandon pour cause de problème de cohérence des données :

Dans la table Palissy, il me semble que les REF (les identifiants uniques) sont erronés.

Par exemple la REF PM52001629 est un ciboire à Charmes selon la table de iPamela or [c’est une statuette à Rolampont selon Palissy](https://www.pop.culture.gouv.fr/notice/palissy/PM52001629)

J’ai essayé de mieux comprendre si l’information correcte était en fait dans la table compObjets mais ça n’a pas l’air d’être le cas.


