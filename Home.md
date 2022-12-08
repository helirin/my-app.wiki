## React app -tietokilpailun vaiheet
1. Tein alkuperäisen sovelluksen syksyllä 2021 Codebootcamp-kurssin yhteydessä. Sen vaiheita en enää tarkkaan muista. 
2. Silloin tein sovellukselle myös API:n (.NET), joka toimi paikallisesti kuten myös React.
3. Halusin myöhemmin julkaista React-demon ilman APIa, joten API:n tilalle päätin laittaa JSON-tiedoston.
4. Kun aloin muokata sovellustani, huomasin, ettei se enää toiminutkaan. Kehitysympäristöön oli tullut muutoksia (node, npm). 
5. Asensin Reactin uudestaan eri kansioon. Ohjeita asentamiseen löytyy sivuilta https://reactjs.org/docs/create-a-new-react-app.html.
6. Kopioin tekemäni komponentit uuteen sovellukseen ja tein virheilmoitusten ehdottamia muutoksia.
7. Virheilmoitukset koskivat pääasiassa html-elementtejä. Esimerkiksi tbodyn sisällä oli `<p>`-elementti, joka ei ole sen lapsi. Lisäksi class piti olla className.
8. Seuraavaksi ryhdyin tutkimaan, miten saan sovelluksen hakemaan tietokilpailukysymykset APIn sijaan tiedostosta mahdollisemman vähillä muutoksilla.
9. Monelaisia ohjeita löytyi ja lopulta myös fetch-metodin kanssa sopiva. Web-osoitteen tilalle kirjoitetaan tiedoston nimi ja headerit `headers: {'Content-Type':'application/json', 'Accept': 'application/json'}`. Tiedoston täytyy sijaita Public-kansiossa.
10. Vielä oli ongelmana, että tietokilpailu-osio antoi vastata samaan kysymykseen monta kertaa. Painikkeen toiminta piti estää.
11. Tähän halusin löytää yksinkertaisen CSS:ää hyödyntävän ratkaisun. 
12. Lopulta löysinkin mieleiseni ratkaisun: `document.getElementById("submit").disabled = true;` lisätään käyttäjän vastauksia käsittelevään koodin loppuun ja submit-painikkeelle id="submit". Sitten vielä CSS-tiedostoon `.submit:disabled {opacity: 0.7; cursor: not-allowed;}`
13. Nyt sovellus piti vielä julkaista. Muutaman yrityksen jälkeen sovellus alkoi toimia githubissa. Ohjeet löytyivät täältä https://create-react-app.dev/docs/deployment/
14. Kun sovellusta tarkastelee selaimen kehittämistyökaluilla, näkyy joitakin varoituksia. Ne eivät liity koodiini, joten en puutu nyt niihin. 
15. Sovellus on demo ja sisältää vain kymmenen kysymystä. Mikäli kysyksiä olisi enemmän, satunnainen otos olisi tarpeen. 


