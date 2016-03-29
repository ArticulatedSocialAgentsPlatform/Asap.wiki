AsapRealizer uses the Behavior Markup Language (BML) for the specification and synchronization of multi-modal behavior. 

## Content

- [Core BML Support]()

---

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