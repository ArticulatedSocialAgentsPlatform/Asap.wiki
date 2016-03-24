### Connection via Realizer Port[1]

To connect your own project with the Asap Environment you can use a Realizer Port to send BML commands directly to the BML Realizer in AsapRealizer. 

For an example have a look at any file in the `AsapExamples/src/asap/relizerdemo/` directory. There you should find in a way the following definition of the Realizer Port:

```
AsapVirtualHuman vh = ee.loadVirtualHuman("humanoid", "", spec, "AsapRealizer demo");
RealizerPort rp = vh.getRealizerPort();
```

### References
[1] Reidsma, Dennis and Welbergen, Herwin van, _Elckerlyc in practice on the integration of a BML Realizer in real applications_ (2011), in: Intelligent Technologies for Interactive Entertainment