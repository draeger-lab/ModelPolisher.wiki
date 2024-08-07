# ModelPolisher 
**Annotating Systems Biology Models**

<img align="right" src="https://github.com/draeger-lab/ModelPolisher/blob/2.1/public/img/ModelPolisherIcon.png" width="64"/>

[![License (MIT)](https://img.shields.io/badge/license-MIT-blue.svg?style=plastic)](http://opensource.org/licenses/MIT)

ModelPolisher is a simple single-purpose automated curation tool for SBML models.

This Wiki details what ModelPolisher actually does to a model.
The only technical aspect is an explanation of the [[Parameters|Parameters]].

See the [ModelPolisher README](https://github.com/draeger-lab/ModelPolisher) for information on how to use ModelPolisher, 
or the [Python client API README](https://github.com/draeger-lab/MPClient) for information on how to use Client.

ModelPolisher conceptually performs three different tasks:

- [[Fixing Invalid SBML|Fixing Invalid SBML]]
- [[Polishing|Polishing]]
- [[Annotation|Annotation]]

Currently supported versions of the SBML standard are:

- Version 3 Level 1
  - FBC Version 2
