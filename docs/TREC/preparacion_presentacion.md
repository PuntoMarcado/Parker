---
tema: TREC
bloc: 6
estat: esborrany
tipus: preparacio oral
---
# Preparació de la presentació

> **Què és aquest document.** No és la memòria: és un guió per assajar i una
> col·lecció de preguntes per no quedar-se en blanc. La defensa oficial és de
> **20 minuts d'exposició + 10 minuts de preguntes**. El tribunal ja ha llegit
> la memòria; per tant, no cal repetir tot el treball, sinó explicar **per què**
> cada decisió és així i **com se sap** que funciona.
>
> **Llengua.** Està en català perquè la defensa del TREC és en català. Les
> frases són curtes a propòsit: primer s'entén la idea i després es diu.

## 0. Com usar aquest document

1. **Llegeix el guió sencer una vegada**, sense memoritzar. Marca les pauses i
   les frases que et surten naturals.
2. **Memoritza només quatre coses**: l'obertura, les quatre xifres clau, la
   resposta a «què no has aconseguit» i el tancament.
3. **Assaja les preguntes en veu alta**, no llegint-les. L'objectiu és respondre
   en 20-30 segons, no fer una conferència.
4. **No llegeixis aquest document damunt l'escenari.** Porta només la chuleta de
   xifres i el guió de la demo.

### Què demana la guia oficial i on ho tens

| La guia demana | On va al guió |
|---|---|
| Justificar el tema escollit | Bloc 1: el ganxo i la motivació |
| Presentar els objectius | Bloc 2: objectius i hipòtesis |
| Citar fonts, materials i dificultats | Bloc 3 i 4; preguntes 4, 5, 31 i 32 |
| Explicar el procés de desenvolupament | Blocs 4 i 5: les tres iteracions |
| Exposar conclusions i opinió personal | Bloc 8 |
| 20 minuts + 10 minuts de preguntes | Aquest guió sencer |
| Llenguatge clar per a un tribunal no especialista | Definicions curtes i exemples |

## 1. Fitxa ràpida

- **Títol:** *Parker: disseny i construcció d'un company de sobretaula amb veu,
  memòria i doble cervell.*
- **Pregunta:** es pot construir un company conversacional de sobretaula, amb
  memòria local i veu natural, que respongui en menys de 2 segons i continuï
  funcionant sense internet, amb un pressupost de maquinari inferior a 300 €?
- **Resposta curta:** sí, amb matisos. Sí a la latència i a la continuïtat; amb
  matisos a la qualitat de la memòria i a la privacitat.
- **H1:** un sistema híbrid pot baixar de 2 s en una placa de 8 GB. **Acceptada.**
- **H2:** la memòria local recupera el tema, però no dades exactes.
  **Parcialment acceptada.**
- **H3:** el model local entén el context, però inventa més que el núvol.
  **Acceptada.**
- **Les quatre xifres que has de saber:** 15-20 s → ~1,6 s; TTFT 1,23 s;
  memòria ~150 ms; 4 de 8 detalls fallats.
- **Pressupost:** 275,52 € de disseny; 312,91 € real; 12,91 € per sobre del
  sostre de 300 €.

## 2. Guió de 20 minuts

| Temps | Bloc | Diapositives | Objectiu |
|---|---|---|---|
| 0:00-2:00 | Ganxo i pregunta | 1-2 | Que el tribunal entengui què és Parker i per què no és un altaveu |
| 2:00-4:00 | Objectius i hipòtesis | 3 | Dir què es vol demostrar i com es comprova |
| 4:00-7:00 | Marc teòric mínim | 4 | Donar només les quatre idees necessàries |
| 7:00-10:00 | Iteracions 1 i 2 | 5-6 | Explicar com es va baixar de 15-20 s a 4,2-4,7 s |
| 10:00-13:00 | Iteració 3: doble cervell | 7-8 | Explicar per què el local no n'hi havia prou |
| 13:00-16:00 | Demo | Placa o vídeo | Ensenyar conversa, memòria, agenda i canvi de mode |
| 16:00-18:00 | Resultats i límits | 9-11 | Dir les xifres i el que no s'ha aconseguit |
| 18:00-20:00 | Conclusions i tancament | 12-14 | Respondre la pregunta i deixar una idea final |

> **Si vas just de temps:** retalla el marc teòric a 90 segons i dona 30 segons
> més a la demo. **No retallis els límits ni les conclusions:** és el que més es
> valora.

---

## 3. Guió literal per blocs

> Les frases entre cometes es poden dir tal qual. La resta són indicacions per
> no llegir.

### 0:00-2:00 · Ganxo i pregunta (diapositives 1-2)

