Four ways of Fuzzy matching
There are four popular types of fuzzy matching logic supported by fuzzywuzzy package:

Ratio – uses pure Levenshtein Distance based matching 
Partial Ratio – matches based on best substrings 
Token Sort Ratio – tokenizes the strings and sorts them alphabetically before matching 
Token Set Ratio – tokenizes the strings and compared the intersection and remainder 
The code snippets below highlights the difference between these four algorithms with some generic use cases:

1. When compared strings differ by punctuation



2. When compared strings have different case



3. When compared strings are in different order



4. When compared strings are subset



Comparing against list of choices
The code snippet below demonstrates how you can get scores against a list of choices for a string with any of the four scorers (ratio, partial_ratio, token_sort_ratio, token_set_ratio). The choice of scorer depends on the nature of data and nature of desired results.





We can also use “score_cutoff” argument to set a threshold for the best match score. If the best match score is below threshold, it will return “None” as shown in code snippet below.



Applying FuzzyMatch to entire dataset
The code snippet below demonstrates how fuzzy match can be applied to an entire column of dataset_1 to return best score against the column of dataset_2 with scorer as ‘token_set_ratio’ and score_cutoff as ‘90’.



This will return the results in the format:



More Fuzzy Match Use Cases
Here’s a list of couple of use cases where fuzzy match can be used:

To match customers for tracking all purchases of a customer to identifying the buying behavior

To match customer addresses for segmenting customers based on location

To find approximate matches for a search key

To match file paths

For spell-checking

To detect plagiarism (text re-use)

To match DNA sequences

For spam filtering