---
name: 320_LLM_agents_NOTES.md
description: "This *.md:   operational notes, tools, websites   - no theory here."
---

### MCP (see also 333_mcp_docs.md)
- simplest interaction: LLM, client, server, service (no code) https://www.youtube.com/watch?v=kn6dxL53NkM
- DOCS/ examples/code https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture 
- BEST:  python SDK for mcp https://py.sdk.modelcontextprotocol.io/get-started/
- Best video:  uses npx, explains pieces in mcp client/server, host https://www.youtube.com/watch?v=39XYm3o74VM
- @mcp.tool() Decorator: one function can be input to another.  With decorator, the function mcp.tool() (defined elsewhere), accepts new function as argument (defined immediately following decorator).
SEE https://www.w3schools.com/python/python_decorators.asp

- fastAPI, mcp - video walks through basic steps https://www.youtube.com/watch?v=2hwrxAbw-9Y   curl to query server


### Shiny
- Shiny,LLM builds dashboard, evaluates several models; inspect (python), vitals (R) - video https://www.youtube.com/watch?v=uKmvW9KSIdk&list=PLbcglKxZP5PO-TktNs849mfbjY5UeWnoo&index=22 (Karan G.) 
- Shiny LLM, Posit LLM (Dan Chen) creates shiny; then walk through  the app https://www.youtube.com/watch?v=QsmPw8OJlrQ&t=919s 


#### Code:


polars Read User Guide https://docs.pola.rs/user-guide/concepts/data-types-and-structures/  

