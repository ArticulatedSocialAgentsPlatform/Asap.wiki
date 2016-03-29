AsapRealizer uses the Behavior Markup Language (BML) for the specification and synchronization of multi-modal behavior. 

## Content

- [Core BML Support]()

--

### Core BML Support

Currently no BML Realizer, including AsapRealizer, fully supports the core [BML 1.0](http://www.mindmakers.org/projects/bml-1-0/wiki) specification, but we are working towards a fully support.

| BML Behavior/functionality | Support | Implementation |	
|---|:---:|---|
| &lt;locomotion&gt; | Not implemented | - |
| &lt;posture&gt; | Not implemented | - |
| &lt;postureShift&gt; | Implemented | physical controller, static pose, or custom pose  |
| &lt;gesture&gt; | Implemented | Can make use of procedural animation or mocap. |
| &lt;pointing&gt; | Implemented | Custom pointing controller. |
| &lt;speech&gt; | Fully supported | Speech can be generated through any Microsoft Speech API compliant TTS system, through [MaryTTS](http://mary.dfki.de/) or using a custom system that renders the speech as scrolling text. |
| &lt;head&gt; | Implemented | procedural animation or mocap |
| &lt;headDirectionShift&gt; | Not implemented  | - |
| &lt;face&gt; | Not implemented | - |
| &lt;faceShift&gt; | Not implemented  | - |
| &lt;faceFacs&gt; | Implemented | Converts AUs to MPEG-4. |
| &lt;faceLexeme&gt; | Implemented | Use the facebinding to set up the mapping from lexemes to our various face units (MPEG4, Morphs, Coordinate on Plutchiks emotion model). |
| &lt;gaze&gt; | Implemented influences: WAIST, SHOULDER, NECK, EYES | Biologically motivated gaze model. |
| &lt;gazeShift&gt; | Not implemented | - |
| &lt;wait&gt; | Implemented | Wait is implemented as a simple no-op behavior. |
| &lt;constraint&gt;| &lt;synchronize&gt; is implemented, &lt;before&gt; and &lt;after&gt; are not |  |
| &lt;required&gt; | Not implemented | - |

### BML Asap

With the BMLA extension, short for BML Asap, a behavior realizer is able to incrementally construct ongoing behavior plans and enables on the fly behavior adaption and interruption. 

The namespace for BMLA is `http://www.asap-project.org/bmla`.

- **&lt;bmla:activate&gt;** - activates a preplanned block

  |Attribute|Type|Use|Description|
  |:---:|:---:|:---:|:---:|
  |target|string|required|ID of the target block to activate|

  |Sync attribute|description|
  |:---:|:---:|
  |start| time of activation |

  ```&lt;bmla:activate xmlns:bmla="http://www.asap-project.org/bmla" id="a1" target="bml1"/&gt;```

- **&lt;bmla:interrupt&gt;** - interrupts a BML block

  |Attribute|Type|Use|Description|
  |:---:|:---:|:---:|:---:|
  |target|string|required|ID of the target block to be interrupted|
  |include|comma separated list of strings|optional|set of behaviors in BML block to be interrupted. Default: all|
  |exclude|comma separated list of strings|optional|set of behaviors in BML block not to be interrupted. Default: none|

  |Sync attribute|description|
  |:---:|:---:|
  |start| time of interruption |

  - **default:**

    ```&lt;bmla:interrupt xmlns:bmla="http://www.asap-project.org/bmla" id="i1" target="bml1" start="shake1:stroke" exclude="speech1,gesture1"/&gt;```

    _Interrupts all behaviors in block bml1, except of bml1:speech and bml1:gesture1_

  - **shortened interruption:**
    
    This shortened interruption removes a selected set of BML blocks from the multimodal behavior plan before scheduling the content of the BML block it is in, e.g.:

    ```
    &lt;bml id="bmlNew" xmlns:bmla="http://www.asap-project.org/bmla" bmla:interrupt="bml1,bml2,...,bmln"&gt;
    bmlNew content
    &lt;bml/&gt;
    ```
    This is short for:
    
    1. Send a BML block to the realizer that interrupts bml1, ..., bmln:
      ```
      &lt;bml id="bmlInterrupt" xmlns:bmla="http://www.asap-project.org/bmla"&gt;
      &lt;bmla:interrupt id="interrupt1" target="bml1"&gt
      &lt;bmla:interrupt id="interrupt2" target="bml2"&gt
      ...
      &lt;bmla:interrupt id="interruptn" target="bmln"&gt
      &lt;bml/&gt;
      ```
  
    2. Wait for block end feedback of bmlInterrupt (to make sure all selected bml blocks are removed from the multimodal behavior plan).
  
    3. Send new BML block:
      ```
      &lt;bml id="bmlNew"&gt;
      bmlNew content
      &lt;bml/&gt;
      ```

- **&lt;bmla:parametervaluechange&gt;** - modifies parameters of an ongoing BML block
  
  |Attribute|Type|Use|Description|
  |:---:|:---:|:---:|:---:|
  |target|string|required|ID of the target block to be interrupted|
  |paramId|string|required|ID of the targeted parameter|

  |Sync attribute|description|
  |:---:|:---:|
  |start| time of change |
  |end| end of change|