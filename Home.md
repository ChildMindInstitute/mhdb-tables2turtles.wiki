[[[/images/ikigai.png|MHDB 生き甲斐]]](/ChildMindInstitute/mhdb/wiki/images/ikigai.xcf)

(image inspired by ["Ikigai: The Japanese Secret to a Long and Happy Life Might Just Help You Live a More Fulfilling Life" by Thomas Oppong](https://medium.com/thrive-global/ikigai-the-japanese-secret-to-a-long-and-happy-life-might-just-help-you-live-a-more-fulfilling-9871d01992b7))

## Content
  - disorders
  - symptoms / behaviors -> examples
  - questionnaires -> questions
  - data from the Healthy Brain Network and online questionnaire (see below)
  - publications (pubmed/scholar apis)
  - technologies (app store/play apis, computer game sites, etc.)
  - community initiatives and referral programs (manually curated?)
  - people/labs/institutes (scrape curated list of sites?)
  - pharmacology, etc....

## Long-term goals

1. Create a comprehensive, adaptive, online mental health assessment questionnaire:
https://docs.google.com/document/d/1hD2G0YUmrzyvsYLJqRnj5rccOVpF8-7slDeD5oZgfRc/edit
As questionnaires are added to the database, the comprehensive questionnaire could be updated with revised questions.  As people fill out the adaptive questionnaire (CMI patients, Healthy Brain Network participants, or online users), the corresponding norms could be updated.  The relations encoded in the database (derived from a DSM/ICD ontology) could be used to drive the adaptive organization of the questionnaire.

2. Build an online mental health recommendation resource:
https://docs.google.com/document/d/11xENt-Rgj9bDCiSb8A-Eqw944P1YeybQWMVFH-Lyi10/edit
Someone visiting the online resource could take the adaptive questionnaire above (traverse a graph of potential responses) and be directed to relevant specialists, referral programs, community initiatives, support groups, links, publications, or technologies.  This sounds to me like a graph traversal problem!

3. Provide an online mental health researcher resource:
This use case is related to #2 above, but for researchers looking for relevant publications, collaborators, questionnaires, or technologies for their research.  Ideally, they could perform a (SPARQL-like) query to see if there are any publications relating a disorder to the use of a technology, or to find people who are using a technology for probing a given symptom, etc.

4. Discover new classifications of disorders and match individuals against these classes:
If someone were to take the questionnaire in #1, their pattern of responses (graph traversal) should be matched against the patterns of responses of thousands of others (subgraph matching) to make predictions about outcomes for different therapies, including use of different technologies.  This also sounds to me like a graph traversal and inference problem!

5. Relate wearable device / app data to questionnaires / symptoms:
As we collect sensor / app data from CMI patients, Healthy Brain Network participants, and experiment participants, we can establish or study the relationship among these data and the individuals' responses to our comprehensive questionnaire above.  Like #4, this is a high-dimensional, pattern-matching problem.  
