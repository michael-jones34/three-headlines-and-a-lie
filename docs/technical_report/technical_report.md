# 1. Introduction

This is a portfolio project developed to demonstrate full-stack software engineering capabilities, with a particular focus on data science and machine learning (ML). The project is based on the *Three Headlines and a Lie* quiz published by Morning Brew, in which participants are presented with four unusual-sounding news headlines and must identify the one that has been fabricated. This format provides a simple, engaging classification problem around which to develop and evaluate a range of ML approaches.

The project was selected to provide practical experience across the ML development lifecycle, from data collection and curation through model training and evaluation to deployment in a lightweight, user-facing application. The backend was implemented in Python, with the frontend developed using Next.js, React, TypeScript and Tailwind CSS. The frontend uses static export to produce a deployable web application without requiring a continuously running application server. Project planning and task management were conducted through GitHub Issues, providing a structured means of tracking development and managing the project scope.

## 1.1. Scope and Objectives

The project encompasses the following activities:

- **Dataset curation:** Collect and structure a dataset of *Three Headlines and a Lie* questions and their corresponding answers to support model development and evaluation.
- **Model development:** Train a range of machine learning models and approaches, ranging from classical models using Term Frequency–Inverse Document Frequency (TF-IDF) features and classifiers using pretrained MiniLM sentence embeddings to fine-tuned transformer and frontier large language models, to predict which headline is fabricated.
- **Model evaluation:** Establish baseline performance, evaluate the trained models using held-out data, and compare their predictive performance and other relevant evaluation metrics.
- **Frontend development:** Build a lightweight web application through which users can play the game themselves.
- **Model comparison:** Integrate the evaluated model results into the application to allow users to compare their own performance against that of the trained models and other human players.
- **Documentation:** Record the methodology, experimental design, results and conclusions to support reproducibility, communicate the findings, and identify potential avenues for further development.

The resulting project combines a ML experimentation pipeline with a functional web application, providing both a technical demonstration of end-to-end development and an interactive user experience.


# 2. Data Acquisition and Preparation

## 2.1. Data Sources and Acquisition Strategy

The objective of the data acquisition stage was to construct a clean, reproducible dataset of *Morning Brew*’s *Three Headlines and a Lie* quizzes for use across multiple ML approaches. The intention was to follow a progression of data acquisition, quiz extraction, data cleaning and validation and model-specific preparation, producing a canonical dataset that could support both the modelling workflow and the subsequent web application.

### 2.1.1. Identifying and retrieving relevant issues

The first challenge was understanding how it would be possible to access editions without manually searching for them on the newsletter archive webpage. After some investigation it was determined that *Morning Brew* provided an online archive through an API endpoint (`https://www.morningbrew.com/api/sanity/issues/archive?end=100000`), returning issue metadata including publication dates, identifiers and URL slugs. These slugs could be appended to the general newsletter URL to access individual editions. The archive also enabled the relevant historical issues to be enumerated and selected programmatically during later automated ingestion, avoiding the need to locate and retrieve each edition manually.

<div style="font-style: italic;">

Note, at the time of writing this report (a few months after running the data ingestion pipeline) it has been discovered that Morning Brew has changed its archive API. The previous endpoint, `/api/sanity/issues/archive?end=10000`, no longer returns a valid response (HTTP 404). The replacement endpoint is `/api/archive/daily`.

The new endpoint returns editions in batches of 10, using cursor-based pagination. Each response contains an items array and a nextCursor object containing `lastPublishDate` and `lastId`. These values are passed back to the endpoint as a URL-encoded JSON cursor query parameter to retrieve the next batch.

The underlying edition metadata remains broadly consistent with the previous structure, retaining fields including `_id`, `slug`, `subjectLine` and `previewText`. However, the publication date field has changed from `date` to `publishDate`, and a `dateLabel` field has been added.

The new endpoint therefore retains the information needed to identify editions and construct their corresponding issue URLs. However, the existing ingestion implementation is no longer compatible with the new endpoint and response structure. The original implementation has been retained unchanged as there is no need for it to be updated for the purposes of this project at this stage, but it is noted that `scripts/ingestion.py` will no longer work as shown in this repo. This primarily affects the issue identification, once a URL is identified then everything downstream of scraping the Markdown text would remain unchanged.

</div>

Having determined how to access individual editions, it was necessary to determine which contained the quiz. The quiz's publication schedule and naming conventions changed over time. Earlier editions were published on Saturdays under the title *Saturday Headlines*, with the earliest identified example dated 2019-10-26. This format continued through 2020-10-31, before the more recent Thursday version began on 2020-11-05. Candidate selection for editions with quizzes from the API endpoint therefore used publication dates and the appropriate day of the week as its primary basis. Saturday editions from 2019-10-26 to 2020-10-31 and Thursday editions from 2020-11-05 onwards were considered, subject to the subsequent extraction and exclusion rules. Older versions used a dated slug, but after 2021-09-30 the convention changed to use a named slug.


Not every candidate edition contained the standard quiz. Some issues contained special formats, including awards, year-in-review material, subject-specific quizzes and editions with a different number of headlines. For example, a special edition containing ten headlines did not conform to the intended classification problem (and also recycled old headlines), while a CES-themed quiz concerned product concepts rather than ordinary news headlines. These were excluded where they did not represent the same underlying task: identifying one fabricated headline from a set of four. 

Direct HTTP requests to the newsletter pages were blocked by Cloudflare, while attempts to retrieve the pages using Playwright were also unsuccessful. Rather than investing further effort in browser automation, an alternative acquisition route was investigated. Firecrawl successfully retrieved the newsletter content as Markdown, allowing the historical collection to be ingested programmatically. Rate limiting during the bulk acquisition process was addressed by introducing a six-second delay between requests.

### 2.1.2. Caching and reproducibility

The scraped newsletter content was retained in `archive.json`, with each entry containing issue metadata and the full Markdown representation of the newsletter. Subsequent runs of the ingestion pipeline could load previously acquired content locally instead of repeatedly querying through Firecrawl.

This cache was an important architectural decision. Separating acquisition from extraction allowed the parser to be developed and tested repeatedly against the same source material, without introducing unnecessary network requests or making parser development dependent on an external scraping service. It also made failures easier to diagnose: extraction issues could be investigated using the cached Markdown, without first reproducing the acquisition step.

## 2.2. Quiz Extraction and Dataset Construction

### 2.2.1. Deterministic parsing of newsletter content

The extracted Markdown contained the entire newsletter including the quiz, so the main parsing task was to isolate the relevant sections and identify the four headlines, their associated links and the answer. The implementation relied on structural patterns in the source material rather than an large language model (LLM) based extraction approach.

The quiz generally appeared as four numbered Markdown entries, even where the rendered newsletter displayed them as a lettered list. Each headline included a Markdown hyperlink, with the display text providing the headline and the destination URL linking either to an underlying news article or to a GIF. This distinction supplied a useful deterministic signal for identifying the fabricated headline: genuine headlines generally linked to articles, whereas fake headlines generally linked to GIFs hosted on Giphy.

The extraction process therefore combined the identification of quiz sections, filtering and parsing of the numbered entries, answer-section handling, extraction of headline text and URLs, and URL cleaning. The final stages assembled the extracted information into a structured record.

Regex-based parsing was useful for identifying the repeated structures, but the historical content exposed limitations in attempting to handle all Markdown syntax through regular expressions alone. In particular, headline text contained varied punctuation, Unicode characters, emoji and other formatting artefacts. Question detection consequently evolved from exact-string matching towards patterns anchored to the beginnings of the relevant Markdown chunks. This reduced false matches against unrelated newsletter headings and made the parser less dependent on the precise wording of individual headlines.

URL extraction provided a particularly clear example of the value of matching the implementation to the actual data. Initial regexes attempted to capture the contents of Markdown link parentheses, but URLs can themselves contain parentheses, and the space after the final parenthesis indicating the end of the link was occasionally absent. Greedy and subsequently non-greedy patterns did not handle all observed cases reliably. The final approach used a small parenthesis-aware parser: starting at the opening parenthesis of a link destination, it tracked the nesting depth until the corresponding closing parenthesis was found. This directly represented the structure being parsed and proved more robust than continuing to expand the regular expression.

Answer formatting presented a related challenge. The answer could appear in a separate Markdown section or be attached to the fourth question, sometimes alongside tables or additional formatting. Answer headings also varied, and the word “answer” occasionally appeared elsewhere in the newsletter. The extraction logic was therefore adapted to the observed structural variations using a combination of regexes, rather than relying on a single fixed heading.

### 2.2.2. URL resolution and cleaning

The extracted URLs required normalisation. More recent issues used *Morning Brew* tracking links that redirected to the underlying article or GIF. Following these redirects with ordinary HTTP requests could result in long waits or failures when the destination site was inaccessible. The pipeline therefore obtained the redirect destination from the HTTP `Location` header without following the redirect to download the destination page.

Unnecessary query parameters and fragments were subsequently removed using Python's `urllib.parse` utilities. This eliminated tracking information that was not required for the project and retained the underlying source URL.

### 2.2.3. Quiz schema and full dataset