pytorch - video, python, LLM, Chollet's book  - (MLT ai) https://www.youtube.com/watch?v=ZLgOIr_AkuQ&t=1173s 
pytorch - has tutorial (<https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html>)  
pytorch - free day camp  https://youtu.be/V_xro1bcAuA?si=HVHV2IhUW-ALzJGc  
pytorch - Learn PyTorch (Daniel Bourke) (book: https://www.learnpytorch.io/)  
pytorch - video, obyte:


### Deep-Learning

# ideas, lectures
LLM, Stanford, intro, ideas & concepts https://www.youtube.com/playlist?list=PLakGfbKCei80
  -  cheat sheet: https://cme295.stanford.edu/cheatsheet/

NN 
- python: build NN:  https://github.com/rodmarkun/SmolML/tree/main/smolml/models/nn 

Attention, Transfomers, ...
- find something lower level than this: https://www.linkedin.com/pulse/inside-transformer-block-ravi-krishna-d-ulvwe/
1. (good) Stanford undergrad book: https://web.stanford.edu/~jurafsky/slp3/ed3book_aug26.pdf
2. Machines That Think (manning)
3. looks nice, but 10 years old! http://ciml.info/
4. LLM:   https://visionbook.mit.edu/
5. text https://aiengineeringfromscratch.com/learn/transformers-deep-dive/self-attention-from-scratch


Raschka:
1. His faq, guidebooks: https://sebastianraschka.com/faq/
pytorch, LLM, Raschka:  https://github.com/rasbt/LLMs-from-scratch/tree/main

LLM, self-attention, words in sentence - intuition https://www.youtube.com/watch?v=JkpoO1jIjp0
LLM, Raschka: https://www.youtube.com/playlist?list=PLTKMiZHVd_2IIEsoJrWACkIxLRdfMlw11
LLM, pytorch, Reasoning, Raschka: https://www.youtube.com/playlist?list=PLfrHAQCRxtUs  (good)

sci-kit ML:  b/c good, explains python code (Aaruhs) <https://youtu.be/6ZTVp70Mf5s?list=PLbcglKxZP5PN24k_s_a4QlTR_FSZ7HON3>
Posit Videos:


#### Books
- [ ] Book, some MCP, chatlas .... https://ubc-mds.github.io/DSCI_532_vis-2_book/
- [ ] Tool Calling, LLM, MCP, code examples .... https://jcheng5.github.io/llm-quickstart/quickstart.html#/how-it-works
- Goodfellow: https://www.deeplearningbook.org/contents/mlp.html
* Diesenroth <https://mml-book.github.io/book/mml-book.pdf>
* Hagan   textbook: NNDesign book (author of many titles in this space) https://github.com/NNDesignDeepLearning/NNDesignDeepLearning/tree/master \
* Mnielson [ [neural][ http://neuralnetworksanddeeplearning.com/chap1.html]] :read:
- on-line LLM textbook, many details: https://aiengineeringfromscratch.com/
- how NN learns (diagram) https://www.reddit.com/r/neuralnetworks/s/qoMxTfnThG


#### Books + hands-on
python, multiple lessons, build each piece, tokenizer, transformer, harness .... 
- github: https://github.com/rohitg00/ai-engineering-from-scratch  Lot of material !

### To-do (look good, not yet reviewed)
- Luis, intution behind NN: https://youtu.be/3THzlSIzfug?si=AbbuwGe8xWhY2HNA
- another intro NN text: https://github.com/raiyanyahya/how-to-train-your-gpt
- oregon state, nice intro to NN https://web.engr.oregonstate.edu/~huanlian/teaching/ML/2026fall/
- by category, book: https://github.com/MarcosSete/awesome-free-ai-books
- above, examine the graph category

#### more concepts, ideas

agents - (@29:08) Intro to Agents (intro level; Stanford):  <https://www.youtube.com/watch?v=DGI4vucR71w> 



#### DT
- Decision Tree, concept - video - https://www.youtube.com/watch?v=E4HFVAjhQWQ   (U of Waterloo - insightful teacher !)
  - video: math.monk
  - Stanford
  - stat quest



#### math videos
convolution result when signal hits series of infintestimal impulse functions
https://www.youtube.com/watch?v=x3Fdd6V_Hok
#### Read


### LEARN (above average!)
* Simon Willis on writes how he uses [LLM models](https://simonwillison.net/2026/Mar/30/mr-chatterbox/)




### 09 AUG 2026
- <https://eli.thegreenplace.net/2025/reverse-mode-automatic-differentiation/>
- auto diff: Baydin, et al <https://arxiv.org/pdf/1502.05767>
- Karpathy:  Spelled out intro to micrograd:   https://www.youtube.com/watch?v=VMj-3S1tku0&list=PLbcglKxZP5PNVpX0Opb46KC1Tqp1X1Zql
- Use Semantic Line Breaks (<https://sembr.org/>) - Makes source text easier to read / but render is the same

### ML BASICS

* Intro to Agents (intro level; Stanford):  <https://www.youtube.com/watch?v=DGI4vucR71w> 
* Peng tidyverse 2021 Ch5 models
* LEARNING: SmolML (uses Karpathy) from scratch in python, no pytorch, good intro :  https://github.com/rodmarkun/SmolML?tab=readme-ov-file :read:
* Geeks4Geeks : many tutorials <https://www.geeksforgeeks.org/machine-learning/machine-learning/>
* Kaggle: ** guide https://www.kaggle.com/learn/intro-to-machine-learning, 
https://www.kaggle.com/code/dansbecker/how-models-work
* Karpathy https://www.youtube.com/watch?v=VMj-3S1tku0&list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ&index=1
* Karpathy Playlists https://www.youtube.com/playlist?list=PLAqhIrjkxbuW9U8-vZ_s_cjKPT_FqRStI 
* AI Books (free) <https://github.com/MarcosSete/awesome-free-ai-books>
* TODO Patterns Hardt & Recht :read:
* Kim, S.... <https://skim.math.msstate.edu/LectureNotes/Machine_Learning_Lecture.pdf> (python - see Ch2, good, but also need numerical examples ) :read: 
* Mohamed AAZI - good, but lost the lin  :read:
* Geeks4Geeks : scikit  :read:
* Bagging:  Classifier (0,1)  Bootstramp original sample; but each with only 1 or 2 features (sampled) from all features (ex: ageron, 05-decison-trees)
* Ng, Andrew et al:  many videos: https://www.deeplearning.ai/courses

### Colab


### LLM

Short Definitions:

* node:  allow js use outside browser
* javascript:  Why?   designed for async http requests
* openwebui.com: cloud, ui, to connect to local ollama.  Don't see benefit. 

- agent-agency   Who controls the agent?  LLM or developer
  workflow ==> developer controls 100%
  agent ==> varies, careful:   LLM decides
- RAG:  add "knowledge" to context; might be text (pdf, md...) or db
- graph: break sentence into nodes (things) and edges (connect):    Joe writes python.
- vector search:  arrange words in n-dimension (embed) such that similar words ("cat", "kitten") are near (it will learn this in training)
  query finds nearest "points"

  self-attention:  I went to bank to get money.   Does bank refer to river or building?
transformer:   _He_ did something....           transformer can determine _he_ even if several paragraphs away.
    Transformers are neural networks that make NLP (natural language) possible and allow for reading large amounts.

* attention matrix:  NxN matrix,    pairs various tokens

* Compact:  [[compact ][~/code/docs/tech_notes/compact.md]]
* Context:  context gets too big (https://papers.voltropy.com/LCM)
free tool: https://github.com/vava-nessa/free-coding-models?tab=readme-ov-file#-why-this-tool  

* Tool:   When LLM needs external info (file system, web) provides agent with such a tool. Agent then runs the tool.

* ACP (Agent Client Protocol) any IDE; write in buffer then send to * agent - any Agent communication (if both support) www.agentclientprotocol.com

* ADR (Architecture Decision Model) - a record of decsions made, as process evolves

* artifact: A reminent that remains long after and yields insights into what we did; why; and how we did it.

* Open Claw: can communicate via slack, signal .... executes based on information arriving. (pi )

          
Chris Brown: setup in R, ellmer, copilot, openRouter...
- https://www.seascapemodels.org/R-llm-workshop/
- https://www.seascapemodels.org/AI-assistants-for-scientific-coding/


- ellmer <https://github.com/tidyverse/ellmer/>

- blog, articles, https://sebastianraschka.com/ 
- Hadley's blog
- human -> LLM is HTTP request/response
- Tool -> LLM can not reply with weather,  LLM looks for tool, which runs on user's machine
- Which tool?  JSON will list tool LLM should  use.
- JSON is message transfer
- HARNESS (ex: ellmer) - bounds, not the "driver", just limits, actually calls the tool
- AGENT is wrapper around all of this, loop
- LLM is "engine", HARNESS is rest of car, control speed, direction, memory, dashboard"
- LLM is brain, HARNESS is rest of body. Brain says "run", harness controls muscles, lungs, ....

https://cameronrwolfe.substack.com/p/agentic-rl


#### from scratch


  Cameron Wolfe:explains  https://cameronrwolfe.substack.com/p/ai-agents
* Video lectures:  AI, ML  probability, linear algebra!  https://www.youtube.com/watch?v=YIJrRfj37Cc&list=PLE0hRHRkCk4N-nYlVGSE8cwyzxQomm2Pa 

** Tom Yeh, [[https://www.youtube.com/playlist?list=PL0cq-CiC5Qhs9HcDnJpWuoDMrV0iPJ_-X][ai by hand videos]]

### "free" least 2 meanings
- open weights, which I think means can download the model
- no financial cost

### "open weight" model
- if LLM has already been trained for coding, say, and knows python or R. A developer might want to additional train (ie change small number of weights) so the LLM understands our code, goal, team's criteria and so on. SEE:  <https://www.perplexity.ai/search/64ab25c1-b924-4a7e-9ffd-c59750bfb91a> 
- Why companies might release open weight?   Hope developers adopt and build upon it; test;  Get feedback before building fancier LLM? 
- Run local, so much cheaper?   Must open weight
### HuggingFace or HF

Benefit ?  Try out different models, all from one central location.
But this is not my main interest.

video: https://youtu.be/QEaBAZQCtwE?si=KlY62cMeE63jtoNP
datacamp:  https://www.youtube.com/watch?v=R8h_gpSpEVU
exBert (visualize ??) https://www.youtube.com/watch?v=Dtw1lcFg3Ss
BERT: (article - I don't get it) https://arize.com/blog-course/unleashing-bert-transformer-model-nlp/

Videos - many are dated, but do use code
(too many videos focus on UI, not learning)

* video: https://youtu.be/QEaBAZQCtwE?si=KlY62cMeE63jtoNP
* datacamp:  https://www.youtube.com/watch?v=R8h_gpSpEVU
    
    create spaces: https://youtu.be/xqdTFyRdtjQ?t=156 \
    
    exBert (visualize ??) https://www.youtube.com/watch?v=Dtw1lcFg3Ss
    
    BERT: (article - I don't get it)
    
    https://arize.com/blog-course/unleashing-bert-transformer-model-nlp/

*** (KodeLab) https://www.youtube.com/watch?v=baGKgnbQUq8

Course
- https://huggingface.co/learn/llm-course/chapter1/4
- Text: https://www.youtube.com/watch?v=iLVyYDbdSmM

* Columbia (backprop) https://www.youtube.com/watch?v=sIX_9n-1UbM   

#### ml-intern
- article:  useful text, https://www.kdnuggets.com/getting-started-with-hugging-face-ml-intern-your-first-ml-agent
-almost immediately exhausted tokens

Why do we measure?   Suppose we sum over all elments of (0,1) - too big; uncountable.   Choose a measure where singletons have measure zero!

**For LLM, AGENTS see:  LLM_NOTES.md**

Misc:
(ideas!) https://youtu.be/WNx-s-RxVxk?si=BpD36FsFY8Lq6juv (matt pocock)

- Shiny assistant <https://shiny.posit.co/blog/posts/shiny-assistant/>
- query chat <https://github.com/posit-dev/querychat  
  Given a db, write query in English; LLM adjusts shiny app to show graphs, data

- dev article <https://docs.continue.dev/customize/overview> 
- R, ollama, deepseek <https://drmowinckels.io/blog/2025/ollama/>


### OpenCode
Config:  allows agent info to be put into ~/.config/opencode/opencode.json (advanage:  no need to put in AGENTS.md each time)

  Organize + ai (knowledge graph, wiki, 
- video: create wiki & knowledge graph, rag https://www.youtube.com/watch?v=yYSTsKo8moU
- another LLM & wiki: https://www.youtube.com/watch?v=zVEb19AwkqM


example
```
agents:
  research:
    mode: 
    description: 
    tools ["read", "web..."]
  writer:
    mode:
    dir:
    tools: [read, write]
```

#### opencode CLI
- opencode run " ..."
- opencode agent [command]
- opencode github [command]

### good projects
Builds LLMwiki https://pankajkr62.substack.com/p/how-i-built-a-zero-cost-100-local

  - Jon = interesting things with AGENTSkills (https://gilead-biostats.github.io/qcthat/dev/)
  - (Antigravity - awesom) https://www.youtube.com/watch?v=baGKgnbQUq8
  - Ask LLM to keep ~/NOTES.md  ("Oh, also, as you work, please keep working notes in ~/NOTES.md -- update them each new step you take, each investigation, and document your findings. Thank you!" 


***


***

AGENTS
* Think linearly; terrible at connecting "insights";  want AGENT to explore branches ("Graph of Thought") before it does anything

ORCHESTRATION
* Sync tools, results, 

  
### MCP Stack
- MCP operations:   tools (calls), resources, prompts (to run in LLM)
- Mpg format:  JSON-RPC 2.0 (any transport, msg protocol distinct from transport)
- Transport:   stdio (local, comunicate internal; a bit like pipe:   ls | grep "apple")
  or streamable HTTP
- Underlying IO: process pipes or HTTP/TCP/TLS

stdio - uses localhost:3000.   This is NOT url, not using an api
The advantage of MCP is that for remote calls, no longer need to write tedius API code. Much, maybe not all, is hidden from developer


### GRAPH RAG
* reason *between* documents.  (RAG can not do this)


### MCP server

MCP does not invent a new network protocol. It uses **JSON-RPC** for the
*meaning* of messages—“list tools,” “call this tool,” “here is the result”—and
then chooses a *transport* for physically moving those messages between the
client and server. The standard transports are **stdio** for local servers and
**Streamable HTTP** for remote ones.
[modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)

**127.0.0.1** is not web address.  It is an endpoint. 

Think of the MCP protocol stack like this:

```text
MCP operation:    tools/call, resources/read, initialize, ...
Message format:   JSON-RPC 2.0, encoded as UTF-8 JSON
Transport:        stdio  OR  Streamable HTTP
Underlying I/O:   process pipes OR HTTP/TCP/TLS
```

So an MCP client might send a conceptual request such as: (is this a tool call?)

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "method": "tools/call",
  "params": {
    "name": "search_docs",
    "arguments": { "query": "MCP transports" }
  }
}
```

MCP defines what that request means. The transport determines **how it gets from process A to process B**.

## Local MCP: stdio

For a local integration, the client typically starts the MCP server as a **child process**—much as a shell starts a command.

```text
MCP client / host
    │ starts server process
    ├── writes requests → server stdin
    └── reads replies   ← server stdout
```

The messages are newline-delimited JSON-RPC: essentially, one JSON message per line. `stderr` remains available for logs and diagnostics, so a server must not mix debug output into `stdout`. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports)

The concept is the same as Unix pipes:

```bash
program-a | program-b
```

but both sides can keep exchanging structured JSON messages. It is simple, local, and avoids opening a network port—ideal for a desktop AI application launching a filesystem, Git, database, or custom Python MCP server on your Debian machine.

## Remote MCP: Streamable HTTP

For a remote server, the server runs independently and exposes one MCP HTTP endpoint, commonly conceptually `/mcp`.

```text
MCP client  ── HTTP POST containing JSON-RPC ──>  MCP service
MCP client  <── JSON response or event stream ──  MCP service
```

The client sends each JSON-RPC request or notification in an HTTP `POST`. The service can return:

- A normal JSON response for an ordinary, quick request.
- A **Server-Sent Events (SSE)** response stream when it needs to send progress, multiple results, or server-to-client notifications over time. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)

This design gets normal web infrastructure benefits: HTTPS, authentication, proxies, load balancers, and a remotely hosted server that can serve more than one client. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports)

## A useful mental model

MCP is analogous to a familiar separation in web development:

| Layer | Analogy | MCP equivalent |
|---|---|---|
| Application contract | REST endpoint semantics or an RPC API | MCP methods such as `tools/list` and `tools/call` |
| Message envelope | A JSON API request/response schema | JSON-RPC |
| Delivery mechanism | Unix pipes, HTTP, WebSockets, etc. | stdio or Streamable HTTP |

The key idea: **an MCP server is an RPC service for LLM applications.** Its local form uses process pipes; its remote form uses web requests, optionally with a one-way streaming response channel. The client does not need to care much about the server’s programming language or implementation—only that both parties speak the same MCP/JSON-RPC contract. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
Yes.

- **Local MCP:** usually one machine. The client starts the MCP server as a local child process and they communicate through `stdin`/`stdout`. [sourcecraft](https://sourcecraft.dev/portal/docs/en/code-assistant/operations/agent/mcp/server-transports   )
- **Remote MCP:** usually at least two machines. The client connects to an independently running MCP server over HTTP/HTTPS. [modelcontextprotocol](https://modelcontextprotocol.io/specification/draft/basic/transports/streamable-http)

One nuance: HTTP MCP can also run on the **same** machine (for example, `localhost:3000`). “Remote” primarily means it is a separately running network service, not necessarily a physically different computer. [modelcontextprotocol](https://modelcontextprotocol.io/specification/draft/basic/transports/streamable-http)

Yes—**technically, it is the HTTP/“remote-style” transport** even when both run on one machine via `localhost`.

“Remote” here really means: the client connects to a separately running server over **HTTP**, rather than launching it and communicating through `stdin`/`stdout`. `localhost` just makes that HTTP connection stay on your own machine. [developers.cloudflare](https://developers.cloudflare.com/agents/model-context-protocol/protocol/transport/)

### LLM and tokens
- zwolf25/token mining/efficiency https://github.com/zwolf25/tokenminning

## What does a neural network do (concepts)
- Suppose we want to do "separation", say of cats/dogs (or n categories) - if linear separation fails.
- Bend space: TODO Somehow convert entire space to weird, n-dimensions such that  we can find a "direction" leading to greater probability of "dog", and a separate direction leading to greater probability of "cat"
- This is not a binary cut (dog| no dog),  run through sigmoid (or softmax) to normalize (0-1) as probability.


### Platforms (lots of RAM, data, LLM,...)
- Snowflake
- Databricks  (has free tier)
- Google Big Query
- Amazon Red Shift
- duckDB (runs local)

### Hardware
- CPU 
- CUDA (Nivida) - Write python code to this format; chip-independent (read: https://docs.nvidia.com/cuda/cuda-programming-guide/index.html)
- GPU
- MPS  (Apple)
