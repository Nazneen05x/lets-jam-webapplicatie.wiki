# Artikelen homepagina 🏠

Ik ben sinds Sprint 16 bezig met het bouwen van de artikelen homepagina. Deze sprint is de laatste sprint waarmee ik kan werken aan deze pagina omdat ik de pagina moet gaan opleveren aan de opdrachtgever. De afgelopen sprints is het mij niet gelukt om de pagina responsief te krijgen en data uit Hygraph te halen. Tijdens deze laatste sprint wil ik deze twee doelen voor elkaar krijgen: responsief en data uit Hygraph.


## Hygraph

Tijdens deze sprint heb ik voor het eerst gewerkt met Hygraph, ik heb data opgehaald en aangemaakt in Hygraph.

### Models:

De eerste stap die ik heb gezet is een nieuwe model aanmaken in schema voor mijn pagina. Daarna heb ik in de model aangegeven welke content ik graag wil weergeven op de pagina. 

<img width="500" alt="Scherm­afbeelding 2024-01-23 om 17 51 08" src="https://github.com/Nazneen05x/lets-jam-webapplicatie/assets/112861261/863c8694-1a35-498a-b11e-c0d9c2107329">


### Content:

De tweede stap is de content aanvullen met de content die weergeven moet worden op de pagina.

<img width="500" alt="Scherm­afbeelding 2024-01-23 om 17 51 28" src="https://github.com/Nazneen05x/lets-jam-webapplicatie/assets/112861261/2823a513-c898-4f59-8ab1-71646427535d">



### API playground:

De derde en laatste stap is het aanmaken van de API in de API playground. In API playground geef je aan welke content (data) moet weergeven voor op je pagina. 

<img width="500" alt="Scherm­afbeelding 2024-01-23 om 17 54 34" src="https://github.com/Nazneen05x/lets-jam-webapplicatie/assets/112861261/e5d23266-503b-4d91-8b29-255873059fe3">



## Data fetchen

###  +page.server.js

Ik heb in mijn routes map een nieuwe map (artikelen) aangemaakt. In die map
 heb ik een +page.server.js file aangemaakt, in die file heb ik de de API geïmplementeerd die ik in de API Playground heb gemaakt.

### Import:

Bibliothekek geïmporteerd vanuit gql en hygraph module

### let query = gql

Gegevens opvragen (data).


```js
import { gql } from "graphql-request";
import { hygraph } from "$lib/utils/hygraph.js";


export async function load() {
  let query = gql`
      query Assets {
        introTeksts {
          title
          description {
            text
          }
        }
        artikelenHomepages(first: 6) {
          img {
            url
          }
          title
          description
        }
      }
  `;


  return await hygraph.request(query);
}
```
### blogBorder.svelte
In mijn blogBorder component heb ik mijn data opgehaald. Voor elke border wil ik een img, h1 en p informatie ophalen (fetechen), dit doe ik door middel van een each. Ik gebruik van die curly haakjes om een specifieke data op te halen voor een element.


```js
<script>
  import BlogButton from "./blogButton.svelte";
  export let data;
</script>
```

```html
{#each data.introTeksts as intro}
  <h1 class="introtitel">{intro.title}</h1>
  <p class="introtext">{intro.description.text}</p>
{/each}


<section>
  {#each data.artikelenHomepages as artikelenHomepages}
    <article>
      <img src={artikelenHomepages.img.url} alt="" />
      <h1>{artikelenHomepages.title}</h1>
      <p>{artikelenHomepages.description}</p>
      <BlogButton />
    </article>
  {/each}
</section>
```
## Responsive - media queries - grid
Tijdens deze sprint ben ik begonnen met het bouwen van mobile first, omdat het bouwen van desktop first naar mobile niet goed ging. Ik heb eerst met flexbox gewerkt, maar dat ging niet zo goed op grote schermen, dus heb ik als feedback gekregen om grid te gebruiken.  Ik vond grid altijd moeilijk om mee te werken, maar het is uiteindelijk gelukt om te implementeren in mijn code. 

## Grid & media query

De code die gebruikt moet worden om grid te laten werken in je code.

```css
  @media screen and (min-width: 1280px) {
    section{
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 2em;
      grid-auto-columns: auto;
      align-items: center;
      justify-items: center;
      padding-left: 7em;
      padding-right: 7em;
      margin-top: -4em;
    }
```

## Hele code

Ik heb verschillende media queries  aangemaakt voor grote schermen (desktop), normale desktop en voor tablet.

```css
  @media screen and (min-width: 760px) {
    section{
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      justify-items: center;
      justify-content: center;
      padding-bottom: 1em;
      max-width: fit-content;
      margin: auto;

    }

    .introtitel {
 
    }

    .introtext {

    }
  }


  @media screen and (min-width: 600px) {
    .introtitel {
 
    }

    .introtext {

    }
  }


  @media screen and (min-width: 1280px) {
    section{
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 2em;
      grid-auto-columns: auto;
      align-items: center;
      justify-items: center;
      padding-left: 7em;
      padding-right: 7em;
      margin-top: -4em;
    }

    .introtitel {
 
    }

    .introtext {

    }
  }


  @media screen and (min-width: 2280px) {
    section{
    }

    .introtitel {
 
    }

    .introtext {

    }
  }
```