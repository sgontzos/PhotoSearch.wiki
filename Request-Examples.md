# GET Request Examples and Documentation

1. **Simple Search:**  
Search through Image Collection using Jaccard Similarity between the query and the images description and link. Some NL processing is made before the similarity calculation (e.g. lemmatization, stop-word removal etc).  
**Example of GET request:**  
http://localhost:8081/search?query=render of a horse rearing

2. **Advanced Search:**  
Search through Image Collection using DBpedia categories of the query Named Entities as expansion terms to the query.  
**Example of GET request:**  
http://localhost:8081/advanced_search?query=america&uris=http://dbpedia.org/resource/United_States&expansion=type

3. **Extract Entities:**  
Extract Identified Named Entities from the input image (using its id) using DBpedia Spotlight REST Service. Also return the abstract of the identified entities from DBpedia live. Note that image id (last part of the request bellow) may not holds after re-initialization due to random id generator. You can you use Simple or Advanced Search to extract an id.  
**Example of GET request:**  
http://localhost:8081/extract_entities/3b290796-02cc-460c-9c85-55700710d9c7

4. **Extract Candidate Entities:**  
Extract Candidate entities from the input queries using DBpedia Spotlight REST Service.  
**Example of GET request:**  
http://localhost:8081/extract_candidate_entities?query=chicago bulls&conf=0.0&sup=20

5. **Extract Entity Abstract:**  
Extract Entity Abstract of the input URI from DBpedia live using Jena SPARQL query API and DBpedia REST Service.  
**Example of GET request:**  
http://localhost:8081/extract_entity_abstract?uri=http://dbpedia.org/resource/United_States 