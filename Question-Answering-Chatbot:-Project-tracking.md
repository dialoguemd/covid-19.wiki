# High-level requirements
- Given a user question we want to display a relevant passage (the answer) extracted from the corpus.
- The answer need to be sourced from a medically-accurate and reputable public source, such as a gouvernment website.
- First source of corpus shall be quebec.ca, but the system shall not be limited to this source.
- The system shall be deployed at scale in the form of a publicly accessible chatbot.

# Overall approach
Several approaches are considered, but at the high level we intend to create a level of indirection, called “master question”. A master question is a text passage that is a) linked to the answer b) semantically similar to the user’s question. Once "master questions" are available, the task is to select the most appropriate "master question" given user input (called user question), and then display the answer to the master question.


# Workstreams
The overall project is separated in workstreams. Each workstream can advance somewhat in parallel and different strategies can be explored within the workstream. Each workstream is roughly responsible for a specific step in the training and inference pipeline. 

## Milestone 1
Do the absolute minimum to get the end-to-end question-answering system up the running on covid19.dialogue.co

## Milestone 2
Prioritize the next steps based on our view of the potential gain, and how much we can parallelize.

## How we work
The work is coordinated on (slack)(https://covid19-task-force.slack.com) `#covi1d19-chatbot` channel. The work items are logged as GitHub [issues](https://github.com/dialoguemd/covid-19/issues). The work is tracked on the [project page](https://github.com/dialoguemd/covid-19/projects/1)

## Corpus construction
The goal is to have the cleanest, most comprehensive corpus possible.

- **Scrape FAQ pages.** Given a publicly accessible website (quebec.ca) to have a complete and continuous source of content in a machine-readable format.
- **Crawl referred pages.** Given a FAQ page, determine which links to crawl and how to parse the content. 
- **Merge/resolve duplicated content.** Detect duplicated content and resolve it.

## Passage extraction
The goal is to property segment the corpus into sections (passages) that are focused on a single question/topic.

Several approaches can be explored:
- Treat all paragraphs under a heading as one passage.
- The heuristic approach of treating a single paragraph as a single answer.
- Some paragraphs refer to the text in the paragraph above and are incomplete as standalone answers. We may increase consistency with coreference detection and merging paragraphs that have co-references.

## Master question generation
The goal is to have the biggest set of master questions, accurately mapped to properly defined answer passage.

- Heuristic based (combine header, the first sentence in a paragraph, etc.)
- Increase similarity of master questions (convert text to lowercase, re-write)
- Generate questions using a generative model based on a text passage

## Dataset engineering: 
the goal is to have biggest, most current datasets
Topics dataset
User questions dataset
Tweets
Question tweets
Questions generated via linguistic rules and vocabularies

##Labelling
goal is to setup effective and time-efficient labelling setup for human labelers

Label user questions with high-level topics
Label user questions with master questions
Verify the mapping between master question and the answer
LM fine-tuning: goal is to create an LM better suited for downstream training
Content of answers (the full corpus)
Tweets
User questions

## Language Model

## Inference: given the model, retrieve the closest master question
Index BERT-encodings of master questions, look up the closest based on the user question as the key
Encode (master-question, user-question) together and select one with the biggest entanglement?

## Application integration

## Deployment