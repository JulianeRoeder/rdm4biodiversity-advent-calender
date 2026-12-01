# 2. The FAIR Principles

What is this lesson about?

- Define the four FAIR principles: Findable, Accessible, Interoperable, Reusable
- Explain how FAIR principles enhance data reuse and scientific impact
- Apply FAIR principles to biodiversity data

## The FAIR principles

The **FAIR Principles—Findable, Accessible, Interoperable, and Reusable**—are foundational guidelines for effective research data management. 

Developed in 2016 by a group of scientists and data experts, these principles aim to make research data more useful and valuable over time ([Wilkinson et al. 2016](https://doi.org/10.1038/sdata.2016.18)).

For biodiversity data, which often comes from diverse sources and formats, FAIRness is essential for integration and long-term use.

**"Findable"** means data should have a **persistent identifier** (like a DOI) and **rich metadata** to help researchers locate it. 

**"Accessible"** means data should be **retrievable via standardized protocols**, even if access is restricted. 

**"Interoperable"** ensures data can be combined with other datasets using **common vocabularies and standards**. A special challenge for biodiversity data is the integration of taxonomic data from different sources.

**"Reusable"** requires clear **licensing, provenance information, and sufficient metadata** to understand the **data’s context and quality**.

In biodiversity research, applying FAIR principles allows scientists to combine species occurrence data from different sources, integrate genetic data with ecological observations, and support large-scale conservation assessments.

> For example, the **[Global Biodiversity Information Facility (GBIF)](https://www.gbif.org) aggregates global biodiversity data** from scientific collections, research projects, and citizen science, including movement and camera-trap data, as well as metabarcoding data.

By designing data collection and documentation with FAIR in mind, researchers ensure their work **contributes to the broader scientific community** and **supports evidence-based policy decisions**. 

> For example, the reports of the **[Intergovernmental Science-Policy Platform on Biodiversity and Ecosystem Services (IPBES)](https://www.ipbes.net/)** rely on high-quality, fine-grained, large-scale data to assess biodiversity and ecosystem services at temporal and spatial scales that are relevant for decicion makers.

---

Wilkinson, M. D., Dumontier, M., Aalbersberg, Ij. J., Appleton, G., Axton, M., Baak, A., Blomberg, N., Boiten, J.-W., da Silva Santos, L. B., Bourne, P. E., Bouwman, J., Brookes, A. J., Clark, T., Crosas, M., Dillo, I., Dumon, O., Edmunds, S., Evelo, C. T., Finkers, R., … Mons, B. (2016). The FAIR Guiding Principles for scientific data management and stewardship. Scientific Data, 3(1), 160018. https://doi.org/10.1038/sdata.2016.18

## What is FAIR biodiversity data?

**First**, have a look at the **FAIR principles** in detail. You can find them in [Box 2 of Wilkinson et al. (2016)](https://www.nature.com/articles/sdata201618#Sec6).

**Then** have a look at this **data set**:

Friedrichs-Manthey M, Freyhof J, Rach B (2026). Harmonised freshwater fish occurrence and abundance data for 12 federal states in Germany. Version 1.12. Leibniz Institute for the Analysis of Biodiversity Change (LIB). Occurrence dataset https://doi.org/10.15468/c75fky

**Can you find at least one aspect for each of the four FAIR principles in the metadata of this data set?**

<details> <summary>Solution</summary>

This data set conforms to all FAIR principles.

**Findable**
*  **F1** (meta)data are assigned a globally unique and persistent identifier 
  * Yes - DOI: 10.15468/c75fky
*  **F2** data are described with rich metadata (defined by R1)
  * Yes - Comprehensive metadata covering all aspects of the dataset 
*  **F3** metadata clearly and explicitly include the identifier of the data it describes
  * Yes - DOI explicitly included in metadata 
*  **F4** (meta)data are registered or indexed in a searchable resource
  * Yes - Registered in GBIF, searchable resource 

**Accessible**
*  **A1** (meta)data are retrievable by their identifier using a standardized communications protocol
  * Yes - Accessible via DOI and GBIF portal 
*  **A1.1** the protocol is open, free, and universally implementable  
  * Yes - Uses open, free, universal HTTP/HTTPS protocol 
*  **A1.2** the protocol allows for an authentication and authorization procedure, where necessary
  * Yes - Protocol supports authentication when needed 
*  **A2** metadata are accessible, even when the data are no longer available 
  * Yes - Metadata accessible even if data unavailable 

**Interoperable**
*  **I1** (meta)data use a formal, accessible, shared, and broadly applicable language for knowledge representation  
  * Yes - Uses Darwin Core and EML standards 
*  **I2** (meta)data use vocabularies that follow FAIR principles 
  * Yes - Uses standardized vocabularies 
*  **I3** (meta)data include qualified references to other (meta)data 
  * Yes - References to original data providers and directives 

**Reusable**
*  **R1** meta(data) are richly described with a plurality of accurate and relevant attributes 
  * Yes - Comprehensive attributes and details 
*  **R1.1** (meta)data are released with a clear and accessible data usage license 
  * Yes - CC BY 4.0 license 
*  **R1.2** (meta)data are associated with detailed provenance
  * Yes - Full provenance information 
*  **R1.3** (meta)data meet domain-relevant community standards 
  * Yes - Darwin Core and EML 
</details>

## Quiz

Which of the following is NOT a FAIR principle?  

<!-- data-randomize -->
   - [[ ]] Findable  
   - [[ ]] Accessible  
   - [[X]] Analyzable  
   - [[ ]] Reusable  
   ***
   "Analyzable" is not a FAIR principle. The four principles are Findable, Accessible, Interoperable, and Reusable.
   ***

Why is interoperability important in biodiversity research?  

<!-- data-randomize -->
   - [[ ]] It ensures data is stored in a single format  
   - [[X]] It allows data from different sources to be combined and compared  
   - [[ ]] It facilitates data processing in different programming languages  
   - [[X]] It supports global syntheses of biodiversity and ecosystem data to inform evidence-based policy-decisions  
   ***
   Interoperability enables data integration across studies, species, and regions, which is essential for global biodiversity assessments and research.
   ***

What is a key requirement for making data "Findable"?  

<!-- data-randomize -->
   - [[ ]] Data must be stored online  
   - [[X]] Data must have a persistent identifier (e.g., DOI)  
   - [[ ]] Data must be published in a journal  
   - [[ ]] Data must have a license  
   ***
   A persistent identifier (like a DOI) ensures data can be reliably located over time.
   ***

## Resources

**Where can I find more information about the FAIR principles?**

The GO FAIR foundation provides [detailed interpretations and examples for each of the FAIR principles](https://www.gofair.foundation/fair-principles).

**Do you want to know how FAIR your own data is?**

* The [FAIR Data Self-Assessment Tool](https://ardc.edu.au/resource/fair-data-self-assessment-tool/) by the Australian Research Data Commons (ARDC) helps you assess the FAIRness of your data with 12 questions.
* [F-UJI](https://www.f-uji.net/) is a web service to programmatically assess FAIRness of research data objects at the dataset level based on the FAIRsFAIR Data Object Assessment Metrics. The tool uses a DOI or URL to retrieve and analyze your data set's metadata.

**Curious about good research data management?**

Visit the NFDI4Biodiversity website [www.nfdi4biodiversity.org](https://www.nfdi4biodiversity.org)!
