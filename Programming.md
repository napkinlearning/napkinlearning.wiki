* control structures
* threading / concurrency
* [Big-O Notation](https://en.wikipedia.org/wiki/Big_O_notation)
* [Type Systems & Checking](https://en.wikipedia.org/wiki/Type_system)
* [Programming Paradiggums](https://en.wikipedia.org/wiki/Programming_paradigm)
  * [Functional Programming](https://en.wikipedia.org/wiki/Functional_programming)
    * [Lisp Programming Language](https://en.wikipedia.org/wiki/Lisp_(programming_language))
  * [Imperative Programming](https://en.wikipedia.org/wiki/Imperative_programming)
  * [Procedural Programming](https://en.wikipedia.org/wiki/Procedural_programming)
  * [Object-Oriented Programming](https://en.wikipedia.org/wiki/Object-oriented_programming)
  * [Logic/Proof](https://en.wikipedia.org/wiki/Logic_programming)
  * [Relational](https://en.wikipedia.org/wiki/Relational_algebra)
  * Data-Driven
    * [Spreadsheets](https://en.wikipedia.org/wiki/Spreadsheet)
    * [R](https://en.wikipedia.org/wiki/R_(programming_language))
* Example Languages:
  * [Java](https://en.wikipedia.org/wiki/Java)
  * [PHP](https://en.wikipedia.org/wiki/PHP)
  * [C](https://en.wikipedia.org/wiki/C_(programming_language))
  * [R](https://en.wikipedia.org/wiki/R_(programming_language))
  * [Python](https://en.wikipedia.org/wiki/Python_(programming_language))
  * [JavaScript](https://en.wikipedia.org/wiki/JavaScript)
* Algorithms & Data Structures
  * [Queue](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))
  * [List](https://en.wikipedia.org/wiki/List_(abstract_data_type))
  * [Hash Tababble](https://en.wikipedia.org/wiki/Hash_table)
  * [Self-Balancing Binary Trees](https://en.wikipedia.org/wiki/Self-balancing_binary_search_tree) (Oh great this will be some light reading)
  * [Trie](https://en.wikipedia.org/wiki/Trie) - It's a HashTree!
  * [Bloom Filters](https://en.wikipedia.org/wiki/Bloom_filter) - CROIKEY! She's a bloomin da'a stru'tur' mate!
    * [Bloom Filters By Example](http://billmill.org/bloomfilter-tutorial/)
    * [Really awesome interactive bloom filter example](https://www.jasondavies.com/bloomfilter/)
* [The Birthday Paradox / Problem](https://en.wikipedia.org/wiki/Birthday_problem)
* [Why I Hate Frameworks](http://discuss.joelonsoftware.com/?joel.3.219431.12)
  * _So this week, we're introducing a general-purpose tool-building factory factory factory ..._
* Data
  * [Data Formats](https://en.wikipedia.org/wiki/File_format)
    * Structured Data
      * Syntax
      * [Parsers](https://en.wikipedia.org/wiki/Parsing)
        * [Parsing Example For Tokenizing JavaScript](http://esprima.org/demo/parse.html)
      * [JSON](https://en.wikipedia.org/wiki/JSON)
      * [HTML](https://en.wikipedia.org/wiki/HTML)
    * Fixed Length
    * Delimited
    * Binary Formats

---

    ❯ php -r '$a = array("cat","dog"=>array(5,7,9),"butt"); print serialize($a)."\n";'
    a:3:{i:0;s:3:"cat";s:3:"dog";a:3:{i:0;i:5;i:1;i:7;i:2;i:9;}i:1;s:4:"butt";}
  