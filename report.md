# Project 3 Report: Keyword Network Analysis

## Purpose and Method

The purpose of this project is to understand the main themes in this set of articles, which keywords have the most connections, and which themes often appear together.

I first selected the keyword columns without using the article titles. 49 articles remained after removing rows with no keywords. For each article, I removed missing keywords and converted the keywords to lowercase, while I kept complete phrases, hyphens, and special characters.

There were 248 unique keywords. I used them as the rows and columns of a co-occurrence matrix. Within each article, I removed duplicate keywords before creating pairs. Each pair added 1 to both matching positions in the matrix, keeping it symmetric.

After converting the matrix into a weighted, undirected network. Each node represents a keyword, and an edge connects two keywords that appear in the same article. The edge weight is the number of articles containing both keywords.

Finally, I calculated degree and strength for each keyword. The separate top-10 lists are created for degree and strength, listed the 10 keyword pairs with the highest weights, and plotted strength against degree.


## Main Findings

“Organizational behavior” ranked first in both degree and strength, with a degree of 166 and a strength of 265. It connected to 166 different keywords, and the connection weights added up to 265. This suggests that it is one of the main themes in these articles.

The strongest keyword pair was “organizational behavior” and “organizational effectiveness.” They appeared together in 11 articles, showing that these two themes were often discussed together in this dataset.

The scatter plot showed an overall upward trend. Keywords with higher degree usually also had higher strength. Keywords connected to more different keywords generally had a larger total co-occurrence weight.


## Limitations

These findings describe this set of articles and may not represent the whole research field. Co-occurrence only shows that two keywords appear in the same article. It does not tell us the authors’ specific views or prove a causal relationship between the themes.

## AI Use Disclosure

I used OpenAI Codex (GPT-6.1 Sol Light) to debug errors, and review the code and outputs. It also helped format formulas, explain the GitHub submission process and check the grammar in my report.
