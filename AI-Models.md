# AI Models

Your rules and sender lists decide what they can; a language model decides the rest. Everything about the models is under **AI** in the navigation. Choose the model on the **Language Models** page, and use its **Test** button to check that it answers.

## Preferences

The **Preferences** page, first under AI, chooses which models decide. The **language model** reads each message and answers in words: the action, category and urgency, with a summary, tags and its reasons. The **decisions model**, such as Clef, answers the same questions with a probability for each option, but writes no summary or tags, so rules and notifications that use them get nothing from it. Turn on either or both; one must stay on. A model's pages (Language Models and Language Prompt, or Decisions Model and Decisions Prompt) are listed in the navigation only while it is on.

With both on:

- **Ask first** picks the model that answers every message.
- **Combine the answers** says how the two answers make one:
  - **Only the first decides** asks both at once and records the second in History to compare; it changes nothing. This is the default.
  - **Take the more confident answer** uses the surer one, whole.
  - **Most restrictive** takes, field by field, what does least to the mail and asks most of you: the milder action (review, then leave, move, archive, spam, trash, delete), the higher urgency, a reply if either wants one, the later year, and the lower confidence, so more mail waits for review.
  - **Least restrictive** is the opposite: the stronger action, the lower urgency, the higher confidence.
  - **Average** averages the urgency and the confidence. An action or a category has no average, so those come from the more confident answer.
- **Skip the second model from**, for any way but the first, asks the first model alone when its answer is at least that sure, which saves the second model's time.

A summary and tags always come from the language model when it answered. A model that cannot answer gives way to the other; with only one on, mail waits while it cannot answer.

## Language Models

The page has two tabs, **Models** and **Blocked models**. **Models** has three sections:

- **General settings** says which model sorts mail and holds the limits.
- **Local model** runs a model on this computer, with nothing sent anywhere.
- **Remote model** uses a model on a server.

The local and remote sections each have an **Enabled** switch on their title row, and, while that model is on, a **Test** button beside it that checks just that model. One of them must stay on. When both are on, **Prefer** under General settings picks the one asked first; the other answers while the preferred one cannot be reached or is blocked, and the dashboard's AI card says **(fallback)** while it does. Turning on a local model with **Install and use** keeps a remote model you set up on as the fallback.

### Remote model

**Connection** picks the kind of server, and only its settings are shown:

- **Ollama** uses an Ollama server you run. **Show the server's models** lists what it has, and **Use** picks one. The model field suggests models that suit sorting mail and takes any other name from the Ollama library; **Download the model to Ollama** pulls it in the background and shows how far it has got; you can leave the page meanwhile.
- **OpenAI-compatible** uses any server that speaks the OpenAI chat API: LiteLLM, vLLM, llama-server elsewhere, or a hosted service. It takes the address, a key and the model name.

In the container, Ollama on the computer running Docker is found at `http://host.docker.internal:11434`.

### Local model

The **Local model** section is for running the AI model, the Decisions model or both on this computer instead of on a server, so mail never leaves it. You don't need it if your models run on Ollama or a server. Its **Enabled** switch uses the local model for the AI model; the Decisions Model page chooses it for the Decisions model. The set-up is shown either way, so you can install models before turning it on:

- **This computer** shows the memory free, and each graphics card with its maker, its generation (such as Ampere or RDNA 3) and how much of its own memory is free. An integrated GPU, which shares the computer's memory, is marked as one.
- **Recommended models** are the smallest that sort mail well: for the AI model, Qwen3.5 4B on a graphics card and IBM Granite 4.2 3B on the CPU, where it is twice as fast; for the Decisions model, Cloudflare Clef-Flash. Both are set up together, as one unit, whenever there is the memory for them. MailPossible works out where they run: both on the graphics card when they fit (with Granite in place of Qwen when that makes room for Clef), and otherwise the AI model on the card or the CPU and the Decisions model on the CPU. On the CPU the Decisions model takes most of a minute a message, on top of about 15 seconds for the AI model, so there it is asked only when the AI model is less than High sure (**Skip the second model from**, under Models on the AI Preferences page). The reasons are listed under the models. **Install and use**, on the Language Models page and the Decisions Model page alike, downloads llama.cpp (the GPU build when a graphics card will be used) and both models, checks each file against its digest, and switches the AI model and the Decisions model to them, with thinking off. They are kept in the `recommended` subfolder of the models folder, which MailPossible manages: when a new version recommends different models, the page and the dashboard offer them, and once mail has switched the old files are deleted. Models you choose yourself are never deleted for you. In the container, where no graphics card is reachable, the CPU build is used, and it comes with the C libraries llama.cpp needs, downloaded from Debian (about 6 MB) into the data volume; the models start again whenever the container does.
- **Override the default internal models with your own choices** shows the rest: the llama.cpp build, which device each model runs on, whether the AI model thinks before answering, a Hugging Face token for gated models, and **Choose your own AI model** and **Choose your own decisions model**. Each searches Hugging Face for GGUF files and shows how well each fits this computer. **Download** fetches one, **Cancel** stops it, and **Use** makes it that role's model. The decisions picker lists only Clef-compatible models: MailPossible asks all its questions about a message in one run, which other decision models cannot answer.
- **Models on this computer** lists what is downloaded and which role uses each file. Models you chose can be deleted; the recommended ones, marked **Recommended**, are removed only when a newer recommendation replaces them.

llama.cpp runs only while MailPossible does, and only while a role uses it: the AI model and the Decisions model each get their own server. It is installed in MailPossible's data folder and changes nothing else on the computer.

Local models run only while a role uses them: turning **Enabled** off, with the Decisions model not on this computer either, stops llama-server and frees its memory.

## Language Prompt

The **Language Prompt** page holds what the model is told: its instructions, your additions, and the actions, urgency and confidence levels it may answer with. Empty a field to go back to the built-in text. **The whole prompt a message is sent with** shows the result, categories included.

## Throttling

**Requests a minute** and **Requests at once** limit the calls MailPossible makes to the model; 0 means no limit. Other work (fetching, spam checks, rules and actions) carries on in parallel.

## Decisions Model

On the **Decisions Model** page you can add a decision model, such as Clef, that answers the same questions with a probability per option. It runs on a server (LiteLLM, llama-server or SGLang: give the address ending in `/v1`, or the full `/v1/systemone` address) or on this computer, with the models set up under Local model on the Language Models page. Whether it decides, with the language model or alone, or only answers beside it for comparison is set on the Preferences page. `mailpossible diag decisions` compares the two.

## Decisions Prompt

The decisions model is not sent a prompt like the AI model's. Each message goes to it as a list of facts (sender, subject, dates, a preview of the body) and typed questions: the action, the category, the urgency, whether it needs a reply, and the year it stops being useful. It answers each with a probability for every option.

The **Decisions Prompt** page holds the wording of those questions, what each action means (one `action: description` a line), your additions, what "always" means for the year question, and the sender names before the @ that mark mail as automated. Empty a field to go back to the built-in text. Your additions start empty and then use those on the Language Prompt page. The actions and urgency levels are the AI model's, from the Language Prompt page, so the two models answer the same questions. **The whole request a sample message is sent with** shows the result.

## Blocked models

A model that fails too many analyses in a row is blocked, and its mail waits for review. The **Blocked models** tab on the Language Models page lists them; **Unblock** lets processing use one again.

## Categories

The **Categories** page, under Processing, holds the categories the model files mail under. Each has a folder, where a Move action puts its mail, and a description that tells the model what belongs there. Mail in a **protected** category is archived, never deleted or trashed. Built-in categories keep their name and folder but can be switched off.