**Què has de fer:** presentar-te, dir què és Parker, d'on surt la idea i deixar
la pregunta de recerca escrita a la pantalla.

> «Bon dia. Em dic [el teu nom] i us presento Parker. Parker no és un altaveu
> intel·ligent amb una pantalla: és un company de sobretaula que escolta,
> recorda i respon amb una cara. La idea ve de BMO i Baymax: no volia un
> assistent que obeeix, volia un objecte que hi sigui. La pregunta que m'ha
> guiat és aquesta: es pot construir un company així, amb memòria local i veu
> natural, que comenci a respondre en menys de dos segons i continuï funcionant
> sense internet, amb un pressupost de maquinari inferior a 300 euros? És una
> pregunta d'enginyeria, i es pot mesurar.»

**No oblidis:** no comencis amb «avui us parlaré de...». Comença amb la idea que
vols que recordin: **no és un altaveu, és un company que recorda**.

### 2:00-4:00 · Objectius i hipòtesis (diapositiva 3)

**Què has de fer:** explicar què vols demostrar, no explicar tota la teoria.

> «Tres hipòtesis. H1: un sistema híbrid, amb el núvol per redactar i la placa
> per escoltar, recordar i parlar, pot baixar de dos segons en una placa de 8
> GB. H2: una memòria vectorial local pot recuperar el tema d'una conversa, però
> no dades exactes. H3: un model local petit entén el context, però inventa més
> que el núvol; per això el núvol ha de ser el primari i el local el respostal.
> Les tres es poden comprovar amb mesures. Avanço el resultat: H1 s'accepta, H2
> s'accepta parcialment i H3 s'accepta. La més interessant és H2, perquè és on
> el sistema falla i on he après més.»

**No oblidis:** una hipòtesi no és una opinió; és una afirmació que es pot
comprovar. Si el tribunal pregunta per H2, torna a aquesta frase.

### 4:00-7:00 · Marc teòric mínim (diapositiva 4)

**Què has de fer:** definir quatre conceptes amb exemples. No expliquis com
funciona un transformer.

> «Tres idees i cap més. Un LLM és un model que prediu la paraula següent; no és
> una base de dades i no sap si el que diu és cert. El TTFT és el temps que
> passa des que acabes de parlar fins que comença a sonar la primera paraula; no
> és el temps de tota la resposta. La memòria vectorial converteix les frases en
> un mapa de significats: busca temes, no paraules exactes. I el streaming és
> començar a parlar per frases mentre el model encara escriu. Amb aquestes
> quatre idees n'hi ha prou per entendre la resta.»

**Exemples que ajuden:**

- **LLM:** és un cuiner que improvisa; si li dones bons ingredients, millor.
- **Memòria vectorial:** és una llibreta ordenada per temes, no una agenda de
  dades exactes.
- **TTFT:** és el temps que triga a obrir la boca, no a acabar la frase.
- **Doble cervell:** el cervell car és al núvol; el de casa, més lent, hi és per
  si falla.

### 7:00-10:00 · Iteracions 1 i 2 (diapositives 5-6)

**Què has de fer:** explicar que la millora no va ser «màgia del model», sinó
mesurar cada etapa.

> «La primera versió era al PC: una finestra, un micròfon, una tecla i un model
> al núvol. Funcionava, però trigava 15-20 segons. La temptació era canviar el
> model; la mesura va dir que el coll no era un sol lloc. Hi havia sis etapes:
> el tall de silenci, la transcripció, la memòria, el primer token, la primera
> frase i la veu. Vaig canviar una cosa alhora i tornar a mesurar. El tall va
> baixar de 1,3 a 0,6 s; la transcripció local, de 4,8-5,3 a 1,6-1,8 s; el
> primer token, de 6,5-7,8 a 0,9-1,9 s; i la primera frase, de 7,5-9 a 1,3-2,1
> s. El resultat va ser 4,2-4,7 s. Encara no era suficient, però ja era una
> conversa possible. I la lliçó és que no hi ha una bala de plata: hi ha sis
> etapes on es pot retallar.»

**No oblidis:** la paraula important és **mesurar**. No diguis «vaig optimitzar»
sense dir què vas mesurar i quant va canviar.

### 10:00-13:00 · Iteració 3: el doble cervell (diapositives 7-8)

**Què has de fer:** explicar per què el local no podia ser el titular i què
surt de la placa.

