An overview of the Artus framework is given in the publication [arXiv:1511.00852 [hep-ex]](http://arxiv.org/abs/1511.00852).

***

![figures/artus_structure.png](figures/artus_structure.png)

Structure of an Artus analysis. The input is read by an event provider. Within the pipelines the event content is analyzed by the processors. Consumers in local pipelines write results to a common output. All parts of the analysis are configurable.

***

![figures/artus_pipeline.png](figures/artus_pipeline.png)

Organization of processors in a pipeline. Producers and filters are run before the consumers. All processors can access the pipeline settings, the event content and the product. Only producers have write access to the product. Consumers can write results to the output file.

***

# Introduction

Artus is a framework for event-based data processing and analysis. It is written in C++ and uses python/json
as configuration language. It can be build inside of a CMSSW environment using the scram tool or standalone 
with cmake. 

It accepts chunked data as input from **Provider** classes, processes and filters it with **Filters** and 
**Producers** which are grouped in **Pipelines** and hands them to **Consumers**, which are also part of a **Pipeline**.

As you might already have guessed, the Artus framework consist of various components, which are grouped
and connected together to form the overall event processing workflow. Some components need to be implemented
by the user for the specific use-case, others are general and can be used as-is.

Here is a list of the main components and their description:

- **Event Provider**

	Load the event data from a source ( file / network ) and hand the data contained in a c++ class to other
	components for further processing.
	Bases classes for loading from ROOT files ( Provider/interface/RootEventProvider.h ) and Kappa files 
	( Provider/interface/KappaEventProvider.h ) exist and can be used to customize for a specific analysis.
  
- **Pipeline**

	A pipeline groups various filter settings and a specific set of consumers together. Only events which passed
	all filters of a pipeline will also be handed to the consumer of the pipeline and, in turn show up in a histogram
	etc.
	A default Pipeline is provided and normally there is no customization needed.
  
- **Pipeline Runner**

	A pipeline runner holds a set of pipelines and their configuration and passes all events provided by the event
	provider to the pipeline. A default pipeline runner is provided and normally there is customization needed.

- **Global and Local Producer**

	If you want to enrich the loaded event with addiotional information, you can do so with producers. 
	Producers can either be executed once per event ( global producer ) or for each pipeline individually ( local
	producer ).

- **Global and Local Filter**

	In some cases, certain events should not show up in the final event collection. You can define your own filters
	to drop events at any time during the processing. As with producers, you can define filters which run once per 
	event ( global filter ) and filter which run for every pipeline ( local filter ). 
	Global filters are also useful to drop unwanted events early on from the processing chain to save processing time.
	The outcome of the filter producer for events is stored in FilterResult class. The information in this class can 
	later be used for easy cut flow information plots.

- **Consumer**

	Consumers can only be part of a pipeline and they are only executed once all filters and producers have been run. 
	They generate the output of the pipeline. This can either be histograms or other type of plots on a liste of n-tuples.

# Typical Artus processing chain

The following schemactic visualize the control flow in an easy artus setup. The event provider
loads data from disc and hands them to the first producer, Json producer. This one checks in the 
Json file whether the event was taken during valid detector timeframe and stores its result. 
The JsonFilter, depending on the outcome of JsonProducer, either drops the event or continues
processing.
The correction producer applies the jet energy correction for all jets in the event and continues.

Now the local processing for the three configured pipelines commences. Two of these pipelines have 
filters to only accept events with a certain pt region. Every pipeline has a consumer which plots 
the transverse momentum into a histogram.

````
 [ Event Provider ]
	||
	\/
 [ JsonProducer (global) ] 
        ||
        \/
 [ JsonFilter (global) ]
        ||
        \/
 [ CorrectionProducer (global) ]
	    ||
	    ||==============================||==============================||
        ||				                ||				                ||
        \/			                	\/				                \/
   < Pipeline High Pt >		  < Pipeline Low Pt >		    < Pipeline All Pt >
        ||                              ||                              ||
        \/                              \/                              \/
 [ FilterHighPt (local] ]   [ FilterHighPt (local) ]   [ ConsumerPlotPt (local) ]
        ||                              ||
        \/                              \/
   [ ConsumerPlotPt ]		   [ ConsumerPlotPt ]
````

