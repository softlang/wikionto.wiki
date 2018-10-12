# How to access Articles?

For every task, we present a possible very different way on how to mine Wikipedia's taxonomy and then the parts like title, Infobox, summary.

## Wikipedia API
TODO

## Dbpedia SPARQL Endpoint

TODO (see mine folder)

## Wikipedia Dumps

### Categories

1. Download dumps here https://dumps.wikimedia.org/enwiki/
2. For extracting articles and categories under certain root categories, you will need the 'page.sql' and the 'categorylinks.sql' dumps.
* 1. Load the SQL dumps into a mysql database _(Beware: Follow the advice at https://stackoverflow.com/questions/30387731/loading-enwiki-latest-categorylinks-sql-into-mysql for better performance when loading the dumps. For Windows, you might want to install Windows-grep and cygwin.)_
* 2. You can join the tables on categorylinks.cl_from = page.page_id _(as advised here: https://stackoverflow.com/questions/4789843/a-sql-query-that-acquires-the-list-of-categories-given-a-page-title-from-wikiped)_
* 3. You may want to dump the results of a join into a CSV file. If you run your mysql server locally, the easiest way is to work with **INTO OUTFILE '<path.csv>' FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' LINES TERMINATED BY '\n'**. You can increase the performance for the dumps by further refining the query from step **4**. If you only want subcategory relationships, use **WHERE page.page_namespace = 14**. If you only want article relationships, use **WHERE page.page_namespace = 0**.
* 4. If you want to read the CSVs using Python's csv module, read the advice here as you will encounter weird quotes inside titles: https://stackoverflow.com/questions/23897193/handling-escaped-quotes-with-pythons-csv-reader
3. For mining article texts, download the pages-articles-multistream.xml
* 1. From here on, it's a free choice in what format you want to work. I chose to proceed working in csv format. Beware here, as the combination ',"' that is apparent in some articles may mess up your CSV processing. 
* 2. WikiOnto scripts check whether the article is in the scope and then extracts the text.