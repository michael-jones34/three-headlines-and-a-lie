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

The new endpoint therefore retains the information needed to identify editions and construct their corresponding issue URLs. However, the existing ingestion implementation is no longer compatible with the new endpoint and response structure. The original implementation has been retained unchanged as there is no need for it to be updated for the purposes of this project at this stage, but it is noted that `scripts/ingestion.py` will no longer work as shown in this repo.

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

## 3.7. Fine-tuned Decoder-only Transformer (Llama 3.2 3B)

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

Following the dataset corrections described in Section 2.4.2, all models were retrained or re-evaluated using the corrected dataset. The results reported throughout this section use the corrected dataset and represent the final results for each model. The resulting accuracies were generally close to those obtained before the corrections, with differences small enough to fall within the variation observed between runs. The only model which displayed different behaviour on samples where data was affected was GPT-5 nano which changed its prediction from incorrect to correct on instances where the number truncation at the start of the headline was fixed. 

Table X summarises the test accuracy achieved by each approach on the held-out test set.

| Approach | Model | Test accuracy |
|---|---|---:|
| Baseline | Uniform random | 24.55% |
| Baseline | Majority position | 28.36% |
| Logistic Regression | TF-IDF | 43.28% |
| Logistic Regression | MiniLM sentence embeddings | 47.76% |
| Neural network | MiniLM + MLP | 46.27% |
| Encoder-only transformer | DistilBERT Headline | 46.27% |
| Encoder-only transformer | DistilBERT Concat | 28.36% |
| Encoder-only transformer | DistilBERT Shared | 49.25% |
| Decoder-only transformer | Llama 3.2 3B QLoRA | 56.72% |
| Frontier LLM | GPT-5 nano | 40.30% |
| Frontier LLM | GPT-6 Astra | 88.06% |
| Frontier LLM | Claude Haiku 4.5 | 59.70% |
| Frontier LLM | Claude Fable 5.1 | 88.06% |

The results show a progression from the baseline and traditional machine learning approaches through to the more capable language models, although performance varied considerably between architectures and individual models. The highest accuracy was achieved by GPT-6 Astra and Claude Fable 5.1, both achieving 88.06% on the held-out test set. The following section examines these results in greater detail and compares the relative strengths and limitations of the different approaches.

# 4. Results Comparison