> «El següent límit era la placa. Amb un model local de 3.000 milions de
> paràmetres, el TTFT era de 8,75 s i el torn complet de 13,45 s. Amb aquesta
> latència no es pot conversar: quan Parker comença, l'usuari ja ha canviat de
> tema. Un model més gran no hi cabia; un d'1.500 milions era més ràpid però
> incoherent. La decisió no va ser "el local no serveix", sinó "el local no pot
> ser el titular en aquesta placa". Vaig dissenyar un doble cervell: el núvol
> redacta; la placa captura l'àudio, recorda, reprodueix la veu i dona la cara;
> la transcripció i la síntesi poden ser locals o al núvol. Si el núvol falla,
> el local respon, avisa una vegada i continua. La ruta completa va arribar a
> 1,23 s de TTFT de mediana i a 1,29 s d'inici de resposta. Això sí: quan el
> mode és híbrid, el prompt surt cap al cervell i, si la veu és Edge, la
> resposta també surt cap a Microsoft; ho dic obertament. Perquè no surti res,
> hi ha el mode local complet (Whisper local + Piper).»

**No oblidis:** la frase que ho resumeix: **«el local no és pitjor; és el
respostal d'una placa que no pot ser el titular»**.

### 13:00-16:00 · Demo (placa o vídeo)

**Què has de fer:** dir què faràs abans de tocar res i tenir un pla B.

> «Passo a la demo. Faré quatre coses: una conversa curta, una memòria, una
> agenda i un canvi de cervell. Si la xarxa o l'àudio fallen, tinc un vídeo gravat
> amb el mateix codi i continuaré explicant què es veu.»

**Ordre exacte:**

> **Idioma de les ordres.** Les ordres directes de la demo les diré en
> **castellà** perquè és la llengua amb què estan provades les accions i el canvi
> de cervell. La conversa lliure pot ser en català. No barregeu una ordre catalana
> amb el reconeixement castellà: «posa't en local» no és el mateix que «ponte en
> local».

1. **Conversa:** «Parker, explícame en dos frases por qué eres especial.»
   - Ha de respondre curt, sense enumerar.
2. **Memòria:** «Parker, ¿recuerdas cómo se llama mi dentista?»
   - Ha de dir el nom après o «no ho sé»; **no ha d'inventar**.
3. **Agenda:** «Parker, ¿qué tengo mañana?»
   - Ha de llegir la cita coneguda (per exemple, dentista a les 17:00).
4. **Canvi de cervell:** «Parker, ponte en local.» Espera el canvi i després:
   «Parker, vuelve a la nube.»

> **No confonguis:** «ponte en local» canvia només el cervell; «modo local»
> canvia cervell, oïda i veu.

**Si falla:**

- No et disculpis durant 30 segons. Digues: «La xarxa de l'aula és el pitjor
  escenari possible; passo al vídeo que vaig gravar amb el mateix codi.»
- Posa el vídeo i **segueix explicant** què es veu.
- Si la cara es congela, no reiniciïs a la lleugera: mira si hi ha dues
  instàncies. Si no es pot arreglar en 10 segons, continua sense demo.

**No facis:** ordres noves improvisades, música (està desactivada) ni una demo
més llarga de 3 minuts.

### 16:00-18:00 · Resultats i límits (diapositives 9-11)

**Què has de fer:** donar les xifres i dir els límits sense que et facin
estirar-les.

> «Què ha passat? La latència va baixar de 15-20 s a aproximadament 1,6 s; el
> TTFT de la ruta completa, 1,23 s. La memòria recupera el tema en el 85-100%
> dels casos, però falla 4 de 8 preguntes curtes de detall. El núvol no va
> contaminar cap record i va dir "no ho sé" 3 de 3 vegades; el local, amb el 3B,
> va dir "piano" quan era "trompeta". Per això el núvol és el primari. I els
> límits: un sol usuari, privacitat no total per defecte, calor, carcassa
> parcial, LoRA no entrenat. El pressupost de disseny era 275,52 €; el cost
> real, 312,91 €; 12,91 € per sobre del sostre de 300. No és un error de
> càlcul: és el resultat de canviar la placa i comprar components que el disseny
> inicial no detallava.»

**No oblidis:** els límits no són una confessió; són **part del resultat**. Un
treball que només diu el que funciona no és creïble.

### 18:00-20:00 · Conclusions i tancament (diapositives 12-14)

**Què has de fer:** respondre la pregunta, dir tres lliçons i tancar amb una
frase que es recordi.

> «Resposta a la pregunta: sí, amb matisos. Sí a la latència i a la continuïtat;
> amb matisos a la qualitat i a la privacitat. No és un producte: és un prototip
> que demostra on és el límit i com es gestiona. Tres lliçons. Primera: el coll
> no era el model, era el lloc. Segona: la memòria no és una base de dades
> exacta. Tercera: l'estat és part del sistema, perquè un comptador, un mode
> desat o dues instàncies semblen al·lucinacions. Amb sis mesos més afinaria
> la memòria de fets i la cerca híbrida, LoRA de personalitat, refrigeració i un
> estudi amb 5-10 persones. I tanco: Parker no és un robot general ni una persona; és
> un objecte de sobretaula que escolta, recorda i respon amb una cara. Dins
> d'aquest límit, compleix la promesa: hi és, et parla i no et deixa incomunicat
> si falla internet. Gràcies.»

