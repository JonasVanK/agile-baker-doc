# Overdracht
De omgeving is gehost op AWS Europa(Paris). Voor een eventueel gebruiker kan men IT dienst vragen om deze voor hen aan te maken. Als men deze gebruiker de toevoegd aan de groep “normale_user_group” dan zou deze de nodig rechten moeten hebben om de infrastructuur opstelling aan te kunnen passen.
Het project bestaat uit 2 docker containers 1 voor frontend en een voor backend bovedien is er ook nog een database. Bij het builden van de backend container moet de url van frontend worden mee gegeven en de gegevens van de databank. Op dit moment staan er 2 werkende omgevingen online de eerste is staging(https://bakkerij.staging.vzwkompas.be/) en production(https://bakkerij.vzwkompas.be/).
Deze 2 hebben elks een configuraties bestand(tfstate) maar er is ook een overkoepelende configuratie bestand wat mogelijk maakt om eventueel nog een extra omgeving toe te voegen. Deze 3 bestanden kan men terug vinden in de S3-bucket “vzw-kompas-tfstate” in de respectievelijk folder staging, production of general.
Om een omgeving te verwijderen moet men terraform installeren end het volgend bestand aan maken “main.tf”.
```terraform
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
``` terraform
```
![schema](../images/schema.png)