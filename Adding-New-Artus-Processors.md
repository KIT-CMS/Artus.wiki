# Processor Modules

Processors (Producers, Filters or Consumers) are C++ classes that are derived from the base classes in the Artus Core:
- [ProducerBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ProducerBase.h#L66-L83)
- [FilterBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/FilterBase.h#L64-L91)
- [ConsumerBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ConsumerBase.h#L87-L132)

These classes are templated (`TTypes`). These type defines the actual event, product and settings classes the modules are supposed to work on. Such a type is a key characteristic of a specialised analysis. See [Creating a Specialised Artus Analysis](https://github.com/artus-analysis/Artus/wiki/Creating-a-Specialised-Artus-Analysis) for more information.

The base classes are abstract. Some functions need to be implemented in the derived classes in order to be able to create instances of these types.

## Common functions to be implemented

### Unique processor name

- [`virtual std::string <Producer>::GetProducerId() const`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ProducerBase.h#L38)
- [virtual std::string <Filter>::GetFilterId() const](https://github.com/artus-analysis/Artus/blob/master/Core/interface/FilterBase.h#L35)
- [virtual std::string <Consumer>::GetConsumerId() const](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ConsumerBase.h#L44)

These functions return a unique name of the processor as a `std::string`.

### Initialisation



1. Create the processor source files (have a look at existing producers/filters and create your own by copypaste+edit)
2. To enable Artus to create an instance of the new processor, add an entry in the factory (e.g. in `KappaAnalysis/src/KappaFactory.cc`)
3. If your producer has to be configurable, add the respective config tags in the settings file, e.g. in `KappaAnalysis/interface/KappaSettings.h`
4. Do not forget to add the producer (and its config tags) to your configuration (JSON-file) in order for it to be executed
