# Hello graph tutorial draft

This tutorial will guide you through basic concepts of IRIS Graph database, RDF data model and OWL schema language, IRIS Graph CLI API, querying and modifying the data using CLI API and SPARQL language.

## 0. Prerequisites of running the tutorial

*todo*

* Intersystems IRIS DB version 2018.1.1+
* Cloned repository https://github.com/intersystems/iris-graph
* Load and compile code

## 1. Upload initial RDF file

`todo: how to upload to Iris Graph?`

To get started, let's upload some graph data into the database. Pick a file
https://data.world/sputniq/hello-graph/workspace/file?filename=hello-schema.ttl
and upload it using Iris Graph Bulk load API:

## 2. Query classes

The data we've loaded contains an [OWL ontology](https://www.w3.org/TR/2012/REC-owl2-primer-20121211/). OWL is a language for describing RDF data schema. At the same time, our OWL ontology is represented as RDF data itself and we've just loaded it into the DB! Let's use IRIS Graph query API to query to get classes from the ontology using [SPARQL language](https://www.w3.org/TR/sparql11-query/):

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>
select ?class where {?class a owl:Class}
```

expected: Cat, Mouse, Dog

Returned classes are schema:Cat, schema:Mouse, schema:Dog. In RDF all resources, including classes, are represented using IRIs, International Resource Identifiers, and prefixes are used to shorten them. For `schema:Cat`, full IRI is `http://intersystems.com/schema/hello-schema#Cat`, and we've used prefixes `owl` - for OWL Ontology resources, and `schema` - for tutorial schema resources.

## 3. Query instances

We can also query instances of a particular class. This query will return none instances, as none was present in the database. 

```
PREFIX schema: <http://intersystems.com/schema/hello-schema#>
select ?mouse where {?mouse a schema:Mouse}
```

expected: None
None instances were returned, because no were present in the DB. In the next step we'll create some instances.

## 4. Add some instances

There are couple of ways to add data to IRIS graph:
* [SPARQL Insert](http://https://www.w3.org/TR/2013/REC-sparql11-update-20130321/) queries
* IRIS Graph API calls.

We'll use the former one:
```
PREFIX : <http://intersystems.com/data/>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>

INSERT DATA {
    :Jerry a schema:Mouse.
    :Tom a schema:Cat.
}
```

## 5. Instance query again

Let's re-evaluate the query:

```
PREFIX schema: <http://intersystems.com/schema/hello-schema#>
select ?mouse where {?mouse a schema:Mouse}
```

expected: Jerry
As expected, the answer is Jerry, prefixed with http://intersystems.com/data/ we used as default prefix on the last insert query.

## 6. Insert a property

On the first insert, we introduced new vertices and edges to the graph, and OWL ontology language gave them meanings - we've created Tom and Jerry instances and declared that they are of Cat and Mouse classes respectfully, because `rdf:type` relation, shortened as `a` in the queries, mean relation between instance and a class, so :Tom a schema:Cat means that :Tom rdf:type schema:Cat means that :Tom is an instance, and schema:Cat is its class. Besides instance-of relation, built in OWL, we have additional relations specified in our Ontology, like schema:smarterThan and schema:dislikes. Let's add another relation to the data:

```
PREFIX : <http://intersystems.com/data/>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>

INSERT DATA {
    :Jerry schema:smarterThan schema:Tom.
}
```
`schema:smarterThan` is a property relation, defined in our OWL ontology, so Jerry is now have 'smarter then' property with value 'Tom'

## 7. Query the graph

And now we can query this relation:

```
PREFIX : <http://intersystems.com/data/>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>

SELECT ?a ?b {
    ?a schema:smarterThan ?b.
}
```

expected: Jerry, Tom
We've asked to find all `schema:smarterThan` relations, and we found only one.


## 8. Insert a dog

Let's add some more data to the database:

```
PREFIX : <http://intersystems.com/data/>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>

INSERT DATA {
   :Spike a schema:Dog;
          schema:dislikes :Tom.
}
```

We've added Spike dog which dislikes Tom.

## 9. Select characters and their relations

Now we're up to more complex queries: we query for combinations of two instances who has relations between each other:

```
PREFIX : <https://sputniq.linked.data.world/d/hello-graph/>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT ?char1 ?rel ?char2 
{
    ?char1 a ?char1Class.
    ?char1Class a owl:Class.
    ?char2 a ?char2Class.
    ?char2Class a owl:Class.
    ?char1 ?rel ?char2.
}
```

expected: Jerry smarterThan Tom, Spike disliked Tom.

## 10. Delete a dog

Modifying data means removing it to. To do that, we'll use DELETE clause from SPARQL Update language:
```
PREFIX : <http://intersystems.com/data/>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>

DELETE {:Spike ?p ?o.} 
DATA {
    :Spike ?p ?o.
}
```

## 11. Execute the same query

Let's check that the data was actually deleted. We'll execute the same query:

```
PREFIX schema: <http://intersystems.com/schema/hello-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT ?char1 ?rel ?char2 
{
    ?char1 a ?char1Class.
    ?char1Class a owl:Class.
    ?char2 a ?char2Class.
    ?char2Class a owl:Class.
    ?char1 ?rel ?char2.
}
```

expected: Jerry smarterThan Tom

## 12. Create subgraph

SELECT queries produce table-like answers from graph, and they are easy to understand and use. However, we can produce graphs too. SPARQL Construct is used for that. We specify the graph we want in CONSTRUCT clause, and the search in the WHERE clause:

```
PREFIX : <http://intersystems.com/data/>
PREFIX schema: <http://intersystems.com/schema/hello-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

CONSTRUCT {
    :Jerry ?p ?o.
    ?o ?p1 ?o2.
} WHERE {
    :Jerry ?p ?o.
    ?o ?p1 ?o2.
}
```