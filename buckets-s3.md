## CORS

Les buckets de photos uploadés doivent être configurés pour le CORS

cf https://www.scaleway.com/en/docs/storage/object/api-cli/setting-cors-rules/

```sh
aws s3api put-bucket-cors --bucket collectif-objets-development2 --cors-configuration file://scripts/s3buckets/cors-development.json
aws s3api put-bucket-cors --bucket collectif-objets-staging2 --cors-configuration file://scripts/s3buckets/cors-staging.json
aws s3api put-bucket-cors --bucket collectif-objets-production --cors-configuration file://scripts/s3buckets/cors-production.json
```

## Buckets où tous les fichiers sont publics

- `collectif-objets-public` : contient le fichier seeds.pgsql pour les review apps
- `collectif-objets-photos-overrides` : contient des photos d'objets à utiliser préférentiellement par rapport à POP

Pour configurer l'accès public utilisez la commande suivante :

`aws s3api put-bucket-policy --bucket collectif-objets-photos-overrides --policy file://bucket-policy-objet-overrides.json`

Avec le fichier suivant

```json
{
  "Version": "2022-09-21",
  "Id": "collectifobjets",
  "Statement": [
    {
      "Sid": "Allow public access on all photos overrides",
      "Effect": "Allow",
      "Principal": {
        "SCW": "project_id:xxxx-xxxx-xxxx"
      },
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "collectif-objets-public",
        "collectif-objets-photos-overrides"
      ]
    }
  ]
}
```
