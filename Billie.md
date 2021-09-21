# The Billie virtual character
[[Image(montage_small.png)]][[BR]]
Billie is rendered in the OgreRenderEnvironment, check that link for setting up the environment (e.g. camera position).
## Facial Expressions
### Available faceLexemes
Lexicalized facial expressions, can be used as
```
<bml xmlns="http://www.bml-initiative.org/bml/bml-1.0" id="bml1">
 <faceLexeme id="f1" lexeme="lexemeName"/>
</bml>
```
with lexemeName the name of the lexeme. See http://www.mindmakers.org/projects/bml-1-0/wiki#ltfaceLexemegt for the full syntax of faceLexeme.


By default, the following lexemes are available:[[BR]]
smilemouth[[BR]]
smile[[BR]]
evil[[BR]]
lipsupright[[BR]]
lipsupleft[[BR]]
blink[[BR]]
BLINK[[BR]]
wink[[BR]]
mandiblefront[[BR]]
mandibleopen[[BR]]
lipsopen[[BR]]
mouthopen[[BR]]
winkleft[[BR]]
winkright[[BR]]
browleft[[BR]]
browright[[BR]]
brows[[BR]]
liptipright[[BR]]
liptipleft[[BR]]
lipsdownleft[[BR]]
lipsdownright[[BR]]
chindown[[BR]]
lipsup[[BR]]
cheekright[[BR]]
cheekleft[[BR]]

viseme_a[[BR]]
viseme_e[[BR]]
viseme_o[[BR]]
viseme_u[[BR]]
viseme_l[[BR]]
viseme_wooq[[BR]]
viseme_mbp[[BR]]
viseme_fv[[BR]]
viseme_th[[BR]]
viseme_dgknrsy[[BR]]
### Available faceFacs
faceFacs provide control of the face through Action Units from the [[Action Coding Scheme](http://en.wikipedia.org/wiki/Facial_Action_Coding_System|Facial)].
Example:
```
<bml xmlns="http://www.bml-initiative.org/bml/bml-1.0" xmlns:ext="http://www.bml-initiative.org/bml/coreextensions-1.0" id="bml1">
  <ext:faceFacs id="behavior1" au="1" side="BOTH"/>
</bml>
```
See http://www.mindmakers.org/projects/bml-1-0/wiki#ltfaceFacsgt-Core-Extension for full syntax. 

For Billie, the following facs are implemented:[[BR]]
1 (Inner Brow Raiser)[[BR]]
25 (Lips Part)[[BR]]
## Gesture
### Available head gestures
Lexicalized gestures, can be used as 
```
<bml xmlns="http://www.bml-initiative.org/bml/bml-1.0" id="bml1">
  <head id="behavior1" lexeme="lexemeName"/>
</bml>
```
with lexemeName the name of the lexeme. See http://www.mindmakers.org/projects/bml-1-0/wiki#ltheadgt for the full syntax of head. 

Billie can make use of the following gesture lexemes:[[BR]]
NOD[[BR]]
SHAKE[[BR]]
TILT[[BR]]
UP_RIGHT[[BR]]
UP_LEFT[[BR]]
UP[[BR]]
DOWN[[BR]]
LEFT[[BR]]
RIGHT[[BR]]
DOWN_LEFT[[BR]]
DOWN_RIGHT[[BR]]
FRONT[[BR]]
### Available arm gestures
Lexicalized gestures, can be used as
```
<bml xmlns="http://www.bml-initiative.org/bml/bml-1.0" id="bml1">
  <gesture id="g1" lexeme="lexemeName"/>
</bml>
```
with lexemeName the name of the lexeme. See http://www.mindmakers.org/projects/bml-1-0/wiki#ltgesturegt for the full syntax of gesture.

Billie can make use of the following gesture lexemes:[[BR]]
wave[[BR]]
BEAT[[BR]]
CONDUIT[[BR]]
greta_beat1[[BR]]
greta_beat2[[BR]]
greta_beat3[[BR]]
greta_beat4[[BR]]
greta_refuse[[BR]]
greta_one[[BR]]
greta_deictic_self[[BR]]

