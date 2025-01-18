# Overdracht
## Index
- [Broncode](#broncode)
- [Contact gegevens](#contact-gegevens)
- [Opstelling](#opstelling)
- [Verwijderen omgeving](#verwijderen-omgeving)
- [Aanmaken nieuwe omgeving](#aanmaken-nieuwe-omgeving)

## Broncode
De broncode van het project staat op GitLab en is verdeeld over vier repositories:
- frontend: Bevat de broncode voor de webapp.
- backend: Bevat de API en backend-logica.
- infra: Bevat de infrastructuurcode.
- documentation: Bevat het ontwikkelproces van het team.
In alle repositories buiten documentation staat er ook uit leg over de code in
### Branches
Er wordt gebruikgemaakt van de volgende branches binnen de repositories buiten in documentation:
- dev: Wordt gebruikt voor vroege ontwikkelingsstadia en bevat de meest recente wijzigingen.
- staging: Een testomgeving die de productieomgeving nabootst. Hier worden wijzigingen getest voordat ze naar production worden gemerged. Deze branch is gekoppeld aan een website die draait op AWS
- production: De stabiele branch met de volledig geteste en goedgekeurde code. De live productieomgeving draait op AWS.

## Contact gegevens
Om toegang tot de broncode te krijgen dan kan u tot 15 september terech bij:
- Robin Bierten: robin.bierten@student.odisee.be
- Pjotr Brunain: pjotr.brunain@student.odisee.be

Om later nog toegang te krijgen kan u terecht bij: 
- Joris Maervoet: joris.maervoet@odisee.be

## Opstelling
![schema](../images/schema.png)
De omgeving is gehost op AWS Europa(Paris). Voor een eventueel gebruiker kan men IT dienst vragen om deze voor hen aan te maken. Als men deze gebruiker de toevoegd aan de groep “normale_user_group” dan zou deze de nodig rechten moeten hebben om de infrastructuur opstelling aan te kunnen passen.
Het project bestaat uit 2 docker containers 1 voor frontend en een voor backend bovedien is er ook nog een database. Bij het builden van de backend container moet de url van frontend worden mee gegeven en de gegevens van de databank. Op dit moment staan er 2 werkende omgevingen online de eerste is staging(https://bakkerij.staging.vzwkompas.be/) en production(https://bakkerij.vzwkompas.be/).
Deze 2 hebben elks een configuraties bestand(tfstate) maar er is ook een overkoepelende configuratie bestand wat mogelijk maakt om eventueel nog een extra omgeving toe te voegen. Deze 3 bestanden kan men terug vinden in de S3-bucket “vzw-kompas-tfstate” in de respectievelijk folder staging, production of general.

## Verwijderen omgeving 

## Huidige situatie
De omgeving is gehost op AWS Europa(Paris). Voor een eventueel gebruiker kan men aan de IT dienst vragen om deze voor hen aan te maken. Als men deze gebruiker toevoegd aan de groep “normale_user_group” dan zou deze de nodig rechten moeten hebben om de infrastructuur opstelling aan te kunnen passen.

## Opbouw project
Het project bestaat uit 2 docker containers, 1 voor frontend en een voor backend. Hiernaast is er ook nog een database. 

Bij het builden van de backend container moet de url van frontend worden mee gegeven en de gegevens van de databank. Op dit moment staan er 2 werkende omgevingen online, de eerste is staging(https://bakkerij.staging.vzwkompas.be/) en de tweede is production(https://bakkerij.vzwkompas.be/).

Deze 2 omgevingen hebben elk een configuratie bestand(tfstate) maar er is ook een overkoepelend configuratie bestand wat mogelijk maakt om eventueel nog een extra omgeving toe te voegen. Deze 3 bestanden kan men terug vinden in de S3-bucket “vzw-kompas-tfstate” in de respectievelijk folder staging, production of general.

![schema](../images/schema.png)

## Verwijderen

Om een omgeving te verwijderen moet men terraform installeren end het volgend bestand aan maken “main.tf”.
```hcl
terraform { 
backend "s3" {
    bucket  = "vzw-kompas-tfstate"
    key     = "***/terraform.tfstate" #verander de *** naar de correcte folder naam 
    region  = "eu-west-3"
    encrypt = true
  }
}
```
Om de omgeving te verwijderen zal er ook een access key nodig zijn. Deze zal de IT-dienst moeten aan maken want de gewone gebruiker kan deze niet aanmaken. 
Access key aanmaken:
-	Ga naar IAM 
-	Users
-	Selecteer de gebruiker waar men een access key voor wilt
-	Ga naar tab Security credentials
-	Create access key
-	Kies voor de optie “local code”
-	Accepteer de recommendation 
-	Download het CSV bestand

Voor het effectief verwijderen van een omgeving zal men een terminal moeten open doen en naar folder gaan waar de main.tf staat. Ten tweede moet het volgende command worden uit gevoerd.
``` bash
export AWS_ACCESS_KEY_ID=***  
export AWS_SECRET_ACCESS_KEY=***
export AWS_DEFAULT_REGION=eu-west-3
terraform init
terraform destroy
```
Vervand de *** door de corecte gegevens..

## Update omgeving
Als men iets wil aanpassen dan zal men rekening moeten houden met de [Branching strategy](./Branching_strategy.md).
### Frontend
Als Er een nieuwe versie van frontend online moet komen dan zal men moeten mergen naar de branche die men wilt update.
### Backend
Als Er een nieuwe versie van frontend online moet komen dan zal men moeten mergen naar de branche die men wilt update.
Als de migrations en de seeder opnieuw moeten worden uitgevoerd dan zal me dit handmatig moeten starten in de pipeline van de branch.
![pipeline button](pipeline_button.png)
![jobs backens](jobs_backend.png)
Als men op de create-jump-host run knop duwt dan zullen de migrations en seeders opnieuw gerund.
### Infra
Op de branches staging en develpemont kan men de 3 verschillende terraform jobs die men kan starten.
![hobs infra](jobs_infra.png) 
"deploy_general_infrastructure" en "deploy_service_accounts" gaan hetzelfde doen op staging en production.
"deploy_infrastructure" Gaat de omgeving opzetten voor de despetrefende branch. 

## Aanmaken nieuwe omgeving
Bij elke terrafrom omgeving moet dit commando eerst worden gebruikt met de correcte gegevens.
``` bash
export AWS_ACCESS_KEY_ID=***  
export AWS_SECRET_ACCESS_KEY=***
export AWS_DEFAULT_REGION=eu-west-3
```
### General infrastructer
Er moet maar 1 general infratructer zijn dus als er één online is dan moet er geen worden gecreerd.
Om dit te runnen moeten er 4 variablen worden toegevoegd aan het bestand "terraform.auto.tfvars"

```terraform 
access_key = ""
secret_key = ""
vpc_name= ""
vpc_cidr_block = ""  //ip-address block dat gaat gebruikt worden
```
Hierna moet men in the terminal de volgende commands doen.
```bash
terraform init
terraform apply
```

### Infrastructure

```terraform 
access_key = ""
secret_key = ""
region = "eu-west-3"
db_pass = ""  //ALLe variablen met db moeten dezelfde zijn al bij de docker container van backend
db_name = ""
db_user = ""
db_port = 5432
subnet_name = ""
subnet_cidr_block_1 = ""  // moet binnend de cidr block vallen van de general infrastructure
subnet_cidr_block_2 = ""  // moet binnend de cidr block vallen van de general infrastructure
frontend_port = 80 
branch_name = ""
backend_cpu = 256
backend_image = "registry.gitlab.com/ikdoeict/vakken/opo_agile_team_project/projecten/2425/2425_atp_bakkerij2/backend/***" //veranader de *** naar de correcte container naam
backend_memory = 512
backend_port = 80
frontend_cpu = 256
frontend_memory = 512
frontend_image = "registry.gitlab.com/ikdoeict/vakken/opo_agile_team_project/projecten/2425/2425_atp_bakkerij2/frontend/***" //veranader de *** naar de correcte container naam
```

```hcl
```

## Deployment

### Opzetten HTTPS op AWS Load Balancers met Certbot
Volg de onderstaande stappen om HTTPS op de AWS load balancers in te stellen:

1. Zorg ervoor dat er een EC2-instance beschikbaar is waarop Certbot kan draaien. (In de huidige situatie zijn er al EC2-instances voorzien voor zowel productie als staging.)

![Certbot instances](../images/Certbot_instances.png)

2. Zorg ervoor dat er een SSH-keypair aan de EC2-instance is gekoppeld waarmee je verbinding wilt maken. Pas het keypair aan of voeg het toe volgens de instructies in de AWS-tutorial: [Add or replace a public key on your Linux instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/replacing-key-pair.html). Het huidige keypair kan aangevraagd worden bij Pjotr Brunain via: [pjotr.brunain@student.odisee.be](mailto:pjotr.brunain@student.odisee.be).

3. Zorg ervoor dat de EC2-instance van de gewenste omgeving actief is en noteer het privé-IP-adres van deze instance.

![Privaat IP adres](../images/Private_Ip_Address.png)

4. Navigeer naar de Target Groups tab in de AWS-console en selecteer de specifieke target group waarvoor je het certificaat wilt vernieuwen of aanmaken.

![Target group location](../images/TG_Location.png)
![Target group selection](../images/TG_Selection.png)

5. Deregistreer de bestaande geregistreerde targets in deze target group en registreer de EC2-instance met het eerder genoteerde privé-IP-adres.

![Target group panel](../images/TG_Panel.png)
![Target group register panel](../images/TG_Register_Panel.png)

6. Maak verbinding met de juiste EC2-instance via SSH en voer de volgende commando’s uit om een nieuw certificaat te genereren of te vernieuwen, en dit certificaat in AWS ACM te importeren:
```sh
sudo /opt/certbot/bin/certbot certonly --apache -d <Gewenste url>
sudo aws acm import-certificate --certificate fileb:///etc/letsencrypt/live/<Gewenste url>/cert.pem --certificate-chain fileb:///etc/letsencrypt/live/<Gewenste url>/fullchain.pem --private-kay fileb:///etc/letsencrypt/live/<Gewenste url>/privkey.pem
```

7. Sluit de EC2-instance af zodra het certificaat is vernieuwd of aangemaakt.
8. Deregistreer de EC2-instance van de target group waaraan deze zojuist werd toegevoegd.
9. Navigeer naar de load balancers en selecteer de juiste load balancer.

![alt text](../images/LB_Location.png)
![alt text](../images/LB_Selection.png)

10. Selecteer de HTTPS Listener.

![alt text](../images/LB_Listeners.png)

11. Klik op de Certificates tab en selecteer de Change Default knop.

![alt text](../images/LB_Certificates.png)

12. Selecteer het juiste certificaat dat je zojuist hebt aangemaakt en stel dit in als standaard.
