### rdfs:subClassOf vs. skos:broader
Generally speaking, skos:Concepts are definitional abstract concepts whereas rdfs:Classes are the classes of actualized concepts. For the most part, rdfs:Classes and their relationships are what we want.

> The rdfs:domain of rdfs:subClassOf is rdfs:Class. The rdfs:range of rdfs:subClassOf is rdfs:Class. 

— [rdfs:subClassOf](https://www.w3.org/TR/2004/REC-rdf-schema-20040210/#ch_subclassof)

> S18	skos:semanticRelation, skos:broader, skos:narrower, skos:related, skos:broaderTransitive and skos:narrowerTransitive are each instances of owl:ObjectProperty.
>
> S19	The rdfs:domain of skos:semanticRelation is the class skos:Concept.
>
> S20	The rdfs:range of skos:semanticRelation is the class skos:Concept.
>
> S21	skos:broaderTransitive, skos:narrowerTransitive and skos:related are each sub-properties of skos:semanticRelation.
>
> S22	skos:broader is a sub-property of skos:broaderTransitive, and skos:narrower is a sub-property of skos:narrowerTransitive.
>
> S23	skos:related is an instance of owl:SymmetricProperty.
>
> S24	skos:broaderTransitive and skos:narrowerTransitive are each instances of owl:TransitiveProperty.
>
> S25	skos:narrower is owl:inverseOf the property skos:broader.
>
> S26	skos:narrowerTransitive is owl:inverseOf the property skos:broaderTransitive.

— [Class & Property Definitions](https://www.w3.org/TR/skos-reference/#semantic-relations)

#### See Also
- [Using OWL and SKOS](https://www.w3.org/2006/07/SWD/SKOS/skos-and-owl/master.html)
- [Ontologies, thesauri, and SKOS](http://baskauf.blogspot.com/2016/03/ontologies-thesauri-and-skos.html)