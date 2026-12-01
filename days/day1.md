# 1. Introduction to Research Data Management (RDM)

What is this lesson about?

- Understand the importance of RDM in biodiversity research
- Recognize the challenges of managing heterogeneous biodiversity data
- Learn how RDM supports scientific discovery and conservation efforts

## Research Data Management for Biodiversity Data

**Research Data Management (RDM)** is a critical framework for ensuring that biodiversity data—ranging from DNA sequences to species observations to ecosystem properties—are properly organized, preserved, and shared.

Biodiversity data is inherently diverse, spanning multiple **formats** (images, sounds, sensor data), **sources** (field observations, lab experiments), **spatial** (from single specimen to remote-sensing data) and **temporal scales** (from fossil records to real-time monitoring). 

This heterogeneity creates significant challenges for **data integration, analysis, and long-term usability**. Without effective RDM, valuable data risks being lost, misinterpreted, or underutilized.

The **German National Research Data Infrastructure (NFDI)** and its consortium **NFDI4Biodiversity** were established to address these challenges by developing tools, standards, and best practices tailored to biodiversity research. 

RDM ensures that data remains **Findable, Accessible, Interoperable, and Reusable (FAIR)**, enabling researchers to build on previous work, replicate results, and contribute to global conservation efforts. It also supports ethical data use, particularly concerning Indigenous knowledge and sensitive species data. By implementing RDM from the outset of a project, researchers can **avoid data loss, reduce duplication of effort, and enhance the impact of their work.**

## What is your biological community?

**What is your biological community?**

- [ ] Biodiversity
- [ ] Microbiology
- [ ] Plant experiments
- [ ] Agricutural science
- [ ] Bioimaging
- [ ] Archeology or Paleontology
<script output="tasks">"@input"</script>

<script style="width: 100%">
try {
  let task = @input(`tasks`) // interpret the output="tasks"

  if(task[0]) {
    send.liascript(`## Biodiversity

Perfect! NFDI4Biodiversity provides tools, services, support and training for research data management for all kinds of biodiversity data: sequence data, occurrence data, traits, interactions, image and video data, and much more.

Visit the [NFDI4Biodiversity website](https://www.nfdi4biodiversity.org) to learn more about our offers!

`)
  } else send.clear()
} catch(e) { }
</script>


<script style="width: 100%">
try {
  let task = @input(`tasks`)

  if(task[1]) {
    send.liascript(`## Microbiology

Very good! NFDI4Microbiota provides tools, services, support and training for research data management for all kinds of microbiological data.

Visit the [NFDI4Microbiota website](https://nfdi4microbiota.de/) to learn more about their offers!

`)
  } else send.clear()
} catch(e) { }
</script>

<script style="width: 100%">
try {
  let task = @input(`tasks`)

  if(task[2]) {
    send.liascript(`## Plant experiments

Very good! DataPlant provides tools, services, support and training for research data management for plant experimental data.

Visit the [DataPlant website](https://www.nfdi4plants.org) to learn more about their offers!

`)
  } else send.clear()
} catch(e) { }
</script>

<script style="width: 100%">
try {
  let task = @input(`tasks`)

  if(task[3]) {
    send.liascript(`## Agricutural science

Very good! FAIRagro provides tools, services, support and training for research data management for agricutural research data.

Visit the [FAIRagro website](https://fairagro.net/) to learn more about their offers!

`)
  } else send.clear()
} catch(e) { }
</script>

<script style="width: 100%">
try {
  let task = @input(`tasks`)

  if(task[4]) {
    send.liascript(`## Bioimaging

Very good! NFDI4BIOIMAGE provides tools, services, support and training for research data management for bioimaging data.

Visit the [NFDI4BIOIMAGE website](https://nfdi4bioimage.de/) to learn more about their offers!

`)
  } else send.clear()
} catch(e) { }
</script>

<script style="width: 100%">
try {
  let task = @input(`tasks`)

  if(task[5]) {
    send.liascript(`## Archeology and Paleontology

Very good! NFDI4Objects provides tools, services, support and training for research data management for material objects, including acheological and paleontological objects.

Visit the [NFDI4Objects website](https://www.nfdi4objects.net/) to learn more about their offers!

`)
  } else send.clear()
} catch(e) { }
</script>

## Quiz

1. What does RDM stand for?  

<!-- data-randomize -->
   - [[ ]] Robust Data Management  
   - [[X]] Research Data Management  
   - [[ ]] Regular Data Management  
   - [[ ]] Reliable Data Management  
   ***
   RDM stands for Research Data Management. It encompasses all activities related to planning, collecting, storing, analyzing, and sharing research data.
   ***

2. Why is RDM particularly important in biodiversity research?  

<!-- data-randomize -->
   - [[ ]] Because biodiversity data is always collected in the same format  
   - [[X]] Because biodiversity data is highly heterogeneous and often non-reproducible  
   - [[X]] Because large-scale syntheses of biodiversity data - e.g. the IPBES reports - require large amounts of high-quality, interoperable data  
   - [[ ]] Because biodiversity data is always publicly available  
   ***
   Biodiversity data varies widely in format, source, and context, and many studies are non-reproducible due to unique field conditions. RDM ensures data integrity and reusability.
   ***

3. Which organization supports RDM for biodiversity data in Germany?  

<!-- data-randomize -->
   - [[ ]] SBDI  
   - [[X]] NFDI4Biodiversity  
   - [[ ]] Base4NFDI  
   - [[ ]] PNBS  
   ***
   [NFDI4Biodiversity](https://www.nfdi4biodiversity.org) is a consortium under the National Research Data Infrastructure (NFDI) that specifically supports biodiversity data management.

   [The Swedish Biodiversity Data Infrastructure (SBDI)](https://biodiversitydata.se/) provides access to high-quality biodiversity data and tools.

   [The French Programme National de Biosurveillance (PNBS)](https://www.pndb.fr) provides access to biodiversity and agricultural data, and to tools and services along the data life cycle.

   [Base4NFDI](https://base4nfdi.de/) provides basic services to all 26 NFDI consortia, for example Jupyter4NFDI, DMP4NFDI and Training (RDMT4NFDI).
   ***

### **Resources and Acknowledgements**

Curious about good research data management?

Visit the NFDI4Biodiversity website [www.nfdi4biodiversity.org](https://www.nfdi4biodiversity.org)!
