# Chatbot Pilot

**Magyar nyelvű, hangbevitellel használható AI-chatbot és összehasonlítási kísérlet.** A projekt azt vizsgálja, hogyan építhető egy használható beszélgetőfelület úgy, hogy ugyanazt a nyelvi modellt közvetlen API-hívással és LangChainen keresztül is el lehessen érni, azonos beszélgetési kontextussal.

A cél egy önálló, bemutatható tanulási és portfólióprojekt volt. A fejlesztés során a felület, a modellintegráció, a hangfeldolgozás és a mérés együtt alakult. A tervezés és fejlesztés AI-asszisztens közreműködésével történt, a döntéseket és a készülékes próbákat a projektgazda végezte.

![A Chatbot Pilot asztali felülete](images/chatbot-desktop.png)

*Asztali nézet szintetikus beszélgetéssel. Az első válasz a bemutatópróba során visszajátszott tesztválasz, a második élő modellválasz.*

## Mit tud?

- **Beszélgetés két integrációval.** A felhasználó közvetlen DeepSeek API és LangChain között válthat, miközben az aktuális beszélgetés kontextusa megmarad.
- **Fokozatos válasz és megszakítás.** A modell válasza érkezés közben jelenik meg, a kérés leállítható és hiba után kézzel újrapróbálható.
- **Magyar hangbevitel.** A Groqon elérhető Whisper modell szöveggé alakítja a felvételt. Az átirat küldés előtt szerkeszthető.
- **Helyi előzmények.** A beszélgetések és piszkozatok a böngésző IndexedDB-tárában maradnak. Másik készüléken külön előzmény indul.
- **Mérési adatok.** A válaszok mellett megjelenhet a válaszidő, a szolgáltatótól kapott tokenhasználat és a kontextus mérete.
- **Mobilbarát felület.** A védett előnézeten a projektgazda telefonon is sikeresen kipróbálta a hangfelismerést, az adapterváltást és az előzmény újratöltését.

<details>
<summary>Mobil nézet megtekintése</summary>

![A chatbot mobilnézete, adapterváltással folytatott beszélgetéssel](images/chatbot-mobile.png)

*A mobilra emulált Chromiumban rögzített, szintetikus beszélgetés mindkét válasza élő DeepSeek-kérésből származik.*

</details>

## A kísérlet

Az első változat a Groqon futó nyelvi modellt érte el közvetlenül és LangChainen keresztül. Azonos kérdésekkel, modellel és rendszerutasítással hasonlítottam össze az integrációkat. A mérés működőképes megoldásokat mutatott, ugyanakkor a válaszok tartalmi átnézése hibás technikai tanácsokat is feltárt. A kísérletek során a rendszerutasítás, a modell és a reasoning beállításainak hatását is vizsgáltam.

A portfólióváltozatban a chatmodell DeepSeek Flash lett, a hangátírás Groq Whisperen maradt. Egy kilenc kérdésből álló, technikai és kulcskezelési eseteket tartalmazó célzott próbán mindkét adapter válaszolt. Az AI-segített értékelés **17 megfelelő választ talált a 18-ból**, a rögzített kritikus elvárásokat egyik válasz sem sértette. Egy válasz túl hosszú volt, egy másikban pedig a streamolvasó használatáról maradt technikai pontatlanság.

Ez kis, célzott minta, esetenként egy generálással. Az eredmény a konkrét tesztsoron értelmezhető, és önmagában nem alapozza meg az adapterek általános rangsorát. A korábbi Groq-alapú modellmérés külön környezetben történt.

## Hogyan épül fel?

```text
Böngésző
  ├─ Chatfelület és helyi előzmények (IndexedDB)
  ├─ Hangfelvétel → helyi beszédészlelés → Groq Whisper → szerkeszthető átirat
  └─ Kérdés és korlátozott előzmény → szerver
                                      ├─ közvetlen DeepSeek API
                                      └─ LangChain → DeepSeek API
```

A szerver kezeli a szolgáltatói kulcsokat. Az alkalmazás SvelteKit, TypeScript és Node.js alapú, a helyi beszédészlelést Silero VAD végzi. A hang átíráshoz kerül a Groq szolgáltatásához, a felhasználó által elküldött szöveg és a kiválasztott beszélgetési kontextus pedig a DeepSeekhez.

## Eredmény és korlátok

A működő változat védett Vercel Preview környezetben fut. A nyilvános, önállóan kipróbálható demó és a forráskód közzététele külön lépés. A projektgazda sikeres telefonos próbát végzett az átírással, a követő kérdéssel és az előzmények megőrzésével.

A helyi ellenőrzésben 149 egység- és integrációs teszt, valamint 117 asztali és mobilra emulált böngészőteszt sikerült. A böngészőtesztek szolgáltatói válaszokat is helyettesítenek, az élő modellpróbák és a felhasználói telefonos próba külön készültek.

A chatbot a modell tanult ismereteire és a beszélgetés elküldött részére támaszkodik. **Nem keres az interneten és nem keres saját dokumentumokban.** A modell tévedhet, a hangfelismerés rövid, halk vagy zajos beszédnél hibázhat. A RAG és a dokumentumokra támaszkodó válaszadás külön folytatási irány.

---

Ez a repository a projekt bemutatóanyagait tartalmazza.
