# Requisits funcionals de Conduit https://realworld.app.is/
Autor/a: Jordi 
Parella: Valeriu
Data: 09/12/2026
## 1. Perfils d'usuari

 | Perfil |Què has fet  | Què ha passat |
 | --- | --- | --- |
 |Visitant|He fet like a una publicació. | No em deixa i m'indica que he de crear un compte o iniciar sessió.    | 
 |Visitant|He fet clic al títol d'una publicació.	 | He entrat dins de la publicació.    |
 |Visitant|He fet clic a Your feed. | Em demana que iniciï sessió.    |
 |Visitant|He fet clic a un popular tag. |  Es filtren les publicacions i es mostren només les que tenen aquesta etiqueta.   |
 |Visitant|He fet clic a seguir a una persona.| No em deixa i m'indica que he de crear un compte o iniciar sessió.    |
 |Usuari registrat|He donat like a una publicació| M'ha deixat donar-li i els likes han aumentat d'un , només deixa donar-li un cop per publicació.|
 |Usuari registrat|He fet clic a reed more|La web a obert la publicació i ens mostra la seva informació.     |
 |Usuari registrat|He fet clic en un perfil d'un altre persona  |La web ha entrat en el perfil de la persona .    |
 |Usuari registrat|He fet clic en el perfil de una persona i le he donat a follow.|Passem a ser seguidors de la persona i podem donar-li a unfollow .     |
 |Usuari registrat|He fet clic en una publicació i he afegit un comentari |El comentari apareix abaix de la publicació de la persona .     |
 |Autor     | He creat una publicació.| S'ha creat i publicat correctament. |
 |Autor    |He editat una publicació.|S'han desat els canvis i s'ha actualitzat la publicació.|
 |Autor    |He esborrat una publicació.|S'ha eliminat la publicació.     |
 |Autor    |He fet like a una publicació.|El botó es posa de color verd i el comptador suma 1.     |    
 |Autor    |He escrit un comentari.|S'ha publicat el comentari a la publicació.    |

## 2. Històries d'usuari


| Perfil | Acció (vull…) | Motiu (per…) |
| --- | --- | --- |
| Visitant | Que se m'indiqui que cal crear un compte o iniciar sessió si intento marcar un article com a favorit | no perdre l'acció sense saber per què |
| Visitant | Obrir un article fent clic al seu títol | llegir-lo sencer i decidir si m'interessa |
| Visitant | Que Your Feed em demani iniciar sessió | entendre que el feed personal només existeix si tinc un compte |
| Visitant | Filtrar els articles fent clic en una etiqueta popular | trobar ràpidament articles d'un tema concret |
| Visitant | Que se m'indiqui que cal crear un compte o iniciar sessió si intento seguir una persona | saber què he de fer per poder seguir un autor |
| Visitant | Registrar-me amb correu, nom d'usuari i contrasenya | tenir un compte i poder interactuar amb els articles i altres usuaris |
| Visitant | Iniciar sessió amb el meu correu i contrasenya | accedir al meu compte i a les funcions que requereixen identificar-me |
| Usuari registrat | Marcar un article com a favorit | recuperar-lo més tard i mostrar a l'autor que m'ha agradat |
| Usuari registrat | Obrir un article des de «Read more» | veure'n tota la informació (autor, data i etiquetes) |
| Usuari registrat | Veure el perfil d'una altra persona | conèixer-la millor i els articles que ha publicat |
| Usuari registrat | Seguir una persona des del seu perfil | no perdre'm els seus nous articles |
| Usuari registrat | Escriure un comentari en un article | donar la meva opinió i participar en la conversa |
| Usuari registrat | Tancar la sessió | protegir el meu compte quan faig servir un ordinador compartit |
| Usuari registrat | Actualitzar les dades del meu perfil (imatge, nom, biografia) | que els altres usuaris em coneguin i el meu perfil estigui al dia |
| Usuari registrat | Veure Your Feed amb els articles de les persones que segueixo | llegir primer el contingut que més m'interessa |
| Autor | Crear un article | compartir les meves idees amb la comunitat |
| Autor | Editar un article meu | corregir errors o millorar contingut ja publicat |
| Autor | Esborrar un article meu | retirar contingut que ja no vull que sigui públic |
| Autor | Marcar com a favorit un dels meus articles | comprovar que els favorits funcionen igual per a l'autor que per a la resta d'usuaris |
| Autor | Respondre amb un comentari a la meva pròpia publicació | aclarir dubtes dels lectors i mantenir la conversa |


