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

The first challenge was identifying which newsletter editions contained the quiz. *Morning Brew* provides an online archive through an API endpoint (`https://www.morningbrew.com/api/sanity/issues/archive?end=100000`), returning issue metadata including publication dates, identifiers and URL slugs. These slugs could be appended to the general newsletter URL to access individual editions. The archive enabled the relevant historical issues to be enumerated and selected programmatically, avoiding the need to locate and retrieve each edition manually.

The quiz's publication schedule and naming conventions changed over time. Earlier editions were published on Saturdays under the title *Saturday Headlines*, with the earliest identified example dated 2019-10-26. This format continued through 2020-10-31, before the more recent Thursday version began on 2020-11-05. Candidate selection for editions with quizzes from the API endpoint therefore used publication dates and the appropriate day of the week as its primary basis. Saturday editions from 2019-10-26 to 2020-10-31 and Thursday editions from 2020-11-05 onwards were considered, subject to the subsequent extraction and exclusion rules. Older versions used a dated slug, but after 2021-09-30 the convention changed to use a named slug. 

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

## 3.1. Overview of Modelling Approaches

A range of modelling approaches was selected to investigate the effectiveness of different machine learning techniques for identifying fabricated headlines. The selection progressed from simple statistical baselines through traditional machine learning and neural networks to pretrained transformer models and frontier LLMs. This provided an opportunity to compare approaches of increasing complexity and capability, while also investigating the potential benefits of pretrained language representations.

The approaches investigated are outlined below.

- **Baseline models**: Two simple baselines were established: uniform random selection and majority-position prediction. These provide reference points for determining whether more sophisticated models can achieve meaningful improvements over chance and the exploitation of answer-position distributions alone.

- **Traditional machine learning**: Logistic Regression (LR) was selected as a relatively simple and computationally efficient approach to headline classification, providing a conventional machine learning starting point. Two variants were investigated using different representations of headline text. TF-IDF provides a conventional approach based on word and phrase frequencies, while sentence embeddings generated by all-MiniLM-L6-v2 provide a more semantically informed representation. Comparing these approaches allows the value of semantic text representations to be investigated while keeping the underlying classification algorithm consistent.

- **Vanilla neural network + sentence embeddings**: A multilayer perceptron (MLP) was selected to investigate whether a nonlinear classification model could extract more useful information from the sentence embeddings than LR. This also provides a relatively simple neural network comparison before introducing pretrained transformer architectures.

- **Fine-tuned encoder-only transformer**: DistilBERT was selected as a pretrained transformer architecture widely used for natural language processing and text classification. It is a smaller, more computationally efficient variant of BERT, making it a reasonable choice for a relatively straightforward classification task and a limited training dataset. Its pretrained language representations also offer the potential to capture contextual information beyond that available from fixed sentence embeddings.

- **Fine-tuned decoder-only transformer**: Llama 3.2 3B was selected as an open-weight autoregressive language model, providing an opportunity to investigate whether a generative architecture could learn to perform the task. Its substantially larger parameter count also represents a step up in model scale from the encoder-based approaches. The availability of its model weights and support for parameter-efficient fine-tuning made it a suitable candidate for this investigation.

- **Frontier LLMs**: Four models were selected to investigate the capabilities of more advanced proprietary language models: GPT-5 nano, GPT-6 Astra, Claude Haiku 4.5 and Claude Fable 5.1. These comprised two models from each of OpenAI and Anthropic, with a smaller, less expensive option and a more capable, larger option (the most advanced available at the time of evaluating) from each provider. Their inclusion provides a comparison between models specifically trained for the task and general-purpose language models with substantially greater pretrained capabilities.

The following sections describe the methodology and implementation of each approach in more detail.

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

### 3.4.1. TF-IDF Features

The first approach used TF-IDF to convert headline text into numerical feature vectors. TF-IDF represents each headline according to the words and phrases it contains, assigning greater weight to terms that are relatively distinctive across the dataset and lower weight to terms that occur frequently across many headlines.

The vectoriser was configured to retain a maximum of 5,000 features, incorporating both individual words (unigrams) and two-word sequences (bigrams). Stop words were retained rather than removed as it was considered that in short headlines they could be part of meaningful names or phrases.

A LR classifier was trained using the resulting feature vectors and their corresponding binary headline labels. The classifier produced probabilities for the real and fabricated classes (CHECK THIS, I CAN'T REMEMBER IF IT PRODUCES PROBABILITIES FOR BOTH CLASSES), which were used to determine the predicted fabricated headline within each quiz.

On the held-out test set, this approach achieved an accuracy of **43.28%** (29 out of 67 quizzes).

### 3.4.2. Sentence Embeddings

The second approach replaced the frequency-based TF-IDF representation with dense sentence embeddings generated using the pretrained all-MiniLM-L6-v2 model. This model converts each headline into a numerical vector intended to capture its semantic meaning, rather than representing it solely through the frequency of individual words and phrases.

Embeddings were generated for the training and test headlines using the pretrained model. A LR classifier was then trained on the training embeddings and their corresponding binary labels. As with the TF-IDF approach, the classifier produced probabilities for the real and fabricated classes, which were used to determine the predicted fabricated headline within each quiz.

On the held-out test set, this approach achieved an accuracy of **47.76%** (32 out of 67 quizzes).