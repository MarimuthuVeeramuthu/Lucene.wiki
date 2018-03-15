* Index all text files under a directory. <p> This is a command-line application demonstrating simple Lucene indexing. Run it with no command-line arguments for usage information.
## Class IndexFiles
### main()
* Index all text files under a directory.
* Parsing the command line arguments
* Get the path of the directory contains files to be indexed. final Path docDir = Paths.get(docsPath);
* open the directory to store the index files after performing the indexing. Directory dir = FSDirectory.open(Paths.get(indexPath));[http://lucene.apache.org/core/3_6_0/api/core/org/apache/lucene/store/FSDirectory.html](FSDirectory)
* 