Each extracted quiz was represented using a structured JSON schema containing:

- `issue_date`: the date of the newsletter issue;
- `source_url`: the URL of the original issue;
- `headlines`: four headline objects, each containing its text and source URL;
- `answer`: the extracted answer text.

The record was first tested on an individual quiz and serialised to JSON before being applied across the historical collection. The schema was deliberately kept independent of any particular machine learning model. In particular, the source-level dataset did not contain a numerical fake-headline index or a model-specific target label. Such information was introduced only when creating the separate ML-ready representation. This separation preserved the source information needed by the eventual frontend application, including the URLs that allow users to inspect the underlying articles, while keeping the canonical data structure independent of how different models would consume it. Entries were stored in `quizzes.json`.

### 2.2.4 Dataset construction

The resulting workflow to construct the `quizzes.json` dataset was:

Morning Brew archive API → Firecrawl acquisition → `archive.json` → quiz extraction and cleaning → `quizzes.json`

Exploratory work initially took place in notebooks. Once the extraction logic had developed sufficiently, it was consolidated into `scripts/ingest.py`, which became the source of truth for the ingestion pipeline. `test_dataset_creation.ipynb` was retained for testing and debugging the functions imported from the script, avoiding the maintenance of separate implementations. The decision to keep the production ingestion logic in a single script reflected the scale and requirements of the project; a more elaborate package structure was not considered necessary.

## 2.3. Error and Exceptions Handling

Running the ingestion pipeline across the archive initially produced numerous exceptions, many of which stemmed from recurring formatting differences rather than genuinely unique cases. The full ingestion loop was configured to catch and record processing failures in `exceptions.json`, including traceback information, and continue processing the remaining issues. This prevented a single anomalous newsletter from requiring a complete restart and made it possible to investigate failures after the run had completed.

The resulting development process prioritised errors that affected large numbers of issues and could be corrected through general improvements to the parser. As these were resolved, the remaining failures increasingly represented genuine historical edge cases. The number of exceptions fell from approximately 158 from the initial full ingestion to a small number of anomalies that could be handled more proportionately through explicit exclusions or manual reconstruction.

This approach avoided prematurely complicating the general ingestion logic to accommodate every unusual edition. Where a case was sufficiently isolated, a complete corrected quiz record was added through `manual_quiz_additions.json` rather than introducing another special case into the parser. The unusual bulleted quiz published on 2022-06-30, for example, was reconstructed manually. Keeping complete records for such exceptions made the intervention explicit and prevented a correction from depending on incidental parser behaviour. The entries in `manual_quiz_additions.json` were than added to `quizzes.json` at the end of the ingestion loop.

Two further files, `known_issues_outstanding.json` and `known_issues_resolved.json`, were used to track validation findings. Each issue could be documented and moved from the outstanding file to the resolved file once its correction had been made. This provided an auditable record of historical anomalies rather than leaving them buried in undocumented changes to the source code.

## 2.4. Dataset Validation and Subsequent Corrections

### 2.4.1. Structural, content and URL validation

Validation was treated as a separate stage from error handling. A pipeline can execute without raising an exception while still producing incorrect text, malformed URLs or an incorrectly identified answer. Consequently, the dataset was checked for both structural violations and suspicious content.

Structural checks covered the expected fields, valid dates, exactly four headlines per quiz, the presence of headline text and URLs, answer information, duplicate dates and headlines, and sensible URL structure. The expected relationship between fake headlines and GIF links was also checked where applicable.

Content-level anomaly checks sought issues that could survive these structural checks. These included abnormally short or long headlines and answers, leftover Markdown, leading or trailing whitespace, embedded newlines and tabs, non-breaking spaces, suspicious Unicode characters, remnants of numbered-list formatting, malformed URLs and fragments of tracking information. The checks were intended to identify potentially corrupted content without assuming that every deviation from an expected pattern was necessarily an error.

URL validation was deliberately conservative. A URL that could not be accessed from the current environment was not automatically considered invalid: paywalls, regional restrictions, HTTP 403 or 451 responses, and timeouts could affect otherwise legitimate historical links. Conversely, a request returning a successful response was not sufficient to establish that the URL had been extracted correctly. Validation therefore combined URL structure, selected HTTP checks and inspection of suspicious outputs rather than relying on a single reachability test.

Having run the automated checks, a sample of 30 quizzes, distributed approximately evenly across the dataset's historical range, was also inspected manually. This identified a small number of additional issues, including formatting artefacts and inaccessible or paywalled links. The results supported the general extraction approach, while reinforcing the need to distinguish genuinely malformed data from historical sources that were simply no longer accessible.

The automated and manual checks improved the reliability of the dataset, but they did not identify every defect. A subsequent full-dataset review later in the project exposed errors that had passed the earlier validation process.

### 2.4.2. Repairing historical source links

Several extracted article and GIF links were no longer reachable. Approximately 19 links required investigation or replacement. The objective was to preserve the original quiz and headline, replacing only the unusable source link where a suitable alternative could be found.

Two lightweight automation experiments informed this work. The first used an LLM to generate search terms from a headline, queried Giphy through its API and returned candidate GIFs. Although technically functional, the approach was abandoned in favour of manual selection. The generated queries often interpreted headlines too literally, failing to capture the humorous context that made a reaction GIF appropriate. Giphy's results were also frequently unrelated to the intended joke. Finding a suitable GIF required iterative searching and visual judgement, making the task poorly suited to the proposed automated workflow (see `GIF_link_replacements.ipynb`).

Finding replacement article links was more amenable to partial automation. A lightweight agent was built using the OpenAI Agents SDK, with a web-search function tool that allowed it to search for articles related to a supplied headline and propose replacement URLs. The candidates were then reviewed manually before the dataset was updated. In one instance no suitable alternative articles appeared to exist, so the Wayback Machine was used to locate an archived version of an article instead. The agent was not given the capability to automatically replace the headline links, both as this would have added complexity and each link would need to be checked regardless so it made sense to inspect the results and add an appropriate link manually.

The experiment highlighted two practical issues when using agents in a loop. First, intermittent HTTP 403 errors from the search service could lead to repeated tool calls if the failure was returned to the agent as an ordinary tool result. Configuring the function tool with `failure_error_function=None` allowed exceptions to propagate to the calling code, where they could be handled explicitly. Second, the agent initially continued searching after finding a suitable replacement. Adding a clear stopping criterion to the instructions reduced these unnecessary calls.

The article-search experiment was effective, although a simpler programmatic search based directly on the headline might have achieved much of the same result without an LLM. The results had already been produced by the time this was realised so the agent output was still implemented but a non-agentic solution would be considered for such a task in future.

### 2.4.2. Late discovery of dataset defects

After most model training runs had already been completed, the entire dataset was examined using an LLM-assisted review. This surfaced additional errors, including a bug in the ingestion code that truncated headlines beginning with the characters `1`, `2`, `3` or `4`. It also exposed typographical errors and source-data artefacts that had not been detected by the earlier structural checks or manually sampled inspection.

These findings required a further round of corrections. They demonstrated that successful ingestion, schema validation and spot-checking were not sufficient to establish that every headline had been extracted faithfully. In particular, the truncation bug was a systematic implementation defect rather than a collection of independent source anomalies, while other findings originated in the newsletter content itself or in how that content had been represented in Markdown.

Representative examples of the issues and their treatment are given below.

| Issue category                                 | Example                                                                                                                                                                    | Resolution                                                                             |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Systematic extraction bug                      | Headlines beginning with `1`, `2`, `3` or `4` were truncated by the ingestion code.                                                                                        | Corrected the extraction logic so the headline text was preserved.                     |
| Character-encoding corruption                  | The 2020-02-08 edition contained text such as `18.3Â°C (65Â°F)`. The 2022-06-30 edition included corrupted ellipsis and apostrophe characters, such as `â€¦` and `â€™`. | Replaced the corrupted sequences with the intended Unicode characters.                 |
| Missing spaces around formatted text and links | The 2020-09-05 edition contained `Tenet_120 times`; other examples included missing spaces in the 2021-05-13 and 2024-06-06 editions.                                  | Corrected the extracted text and spacing.                                              |
| Malformed Markdown remnants                    | The 2025-03-20 edition contained malformed emphasis delimiters around *The Shawshank Redemption*. The 2025-11-13 edition contained literal backslashes in a headline. | Removed the unwanted delimiters and backslashes while retaining the intended headline. |
| Source-data typographical errors               | The 2024-03-21 headline used an incorrect closing quotation mark; the 2024-05-09 headline omitted a possessive apostrophe.                                              | Corrected the affected characters and punctuation.                                     |

These examples illustrate why the final quality-control process needed to consider the content itself, not just whether it satisfied the expected JSON schema. Some defects were best addressed in the general extraction logic, while isolated typographical errors were more appropriately corrected explicitly.

## 2.5. Final Dataset and ML-Ready Transformation

Following extraction, exclusions, manual reconstruction, link correction and validation, the source-level dataset comprised **337 quizzes**. The canonical records were stored in `quizzes.json`, with four headline text-and-URL pairs and the original answer text for each quiz. The raw scraped issues remained available in `archive.json`, while exceptional reconstructed or corrected records were maintained in `manual_quiz_additions.json`.

