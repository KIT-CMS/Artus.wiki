An overview of the Artus framework is given in the publication [arXiv:1511.00852 [hep-ex]](http://arxiv.org/abs/1511.00852).

***

<img src="figures/artus_structure.png" alt="figures/artus_structure.png" width="100%"/>

Structure of an Artus analysis. The input is read by an event provider. Within the pipelines the event content is analyzed by the processors. Consumers in local pipelines write results to a common output. All parts of the analysis are configurable.

***

<img src="figures/artus_pipeline.png" alt="figures/artus_pipeline.png" width="100%"/>

Organization of processors in a pipeline. Producers and filters are run before the consumers. All processors can access the pipeline settings, the event content and the product. Only producers have write access to the product. Consumers can write results to the output file.

***