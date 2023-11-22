The metadata analytics projects currently underway can be found here. The projects can be classified into three main focus areas within metadata analytics: [practices, archives, and metrics](https://docs.google.com/presentation/d/1Pa9pvtrGRKsrqa8SjDBPgVavpFse4Ij4HWVKR4ujq2Q/present?slide=id.gfe7925645c_0_0). 
The driving objective of the project is to help scientists do better, more equitable science and to support long-term research data sustainability, that is, the development of infrastructures to manage data to make it more discoverable, findable, accessible, interoperable, and reproducible ([FAIR](https://www.nature.com/articles/sdata201618)) and produce data with collective-benefit, authority to control, responsibility, and ethics ([CARE](https://www.gida-global.org/care)).   

# Projects
The current projects use big metadata from GenBank and other large open research databases to understand the scholarly communication process, knowledge diffusion, and activity related to the evolution of scientific ideas, collaboration and intellectual networks, and use/impact metrics for datasets.

## 1. **Mapping the Global "Supply Chain" of Genomics Research Datasets** <!-- Quantifying "Skew" in the Global Production of Scholarly Datasets-->

Datasets are produced by scientists all over the world, who deposit data to international research data repositories. The datasets are then (re)used to pursue scientific knowledge, develop scientific innovations, and shape the allocation of resources to support further discovery. However: the infrastructures for producing and sharing data are skewed toward western nations who possess the resources and historical cyberinfrastructure (e.g. computing systems, data repositories) to produce and share research data. Drawing from a novel source of data, the ['big metadata' ](https://asistdl.onlinelibrary.wiley.com/doi/abs/10.1002/pra2.2017.14505401005) from GenBank, this project describes the volume of data produced by geographic regions and analyzes the international distribution of labor on datasets in biomedical research and genomics. We also take a critical perspective in this project to focus on power and influence of gatekeepers and industry actors on shaping the production and diffusion of knowledge in data-intensive science. 
* `Data`: GenBank, NCBI Taxonomy, S&T capacity index
* `Skills/tools preferred`: python, R, linux, statistics, data visualization
* `Skills you will learn`: Social network analysis, visualization in R

## 2. **Data Labor Integration (DLI) Ratio: Do `Flat' Teams Promote Innovation?** 

Do flat teams with computational-domain expertise accelerate science? The composition of teams in science is crucial for effectiveness and innovation. The dataset division of labor can be accessed using CRediT role taxonomy to analyze the division of labor on scientific teams, and the extent to which structural properties influence team dynamics and outputs. We ask: Do flat teams versus hierarchical teams produce ['data to knowledge'](https://asistdl.onlinelibrary.wiley.com/doi/full/10.1002/pra2.253) at an accelerated rate? We also look at the composition of scientific teams in response to public health outbreaks as reflected in GenBank data, and in astronomical research at the Large Synoptic Survey Telescope Corporation (LSSTC), asking: Do birds of a feather flock together to address global health crises? That is: What are the assortativity patterns associated with outbreak responses?
* `Data`: GenBank, NCBI Taxonomy, CrediT taxonomy
* `Skills/tools preferred`: python, R, linux, statistics, data visualization
* `Skills you will learn`: Social network analysis, visualization in R and gephi

## 3. **AI in Libraries, Archives, Museums, and Galleries**
How do libraries adopt and adapt to emerging technologies? In this project, we are conducting interviews and focus groups with scholars (e.g., LIS researchers), technologists (e.g., IT staff), developers (e.g., research software engineers, AI software engineers), and information professionals (e.g., archivists, E-learning librarians) to address the recent call for empirical studies of why and how GLAMs are adopting AI tools, due to a “there is a lack of research on the application of AI in libraries, especially in the context of its actual implementation” [(Borgohain et al., 2022)](https://www.zotero.org/google-docs/?55ZUQ4). In the actual implementation, how do decisionmakers influence what types of AI are adopted, and how quickly, and how checks on whether they are working (e.g. practically and ethically)? 

* `Methods`: Interview, Focus group, content analysis
* `Research interests preferred`: AI for data management, adoption of innovations, sociology, information science
* `Skills you will learn`: qualitative research methods, grounded theory methodology 

See the ASIS&T Workshop presentation for an overview of early results: https://docs.google.com/presentation/d/10ThwcMISpavICC_pPVUb_KZtw7vVYQgm-RqJLIrOKjY/edit#slide=id.p 
<!-- ## 3. **Topic-switching: How does intellectual migration impact knowledge production and scientific careers?** -->

<!-- We are not going to understand the full range of factors influencing why scientists change their topics. But: we can look at structural patterns, and use their network position to understand its influence successful topic-switching scientists. During pandemics, scientists may leave a topic to work on an urgent social issue (mis/disinformation) or public health crisis (COVID-19). What structural and methodological factors influence the successful "pivot" to avoid the pivot penalty in scientists careers? What are the impacts of topic-switching en mass on the distribution of scientific knowledge production? In this project, we use computational and bibliometric methods to analyze the social networks and scientific products of scientists to examine the network antecedents and impacts on scientific knowledge. We also investigate if topic-switching increases the "[Collaboration Capacity (CC)](https://direct.mit.edu/qss/article/3/1/174/109459/The-structural-shift-and-collaboration-capacity-in)" of scientists (i.e., gaining new collaborators).
We can measure the relationship of social network position, collaboration dynamics, career factors, and funding on the probability of scientists to gain new collaborators. We analyze the scientists with high, low, and mid-level performance to uncover the ways that social and institutional structures influence scientific careers. We ask: What are the impacts of gaining new collaborators on productivity, novelty, and knowledge diffusion? -->

<!-- * `Data`: GenBank, NCBI Taxonomy, OpenAlex, Semantic Scholar -->
<!-- * `Skills/tools preferred`: python, R, linux, data mining, web scraping, statistics -->
<!-- * `Skills you will learn`: Social network analysis concepts and functions -->

<!-- ## 4. Invisible Data Communities: Re-defining and Detecting Scientific Communities Based on Dataset Affinity Networks -->
<!-- Scientific communities are the key part of science in the data-intensive age. Yet, to date, bibliometrics scholars have modeled them using collaboration data from publication, even though communities can be defined through myriad other approaches. In this paper, we address this gap by importing theories from social network analysis and using large-scale metadata from open research data repositories as rich sources for reimagining scientific community detection and definition. While bibliometrics scholars have made great strides in quantitatively modeling the dynamics of scientific communities, we still lack an incorporation of e.g., using scientific collaboration networks, and developed powerful theories based on them to detect gaps ripe for innovation (e.g., Structural holes) and informal scientific communication (e.g., Invisible colleges). More recently, the explosion of digitial traces on the scientific enterprise coupled with the innovations in big data analytics has opened a frontier for reimagining community detection. Yet, few quantitative science scholars have exploited the availability of novel digital traces showing the nascent stages of data intensive research: dataset collaboration. Open research data repositories, e.g., GenBank are a signpost of cyberinfrastructure (CI)-enabled science, and represent a treasure trove of novel data to use for developing novel approaches for community detection. In this paper, we address the opportunity by demonstrating three novel ways to imagine scientific communities with a novel data source for studying the data-intensive scientific enterprise: GenBank repository metadata. We define communities according to the taxonomic lineage of the datatset the scientist deposits, the collaboration network on datasets, and the journal to which they submit data. We compare these novel ways to model communities to conventional theoretical and computational approaches to community detection, and reflect on the implications for how they can inform collaboration recommendations systems and science policy. -->

## 4. Using Machine Learning to Disambiguate Software Entity Mentions in PubMed Central (PMC) Papers
 We have a disambiguation problem for software mentions in scientific literature.  There is no "gold standard dataset" so we have to manually annotate a training set to evaluate our model. Students' roles: We need students to create a corpus of annotated software mentions to assist with disambiguating the software entities. We will then work with a CS professor to train a disambiguation model for the software entities. Once disambiguated, the software entities will be analyzed for the location in a paper in which they are cited. We will be working with a CS professor to train a disambiguation model for the software entities. 

* `Data`: We are using the [Chan Zuckerberg software citation mentions](https://github.com/chanzuckerberg/software-mentions). 
* `Skills/tools preferred`: python, R, Linux, data mining, web scraping, statistics
* `Skills you will learn`: Disambiguation concepts, manual annotation, Machine Learning 

## 5. Humility in Inquiry: Measuring Humbleness in Scientific Text

Science epitomizes organized skepticism towards others’ work and one’s own and is thus an ideal site to examine organizational forces that cultivate Humility in Inquiry (HI). Pursuing a collaborative, two-phase research project, we will develop a text-based computational measure of “Humility in Inquiry” (HI) in a two-phase project: The goal of Phase 1 is to use computational approaches to develop and validate multiple text-based measures of HI at the level of the journal article. The goal of Phase 2 is to understand how HI manifests across different socio-technical contexts — namely open science, gender, and national culture

We will develop classifiers to identify types of HI from language that: recognizes the limits of one’s knowledge gives credit where credit is due expresses deference to others’ inquiries. After validating the HI measure, we will use it to address three questions:

* Does open science foster HI? Because they limit gatekeepers and promote transparency we expect pre-print servers (e.g. ArXiv) and Open Peer Review to foster HI. 

* Is HI gendered? We expect women researchers to express HI more than men researchers.

* Does HI vary across national cultures? Scholars from nations with collectivist cultures will exhibit greater HI than scholars from nations with more individualist cultures.

By applying computational approaches to high-stakes scientific issues like climate change, and examining how the open science movement, gender, and national cultures influence HI, we will advance the understanding of intellectual humility. This project is funded for 2 years (2023-2025) by the John Templeton Foundation. 

For all projects, it is **helpful to have:** interests in data science, sociology of science, economics of science, or related interests. Send a 3 paragraph (500 word) description ("abstract") to Dr. Bratt's (sebratt [at] arizona [dot] edu) to discuss your ideas! 
<!-- ![3 Research Streams](https://user-images.githubusercontent.com/15001876/218211701-c228ffcf-0b9e-45b9-a5a7-cfa644a1f827.jpg) -->