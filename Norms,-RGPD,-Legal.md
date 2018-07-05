## Legal Notice

description

Note: 

src: https://www.cnil.fr/fr/rgpd-exemples-de-mentions-dinformation

## Cookies

In order to make cookie compatible with GDPR rules, you can use https://opt-out.ferank.eu, service used by  [C.N.I.L.](https://www.cnil.fr/en/home) website.

### Installation

Assuming your website domain name is `my.web.site`.

- signup/signin https://opt-out.ferank.eu/en/pro/
- once logged go to https://opt-out.ferank.eu/pro/#manage and Click `Add a website`
- enter url url `https://my.web.site/` and submit
- click on `0 services` button > Add services > add all required services and fill the forms
- Once all services setup, click on Install button under https://opt-out.ferank.eu/pro/#manage
- follow step to install on your website

OR 

- https://cookieconsent.insites.com/

Note: 

src: https://www.cnil.fr/fr/solutions-centralisees-de-recueil-de-consentement-aux-cookies-les-gestionnaires-de-tag

## Forms

Note: contain "Mentions legales" from CNIL and GDPR

## checklist

- RGPD : https://gdprchecklist.io/

---

Relationship between clients & vendor

## RGPD
- [ ] Shared responsibility between department and us as "sous-traitant"
- [ ] important point : 
  - [ ] Data lapse
  - [ ] Right to deletion
  - [ ] Anonymization
  - [ ] Explicit consent
  - [ ] Protection against SQL injections and arbitrary code execution
  - [ ] Data encryption
  - [ ] Etc.. 
  - [ ] Data collection forms
  - [x] the introduction of cookies on the client computer - see [Cookies](#cookies)
  - [ ] Interactive services and online services must, by inserting the required information, make it possible to keep the data subjects informed so that they can fully exercise their rights.  

---

## General
- all pages under HTTPS

## Norms

### HTML/CSS
- Follow up tehcnical validation from W3C & https://checklists.opquast.com/fr/
- Web standard W3C for browser, platform compatibility based on XHTM5 + CSS3
- Check based on https://validator.w3.org/ + Documentation as proof

## Chart
follows up rules based on W3C, RGI, RGAA, RGS : http://references.modernisation.gouv.fr/charte-internet-de-letat
- garanty a minimum confort level of use and accessibility
- homogeneity of visual codes & navigations
- Improvement of content conception & edition for the administration

### Design
- Responsive Design / adaptive design

## Legals

### Communication
https://www.legifrance.gouv.fr/affichTexte.do?cidTexte=JORFTEXT000000636232
- trace all communication between civil and public organization with timestamp 
- Send an automatic message for any incoming email to civils from public organization
- TSL certificat required and furnished by Server vendor

### Forms
- forms can only be accessible form HTTPS area
- Indicate who to contact for any data management

**Gov specific**
### RGS
- https://www.ssi.gouv.fr/entreprise/reglementation/confiance-numerique/le-referentiel-general-de-securite-rgs/
- https://www.ssi.gouv.fr/uploads/IMG/pdf/NP_Securite_Web_NoteTech.pdf

## GDPR

### Newsletter
- subscribe verification available
- Unsubscribe link 

### Accessibility https://wordpress.org/plugins/wp-accessibility/
- https://www.legifrance.gouv.fr/affichTexte.do?cidTexte=JORFTEXT000000809647
- "les services de communication publique en ligne des services de l'État, des collectivités territoriales et des établissements publics qui en dépendent doivent être accessibles aux personnes handicapées"
- RGAA under SGMAP define the rules to respect :  AA + A level from RGAA version 3 https://references.modernisation.gouv.fr/rgaa-accessibilite/criteres.html
- test based on 10 pages with proof
