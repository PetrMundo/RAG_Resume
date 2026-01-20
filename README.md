# Retrievel Augmented Generation (RAG) For Résumé Analysis

This project creates RAG responses to questions related to my work experience and information from my resume.

The high-level steps are as follows:

1. Combine resumes for RAG system
- Any number of resume documents can be added for RAG to use as reference. I have added 2 documents here: mechanical and ML/AI geared resumes to reflect two major branches in my tree of skills.
- The sources can be of varying formats, all of which are processed and converted into raw text

2. Create and configure RAG system
- I chose Google's Gemini for this project because the API is free for me to use as of right now. The API key is stored locally
- Create a file called "local_variables.py" and store the given API key there

3. Ask questions and receive answers
- The questions should be stored in eval_questions.txt and delimited by new lines
- The RAG system is configured to read chunks of the resume one by one and look for highest relevance to the question
- It needs the function in utils.py to view and parse those chunks
- The responses are compiled and 

4. Evaluate accuracy of the answers
- Evaluating the following criteria:
    - Faithfulness: Does the response come from the context?
    - Relevancy: Does the response answer the question?
    - Context Precision: Is the context related to the question?
This uses OpenAI's model by default, so I'm looking to see if Gemini can be used for the same purpose