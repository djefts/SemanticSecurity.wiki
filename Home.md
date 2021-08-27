# Welcome to the Semantic Security wiki!

## Semantic Security: Leveraging Web User Analysis through Ontologies to Intelligently Generate Reliable Security Questions

Authors:
- Omar Ochoa
- [David Jefts](https://www.github.com/elkshadow5)
- [Timothy Elvira](https://github.com/A-J-S97)
- [Tayler King](https://www.github.com/PikaChuBolt)
- [Juan Ortiz Couder](https://www.github.com/ortizcoj)
- [Mark Frees](https://github.com/SHOTOVERICE)

### Our [Google Drive!](https://drive.google.com/drive/folders/1TOb86w2pzIVxBGaj5kioa04Dg67DQrcp?usp=sharing)

***

# GitHub Structure:
- `.gitignore`
- `README.md`
- Research Paper
  - All of the TeX files used for the papers published by this project

***

# Basic Project Information:

## Abstract
Security questions in their current iteration are not reliable. Security questions are not always answered correctly, users often forget the answers to their security questions, nearly all existing security questions are pulled from a standardized list, and the answers can often be found on the internet by malicious actors. This project aims to develop a software system that will generate secure security questions that make online user verification easier, safer, and more reliable. Information available on the internet will be collected and converted into a machine-readable format. This information can be searched for discrepancies that shall be used to generate questions that cannot be answered via publicly available information. We collected the user’s social media accounts (with permission) to create verified links between users and their online profile, then scraped their accounts for relevant data. This information is parsed using various Natural Language Processing techniques and collected into a  Knowledge Graph based on Ontologies that describe social and physical relationships. Once this graph is created we apply Graph Theory to identify datum that are both not answerable by the graph and potential answers for security questions. The answers to these questions will be easily remembered by the user and will ideally be known only by the user or close family and friends. The generated questions will be rated by the user on how reasonable and answerable they are.

## Objective
The objective of the Semantic Security project is to develop a software system that can generate secure security questions to make online user verification easier, safer, and more reliable. The software will scrape the user’s social media accounts (with permission) to identify available personal and identifying information that can be used to answer security questions. This information will be used to create a user-specific Knowledge Graph that ideally contains all of the information available (publicly or privately) on the internet about the user. This Knowledge Graph will be based (to the extent possible) on publicly-available Ontologies that describe social and physical relationships. It will describe all of the information gathered from the web scrapers and represent it in a re-usable, heavy, connected, and true Semantic Web graph that is published to the internet to be used in/with/for other research projects. The software will then identify the discrepancies in the Knowledge Graph and use those discrepancies to create personalized and secure security questions. The answers to these questions will be easily remembered by the user and will ideally be known only by the user or close family and friends. 

## Problem
Security questions are used all over the internet, by both private companies and online government interfaces, as a method of verifying online users prior to granting access to secured websites. Most often they are used as a secondary verification in the case that a user forgets their password. The user picks their security questions from a standardized list of options then inputs their answers to the questions. When a user attempts to recover or change their password, they are asked to input the answers to their security questions. There is often no recourse if the user is unable to answer correctly and they may permanently lose access to the system.
Security questions in their current iteration are not reliable. Security questions are not always answered correctly, users often forget the answers to their security questions, nearly all existing security questions are pulled from a standardized list, and the answers can often be found on the internet by malicious actors. For example, Sarah Palin’s personal Yahoo email account was hacked by answering security questions with answers that were on her Wikipedia page. In summary, existing security questions are not safe, reliable, or user-friendly, and they pose a threat to the safety of secure online interactions. 

## Methodology
Semantic Security involves Web Information Scraping, Natural Language Processing (NLP) techniques such as Named Entity Extraction and Relationship Extraction, Ontologies and Knowledge Graphs, Machine Learning, and Graph Theory. The presentable portions of the project will involve a series of prototypes that demonstrate the capabilities of the various systems working together. Each deliverable shall include a prototype that demonstrates the listed deliverable integrated with each of the previous deliverables. Each prototype will involve its own miniature experiment to determine the usability of the tested system and will involve testing the different existing software systems that solve the problem. For example, there are many Natural Language Processing software solutions that will need to be compared to determine the optimal solution for this software project.
The separate tasks and deliverables can be seen in the table below:

|  # |                                                     Deliverables                                                    |    Date    |
|:--:|:------------------------------------------------------------------------------------------------------------------- |:----------:|
|  1 | Complete Project Proposal                                                                                           |  1/31/2021 |
|  2 | Literature Review / Related Work / Paper Introductions                                                              |            |
|  3 | Create Software Project                                                                                             |            |
|  4 | Research Security Questions Hacking Statistics                                                                      |            |
|  5 | Research Usable/Alternative Technologies                                                                            |            |
|  6 | Build Analysis Models Use Case, DFD                                                                                 |  5/5/2021  |
|  7 | Determine and Integrate Social Media and Web Scrapers                                                               |            |
|  8 | Determine and Integrate Natural Language Processor(s)                                                               |            |
|  9 | Determine and Integrate Named Entity Extractor(s)                                                                   |            |
| 10 | Determine and Integrate Program for Relationship Extraction                                                         |  5/5/2021  |
| 11 | Research Existing People Ontologies                                                                                 |            |
| 12 | Determine or Create, and Integrate, People Ontologies                                                               |            |
| 13 | Research Knowledge Graph Creation Tools                                                                             |            |
| 14 | Integrate Lifting User Data to a Knowledge Graph                                                                    |            |
| 15 | Integrate Software to Search Knowledge Graph for Holes/Discrepancies (Using Ontology as Basis) RDF, GraphDB, SPARQL |            |
| 16 | Write Software Design Specification document                                                                        |            |
| 17 | Research Security Question Generators (Machine Learning?)                                                           |            |
| 18 | Integrate Software to Create Security Questions Manual user verification of valid/applicable questions RDF          |            |
| 19 | Completed Project                                                                                                   |  9/1/2021  |
| 20 | Write Paper                                                                                                         |  9/13/2021 |
| 21 | Graduate                                                                                                            | 12/20/2021 |
| 22 | Get Published                                                                                                       |            |

## Future Work
* Flags users if they post information online that is related to their security questions
* Expand to more social media sites
* Use pictures/videos
* Expand to articles on the web, news sites, Google, and Wikipedia
* Evaluate the “hackability” of users
* Backfill "hackability" information into the knowledge graph as nodes -- `<Node> a sso:SecurityQuestionViolation`