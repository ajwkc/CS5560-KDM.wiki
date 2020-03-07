I chose to use a Kaggle [dataset](https://www.kaggle.com/nolanbconaway/pitchfork-data) containing 18 years worth of Pitchfork music reviews. The dataset exists as a `.sqlite` file with multiple tables, so my first task was extracting the columns I needed and outputing a `.csv` to work with. I found the instructions for doing so [here](https://www.sqlitetutorial.net/sqlite-tutorial/sqlite-export-csv/).

(terminal photo sqlite)

Now I've got a table with two columns: one containing the genre of music being reviewed, and another the text contents of the review. We'll be performing LDA on the text contents.

To convert from .sqlite to .csv:
https://www.sqlitetutorial.net/sqlite-tutorial/sqlite-export-csv/
Install sqlite