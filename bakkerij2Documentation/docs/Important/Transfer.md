# Overdracht
## Index
- [Overdracht](#overdracht)
  - [Index](#index)
  - [Broncode](#broncode)
    - [Branches](#branches)
  - [Contactgegevens](#contactgegevens)
  - [Huidige situatie](#huidige-situatie)
    - [File upload](#file-upload)
  - [Opbouw project](#opbouw-project)
  - [Prijs](#prijs)
  - [Dockerconfiguratie](#dockerconfiguratie)
    - [Frontend](#frontend)
    - [Backend](#backend)
  - [Serviceaccounts](#serviceaccounts)
  - [Verwijderen omgeving](#verwijderen-omgeving)
    - [Benodigde Toegang](#benodigde-toegang)
    - [Verwijderen van de Omgeving](#verwijderen-van-de-omgeving)
  - [Update omgeving](#update-omgeving)
    - [Access tokens](#access-tokens)
      - [Deploy\_db](#deploy_db)
      - [aws\_ecs\_container\_pull](#aws_ecs_container_pull)
      - [prometheus\_pipeline\_monitoring](#prometheus_pipeline_monitoring)
    - [Frontend en Backend](#frontend-en-backend)
    - [Infra](#infra)
  - [Aanmaken nieuwe omgeving](#aanmaken-nieuwe-omgeving)
    - [General infrastructure](#general-infrastructure)
    - [Infrastructure](#infrastructure)
    - [Opzetten HTTPS op AWS Load Balancers met Certbot](#opzetten-https-op-aws-load-balancers-met-certbot)

## Broncode
De broncode van het project bevindt zich in GitLab en is onderverdeeld in vier repositories:
- frontend: Bevat de broncode voor de webapplicatie.
- backend: Bevat de API en backend-logica.
- infra: Bevat de infrastructuurcode.
- documentation: Bevat documentatie over het ontwikkelproces van het team.
  
In alle repositories, behalve documentation, is er aanvullende uitleg over de code.
### Branches
Binnen de repositories (behalve documentation) wordt gebruikgemaakt van de volgende branches:
- dev: Wordt gebruikt voor vroege ontwikkelingsstadia en bevat de meest recente wijzigingen.
- staging: Een testomgeving die de productieomgeving nabootst. Hier worden wijzigingen getest voordat ze naar production worden gemerged. Deze branch is gekoppeld aan een website die draait op AWS
- production: De stabiele branch met de volledig geteste en goedgekeurde code. De live productieomgeving draait op AWS.

## Contactgegevens
Voor toegang tot de broncode kunt u tot 15 september contact opnemen met:
- Robin Bierten: robin.bierten@student.odisee.be
- Pjotr Brunain: pjotr.brunain@student.odisee.be

Na deze datum kunt u terecht bij:
- Joris Maervoet: joris.maervoet@odisee.be

## Huidige situatie
De projectomgevingen zijn gehost op AWS Europa (Parijs). Nieuwe gebruikers kunnen via de IT-dienst de benodigde toegang verkrijgen. Indien de gebruiker wordt toegevoegd aan de groep “normale_user_group”, beschikt deze over voldoende rechten om de infrastructuur aan te passen.
### File upload
Momenteel wordt er geen controle uitgevoerd op de bestandsextensie bij het uploaden van bestanden.

## Opbouw project
Het project bestaat uit twee Docker-containers: één voor de frontend en één voor de backend. Daarnaast is er een database.

Momenteel zijn er twee werkende omgevingen:

- Staging: https://bakkerij.staging.vzwkompas.be/
- Production: https://bakkerij.vzwkompas.be/

Deze omgevingen hebben elk een apart configuratiebestand (tfstate). Daarnaast is er een overkoepelend configuratiebestand, waarmee het mogelijk is om extra omgevingen toe te voegen. De drie configuratiebestanden zijn beschikbaar in de S3-bucket vzw-kompas-tfstate in de respectieve mappen:
- staging
- production
- general

![schema](../images/schema.png)

## Prijs 
De prijs per omgeving bedraagd ongeveer 58.05 USD per maand.

## Dockerconfiguratie
### Frontend
Om de frontend-container te bouwen, dient een .env-bestand te worden aangemaakt in de frontend-repository met de volgende inhoud:
```bash
REACT_APP_API_URL= #backend url
```
Gebruik het volgende commando in de terminal om de Docker-image te bouwen:
```bash
docker build -t $IMAGE_NAME_HTTP --build-arg BRANCH=$CI_COMMIT_BRANCH -f Dockerfile-HTTP .
```
- $IMAGE_NAME_HTTP = De naam van de image (kan door uzelf worden gekozen).
- $CI_COMMIT_BRANCH = De naam van de omgeving (kan door uzelf worden gekozen).


Push de image vervolgens naar de gebruikte container registry.

### Backend
Om de backend-container te bouwen, dient een .env-bestand aangemaakt te worden in de backend-repository in de desbetreffende folder met de volgende inhoud:
```bash
DB_NAME=   # Naam van de database
DB_USER=   # Gebruikersnaam voor de database
DB_PASSWORD=  # Wachtwoord voor de database
DB_HOST=staging.ctmeym2esg1i.eu-west-3.rds.amazonaws.com #verander 'staging' naar de naam van de omgeving
DB_PORT=5432
TOKEN_SECRET=  #12 random karaters
REFRESH_TOKEN_SECRET= #12 random karaters
PORT=80
ORIGIN= #url frontend
DEV_ENV= #naam van de omgeving
DOC_ORIGIN= #laat leeg
```
Gebruik het volgende commando in de terminal om de Docker-image te bouwen:
```bash
docker build -t $IMAGE_NAME .
```
- $IMAGE_NAME = De naam van de image (kan door uzelf worden gekozen).

Push de image vervolgens naar de gebruikte container registry.

## Serviceaccounts
Dit project maakt gebruik van verschillende serviceaccounts ter verhoging van de beveiliging. De documentatie over deze serviceaccounts is beschikbaar in de infra-repository onder "Service Accounts". De bestanden om de gebruikers aan te maken bevinden zich in de map AWS/Deploy_service_accounts van de infra-repository.

Voor het deployen van de serviceaccounts moeten enkele variabelen worden ingevuld in het configuratiebestand. Hieronder vindt u een voorbeeld van de benodigde variabelen:
```hcl
gitlab_key{
    username = "" # Vul hier de gebruikersnaam in
    password = "" # Vul hier het wachtwoord in
}
region = "eu-west=3"
version_date = "2012-10-17" #niet aanpassen!
```

De informatie over de GitLab key kan worden gevonden bij [Access tokens](#access-tokens) 

De volgende commando's kunnen gebruikt worden voor het aanmaken van serviceaccounts:
```bash
export AWS_ACCESS_KEY_ID=***  
export AWS_SECRET_ACCESS_KEY=***
export AWS_DEFAULT_REGION=eu-west-3
terraform init
terraform apply
```
Uitleg:
- AWS_ACCESS_KEY_ID: Vul hier de gegenereerde access key ID in.
- AWS_SECRET_ACCESS_KEY: Vul hier de secret access key uit het CSV-bestand in.
- AWS_DEFAULT_REGION: Vul hier de regio waar de omgeving draaid in.
- terraform init: Initialiseert Terraform met de configuratie in main.tf.
- terraform apply: Voer het commando uit om de infrastructuur te maken of bij te werken:

Let op:
- Gebruik de access key van een administrator bij de eerste keer uitvoeren van deze stappen.
- Voor verdere aanpassingen kun je de access key van een IAM_user gebruiken

## Verwijderen omgeving 

Om een omgeving te verwijderen, moet Terraform geïnstalleerd zijn en het volgende bestand genaamd main.tf bestaan:

```hcl
terraform { 
backend "s3" {
    bucket  = "vzw-kompas-tfstate"
    key     = "***/terraform.tfstate" #Vervang *** door de correcte foldernaam
    region  = "eu-west-3"
    encrypt = true
  }
}
```
### Benodigde Toegang
Voor het verwijderen van een omgeving is een access key nodig. Deze kan niet door een gewone gebruiker worden aangemaakt, maar moet door de IT-dienst worden gegenereerd.

Stappen voor het aanmaken van een Access Key:
1.	Ga naar IAM in het AWS Management Console.
1.	Klik op Users.
1.  Selecteer de gebruiker waarvoor je een access key wilt genereren.
1.	Ga naar de tab Security credentials.
1.	Klik op Create access key.
1.	Kies de optie Local code.
1.	Accepteer de aanbevelingen.
1.	Download het CSV-bestand met de gegenereerde sleutel.

### Verwijderen van de Omgeving
Na het verkrijgen van de access key, kan de omgeving verwijderd worden door de volgende stappen uit te voeren:
```bash
export AWS_ACCESS_KEY_ID=***  
export AWS_SECRET_ACCESS_KEY=***
export AWS_DEFAULT_REGION=eu-west-3
terraform init
terraform destroy
```
Uitleg:
- AWS_ACCESS_KEY_ID: Vul hier de gegenereerde access key ID in.
- AWS_SECRET_ACCESS_KEY: Vul hier de secret access key uit het CSV-bestand in.
- AWS_DEFAULT_REGION: Vul hier de regio waar de omgeving draaid in.
- terraform init: Initialiseert Terraform met de configuratie in main.tf.
- terraform destroy: Verwijdert de omgeving en bijbehorende infrastructuur

## Update omgeving
Bij het uitvoeren van updates moet rekening worden gehouden met de [Branching strategy](./Branching_strategy.md).

### Access tokens
Bij werken met GitLab dient rekening gehouden te worden met de access tokens. Deze tokens hebben een vervaldatum en dienen geroteerd te worden zodra ze verlopen.

![Access tokens](../images/access_tokens.png)

#### Deploy_db
Deze token wordt gebruikt bij het uitvoeren van migraties en seeders. Na rotatie moet de CI/CD-variabele worden aangepast zoals beschreven in de [GitLab documentation](https://docs.gitlab.com/ee/ci/variables/).

- CREDENTIALS_GIT_CLONE
  
Voor de correcte werking van het systeem moet de combinatie van gebruikersnaam en paswoord worden gecodeerd in base64. Het voorbeeld hieronder toont de structuur die moet worden gecodeerd, waarbij het paswoord vervangen moet worden door de waarde van de access token:
```
group_93892891_bot_fd57d0d326161b7dbbf93997d1cec853:paswoord
```
Vervang de waarde van access_token met de daadwerkelijke toegangstoken die je hebt ontvangen. Deze combinatie moet vervolgens gecodeerd worden naar base64.
#### aws_ecs_container_pull

Deze token wordt gebruikt om de Docker-image uit de GitLab container registry te pullen. Ook deze token moet worden aangepast na rotatie zoals beschreven in de [GitLab-documentatie](https://docs.gitlab.com/ee/ci/variables/).

- AWS_ECS_CONTAINER_PULL_GITLAB_USERNAME = group_93892891_bot_64cb7f1d0a3e03e51a3695fb5de8f5c7
- AWS_ECS_CONTAINER_PULL_GITLAB_PASSWORD = ```Base64 encoded access token```

#### prometheus_pipeline_monitoring

Deze token wordt gebruikt voor monitoring. Het vervallen van deze token is niet kritisch, aangezien monitoring alleen mogelijk is vanaf het schoolnetwerk.

### Frontend en Backend

Om een nieuwe versie van de frontend of backend online te zetten, dienen de wijzigingen gemerged te worden naar de juiste branch. Indien nodig, kunnen migraties en seeders handmatig worden uitgevoerd via de CI/CD-pipeline.

![pipeline button](../images/pipeline_button.png)
![jobs backens](../images/jobs_backend.png)

Als men op de "create-jump-host" knop klikt, worden de migrations en seeders opnieuw uitgevoerd op de database.

### Infra

Op de staging- en production-branches kunnen verschillende Terraform-jobs gestart worden om de infrastructuur aan te passen.

![jobs infra](../images/jobs_infra.png) 

- deploy_general_infrastructure en deploy_service_accounts doen hetzelfde op zowel staging als productie.
- deploy_infrastructure zet de omgeving op voor de specifieke branch.

## Aanmaken nieuwe omgeving

Bij elke terrafrom-omgeving moet eerst het onderstaande commando worden uitgevoerd met de juiste gegevens:

``` bash
export AWS_ACCESS_KEY_ID=***  
export AWS_SECRET_ACCESS_KEY=***
export AWS_DEFAULT_REGION=eu-west-3
```

### General infrastructure
Er mag slechts één algemene infrastructuur-omgeving bestaan. Indien deze al beschikbaar is, hoeft er geen nieuwe aangemaakt te worden.

Om deze omgeving te creëren, moeten vier variabelen worden toegevoegd aan het bestand terraform.auto.tfvars in de  infra-repository, binnen de folder AWS/Deploy_general_infrastructure.

```hcl 
access_key = "" #access key van een gebruiker die in de group "normale_user_group" zit.
secret_key = "" #access key van een gebruiker die in de group "normale_user_group" zit.
vpc_name= ""    
vpc_cidr_block = ""  #ip-address block dat gaat gebruikt worden
```
Hierna moet men in de terminal de volgende commands doen.
```bash
terraform init
terraform apply
```

### Infrastructure

Voor het opzetten van een nieuwe omgeving dienen de variabelen in het terraform.auto.tfvars-bestand van de AWS/Deploy_infrastructure folder aangepast te worden.

```hcl 
access_key = "" #access key van een gebruiker die in de group "normale_user_group" zit.
secret_key = "" #access key van een gebruiker die in de group "normale_user_group" zit.
region = "eu-west-3"
db_pass = ""  #alle variablen met db moeten dezelfde zijn al bij de docker container van backend
db_name = ""
db_user = ""
db_port = 5432
subnet_name = ""
subnet_cidr_block_1 = ""  #moet binnend de cidr block vallen van de general infrastructure
subnet_cidr_block_2 = ""  #moet binnend de cidr block vallen van de general infrastructure
frontend_port = 80 
branch_name = ""
backend_cpu = 256
backend_image = "" #plaats image url van de container hier
backend_memory = 512
backend_port = 80
frontend_cpu = 256
frontend_memory = 512
frontend_image = "" #plaats image url van de container hier
```

In het bestand main.tf moet staging vervangen worden door dezelfde variabele naam die gebruikt wordt bij de variabele branch_name.

```hcl
  backend "s3" {
    bucket  = "vzw-kompas-tfstate"
    key     = "staging/terraform.tfstate" # staging moet worden veranderd
    region  = "eu-west-3"
    encrypt = true
  }
```

Daarna moeten de volgende commando’s in de terminal uitgevoerd worden:

```bash
terraform init
terraform apply
```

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