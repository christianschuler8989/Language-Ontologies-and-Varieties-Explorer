# Language Ontologies & Varieties Explorer (LOVE)
Aimed to provide a lot of Feature Analyses Navigation (F~~U~~AN)


**This is still an early prototype- we welcome all of your feedback!**


# Term Descriptions
## Annotator
"Annotators.json" holds the information of each involved annotator.
Each annotator ID consists of a name and a number, fo example
"DeepSeek-1" for the LLM DeepSeek of the version XX prompted in August 2025.
"DeepSeek-2" is the very same LLM, but with activated search function, instead of providing a json file as part of the prompt.
Repeated prompting via the same setup are indicated via _a, _b, _c, ... such as in "DeepSeek-1_a".

## Sources
Annotators draw from sources of information to provide language information.
For most LLMs, this is a list of URLs that were included during the search process.
For human annotators, this could be specific publications, databases, or personal expertise.


## Language Feature Class


## Language Feature Subclass


## Language Feature


## Language Subfeature 


## Language Feature Expression


# Roadmap
- [X] Decide on name/title
- [X] Move local prototype to github.io
- [ ] Finalize descriptions inside the README
- [ ] Improve automatic parsing
  - [ ] Numbers in response-json structures, such as "20_000_000" → "20000000"
  - [ ] Consistent value in response-json structures, such as "true" → "yes" & "false" → "no"
- [ ] Concretize data
  - [ ] Normalise feature expressions
  - [ ] Derive festure importance
  - [ ] Investigate the nature of feature expressions
- [ ] Easy comparison
  - [ ] Allow language selection
  - [ ] Allow feature selection
  - [ ] Views grouped by annotator-agreements
- [ ] Confidence
  - [ ] Plot feature expressions
  - [ ] Calculate annotator agreements
- [ ] Human (expert) annotations
- [ ] Expand & scale
  - [ ] Enable adding new languages
  - [ ] Enable adding new features
- [ ] Language similarity
  - [ ] Explore similarity metrics
  - [ ] Include similarity metric scores
- [ ] Introduce feature class for data-driven/empirical approaches
- [ ] Introduce a change management protocoll? (For guiding future additions and contributions)
  - [ ] Track changes and sources separately from data e.g. {"LangA-ClassB-SubclassC-FeatureD-SubfeatureF": {"ExpressionG":["AnnotatorH", "AnnotatorI"], ...}, ...}

