# lab-argocd

> ## ‼️ Notera
> Instruktioner för hur du skall sätta upp RBAC regler så att eleverna kan göra laborationerna med 
> egna användarkonton utan adminrättigheter saknas just nu, jag håller på och tar fram det.

Laborationer som introducerar och visar hur ArgoCD fungerar.
Laborationerna är byggda för, och testade med, 
[Red Hat OpenShift Container Platform](https://www.redhat.com/en/technologies/cloud-computing/openshift) 
och [GitHub.com](https://github.com).

- [Förberedelser](forberedelser/00-forberedelser.md) är instruktioner för lärare/utbildare för att sätta upp miljön som krävs.
- [Lab 01: Enkel deployment med GitOps](lab01/01-enkel-deployment-med-gitops.md) Här får eleven lära sig hur hon, 
via webbgränssnittet, skapar en ny Application i ArgoCD.
- [Lab 02: CI/CD integration med ArgoCD](lab02/02-cicd-integration-argocd.md) Här får eleven lära sig 
*seperation of concerns* och hur hon kan splitta applikation och klusterkonfiguration på två git-repositories, 
som ändå samverkar.

## Bidra och stöd detta projekt

Dessa laborationer är utvecklade för att förbereda studenter på verklig problemlösning. 
Om du använder materialet och har idéer för förbättringar, bug-fixes eller nya laborationer, 
tar jag gärna emot pull requests och issues!

Dina bidrag gör denna resurs bättre för alla som använder den. Oavsett om det gäller:

- Förtydliganden eller språkförbättringar
- Nya övningar eller variationer
- Feedback på svårighetsnivå och innehåll
- Kodexempel eller lösningsförslag

**Vill du stöda arbetet?** Om du tycker att dessa laborationer är värdefulla för din undervisning 
eller dina studier, kan du överväga att [sponsra projektet](https://patreon.com/jonasbjoerk). 
Det hjälper mig att fortsätta utveckla och förbättra materialet. 🙏

## Licens

Dessa laborationer är licensierade under 
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/deed.sv).

Du är fri att:
- **Dela** — kopiera och distribuera materialet i vilket medium eller format som helst
- **Remixa** — ändra, anpassa och bygga vidare på materialet för vilket syfte som helst

Under följande villkor:
- **Erkännande** — Du måste ge lämpligt erkännande, tillhandahålla en länk till licensen, 
  och ange om ändringar har gjorts. Du kan göra detta på ett lämpligt sätt, 
  men inte på ett sätt som antyder att licensgivaren stödjer dig eller din användning.

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)