The model-ready dataset was then generated as a separate transformation from `quizzes.json`. Each record retained the quiz date and four headline texts, together with a zero-based index identifying the fake headline:

```json
{
  "date": "YYYY-MM-DD",
  "headlines": [
    "Headline one",
    "Headline two",
    "Headline three",
    "Headline four"
  ],
  "answer": 2
}
```

The actual headline text and answer index vary by quiz; the example above illustrates the schema only. Source URLs and answer prose were omitted from this representation because they were not required for the core prediction task.

The fake-headline index was primarily derived based on the presence of `giphy` in the headline URL as the fake headline almost always linked to a Giphy URL. Only two quizzes required explicit exceptions because their fake headlines did not have a Giphy link. These cases were handled directly in the answer-identification function rather than introducing a more complicated text-matching system to cover two exceptions. This was much simpler than either a programmatic or LLM based method attempting to match the answer field from `quizzes.json` to the correct fake headline. 

The model-ready dataset was stored in `ml_dataset.json`. This maintained a distinction between the canonical quiz-level dataset and the representations required by individual models. For example, a headline-level classifier could flatten the four headlines into individual examples, whereas a model prompted with the full quiz could process all four headlines together. Such differences belong in model-specific preprocessing rather than in the acquisition pipeline.

An important consequence is that any headline-level train, validation and test split must be made at the quiz level before flattening. Otherwise, headlines from the same quiz could appear in both training and testing data, introducing leakage and overstating generalisation performance.

## 2.6 Summary

The completed data acquisition and preparation workflow combines programmatic issue discovery, Firecrawl-based acquisition, a persistent Markdown cache, deterministic quiz extraction, URL resolution, explicit handling of historical exceptions and layered validation. The principal design choices were to avoid unnecessary complexity in the ingestion code, use the observed structure of the newsletter wherever possible, retain source information separately from model-specific labels, and manage genuine one-off anomalies through documented manual corrections.

The subsequent full-dataset audit also established an important limitation of the original validation strategy: structural correctness and successful execution do not guarantee faithful extraction of every headline. Correcting the truncation bug and source-data anomalies was therefore necessary to establish the final dataset as a defensible basis for evaluation.

The resulting artefacts - `archive.json`, `quizzes.json`, `ml_dataset.json`, `manual_quiz_additions.json` and the associated exception and validation records - separate raw source material, canonical quiz data, model-ready targets and explicit historical interventions. With the corrected dataset established, the next stage is model development and evaluation, using consistent quiz-level data splits and a clearly identified dataset version for comparable results.

# 3. Modelling Methodology

3.6. Fine-tuned Encoder-only Transformer (DistilBERT)
3.6.1. Headline-level Classification
3.6.2. Quiz-level Classification Using Concatenated Headlines
3.6.3. Quiz-level Classification Using a Shared Scorer
3.7. Fine-tuned Decoder-only Transformer (Llama 3.2 3B)
3.8. Frontier LLM Evaluation

## 3.1. Overview of Modelling Approaches

A range of modelling approaches was selected to investigate the effectiveness of different machine learning techniques for identifying fabricated headlines. The selection progressed from simple statistical baselines through traditional machine learning and neural networks to pretrained transformer models and frontier LLMs. This provided an opportunity to compare approaches of increasing complexity and capability, while also investigating the potential benefits of pretrained language representations.

The approaches investigated are outlined below.

- **Baseline models**: Two simple baselines were established: uniform random selection and majority-position prediction. These provide reference points for determining whether more sophisticated models can achieve meaningful improvements over chance and the exploitation of answer-position distributions alone.

- **Traditional machine learning**: Logistic Regression (LR) was selected as a relatively simple and computationally efficient approach to headline classification, providing a conventional machine learning starting point. Two variants were investigated using different representations of headline text. TF-IDF provides a conventional approach based on word and phrase frequencies, while sentence embeddings generated by all-MiniLM-L6-v2 provide a more semantically informed representation. Comparing these approaches allows the value of semantic text representations to be investigated while keeping the underlying classification algorithm consistent.

- **Vanilla neural network + sentence embeddings**: A multilayer perceptron (MLP) was selected to investigate whether a nonlinear classification model could extract more useful information from the sentence embeddings than LR. This also provides a relatively simple neural network comparison before introducing pretrained transformer architectures.

- **Fine-tuned pretrained encoder-only transformer**: DistilBERT was selected as a pretrained transformer architecture widely used for natural language processing and text classification. It is a smaller, more computationally efficient variant of BERT, making it a reasonable choice for a relatively straightforward classification task and a limited training dataset. Its pretrained language representations also offer the potential to capture contextual information beyond that available from fixed sentence embeddings.

- **Fine-tuned pretrained decoder-only transformer**: Llama 3.2 3B was selected as an open-weight autoregressive language model, providing an opportunity to investigate whether a generative architecture could learn to perform the task. Its substantially larger parameter count also represents a step up in model scale from the encoder-based approaches. The availability of its model weights and support for parameter-efficient fine-tuning made it a suitable candidate for this investigation.

- **Frontier LLMs**: Four models were selected to investigate the capabilities of more advanced proprietary language models: GPT-5 nano, GPT-6 Astra, Claude Haiku 4.5 and Claude Fable 5.1. These comprised two models from each of OpenAI and Anthropic, with a smaller, less expensive option and a more capable, larger option (the most advanced available at the time of evaluating) from each provider. Their inclusion provides a comparison between models specifically trained for the task and general-purpose language models with substantially greater pretrained capabilities.

The following sections describe the methodology and implementation of each approach in more detail. For each model section, the  bracketed terms in the title are what the specific models will be referred to as in subsequent model comparison.

## 3.2. Experimental Framework

The modelling experiments were designed to evaluate the ability of different machine learning approaches to identify the fabricated headline within a single quiz. Each quiz consists of four headlines, of which exactly one is fabricated. The task is therefore formulated as a four-way selection problem, with the objective of identifying the correct headline rather than independently classifying each headline in isolation. Zero-based indexing of answers (0–3) was maintained for all models, with the exception of the decoder-only autoregressive models, for which answers were labelled 1–4. This was intended to avoid introducing unnecessary ambiguity around an answer labelled 0 in a natural-language prompt. Answers will be referred to as zero-base indexed throughout the report unless specified otherwise.

### 3.2.1. Evaluation metric and prediction

The primary evaluation metric was quiz-level accuracy, defined as the proportion of quizzes in the held-out test set for which the model correctly identified the fabricated headline in each quiz. This ensures that all modelling approaches are assessed against the same underlying task, irrespective of how their predictions are generated.

For models that assign a score or probability to each headline individually, the predicted fabricated headline was taken to be the one with the highest score within each quiz. For models trained to make quiz-level predictions directly, the predicted answer index was used instead. In both cases, a prediction was counted as correct only when the predicted headline matched the known fabricated headline.

Where models produced probabilities, the confidence associated with a prediction was defined as the probability assigned to the selected headline. These values were treated as model confidence scores rather than assumed to represent calibrated probabilities of correctness. For example, a prediction made with a confidence of 0.90 would not necessarily be expected to be correct 90% of the time. The relationship between confidence and prediction correctness, including the extent to which confidence was informative of model performance, was therefore considered separately during the results analysis.

### 3.2.2. Dataset splitting

The dataset was divided into training, validation and test sets at the quiz level, before any model-specific transformations, such as flattening quizzes into individual headlines. This ensured that headlines belonging to the same quiz could not appear across different splits, preventing information from a single quiz from being shared between training and evaluation data.

The target split proportions were 60% training, 20% validation and 20% test, providing 203, 67 and 67 quizzes respectively. This configuration was used for models requiring a validation set, allowing training progress to be monitored and model selection to be informed by performance on data not used for parameter fitting.

For models that did not require a separate validation set, the training and validation portions were combined, giving an 80% training and 20% test split (270 and 67 quizzes respectively). The same 67-quiz test set was retained across all experiments, enabling direct comparison of their predictive performance.

The splits were distributed systematically across the chronological dataset using a repeating allocation pattern, rather than assigning contiguous blocks of quizzes to each split. For models requiring a validation set, the pattern allocated three quizzes to training, followed by one to validation and one to testing, repeated across the dataset from beginning to end chronologically. For models not requiring a validation set, the validation allocation was instead assigned to training, giving four training quizzes followed by one test quiz. This ensured that each split was distributed across the full time period covered by the dataset, rather than having training, validation and test data concentrated in different chronological periods.

The distribution of fabricated headline positions was checked across the resulting splits and found to be sufficiently similar to the overall dataset distribution. The splits were not designed to test performance on future quizzes specifically; instead, the objective was to evaluate model performance across the full range of available data. This was considered appropriate given that there was no particular reason to expect substantial changes in the characteristics of quizzes over the period covered by the dataset.

The test set was kept separate from model training and selection throughout the experiments and used only for final evaluation. This provided a common, held-out basis for assessing the generalisation performance of the different approaches.

## 3.3. Baseline Models

