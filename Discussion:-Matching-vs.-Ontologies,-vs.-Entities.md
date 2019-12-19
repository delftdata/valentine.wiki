**Please bullshit-filter me if you see anything which is off. **

**Data Integration**: some notes to self (hopefully benefiting others and provoking challenges from others). Nothing is extremely strict, I write this after 2 hours of reading. I need to work more.
Entity Matching, Ontology Matching and Schema Matching are solving the same problem at different levels. They all aim at integrating data sources, but in different ways.
Entity Matching; find matches between entities or instances (i.e., in databases, these are rows in tables, in ontologies/knowledge bases these are entities). input: instances, output: matching sets of instances.
Ontology Matching (commonly known as ontology alignment): find correspondences between concepts in an ontology, i.e., mapping one ontology to another. The folks at he Semantic Web community are doing great there with benchmarks, datasets and yearly (!) meetings. http://www.ontologymatching.org/. These people take ontologies and try to mathc them, not schemas. Ontologies are richer, better described, etc. My intuition is that an ontology matcher would perform poor in the lack of information. This can be challenged.
input: two ontologies, output: correspondences of ontology concepts
Entity vs. Ontology Matching: Extremely similar (if not the same) as entity matching. Context is important: if you have an ontology to match you are doing ontology matching. If you simply have tables and instances, you are doing entity matching.

**Schema Matching**: find correspondences between pairs of attributes in a database Schema.
input: instances or schema, output: correspondences between pairs of attributes/columns.
Schema matching is useless until you semantically annotate the type of your "matches": a match can be "attribute names look similar, .9 string similarity", or "instances in two columns have a jaccard index of .5", or "the domain expert says it's the same thing" or "the ontology says that the the same thing" or "the two attributes point to the same third attribute, they must be the same". Schema matching techniques basically differ in how they use those semantically annotated matches.
Relation between schema matching and entity matching: you can use schema matching as a guide to make it easier to match entities. Inverse: you can use entity matching, to derive schema matches (i.e., your schema matches will be the correspondences of the attributes of the matching entity attributes).
=> I wonder if we can simply represent a schema as an ontology (sounds straightforward) and use ontology matching techniques to discover matches.
Holistic Schema Matching: find correspondence between multiple columns from multiple schemas/tables, forming a form of a cluster of attributes. Depending of who you read, you get different definitions: the most generalized being the one that states that you might match a set of attributes to another set of attributes (typical/useful example: a set of fields represents an address, which is represented in less fields in another database).
Holistic vs. vanilla schema matching: vanilla schema matching, strictly speaking, finds correspondence between pairs of attributes.

**Our benchmark against Ontology Matching:**
There's a ton of work on entity matching and ontology matching. Our benchmark is safe from ontology matching: we do not have ontologies to match, only schemas (discussion should stop there, with semantic web people). We have less information, the problem is more challenging (this depends on taste - do not quote me on it).
Our benchmark against Entity Matching:
(I am undecided as of now, whether we should include anything of that one. However, Rahm has been doing benchmarking on entity matching and his benchmark is not very different in design from the one we are building - this is a good thing:
https://dbs.uni-leipzig.de/file/FAMER-2407-8454-1-SM.pdf).
=> Given the multitude of schema matching solutions mentioned in the paper "Generic Schema Matching, Ten Years Later" I am still in doubt why we chose our algorithms, and we have not discussed the rest. For the benchmark, we need to justify and argue why we chose those. To me, at this moment, this is the weakest spot in the paper and needs to be addressed before we move on.
The blocking techniques here: http://www.vldb.org/pvldb/vol9/p684-papadakis.pdf
can help Kyriakos with scalability and practical application of schem amatching at ING.
Except for COMA++, another open source software we can use for demostrators (and maybe to play around) is OpenII: http://openii.sourceforge.net/ (also published in SIGMOD 2010).





By Christos:
Entity Matching, if we consider it as finding correspondences between relational rows or instances can be used for Schema Matching.
Let's say that originally Schema Matching refers to matching attributes of two schemata, while I've seen Holistic Schema Matching meaning several things: Having in your input many schemata and finding correspondences among them, OR creating a mediated schema where you connect everything etc.
For the methods we choose: We have methods covering every type of possible matcher - syntactic(CUPID), semantic with embeddings on natural language corpora(Seeping Semantics) clustering attributes based on some criteria(clustering one), transforming relational data to a graph to exploit structure (CUPID, Similarity Flooding which I am planning to implement), combining different matching tools (COMA), using external knowledge (CUPID, Seeping Semantics). I believe that we cover the ideas (matching tools) that have been proposed.
I generally dislike this Ten Years Later paper, which seemed to me as an invited talk where again they touch upon the surface (like they ever made it possible for us to experiment with their brilliant idea 10 years ago :P). E.g. "Match tools have been intensively evaluated but typically under different conditions and for smaller match problems" and then they cite a paper which simply evaluates what the papers have said, doesn't do any experimentation..


By Kyriakos:
There are some works that create an ontology out of a schema like this one: https://link-springer-com.tudelft.idm.oclc.org/article/10.1007/s11280-005-0360-8
You said that :
Schema matching is useless until you semantically annotate the type of your "matches"
but I don't see anyone explicitly doing that.
I agree with Christos on the selection of papers. What I would like to add is that if we based our benchmark on the 10 years later paper we would exclude more recent works that use embeddings. Also, there only 3/7 are made for relational data (CUPID included)
I will look into the blocking paper as soon as I can.
If you have any more reading recommendations please keep the coming!


I did a quick pass over the blocking paper and the methods discussed there are for entity matching. Is that applicable in our case? 
For scalability in general a nice paper that I read was "Towards Large-Scale Schema and Ontology Matching" https://www.researchgate.net/publication/225230545_Towards_Large-Scale_Schema_and_Ontology_Matching
But I don't know if it is dated because it is from 2011. Also, they do a bit of self advertisement of COMA there.

