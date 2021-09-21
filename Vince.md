# The Vince virtual character
[[Image(vince.png)]][[BR]]
Vince is rendered in the OgreRenderEnvironment, check that link for setting up the environment (e.g. camera position).
## Facial Expressions
Lexicalized facial expressions, can be used as
```
<bml xmlns="http://www.bml-initiative.org/bml/bml-1.0" id="bml1">
 <faceLexeme id="f1" lexeme="lexemeName"/>
</bml>
```
with lexemeName the name of the lexeme. See http://www.mindmakers.org/projects/bml-1-0/wiki#ltfaceLexemegt for the full syntax of faceLexeme.

By default, the following lexemes are available:[[BR]]
blink[[BR]]
BLINK[[BR]]
visordown[[BR]]
smile[[BR]]
mouthopen[[BR]]

### Available faceFacs
faceFacs provide control of the face through Action Units from the [[Action Coding Scheme](http://en.wikipedia.org/wiki/Facial_Action_Coding_System|Facial)].
Example:
```
<bml xmlns="http://www.bml-initiative.org/bml/bml-1.0" xmlns:ext="http://www.bml-initiative.org/bml/coreextensions-1.0" id="bml1">
  <ext:faceFacs id="behavior1" au="25" side="BOTH"/>
</bml>
```
See http://www.mindmakers.org/projects/bml-1-0/wiki#ltfaceFacsgt-Core-Extension for full syntax. 

For Vince, the following facs are implemented:[[BR]]
25 (Lips Part)[[BR]]