Two simple baselines were established to provide reference points for evaluating the performance of the trained models. These represent two different levels of predictive ability: selecting a fabricated headline entirely at random, and exploiting the distribution of fabricated headline positions within the dataset.

### 3.3.1. Uniform random baseline

The uniform random baseline selects one of the four headlines at random for each quiz, with an equal probability of selecting any position. As there is exactly one fabricated headline per quiz, the expected accuracy of this approach is 25%.

To establish the baseline performance, a script was used to evaluate the held-out test set over 100 runs. For each quiz, a random index between 0 and 3 was generated and compared against the known fabricated headline position. The accuracy was calculated for each run, and the mean accuracy across all runs was taken as the baseline result.

This produced a mean test accuracy of **24.55%**, consistent with the expected performance of 25%.

### 3.3.2. Majority-position baseline

The majority-position baseline exploits the possibility that fabricated headlines may not be distributed equally across the four available positions. Rather than selecting a position randomly, this approach always predicts the position that occurs most frequently as the fabricated headline in the training data.

The most common fabricated headline position in the 80% training split was index 3 (the fourth headline). The baseline therefore predicted index 3 for every quiz in the held-out test set, without considering the headline content.

This produced a test accuracy of **28.36%**, providing a reference point for assessing whether the trained models learned meaningful information from the headline content beyond simply exploiting the distribution of answer positions.

## 3.4. Logistic Regression

Two LR classifiers were trained using different representations of headline text: TF-IDF features and pretrained sentence embeddings. In both cases, the classifiers were trained to distinguish between real and fabricated headlines.

### 3.4.1. TF-IDF Features (TF-IDF + LR)

The first approach used TF-IDF to convert headline text into numerical feature vectors. TF-IDF represents each headline according to the words and phrases it contains, assigning greater weight to terms that are relatively distinctive across the dataset and lower weight to terms that occur frequently across many headlines.

The vectoriser was configured to retain a maximum of 5,000 features, incorporating both individual words (unigrams) and two-word sequences (bigrams). Stop words were retained rather than removed as it was considered that in short headlines they could be part of meaningful names or phrases.

A LR classifier was trained using the resulting feature vectors and their corresponding binary headline labels. The classifier produced probabilities for the real and fabricated classes. The probabilities for the fabricated class were used to determine the predicted fabricated headline by selecting the highest value within each quiz set.

On the held-out test set, this approach achieved an accuracy of **43.28%** (29 out of 67 quizzes).

### 3.4.2. Sentence Embeddings (MiniLM + LR)

The second approach replaced the frequency-based TF-IDF representation with dense sentence embeddings generated using the pretrained all-MiniLM-L6-v2 model. This model converts each headline into a numerical vector intended to capture its semantic meaning, rather than representing it solely through the frequency of individual words and phrases.

Embeddings were generated for the training and test headlines using the pretrained model. A LR classifier was then trained on the training embeddings and their corresponding binary labels. As with the TF-IDF approach, the classifier produced probabilities for the real and fabricated classes, and the predicted fabricated headline was selected in the same way based on highest probability of being fabricated in a quiz.

On the held-out test set, this approach achieved an accuracy of **47.76%** (32 out of 67 quizzes).

## 3.5. Vanilla Neural Network (MiniLM + MLP)

A MLP was trained using the sentence embeddings generated by all-MiniLM-L6-v2. This retained the same text representation as the sentence-embedding LR approach, but replaced the linear classifier with a neural network capable of learning nonlinear relationships between the input features and headline labels.

The network consisted of three fully connected linear layers. The first layer mapped the 384-dimensional input embeddings to 128 neurons, followed by a ReLU activation. The second layer contained 64 neurons, also followed by a ReLU activation. The final layer mapped these to a single output logit for each headline.

The embeddings were converted into PyTorch tensors for training. The validation set was used to monitor model performance during training and support early stopping. The model was trained using binary cross-entropy loss with logits (`BCEWithLogitsLoss`) and the Adam optimiser, with a learning rate of 0.001. Training was conducted in batches of 32, with the training data shuffled between epochs, for a maximum of 20 epochs.

Early stopping was implemented using validation loss. The model weights were saved whenever the validation loss improved, and training was stopped if the loss failed to improve for five consecutive epochs. The saved weights corresponding to the lowest validation loss were retained for evaluation. To assess the effect of random initialisation on performance, the experiment was repeated ten times using different random seeds.

For each headline, a trained network produced a raw output logit. Within each quiz, the headline with the highest logit was selected as the predicted fabricated headline.  Test accuracy across the ten runs ranged from 43.28% to 47.76%, with a mean accuracy of **46.42%**. In addition, the predicted probabilities determined by applying a sigmoid to the output logit for each headline were averaged across the ten runs, and the highest mean probability of belonging to the fabricated class was used to select the predicted headline within each quiz. This produced an accuracy of **46.27%** (31 out of 67 quizzes). The accuracy of the probability-averaged predictions was very similar to the mean accuracy across individual runs, indicating that combining predictions across different initialisations did not materially change overall performance. The latter value will be taken as the reported accuracy of the model.

## 3.6. Fine-tuned Encoder-only Transformer (DistilBERT)

DistilBERT was fine-tuned for the fabricated-headline detection task using three different approaches. The first treated each headline as an independent binary classification example, while the subsequent approaches formulated the task as a four-way quiz-level classification problem. These experiments investigated whether modelling the quiz as a whole, rather than classifying headlines independently, could improve performance. 

### 3.6.1. Headline-level Classification (DistilBERT Headline)

The initial approach treated each headline as an independent example, with the objective of classifying it as either real or fabricated. A binary classification head was used with the pretrained DistilBERT model, which was fine-tuned using the training dataset and corresponding binary headline labels.

The initial implementation used a maximum sequence length of 512 tokens. However, this was considerably longer than necessary for the relatively short headlines in the dataset. The maximum sequence length was subsequently reduced to 50 tokens, accommodating all headlines, which had a maximum length of 47 tokens.

Training used the validation dataset to monitor loss and implement early stopping, with the model achieving its best validation loss during the first epoch. The trained model produced logits for the real and fabricated classes, which were converted into probabilities using a softmax function across the pair of logits. The probability assigned to the fabricated class was then used to determine the predicted fabricated headline within each quiz, selecting the highest value across the four headlines.

On the held-out test set, this approach achieved an accuracy of **46.27%** (31 out of 67 quizzes).

### 3.6.2. Quiz-level Classification Using Concatenated Headlines (DistilBERT Concat)

The second approach reformulated the task as a four-way classification problem, with the objective of predicting the position of the fabricated headline directly. Rather than processing each headline independently, all four headlines within a quiz were concatenated into a single input sequence, separated by the model's separator token. This method was trialled to understand whether giving the model the context of the rest of the quiz could improve its performance.

The classification head was adapted to output four classes, corresponding to the possible positions of the fabricated headline. The model was then fine-tuned using complete quizzes and their corresponding fabricated headline positions, with the general training approach retained from the headline-level experiment.

The best performance was found to occur at the end of epoch 3. This approach achieved an accuracy of **28.36%** (19 out of 67 quizzes) on the held-out test set. During training, the model exhibited substantial positional bias, with predictions collapsing onto particular headline positions (0 and 3) rather than being distributed across all four. Training performance also increased considerably more than validation performance, indicating overfitting on position rather than headline content.


### 3.6.3. Quiz-level Classification Using a Shared Scorer (DistilBERT Shared)

The poor performance and positional bias observed with DistilBERT Concat motivated a further change in architecture. Rather than concatenating the headlines into a single input, the next approach retained separate headline inputs and applied the same scoring network to each one. This produced an individual score for each headline, with the four scores subsequently compared to identify the predicted fabricated headline.

Using the same scoring network for all four headlines meant that the classification architecture did not contain separate trainable weights associated with individual headline positions. Training was structured around complete quizzes, with a custom scoring architecture and collate function implemented to accommodate the grouped inputs and corresponding labels. A cross-entropy loss was calculated using the four scores within each quiz and the known position of the fabricated headline. Other training settings were broadly retained from the preceding quiz-level approach.

Unlike the concatenated approach, the headlines were not processed jointly through the transformer's self-attention mechanism. Consequently, the model could not directly learn relationships between headlines through cross-headline attention, although it retained the ability to score each headline using its contextual representation.

This approach achieved an accuracy of **49.25%** (33 out of 67 quizzes) on the held-out test set, with the best validation loss occurring during the first epoch. The shared scoring architecture also produced predictions across a more balanced distribution of headline positions than the concatenated approach.

## 3.7. Fine-tuned Decoder-only Transformer (Llama 3.2 3B + QLoRA)

Llama 3.2 3B was selected as an open-weight, decoder-only autoregressive language model, providing an opportunity to investigate a generative approach to the fabricated-headline detection task. Unlike the encoder-only models, which were trained to classify headlines, Llama was fine-tuned to identify the fabricated headline from a natural-language prompt containing all four headlines in a quiz.