## 3. Criteris d'acceptació

## 3. Criteris d'acceptació

### Visitant

**1. Que se m'indiqui que cal crear un compte o iniciar sessió si intento marcar un article com a favorit**
- **Camí correcte:** Donat que sóc un visitant, quan faig clic al cor d'un article, llavors l'acció es rebutja i se m'indica que he de crear un compte o iniciar sessió.
- **Camí d'error:** Donat que sóc un visitant, quan intento marcar un favorit, llavors el comptador de favorits de l'article no canvia.

**2. Obrir un article fent clic al seu títol**
- **Camí correcte:** Donat que sóc un visitant, quan faig clic al títol d'un article, llavors s'obre l'article complet amb el seu autor, cos i etiquetes.
- **Camí d'error:** Donat que un article ha estat esborrat, quan intento obrir-lo des d'un enllaç antic, llavors es mostra un missatge que indica que l'article no existeix.

**3. Que Your Feed em demani iniciar sessió**
- **Camí correcte:** Donat que sóc un visitant, quan faig clic a Your Feed, llavors se'm demana que iniciï sessió.
- **Camí d'error:** Donat que sóc un visitant, quan intento veure Your Feed, llavors no es mostra cap article personal.

**4. Filtrar els articles fent clic en una etiqueta popular**
- **Camí correcte:** Donat que veig la llista d'etiquetes populars, quan faig clic en una, llavors la llista només mostra els articles que tenen aquesta etiqueta.
- **Camí d'error:** Donat que he filtrat per una etiqueta que cap article té, llavors es mostra un missatge que indica que no hi ha articles amb aquesta etiqueta.

**5. Que se m'indiqui que cal crear un compte o iniciar sessió si intento seguir una persona**
- **Camí correcte:** Donat que sóc un visitant, quan faig clic a seguir una persona, llavors l'acció es rebutja i se m'indica que he de crear un compte o iniciar sessió.
- **Camí d'error:** Donat que sóc un visitant, quan intento seguir una persona, llavors no es crea cap seguiment i el botó de seguir no canvia.

**6. Registrar-me amb correu, nom d'usuari i contrasenya**
- **Camí correcte:** Donat que sóc un visitant, quan omplo correu, nom d'usuari i contrasenya vàlids i envio el formulari, llavors es crea el compte, s'inicia sessió i veig el meu nom d'usuari a la capçalera.
- **Camí d'error (OCULT):** Donat que ja existeix un compte amb un correu, quan intento registrar-me amb aquest mateix correu, llavors no es crea el compte i es mostra un missatge que indica que el correu ja està en ús.

**7. Iniciar sessió amb el meu correu i contrasenya**
- **Camí correcte:** Donat que tinc un compte, quan introdueixo el meu correu i la meva contrasenya correctes, llavors entro a l'aplicació i veig el meu nom d'usuari a la capçalera.
- **Camí d'error:** Donat que tinc un compte, quan introdueixo una contrasenya incorrecta, llavors no s'inicia sessió i es mostra un missatge d'error.

### Usuari registrat

**8. Marcar un article com a favorit**
- **Camí correcte:** Donat que he iniciat sessió, quan marco com a favorit un article que no tinc marcat, llavors el comptador de favorits augmenta en 1 i l'article apareix a la meva llista de favorits.
- **Camí d'error (OCULT):** Donat que ja he marcat un article com a favorit, quan intento marcar-lo una altra vegada, llavors el comptador no augmenta.

**9. Obrir un article des de «Read more»**
- **Camí correcte:** Donat que he iniciat sessió, quan faig clic a «Read more» d'un article, llavors s'obre l'article amb tota la seva informació.
- **Camí d'error:** Donat que l'article ja no existeix, quan intento obrir-lo, llavors es mostra un missatge que indica que no existeix.

**10. Veure el perfil d'una altra persona**
- **Camí correcte:** Donat que he iniciat sessió, quan faig clic en el nom d'una altra persona, llavors s'obre el seu perfil amb la seva informació i els seus articles.
- **Camí d'error:** Donat que escric a la barra del navegador el nom d'un usuari que no existeix, quan intento obrir el seu perfil, llavors es mostra un missatge que indica que no existeix.

