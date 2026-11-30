---
tema: TREC
bloc: 3
part: personalitat
estat: viu
---
# Personalitat

[[TREC/parts/00 Index de les parts]] · [[TREC/03 Marc practic]] · [[evolucion]]

## 1. Què és

És la capa que decideix **com parla, com es troba i quan pren la iniciativa**.
No és el cervell (que tria les paraules) ni la cara (que les expressa): és el que
fa que la mateixa resposta soni a Parker i no a un assistent genèric.

## 2. Què deia el document original

El document no tenia un apartat de personalitat. El referent era **BMO**:
un robot petit, ingenu i afectuós, que fa la seva vida i parla amb qui té a
prop. Més endavant es va afegir **Baymax** com a referent de manera: un company
que cuida i pregunta com estàs, sense to corporatiu.

A les converses del projecte es va concretar encara més:

- És **Parker**, no l'usuari.
- No té cos físic: és una **pantalla i una caixa** amb components.
- No ha de prometre accions que no pot fer (encendre llums, moure's).
- Ha de ser amigable, curiós i una mica ingenu, no un assistent que enumera.
- Ha de saber on és i què és, sense recitar-ho cada torn.

## 3. Evolució

| Moment | Què es va fer | Resultat |
|---|---|---|
| Prototip | Fitxa bàsica i regles de to | Evitar «en què puc ajudar-te» |
| Primera placa | Ànim (energia, curiositat, afecte) i víncle | Parker canvia amb els dies |
| 26/10/2026 | **v6.4: bandit d'iniciativa** | Aprèn quan i de què parlar segons si li contestes |
| 27/10/2026 | **v6.6: fitxa que rota** | No repeteix sempre «la lluvia» o «silbar» |
| 27/10/2026 | **v6.8: gestos i silenci** | La cara acompanya l'estat d'ànim |
| 30/10/2026 | **v6.10.1: llavor concreta** | Les frases automàtiques tenen un motiu real |
| 30/10/2026 | **v6.10.2: frases amb sentit** | No inventa el motiu; el desa i l'explica |
| 30/11/2026 | **v6.17.7: nom i llengua** | No arrossega «Alan»; pregunta el nom i parla català |

## 4. Com funciona avui

- **Fitxa:** gustos, somnis, manies i pors; el prompt n'ensenya un gust i un somni en rotació per conversa.
- **Ànim:** energia, curiositat i afecte; evoluciona amb el silenci i l'ús.
- **Víncle:** creix amb dies i converses; no s'envia al prompt com un
  percentatge (només la pauta de tracte). Si ho preguntes, contesta el
  percentatge real.
- **Iniciativa:** cada 15 min de silenci, el bandit tria un braç:
  `contar`, `preguntar`, `proposar`, `eco` o `callar`.
- **Frases:** surten d'una llavor concreta (fitxa, hora, proposta o últim
  missatge), no d'una ordre oberta.
- **Meta-preguntes:** «¿qué has dicho?» es respon **sense LLM**, amb la frase i
  el motiu real, també després d'un reinici.
- **Regles:** no descriu accions físiques, no diu que xiula si no ha sonat el
  xiulet, no confon el seu nom amb el de l'usuari.

### 4.1 Paràmetres de `config.yaml` (els que es poden ensenyar)

| Clau | Valor | Efecte real |
|---|---|---|
| `nombre` | `Parker` | Com es diu el personatge |
| `matiz` | `amigable, curioso y un poco torpe` | To general del prompt |
| `nivel_carino` | `0.8` | Quantitat de ternura explícita (0-1); **fix**, no evoluciona |
| `nivel_humor` | `0.6` | Quant de joc verbal (0-1); **fix**, no evoluciona |
| `guardar_estado` | `true` | Ànim, víncle, nom i bandit sobreviuen al reinici |
| `rotacion` | `true` | Canvia el gust i el somni ensenyats entre converses |
| `rotacion_minutos` | `45` | Silenci mínim per considerar una conversa nova |
| `charla_nueva_min` | `45` | Una «charla» compta només si hi ha aquest buit; no cada torn |
| `nombre_usuario` | `""` | Buit: no assumeix cap nom; l'aprèn amb «me llamo X» |
| `autonomia.umbral_silencio_seg` | `900` | 15 min de silenci perquè el bandit prengui la iniciativa |

`nivel_carino` i `nivel_humor` s'escriuen literalment al bloc d'identitat
(«Ternura 0.8/1; humor 0.6/1»). Per això són fixos: canviar-los cada torn
invalidaria el prefix cachetat d'Ollama. El genoma lent que els faria mutar
és disseny, no codi (§4.2).

### 4.2 Què evoluciona de veritat (30/11/2026)

| Capa | Estat | On |
|---|---|---|
| Ànim (energia, curiositat, afecte) | **Implementat** | `latido()` i `registrar_interaccion()` |
| Víncle per dies i converses | **Implementat** (es calcula) | `vinculo()` |
| Fitxa rotatòria (1 gust + 1 somni) | **Implementat** | `_rotar_si_toca()` |
| Bandit d'iniciativa (5 braços) | **Implementat** | `elegir_iniciativa()` / `recompensar()` |
| Genoma lent (sociabilitat, ternura…) | **Només disseny** | `evolucion.md` §5 |
| Hormones (dopamina, cortisol, oxitocina) | **Només disseny** | `evolucion.md` §4 |
| Fites i traumes | **Només disseny** | `evolucion.md` §7 |
| LoRA de personalitat | Pipeline, sense model entrenat | `training/` |

Aquesta taula és la resposta honesta a «això evoluciona?»: hi ha quatre
mecanismes reals i quatre línies de disseny (genoma, hormones, fites i LoRA).
No cal presentar el genoma com si estigués programat.

## 5. Què va fallar

| Símptoma | Causa | Arreglo |
|---|---|---|
| «Le gusta la lluvia» una i altra vegada | El prompt ensenyava sempre la primera entrada de la fitxa | Rotació per conversa |
| «Sueña con silbar» i no ho feia | El model convertia un desig en una acció | Xiulet real + regla de no prometre |
| «Creo que ordeno las palabras antes de decirlas» | Les manies es presentaven com a creences | Plantilla «quan ningú mira…» |
| «231 charlas» | El comptador viatjava al prompt | Treure'l; contar converses |
| «Eres tú, Piper/Dipper» | El prompt contenia «Piper» | Treure la paraula i corregir vocatius |
| Frases automàtiques incoherents | Instrucció oberta + eco de transcripcions dolentes | Llavor concreta, filtre d'eco i persistència |
| «Alan» en totes les demos | El nom venia d'una demo anterior i es reutilitzava | Buidar l'estat, preguntar una vegada i desar «me llamo X» |

## 6. Evidència

- [[evolucion]]: ànim, víncle, bandit i fitxa.
- [[plan_mejoras]] §v6.6, §v6.10.1, §v6.10.2.
- `modulos/personalidad.py`, `tests/test_personalidad.py` (en verd),
  `tests/test_bandit.py` (5/5).

## 7. Relacions

Modula el **Cervell** (to) i la **Cara** (ànim); no és la **Memòria** (fets) ni
l'**Agenda** (tasques). El cas de les frases automàtiques és a
[[TREC/errades/Frases automatiques]].

No s'enllaça lateralment amb cada part perquè el graf no confongui dependència
amb semblança; el diagrama de dades és al [[TREC/parts/00 Index de les parts]].