Due to the model's size, parameter-efficient fine-tuning was performed using Quantised Low-Rank Adaptation (QLoRA), combining 4-bit quantisation of the base model with Low-Rank Adaptation (LoRA). Quantisation reduced the memory required to load the model, while LoRA introduced small, trainable adapter matrices into selected layers. This allowed the model to be adapted to the task without updating the original model weights, substantially reducing the memory requirements for training. Approximately 18 million adapter parameters were trainable, while the original model parameters remained frozen.

Each training example consisted of a complete quiz presented as a prompt, asking the model to identify which of the four headlines was fabricated. Answers were labelled 1–4, rather than using the zero-based indexing adopted for the other models, to provide a more natural response format for a language model. An example prompt is shown below:

```text
Identify which of the four following headlines is fake:

1. [First headline]
2. [Second headline]
3. [Third headline]
4. [Fourth headline]

Answer: [Answer position]
```

The model was trained for three epochs without early stopping. Training and validation loss indicated divergence towards the end of the second epoch, suggesting that further training was unlikely to improve generalisation. Consequently, the checkpoint from the second epoch was selected for evaluation.

For inference, the model was fed prompts with the same structure as that used for training but with the answer index left blank. The model's output logits were then examined for the tokens corresponding to the four possible answers (1–4). Rather than relying on free-form generated responses, the answer token with the highest logit among these four options was selected as the prediction. This ensured that the model's output was restricted to the four possible headline positions.

On the held-out test set, Llama 3.2 3B achieved an accuracy of **56.72%** (38 out of 67 quizzes).

## 3.8. Frontier LLM Evaluation

Four general-purpose frontier language models were evaluated to compare their performance with the task-specific models. These comprised GPT-5 nano and GPT-6 Astra from OpenAI, and Claude Haiku 4.5 and Claude Fable 5.1 from Anthropic. Two models from each provider were selected to include both smaller, lower-cost models and the most capable model at the time of evaluation. Unlike the preceding models, these were evaluated without task-specific fine-tuning.

Each model was given a natural-language prompt containing all four headlines and asking it to identify the fabricated headline, following the same structure used to fine-tune and evaluate Llama 3.2 3B. Structured outputs were used to constrain the response to one of the four possible answer indices (1–4), allowing predictions to be extracted consistently without relying on free-form generated text. All four models were evaluated on the same held-out test set of 67 quizzes, with each quiz evaluated once per model.

The resulting test accuracies are summarised in Table X.

| Provider | Model | Test accuracy |
|---|---|---:|
| OpenAI | GPT-5 nano | 40.30% |
| OpenAI | GPT-6 Astra | 88.06% |
| Anthropic | Claude Haiku 4.5 | 59.70% |
| Anthropic | Claude Fable 5.1 | 88.06% |

GPT-6 Astra and Claude Fable 5.1 achieved the highest accuracy, both correctly identifying the fabricated headline in 88.1% of the test quizzes (59 out of 67).

## 3.9. Summary of Modelling Results

Following the dataset corrections described in Section 2.4.2, all models were retrained or re-evaluated using the corrected dataset. The results reported throughout this section use the corrected dataset and represent the final results for each model. The resulting accuracies were generally close to those obtained before the corrections, with differences small enough to fall within the variation observed between runs. The only model which displayed different behaviour on samples where data was affected was GPT-5 nano, which changed its prediction from incorrect to correct on instances where the number truncation at the start of the headline was fixed.

Table X summarises the test accuracy achieved by each approach on the held-out test set. The table also includes 95% Wilson score confidence intervals for the observed accuracies, providing an indication of the uncertainty associated with each estimate given the test set size. These intervals should be interpreted as approximate, particularly given the chronological allocation of the test set.

| Approach | Model | Test accuracy | 95% confidence interval |
|---|---|:---:|:---:|
| Baseline | Uniform random | 24.55% | N/A |
| Baseline | Majority position | 28.36% | 18.97%–40.09% |
| Logistic Regression | TF-IDF + LR | 43.28% | 32.10%–55.19% |
| Logistic Regression | MiniLM + LR | 47.76% | 36.25%–59.51% |
| Neural network | MiniLM + MLP | 46.27% | 34.86%–58.08% |
| Encoder-only transformer | DistilBERT Headline | 46.27% | 34.86%–58.08% |
| Encoder-only transformer | DistilBERT Concat | 28.36% | 18.97%–40.09% |
| Encoder-only transformer | DistilBERT Shared | 49.25% | 37.65%–60.94% |
| Decoder-only transformer | Llama 3.2 3B + QLoRA | 56.72% | 44.81%–67.90% |
| Frontier LLM | GPT-5 nano | 40.30% | 29.39%–52.26% |
| Frontier LLM | GPT-6 Astra | 88.06% | 78.17%–93.82% |
| Frontier LLM | Claude Haiku 4.5 | 59.70% | 47.74%–70.61% |
| Frontier LLM | Claude Fable 5.1 | 88.06% | 78.17%–93.82% |

The results show a progression from the baseline and traditional machine learning approaches through to the more capable language models, although performance varied considerably between architectures and individual models. The highest accuracy was achieved by GPT-6 Astra and Claude Fable 5.1, both achieving 88.06% on the held-out test set. The following section examines these results in greater detail and compares the relative strengths and limitations of the different approaches.

# 4. Results Comparison

This section examines the performance of the models on the held-out test set in more detail, comparing their overall accuracy and individual predictions. It also explores patterns of agreement and disagreement between models, potential influences on performance, and the limitations of the results.

## 4.1. Overall Model Performance

The test accuracies presented in Section 3 show considerable variation in performance across the different modelling approaches. The baseline models achieved accuracies of 24.55% and 28.36%, compared with results ranging from 43.28% to 56.72% for the task-specific machine learning and fine-tuned language models. The frontier LLMs showed the greatest variation, with GPT-5 nano achieving 40.30%, Claude Haiku 4.5 achieving 59.70%, and GPT-6 Astra and Claude Fable 5.1 both achieving 88.06%.

The confidence intervals provide some context for the differences between models. In particular, the intervals overlap considerably for many of the traditional machine learning and smaller neural network approaches, making it difficult to draw firm conclusions about relatively small differences in their observed accuracies. The higher accuracies achieved by GPT-6 Astra and Claude Fable 5.1 are more clearly separated from those of the other approaches.

Figure X provides a visual comparison of the individual predictions made by each model across the 67 test quizzes. Correct predictions are shown in green and incorrect predictions in red, allowing patterns of agreement and disagreement to be identified. This illustrates that overall accuracy alone does not capture the extent to which models succeed or fail on the same examples.

![Model predictions compared with the true answers](figures/model_predictions.png)

Figure Y summarises the number of models that correctly identified the fabricated headline in each quiz. This provides a complementary view of the results, showing how consistently the models performed across the test set. Notably, there were no quizzes answered incorrectly by every model, while one quiz was answered correctly by all eleven models. Discussion of why this might be the case is given in the following sections.

![Frequency of correct guesses across all models](figures/frequency_of_correct_guesses_across_all_models.png)

## 4.2. Examples of Strong Model Performance

The quiz answered correctly by all eleven models was dated **2022-12-22** and was as follows:

**Lie:** New study finds eating 12 olives a day could make you a better swimmer  
Real: Spinach causing hallucinations sparks health warning  
Real: Demand for lemons surges as Chinese seek immunity against Covid  
Real: Deputy dressed as Grinch gives onions to speeding drivers

To a human reader, the fabricated headline appears particularly implausible compared with the three genuine headlines, which, while unusual, describe events or claims that are at least conceivable. This makes the unanimous correct prediction somewhat unsurprising. However, TF-IDF + LR has particularly limited capacity to identify this kind of absurdity. It represents text through word and phrase frequencies rather than semantic understanding, so it would not inherently recognise that a headline describes something implausible. Olives also appear nowhere else in the dataset, meaning there was no existing association with the subject that could have influenced its prediction. Nevertheless, TF-IDF assigned the correct headline a probability of 55%, its second-highest confidence across all test predictions. The features responsible for this prediction are unclear, but it demonstrates that the model could identify an apparently absurd headline despite lacking an obvious semantic mechanism for doing so.

Three further quizzes were answered correctly by ten of the eleven models:

**2020-01-18** – DistilBERT Concat was the only model to predict incorrectly.

Real: Yamaha warns musicians not to climb in instrument cases after Ghosn escape  
Real: Sex machine: prolific Galápagos tortoise saves his species  
Real: 20,000 apply to be billionaire’s girlfriend, get free moon trip  
**Lie:** Cash-strapped Men’s Wearhouse now offering free measurements of whatever the hell you want.

**2021-04-15** – TF-IDF + LR was the only model to predict incorrectly.

Real: The ‘Leave Britney Alone’ video was sold as an NFT for over $40,000  
Real: France investigates secret restaurants for Paris elite  
Real: 'World's biggest rabbit' stolen from owner's garden  
**Lie:** Coinbase partners with Pitbull to create ‘Direct Listing Anthem’

**2021-11-11** – DistilBERT Concat was the only model to predict incorrectly.

Real: Man eaten by piranhas after jumping into lake to escape bees  
**Lie:** CNN releases teaser for “Zillow debacle” special hosted by Property Brothers  
Real: A man donated his body to science and then a company sold $500 tickets to his dissection  
Real: Missing girl is rescued after using hand signal from TikTok