**No oblidis:** el tancament és l'únic que pots memoritzar literalment. No hi
afegeixis una diapositiva nova.

---

## 4. Bloc opcional: personalitat i evolució (2 min)

> La guia interna diu que aquest bloc no és al guió de 20 minuts perquè el
> tribunal preguntarà per ell. El pots encaixar després de la demo o dins de
> «resultats i límits» si et sobra temps. Si no, deixa'l per a les preguntes.

**Què és fix i per què.** La fitxa té 8 gustos, 5 somnis, 5 manies, 4 pors i 4
muletilles. El prompt només ensenya **un gust i un somni**, i `nivel_carino:
0.8` / `nivel_humor: 0.6` hi van literals. No canvien cada torn perquè el bloc
d'identitat és el prefix que Ollama cacheta; moure'l fa pujar el primer token de
0,7-2,4 s a 33-40 s.

**Què evoluciona de veritat.**

| Mecanisme | Com | Escala |
|---|---|---|
| Ànim | `energia`, `curiositat`, `carinyo` (0-1); pugen en parlar i baixen amb el silenci | minuts-hores |
| Víncle | `min(0,5, dies×0,05) + min(0,5, xerrades×0,01)` | dies-setmanes |
| Fitxa rotatòria | canvia el gust i el somni ensenyats cada 45 min de silenci o conversa nova | converses |
| Bandit d'iniciativa | 5 braços; Thompson `Beta(1,1)`; +1 si contestes en 120 s, 0 tard, −0,3 si t'ignora 30 min, −1 si et queixes | cada 15 min de silenci |

**Què és només disseny.** El genoma lent, les hormones i les fites/traumes no
estan al codi. La fitxa que muta, les hormones i el LoRA són línies futures. Ho
dic així perquè la defensa no depengui d'una promesa.

**Canvis recents que sí es poden demostrar:** nom genèric (sense nom desat diu
«humano» i pregunta una vegada); català (veu Edge `ca-ES-JoanaNeural`, reserva
`ca-ES-EnricNeural`, Whisper `ca`); WiFi (AP `Parker-Setup` i tornada automàtica
a online quan torna internet).

---

## 5. Preguntes del tribunal i respostes senzilles

> **Com respondre:** escolta la pregunta sencera, repeteix-la en una frase,
> contesta en 20-30 segons i atura't. Si no ho saps: «No ho he mesurat; no ho
> afirmo. El que sí que puc dir és...». Això és més fort que inventar.

### Tema i abast

**1. Per què un company de sobretaula i no un altaveu intel·ligent?**
Un altaveu respon; Parker ha de continuar la conversa i recordar. La diferència
no és la veu, és la memòria, la cara i la iniciativa. No competeixo amb un
producte comercial: demostro que aquesta combinació cap en una placa de 8 GB.

**2. Quina necessitat real resol? Per a qui és?**
Acompanyar una estona sense convertir la conversa en una ordre. És per a un
usuari, en una taula, no per a una casa. La necessitat és petita i concreta: que
algú et respongui i no et deixi incomunicat si falla internet.

**3. Què és teu i què és de les llibreries o dels models?**
Meu és el disseny de l'arquitectura, la integració, la memòria, la selecció de
context, la personalitat, la cara i el mètode de mesura. Els models, Chroma,
Ollama, Whisper i els TTS són eines existents; no he entrenat el model. Ho dic a
la memòria i ho torno a dir aquí.

**4. Això és un TREC o un treball de classe?**
És un projecte tecnològic amb mètode experimental: pregunta, hipòtesis, mesures,
resultats i límits. No és un tutorial de muntatge. La diferència és que cada
afirmació té una mesura o una prova darrere, i el que no s'ha aconseguit també
està escrit.

**5. Per què no té rodes, càmera o braç?**
Perquè no formaven part de la pregunta. La pregunta era si podia escoltar,
recordar i respondre en menys de dos segons. Afegir mobilitat hauria canviat el
problema i el pressupost. La cara, en canvi, sí que hi és perquè fa visible
l'estat del sistema.

**6. On són les fonts, els materials i les dificultats?**
Les fonts són a la bibliografia comentada; els materials, a l'annex de muntatge;
les dificultats, al capítol 6 i al diari de recerca. Al cos no poso un manual
d'instal·lació perquè el tribunal no ha de muntar el robot: ha d'entendre per
què està fet així.

