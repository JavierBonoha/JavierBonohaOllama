# Exercici 1: la temperatura

**Objectiu:** veure que amb temperatura 0 el model és previsible (però no per això encerta), que a mesura que puja les respostes es fan més variades i que la temperatura no canvia res quan la pregunta només té una resposta correcta.

**Predicció (abans de començar):** què creieu que passarà amb les respostes quan pugeu la temperatura?

**La vostra predicció:** Crec que amb temperatura 0 el model repetirà la mateixa paraula. Quan pugi la temperatura, espero veure paraules més variades, però pot ser que alguna no tingui més de 10 lletres.

## Primera prova: una paraula

1. Inicieu el model i fixeu la temperatura a 0:

   ```
   ollama run gemma3:4b
   >>> /set parameter temperature 0
   ```


2. Escriviu aquest prompt, llegiu la resposta, anoteu-la a la **taula 1** i feu `/clear`. Repetiu-ho fins a tenir **3 respostes** (una a cada columna):

   ```
   Digues una paraula en català de més de 10 lletres. Respon només amb la paraula.
   ```
   


3. Repetiu el pas 2 amb `/set parameter temperature 0.8` i, després, amb `/set parameter temperature 1.5`. Cada temperatura és una fila de la taula.

**Taula 1: la paraula**

| Temperatura | Resposta 1 | Resposta 2 | Resposta 3 |
| :- | :- | :- | :- |
| 0 |Estratègia |Estratègia |Estratègia |
| 0.8 |Responsabilitat |Eteròtopa |Estratègia |
| 1.5 |Experimentació |Il·lustració |Eteropea |

## Segona prova: una pregunta amb una sola resposta

4. Feu el mateix que a la primera prova (3 respostes per temperatura, amb `/clear` entre cadascuna), però només amb les temperatures 0 i 1.5 i amb aquest altre prompt. Comenceu per la temperatura 0: torneu-la a fixar amb `/set parameter temperature 0`, perquè ara la teniu a 1.5. Anoteu les respostes a la **taula 2**, encara que sembli que sempre sortirà el mateix: és justament el que voleu comprovar:

   ```
   Quina és la capital de França? Respon només amb el nom.
   ```

**Taula 2: la capital de França**

| Temperatura | Resposta 1 | Resposta 2 | Resposta 3 |
| :- | :- | :- | :- |
| 0 |París |París |París |
| 1.5 |París |París |París |

## Preguntes

1. Mireu la taula 1. Les tres respostes amb temperatura 0 són iguals? Per què? Compteu les lletres de la paraula: en té més de 10? Que sempre surti la mateixa paraula vol dir que sigui correcta?

   **Resposta:** Sí, amb temperatura 0 el model ha respost Estratègia en els tres intents. Amb aquesta temperatura tria el token més probable a cada pas i, com que he repetit la mateixa pregunta amb el context buit, ha donat la mateixa resposta. Estratègia té exactament 10 lletres i l’enunciat en demana més de 10. Per tant, que una resposta es repeteixi no garanteix que sigui correcta.

2. Què passa quan pugeu la temperatura? Surten paraules diferents? N'hi ha alguna que no tingui més de 10 lletres o que no sembli una paraula real?

   **Resposta:** En pujar la temperatura, he obtingut més varietat. Amb temperatura 0.8 han sortit tres paraules diferents, tot i que Estratègia ja havia aparegut amb temperatura 0. Amb temperatura 1.5 també han sortit tres respostes diferents. Algunes compleixen la condició, com Responsabilitat i Experimentació. En canvi, Eteropea només té 8 lletres i tampoc em sembla una paraula habitual en català

3. Mireu la taula 2. Les respostes sobre la capital canvien tant com les de la paraula quan puja la temperatura? Per què creieu que la temperatura hi té tan poc efecte? (Pista: quantes respostes correctes té cada pregunta? La temperatura només dona varietat quan el model dubta entre diverses opcions.)

   **Resposta:** No, les respostes sobre la capital han variat menys. El model ha respost París en els sis intents, tant amb temperatura 0 com amb 1.5. Crec que passa perquè França té una única capital i París és, de llarg, la resposta més probable. En canvi, hi ha moltes paraules catalanes de més de 10 lletres, de manera que el model té més opcions per triar

4. Amb les vostres paraules: què fa el paràmetre `temperature`?

   **Resposta:** La temperatura controla com tria el model el següent fragment de text. Amb temperatura 0 escull el més probable. Quan pujo la temperatura, augmenta la possibilitat que en triï un de menys probable. Això pot donar més varietat, però no obliga el model a canviar de resposta, com he vist amb París