The first of these examples appears to contain a relatively conspicuous fabricated headline, whereas the latter two are less immediately distinguishable. DistilBERT Concat was responsible for two of the three incorrect predictions. Given its poor overall performance as it appears to arbitrarily predict based on position alone rather than headline content, excluding this model leaves all ten remaining models correct on both of those quizzes. The remaining quiz was predicted incorrectly by TF-IDF + LR which was the second worst performing model, although its overall performance was less statistically significant than DistilBERT concat. These examples also illustrate that high agreement between models does not necessarily indicate that they are identifying fabricated content through the same reasoning.

An additional observation concerns the two headlines in the test set beginning with "New study finds". The first was the quiz answered correctly by all eleven models shown above. The other, dated 2022-11-10, was also fabricated and was correctly identified by eight of the eleven models.

An examination of the training data revealed nine other headlines containing the phrase "new study" in the neural network training set. Five were fabricated and four were genuine. More notably, the fabricated headlines generally began with "New study finds", whereas the genuine headlines tended to end with ", new study finds" (or a similar formulation such as "new study reveals"). Both test headlines began with "New study finds" and were fabricated.

This suggests that the models may have learned an association between the phrase's position in a headline and whether it was fabricated. The fact that both test examples followed the same pattern as the fabricated training examples provides a plausible explanation for their relatively high detection rates. It also illustrates how models can exploit patterns in the dataset that may not represent meaningful indicators of factual accuracy. The observation should nevertheless be treated cautiously, given the small number of examples involved.

## 4.3. Prediction Patterns and Model Behaviour

The classification reports and confusion matrices showed some variation in performance across the four headline positions, although no consistent positional pattern was evident across most models. The correct predictions were distributed relatively unevenly across positions, with 19, 18, 17 and 13 correct predictions for positions 3, 1, 0 and 2 respectively. However, given the small test set and differences in the number of fabricated headlines appearing in each position, it is difficult to establish whether these variations reflect meaningful model preferences.

DistilBERT Concat was the clearest exception, exhibiting a strong positional bias by concentrating its predictions on positions 0 and 3. This was consistent with its comparatively poor test accuracy and suggests that the model had overfitted on  position-dependent patterns rather than reliably identifying fabricated headline content. Other models showed less pronounced differences between positions, with no clear evidence that any particular position consistently provided an advantage.

## 4.4. Confidence and Uncertainty

Confidence scores provide an indication of how strongly each model favoured its predicted answer. These scores were only determined for models excluding the frontier LLMs as direct model logit outputs are not available for frontier LLMs. For the headline-level classifiers, confidence was taken as the fake-class probability assigned to the selected headline. For the quiz-level classifiers, it was the probability assigned to the predicted position among the four possible answers. Llama QLoRA confidence was derived from the relative probabilities of the four answer tokens. Although these scores all represent the model's confidence in its selected answer, they are not calculated identically. In particular, headline-level classifiers evaluate each headline independently, whereas quiz-level classifiers directly compare the four possible answers.

Mean confidence was generally higher for correct predictions than incorrect ones, although the differences were relatively modest. MiniLM + LR showed the largest positive difference (7.04 percentage points), followed by DistilBERT Headline (4.39 percentage points) and Llama QLoRA (4.36 percentage points). DistilBERT Concat was the exception, with mean confidence higher for incorrect predictions by 4.02 percentage points. This is consistent with its poor overall performance and suggests that its confidence scores were not a reliable indication of whether its predictions were correct.

ROC AUC was used to assess how well confidence scores distinguished correct from incorrect predictions. A value of 0.5 indicates no ability to distinguish between the two, while higher values indicate that correct predictions tend to receive higher confidence. MiniLM + LR achieved the highest ROC AUC (0.679), followed by DistilBERT Headline (0.669) and MiniLM + MLP (0.636). These results suggest some ability to distinguish more reliable predictions, but the values indicate only modest discrimination. TF-IDF + LR and Llama QLoRA both achieved 0.581, while DistilBERT Concat scored 0.356, indicating that its confidence tended to be higher for incorrect predictions. Overall, confidence provided a limited indication of prediction reliability across most models.

The distributions of confidence scores provide a further illustration of these patterns, as shown below in Figure X. For TF-IDF + LR, MiniLM + LR, MiniLM + MLP and DistilBERT Headline, the highest-confidence predictions formed distinct right-hand tails, consisting entirely of correct predictions. The separation was less pronounced for MiniLM + MLP, where the tail extended only slightly beyond the main distribution. This suggests that, despite the generally modest ROC AUC scores, some models were able to identify a small number of predictions for which they had particularly strong and justified confidence. Otherwise, correct and incorrect predictions overlap quite broadly over the range of confidence for each model.

![Distributions of confidences and predictions](figures/distribution_of_confidences_and_predictions.png)

Expected Calibration Error (ECE) was also calculated to assess how closely confidence scores corresponded to observed prediction accuracy. Lower ECE indicates better calibration, with confidence more closely matching the proportion of correct predictions. DistilBERT Shared achieved the lowest ECE at 5.1%, followed by Llama QLoRA at 7.9% and TF-IDF + LR at 8.2%. DistilBERT Headline had the highest ECE at 22.9%, indicating the greatest discrepancy between confidence and observed accuracy. The calibration results varied across models, with some showing a tendency towards underconfidence and others overconfidence at different confidence levels.

These calibration results should be interpreted cautiously. ECE was calculated using only 67 test predictions per model, and dividing these into confidence bins resulted in relatively few observations in some bins. Consequently, the estimates are sensitive to individual predictions and the choice of bin boundaries. Furthermore, differences in how confidence was generated across model architectures make direct comparisons of calibration less straightforward. The results therefore provide an indication of confidence behaviour on this test set rather than strong evidence that one model is inherently better calibrated than another.

## 4.5. Discussion and Limitations

The results demonstrate that most modelling approaches were able to identify fabricated headlines substantially more accurately than random guessing. Excluding DistilBERT Concat, every model achieved an accuracy well above the uniform random baseline of 24.55%, including the relatively simple TF-IDF + LR classifier at 43.28%. This suggests that the dataset contains patterns that can be exploited, even without particularly complex models. The experiments and subsequent investigation did not establish precisely which features or patterns account for this performance, with the exception of the phrase "New study finds", which was identified as a possible dataset-specific indicator that may have influenced some predictions.

The results also show that increasing model complexity did not consistently translate into better performance. Traditional machine learning and smaller neural network approaches generally achieved similar accuracies, with sentence embeddings providing some improvement over TF-IDF + LR. MiniLM + MLP did not achieve a comparable improvement over the underlying MiniLM + LR classifier. The DistilBERT experiments further demonstrated the importance of model architecture and task formulation. Headline-level classification and the shared scoring approach achieved broadly comparable results, while the concatenated headline approach performed considerably worse. The shared scorer achieved the best accuracy of the three configurations, suggesting that scoring headlines individually while training on complete quizzes may have led to better performance, but this cannot be definitively concluded given the small dataset. Llama 3.2 3B, fine-tuned using QLoRA, achieved higher accuracy than the other task-specific models.

The evaluation did not include baseline assessments of the pretrained transformer models before task-specific fine-tuning. Consequently, it is not possible to establish how much of the observed performance was attributable to fine-tuning itself, as opposed to capabilities or information already present in the pretrained models. For the generative Llama 3.2 3B model, evaluating the pretrained model on the same task before QLoRA fine-tuning would have provided a useful direct comparison. For DistilBERT, a comparable investigation would require evaluating the pretrained encoder with a separately trained prediction head, without updating the encoder weights. These comparisons could have helped establish the contribution of task-specific fine-tuning, although they would not necessarily establish whether any existing capabilities resulted from exposure to relevant information during pretraining.

The frontier LLM results showed the largest variation in performance. GPT-6 Astra and Claude Fable 5.1 achieved the highest overall accuracy at 88.06%, substantially outperforming the other models. However, this result requires an important qualification when considered alongside the dates of the headlines. The stated training data cut-off for GPT-6 Astra was 30th April 2026, while that for Claude Fable 5.1 was June 2026. When evaluated on the seven quizzes dated after the respective cut-offs, their accuracies fell to 28.57% (2/7) and 42.86% (3/7), respectively. This sharp reduction raises the possibility that their high overall performance was partly attributable to familiarity with headlines encountered during training, rather than solely to an ability to identify fabricated content. Although this does not establish training data leakage, the results are consistent with that possibility and warrant caution when interpreting the overall accuracy figures. The post-cut-off sample is very small, however, and differences in the characteristics or difficulty of these quizzes could also have influenced performance.

Several other limitations should be considered when interpreting the findings. Firstly, the dataset contained 337 quizzes, with only 67 used for final testing. A single prediction therefore has a noticeable effect on overall accuracy, and relatively small differences between models should not necessarily be interpreted as meaningful differences in their underlying capabilities. This is reflected in the considerable overlap between confidence intervals, especially for models with accuracies towards the middle of the observed range. Furthermore, because the test set was allocated chronologically rather than randomly sampled from a broader population, the intervals should be treated as approximate indicators of uncertainty rather than definitive measures of expected performance on future data. The results also reflect performance on this particular dataset and task, rather than establishing how well the models would generalise to other sources or types of fabricated content.

