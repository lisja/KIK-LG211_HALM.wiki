
| Date  | Hours | Name | Notes |
| ------------- | ------------- | ------------- | ------------- |
| 26.01. | 2 | Harri | checking M's parser; dealing with sklearn; thinking about optimization of indexing 100 docs  |
| 27.01. | 2 | Harri  | testing Search_Engine code – 2 issues found  |
| 28.01. | 1 | Liisa | trying to test the code but running into errors trying to run the program: using python3 in terminal the error was "ModuleNotFoundError: No module named 'sklearn'" and in PyCharm: "UnicodeDecodeError: 'charmap' codec can't decode byte 0x81 in position 36033: character maps to <undefined>" so ended up trying to figure these error out instead |
| 30.01.  | 0.5  | Liisa  | Fixed the errors mentioned above and got the program to run: went through it and found out what still needs to be done/fixed|
| 30.01.  | 1.5  | Alex  | Cleaned up output, got "anarchism" showing up correctly, cleaned up the code  |
| 30.01.  | 2.25  | Liisa  | Deleted all unnecessary code, fixed some issues regarding the query and special characters, reorganized the WEEK_2 folder  |
| 24.01. | 1  | Mikhail  | import data from wiki articles (task 5)  |
| 25.01. | 2  | Mikhail | edit output to print the content of the articles (names)  |
| 31.01.  | 3.5  | Mikhail | input in quotes "" searches only for bigrams  |
| 31.01.  | 1.5  | Liisa  | Continued with the stemming program I started in class |
| 01.02.  | 4  | Liisa  | Continued and finished the stemming program |
| 01.02.  | 2  | Alex  | Output function, a bit clearer output overall |
| 04.02  | 2  | Harri | Reorganize code into 4 sections, put in order of appearance and numerate functions, comment each function what it does |
| 05.02  | 4  | Harri  | built stemmer functionality using code of Lisa as a basis. 3d function stemming(file_path) added – create to dictionaries: token_to_stem_dict, stem_to_tokens_dict. 3e function find_related_tokens_from_stem(token). added 5 lines of code to interface(bool_or_tfv) function to implement stemmer. added 8 lines of code to search_bool() function to implement stemmer – now the search is not on STRING of input_query but on a LIST of additional_tokens. added time.sleep(1) in some places of code to better see the sequence of output |
| 05.02.  | 2  | Alex  | Tried to fix AND, OR and NOT to no avail  |
| 06.02. | 3 | Liisa  | Created a new program with 3 different searches to try to avoid the problem with AND/OR/NOT with stemmed text. Fixed the problem with stemming if the query is not found in the text |
| 11.02.  | 5  | Liisa  | Tried to get the search engine to work on the web page, no success  |
| 11.02  | 3 hours | Harri  | Run Flask example. Experiment with pasting small pieces of search_engine code to run via Flask – created a new URL (/engine), but it runs with errors  |
| 08.02  | 3  | Mikhail  | made another .py adapted for html, html template, was able to run as a web page, but any functionality does not work at the moment  |
| 12.02.  | 2  | Liisa  | Modified the look of the web page a bit, tried to get the search engine to work on the web page, no success  |
| 13.02.  | 1.5  | Alex  | Tried to get the web page to work, and tried to make a redirection in python. Success rate: 0 %  |
| 13.02  | 3  | Mikhail  | Tried to get it work. No success  |
| 13.02.  | 2  | Liisa  | See above  |
| 14.02.  | 3  | Mikhail  | Choosing new data set for the project, data mining, finally creating new data set for Naruto series search engine |
| 14.02.  | 1  | Liisa  | Edited the output in the UI  |
| 15.02.  | 1  | Liisa  | Created issues to GitHub of stuff needed to be done |
| 15.02.  | 3  | Alex  | Solved issue 21 part 1: all three search engines now work on the webpage |
| 15.02.  | 2  | Mikhail  | Added new project data to the version with web interface, changed the output of boolean to printing matching lines (semi-success, still requires some work)  |
| 17.02.  | 3  | Liisa  | Continued with the week 4 missing things: added an error message if query not found, wrote super basic instructions how to use the search engine, started experimenting with making the "read more" button  |
| 19.02.  | 2  | Mikhail  | project html design  |
| 19.02.  | 1  | Harri  | Mind-mapping possible visualizations  |
| 20.02.  | 2  | Harri  | creating wordcloud visualization. basis for "appearing heroes on timeline" visualization  |
| 21.02.  | 2  | Mikhail  | making png work, adding space for the visualisations  |
| 21.02.  | 2  | Liisa  | Tried to fix the problem with the program returning hits that include the searched word (cat -> communiCATion)  |
| 22.02.  | 7  | Alex  | fixed final project's search engines so they don't cause an error and outputs look clearer now |
| 24.02.  | 2  | Liisa  | Tried to fix the problem with the program returning hits that include the searched word (cat -> communiCATion)  |
| 25.02  | 4  | Harri  | Visualizations: Polishing 2 wordclouds, creating different versions of heroes_on_timeline, creating Horizontal barplot for mentions of Heroes & appearances in series.  |
| 26.02.  | 1  | Liisa | Still testing different things to fix the problem with finding the hits that contain the query  |
| 27.02.  | 3  | Liisa  | Possibly found where the problem mentioned above is, tried to fix it  |
| 27.02.  | 1  | Alex  | Tried to get AND/OR/NOT working. No success.  |
| 26.02.  | 1  | Mikhail | Workin on html, testing  |
| 28.02.  | 1  | Alex  | Debugging AND, OR, NOT. AND works but OR and NOT don't  |
| 28.02. | 3  | Liisa  | Edited the stems search with the right tokenization,  tried to do the same to the TF-IDF but it's not yet working |
| 01.03.  | 2  | Liisa | Tried to get the TF-IDF and stems give the episodes in order but no success yet  |
| 06.03.  | 7  | Alex  | Debugging AND, OR, NOT. AND works but OR and NOT don't  |
| 07.03.  | 2  | Alex  | Debugging AND, OR, NOT. OR and NOT still not working. |
| 08.03.  | 8  | Alex  | Debugging AND, OR, NOT. OR and NOT still not working. |
| 09.03.  | 4  | Liisa | Added the working stems to the v2.py file, tried to get the TF-IDF working properly (now it gives the wrong amount of hits)  |
| 09.03.  | 2  | Alex  | Debugging AND, OR, NOT. OR and NOT still not working. |
| 10.03.  | 10  | Alex  | Debugging AND, OR, NOT. Changed direction in work. Success. You can chain ANDs with each other, ORs with each other and use OR NOT once for correct results. Ditched more complex versions for this compromise. |
| 11.03.  | 1  | Alex  | Integrated AND OR NOT to the main program and also did a little clean up |
| 05.-07.03  | 8  | Harri  | create plots.html. position visualizations, add descriptions. add navigation to and from plots.html  |
| 10.03. | 3  | Liisa | Fixed the problem with TF-IDF and started with writing instructions how to use the program  |
| 12.03.  | 3  | Liisa  | Fixed some remaining problems and edited the instructions  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |