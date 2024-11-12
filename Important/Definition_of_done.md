# Definition of done
In onze context betekent 'done' dat een issue volledig is afgerond volgens de volgende
stappen:
1. De Developer heeft het issue opgelost en de bijbehorende code
   geïmplementeerd.
1. Een ander groepslid, die de verantwoordelijkheid heeft over het issue, beoordeelt
   en test de implementatie door middel van unit testen.
1. Eventuele feedback uit deze testfase is verwerkt en opnieuw geïmplementeerd.

Met deze aanpak zorgen we ervoor dat de kwaliteit van de implementatie gewaarborgd is
en dat de klant goedkeuring heeft gegeven voordat een issue wordt afgesloten.

## Definition of Done - Infra
In our context, "done" means that an issue is fully completed and meets the following criteria:
- All pipelines must succeed 
- Proper documentation has been written if required 
- If the change is something to do with a deployment then that deployment should be able to run without problems 
- If we want to deploy to AWS then the issue can only be closed if the representitave branch has been merged and with that tested
 
 
With this approach, we ensure that every infra issue meets high standards for quality, consistency, and usability before it is considered "done."

## Definition of Done - Backend
In our context, "done" means that an issue is fully completed and meets the following criteria:
- That there are test where needed
- Proper documentation has been written if required 
- The code has been reviewed, tested and run by another developer of the team
- Unnecessary console.logs are deleted

With this approach, we ensure that every backend issue meets high standards for quality, consistency, and usability before it is considered "done."