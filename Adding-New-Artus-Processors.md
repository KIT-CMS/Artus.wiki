1. Create the processor source files (have a look at existing producers/filters and create your own by copypaste+edit)
2. To enable Artus to create an instance of the new processor, add an entry in the factory (e.g. in `KappaAnalysis/src/KappaFactory.cc`)
3. If your producer has to be configurable, add the respective config tags in the settings file, e.g. in `KappaAnalysis/interface/KappaSettings.h`
4. Do not forget to add the producer (and its config tags) to your configuration (JSON-file) in order for it to be executed