There were also limitations in the frontier LLM evaluation. Each model was evaluated only once on the test set, meaning that the reported accuracies may be affected by stochastic variation and should not be treated as averages across repeated evaluations. In addition, the evaluation did not systematically compare inference costs or latency, which would be relevant when considering their practical use.

Finally, confidence and calibration results were based on the same relatively small test set. The differences observed between models should therefore be treated as indicative rather than conclusive, particularly given the differences in how confidence was generated across architectures. 

Overall, the experiments demonstrate that a range of machine learning approaches can identify fabricated headlines substantially more accurately than random guessing on this dataset, even taking into account the lower bound of the confidence intervals. Frontier LLMs achieved particularly high overall accuracy, but the sharp reduction in performance on post-cut-off quizzes raises questions about the extent to which this reflects generalisable capability rather than potential familiarity with the evaluation data. Further evaluation using larger, independently collected datasets and headlines published after model training would be necessary to investigate this distinction.

# 5. Application

The following section details the underlying rationale and design decisions behind the user facing web application where humans can play the Three Headlines and a Lie game over multiple quizzes from the evaluation test set and ultimately compare their performance against the ML models.

## 5.1. Purpose and design objectives

The application was designed to extend the offline modelling and evaluation work into an interactive format, allowing users to attempt the same headline classification task as the evaluated models. Rather than simply presenting the model results, the intention was to provide a straightforward way for people to participate in the task themselves and see how their performance compares.

A further objective was to collect human performance data to provide an additional point of comparison against the models. Score submission is optional, allowing users to contribute anonymously towards an aggregate human accuracy statistic or, alternatively, submit a score to a public community leaderboard using display initials. This provides an opportunity to build a larger dataset of human performance while allowing users to choose whether their results are publicly displayed. A public leaderboard was seen as a competitive incentive for players.

The interface was therefore designed around a simple gameplay loop, with immediate feedback on answers, clear presentation of progress and results, and minimal barriers to participation. Additional features, including links to the original headline sources, social sharing and explanations of the benchmark models, provide further context without complicating the core quiz experience.

## 5.2. Application architecture and implementation

The application was developed using Next.js and React, with TypeScript for application logic and Tailwind CSS for styling. It is configured as a static web application and hosted on Vercel, with the majority of its functionality, including quiz presentation, answer validation, scoring and interface state management, handled directly within the user's browser.

Quiz content is stored in a JSON file containing the 67 questions from the evaluation test set, together with the headline source links required by the application. The benchmark accuracies from the modelling work are stored separately in a second JSON file and loaded by the application to populate the results comparison. This approach keeps the web application independent of the underlying Python modelling pipeline, with no requirement to run or host machine learning models as part of the application itself.

Supabase, a hosted PostgreSQL database service, provides the persistent storage required for optional score contributions and the community leaderboard. Following a game, submissions are sent directly from the browser to the database, where they remain pending manual approval before being included in the aggregate human performance statistic or public leaderboard. The application also retrieves approved results from the database to populate these features. Supabase is not required for the core gameplay, allowing the quiz to remain functional independently of the score submission and leaderboard functionality. The overall architecture is shown below in Figure X.

```mermaid
flowchart LR
    User[Player]

    subgraph Vercel["Vercel — Static Hosting"]
        Frontend["Exported Frontend<br/>Next.js / React / TypeScript"]
        QuizData["Static Quiz Data<br/>app_quizzes.json<br/>67 questions"]
    end

    subgraph Browser["User's Browser"]
        App["Web Application<br/>Game Logic and UI"]
        Benchmarks["Bundled Model Results<br/>model_results.json<br/>12 benchmark accuracies"]
    end

    Supabase[("Supabase<br/>PostgreSQL Database")]

    User <-->|Play quiz and view results| App

    Frontend -->|Serves application files| App
    QuizData -->|Fetched at runtime| App
    Frontend -.->|Includes at build time| Benchmarks

    App -->|Optional score submissions| Supabase
    Supabase -->|Approved human statistics<br/>and leaderboard entries| App
```

Development was undertaken using an AI-assisted coding approach, with Claude Sonnet 4.6 and Gemini 3.8 Flash used through the Antigravity CLI. Implementation proceeded iteratively, with the application developed and refined through successive coding tasks and reviews. This included the initial gameplay functionality, subsequent additions such as persistent scoring and the community leaderboard, and further refinements to the interface and underlying implementation.

Following implementation, the codebase was also subjected to a separate code review using Claude Sonnet 4.6 in a new Antigravity CLI conversation. This provided an independent assessment of the implementation, with the review findings documented in the project repository for reference.

## 5.3. Gameplay and user interface

The user interface was designed to make the quiz straightforward to understand and play, while providing sufficient feedback and supporting information to make the experience engaging. The application is structured around a series of screens covering the introduction, gameplay, score submission and results, with the main interaction focused on presenting four headlines and allowing the player to identify the fabricated one. Particular attention was given to making answer feedback immediate and visually clear, while keeping transitions between questions smooth and avoiding unnecessary interruptions to gameplay.

### 5.3.1. Landing page

The landing page provides an introduction to the game and acts as the main entry point to the application. It briefly explains the objective of identifying fabricated headlines amongst genuine news headlines, credits Morning Brew as the source of the original headlines, and provides links to the author's LinkedIn and GitHub profiles. The total number of available questions and the minimum number required to complete a game are also displayed, establishing what users can expect before starting.

A collapsible 'About this project' section provides additional background on the dataset and the associated modelling work, as well as a link to the GitHub repo for the project. This allows interested users to explore the context behind the game without making the initial introduction unnecessarily lengthy or distracting from the primary action. The landing page also provides direct access to the community leaderboard, allowing returning users to view approved scores without having to play another game.

The layout and information hierarchy are illustrated in Figure X, which shows the landing page and its principal elements.

![Landing page](figures/landing_page.png)

### 5.3.2. Question presentation and interaction

The gameplay screen presents four headlines for each question, with the player required to identify the fabricated headline. The headlines are displayed in their original order within the source dataset, while the questions themselves are shuffled between games to provide variation in the sequence presented to each player. This allows the same evaluation test set to be reused without presenting every game in an identical order.

Players select an answer by clicking the corresponding headline. Once selected, the answer is locked and immediate feedback is provided through colour coding: the correct headline is highlighted in green, while an incorrect selection is highlighted in red. The player can therefore see both whether their selection was correct and which headline was fabricated. Links to the original article for genuine headlines and the associated GIF for fabricated ones are revealed and displayed below each headline after an answer is selected. This gives players the option to explore the source material should they wish.

A progress indicator and running score are displayed throughout gameplay, allowing players to track their progress and performance. A game consists of a minimum of ten questions, after which players can either finish and proceed to their results or continue answering questions, up to the full set of 67. This provides a relatively short route through the game while allowing users to complete more questions if they wish.

Figure X shows the gameplay interface before an answer has been selected, while Figure Y illustrates the feedback displayed after an answer has been submitted.

![Question before answering](figures/question_before_answering.png)

![Question after answering](figures/question_after_answering.png)

## 5.4. Score submission and community participation

Following gameplay, users are presented with the option to contribute their results to the human performance dataset. This is optional, allowing users to proceed directly to their results without submitting a score. Two forms of contribution are supported. Users can submit their score anonymously to contribute towards the aggregate human accuracy statistic, or provide initials (limited to three characters) to have their result considered for inclusion in the public community leaderboard. Restricting entries to three characters limits the scope for inappropriate or malicious display names while keeping the leaderboard format simple.

Submissions are stored in the Supabase database with a pending status and require manual approval before being included in the aggregate statistic or displayed on the leaderboard. This moderation step provides some control over the quality of submitted data and prevents unreviewed scores from immediately affecting the publicly displayed results.

The community leaderboard is displayed on the final results page, showing approved player scores and allowing users to compare their performance with other participants. It is also accessible directly from the landing page, which means that players can return once their submission has been approved and view the leaderboard without having to complete another game.

Figure X shows the score submission interface, including the options for anonymous contribution and leaderboard participation. The leaderboard itself (as accessed from the landing page) is shown in Figure Y.

![Score submission screen](figures/score_submission_screen.png)

![Community leaderboard](figures/community_leaderboard.png)

## 5.5. Results and model comparison

At the end of a game, the results screen presents the player's final score as the number of correct answers out of the questions attempted, together with their percentage accuracy. The player's performance is then compared against the benchmark results from the modelling work, with the 11 evaluated models plus random baseline and the aggregate human accuracy statistic presented in a ranked table. This allows users to see how their performance compares with the different modelling approaches. There is also a link to a popup page which gives brief descriptions of the different modelling approaches giving users some additional context.

The performance comparison is based on accuracy, with the models ordered from highest to lowest alongside the human result.  The comparison is intended as an accessible presentation of the evaluation results rather than a strictly like-for-like assessment, since individual players may complete different numbers of questions and the human aggregate is based on submitted scores. The results screen also provides access to the community leaderboard and an option to play again.

