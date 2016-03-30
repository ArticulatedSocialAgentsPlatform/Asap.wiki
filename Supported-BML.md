AsapRealizer uses the Behavior Markup Language (BML) for the specification and synchronization of multi-modal behavior. 

## Content

- [Core BML Support](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#core-bml-support-)
- [BML Asap](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#bml-asap-)
  - [Behavior elements](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#behavior-elements-)
    - [`<bmla:activate>`](#activate_bev) - activates a preplanned BML block
    - [`<bmla:interrupt>`](#interrupt_bev) - interrupts a specified BML block
    - [`<bmla:parametervaluechange>`](#parachange_bev) - modifies parameters of a BML block
  - [Attributes for BML](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#attributes-for-bml-)
    - [`bmla:preplan`](#preplan_attr) - preplans a specified BML block
    - [`bmla:onStart`](#onStart_attr) - activates a preplanned BML block
    - [`bmla:interrupt`](#interrupt_attr) - interrupts a set of BML blocks
    - [Chunking](#chunking_attr) - chunks a BML block before or after another one
      - `bmla:chunkAfter`
      - `bmla:chunkBefore`
    - [Appending and Prepending](#app_prep_attr) - adds a BML block before or after another one
      - `bmla:appendAfter`
      - `bmla:prependBefore`

---

## Core BML Support [^](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#content)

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

---

## BML Asap [^](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#content)

With the BMLA extension, short for BML Asap, a behavior realizer is able to incrementally construct ongoing behavior plans and enables on the fly behavior adaption and interruption. 

The namespace for BMLA is `http://www.asap-project.org/bmla`.

### Behavior elements [^](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#content)

- **<a name="activate_bev"></a>&lt;bmla:activate&gt;** - activates a preplanned block

  _See bmla:preplan for information about preplanning a BML block._

  |Attribute|Type|Use|Description|
  |:---:|:---:|:---:|:---:|
  |target|string|required|ID of the target block to activate|

  |Sync attribute|description|
  |:---:|:---:|
  |start| time of activation |

  ```
  <bmla:activate xmlns:bmla="http://www.asap-project.org/bmla" id="a1" target="bml1"/>
  ```

- **<a name="interrupt_bev"></a>&lt;bmla:interrupt&gt;** - interrupts a BML block

  |Attribute|Type|Use|Description|
  |:---:|:---:|:---:|:---:|
  |target|string|required|ID of the target block to be interrupted|
  |include|comma separated list of strings|optional|set of behaviors in BML block to be interrupted. Default: all|
  |exclude|comma separated list of strings|optional|set of behaviors in BML block not to be interrupted. Default: none|

  |Sync attribute|description|
  |:---:|:---:|
  |start| time of interruption |

  ```
  <bmla:interrupt xmlns:bmla="http://www.asap-project.org/bmla" id="i1" target="bml1" start="shake1:stroke" exclude="speech1,gesture1"/>
  ```

  _Interrupts all behaviors in block bml1, except of bml1:speech and bml1:gesture1_  

- **<a name="parachange_bev"></a>&lt;bmla:parametervaluechange&gt;** - modifies parameters of an ongoing BML block
  
  It sets the parameter value on the target behavior according to the trajectory, in such a way that the targetValue is reached at the end of the behavior. The parameter should remain at this value after it is finished (unless a new parametervaluechange behavior overwrites it).

  |Attribute|Type|Use|Description|
  |:---:|:---:|:---:|:---:|
  |target|string|required|ID of the target block to be interrupted|
  |paramId|string|required|ID of the targeted parameter|

  |Sync attribute|description|
  |:---:|:---:|
  |start| time of change |
  |end| end of change|

  As an example, change the volume of `bml1:speech1` within one time interval:
 
  ```
  <bmla:parametervaluechange xmlns:bmla="http://www.asap-project.org/bmla" id="p1" target="bml1:speech1" 
      paramId="volume" start="bml1:speech1:sync1" end="bml1:speech1:sync1+1">
    <bmla:trajectory type="linear" targetValue="90"/>
  </bmla:parametervaluechange>
  ```

  _**&lt;bmla:trajectory&gt;** - specifies the trajectory and value of the paramenter being changed._

  |*Attribute*|*Type*|*Use*|*Description*|
  |:---:|:---:|:---:|:---:|
  |*targetValue*|*float*|*required*|*target value of the parameter*|
  |*type*|*string*|*required*|*type of the trajectory (e.g. linear, instant)*|
  |*initialValue*|flaot*|*optional*|*start value of the parameter (default: current parameter value)*|

### Attributes for BML [^](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML#content)

- **<a name="preplan_attr"></a>`bmla:preplan`**

  Scheduling a BML block typically takes a non-negligible amount of time, especially if the timing of speech is to be obtained through a speech synthesis software. This is problematic for developing highly responsive virtual humans. Therefore BMLA provides a preplanning mechanism to construct a behavior plan that can be activated later on. Preplanned BML blocks need to be activated manually, using the BMLA activate behavior. The preplanned BML block is activated as soon as the activate behavior starts.

  ```
  <bml id="bml1" xmlns:bmla="http://www.asap-project.org/bmla" bmla:preplan="true">
    ... 
  </bml>
  ```

- **<a name="onStart_attr"></a>`bmla:onStart`**

  The `onStart` attribute can be used as an attribute of a BML block as a short form of the `<bmla:activate>`. Whenever a BML block that contains the `onStart` attribute is started, the selected BML blocks will be activated.

  ```
  <bml id="bmlNew" bmla:onStart="bml1,bml2,..,bmln">
    bmlNew content
  </bml>
  ```

  This is short for:
 
  ```
  <bml xmlns:bmla="http://www.asap-project.org/bmla" id="bmlActivate">
    <bmla:activate id="activate1" target="bml1"/>
    <bmla:activate id="activate2" target="bml2"/>
    ...
    <bmla:activate id="activaten" target="bmln"/>
    bmlNew content
  </bml> 
  ```

- **<a name="interrupt_attr"></a>`bmla:interrupt`**

  This shortened interruption removes a selected set of BML blocks from the multimodal behavior plan before scheduling the content of the BML block it is in, e.g.:

  ```
  <bml id="bmlNew" xmlns:bmla="http://www.asap-project.org/bmla" bmla:interrupt="bml1,bml2,...,bmln">
    bmlNew content
  </bml>
  ```
  This is short for:
    
  1. Send a BML block to the realizer that interrupts bml1, ..., bmln:
    ```
    <bml id="bmlInterrupt" xmlns:bmla="http://www.asap-project.org/bmla">
      <bmla:interrupt id="interrupt1" target="bml1"/>
      <bmla:interrupt id="interrupt2" target="bml2"/>
      ...
      <bmla:interrupt id="interruptn" target="bmln"/>
    </bml>
    ```
  
  2. Wait for block end feedback of bmlInterrupt (to make sure all selected bml blocks are removed from the multimodal behavior plan).
  
  3. Send new BML block:
    ```
    <bml id="bmlNew">
      bmlNew content
    </bml>
    ```
- **<a name="#chunking_attr"></a>Chunking**
  
  Chunking allows co-articulation between BML blocks. If a block is chunked after another one, it starts as soon as all behaviors in the previous block are either finished or in their relaxation phase. This allows the new behaviors to fluently connect to the previous block. Additional blocks can be chunked before a not-yet-started BML block. Event simultaneous usage is allowed to insert a BML block between other blocks.

  - **`bmla:chunkAfter`** - chunks a BML block after a another one

    ```
    <bml id="bml1" bmla:chunkAfter="bml2,bml3">
      ...
    </bml>
    ```

  - **`bmla:chunkBefore`** - chunks a BML block before a another one, that is not-yet-started
    
    ```
    <bml xmlns:bmla="http://www.asap-project.org/bmla" id="bml1" bmla:chunkBefore="bml2,bml3">
      ...
    </bml>
    ```

- **<a name="#app_prep_attr"></a> Appending and Prepending**
  
  A BML block can be added directly after or before another BML block. The difference to chunking is the connection between the blocks. If a block is appended to a previous one, it waits until the previous block is finished and back in the restpose before it starts. If appended before another block, the following block will wait for the appended block to be finished.

  - **`bmla:appendAfter`** - adding a BML block after another one
  
    ```
    <bml xmlns:bmla="http://www.asap-project.org/bmla" id="bml1" bmla:appendAfter="bml2,bml3">
      ...
    </bml>
    ```

  - **`bmla:prependBefore`** - adding a BML block before another one

    ```
    <bml id="bml1" bmla:prependBefore="bml2,bml3">
     ...
    </bml>
    ```