First I've created a new project named ICP4. For consistency I will use the same virtual environment I've used for the past projects in this course. In this environment I could easily `pip install pyspark`. However, I've already installed Spark on my computer for another class, so I will configure my project accordingly.

Going to File > Settings > Project > Project Structure, we can add the path to my computer's Spark installation, specifically to its Python wrapper.

The prototypical introduction to Spark is a word count application. I've created a small text file named `index.txt`