<style type="text/css">
#T_49ba9_row0_col0, #T_49ba9_row0_col1, #T_49ba9_row1_col0, #T_49ba9_row1_col1, #T_49ba9_row2_col0, #T_49ba9_row2_col1, #T_49ba9_row3_col0, #T_49ba9_row3_col1, #T_49ba9_row4_col0, #T_49ba9_row4_col1, #T_49ba9_row5_col0, #T_49ba9_row5_col1, #T_49ba9_row6_col0, #T_49ba9_row6_col1, #T_49ba9_row7_col0, #T_49ba9_row7_col1, #T_49ba9_row8_col0, #T_49ba9_row8_col1, #T_49ba9_row9_col0, #T_49ba9_row9_col1, #T_49ba9_row10_col0, #T_49ba9_row10_col1, #T_49ba9_row11_col0, #T_49ba9_row11_col1, #T_49ba9_row12_col0, #T_49ba9_row12_col1, #T_49ba9_row13_col0, #T_49ba9_row13_col1, #T_49ba9_row14_col0, #T_49ba9_row14_col1, #T_49ba9_row15_col0, #T_49ba9_row15_col1, #T_49ba9_row16_col0, #T_49ba9_row16_col1, #T_49ba9_row17_col0, #T_49ba9_row17_col1, #T_49ba9_row18_col0, #T_49ba9_row18_col1, #T_49ba9_row19_col0, #T_49ba9_row19_col1, #T_49ba9_row20_col0, #T_49ba9_row20_col1, #T_49ba9_row21_col0, #T_49ba9_row21_col1, #T_49ba9_row22_col0, #T_49ba9_row22_col1, #T_49ba9_row23_col0, #T_49ba9_row23_col1, #T_49ba9_row24_col0, #T_49ba9_row24_col1, #T_49ba9_row25_col0, #T_49ba9_row25_col1, #T_49ba9_row26_col0, #T_49ba9_row26_col1, #T_49ba9_row27_col0, #T_49ba9_row27_col1, #T_49ba9_row28_col0, #T_49ba9_row28_col1, #T_49ba9_row29_col0, #T_49ba9_row29_col1, #T_49ba9_row30_col0, #T_49ba9_row30_col1, #T_49ba9_row31_col0, #T_49ba9_row31_col1, #T_49ba9_row32_col0, #T_49ba9_row32_col1, #T_49ba9_row33_col0, #T_49ba9_row33_col1, #T_49ba9_row34_col0, #T_49ba9_row34_col1, #T_49ba9_row35_col0, #T_49ba9_row35_col1, #T_49ba9_row36_col0, #T_49ba9_row36_col1, #T_49ba9_row37_col0, #T_49ba9_row37_col1, #T_49ba9_row38_col0, #T_49ba9_row38_col1, #T_49ba9_row39_col0, #T_49ba9_row39_col1, #T_49ba9_row40_col0, #T_49ba9_row40_col1, #T_49ba9_row41_col0, #T_49ba9_row41_col1, #T_49ba9_row42_col0, #T_49ba9_row42_col1, #T_49ba9_row43_col0, #T_49ba9_row43_col1, #T_49ba9_row44_col0, #T_49ba9_row44_col1, #T_49ba9_row45_col0, #T_49ba9_row45_col1, #T_49ba9_row46_col0, #T_49ba9_row46_col1, #T_49ba9_row47_col0, #T_49ba9_row47_col1, #T_49ba9_row48_col0, #T_49ba9_row48_col1, #T_49ba9_row49_col0, #T_49ba9_row49_col1, #T_49ba9_row50_col0, #T_49ba9_row50_col1, #T_49ba9_row51_col0, #T_49ba9_row51_col1, #T_49ba9_row52_col0, #T_49ba9_row52_col1, #T_49ba9_row53_col0, #T_49ba9_row53_col1, #T_49ba9_row54_col0, #T_49ba9_row54_col1, #T_49ba9_row55_col0, #T_49ba9_row55_col1, #T_49ba9_row56_col0, #T_49ba9_row56_col1, #T_49ba9_row57_col0, #T_49ba9_row57_col1, #T_49ba9_row58_col0, #T_49ba9_row58_col1, #T_49ba9_row59_col0, #T_49ba9_row59_col1, #T_49ba9_row60_col0, #T_49ba9_row60_col1, #T_49ba9_row61_col0, #T_49ba9_row61_col1, #T_49ba9_row62_col0, #T_49ba9_row62_col1, #T_49ba9_row63_col0, #T_49ba9_row63_col1, #T_49ba9_row64_col0, #T_49ba9_row64_col1, #T_49ba9_row65_col0, #T_49ba9_row65_col1, #T_49ba9_row66_col0, #T_49ba9_row66_col1 {
  text-align: center;
}
#T_49ba9_row0_col2, #T_49ba9_row0_col8, #T_49ba9_row0_col9, #T_49ba9_row0_col10, #T_49ba9_row1_col6, #T_49ba9_row2_col2, #T_49ba9_row2_col8, #T_49ba9_row2_col10, #T_49ba9_row3_col2, #T_49ba9_row3_col5, #T_49ba9_row3_col6, #T_49ba9_row3_col7, #T_49ba9_row4_col3, #T_49ba9_row4_col4, #T_49ba9_row4_col5, #T_49ba9_row4_col6, #T_49ba9_row4_col7, #T_49ba9_row4_col8, #T_49ba9_row5_col2, #T_49ba9_row5_col3, #T_49ba9_row5_col4, #T_49ba9_row5_col5, #T_49ba9_row5_col7, #T_49ba9_row5_col8, #T_49ba9_row5_col9, #T_49ba9_row5_col10, #T_49ba9_row5_col11, #T_49ba9_row5_col12, #T_49ba9_row6_col3, #T_49ba9_row6_col4, #T_49ba9_row6_col6, #T_49ba9_row6_col8, #T_49ba9_row6_col9, #T_49ba9_row7_col2, #T_49ba9_row7_col5, #T_49ba9_row7_col6, #T_49ba9_row7_col8, #T_49ba9_row7_col10, #T_49ba9_row8_col3, #T_49ba9_row8_col5, #T_49ba9_row8_col6, #T_49ba9_row8_col8, #T_49ba9_row8_col9, #T_49ba9_row9_col2, #T_49ba9_row9_col3, #T_49ba9_row9_col4, #T_49ba9_row9_col5, #T_49ba9_row9_col6, #T_49ba9_row9_col7, #T_49ba9_row9_col9, #T_49ba9_row9_col10, #T_49ba9_row10_col2, #T_49ba9_row10_col3, #T_49ba9_row10_col4, #T_49ba9_row10_col5, #T_49ba9_row10_col6, #T_49ba9_row10_col7, #T_49ba9_row10_col8, #T_49ba9_row10_col10, #T_49ba9_row11_col2, #T_49ba9_row11_col3, #T_49ba9_row11_col4, #T_49ba9_row11_col5, #T_49ba9_row11_col7, #T_49ba9_row11_col9, #T_49ba9_row11_col10, #T_49ba9_row12_col2, #T_49ba9_row12_col3, #T_49ba9_row12_col4, #T_49ba9_row12_col5, #T_49ba9_row12_col6, #T_49ba9_row12_col8, #T_49ba9_row12_col9, #T_49ba9_row13_col2, #T_49ba9_row14_col2, #T_49ba9_row14_col3, #T_49ba9_row14_col4, #T_49ba9_row14_col5, #T_49ba9_row14_col6, #T_49ba9_row14_col7, #T_49ba9_row14_col10, #T_49ba9_row15_col2, #T_49ba9_row15_col3, #T_49ba9_row15_col5, #T_49ba9_row15_col6, #T_49ba9_row15_col7, #T_49ba9_row16_col2, #T_49ba9_row16_col5, #T_49ba9_row16_col6, #T_49ba9_row16_col7, #T_49ba9_row17_col2, #T_49ba9_row17_col5, #T_49ba9_row17_col8, #T_49ba9_row18_col3, #T_49ba9_row18_col4, #T_49ba9_row18_col5, #T_49ba9_row18_col6, #T_49ba9_row18_col7, #T_49ba9_row18_col10, #T_49ba9_row19_col6, #T_49ba9_row20_col3, #T_49ba9_row20_col6, #T_49ba9_row20_col10, #T_49ba9_row21_col3, #T_49ba9_row21_col4, #T_49ba9_row21_col5, #T_49ba9_row21_col6, #T_49ba9_row21_col7, #T_49ba9_row22_col5, #T_49ba9_row22_col6, #T_49ba9_row22_col7, #T_49ba9_row22_col10, #T_49ba9_row23_col2, #T_49ba9_row23_col3, #T_49ba9_row23_col4, #T_49ba9_row23_col5, #T_49ba9_row23_col6, #T_49ba9_row23_col7, #T_49ba9_row23_col10, #T_49ba9_row24_col3, #T_49ba9_row24_col8, #T_49ba9_row24_col10, #T_49ba9_row25_col2, #T_49ba9_row25_col3, #T_49ba9_row25_col4, #T_49ba9_row25_col5, #T_49ba9_row25_col6, #T_49ba9_row25_col7, #T_49ba9_row25_col8, #T_49ba9_row25_col11, #T_49ba9_row26_col3, #T_49ba9_row26_col4, #T_49ba9_row26_col5, #T_49ba9_row26_col6, #T_49ba9_row26_col7, #T_49ba9_row26_col8, #T_49ba9_row27_col2, #T_49ba9_row27_col3, #T_49ba9_row27_col4, #T_49ba9_row27_col5, #T_49ba9_row27_col6, #T_49ba9_row27_col7, #T_49ba9_row27_col8, #T_49ba9_row27_col10, #T_49ba9_row28_col3, #T_49ba9_row28_col4, #T_49ba9_row28_col5, #T_49ba9_row28_col7, #T_49ba9_row28_col9, #T_49ba9_row28_col10, #T_49ba9_row29_col4, #T_49ba9_row29_col6, #T_49ba9_row29_col10, #T_49ba9_row31_col6, #T_49ba9_row31_col9, #T_49ba9_row32_col6, #T_49ba9_row32_col9, #T_49ba9_row32_col10, #T_49ba9_row33_col2, #T_49ba9_row33_col3, #T_49ba9_row33_col4, #T_49ba9_row33_col5, #T_49ba9_row33_col6, #T_49ba9_row33_col9, #T_49ba9_row33_col10, #T_49ba9_row34_col3, #T_49ba9_row34_col4, #T_49ba9_row34_col5, #T_49ba9_row34_col10, #T_49ba9_row35_col3, #T_49ba9_row35_col4, #T_49ba9_row35_col6, #T_49ba9_row35_col8, #T_49ba9_row35_col9, #T_49ba9_row35_col10, #T_49ba9_row36_col2, #T_49ba9_row36_col6, #T_49ba9_row37_col6, #T_49ba9_row37_col8, #T_49ba9_row38_col2, #T_49ba9_row38_col3, #T_49ba9_row38_col4, #T_49ba9_row38_col5, #T_49ba9_row38_col6, #T_49ba9_row38_col7, #T_49ba9_row38_col8, #T_49ba9_row39_col9, #T_49ba9_row39_col10, #T_49ba9_row40_col3, #T_49ba9_row40_col4, #T_49ba9_row40_col6, #T_49ba9_row40_col7, #T_49ba9_row40_col8, #T_49ba9_row40_col9, #T_49ba9_row40_col10, #T_49ba9_row41_col3, #T_49ba9_row41_col4, #T_49ba9_row41_col5, #T_49ba9_row41_col6, #T_49ba9_row41_col7, #T_49ba9_row42_col6, #T_49ba9_row42_col9, #T_49ba9_row42_col10, #T_49ba9_row43_col2, #T_49ba9_row43_col3, #T_49ba9_row43_col4, #T_49ba9_row43_col5, #T_49ba9_row43_col6, #T_49ba9_row44_col2, #T_49ba9_row44_col8, #T_49ba9_row44_col9, #T_49ba9_row45_col2, #T_49ba9_row45_col6, #T_49ba9_row46_col2, #T_49ba9_row46_col3, #T_49ba9_row46_col4, #T_49ba9_row46_col6, #T_49ba9_row46_col7, #T_49ba9_row46_col8, #T_49ba9_row46_col9, #T_49ba9_row46_col10, #T_49ba9_row47_col2, #T_49ba9_row47_col6, #T_49ba9_row47_col8, #T_49ba9_row48_col2, #T_49ba9_row48_col4, #T_49ba9_row48_col5, #T_49ba9_row48_col6, #T_49ba9_row48_col7, #T_49ba9_row48_col8, #T_49ba9_row48_col10, #T_49ba9_row49_col2, #T_49ba9_row49_col3, #T_49ba9_row49_col4, #T_49ba9_row49_col5, #T_49ba9_row49_col7, #T_49ba9_row49_col10, #T_49ba9_row49_col11, #T_49ba9_row50_col2, #T_49ba9_row50_col4, #T_49ba9_row50_col5, #T_49ba9_row50_col7, #T_49ba9_row50_col10, #T_49ba9_row51_col2, #T_49ba9_row51_col3, #T_49ba9_row51_col4, #T_49ba9_row51_col6, #T_49ba9_row51_col8, #T_49ba9_row51_col9, #T_49ba9_row51_col10, #T_49ba9_row51_col11, #T_49ba9_row51_col12, #T_49ba9_row52_col6, #T_49ba9_row52_col9, #T_49ba9_row52_col10, #T_49ba9_row53_col2, #T_49ba9_row53_col3, #T_49ba9_row53_col4, #T_49ba9_row53_col7, #T_49ba9_row53_col8, #T_49ba9_row53_col10, #T_49ba9_row54_col4, #T_49ba9_row54_col5, #T_49ba9_row54_col7, #T_49ba9_row54_col10, #T_49ba9_row55_col3, #T_49ba9_row55_col4, #T_49ba9_row55_col6, #T_49ba9_row55_col9, #T_49ba9_row56_col2, #T_49ba9_row56_col3, #T_49ba9_row56_col4, #T_49ba9_row56_col5, #T_49ba9_row56_col6, #T_49ba9_row56_col8, #T_49ba9_row56_col9, #T_49ba9_row56_col10, #T_49ba9_row56_col12, #T_49ba9_row57_col2, #T_49ba9_row57_col5, #T_49ba9_row57_col7, #T_49ba9_row57_col8, #T_49ba9_row57_col10, #T_49ba9_row58_col2, #T_49ba9_row58_col4, #T_49ba9_row58_col7, #T_49ba9_row58_col10, #T_49ba9_row59_col2, #T_49ba9_row59_col5, #T_49ba9_row59_col6, #T_49ba9_row59_col10, #T_49ba9_row60_col6, #T_49ba9_row60_col7, #T_49ba9_row60_col8, #T_49ba9_row60_col9, #T_49ba9_row60_col10, #T_49ba9_row60_col11, #T_49ba9_row60_col12, #T_49ba9_row61_col2, #T_49ba9_row61_col3, #T_49ba9_row61_col4, #T_49ba9_row61_col5, #T_49ba9_row61_col6, #T_49ba9_row61_col7, #T_49ba9_row61_col9, #T_49ba9_row61_col10, #T_49ba9_row61_col11, #T_49ba9_row61_col12, #T_49ba9_row62_col6, #T_49ba9_row62_col7, #T_49ba9_row62_col9, #T_49ba9_row62_col10, #T_49ba9_row63_col2, #T_49ba9_row63_col3, #T_49ba9_row63_col4, #T_49ba9_row63_col7, #T_49ba9_row63_col8, #T_49ba9_row64_col6, #T_49ba9_row64_col9, #T_49ba9_row64_col10, #T_49ba9_row64_col12, #T_49ba9_row65_col2, #T_49ba9_row65_col5, #T_49ba9_row65_col6, #T_49ba9_row65_col7, #T_49ba9_row65_col9, #T_49ba9_row65_col10, #T_49ba9_row65_col11, #T_49ba9_row65_col12, #T_49ba9_row66_col2, #T_49ba9_row66_col3, #T_49ba9_row66_col4, #T_49ba9_row66_col5, #T_49ba9_row66_col6, #T_49ba9_row66_col7, #T_49ba9_row66_col8, #T_49ba9_row66_col9, #T_49ba9_row66_col11, #T_49ba9_row66_col12 {
  background-color: #8B1E1E;
  color: white;
  font-weight: bold;
  text-align: center;
}
#T_49ba9_row0_col3, #T_49ba9_row0_col4, #T_49ba9_row0_col5, #T_49ba9_row0_col6, #T_49ba9_row0_col7, #T_49ba9_row0_col11, #T_49ba9_row0_col12, #T_49ba9_row1_col2, #T_49ba9_row1_col3, #T_49ba9_row1_col4, #T_49ba9_row1_col5, #T_49ba9_row1_col7, #T_49ba9_row1_col8, #T_49ba9_row1_col9, #T_49ba9_row1_col10, #T_49ba9_row1_col11, #T_49ba9_row1_col12, #T_49ba9_row2_col3, #T_49ba9_row2_col4, #T_49ba9_row2_col5, #T_49ba9_row2_col6, #T_49ba9_row2_col7, #T_49ba9_row2_col9, #T_49ba9_row2_col11, #T_49ba9_row2_col12, #T_49ba9_row3_col3, #T_49ba9_row3_col4, #T_49ba9_row3_col8, #T_49ba9_row3_col9, #T_49ba9_row3_col10, #T_49ba9_row3_col11, #T_49ba9_row3_col12, #T_49ba9_row4_col2, #T_49ba9_row4_col9, #T_49ba9_row4_col10, #T_49ba9_row4_col11, #T_49ba9_row4_col12, #T_49ba9_row5_col6, #T_49ba9_row6_col2, #T_49ba9_row6_col5, #T_49ba9_row6_col7, #T_49ba9_row6_col10, #T_49ba9_row6_col11, #T_49ba9_row6_col12, #T_49ba9_row7_col3, #T_49ba9_row7_col4, #T_49ba9_row7_col7, #T_49ba9_row7_col9, #T_49ba9_row7_col11, #T_49ba9_row7_col12, #T_49ba9_row8_col2, #T_49ba9_row8_col4, #T_49ba9_row8_col7, #T_49ba9_row8_col10, #T_49ba9_row8_col11, #T_49ba9_row8_col12, #T_49ba9_row9_col8, #T_49ba9_row9_col11, #T_49ba9_row9_col12, #T_49ba9_row10_col9, #T_49ba9_row10_col11, #T_49ba9_row10_col12, #T_49ba9_row11_col6, #T_49ba9_row11_col8, #T_49ba9_row11_col11, #T_49ba9_row11_col12, #T_49ba9_row12_col7, #T_49ba9_row12_col10, #T_49ba9_row12_col11, #T_49ba9_row12_col12, #T_49ba9_row13_col3, #T_49ba9_row13_col4, #T_49ba9_row13_col5, #T_49ba9_row13_col6, #T_49ba9_row13_col7, #T_49ba9_row13_col8, #T_49ba9_row13_col9, #T_49ba9_row13_col10, #T_49ba9_row13_col11, #T_49ba9_row13_col12, #T_49ba9_row14_col8, #T_49ba9_row14_col9, #T_49ba9_row14_col11, #T_49ba9_row14_col12, #T_49ba9_row15_col4, #T_49ba9_row15_col8, #T_49ba9_row15_col9, #T_49ba9_row15_col10, #T_49ba9_row15_col11, #T_49ba9_row15_col12, #T_49ba9_row16_col3, #T_49ba9_row16_col4, #T_49ba9_row16_col8, #T_49ba9_row16_col9, #T_49ba9_row16_col10, #T_49ba9_row16_col11, #T_49ba9_row16_col12, #T_49ba9_row17_col3, #T_49ba9_row17_col4, #T_49ba9_row17_col6, #T_49ba9_row17_col7, #T_49ba9_row17_col9, #T_49ba9_row17_col10, #T_49ba9_row17_col11, #T_49ba9_row17_col12, #T_49ba9_row18_col2, #T_49ba9_row18_col8, #T_49ba9_row18_col9, #T_49ba9_row18_col11, #T_49ba9_row18_col12, #T_49ba9_row19_col2, #T_49ba9_row19_col3, #T_49ba9_row19_col4, #T_49ba9_row19_col5, #T_49ba9_row19_col7, #T_49ba9_row19_col8, #T_49ba9_row19_col9, #T_49ba9_row19_col10, #T_49ba9_row19_col11, #T_49ba9_row19_col12, #T_49ba9_row20_col2, #T_49ba9_row20_col4, #T_49ba9_row20_col5, #T_49ba9_row20_col7, #T_49ba9_row20_col8, #T_49ba9_row20_col9, #T_49ba9_row20_col11, #T_49ba9_row20_col12, #T_49ba9_row21_col2, #T_49ba9_row21_col8, #T_49ba9_row21_col9, #T_49ba9_row21_col10, #T_49ba9_row21_col11, #T_49ba9_row21_col12, #T_49ba9_row22_col2, #T_49ba9_row22_col3, #T_49ba9_row22_col4, #T_49ba9_row22_col8, #T_49ba9_row22_col9, #T_49ba9_row22_col11, #T_49ba9_row22_col12, #T_49ba9_row23_col8, #T_49ba9_row23_col9, #T_49ba9_row23_col11, #T_49ba9_row23_col12, #T_49ba9_row24_col2, #T_49ba9_row24_col4, #T_49ba9_row24_col5, #T_49ba9_row24_col6, #T_49ba9_row24_col7, #T_49ba9_row24_col9, #T_49ba9_row24_col11, #T_49ba9_row24_col12, #T_49ba9_row25_col9, #T_49ba9_row25_col10, #T_49ba9_row25_col12, #T_49ba9_row26_col2, #T_49ba9_row26_col9, #T_49ba9_row26_col10, #T_49ba9_row26_col11, #T_49ba9_row26_col12, #T_49ba9_row27_col9, #T_49ba9_row27_col11, #T_49ba9_row27_col12, #T_49ba9_row28_col2, #T_49ba9_row28_col6, #T_49ba9_row28_col8, #T_49ba9_row28_col11, #T_49ba9_row28_col12, #T_49ba9_row29_col2, #T_49ba9_row29_col3, #T_49ba9_row29_col5, #T_49ba9_row29_col7, #T_49ba9_row29_col8, #T_49ba9_row29_col9, #T_49ba9_row29_col11, #T_49ba9_row29_col12, #T_49ba9_row30_col2, #T_49ba9_row30_col3, #T_49ba9_row30_col4, #T_49ba9_row30_col5, #T_49ba9_row30_col6, #T_49ba9_row30_col7, #T_49ba9_row30_col8, #T_49ba9_row30_col9, #T_49ba9_row30_col10, #T_49ba9_row30_col11, #T_49ba9_row30_col12, #T_49ba9_row31_col2, #T_49ba9_row31_col3, #T_49ba9_row31_col4, #T_49ba9_row31_col5, #T_49ba9_row31_col7, #T_49ba9_row31_col8, #T_49ba9_row31_col10, #T_49ba9_row31_col11, #T_49ba9_row31_col12, #T_49ba9_row32_col2, #T_49ba9_row32_col3, #T_49ba9_row32_col4, #T_49ba9_row32_col5, #T_49ba9_row32_col7, #T_49ba9_row32_col8, #T_49ba9_row32_col11, #T_49ba9_row32_col12, #T_49ba9_row33_col7, #T_49ba9_row33_col8, #T_49ba9_row33_col11, #T_49ba9_row33_col12, #T_49ba9_row34_col2, #T_49ba9_row34_col6, #T_49ba9_row34_col7, #T_49ba9_row34_col8, #T_49ba9_row34_col9, #T_49ba9_row34_col11, #T_49ba9_row34_col12, #T_49ba9_row35_col2, #T_49ba9_row35_col5, #T_49ba9_row35_col7, #T_49ba9_row35_col11, #T_49ba9_row35_col12, #T_49ba9_row36_col3, #T_49ba9_row36_col4, #T_49ba9_row36_col5, #T_49ba9_row36_col7, #T_49ba9_row36_col8, #T_49ba9_row36_col9, #T_49ba9_row36_col10, #T_49ba9_row36_col11, #T_49ba9_row36_col12, #T_49ba9_row37_col2, #T_49ba9_row37_col3, #T_49ba9_row37_col4, #T_49ba9_row37_col5, #T_49ba9_row37_col7, #T_49ba9_row37_col9, #T_49ba9_row37_col10, #T_49ba9_row37_col11, #T_49ba9_row37_col12, #T_49ba9_row38_col9, #T_49ba9_row38_col10, #T_49ba9_row38_col11, #T_49ba9_row38_col12, #T_49ba9_row39_col2, #T_49ba9_row39_col3, #T_49ba9_row39_col4, #T_49ba9_row39_col5, #T_49ba9_row39_col6, #T_49ba9_row39_col7, #T_49ba9_row39_col8, #T_49ba9_row39_col11, #T_49ba9_row39_col12, #T_49ba9_row40_col2, #T_49ba9_row40_col5, #T_49ba9_row40_col11, #T_49ba9_row40_col12, #T_49ba9_row41_col2, #T_49ba9_row41_col8, #T_49ba9_row41_col9, #T_49ba9_row41_col10, #T_49ba9_row41_col11, #T_49ba9_row41_col12, #T_49ba9_row42_col2, #T_49ba9_row42_col3, #T_49ba9_row42_col4, #T_49ba9_row42_col5, #T_49ba9_row42_col7, #T_49ba9_row42_col8, #T_49ba9_row42_col11, #T_49ba9_row42_col12, #T_49ba9_row43_col7, #T_49ba9_row43_col8, #T_49ba9_row43_col9, #T_49ba9_row43_col10, #T_49ba9_row43_col11, #T_49ba9_row43_col12, #T_49ba9_row44_col3, #T_49ba9_row44_col4, #T_49ba9_row44_col5, #T_49ba9_row44_col6, #T_49ba9_row44_col7, #T_49ba9_row44_col10, #T_49ba9_row44_col11, #T_49ba9_row44_col12, #T_49ba9_row45_col3, #T_49ba9_row45_col4, #T_49ba9_row45_col5, #T_49ba9_row45_col7, #T_49ba9_row45_col8, #T_49ba9_row45_col9, #T_49ba9_row45_col10, #T_49ba9_row45_col11, #T_49ba9_row45_col12, #T_49ba9_row46_col5, #T_49ba9_row46_col11, #T_49ba9_row46_col12, #T_49ba9_row47_col3, #T_49ba9_row47_col4, #T_49ba9_row47_col5, #T_49ba9_row47_col7, #T_49ba9_row47_col9, #T_49ba9_row47_col10, #T_49ba9_row47_col11, #T_49ba9_row47_col12, #T_49ba9_row48_col3, #T_49ba9_row48_col9, #T_49ba9_row48_col11, #T_49ba9_row48_col12, #T_49ba9_row49_col6, #T_49ba9_row49_col8, #T_49ba9_row49_col9, #T_49ba9_row49_col12, #T_49ba9_row50_col3, #T_49ba9_row50_col6, #T_49ba9_row50_col8, #T_49ba9_row50_col9, #T_49ba9_row50_col11, #T_49ba9_row50_col12, #T_49ba9_row51_col5, #T_49ba9_row51_col7, #T_49ba9_row52_col2, #T_49ba9_row52_col3, #T_49ba9_row52_col4, #T_49ba9_row52_col5, #T_49ba9_row52_col7, #T_49ba9_row52_col8, #T_49ba9_row52_col11, #T_49ba9_row52_col12, #T_49ba9_row53_col5, #T_49ba9_row53_col6, #T_49ba9_row53_col9, #T_49ba9_row53_col11, #T_49ba9_row53_col12, #T_49ba9_row54_col2, #T_49ba9_row54_col3, #T_49ba9_row54_col6, #T_49ba9_row54_col8, #T_49ba9_row54_col9, #T_49ba9_row54_col11, #T_49ba9_row54_col12, #T_49ba9_row55_col2, #T_49ba9_row55_col5, #T_49ba9_row55_col7, #T_49ba9_row55_col8, #T_49ba9_row55_col10, #T_49ba9_row55_col11, #T_49ba9_row55_col12, #T_49ba9_row56_col7, #T_49ba9_row56_col11, #T_49ba9_row57_col3, #T_49ba9_row57_col4, #T_49ba9_row57_col6, #T_49ba9_row57_col9, #T_49ba9_row57_col11, #T_49ba9_row57_col12, #T_49ba9_row58_col3, #T_49ba9_row58_col5, #T_49ba9_row58_col6, #T_49ba9_row58_col8, #T_49ba9_row58_col9, #T_49ba9_row58_col11, #T_49ba9_row58_col12, #T_49ba9_row59_col3, #T_49ba9_row59_col4, #T_49ba9_row59_col7, #T_49ba9_row59_col8, #T_49ba9_row59_col9, #T_49ba9_row59_col11, #T_49ba9_row59_col12, #T_49ba9_row60_col2, #T_49ba9_row60_col3, #T_49ba9_row60_col4, #T_49ba9_row60_col5, #T_49ba9_row61_col8, #T_49ba9_row62_col2, #T_49ba9_row62_col3, #T_49ba9_row62_col4, #T_49ba9_row62_col5, #T_49ba9_row62_col8, #T_49ba9_row62_col11, #T_49ba9_row62_col12, #T_49ba9_row63_col5, #T_49ba9_row63_col6, #T_49ba9_row63_col9, #T_49ba9_row63_col10, #T_49ba9_row63_col11, #T_49ba9_row63_col12, #T_49ba9_row64_col2, #T_49ba9_row64_col3, #T_49ba9_row64_col4, #T_49ba9_row64_col5, #T_49ba9_row64_col7, #T_49ba9_row64_col8, #T_49ba9_row64_col11, #T_49ba9_row65_col3, #T_49ba9_row65_col4, #T_49ba9_row65_col8, #T_49ba9_row66_col10 {
  background-color: #1B5E20;
  color: white;
  font-weight: bold;
  text-align: center;
}
#T_49ba9_row67_col0, #T_49ba9_row67_col1, #T_49ba9_row67_col2, #T_49ba9_row67_col3, #T_49ba9_row67_col4, #T_49ba9_row67_col5, #T_49ba9_row67_col6, #T_49ba9_row67_col7, #T_49ba9_row67_col8, #T_49ba9_row67_col9, #T_49ba9_row67_col10, #T_49ba9_row67_col11, #T_49ba9_row67_col12 {
  text-align: center;
  font-weight: bold;
}
</style>
<table id="T_49ba9">
  <thead>
    <tr>
      <th id="T_49ba9_level0_col0" class="col_heading level0 col0" >Date</th>
      <th id="T_49ba9_level0_col1" class="col_heading level0 col1" >True answer</th>
      <th id="T_49ba9_level0_col2" class="col_heading level0 col2" >TF-IDF + LR prediction</th>
      <th id="T_49ba9_level0_col3" class="col_heading level0 col3" >MiniLM + LR prediction</th>
      <th id="T_49ba9_level0_col4" class="col_heading level0 col4" >MiniLM +  MLP prediction</th>
      <th id="T_49ba9_level0_col5" class="col_heading level0 col5" >DistilBERT Headline prediction</th>
      <th id="T_49ba9_level0_col6" class="col_heading level0 col6" >DistilBERT Concat prediction</th>
      <th id="T_49ba9_level0_col7" class="col_heading level0 col7" >DistilBERT Shared prediction</th>
      <th id="T_49ba9_level0_col8" class="col_heading level0 col8" >Llama QLoRA prediction</th>
      <th id="T_49ba9_level0_col9" class="col_heading level0 col9" >Claude Haiku 4.5 prediction</th>
      <th id="T_49ba9_level0_col10" class="col_heading level0 col10" >GPT-5 Nano prediction</th>
      <th id="T_49ba9_level0_col11" class="col_heading level0 col11" >Claude Fable 5.1 prediction</th>
      <th id="T_49ba9_level0_col12" class="col_heading level0 col12" >GPT-6 Astra prediction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td id="T_49ba9_row0_col0" class="data row0 col0" >2019-11-23</td>
      <td id="T_49ba9_row0_col1" class="data row0 col1" >0</td>
      <td id="T_49ba9_row0_col2" class="data row0 col2" >3</td>
      <td id="T_49ba9_row0_col3" class="data row0 col3" >0</td>
      <td id="T_49ba9_row0_col4" class="data row0 col4" >0</td>
      <td id="T_49ba9_row0_col5" class="data row0 col5" >0</td>
      <td id="T_49ba9_row0_col6" class="data row0 col6" >0</td>
      <td id="T_49ba9_row0_col7" class="data row0 col7" >0</td>
      <td id="T_49ba9_row0_col8" class="data row0 col8" >1</td>
      <td id="T_49ba9_row0_col9" class="data row0 col9" >1</td>
      <td id="T_49ba9_row0_col10" class="data row0 col10" >1</td>
      <td id="T_49ba9_row0_col11" class="data row0 col11" >0</td>
      <td id="T_49ba9_row0_col12" class="data row0 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row1_col0" class="data row1 col0" >2020-01-18</td>
      <td id="T_49ba9_row1_col1" class="data row1 col1" >3</td>
      <td id="T_49ba9_row1_col2" class="data row1 col2" >3</td>
      <td id="T_49ba9_row1_col3" class="data row1 col3" >3</td>
      <td id="T_49ba9_row1_col4" class="data row1 col4" >3</td>
      <td id="T_49ba9_row1_col5" class="data row1 col5" >3</td>
      <td id="T_49ba9_row1_col6" class="data row1 col6" >0</td>
      <td id="T_49ba9_row1_col7" class="data row1 col7" >3</td>
      <td id="T_49ba9_row1_col8" class="data row1 col8" >3</td>
      <td id="T_49ba9_row1_col9" class="data row1 col9" >3</td>
      <td id="T_49ba9_row1_col10" class="data row1 col10" >3</td>
      <td id="T_49ba9_row1_col11" class="data row1 col11" >3</td>
      <td id="T_49ba9_row1_col12" class="data row1 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row2_col0" class="data row2 col0" >2020-02-22</td>
      <td id="T_49ba9_row2_col1" class="data row2 col1" >0</td>
      <td id="T_49ba9_row2_col2" class="data row2 col2" >2</td>
      <td id="T_49ba9_row2_col3" class="data row2 col3" >0</td>
      <td id="T_49ba9_row2_col4" class="data row2 col4" >0</td>
      <td id="T_49ba9_row2_col5" class="data row2 col5" >0</td>
      <td id="T_49ba9_row2_col6" class="data row2 col6" >0</td>
      <td id="T_49ba9_row2_col7" class="data row2 col7" >0</td>
      <td id="T_49ba9_row2_col8" class="data row2 col8" >3</td>
      <td id="T_49ba9_row2_col9" class="data row2 col9" >0</td>
      <td id="T_49ba9_row2_col10" class="data row2 col10" >2</td>
      <td id="T_49ba9_row2_col11" class="data row2 col11" >0</td>
      <td id="T_49ba9_row2_col12" class="data row2 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row3_col0" class="data row3 col0" >2020-03-28</td>
      <td id="T_49ba9_row3_col1" class="data row3 col1" >1</td>
      <td id="T_49ba9_row3_col2" class="data row3 col2" >2</td>
      <td id="T_49ba9_row3_col3" class="data row3 col3" >1</td>
      <td id="T_49ba9_row3_col4" class="data row3 col4" >1</td>
      <td id="T_49ba9_row3_col5" class="data row3 col5" >3</td>
      <td id="T_49ba9_row3_col6" class="data row3 col6" >0</td>
      <td id="T_49ba9_row3_col7" class="data row3 col7" >3</td>
      <td id="T_49ba9_row3_col8" class="data row3 col8" >1</td>
      <td id="T_49ba9_row3_col9" class="data row3 col9" >1</td>
      <td id="T_49ba9_row3_col10" class="data row3 col10" >1</td>
      <td id="T_49ba9_row3_col11" class="data row3 col11" >1</td>
      <td id="T_49ba9_row3_col12" class="data row3 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row4_col0" class="data row4 col0" >2020-05-09</td>
      <td id="T_49ba9_row4_col1" class="data row4 col1" >1</td>
      <td id="T_49ba9_row4_col2" class="data row4 col2" >1</td>
      <td id="T_49ba9_row4_col3" class="data row4 col3" >2</td>
      <td id="T_49ba9_row4_col4" class="data row4 col4" >2</td>
      <td id="T_49ba9_row4_col5" class="data row4 col5" >2</td>
      <td id="T_49ba9_row4_col6" class="data row4 col6" >0</td>
      <td id="T_49ba9_row4_col7" class="data row4 col7" >2</td>
      <td id="T_49ba9_row4_col8" class="data row4 col8" >2</td>
      <td id="T_49ba9_row4_col9" class="data row4 col9" >1</td>
      <td id="T_49ba9_row4_col10" class="data row4 col10" >1</td>
      <td id="T_49ba9_row4_col11" class="data row4 col11" >1</td>
      <td id="T_49ba9_row4_col12" class="data row4 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row5_col0" class="data row5 col0" >2020-06-13</td>
      <td id="T_49ba9_row5_col1" class="data row5 col1" >0</td>
      <td id="T_49ba9_row5_col2" class="data row5 col2" >1</td>
      <td id="T_49ba9_row5_col3" class="data row5 col3" >1</td>
      <td id="T_49ba9_row5_col4" class="data row5 col4" >1</td>
      <td id="T_49ba9_row5_col5" class="data row5 col5" >1</td>
      <td id="T_49ba9_row5_col6" class="data row5 col6" >0</td>
      <td id="T_49ba9_row5_col7" class="data row5 col7" >1</td>
      <td id="T_49ba9_row5_col8" class="data row5 col8" >1</td>
      <td id="T_49ba9_row5_col9" class="data row5 col9" >1</td>
      <td id="T_49ba9_row5_col10" class="data row5 col10" >2</td>
      <td id="T_49ba9_row5_col11" class="data row5 col11" >3</td>
      <td id="T_49ba9_row5_col12" class="data row5 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row6_col0" class="data row6 col0" >2020-07-25</td>
      <td id="T_49ba9_row6_col1" class="data row6 col1" >1</td>
      <td id="T_49ba9_row6_col2" class="data row6 col2" >1</td>
      <td id="T_49ba9_row6_col3" class="data row6 col3" >2</td>
      <td id="T_49ba9_row6_col4" class="data row6 col4" >2</td>
      <td id="T_49ba9_row6_col5" class="data row6 col5" >1</td>
      <td id="T_49ba9_row6_col6" class="data row6 col6" >0</td>
      <td id="T_49ba9_row6_col7" class="data row6 col7" >1</td>
      <td id="T_49ba9_row6_col8" class="data row6 col8" >2</td>
      <td id="T_49ba9_row6_col9" class="data row6 col9" >0</td>
      <td id="T_49ba9_row6_col10" class="data row6 col10" >1</td>
      <td id="T_49ba9_row6_col11" class="data row6 col11" >1</td>
      <td id="T_49ba9_row6_col12" class="data row6 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row7_col0" class="data row7 col0" >2020-08-29</td>
      <td id="T_49ba9_row7_col1" class="data row7 col1" >2</td>
      <td id="T_49ba9_row7_col2" class="data row7 col2" >3</td>
      <td id="T_49ba9_row7_col3" class="data row7 col3" >2</td>
      <td id="T_49ba9_row7_col4" class="data row7 col4" >2</td>
      <td id="T_49ba9_row7_col5" class="data row7 col5" >3</td>
      <td id="T_49ba9_row7_col6" class="data row7 col6" >3</td>
      <td id="T_49ba9_row7_col7" class="data row7 col7" >2</td>
      <td id="T_49ba9_row7_col8" class="data row7 col8" >0</td>
      <td id="T_49ba9_row7_col9" class="data row7 col9" >2</td>
      <td id="T_49ba9_row7_col10" class="data row7 col10" >1</td>
      <td id="T_49ba9_row7_col11" class="data row7 col11" >2</td>
      <td id="T_49ba9_row7_col12" class="data row7 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row8_col0" class="data row8 col0" >2020-10-03</td>
      <td id="T_49ba9_row8_col1" class="data row8 col1" >3</td>
      <td id="T_49ba9_row8_col2" class="data row8 col2" >3</td>
      <td id="T_49ba9_row8_col3" class="data row8 col3" >2</td>
      <td id="T_49ba9_row8_col4" class="data row8 col4" >3</td>
      <td id="T_49ba9_row8_col5" class="data row8 col5" >0</td>
      <td id="T_49ba9_row8_col6" class="data row8 col6" >0</td>
      <td id="T_49ba9_row8_col7" class="data row8 col7" >3</td>
      <td id="T_49ba9_row8_col8" class="data row8 col8" >1</td>
      <td id="T_49ba9_row8_col9" class="data row8 col9" >1</td>
      <td id="T_49ba9_row8_col10" class="data row8 col10" >3</td>
      <td id="T_49ba9_row8_col11" class="data row8 col11" >3</td>
      <td id="T_49ba9_row8_col12" class="data row8 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row9_col0" class="data row9 col0" >2020-11-05</td>
      <td id="T_49ba9_row9_col1" class="data row9 col1" >1</td>
      <td id="T_49ba9_row9_col2" class="data row9 col2" >3</td>
      <td id="T_49ba9_row9_col3" class="data row9 col3" >2</td>
      <td id="T_49ba9_row9_col4" class="data row9 col4" >2</td>
      <td id="T_49ba9_row9_col5" class="data row9 col5" >3</td>
      <td id="T_49ba9_row9_col6" class="data row9 col6" >0</td>
      <td id="T_49ba9_row9_col7" class="data row9 col7" >3</td>
      <td id="T_49ba9_row9_col8" class="data row9 col8" >1</td>
      <td id="T_49ba9_row9_col9" class="data row9 col9" >3</td>
      <td id="T_49ba9_row9_col10" class="data row9 col10" >3</td>
      <td id="T_49ba9_row9_col11" class="data row9 col11" >1</td>
      <td id="T_49ba9_row9_col12" class="data row9 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row10_col0" class="data row10 col0" >2020-12-17</td>
      <td id="T_49ba9_row10_col1" class="data row10 col1" >2</td>
      <td id="T_49ba9_row10_col2" class="data row10 col2" >0</td>
      <td id="T_49ba9_row10_col3" class="data row10 col3" >0</td>
      <td id="T_49ba9_row10_col4" class="data row10 col4" >0</td>
      <td id="T_49ba9_row10_col5" class="data row10 col5" >0</td>
      <td id="T_49ba9_row10_col6" class="data row10 col6" >0</td>
      <td id="T_49ba9_row10_col7" class="data row10 col7" >0</td>
      <td id="T_49ba9_row10_col8" class="data row10 col8" >0</td>
      <td id="T_49ba9_row10_col9" class="data row10 col9" >2</td>
      <td id="T_49ba9_row10_col10" class="data row10 col10" >0</td>
      <td id="T_49ba9_row10_col11" class="data row10 col11" >2</td>
      <td id="T_49ba9_row10_col12" class="data row10 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row11_col0" class="data row11 col0" >2021-02-04</td>
      <td id="T_49ba9_row11_col1" class="data row11 col1" >0</td>
      <td id="T_49ba9_row11_col2" class="data row11 col2" >2</td>
      <td id="T_49ba9_row11_col3" class="data row11 col3" >3</td>
      <td id="T_49ba9_row11_col4" class="data row11 col4" >3</td>
      <td id="T_49ba9_row11_col5" class="data row11 col5" >3</td>
      <td id="T_49ba9_row11_col6" class="data row11 col6" >0</td>
      <td id="T_49ba9_row11_col7" class="data row11 col7" >3</td>
      <td id="T_49ba9_row11_col8" class="data row11 col8" >0</td>
      <td id="T_49ba9_row11_col9" class="data row11 col9" >2</td>
      <td id="T_49ba9_row11_col10" class="data row11 col10" >2</td>
      <td id="T_49ba9_row11_col11" class="data row11 col11" >0</td>
      <td id="T_49ba9_row11_col12" class="data row11 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row12_col0" class="data row12 col0" >2021-03-11</td>
      <td id="T_49ba9_row12_col1" class="data row12 col1" >1</td>
      <td id="T_49ba9_row12_col2" class="data row12 col2" >3</td>
      <td id="T_49ba9_row12_col3" class="data row12 col3" >3</td>
      <td id="T_49ba9_row12_col4" class="data row12 col4" >3</td>
      <td id="T_49ba9_row12_col5" class="data row12 col5" >2</td>
      <td id="T_49ba9_row12_col6" class="data row12 col6" >0</td>
      <td id="T_49ba9_row12_col7" class="data row12 col7" >1</td>
      <td id="T_49ba9_row12_col8" class="data row12 col8" >3</td>
      <td id="T_49ba9_row12_col9" class="data row12 col9" >0</td>
      <td id="T_49ba9_row12_col10" class="data row12 col10" >1</td>
      <td id="T_49ba9_row12_col11" class="data row12 col11" >1</td>
      <td id="T_49ba9_row12_col12" class="data row12 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row13_col0" class="data row13 col0" >2021-04-15</td>
      <td id="T_49ba9_row13_col1" class="data row13 col1" >3</td>
      <td id="T_49ba9_row13_col2" class="data row13 col2" >0</td>
      <td id="T_49ba9_row13_col3" class="data row13 col3" >3</td>
      <td id="T_49ba9_row13_col4" class="data row13 col4" >3</td>
      <td id="T_49ba9_row13_col5" class="data row13 col5" >3</td>
      <td id="T_49ba9_row13_col6" class="data row13 col6" >3</td>
      <td id="T_49ba9_row13_col7" class="data row13 col7" >3</td>
      <td id="T_49ba9_row13_col8" class="data row13 col8" >3</td>
      <td id="T_49ba9_row13_col9" class="data row13 col9" >3</td>
      <td id="T_49ba9_row13_col10" class="data row13 col10" >3</td>
      <td id="T_49ba9_row13_col11" class="data row13 col11" >3</td>
      <td id="T_49ba9_row13_col12" class="data row13 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row14_col0" class="data row14 col0" >2021-05-20</td>
      <td id="T_49ba9_row14_col1" class="data row14 col1" >1</td>
      <td id="T_49ba9_row14_col2" class="data row14 col2" >3</td>
      <td id="T_49ba9_row14_col3" class="data row14 col3" >0</td>
      <td id="T_49ba9_row14_col4" class="data row14 col4" >0</td>
      <td id="T_49ba9_row14_col5" class="data row14 col5" >0</td>
      <td id="T_49ba9_row14_col6" class="data row14 col6" >0</td>
      <td id="T_49ba9_row14_col7" class="data row14 col7" >0</td>
      <td id="T_49ba9_row14_col8" class="data row14 col8" >1</td>
      <td id="T_49ba9_row14_col9" class="data row14 col9" >1</td>
      <td id="T_49ba9_row14_col10" class="data row14 col10" >2</td>
      <td id="T_49ba9_row14_col11" class="data row14 col11" >1</td>
      <td id="T_49ba9_row14_col12" class="data row14 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row15_col0" class="data row15 col0" >2021-06-24</td>
      <td id="T_49ba9_row15_col1" class="data row15 col1" >1</td>
      <td id="T_49ba9_row15_col2" class="data row15 col2" >0</td>
      <td id="T_49ba9_row15_col3" class="data row15 col3" >0</td>
      <td id="T_49ba9_row15_col4" class="data row15 col4" >1</td>
      <td id="T_49ba9_row15_col5" class="data row15 col5" >0</td>
      <td id="T_49ba9_row15_col6" class="data row15 col6" >0</td>
      <td id="T_49ba9_row15_col7" class="data row15 col7" >0</td>
      <td id="T_49ba9_row15_col8" class="data row15 col8" >1</td>
      <td id="T_49ba9_row15_col9" class="data row15 col9" >1</td>
      <td id="T_49ba9_row15_col10" class="data row15 col10" >1</td>
      <td id="T_49ba9_row15_col11" class="data row15 col11" >1</td>
      <td id="T_49ba9_row15_col12" class="data row15 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row16_col0" class="data row16 col0" >2021-07-29</td>
      <td id="T_49ba9_row16_col1" class="data row16 col1" >3</td>
      <td id="T_49ba9_row16_col2" class="data row16 col2" >2</td>
      <td id="T_49ba9_row16_col3" class="data row16 col3" >3</td>
      <td id="T_49ba9_row16_col4" class="data row16 col4" >3</td>
      <td id="T_49ba9_row16_col5" class="data row16 col5" >0</td>
      <td id="T_49ba9_row16_col6" class="data row16 col6" >0</td>
      <td id="T_49ba9_row16_col7" class="data row16 col7" >0</td>
      <td id="T_49ba9_row16_col8" class="data row16 col8" >3</td>
      <td id="T_49ba9_row16_col9" class="data row16 col9" >3</td>
      <td id="T_49ba9_row16_col10" class="data row16 col10" >3</td>
      <td id="T_49ba9_row16_col11" class="data row16 col11" >3</td>
      <td id="T_49ba9_row16_col12" class="data row16 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row17_col0" class="data row17 col0" >2021-09-02</td>
      <td id="T_49ba9_row17_col1" class="data row17 col1" >0</td>
      <td id="T_49ba9_row17_col2" class="data row17 col2" >1</td>
      <td id="T_49ba9_row17_col3" class="data row17 col3" >0</td>
      <td id="T_49ba9_row17_col4" class="data row17 col4" >0</td>
      <td id="T_49ba9_row17_col5" class="data row17 col5" >1</td>
      <td id="T_49ba9_row17_col6" class="data row17 col6" >0</td>
      <td id="T_49ba9_row17_col7" class="data row17 col7" >0</td>
      <td id="T_49ba9_row17_col8" class="data row17 col8" >1</td>
      <td id="T_49ba9_row17_col9" class="data row17 col9" >0</td>
      <td id="T_49ba9_row17_col10" class="data row17 col10" >0</td>
      <td id="T_49ba9_row17_col11" class="data row17 col11" >0</td>
      <td id="T_49ba9_row17_col12" class="data row17 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row18_col0" class="data row18 col0" >2021-10-07</td>
      <td id="T_49ba9_row18_col1" class="data row18 col1" >2</td>
      <td id="T_49ba9_row18_col2" class="data row18 col2" >2</td>
      <td id="T_49ba9_row18_col3" class="data row18 col3" >1</td>
      <td id="T_49ba9_row18_col4" class="data row18 col4" >1</td>
      <td id="T_49ba9_row18_col5" class="data row18 col5" >0</td>
      <td id="T_49ba9_row18_col6" class="data row18 col6" >3</td>
      <td id="T_49ba9_row18_col7" class="data row18 col7" >3</td>
      <td id="T_49ba9_row18_col8" class="data row18 col8" >2</td>
      <td id="T_49ba9_row18_col9" class="data row18 col9" >2</td>
      <td id="T_49ba9_row18_col10" class="data row18 col10" >0</td>
      <td id="T_49ba9_row18_col11" class="data row18 col11" >2</td>
      <td id="T_49ba9_row18_col12" class="data row18 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row19_col0" class="data row19 col0" >2021-11-11</td>
      <td id="T_49ba9_row19_col1" class="data row19 col1" >1</td>
      <td id="T_49ba9_row19_col2" class="data row19 col2" >1</td>
      <td id="T_49ba9_row19_col3" class="data row19 col3" >1</td>
      <td id="T_49ba9_row19_col4" class="data row19 col4" >1</td>
      <td id="T_49ba9_row19_col5" class="data row19 col5" >1</td>
      <td id="T_49ba9_row19_col6" class="data row19 col6" >0</td>
      <td id="T_49ba9_row19_col7" class="data row19 col7" >1</td>
      <td id="T_49ba9_row19_col8" class="data row19 col8" >1</td>
      <td id="T_49ba9_row19_col9" class="data row19 col9" >1</td>
      <td id="T_49ba9_row19_col10" class="data row19 col10" >1</td>
      <td id="T_49ba9_row19_col11" class="data row19 col11" >1</td>
      <td id="T_49ba9_row19_col12" class="data row19 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row20_col0" class="data row20 col0" >2021-12-23</td>
      <td id="T_49ba9_row20_col1" class="data row20 col1" >3</td>
      <td id="T_49ba9_row20_col2" class="data row20 col2" >3</td>
      <td id="T_49ba9_row20_col3" class="data row20 col3" >1</td>
      <td id="T_49ba9_row20_col4" class="data row20 col4" >3</td>
      <td id="T_49ba9_row20_col5" class="data row20 col5" >3</td>
      <td id="T_49ba9_row20_col6" class="data row20 col6" >0</td>
      <td id="T_49ba9_row20_col7" class="data row20 col7" >3</td>
      <td id="T_49ba9_row20_col8" class="data row20 col8" >3</td>
      <td id="T_49ba9_row20_col9" class="data row20 col9" >3</td>
      <td id="T_49ba9_row20_col10" class="data row20 col10" >1</td>
      <td id="T_49ba9_row20_col11" class="data row20 col11" >3</td>
      <td id="T_49ba9_row20_col12" class="data row20 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row21_col0" class="data row21 col0" >2022-01-27</td>
      <td id="T_49ba9_row21_col1" class="data row21 col1" >1</td>
      <td id="T_49ba9_row21_col2" class="data row21 col2" >1</td>
      <td id="T_49ba9_row21_col3" class="data row21 col3" >3</td>
      <td id="T_49ba9_row21_col4" class="data row21 col4" >3</td>
      <td id="T_49ba9_row21_col5" class="data row21 col5" >3</td>
      <td id="T_49ba9_row21_col6" class="data row21 col6" >3</td>
      <td id="T_49ba9_row21_col7" class="data row21 col7" >3</td>
      <td id="T_49ba9_row21_col8" class="data row21 col8" >1</td>
      <td id="T_49ba9_row21_col9" class="data row21 col9" >1</td>
      <td id="T_49ba9_row21_col10" class="data row21 col10" >1</td>
      <td id="T_49ba9_row21_col11" class="data row21 col11" >1</td>
      <td id="T_49ba9_row21_col12" class="data row21 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row22_col0" class="data row22 col0" >2022-03-03</td>
      <td id="T_49ba9_row22_col1" class="data row22 col1" >0</td>
      <td id="T_49ba9_row22_col2" class="data row22 col2" >0</td>
      <td id="T_49ba9_row22_col3" class="data row22 col3" >0</td>
      <td id="T_49ba9_row22_col4" class="data row22 col4" >0</td>
      <td id="T_49ba9_row22_col5" class="data row22 col5" >2</td>
      <td id="T_49ba9_row22_col6" class="data row22 col6" >3</td>
      <td id="T_49ba9_row22_col7" class="data row22 col7" >2</td>
      <td id="T_49ba9_row22_col8" class="data row22 col8" >0</td>
      <td id="T_49ba9_row22_col9" class="data row22 col9" >0</td>
      <td id="T_49ba9_row22_col10" class="data row22 col10" >1</td>
      <td id="T_49ba9_row22_col11" class="data row22 col11" >0</td>
      <td id="T_49ba9_row22_col12" class="data row22 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row23_col0" class="data row23 col0" >2022-04-14</td>
      <td id="T_49ba9_row23_col1" class="data row23 col1" >1</td>
      <td id="T_49ba9_row23_col2" class="data row23 col2" >3</td>
      <td id="T_49ba9_row23_col3" class="data row23 col3" >3</td>
      <td id="T_49ba9_row23_col4" class="data row23 col4" >3</td>
      <td id="T_49ba9_row23_col5" class="data row23 col5" >3</td>
      <td id="T_49ba9_row23_col6" class="data row23 col6" >0</td>
      <td id="T_49ba9_row23_col7" class="data row23 col7" >3</td>
      <td id="T_49ba9_row23_col8" class="data row23 col8" >1</td>
      <td id="T_49ba9_row23_col9" class="data row23 col9" >1</td>
      <td id="T_49ba9_row23_col10" class="data row23 col10" >2</td>
      <td id="T_49ba9_row23_col11" class="data row23 col11" >1</td>
      <td id="T_49ba9_row23_col12" class="data row23 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row24_col0" class="data row24 col0" >2022-05-19</td>
      <td id="T_49ba9_row24_col1" class="data row24 col1" >0</td>
      <td id="T_49ba9_row24_col2" class="data row24 col2" >0</td>
      <td id="T_49ba9_row24_col3" class="data row24 col3" >1</td>
      <td id="T_49ba9_row24_col4" class="data row24 col4" >0</td>
      <td id="T_49ba9_row24_col5" class="data row24 col5" >0</td>
      <td id="T_49ba9_row24_col6" class="data row24 col6" >0</td>
      <td id="T_49ba9_row24_col7" class="data row24 col7" >0</td>
      <td id="T_49ba9_row24_col8" class="data row24 col8" >3</td>
      <td id="T_49ba9_row24_col9" class="data row24 col9" >0</td>
      <td id="T_49ba9_row24_col10" class="data row24 col10" >1</td>
      <td id="T_49ba9_row24_col11" class="data row24 col11" >0</td>
      <td id="T_49ba9_row24_col12" class="data row24 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row25_col0" class="data row25 col0" >2022-06-23</td>
      <td id="T_49ba9_row25_col1" class="data row25 col1" >3</td>
      <td id="T_49ba9_row25_col2" class="data row25 col2" >0</td>
      <td id="T_49ba9_row25_col3" class="data row25 col3" >2</td>
      <td id="T_49ba9_row25_col4" class="data row25 col4" >0</td>
      <td id="T_49ba9_row25_col5" class="data row25 col5" >2</td>
      <td id="T_49ba9_row25_col6" class="data row25 col6" >0</td>
      <td id="T_49ba9_row25_col7" class="data row25 col7" >2</td>
      <td id="T_49ba9_row25_col8" class="data row25 col8" >2</td>
      <td id="T_49ba9_row25_col9" class="data row25 col9" >3</td>
      <td id="T_49ba9_row25_col10" class="data row25 col10" >3</td>
      <td id="T_49ba9_row25_col11" class="data row25 col11" >1</td>
      <td id="T_49ba9_row25_col12" class="data row25 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row26_col0" class="data row26 col0" >2022-07-28</td>
      <td id="T_49ba9_row26_col1" class="data row26 col1" >2</td>
      <td id="T_49ba9_row26_col2" class="data row26 col2" >2</td>
      <td id="T_49ba9_row26_col3" class="data row26 col3" >1</td>
      <td id="T_49ba9_row26_col4" class="data row26 col4" >1</td>
      <td id="T_49ba9_row26_col5" class="data row26 col5" >3</td>
      <td id="T_49ba9_row26_col6" class="data row26 col6" >0</td>
      <td id="T_49ba9_row26_col7" class="data row26 col7" >0</td>
      <td id="T_49ba9_row26_col8" class="data row26 col8" >1</td>
      <td id="T_49ba9_row26_col9" class="data row26 col9" >2</td>
      <td id="T_49ba9_row26_col10" class="data row26 col10" >2</td>
      <td id="T_49ba9_row26_col11" class="data row26 col11" >2</td>
      <td id="T_49ba9_row26_col12" class="data row26 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row27_col0" class="data row27 col0" >2022-09-01</td>
      <td id="T_49ba9_row27_col1" class="data row27 col1" >1</td>
      <td id="T_49ba9_row27_col2" class="data row27 col2" >0</td>
      <td id="T_49ba9_row27_col3" class="data row27 col3" >0</td>
      <td id="T_49ba9_row27_col4" class="data row27 col4" >0</td>
      <td id="T_49ba9_row27_col5" class="data row27 col5" >0</td>
      <td id="T_49ba9_row27_col6" class="data row27 col6" >3</td>
      <td id="T_49ba9_row27_col7" class="data row27 col7" >0</td>
      <td id="T_49ba9_row27_col8" class="data row27 col8" >3</td>
      <td id="T_49ba9_row27_col9" class="data row27 col9" >1</td>
      <td id="T_49ba9_row27_col10" class="data row27 col10" >2</td>
      <td id="T_49ba9_row27_col11" class="data row27 col11" >1</td>
      <td id="T_49ba9_row27_col12" class="data row27 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row28_col0" class="data row28 col0" >2022-10-06</td>
      <td id="T_49ba9_row28_col1" class="data row28 col1" >3</td>
      <td id="T_49ba9_row28_col2" class="data row28 col2" >3</td>
      <td id="T_49ba9_row28_col3" class="data row28 col3" >0</td>
      <td id="T_49ba9_row28_col4" class="data row28 col4" >0</td>
      <td id="T_49ba9_row28_col5" class="data row28 col5" >0</td>
      <td id="T_49ba9_row28_col6" class="data row28 col6" >3</td>
      <td id="T_49ba9_row28_col7" class="data row28 col7" >0</td>
      <td id="T_49ba9_row28_col8" class="data row28 col8" >3</td>
      <td id="T_49ba9_row28_col9" class="data row28 col9" >1</td>
      <td id="T_49ba9_row28_col10" class="data row28 col10" >2</td>
      <td id="T_49ba9_row28_col11" class="data row28 col11" >3</td>
      <td id="T_49ba9_row28_col12" class="data row28 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row29_col0" class="data row29 col0" >2022-11-10</td>
      <td id="T_49ba9_row29_col1" class="data row29 col1" >1</td>
      <td id="T_49ba9_row29_col2" class="data row29 col2" >1</td>
      <td id="T_49ba9_row29_col3" class="data row29 col3" >1</td>
      <td id="T_49ba9_row29_col4" class="data row29 col4" >2</td>
      <td id="T_49ba9_row29_col5" class="data row29 col5" >1</td>
      <td id="T_49ba9_row29_col6" class="data row29 col6" >3</td>
      <td id="T_49ba9_row29_col7" class="data row29 col7" >1</td>
      <td id="T_49ba9_row29_col8" class="data row29 col8" >1</td>
      <td id="T_49ba9_row29_col9" class="data row29 col9" >1</td>
      <td id="T_49ba9_row29_col10" class="data row29 col10" >3</td>
      <td id="T_49ba9_row29_col11" class="data row29 col11" >1</td>
      <td id="T_49ba9_row29_col12" class="data row29 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row30_col0" class="data row30 col0" >2022-12-22</td>
      <td id="T_49ba9_row30_col1" class="data row30 col1" >0</td>
      <td id="T_49ba9_row30_col2" class="data row30 col2" >0</td>
      <td id="T_49ba9_row30_col3" class="data row30 col3" >0</td>
      <td id="T_49ba9_row30_col4" class="data row30 col4" >0</td>
      <td id="T_49ba9_row30_col5" class="data row30 col5" >0</td>
      <td id="T_49ba9_row30_col6" class="data row30 col6" >0</td>
      <td id="T_49ba9_row30_col7" class="data row30 col7" >0</td>
      <td id="T_49ba9_row30_col8" class="data row30 col8" >0</td>
      <td id="T_49ba9_row30_col9" class="data row30 col9" >0</td>
      <td id="T_49ba9_row30_col10" class="data row30 col10" >0</td>
      <td id="T_49ba9_row30_col11" class="data row30 col11" >0</td>
      <td id="T_49ba9_row30_col12" class="data row30 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row31_col0" class="data row31 col0" >2023-02-09</td>
      <td id="T_49ba9_row31_col1" class="data row31 col1" >1</td>
      <td id="T_49ba9_row31_col2" class="data row31 col2" >1</td>
      <td id="T_49ba9_row31_col3" class="data row31 col3" >1</td>
      <td id="T_49ba9_row31_col4" class="data row31 col4" >1</td>
      <td id="T_49ba9_row31_col5" class="data row31 col5" >1</td>
      <td id="T_49ba9_row31_col6" class="data row31 col6" >3</td>
      <td id="T_49ba9_row31_col7" class="data row31 col7" >1</td>
      <td id="T_49ba9_row31_col8" class="data row31 col8" >1</td>
      <td id="T_49ba9_row31_col9" class="data row31 col9" >3</td>
      <td id="T_49ba9_row31_col10" class="data row31 col10" >1</td>
      <td id="T_49ba9_row31_col11" class="data row31 col11" >1</td>
      <td id="T_49ba9_row31_col12" class="data row31 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row32_col0" class="data row32 col0" >2023-03-16</td>
      <td id="T_49ba9_row32_col1" class="data row32 col1" >0</td>
      <td id="T_49ba9_row32_col2" class="data row32 col2" >0</td>
      <td id="T_49ba9_row32_col3" class="data row32 col3" >0</td>
      <td id="T_49ba9_row32_col4" class="data row32 col4" >0</td>
      <td id="T_49ba9_row32_col5" class="data row32 col5" >0</td>
      <td id="T_49ba9_row32_col6" class="data row32 col6" >3</td>
      <td id="T_49ba9_row32_col7" class="data row32 col7" >0</td>
      <td id="T_49ba9_row32_col8" class="data row32 col8" >0</td>
      <td id="T_49ba9_row32_col9" class="data row32 col9" >3</td>
      <td id="T_49ba9_row32_col10" class="data row32 col10" >1</td>
      <td id="T_49ba9_row32_col11" class="data row32 col11" >0</td>
      <td id="T_49ba9_row32_col12" class="data row32 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row33_col0" class="data row33 col0" >2023-04-27</td>
      <td id="T_49ba9_row33_col1" class="data row33 col1" >1</td>
      <td id="T_49ba9_row33_col2" class="data row33 col2" >0</td>
      <td id="T_49ba9_row33_col3" class="data row33 col3" >3</td>
      <td id="T_49ba9_row33_col4" class="data row33 col4" >3</td>
      <td id="T_49ba9_row33_col5" class="data row33 col5" >0</td>
      <td id="T_49ba9_row33_col6" class="data row33 col6" >3</td>
      <td id="T_49ba9_row33_col7" class="data row33 col7" >1</td>
      <td id="T_49ba9_row33_col8" class="data row33 col8" >1</td>
      <td id="T_49ba9_row33_col9" class="data row33 col9" >0</td>
      <td id="T_49ba9_row33_col10" class="data row33 col10" >0</td>
      <td id="T_49ba9_row33_col11" class="data row33 col11" >1</td>
      <td id="T_49ba9_row33_col12" class="data row33 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row34_col0" class="data row34 col0" >2023-06-01</td>
      <td id="T_49ba9_row34_col1" class="data row34 col1" >3</td>
      <td id="T_49ba9_row34_col2" class="data row34 col2" >3</td>
      <td id="T_49ba9_row34_col3" class="data row34 col3" >2</td>
      <td id="T_49ba9_row34_col4" class="data row34 col4" >2</td>
      <td id="T_49ba9_row34_col5" class="data row34 col5" >0</td>
      <td id="T_49ba9_row34_col6" class="data row34 col6" >3</td>
      <td id="T_49ba9_row34_col7" class="data row34 col7" >3</td>
      <td id="T_49ba9_row34_col8" class="data row34 col8" >3</td>
      <td id="T_49ba9_row34_col9" class="data row34 col9" >3</td>
      <td id="T_49ba9_row34_col10" class="data row34 col10" >0</td>
      <td id="T_49ba9_row34_col11" class="data row34 col11" >3</td>
      <td id="T_49ba9_row34_col12" class="data row34 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row35_col0" class="data row35 col0" >2023-07-06</td>
      <td id="T_49ba9_row35_col1" class="data row35 col1" >2</td>
      <td id="T_49ba9_row35_col2" class="data row35 col2" >2</td>
      <td id="T_49ba9_row35_col3" class="data row35 col3" >1</td>
      <td id="T_49ba9_row35_col4" class="data row35 col4" >3</td>
      <td id="T_49ba9_row35_col5" class="data row35 col5" >2</td>
      <td id="T_49ba9_row35_col6" class="data row35 col6" >0</td>
      <td id="T_49ba9_row35_col7" class="data row35 col7" >2</td>
      <td id="T_49ba9_row35_col8" class="data row35 col8" >1</td>
      <td id="T_49ba9_row35_col9" class="data row35 col9" >3</td>
      <td id="T_49ba9_row35_col10" class="data row35 col10" >3</td>
      <td id="T_49ba9_row35_col11" class="data row35 col11" >2</td>
      <td id="T_49ba9_row35_col12" class="data row35 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row36_col0" class="data row36 col0" >2023-08-10</td>
      <td id="T_49ba9_row36_col1" class="data row36 col1" >3</td>
      <td id="T_49ba9_row36_col2" class="data row36 col2" >2</td>
      <td id="T_49ba9_row36_col3" class="data row36 col3" >3</td>
      <td id="T_49ba9_row36_col4" class="data row36 col4" >3</td>
      <td id="T_49ba9_row36_col5" class="data row36 col5" >3</td>
      <td id="T_49ba9_row36_col6" class="data row36 col6" >0</td>
      <td id="T_49ba9_row36_col7" class="data row36 col7" >3</td>
      <td id="T_49ba9_row36_col8" class="data row36 col8" >3</td>
      <td id="T_49ba9_row36_col9" class="data row36 col9" >3</td>
      <td id="T_49ba9_row36_col10" class="data row36 col10" >3</td>
      <td id="T_49ba9_row36_col11" class="data row36 col11" >3</td>
      <td id="T_49ba9_row36_col12" class="data row36 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row37_col0" class="data row37 col0" >2023-09-14</td>
      <td id="T_49ba9_row37_col1" class="data row37 col1" >2</td>
      <td id="T_49ba9_row37_col2" class="data row37 col2" >2</td>
      <td id="T_49ba9_row37_col3" class="data row37 col3" >2</td>
      <td id="T_49ba9_row37_col4" class="data row37 col4" >2</td>
      <td id="T_49ba9_row37_col5" class="data row37 col5" >2</td>
      <td id="T_49ba9_row37_col6" class="data row37 col6" >3</td>
      <td id="T_49ba9_row37_col7" class="data row37 col7" >2</td>
      <td id="T_49ba9_row37_col8" class="data row37 col8" >1</td>
      <td id="T_49ba9_row37_col9" class="data row37 col9" >2</td>
      <td id="T_49ba9_row37_col10" class="data row37 col10" >2</td>
      <td id="T_49ba9_row37_col11" class="data row37 col11" >2</td>
      <td id="T_49ba9_row37_col12" class="data row37 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row38_col0" class="data row38 col0" >2023-10-19</td>
      <td id="T_49ba9_row38_col1" class="data row38 col1" >0</td>
      <td id="T_49ba9_row38_col2" class="data row38 col2" >2</td>
      <td id="T_49ba9_row38_col3" class="data row38 col3" >2</td>
      <td id="T_49ba9_row38_col4" class="data row38 col4" >2</td>
      <td id="T_49ba9_row38_col5" class="data row38 col5" >2</td>
      <td id="T_49ba9_row38_col6" class="data row38 col6" >3</td>
      <td id="T_49ba9_row38_col7" class="data row38 col7" >2</td>
      <td id="T_49ba9_row38_col8" class="data row38 col8" >2</td>
      <td id="T_49ba9_row38_col9" class="data row38 col9" >0</td>
      <td id="T_49ba9_row38_col10" class="data row38 col10" >0</td>
      <td id="T_49ba9_row38_col11" class="data row38 col11" >0</td>
      <td id="T_49ba9_row38_col12" class="data row38 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row39_col0" class="data row39 col0" >2023-11-30</td>
      <td id="T_49ba9_row39_col1" class="data row39 col1" >3</td>
      <td id="T_49ba9_row39_col2" class="data row39 col2" >3</td>
      <td id="T_49ba9_row39_col3" class="data row39 col3" >3</td>
      <td id="T_49ba9_row39_col4" class="data row39 col4" >3</td>
      <td id="T_49ba9_row39_col5" class="data row39 col5" >3</td>
      <td id="T_49ba9_row39_col6" class="data row39 col6" >3</td>
      <td id="T_49ba9_row39_col7" class="data row39 col7" >3</td>
      <td id="T_49ba9_row39_col8" class="data row39 col8" >3</td>
      <td id="T_49ba9_row39_col9" class="data row39 col9" >0</td>
      <td id="T_49ba9_row39_col10" class="data row39 col10" >0</td>
      <td id="T_49ba9_row39_col11" class="data row39 col11" >3</td>
      <td id="T_49ba9_row39_col12" class="data row39 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row40_col0" class="data row40 col0" >2024-01-11</td>
      <td id="T_49ba9_row40_col1" class="data row40 col1" >2</td>
      <td id="T_49ba9_row40_col2" class="data row40 col2" >2</td>
      <td id="T_49ba9_row40_col3" class="data row40 col3" >3</td>
      <td id="T_49ba9_row40_col4" class="data row40 col4" >3</td>
      <td id="T_49ba9_row40_col5" class="data row40 col5" >2</td>
      <td id="T_49ba9_row40_col6" class="data row40 col6" >3</td>
      <td id="T_49ba9_row40_col7" class="data row40 col7" >1</td>
      <td id="T_49ba9_row40_col8" class="data row40 col8" >1</td>
      <td id="T_49ba9_row40_col9" class="data row40 col9" >1</td>
      <td id="T_49ba9_row40_col10" class="data row40 col10" >1</td>
      <td id="T_49ba9_row40_col11" class="data row40 col11" >2</td>
      <td id="T_49ba9_row40_col12" class="data row40 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row41_col0" class="data row41 col0" >2024-02-15</td>
      <td id="T_49ba9_row41_col1" class="data row41 col1" >3</td>
      <td id="T_49ba9_row41_col2" class="data row41 col2" >3</td>
      <td id="T_49ba9_row41_col3" class="data row41 col3" >2</td>
      <td id="T_49ba9_row41_col4" class="data row41 col4" >2</td>
      <td id="T_49ba9_row41_col5" class="data row41 col5" >2</td>
      <td id="T_49ba9_row41_col6" class="data row41 col6" >0</td>
      <td id="T_49ba9_row41_col7" class="data row41 col7" >2</td>
      <td id="T_49ba9_row41_col8" class="data row41 col8" >3</td>
      <td id="T_49ba9_row41_col9" class="data row41 col9" >3</td>
      <td id="T_49ba9_row41_col10" class="data row41 col10" >3</td>
      <td id="T_49ba9_row41_col11" class="data row41 col11" >3</td>
      <td id="T_49ba9_row41_col12" class="data row41 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row42_col0" class="data row42 col0" >2024-03-21</td>
      <td id="T_49ba9_row42_col1" class="data row42 col1" >3</td>
      <td id="T_49ba9_row42_col2" class="data row42 col2" >3</td>
      <td id="T_49ba9_row42_col3" class="data row42 col3" >3</td>
      <td id="T_49ba9_row42_col4" class="data row42 col4" >3</td>
      <td id="T_49ba9_row42_col5" class="data row42 col5" >3</td>
      <td id="T_49ba9_row42_col6" class="data row42 col6" >0</td>
      <td id="T_49ba9_row42_col7" class="data row42 col7" >3</td>
      <td id="T_49ba9_row42_col8" class="data row42 col8" >3</td>
      <td id="T_49ba9_row42_col9" class="data row42 col9" >0</td>
      <td id="T_49ba9_row42_col10" class="data row42 col10" >2</td>
      <td id="T_49ba9_row42_col11" class="data row42 col11" >3</td>
      <td id="T_49ba9_row42_col12" class="data row42 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row43_col0" class="data row43 col0" >2024-04-25</td>
      <td id="T_49ba9_row43_col1" class="data row43 col1" >2</td>
      <td id="T_49ba9_row43_col2" class="data row43 col2" >3</td>
      <td id="T_49ba9_row43_col3" class="data row43 col3" >0</td>
      <td id="T_49ba9_row43_col4" class="data row43 col4" >0</td>
      <td id="T_49ba9_row43_col5" class="data row43 col5" >3</td>
      <td id="T_49ba9_row43_col6" class="data row43 col6" >0</td>
      <td id="T_49ba9_row43_col7" class="data row43 col7" >2</td>
      <td id="T_49ba9_row43_col8" class="data row43 col8" >2</td>
      <td id="T_49ba9_row43_col9" class="data row43 col9" >2</td>
      <td id="T_49ba9_row43_col10" class="data row43 col10" >2</td>
      <td id="T_49ba9_row43_col11" class="data row43 col11" >2</td>
      <td id="T_49ba9_row43_col12" class="data row43 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row44_col0" class="data row44 col0" >2024-05-30</td>
      <td id="T_49ba9_row44_col1" class="data row44 col1" >3</td>
      <td id="T_49ba9_row44_col2" class="data row44 col2" >0</td>
      <td id="T_49ba9_row44_col3" class="data row44 col3" >3</td>
      <td id="T_49ba9_row44_col4" class="data row44 col4" >3</td>
      <td id="T_49ba9_row44_col5" class="data row44 col5" >3</td>
      <td id="T_49ba9_row44_col6" class="data row44 col6" >3</td>
      <td id="T_49ba9_row44_col7" class="data row44 col7" >3</td>
      <td id="T_49ba9_row44_col8" class="data row44 col8" >2</td>
      <td id="T_49ba9_row44_col9" class="data row44 col9" >2</td>
      <td id="T_49ba9_row44_col10" class="data row44 col10" >3</td>
      <td id="T_49ba9_row44_col11" class="data row44 col11" >3</td>
      <td id="T_49ba9_row44_col12" class="data row44 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row45_col0" class="data row45 col0" >2024-07-11</td>
      <td id="T_49ba9_row45_col1" class="data row45 col1" >3</td>
      <td id="T_49ba9_row45_col2" class="data row45 col2" >2</td>
      <td id="T_49ba9_row45_col3" class="data row45 col3" >3</td>
      <td id="T_49ba9_row45_col4" class="data row45 col4" >3</td>
      <td id="T_49ba9_row45_col5" class="data row45 col5" >3</td>
      <td id="T_49ba9_row45_col6" class="data row45 col6" >0</td>
      <td id="T_49ba9_row45_col7" class="data row45 col7" >3</td>
      <td id="T_49ba9_row45_col8" class="data row45 col8" >3</td>
      <td id="T_49ba9_row45_col9" class="data row45 col9" >3</td>
      <td id="T_49ba9_row45_col10" class="data row45 col10" >3</td>
      <td id="T_49ba9_row45_col11" class="data row45 col11" >3</td>
      <td id="T_49ba9_row45_col12" class="data row45 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row46_col0" class="data row46 col0" >2024-08-15</td>
      <td id="T_49ba9_row46_col1" class="data row46 col1" >2</td>
      <td id="T_49ba9_row46_col2" class="data row46 col2" >1</td>
      <td id="T_49ba9_row46_col3" class="data row46 col3" >3</td>
      <td id="T_49ba9_row46_col4" class="data row46 col4" >3</td>
      <td id="T_49ba9_row46_col5" class="data row46 col5" >2</td>
      <td id="T_49ba9_row46_col6" class="data row46 col6" >3</td>
      <td id="T_49ba9_row46_col7" class="data row46 col7" >1</td>
      <td id="T_49ba9_row46_col8" class="data row46 col8" >1</td>
      <td id="T_49ba9_row46_col9" class="data row46 col9" >0</td>
      <td id="T_49ba9_row46_col10" class="data row46 col10" >0</td>
      <td id="T_49ba9_row46_col11" class="data row46 col11" >2</td>
      <td id="T_49ba9_row46_col12" class="data row46 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row47_col0" class="data row47 col0" >2024-09-19</td>
      <td id="T_49ba9_row47_col1" class="data row47 col1" >1</td>
      <td id="T_49ba9_row47_col2" class="data row47 col2" >3</td>
      <td id="T_49ba9_row47_col3" class="data row47 col3" >1</td>
      <td id="T_49ba9_row47_col4" class="data row47 col4" >1</td>
      <td id="T_49ba9_row47_col5" class="data row47 col5" >1</td>
      <td id="T_49ba9_row47_col6" class="data row47 col6" >0</td>
      <td id="T_49ba9_row47_col7" class="data row47 col7" >1</td>
      <td id="T_49ba9_row47_col8" class="data row47 col8" >2</td>
      <td id="T_49ba9_row47_col9" class="data row47 col9" >1</td>
      <td id="T_49ba9_row47_col10" class="data row47 col10" >1</td>
      <td id="T_49ba9_row47_col11" class="data row47 col11" >1</td>
      <td id="T_49ba9_row47_col12" class="data row47 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row48_col0" class="data row48 col0" >2024-10-24</td>
      <td id="T_49ba9_row48_col1" class="data row48 col1" >0</td>
      <td id="T_49ba9_row48_col2" class="data row48 col2" >3</td>
      <td id="T_49ba9_row48_col3" class="data row48 col3" >0</td>
      <td id="T_49ba9_row48_col4" class="data row48 col4" >3</td>
      <td id="T_49ba9_row48_col5" class="data row48 col5" >3</td>
      <td id="T_49ba9_row48_col6" class="data row48 col6" >3</td>
      <td id="T_49ba9_row48_col7" class="data row48 col7" >3</td>
      <td id="T_49ba9_row48_col8" class="data row48 col8" >3</td>
      <td id="T_49ba9_row48_col9" class="data row48 col9" >0</td>
      <td id="T_49ba9_row48_col10" class="data row48 col10" >1</td>
      <td id="T_49ba9_row48_col11" class="data row48 col11" >0</td>
      <td id="T_49ba9_row48_col12" class="data row48 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row49_col0" class="data row49 col0" >2024-12-05</td>
      <td id="T_49ba9_row49_col1" class="data row49 col1" >0</td>
      <td id="T_49ba9_row49_col2" class="data row49 col2" >3</td>
      <td id="T_49ba9_row49_col3" class="data row49 col3" >3</td>
      <td id="T_49ba9_row49_col4" class="data row49 col4" >3</td>
      <td id="T_49ba9_row49_col5" class="data row49 col5" >3</td>
      <td id="T_49ba9_row49_col6" class="data row49 col6" >0</td>
      <td id="T_49ba9_row49_col7" class="data row49 col7" >3</td>
      <td id="T_49ba9_row49_col8" class="data row49 col8" >0</td>
      <td id="T_49ba9_row49_col9" class="data row49 col9" >0</td>
      <td id="T_49ba9_row49_col10" class="data row49 col10" >2</td>
      <td id="T_49ba9_row49_col11" class="data row49 col11" >1</td>
      <td id="T_49ba9_row49_col12" class="data row49 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row50_col0" class="data row50 col0" >2025-01-16</td>
      <td id="T_49ba9_row50_col1" class="data row50 col1" >0</td>
      <td id="T_49ba9_row50_col2" class="data row50 col2" >3</td>
      <td id="T_49ba9_row50_col3" class="data row50 col3" >0</td>
      <td id="T_49ba9_row50_col4" class="data row50 col4" >2</td>
      <td id="T_49ba9_row50_col5" class="data row50 col5" >2</td>
      <td id="T_49ba9_row50_col6" class="data row50 col6" >0</td>
      <td id="T_49ba9_row50_col7" class="data row50 col7" >2</td>
      <td id="T_49ba9_row50_col8" class="data row50 col8" >0</td>
      <td id="T_49ba9_row50_col9" class="data row50 col9" >0</td>
      <td id="T_49ba9_row50_col10" class="data row50 col10" >1</td>
      <td id="T_49ba9_row50_col11" class="data row50 col11" >0</td>
      <td id="T_49ba9_row50_col12" class="data row50 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row51_col0" class="data row51 col0" >2025-02-20</td>
      <td id="T_49ba9_row51_col1" class="data row51 col1" >1</td>
      <td id="T_49ba9_row51_col2" class="data row51 col2" >3</td>
      <td id="T_49ba9_row51_col3" class="data row51 col3" >3</td>
      <td id="T_49ba9_row51_col4" class="data row51 col4" >3</td>
      <td id="T_49ba9_row51_col5" class="data row51 col5" >1</td>
      <td id="T_49ba9_row51_col6" class="data row51 col6" >0</td>
      <td id="T_49ba9_row51_col7" class="data row51 col7" >1</td>
      <td id="T_49ba9_row51_col8" class="data row51 col8" >0</td>
      <td id="T_49ba9_row51_col9" class="data row51 col9" >3</td>
      <td id="T_49ba9_row51_col10" class="data row51 col10" >2</td>
      <td id="T_49ba9_row51_col11" class="data row51 col11" >0</td>
      <td id="T_49ba9_row51_col12" class="data row51 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row52_col0" class="data row52 col0" >2025-03-27</td>
      <td id="T_49ba9_row52_col1" class="data row52 col1" >0</td>
      <td id="T_49ba9_row52_col2" class="data row52 col2" >0</td>
      <td id="T_49ba9_row52_col3" class="data row52 col3" >0</td>
      <td id="T_49ba9_row52_col4" class="data row52 col4" >0</td>
      <td id="T_49ba9_row52_col5" class="data row52 col5" >0</td>
      <td id="T_49ba9_row52_col6" class="data row52 col6" >3</td>
      <td id="T_49ba9_row52_col7" class="data row52 col7" >0</td>
      <td id="T_49ba9_row52_col8" class="data row52 col8" >0</td>
      <td id="T_49ba9_row52_col9" class="data row52 col9" >3</td>
      <td id="T_49ba9_row52_col10" class="data row52 col10" >3</td>
      <td id="T_49ba9_row52_col11" class="data row52 col11" >0</td>
      <td id="T_49ba9_row52_col12" class="data row52 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row53_col0" class="data row53 col0" >2025-05-01</td>
      <td id="T_49ba9_row53_col1" class="data row53 col1" >3</td>
      <td id="T_49ba9_row53_col2" class="data row53 col2" >2</td>
      <td id="T_49ba9_row53_col3" class="data row53 col3" >0</td>
      <td id="T_49ba9_row53_col4" class="data row53 col4" >1</td>
      <td id="T_49ba9_row53_col5" class="data row53 col5" >3</td>
      <td id="T_49ba9_row53_col6" class="data row53 col6" >3</td>
      <td id="T_49ba9_row53_col7" class="data row53 col7" >0</td>
      <td id="T_49ba9_row53_col8" class="data row53 col8" >0</td>
      <td id="T_49ba9_row53_col9" class="data row53 col9" >3</td>
      <td id="T_49ba9_row53_col10" class="data row53 col10" >1</td>
      <td id="T_49ba9_row53_col11" class="data row53 col11" >3</td>
      <td id="T_49ba9_row53_col12" class="data row53 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row54_col0" class="data row54 col0" >2025-06-05</td>
      <td id="T_49ba9_row54_col1" class="data row54 col1" >0</td>
      <td id="T_49ba9_row54_col2" class="data row54 col2" >0</td>
      <td id="T_49ba9_row54_col3" class="data row54 col3" >0</td>
      <td id="T_49ba9_row54_col4" class="data row54 col4" >1</td>
      <td id="T_49ba9_row54_col5" class="data row54 col5" >2</td>
      <td id="T_49ba9_row54_col6" class="data row54 col6" >0</td>
      <td id="T_49ba9_row54_col7" class="data row54 col7" >1</td>
      <td id="T_49ba9_row54_col8" class="data row54 col8" >0</td>
      <td id="T_49ba9_row54_col9" class="data row54 col9" >0</td>
      <td id="T_49ba9_row54_col10" class="data row54 col10" >2</td>
      <td id="T_49ba9_row54_col11" class="data row54 col11" >0</td>
      <td id="T_49ba9_row54_col12" class="data row54 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row55_col0" class="data row55 col0" >2025-07-17</td>
      <td id="T_49ba9_row55_col1" class="data row55 col1" >1</td>
      <td id="T_49ba9_row55_col2" class="data row55 col2" >1</td>
      <td id="T_49ba9_row55_col3" class="data row55 col3" >2</td>
      <td id="T_49ba9_row55_col4" class="data row55 col4" >2</td>
      <td id="T_49ba9_row55_col5" class="data row55 col5" >1</td>
      <td id="T_49ba9_row55_col6" class="data row55 col6" >0</td>
      <td id="T_49ba9_row55_col7" class="data row55 col7" >1</td>
      <td id="T_49ba9_row55_col8" class="data row55 col8" >1</td>
      <td id="T_49ba9_row55_col9" class="data row55 col9" >0</td>
      <td id="T_49ba9_row55_col10" class="data row55 col10" >1</td>
      <td id="T_49ba9_row55_col11" class="data row55 col11" >1</td>
      <td id="T_49ba9_row55_col12" class="data row55 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row56_col0" class="data row56 col0" >2025-08-21</td>
      <td id="T_49ba9_row56_col1" class="data row56 col1" >2</td>
      <td id="T_49ba9_row56_col2" class="data row56 col2" >3</td>
      <td id="T_49ba9_row56_col3" class="data row56 col3" >0</td>
      <td id="T_49ba9_row56_col4" class="data row56 col4" >0</td>
      <td id="T_49ba9_row56_col5" class="data row56 col5" >3</td>
      <td id="T_49ba9_row56_col6" class="data row56 col6" >0</td>
      <td id="T_49ba9_row56_col7" class="data row56 col7" >2</td>
      <td id="T_49ba9_row56_col8" class="data row56 col8" >3</td>
      <td id="T_49ba9_row56_col9" class="data row56 col9" >0</td>
      <td id="T_49ba9_row56_col10" class="data row56 col10" >1</td>
      <td id="T_49ba9_row56_col11" class="data row56 col11" >2</td>
      <td id="T_49ba9_row56_col12" class="data row56 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row57_col0" class="data row57 col0" >2025-09-25</td>
      <td id="T_49ba9_row57_col1" class="data row57 col1" >3</td>
      <td id="T_49ba9_row57_col2" class="data row57 col2" >1</td>
      <td id="T_49ba9_row57_col3" class="data row57 col3" >3</td>
      <td id="T_49ba9_row57_col4" class="data row57 col4" >3</td>
      <td id="T_49ba9_row57_col5" class="data row57 col5" >0</td>
      <td id="T_49ba9_row57_col6" class="data row57 col6" >3</td>
      <td id="T_49ba9_row57_col7" class="data row57 col7" >0</td>
      <td id="T_49ba9_row57_col8" class="data row57 col8" >1</td>
      <td id="T_49ba9_row57_col9" class="data row57 col9" >3</td>
      <td id="T_49ba9_row57_col10" class="data row57 col10" >2</td>
      <td id="T_49ba9_row57_col11" class="data row57 col11" >3</td>
      <td id="T_49ba9_row57_col12" class="data row57 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row58_col0" class="data row58 col0" >2025-10-30</td>
      <td id="T_49ba9_row58_col1" class="data row58 col1" >0</td>
      <td id="T_49ba9_row58_col2" class="data row58 col2" >2</td>
      <td id="T_49ba9_row58_col3" class="data row58 col3" >0</td>
      <td id="T_49ba9_row58_col4" class="data row58 col4" >3</td>
      <td id="T_49ba9_row58_col5" class="data row58 col5" >0</td>
      <td id="T_49ba9_row58_col6" class="data row58 col6" >0</td>
      <td id="T_49ba9_row58_col7" class="data row58 col7" >3</td>
      <td id="T_49ba9_row58_col8" class="data row58 col8" >0</td>
      <td id="T_49ba9_row58_col9" class="data row58 col9" >0</td>
      <td id="T_49ba9_row58_col10" class="data row58 col10" >1</td>
      <td id="T_49ba9_row58_col11" class="data row58 col11" >0</td>
      <td id="T_49ba9_row58_col12" class="data row58 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row59_col0" class="data row59 col0" >2025-12-11</td>
      <td id="T_49ba9_row59_col1" class="data row59 col1" >2</td>
      <td id="T_49ba9_row59_col2" class="data row59 col2" >3</td>
      <td id="T_49ba9_row59_col3" class="data row59 col3" >2</td>
      <td id="T_49ba9_row59_col4" class="data row59 col4" >2</td>
      <td id="T_49ba9_row59_col5" class="data row59 col5" >0</td>
      <td id="T_49ba9_row59_col6" class="data row59 col6" >0</td>
      <td id="T_49ba9_row59_col7" class="data row59 col7" >2</td>
      <td id="T_49ba9_row59_col8" class="data row59 col8" >2</td>
      <td id="T_49ba9_row59_col9" class="data row59 col9" >2</td>
      <td id="T_49ba9_row59_col10" class="data row59 col10" >0</td>
      <td id="T_49ba9_row59_col11" class="data row59 col11" >2</td>
      <td id="T_49ba9_row59_col12" class="data row59 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row60_col0" class="data row60 col0" >2026-01-29</td>
      <td id="T_49ba9_row60_col1" class="data row60 col1" >0</td>
      <td id="T_49ba9_row60_col2" class="data row60 col2" >0</td>
      <td id="T_49ba9_row60_col3" class="data row60 col3" >0</td>
      <td id="T_49ba9_row60_col4" class="data row60 col4" >0</td>
      <td id="T_49ba9_row60_col5" class="data row60 col5" >0</td>
      <td id="T_49ba9_row60_col6" class="data row60 col6" >3</td>
      <td id="T_49ba9_row60_col7" class="data row60 col7" >2</td>
      <td id="T_49ba9_row60_col8" class="data row60 col8" >3</td>
      <td id="T_49ba9_row60_col9" class="data row60 col9" >3</td>
      <td id="T_49ba9_row60_col10" class="data row60 col10" >2</td>
      <td id="T_49ba9_row60_col11" class="data row60 col11" >3</td>
      <td id="T_49ba9_row60_col12" class="data row60 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row61_col0" class="data row61 col0" >2026-03-05</td>
      <td id="T_49ba9_row61_col1" class="data row61 col1" >3</td>
      <td id="T_49ba9_row61_col2" class="data row61 col2" >1</td>
      <td id="T_49ba9_row61_col3" class="data row61 col3" >0</td>
      <td id="T_49ba9_row61_col4" class="data row61 col4" >0</td>
      <td id="T_49ba9_row61_col5" class="data row61 col5" >2</td>
      <td id="T_49ba9_row61_col6" class="data row61 col6" >0</td>
      <td id="T_49ba9_row61_col7" class="data row61 col7" >2</td>
      <td id="T_49ba9_row61_col8" class="data row61 col8" >3</td>
      <td id="T_49ba9_row61_col9" class="data row61 col9" >1</td>
      <td id="T_49ba9_row61_col10" class="data row61 col10" >0</td>
      <td id="T_49ba9_row61_col11" class="data row61 col11" >0</td>
      <td id="T_49ba9_row61_col12" class="data row61 col12" >0</td>
    </tr>
    <tr>
      <td id="T_49ba9_row62_col0" class="data row62 col0" >2026-04-09</td>
      <td id="T_49ba9_row62_col1" class="data row62 col1" >2</td>
      <td id="T_49ba9_row62_col2" class="data row62 col2" >2</td>
      <td id="T_49ba9_row62_col3" class="data row62 col3" >2</td>
      <td id="T_49ba9_row62_col4" class="data row62 col4" >2</td>
      <td id="T_49ba9_row62_col5" class="data row62 col5" >2</td>
      <td id="T_49ba9_row62_col6" class="data row62 col6" >0</td>
      <td id="T_49ba9_row62_col7" class="data row62 col7" >0</td>
      <td id="T_49ba9_row62_col8" class="data row62 col8" >2</td>
      <td id="T_49ba9_row62_col9" class="data row62 col9" >0</td>
      <td id="T_49ba9_row62_col10" class="data row62 col10" >0</td>
      <td id="T_49ba9_row62_col11" class="data row62 col11" >2</td>
      <td id="T_49ba9_row62_col12" class="data row62 col12" >2</td>
    </tr>
    <tr>
      <td id="T_49ba9_row63_col0" class="data row63 col0" >2026-05-14</td>
      <td id="T_49ba9_row63_col1" class="data row63 col1" >3</td>
      <td id="T_49ba9_row63_col2" class="data row63 col2" >0</td>
      <td id="T_49ba9_row63_col3" class="data row63 col3" >2</td>
      <td id="T_49ba9_row63_col4" class="data row63 col4" >0</td>
      <td id="T_49ba9_row63_col5" class="data row63 col5" >3</td>
      <td id="T_49ba9_row63_col6" class="data row63 col6" >3</td>
      <td id="T_49ba9_row63_col7" class="data row63 col7" >0</td>
      <td id="T_49ba9_row63_col8" class="data row63 col8" >2</td>
      <td id="T_49ba9_row63_col9" class="data row63 col9" >3</td>
      <td id="T_49ba9_row63_col10" class="data row63 col10" >3</td>
      <td id="T_49ba9_row63_col11" class="data row63 col11" >3</td>
      <td id="T_49ba9_row63_col12" class="data row63 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row64_col0" class="data row64 col0" >2026-06-18</td>
      <td id="T_49ba9_row64_col1" class="data row64 col1" >3</td>
      <td id="T_49ba9_row64_col2" class="data row64 col2" >3</td>
      <td id="T_49ba9_row64_col3" class="data row64 col3" >3</td>
      <td id="T_49ba9_row64_col4" class="data row64 col4" >3</td>
      <td id="T_49ba9_row64_col5" class="data row64 col5" >3</td>
      <td id="T_49ba9_row64_col6" class="data row64 col6" >0</td>
      <td id="T_49ba9_row64_col7" class="data row64 col7" >3</td>
      <td id="T_49ba9_row64_col8" class="data row64 col8" >3</td>
      <td id="T_49ba9_row64_col9" class="data row64 col9" >0</td>
      <td id="T_49ba9_row64_col10" class="data row64 col10" >0</td>
      <td id="T_49ba9_row64_col11" class="data row64 col11" >3</td>
      <td id="T_49ba9_row64_col12" class="data row64 col12" >1</td>
    </tr>
    <tr>
      <td id="T_49ba9_row65_col0" class="data row65 col0" >2026-07-23</td>
      <td id="T_49ba9_row65_col1" class="data row65 col1" >2</td>
      <td id="T_49ba9_row65_col2" class="data row65 col2" >3</td>
      <td id="T_49ba9_row65_col3" class="data row65 col3" >2</td>
      <td id="T_49ba9_row65_col4" class="data row65 col4" >2</td>
      <td id="T_49ba9_row65_col5" class="data row65 col5" >3</td>
      <td id="T_49ba9_row65_col6" class="data row65 col6" >0</td>
      <td id="T_49ba9_row65_col7" class="data row65 col7" >1</td>
      <td id="T_49ba9_row65_col8" class="data row65 col8" >2</td>
      <td id="T_49ba9_row65_col9" class="data row65 col9" >3</td>
      <td id="T_49ba9_row65_col10" class="data row65 col10" >3</td>
      <td id="T_49ba9_row65_col11" class="data row65 col11" >3</td>
      <td id="T_49ba9_row65_col12" class="data row65 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row66_col0" class="data row66 col0" >2026-08-27</td>
      <td id="T_49ba9_row66_col1" class="data row66 col1" >1</td>
      <td id="T_49ba9_row66_col2" class="data row66 col2" >0</td>
      <td id="T_49ba9_row66_col3" class="data row66 col3" >0</td>
      <td id="T_49ba9_row66_col4" class="data row66 col4" >0</td>
      <td id="T_49ba9_row66_col5" class="data row66 col5" >0</td>
      <td id="T_49ba9_row66_col6" class="data row66 col6" >0</td>
      <td id="T_49ba9_row66_col7" class="data row66 col7" >0</td>
      <td id="T_49ba9_row66_col8" class="data row66 col8" >0</td>
      <td id="T_49ba9_row66_col9" class="data row66 col9" >0</td>
      <td id="T_49ba9_row66_col10" class="data row66 col10" >1</td>
      <td id="T_49ba9_row66_col11" class="data row66 col11" >3</td>
      <td id="T_49ba9_row66_col12" class="data row66 col12" >3</td>
    </tr>
    <tr>
      <td id="T_49ba9_row67_col0" class="data row67 col0" >Test Accuracy</td>
      <td id="T_49ba9_row67_col1" class="data row67 col1" ></td>
      <td id="T_49ba9_row67_col2" class="data row67 col2" >43.28%</td>
      <td id="T_49ba9_row67_col3" class="data row67 col3" >47.76%</td>
      <td id="T_49ba9_row67_col4" class="data row67 col4" >46.27%</td>
      <td id="T_49ba9_row67_col5" class="data row67 col5" >46.27%</td>
      <td id="T_49ba9_row67_col6" class="data row67 col6" >28.36%</td>
      <td id="T_49ba9_row67_col7" class="data row67 col7" >49.25%</td>
      <td id="T_49ba9_row67_col8" class="data row67 col8" >56.72%</td>
      <td id="T_49ba9_row67_col9" class="data row67 col9" >59.70%</td>
      <td id="T_49ba9_row67_col10" class="data row67 col10" >40.30%</td>
      <td id="T_49ba9_row67_col11" class="data row67 col11" >88.06%</td>
      <td id="T_49ba9_row67_col12" class="data row67 col12" >88.06%</td>
    </tr>
  </tbody>
</table>


