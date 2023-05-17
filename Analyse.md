## Analyseer Fase

### Lighthouse-test
Een lighthouse-test uitgeoefend gericht op toegankelijk. De score van de test kwam uit op 97. De contrastverhouding van achtergrond en voorgrond kleuren is niet voldoende. 

<img width="800" alt="Schermafbeelding 2023-04-19 om 11 00 09" src="https://user-images.githubusercontent.com/90447045/233024507-aa0f1d9f-50a1-4a7e-9b50-3491422e3399.png">


### Hygraph analyse
Hygraph CMS claims to be designed with accessibility in mind, including for users with visual impairments. The platform supports accessibility standards such as WCAG 2.0 and 2.1 and provides features such as keyboard navigation and high contrast mode, which can be beneficial for blind and visually impaired users.

Additionally, Hygraph CMS allows users to add alternative text descriptions to images, which can help users with visual impairments understand the content of the images. This feature is important as screen readers used by blind users rely on alternative text to describe images and make them accessible. The ai that’s used for this is called [Text.ai](https://hygraph.com/docs/guides/integrations/connect-alttextai).

**Lighthouse test Hygraph**

![image](https://user-images.githubusercontent.com/69635977/233026504-11095c45-8554-4cdc-ab10-738160b18ed3.png)

### Prismic analyse
Toegankelijkheids verbeter punten: 
- Afbeeldingselementen hebben geen [alt]-kenmerken
- De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende
- <video>-elementen bevatten een <track>-element met [kind="captions"]

**Lighthouse test Prismic**
<img width="1177" alt="Schermafbeelding 2023-05-01 om 11 01 27" src="https://user-images.githubusercontent.com/90447045/235432472-52084abc-3feb-4fad-ae6f-7a567839c85a.png">

# 11ty analyse
11ty is een static site generator waarmee je markdown bestanden kan verteren naar een html website. Dit is een betere oplossing dan Hygraph en Prismic, omdat de opdrachtgever alleen de markdown bestanden hoeft te bewerken.

## MoSCoW
CMS kiezen. Hygraph of Prismic. Testen met screenreader welke het beste is.
De website misschien eerst zonder CMS maken in Sveltekit en daarna met CMS.
### Must have
- Toegankelijk
- CMS testen met screenreader
- Home pagina
- Over ons pagina
- Contact pagina
- CMS data in website
- Niveau AA
### Should have
We hebben hiervoor content nodig.
- Aanmeld pagina
- Informatie pagina over opleiding?? Denk aan toelatings eisen etc.
### Could have
- Styling aanpassen
- Niveau AAA
### Would have