### Mètode

**7. Quina és la pregunta de recerca i per què es pot respondre?**
«Es pot construir un company de sobretaula...?» Es pot respondre perquè té tres
parts mesurables: latència fins a la primera paraula, qualitat de la memòria i
fidelitat del model. No és una pregunta filosòfica sobre la consciència.

**8. Per què tres hipòtesis i no una?**
Perquè el projecte té tres riscos diferents: la latència, la memòria i la
qualitat del model local. Si només mirés la latència, podria dir que funciona i
no veure que la memòria falla. H2 és la més interessant perquè no es compleix
del tot.

**9. Com saps que la millora és pel canvi i no per la xarxa o la temperatura?**
Perquè mesuro la mateixa placa, el mateix prompt i el mateix nombre de torns, i
canvio una cosa alhora. Quan la xarxa o la temperatura poden influir, ho dic i
miro mediana, mínim i màxim, no un sol torn. No puc controlar-ho tot, i això és
una limitació.

**10. Quina és la línia base? Amb què compares?**
La primera versió a la placa, amb 15-20 s fins que sonava. Després vaig comparar
4,2-4,7 s i, finalment, ~1,6 s amb la ruta híbrida. No comparo amb un producte
comercial perquè no he mesurat el mateix producte en les mateixes condicions.

**11. Un sol usuari no és poca mostra?**
Sí, i ho dic a les limitacions. No puc generalitzar sobre si agrada a la gent;
puc demostrar que el prototip funciona en aquestes condicions. Un estudi amb
5-10 persones és una línia futura, no un resultat.

**12. Per què TTFT i no el temps total?**
Perquè el que percep l'usuari és quan comença a sonar, no quan acaba la frase.
El TTFT és el temps fins a la primera paraula; el torn complet és una altra
mètrica. Si només mirés el total, no sabria quina etapa retallar.

### Maquinari i cost

**13. Per què una Orange Pi 5 Pro i no una Raspberry Pi 5?**
Perquè complia els sis requisits: 8 GB, ARM64, GPIO/SPI, USB, 5 V i cost
contingut. La Raspberry Pi 5 també els complia; la vaig descartar pel preu final
i perquè l'Orange Pi oferia més nuclis i NPU en aquell moment. No és una prova
que sigui la més ràpida: no he mesurat totes les plaques.

**14. Has superat els 300 €? La hipòtesi de pressupost falla?**
Sí. El pressupost de disseny era 275,52 €; el cost real, 312,91 €; 12,91 € per
sobre del sostre. És el resultat de canviar la placa i comprar components que el
disseny inicial no detallava. Ho assumeixo com una limitació, no ho amago.

**15. Per què no un model més gran en local?**
Perquè el límit és la placa: el 3B triga 8,75 s de TTFT i s'escalfa; el 2B
actual fa uns 5,5 s de torn. Un 7B o 13B no hi cap amb una latència usable. Ho
he mesurat, no ho suposo.

**16. Per què una pantalla circular SPI? I la calor i el micròfon?**
La GC9A01 és la cara, no un monitor: cap a la caixa, no necessita HDMI ni
escriptori i deixa la placa lliure. El cost és que el bus limita el refresc:
16,4 fps reals, 15 fps configurats. La calor és un límit real: a uns 75 °C la
placa baixa freqüència i el model local va més lent. I el micròfon USB pot trigar
uns 29 s a aparèixer; per això el sistema espera, refresca la llista i fa un xim
quan l'oïda està llesta.

### Arquitectura i latència

**17. Si el cervell és al núvol, això no és un robot?**
La placa captura l'àudio, fa la memòria, la cara, l'agenda i les ordres, i
reprodueix la veu; la transcripció i la síntesi poden ser locals o al núvol.
El cervell només redacta la frase. Sense xarxa, el local respon. És un artefacte
híbrid, i ho dic obertament.

**18. Com pot ser 1,6 s si la xarxa varia?**
És una mediana en aquesta placa i aquesta xarxa, no una promesa universal. La
ruta completa va donar 1,23 s de TTFT i 1,29 s d'inici de resposta. Amb pitjor
xarxa, puja; per això hi ha el local i el vídeo de reserva.

**19. Per què no esperar la resposta sencera?**
Perquè llavors l'usuari esperaria molt més. Amb streaming, la primera frase sona
mentre el model encara escriu la resta. La veu també sintetitza per frases; no
espera el text complet.

**20. Has provat la caiguda d'internet?**
Sí, amb el servei tallat i amb un error de límit de peticions. El local respon,
avisa una vegada i continua; triga uns 5,5 s i la qualitat baixa. No és un pla B
de paper: és una prova.

