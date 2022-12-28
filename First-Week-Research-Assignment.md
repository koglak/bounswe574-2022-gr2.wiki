* https://www.w3.org/TR/activitystreams-core/
* https://www.w3.org/TR/annotation-model/#rendering-software
* https://www.wikidata.org/wiki/Wikidata:Main_Page
-----
Annotations are typically used to convey information about a resource or associations between resources. Simple examples include a comment or tag on a single web page or image, or a blog post about a news article.

The Web Annotation Data Model specification describes a structured model and format to enable annotations to be shared and reused across different hardware and software platforms. Common use cases can be modeled in a manner that is simple and convenient, while at the same time enabling more complex requirements, including linking arbitrary content to a particular data point or to segments of timed multimedia resources.

The specification provides a specific JSON format for ease of creation and consumption of annotations based on the conceptual model that accommodates these use cases, and the vocabulary of terms that represents it.

![](https://www.w3.org/TR/annotation-model/images/intro_model.png)

The examples throughout the document are serialized as [[JSON-LD](https://www.w3.org/TR/annotation-model/#bib-JSON-LD)] using the Context given in Appendix A of the Annotation Vocabulary [[annotation-vocab](https://www.w3.org/TR/annotation-model/#bib-annotation-vocab)], which is the preferred serialization format. The media type of this format is defined in Section 3 of the Annotation Protocol [[annotation-protocol](https://www.w3.org/TR/annotation-model/#bib-annotation-protocol)] as application/ld+json;profile="http://www.w3.org/ns/anno.jsonld".

-----

**Example Use Case:** Alice has written a post that makes a comment about a particular web page. Her client creates an Annotation with the post as the body resource, and the web page as the target resource.

Term | Type | Description
-- | -- | --
@context | Property | The context that determines the meaning of the JSON as an Annotation. The Annotation must have 1 or more @context values and http://www.w3.org/ns/anno.jsonld must be one of them. If there is only one value, then it must be provided as a string.
id | Property | The identity of the Annotation. An Annotation must have exactly 1 IRI that identifies it.
type | Relationship | The type of the Annotation. An Annotation must have 1 or more types, and the Annotation class must be one of them.
Annotation | Class | The class for Web Annotations. The Annotation class must be associated with an Annotation using type.
body | Relationship | The relationship between an Annotation and its Body. There should be 1 or more body relationships associated with an Annotation but there may be 0.
target | Relationship | The relationship between an Annotation and its Target. There must be 1 or more target relationships associated with an Annotation.

**EXAMPLE:** Basic Annotation Model
```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```