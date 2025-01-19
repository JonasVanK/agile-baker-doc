# Definition of done
In onze context betekent 'done' dat een issue volledig is afgerond volgens de volgende
stappen:

1. Als er een documentatie label bijstaat dan moet er documentatie geschreven worden
1. De Developer heeft de issue opgelost en de bijbehorende code geïmplementeerd.
1. Als de issue klaar is post de issue met de nodige branch in discord
1. Als de issue klaar is verplaats deze issue naar awaiting review Label.
1. Het groepslid, die de verantwoordelijkheid heeft over de issue, beoordeelt en test de implementatie door middel van unit testen.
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

## Definition of Done - Frontend with React and Material UI
In our context, "done" means that an issue is fully completed and meets the following criteria:
- Solution and Implementation by the Developer
- The developer has fully resolved the issue and implemented the related React components according to the specifications of that issue.
- Components make efficient use of Material UI and match the overall design and theme of the application.
- All new functionalities are responsive and tested across different screen sizes (desktop, tablet, and mobile) for optimal user experience.
- Review and Testing by a Team Member
- Another team member responsible for the issue reviews the code.
- The implementation is assessed for consistency, styling, and use of Material UI principles (e.g., theme integration, sx styling, and component choices).
- Unit tests are written for key component functionalities, ensuring correct rendering, including edge cases.
- Incorporating Feedback
- Any feedback from the review and testing phase is addressed.
- The team member modifies the code to resolve bugs or inconsistencies and ensures that styling and functionality meet the desired user experience.
- UI/UX Validation and Consistency
- The interface and UX are checked to ensure that components are consistent with the overall application design.
- Material UI themes (such as color, typography, and spacing) are applied consistently within components.
- Interactions and transitions are verified for usability and performance.
- Accessibility and SEO Check
- All new elements meet basic accessibility requirements, including correct use of ARIA labels, sufficient color contrast, and support for keyboard navigation.
- All components and pages are tested for SEO requirements, such as the use of semantic HTML tags (e.g., header, footer, main) and correct heading structures.

With this approach, we ensure that every frontend issue in React and Material UI meets high standards for quality, consistency, and usability before it is considered "done."