**21. Per què el local no és el titular?**
Perquè amb el 3B el TTFT era 8,75 s i el torn 13,45 s. Amb el 2B actual és més
ràpid, però encara no és fluid. El local és el respostal; el núvol és el primari.
La diferència és latència, no nostàlgia.

**22. Què passa si el núvol et limita o el proveïdor retira el model?**
El sistema té selecció de model i caiguda al local; amb un 429, respon el local i
reintenta més tard. No hi ha subscripció: el pla gratuït de Groq és el que s'ha
fet servir. Si el proveïdor retira un model, busca una alternativa de la llista.

### Memòria i qualitat

**23. La memòria no és perillosa? Què guardes?**
Sí, i per això viu a la placa, les còpies es queden al PC i no es publiquen
àudios. El mode híbrid envia text al cervell (Groq) i, si l'oïda és núvol,
també l'àudio; si la veu és Edge, el text de la resposta va a Microsoft.
`online.activo: false` apaga només el cervell; perquè no surti res, cal el mode
local complet (Whisper local + Piper). No prometo privacitat total per defecte.

**24. Per què falla 4 de 8?**
Perquè un embedding petit amb preguntes de tres paraules dona similituds
solapades entre senyal i soroll. No és un error de Chroma: és el límit del model.
La memòria vectorial falla 4/8; per això ja hi ha una taula de fets exactes i
cerca híbrida. El que queda és ajustar el marge i tornar a mesurar.

**25. Per què no apuges el llindar o el top_k?**
Perquè el senyal i el soroll se solapen: un llindar més alt deixa fora records
bons, i un top_k més gran omple la resposta de «pareguts». Ho vaig provar amb
0,58 i 0,72, i amb top_k 3 i 8; no hi ha un número màgic.

**26. Com evites que inventi?**
El núvol és el primari perquè va donar 0 contaminacions i 3/3 «no ho sé» quan el
record no hi era. El local, amb el 3B, va dir «piano» per «trompeta». A més, el
sistema ha de dir «no ho sé» quan no hi ha prova; no ha d'omplir el buit.

**27. Has entrenat el model? Això és IA de veritat? Què és Chroma?**
No he entrenat el model: faig servir models preexistents. La meva aportació és
l'arquitectura, la memòria, la selecció de context, la personalitat i el mètode.
Chroma és una base de vectors: converteix cada missatge en un mapa de significats
i busca els records més propers. No és una agenda de dades exactes; per això
parlo de memòria de tema.

**28. Quants records aguanta la memòria?**
La consulta es manté al voltant de 150 ms amb 200, 1.000 i 3.000 records. El tema
s'encerta al 85-100%, però el detall exacte empitjora quan hi ha molts records
semblants. La base real tenia 52 records després de 205 converses; 1.000 serien
anys a aquest ritme.

### Personalitat i ètica

**29. Això evoluciona de veritat o és aleatori?**
Hi ha quatre mecanismes reals: ànim, víncle, fitxa rotatòria i bandit. El bandit
no és aleatori pur: Thompson sampling amb `Beta(1,1)` i recompenses de l'ús real;
«callar» també s'aprèn. El genoma lent i les hormones són disseny, no codi; ho dic
així.

**30. Per què no canvien carinyo i humor?**
Perquè són al bloc d'identitat que Ollama cacheta. Si els mogués cada torn, el
prefix invalidaria i el primer token passaria de 0,7-2,4 s a 33-40 s. El genoma
que els faria mutar a poc a poc és la línia següent, no una cosa feta.

**31. No és ètic simular sentiments?**
Parker no diu que estimi ningú; té un to i una iniciativa. La persona sap que és
un objecte. A la memòria es declara que no és una persona i que no substitueix
una relació humana. Si algú s'hi enganxa, el límit és més important que la
funció.

**32. Per què català i per què el nom?**
El TREC és en català i el tribunal ho provarà; el canvi és una ordre de veu, no
un reinici. El nom és una dada que el model petit fallava: «¿cómo me llamo?» →
«¡Parker!»; per això es respon sense LLM, amb el nom après o «encara no me'l has
dit».

**33. La cara és decoració?**
No: és la interfície d'estat. La cara respira, parpelleja, mira i canvia quan
escolta, pensa o parla. Fa que una espera d'1,6 s no sembli un bloqueig. No tinc
un qüestionari que demostri que «transmet»; ho descric com a observació de
disseny.

### Errors i demo

**34. Quin error va ser el més difícil?**
Els errors d'estat: un comptador antic, un mode local desat, dues instàncies o
una frase que no persistia. Semblaven al·lucinacions del model, però eren estat
o maquinari. La lliçó és mesurar abans de tocar i comprovar quants processos hi
ha.