**11. Seguir una persona des del seu perfil**
- **Camí correcte:** Donat que he iniciat sessió i veig el perfil d'una persona que no segueixo, quan faig clic a follow, llavors el botó canvia a unfollow i els seus articles apareixen al meu feed.
- **Camí d'error (OCULT):** Donat que he iniciat sessió, quan obro el meu propi perfil, llavors no tinc l'opció de seguir-me a mi mateix.

**12. Escriure un comentari en un article**
- **Camí correcte:** Donat que he iniciat sessió i obro un article, quan escric un text i el publico, llavors el comentari apareix a sota de l'article amb el meu nom.
- **Camí d'error:** Donat que he iniciat sessió, quan intento publicar un comentari buit, llavors no es publica i es mostra un missatge d'error.

**13. Tancar la sessió**
- **Camí correcte:** Donat que he iniciat sessió, quan faig clic a tancar sessió, llavors torno a la vista de visitant i ja no veig el meu nom d'usuari a la capçalera.
- **Camí d'error:** Donat que he tancat la sessió, quan intento accedir a una pantalla que requereix compte (per exemple, crear un article), llavors no m'hi deixa entrar i se'm demana iniciar sessió.

**14. Actualitzar les dades del meu perfil (imatge, nom, biografia)**
- **Camí correcte:** Donat que he iniciat sessió, quan canvio la meva biografia o la meva imatge i desar, llavors el meu perfil públic mostra les dades noves.
- **Camí d'error (OCULT):** Donat que he iniciat sessió, quan intento desar un correu o un nom d'usuari que ja utilitza un altre compte, llavors els canvis no es desen i es mostra un missatge d'error.

**15. Veure Your Feed amb els articles de les persones que segueixo**
- **Camí correcte:** Donat que segueixo persones que han publicat articles, quan faig clic a Your Feed, llavors només veig els seus articles, dels més recents als més antics.
- **Camí d'error:** Donat que no segueixo ningú, quan obro Your Feed, llavors es mostra un missatge que indica que no hi ha articles, en lloc d'una pàgina en blanc.

### Autor

**16. Crear un article**
- **Camí correcte:** Donat que he iniciat sessió, quan escric títol, descripció i cos i publico, llavors l'article es crea, s'obre a la seva pàgina i apareix al meu perfil.
- **Camí d'error:** Donat que he iniciat sessió, quan intento publicar un article sense títol, llavors l'article no es crea i es mostra un missatge d'error.

**17. Editar un article meu**
- **Camí correcte:** Donat que sóc l'autor d'un article, quan canvio el títol o el cos i desar, llavors l'article mostra el contingut actualitzat.
- **Camí d'error (OCULT):** Donat que no sóc l'autor d'un article, quan l'obro, llavors no veig l'opció d'editar-lo i, si intento fer-ho directament, l'article no canvia.

**18. Esborrar un article meu**
- **Camí correcte:** Donat que sóc l'autor d'un article, quan faig clic a esborrar, llavors l'article desapareix de la portada i del meu perfil.
- **Camí d'error (OCULT):** Donat que no sóc l'autor d'un article, quan l'obro, llavors no veig l'opció d'esborrar-lo i, si intento fer-ho directament, l'article continua publicat.

**19. Marcar com a favorit un dels meus articles**
- **Camí correcte:** Donat que he iniciat sessió i sóc l'autor d'un article, quan el marco com a favorit, llavors el comptador augmenta en 1 i el botó es posa de color verd.
- **Camí d'error (OCULT):** Donat que ja he marcat el meu article com a favorit, quan intento marcar-lo una altra vegada, llavors el comptador no augmenta.

**20. Respondre amb un comentari a la meva pròpia publicació**
- **Camí correcte:** Donat que sóc l'autor d'un article, quan escric un comentari i el publico, llavors apareix sota l'article amb el meu nom.
- **Camí d'error (OCULT):** Donat que un article té comentaris, quan el seu autor l'esborra, llavors els comentaris deixen de ser visibles juntament amb l'article.
  
## 4. Prioritats
## 5. Contrast amb l'especificació oficial
 

 


