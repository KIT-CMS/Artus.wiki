# Processor Modules

Processors (Producers, Filters or Consumers) are C++ classes that are derived from the base classes in the Artus Core:
- [ProducerBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ProducerBase.h#L66-L83)
- [FilterBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/FilterBase.h#L64-L91)
- [ConsumerBase](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ConsumerBase.h#L87-L132)

These classes are templated (`TTypes`). These type defines the actual event, product and settings classes the modules are supposed to work on. Such a type is a key characteristic of a specialised analysis. See [Creating a Specialised Artus Analysis](https://github.com/artus-analysis/Artus/wiki/Creating-a-Specialised-Artus-Analysis) for more information.

The base classes are abstract. Some functions need to be implemented in the derived classes in order to be able to create instances of these types. It is always recommended to call the upper class functions at the beginning of the lower class function in case this implementation exists.

## Common functions to be implemented

### Unique processor name

- [`virtual std::string <Producer>::GetProducerId() const`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ProducerBase.h#L38)
- [`virtual std::string <Filter>::GetFilterId() const`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/FilterBase.h#L35)
- [`virtual std::string <Consumer>::GetConsumerId() const`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ConsumerBase.h#L44)

These functions return a unique name of the processor as a `std::string`.

### Initialisation

The initialisation of the processors can depend on settings defined in the Artus configuration. Therefore it is not possible to fully initialise the processors in the constructor functions but special init functions are provided. They only need to be overwritten in case something needs to be initialised depending on the settings.
- [`virtual void <Producer>::Init(setting_type const& settings)`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ProducerBase.h#L78-L80)
- [`virtual void <Filter>::Init(setting_type const& settings)`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/FilterBase.h#L76-L79)
- [`virtual void <Consumer>::Init(setting_type const& settings)`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ConsumerBase.h#L98-L100)

## Special processors tasks to be implemented

### Producers

The task of producers is to add or modify quantities (members) of the product class. This task is implemented in the `Produce` function.
- [`virtual void <Producer>::Produce(event_type const& event, product_type& product, setting_type const& settings) const`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ProducerBase.h#L82-L83)

Only the product parameter is therefore passed as a non-const reference, whereas the event and the settings can only be read but not changed. (The event is only meant to be changed by the `EventProvider` and the settings are read in once a the beginning of the program.) The `Produce` functions cannot modify members of the producer class itself. In rare cases where this is needed, these members have to be defined as `mutable`.

### Filters

The task of filters is to disgard events from being processed and thus making selections. This task is implemented in the `DoesEventPass` function.
- [`virtual bool <Filter>::DoesEventPass(event_type const& event, product_type const& product, setting_type const& settings) const`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/FilterBase.h#L82-L87)

As this function is only meant to make selections, neither the filter instance itself nor members of the event, product and settings objects can be changed. The result of the filter decision is tracked by Artus and can later be used by the consumers.

### Consumers

The task of consumers is to write out calculations to the (ROOT) output file. This task is implemented in `ProcessEvent` functions.
- [`virtual void <Consumer>::ProcessFilteredEvent(event_type const& event, product_type const& product, setting_type const& settings)`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ConsumerBase.h#L105-L108)
- [`virtual void <Consumer>::ProcessEvent(event_type const& event, product_type const& product, setting_type const& settings, FilterResult & result)`](https://github.com/artus-analysis/Artus/blob/master/Core/interface/ConsumerBase.h#L117-L121)

The first function is called only for events that survive all filters whereas the second function is called for all events. In the latter version, the result of all filters is passed as an argument to be evaluated in this function. In usual cases it only makes sense to implement one of these two functions in a single consumer.


1. Create the processor source files (have a look at existing producers/filters and create your own by copypaste+edit)
2. To enable Artus to create an instance of the new processor, add an entry in the factory (e.g. in `KappaAnalysis/src/KappaFactory.cc`)
3. If your producer has to be configurable, add the respective config tags in the settings file, e.g. in `KappaAnalysis/interface/KappaSettings.h`
4. Do not forget to add the producer (and its config tags) to your configuration (JSON-file) in order for it to be executed
