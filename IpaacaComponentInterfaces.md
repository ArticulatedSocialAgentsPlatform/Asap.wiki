
## List of currently provided Ipaaca component interfaces
| =interface= | =send categories= | =recv categories= | =implementations= |
| --- | --- | --- | --- |
| Animatable | jointDataConfigRequest | jointDataConfigReply,jointData | billie ogre environment, hmi.ipaacarenderenvironment |
| Animation Provider | jointDataConfigReply, jointData | jointDataConfigRequest | Ace, AsapRealizer (through an asap.ipaacaembodiments.IpaacaEmbodiment, setup with IpaacaEmbodimentLoader) |
| BML Realizer | bmlfeedback | bml | AsapRealizer (with IpaacaToBMLRealizerAdapterLoader) |
| BML Provider (the part of the behavior planner that communicates with a realizer) | bml | bmlfeedback | BMLRealizerToIpaacaAdapter (used in e.g. asap.realizerdemo.AsapRealizerPortToIpaacaDemo) |
| TTS Provider | maryttsreply | maryttsrequest | ceretts, marytts |
| TTS User | maryttsrequest | maryttsreply | ACE, AsapSpeechEngine using asap.tts.ipaaca.IpaacaTTSGenerator |
| Scene | sceneinfo | - | billie ogre environment |
| WorldObjectManager | - | sceneinfo | TODO |

## List of currently provided categories and payloads
### jointDataConfigRequest
A jointDataConfigRequests provides an Animation Provider information about the animation properties of an Animatable.

| =payload= | =payload format= |
| --- | --- |
| morphs | list of available morph targets, separated by comma |
| joints | list of joint names, separated by comma |
| joint_parents | list of parent names for each joint, separated by comma, no parent is annotated as "-" |
| joint_translations | comma separated list of joint translations, local to their parent, each translation contains 3 floats separated by space |
| joint_rotations | comma separated list of joint rotations, local to their parent, each rotation contains 4 floats separated by space. The 4 floats represent the rotation quaternion in w x y z order |

### jointDataConfigReply
Provides an Animatable with information about the joints and morphs that are to be animated.

| =payload= | =payload format= |
| --- | --- |
| joints_provided | comma separated list of provided joints |
| joints_not_provided | comma separated list of not provided joints |
| morphs_provided | comma separated list of provided morph targets |
| morphs_not_provided | comma separated list of not provided morph targets |

### jointData
| =payload= | =payload format= |
| --- | --- |

||joint_data||Comma separated list of joint transformations. Each joint transformation provide 2 4x4 matrices, first a 4x4 matrix specifying the local transformation, then one specifying the global transformation. Each transformation consists of 16 floats, separated by spaces, indicating the transformation matrix in column-order (that is, the first 4 floats form the top column etc.).

| morph_data | comma separated list of integers indicating morph value in %. These morph values are for the morphs_provided in jointDataConfigReply. |
| --- | --- |

### bml
| =payload= | =payload format= |
| --- | --- |
| bml | [[1.0](http://www.mindmakers.org/projects/bml-1-0/wiki|BML)] XML string |

### bmlfeedback
| =payload= | =payload format= |
| --- | --- |
| bmlfeedback | [[1.0 feedback](http://www.mindmakers.org/projects/bml-1-0/wiki/Wiki#Feedback|BML)] string, one of predictionFeedback, blockProgress, syncPointProgress or warningFeedback |


### maryttsrequest
| =payload= | =payload format= |
| --- | --- |
| name | name of the speaking character |
| voice | name of the voice that is to be used (only valid with tts.plan and tts.justSpeak) |
| type | one of: tts.plan (generate wav file and provide timing), tts.execute (execute previously planned text provide maryttsreply with status updates), tts.justSpeak (execute, no maryttsreply), tts.cancel (stop speaking) |
| file | absolute filename for the wav file that is planned, if file starts with /. Otherwise the full filename for the generated wav file is /tmp/<name>_<file>) |
| text | text to be spoken (only valid with tts.plan and tts.justSpeak) |
| ignore_xml | remove all xml tags from text before speaking (default is true) |

In a typical usage scenario, tts is planned with tts.plan and then executed with tts.execute (using the same filename).
Message-type IUs are sent.

### maryttsreply
| =payload= | =payload format= |
| --- | --- |
| phonems | `[[(0)(0)(0)]]#[(<phoneme id>(<start time in seconds>)(<end time in seconds>)]..[(<phoneme id>(<start time in seconds>)(<end time in seconds>)];[(<phoneme id>(<start time in seconds>)(<end time in seconds>)]`, where ; indicates word boundaries |

||marks||list of spoken words and the bookmark (i.e. SSML marks) between them. For example: `<word>[(bookmark id)(bookmark time in seconds)][(bookmark id)(bookmark time in seconds)]<word><word>`

| file | file name (same as file in the corresponding request) |
| --- | --- |
| name | name, (same as file in the corresponding request) |
| state | `execution` or `done` |
| type | type (same as type in the corresponding request) |

Message-type IUs are sent.

### maryttsinfo
| =payload= | =payload format= |
| --- | --- |
| speaking | `1` if the playback thread is currently playing audio data, `0` if not |
| end_time | estimated timestamp for the end of the current playback (system time, in float seconds since epoch) |

This state information can be subscribed to by any component that needs playback / timing information from TTS.
Message-type IUs are sent.

### sceneinfo
| cmd | report=>request sceneinfo, or reporting=>provide scene info |
| --- | --- |
| data | e.g. (camera 0.12 0.12 0)(ent1 0 0 2), only if cmd is reporting |

Object positions are of the form 
```
(object xpos ypos zpos)
```
where xpos ypos zpos is the position of the center of the object in world coordinates.