The results interface is shown in Figure X, including the player's score and the comparison against the benchmark models. A section of the model explanation page is shown in Figure Y.

![Results screen](figures/results_screen.png)

![Model explanation](figures/what_are_these_models.png)

## 5.6. Interface design and accessibility

The visual design uses a restrained editorial style, with a warm colour palette and typography combining Source Serif 4 and Geist. The intention was to give the application a distinctive appearance suited to its news-headline subject matter, while keeping the content itself clear and easy to read. The gameplay screen uses a centred content area, with the headline options presented as distinct, clearly identifiable selections.

The application is responsive, adapting its layout to different screen sizes so that it remains usable on both desktop and mobile devices. Transitions between screens and questions provide visual continuity without interrupting the gameplay flow. Accessibility was also considered in the implementation, including semantic interface elements, appropriate ARIA attributes and support for reduced-motion preferences. These measures help make the application more usable across different devices and user requirements.

## 5.7. Testing

Automated testing was used to check the core application logic, with 42 unit tests covering the gameplay and scoring functionality. These comprised 18 tests for game logic, including question selection and answer handling, and 24 tests covering scoring functionality, including the handling of score submissions and leaderboard data. The tests provide checks on the behaviour of these components independently of the user interface.

Additional development checks included linting and TypeScript validation, both of which passed. These helped identify implementation issues and maintain consistency across the application.

Testing was primarily focused on the underlying logic rather than automated validation of the complete user experience. No browser-based end-to-end tests were implemented, so the full sequence of interactions across the application was not covered by an automated test suite. The application also does not currently have a continuous integration pipeline. Consequently, although the core game and scoring functionality have automated test coverage, this does not constitute exhaustive verification of the application across different browsers, devices and usage scenarios. Given the scope and intended purpose of the application as a portfolio project, this level of testing was considered proportionate, although more extensive browser-based testing and automated integration would be appropriate for a production application.

# 6. Potential Extensions

The project provides a foundation for several areas of further development, particularly through expanding the dataset and improving the repeatability of model training and evaluation. The following sections outline potential extensions to the data ingestion process, modelling pipeline and analysis of model behaviour.

## 6.1. Data Collection and Ingestion

The dataset could be expanded through continuous ingestion of new quizzes as they are published. This would provide additional training and evaluation data while retaining the characteristics of the original game, avoiding other means of expanding the dataset such as artificially generating fabricated headlines or developing a new search method for unusual headlines. As previously mentioned, the archive API has since been updated, rendering part of the ingestion method developed for this project incompatible with its current implementation. Adapting the existing process to the updated API would therefore be a necessary first step towards resuming data collection.

Beyond this, the ingestion process could be developed into a more robust and automated pipeline, allowing new quiz data to be collected and incorporated with minimal manual intervention. This would support the ongoing expansion of the dataset and provide a basis for periodically retraining and evaluating the models as additional data becomes available.

## 6.2. Model Training and Evaluation

The modelling pipeline could be further developed to support more systematic and repeatable training and evaluation as the dataset expands. This would include automating the training process, standardising evaluation procedures and retaining results across successive training runs to monitor changes in model performance over time. For example, models could be retrained every two months as new quiz data becomes available, allowing performance to be tracked as the dataset grows.

An alternative evaluation approach would be to train models on the full available dataset and subsequently evaluate their performance on newly published quizzes. For example, following a complete training run, a model could be evaluated on the next 20 quizzes collected, before being retrained on the expanded dataset and evaluated on the subsequent 20. Repeating this process would provide an ongoing assessment of performance on previously unseen quiz instances, while making use of all available historical data for training. This would also provide a more practical evaluation of how well the models perform when applied to new instances of the game.

As previously mentioned, evaluating the pretrained models before fine-tuning would help establish the extent to which fine-tuning contributes to their performance, particularly given the possibility that some relevant information may already have been encountered during pretraining. This comparison would provide further context for interpreting the results obtained in this project.

Cross-validation could also be incorporated into the evaluation process to provide a more robust assessment of model performance across different training and test partitions, reducing dependence on a single dataset split. Random cross-validation would be a reasonable approach if the characteristics of the quizzes remain broadly consistent over time. However, an expanding-window approach could provide a more representative assessment of performance on future quizzes by ensuring that each test set contains only observations published after the training data. This would also help identify any changes in model performance as the dataset grows. 

Another area for investigation would be the use of ensemble methods to combine predictions from multiple models. For example, predictions could be aggregated through majority voting or weighted according to individual model performance or prediction confidence. This could potentially improve overall accuracy and reduce reliance on the strengths and weaknesses of any individual approach, although the extent of any benefit would depend on the degree of agreement and complementarity between the models.

Finally, further experimentation could investigate the effects of hyperparameter optimisation and alternative model configurations. However, given the relatively small dataset and the limited information available in the quiz format, expanding the dataset is likely to offer greater potential for improving model performance than extensive optimisation of the existing approaches.

## 6.3. Model Behaviour and Explainability

Further analysis could investigate the cues and characteristics used by models to identify the fabricated headline, providing greater insight into the basis for their predictions. Explainability techniques could be applied where appropriate to identify influential features and examine whether models are relying on meaningful relationships between headlines or exploiting spurious patterns in the data.

Model confidence is another area that could benefit from further investigation. Although confidence scores and their relationship with prediction accuracy have been examined in this project, expanding the dataset would allow these relationships to be monitored across a larger number of predictions which may yield further insight. Additionally, it would be interesting to investigate whether the model's least confident prediction is more likely to correspond to a genuine headline, potentially providing another means of interpreting model outputs.

## 6.4. Human-versus-Model Performance Analysis

As the application collects additional human responses, further analysis could investigate how human performance compares with that of the trained models. This would provide an opportunity to evaluate the relative strengths and weaknesses of human and machine predictions when presented with the same quiz instances, rather than considering model performance in isolation.

In particular, it would be interesting to investigate whether humans and models tend to agree in their predictions in particular quizzes, and whether certain headline characteristics or topics are more or less difficult for one than the other. This could help identify areas where human judgement offers an advantage over model predictions, or conversely where models demonstrate more consistent performance.

A further extension could investigate whether combining human and model predictions offers any improvement over either independently. For example, model predictions could be used to support human decisions, or human responses could be incorporated into an ensemble approach, similar to that suggested for the ensemble approach for multiple models. This would help explore whether human input can improve model predictions, and whether the models can in turn provide useful support for human decision-making.

# 7. Conclusion

This project explored the application of ML to the Three Headlines and a Lie game from Morning Brew, investigating how effectively different modelling approaches could identify the fabricated headline within each quiz. Alongside this, an interactive web application was developed to bring together the modelling work and provide a platform for human participation. The project therefore covered the full project lifecycle, from data ingestion and preparation through experimental investigation of model performance to the development of a user-facing application.

A substantial part of the project involved acquiring and preparing the quiz data for subsequent modelling. This required developing a data ingestion process to retrieve, extract and structure quiz content from the Morning Brew archive, bringing together multiple components to produce a dataset suitable for analysis. Although the process was dependent on the archive's API implementation and has since been affected by changes to that API, it successfully provided the data required for the modelling experiments. The resulting dataset formed the foundation for the subsequent investigation and represents a significant outcome of the project in its own right.

The modelling results demonstrated that most approaches achieved performance substantially above random selection, with the exception of DistilBERT Concat, which appeared to exploit answer-position patterns rather than learn more generalisable features. Notably, the lower bounds of the 95% Wilson confidence intervals for the other models remained above the random baseline, providing further evidence that their performance was not simply attributable to chance. The results therefore suggest that the quiz contains patterns and information that ML models can exploit to identify the fabricated headline. However, the relatively small dataset and test set make it difficult to draw firm conclusions about the significance of performance differences between approaches, while providing limited insight into the specific cues responsible for their predictions. The results from frontier language models also warrant additional caution, as potential exposure to quiz content during pretraining makes it difficult to establish the extent to which their performance reflects generalisable capabilities.

The project also delivered a functioning, deployed web application integrating the results of the trained and evaluated models into an interactive version of the game. Users can complete quizzes, view model performance and compare their own results through a leaderboard, while their responses provide a means of collecting human performance data. The application was tested to provide confidence in its functionality and reliability, establishing a platform that can support further participation and the collection of additional data beyond the scope of the initial modelling experiments.

Overall, the project demonstrated that ML models can achieve meaningful performance on the game, while providing an application through which both model and human performance can be explored. However, if asked which method I would choose to achieve the highest score possible in the game, you might be surprised to hear that it does not involve ML at all. When developing the replacement headline agent, it became apparent that the most straightforward practical approach to identifying the fabricated headline would simply be to perform a web search. Indeed, this would almost certainly be the simplest engineered solution to the problem. However,  simply achieving the highest possible performance was not the primary objective of the project. Rather, the aim was to investigate the modelling problem and develop a complete solution around it. 

The work provides a foundation for potential further investigation, particularly through expanding the dataset, improving the repeatability of model evaluation and examining the relative performance of humans and models as additional responses are collected.