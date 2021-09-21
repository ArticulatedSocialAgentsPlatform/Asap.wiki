In config file:
```
<AsapVirtualHuman ...>
<Loader id="eventengine" loader="asap.ipaacaeventengine.loader.IpaacaEventEngineLoader"/>
</AsapVirtualHuman>
```

Example:
```
<bml id="bml1" xmlns="http://www.bml-initiative.org/bml/bml-1.0" xmlns:ipaaca="http://asap-project.org/ipaacaevent">  
  <head id="nod1" lexeme="NOD"/>
  <ipaaca:ipaacaevent  id="e1" start="nod1:end">
    <message category="cat1">
      <payload>
        <item key="key1" value="value1"/>
        <item key="key2" value="value2"/>
      </payload>
    </message>
  </ipaaca:ipaacaevent>
</bml>
```