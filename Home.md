### What is Lucene
* Lucene is a full-text search library in Java which makes it easy to add search functionality to an application or website.
* Apache Lucene is a free and open-source information retrieval software library, originally written completely in Java by Doug Cutting.
* It is supported by the Apache Software Foundation and is released under the Apache Software License.
* Lucene has been ported to other programming languages including Object Pascal, Perl, C#, C++, Python, Ruby and PHP

### History
* Doug Cutting originally wrote Lucene in 1999.
* It was initially available for download from its home at the SourceForge web site.
* It joined the Apache Software Foundation's Jakarta family of open-source Java products in September 2001 and became its own top-level Apache project in February 2005.
* The name Lucene is Doug Cutting's wife's middle name and her maternal grandmother's first name.
* Lucene formerly included a number of sub-projects, such as Lucene.NET, Mahout, Tika and Nutch. These three are now independent top-level projects.
* In March 2010, the Apache Solr search server joined as a Lucene sub-project, merging the developer communities.
* Version 4.0 was released on October 12, 2012.
### Features and common use
* While suitable for any application that requires full text indexing and searching capability, Lucene has been widely recognized for its utility in the implementation of Internet search engines and local, single-site searching.
* Lucene includes a feature to perform a __fuzzy search based__ on edit distance.
* Lucene has also been used to implement recommendation systems.
* At the core of Lucene's logical architecture is the idea of a document containing fields of text.
  * This flexibility allows Lucene's API to be independent of the file format. Text from PDFs, HTML, Microsoft Word, Mind Maps, and OpenDocument documents, as well as many others (except images), can all be indexed as long as their textual information can be extracted
### Powerful, Accurate and Efficient Search Algorithms
* ranked searching -- best results returned first
* many powerful query types: phrase queries, wildcard queries, proximity queries, range queries and more
* fielded searching (e.g. title, author, contents)
* sorting by any field
* multiple-index searching with merged results
* allows simultaneous update and searching
* flexible faceting, highlighting, joins and result grouping
* fast, memory-efficient and typo-tolerant suggesters
* pluggable ranking models, including the Vector Space Model and Okapi BM25
* configurable storage engine (codecs)
### Lucene-based projects
* Lucene itself is just an indexing and search library and does not contain crawling and HTML parsing functionality. However, several projects extend Lucene's capability:
  * Apache Nutch — provides web crawling and HTML parsing[citation needed]
  * Apache Solr — an enterprise search server[12]
  * CrateDB — open source, distributed SQL database built on Lucene [13]
  * Elasticsearch — an enterprise search server[12][14]
  * Compass — the predecessor to Elasticsearch[15]
  * DocFetcher — a multiplatform desktop search application[citation needed]
  * Lucene.NET — a port of Lucene written in C# and targeted at .NET Framework users.[citation needed] There are currently two variations of the software, differing in Generics support and a few bug fixes.
  * Swiftype — an enterprise search startup based on Lucene[16]
  * Ferret — a search library for Ruby (programming language) inspired by Lucene.[citation needed] There is also a Ruby on Rails plugin called acts_as_ferret.[17][18] Ferret utilizes Poshlib.[citation needed]
  * Kinosearch — a search engine written in Perl and C[19] and a loose port of Lucene.[20] The Socialtext wiki software uses this search engine,[19] and so does the MojoMojo wiki.[21] It is also used by the Human Metabolome Database (HMDB)[22] and the Toxin and Toxin-Target Database (T3DB).[23]
  * Apache Lucy is a successor project of both KinoSearch and Ferret, being jointly developed by the authors of these and having bindings in both Perl and Ruby.[24][25]
  * Luke — A Java-based GUI for Lucene which allows you to display and modify indexes.[26]

### How search application works
* Acquire Raw Content
* Build the document
* Analyze the document
* Indexing the document
* User Interface for Search
* Build Query
* Search Query
* Render Results

### Lucene Architecture
![arch](https://github.com/MarimuthuVeeramuthu/Lucene/blob/master/arch.png)

### Lucene API
* org.apache.lucene.document[Lucene_Document](https://github.com/MarimuthuVeeramuthu/Lucene/wiki/Lucene-Document)
* org.apache.lucene.analysis
* org.apache.lucene.index
* org.apache.lucene.search
### Code Analysis
* IndexFiles.java[Link](https://github.com/MarimuthuVeeramuthu/Lucene/wiki/IndexFiles.java)