**35. Quin error no has resolt?**
La memòria de detall: 4 de 8 preguntes curtes no recuperen el fet. També la calor
i la carcassa. Són limitacions declarades, no coses que amagui. La memòria de
fets ja té taula pròpia; el que falta és afinar-la i mesurar el marge. La
refrigeració sí que és una línia futura.

**36. Què faries si la demo falla?**
No em disculparia trenta segons. Diria: «La xarxa de l'aula és el pitjor
escenari; passo al vídeo gravat amb el mateix codi.» I continuaria explicant què
es veu. Si la cara es congela, no reiniciaria a la lleugera; miraria si hi ha
dues instàncies.

**37. La demo està guionitzada?**
Les ordres són conegudes perquè una demo s'ha d'assaajar; les respostes no estan
escrites. El vídeo de reserva és el mateix codi, no una maqueta. I si falla, ho
dic: un imprevist explicat amb calma val més que una demo perfecta sense
explicació.

### Conclusions i futur

**38. Resposta final: sí o no?**
Sí, amb matisos. Sí a la latència i a la continuïtat; amb matisos a la qualitat i
a la privacitat. La resposta honesta no és «ho hem aconseguit tot», sinó «hem
demostrat on és el límit i com es gestiona».

**39. Què no has aconseguit?**
Un cervell local ràpid i lúcid, una memòria vectorial de detall fiable (la
taula de fets exactes ja existeix), privacitat total per defecte, un LoRA
entrenat, un estudi d'usuaris i una carcassa/refrigeració definitives. Ho tinc
en una taula a la memòria.

**40. Què faries amb sis mesos?**
Afinar la memòria de fets i la cerca híbrida per atacar el 4/8, LoRA de
personalitat, refrigeració perquè el local no baixi de freqüència i un estudi
amb 5-10 persones. Per aquest ordre: primer el que afecta el resultat, després
el que millora el to.

**41. Això es pot comercialitzar? Quant costa mantenir-ho?**
Ara no: és un prototip d'un sol usuari, amb una carcassa parcial i dependència
del núvol. El maquinari costa 312,91 €; el núvol, en el pla gratuït. Un producte
necessitaria més proves, privacitat per defecte i suport.

**42. Què t'ha canviat personalment?**
La manera de programar: abans buscava la solució «bona»; ara busco la mesura que
diu si és bona. Moltes idees evidents van caure amb una taula. I he après a
distingir una demo d'un producte: la demo ensenya el millor torn; el producte ha
de sobreviure al pitjor.

---

## 6. Les cinc preguntes perilloses (resposta de 15 segons)

| Pregunta | Resposta que et salva |
|---|---|
| «Això no és un robot, és un altaveu amb ChatGPT.» | «La placa captura l'àudio, fa la memòria, la cara, l'agenda i les ordres, i reprodueix la veu; la transcripció i la síntesi poden ser locals o al núvol. El cervell només redacta. Sense xarxa, respon el local. És híbrid, i ho dic obertament.» |
| «Has fet trampa amb el núvol.» | «És una decisió de disseny mesurada: el 3B local triga 8,75 s i no permet conversar. El núvol és el primari; el local és el respostal, i hi ha mode local.» |
| «La memòria no funciona.» | «Recupera el tema en el 85-100% dels casos, però falla 4 de 8 detalls exactes. És una memòria de tema, no una base de dades; ho tinc com a limitació i com a línia futura.» |
| «Has superat els 300 €.» | «Sí: 312,91 € reals enfront de 275,52 € de disseny, 12,91 € per sobre. És el cost de canviar la placa i comprar components que el disseny inicial no detallava.» |
| «No has entrenat el model; això no és IA.» | «No he entrenat el model, i no ho amago. La meva aportació és el sistema: arquitectura, memòria, context, personalitat i mètode de mesura. Integrar models també és fer enginyeria.» |

---

## 7. Chuleta de xifres

> **Les quatre imprescindibles:** ~1,6 s; 8,75 s; ~150 ms; 4/8.

| Dada | Valor | Com ho explico |
|---|---:|---|
| Temps inicial | 15-20 s | Primera versió a la placa |
| Temps final | ~1,6 s | Fins que comença a sonar |
| TTFT ruta completa | 1,23 s | Mediana, no un sol torn |
| TTFT local 3B | 8,75 s | El sostre de la placa |
| Torn local 3B | 13,45 s | No és conversa |
| Torn local 2B actual | ~5,5 s | Respostal, no titular |
| STT local `base` | 1,6-2,0 s | Compromís del mode local |
| STT núvol | 0,68 s | Més ràpid que el local |
| Consulta de memòria | ~150 ms | No creix amb la base |
| Tema correcte | 85-100% | Segons 200/1.000/3.000 records |
| Detall exacte | 4 de 8 fallats | Preguntes curtes |
| Proves | 34 fitxers | 30/11/2026; algunes necessiten la placa |
| Pressupost de disseny | 275,52 € | Amb Raspberry Pi prevista |
| Cost real | 312,91 € | 12,91 € per sobre de 300 € |
| Pantalla | 16,4 fps reals | 15 fps configurats |
| Records reals | 52 / 205 converses | ~0,25 per conversa |

