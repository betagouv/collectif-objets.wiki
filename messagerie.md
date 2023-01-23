
## Domaines configurés dans Send In Blue

Sur le compte Collectif Objets, sous-compte de beta.gouv . cf https://app.sendinblue.com/senders/domain/list

- reponse.collectifobjets.org 
- reponse-staging.collectifobjets.org
- reponse-loophole.collectifobjets.org 

## Zones DNS 

Configurées sur Gandi.net pour que les emails reçus sur ces domaines aillent vers Send In Blue.

```sh
mail._domainkey.reponse 10800 IN TXT "k=rsa;p=xxxxxx"
reponse 10800 IN MX 10 inbound1.sendinblue.com.
reponse 10800 IN MX 20 inbound2.sendinblue.com.
reponse 10800 IN TXT "sendinblue-code:yyyyyyy"
reponse 10800 IN TXT "v=spf1 include:spf.sendinblue.com mx ~all"

# repeated for reponse-staging and reponse-loophole
```

## Configuration des webhooks sur Send In Blue

uniquement accessible via l'API de SIB cf `scripts/create_sib_webhooks.sh`

- reponse.collectifobjets.org -> https://collectifobjets.beta.gouv.fr/api/v3/inbound_emails
- reponse-staging.collectifobjets.org️ -> https://staging.collectifobjets.org/api/v3/inbound_emails
- reponse-loophole.collectifobjets.org -> https://collectifobjets-mail-inbound.loophole.site

## Développement en local

`make tunnel` : expose la route `localhost/api/v3/inbound_emails` sur l'URL publique https://collectifobjets-mail-inbound.loophole.site grace a [loophole](https://loophole.cloud/) 