> **Atenció amb les xifres antigues.** La memòria té capítols escrits amb 24
> fitxers i d'altres amb 34. La xifra actual és **34 fitxers**; els 24 eren els
> que hi havia en el moment de redactar el capítol 3. Si et pregunten,
> digues-ho així: «la xifra actual és 34; 24 era el recompte anterior».

---

## 8. Demo: checklist i pla B

### Abans d'entrar

- [ ] Placa alimentada amb 5 V / 3 A.
- [ ] Només hi ha **una** instància de `parker.py`.
- [ ] El log mostra la versió i l'empremta correctes.
- [ ] Volum alt (80%), micròfon a prop, soroll de fons baix.
- [ ] Una cita de prova creada i coneguda: «Parker, apunta que mañana a las
      17:00 tengo cita con el dentista.»
- [ ] Un record de prova conegut: «Mi dentista se llama Vidal.»
- [ ] Xarxa comprovada; mode online per a la demo.
- [ ] **Vídeo de reserva** de 2 minuts, gravat amb el mateix codi.
- [ ] Logs i taules impresos per si falla la pantalla.

### Ordre de la demo

1. Conversa curta.
2. Memòria coneguda.
3. Agenda.
4. Canvi a local i tornada a online.

### Si falla

- No et disculpis durant 30 segons.
- Digues la frase de reserva i posa el vídeo.
- No reiniciïs la placa si no saps quantes instàncies hi ha.
- Si no es pot arreglar en 10 segons, continua sense demo.

---

## 9. Pla d'assaig

| Sessió | Què fas | Temps |
|---|---|---|
| 1 | Llegeix el guió en veu alta i marca pauses | 25 min |
| 2 | Cronometra els 20 minuts; retalla el marc teòric si cal | 30 min |
| 3 | Assaja la demo tres vegades, inclosa una fallada | 20 min |
| 4 | Simulacre complet amb algú que et faci 10 preguntes | 35 min |

- Grava't **una vegada** sencer i mira't sense so: mans, mirada, velocitat.
- Assaja **només** el ganxo i el tancament: és el que queda.
- Cronometra la demo per separat: no pot menjar-se les conclusions.
- El dia abans, no assagis més de tres vegades; descansa.

---

## 10. Checklist final

- [ ] 13-15 diapositives, una idea per diapositiva.
- [ ] Màxim 5 paraules per línia i 5 línies per diapositiva.
- [ ] Cap diapositiva llegida literalment.
- [ ] Guió de 20 minuts assajat i cronometrat.
- [ ] Quatre xifres memoritzades: 1,6 s; 8,75 s; 150 ms; 4/8.
- [ ] Demo assajada amb el mateix ordre.
- [ ] Vídeo de reserva preparat i provat.
- [ ] Respostes de les 42 preguntes llegides, no memoritzades.
- [ ] Tancament memoritzat.
- [ ] Aigua, arribar d'hora, telèfon silenciat.

---

## 11. Errors que no has de cometre

- **Llegir les diapositives.** El tribunal ja sap llegir.
- **Dir «funciona perfecte».** Tothom ha vist els límits a la memòria.
- **Dir «és 100% local».** El mode híbrid envia text i, segons el mode, àudio.
- **Culpar el model de tot.** Sovint era el prompt, l'estat o el maquinari.
- **Disculpar-te massa per la demo.** Un imprevist explicat amb calma val més.
- **Allargar-te.** Si et queden 30 segons, tanca amb la frase final.
- **Inventar una xifra.** Si no la saps: «no ho he mesurat; ho puc mirar».
- **Prometre LoRA o hormones com si estiguessin fets.** Són línies futures.

## 12. Notes relacionades

- [[TREC/10 Defensa oral]] — guió i estructura original.
- [[TREC/05 Resultats]] — les xifres que has de defensar.
- [[TREC/07 Conclusions]] — la resposta i els límits.
- [[TREC/06 Errades i solucions]] — els errors que et poden preguntar.
- [[TREC/04 Metodologia i proves]] — com se sap que funciona.
- [[TREC/01 Pla de recerca]] — pregunta, hipòtesis i objectius.
