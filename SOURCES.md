# Trusted sources

Where the storyteller looks for findings, how much to trust each place, and the warning signs that a story is hype.

Rule of thumb: tell the story from the **paper itself**, not from a news article about it. News and press releases are fine for finding a paper, never for the facts.

## Trust levels

| Level | Meaning | How to say it out loud |
|---|---|---|
| **Gold** | Peer-reviewed in a major journal, or an official mission/agency data release | "Published in Nature last month..." |
| **Good** | Peer-reviewed in a solid specialist journal, or a top conference paper | "A study in the journal Cell Reports found..." |
| **Caution** | Preprint (not yet peer-reviewed) | "This is a preprint, so other scientists haven't checked it yet..." |
| **Finder only** | News, blogs, press releases | Use to find the paper, then go read the paper |

## Everywhere (all topics)

- **Gold:** *Nature*, *Science*, *Cell*, *PNAS*, *The Lancet*, *NEJM*, *Nature* family journals (*Nature Astronomy*, *Nature Neuroscience*, etc.)
- **Good:** *PLOS Biology*, *eLife*, *Current Biology*, *Science Advances*, *Nature Communications*
- **Search tools:** PubMed, Google Scholar, Semantic Scholar
- **Finder only:** Quanta Magazine, Science News, Nature News, Ars Technica science desk, EurekAlert! (press releases, so check the paper)

## AI and machine learning

- **Good:** Top conference papers: NeurIPS, ICML, ICLR, CVPR, ACL, EMNLP. *JMLR*, *TMLR*.
- **Caution:** arXiv (cs.LG, cs.AI, cs.CL, stat.ML). Most AI work appears here first and much never gets formal review. Prefer papers that were later accepted at a conference, or are widely cited.
- **Caution:** Company research blogs and technical reports (they can be real science, but also marketing). Say who wrote it and that it is self-reported.
- Watch for: benchmark scores with no independent check, "state of the art" claims on a single dataset.

## Space: stars, galaxies, planets

- **Gold:** NASA, ESA, JAXA official releases and mission data; *Nature Astronomy*; *Science*.
- **Good:** *The Astrophysical Journal* (ApJ, ApJL), *Astronomy & Astrophysics*, *Monthly Notices of the Royal Astronomical Society* (MNRAS), *The Astronomical Journal*.
- **Caution:** arXiv astro-ph. Astronomers post nearly everything here, so it is normal, but check whether it says "accepted in ApJ" or similar.
- **Search tool:** NASA ADS (ui.adsabs.harvard.edu).
- Watch for: "alien life found" style headlines. Biosignature claims are almost always tentative and debated.

## Biology, health and the brain

- **Gold:** *Nature*, *Science*, *Cell*, *NEJM*, *The Lancet*, *BMJ*, *JAMA*.
- **Good:** Anything indexed in PubMed from an established journal; Cochrane reviews for "does X work" health questions.
- **Caution:** bioRxiv and medRxiv preprints. Say "preprint" every time. Extra caution for health claims, because medRxiv papers can be wrong in ways that matter to people.
- Watch for: results only in mice or cells being told as if they apply to people.

## Animals and nature

- **Good:** *Current Biology*, *Proceedings of the Royal Society B*, *Animal Behaviour*, *Behavioral Ecology*, *Biology Letters*, *Ecology Letters*, *Nature Ecology & Evolution*.
- **Caution:** bioRxiv (ecology and evolution sections).
- Watch for: one animal or a single video being presented as "this species can do X".

## More places where real papers live

Preprint servers beyond arXiv, bioRxiv and medRxiv. All are **Caution** (not yet peer-reviewed):

- **ChemRxiv** for chemistry and materials.
- **PsyArXiv** for psychology and the brain.
- **EarthArXiv** for earth, climate and planetary science.
- **Research Square** for many fields. Some papers here are also under review at a journal; check for a "published version" link.

Search and discovery tools (they point to papers, they are not the source):

- **Semantic Scholar** and **Google Scholar**: see who cites a paper. Lots of citations from other researchers is a good sign.
- **Europe PMC**: like PubMed, but also links preprints to their published versions and to any public reviews.
- **NASA ADS**: the search engine for astronomy papers.
- **Hugging Face Papers** (huggingface.co/papers): daily AI papers, picked and voted on by the AI research community, with links to code and models. Popular is not the same as correct, but a good place to spot what researchers are talking about. (The old Papers with Code site was shut down by Meta in July 2025 and now points here.)
- **alphaXiv**: arXiv papers with a comment section where readers, sometimes the authors, discuss them line by line.

## Where scientists actually discuss and check papers

- **OpenReview**: for many AI conferences (ICLR especially) the reviews are public. Read them to see what other experts doubted about a paper. This is gold for the "but is it true?" part of a story.
- **eLife reviewed preprints**: eLife publishes the peer reviews and an editor's assessment alongside each paper, with labels for how important and how solid the evidence is.
- **Sciety** and **Review Commons**: collect public reviews of biology preprints.
- **PubPeer**: scientists comment on published papers, often pointing out problems. If a paper has a busy PubPeer thread, check it before telling the story.
- **Retraction Watch**: tracks retracted and corrected papers.
- **Nature "News & Views"** and **Science "Perspectives"**: short pieces where an outside expert explains a new paper and what it does and doesn't show. Best "explain it to me" source there is.
- **Quanta Magazine** and **The Conversation** (articles written by the researchers themselves): good explainers. Still finder only for facts.

## AI companies: research and engineering blogs

Frontier labs often publish first on their own sites. These are real primary sources, but they are **self-reported**: the company is grading its own work. Treat as **Good** when the post links a paper, code, or clear numbers with how they were measured, and say "according to the company" when telling it. Treat product launch posts as **Finder only**.

Worth tracking:

- **Anthropic**: Research (anthropic.com/research) and Engineering (anthropic.com/engineering). Example: "Migrating our Messages API to Rust" (Nov 2026), on why per-request overhead in Python became costly at scale and how they checked the Rust version matched the old one.
- **OpenAI**: Research index (openai.com/research).
- **Google DeepMind** (deepmind.google) and **Google Research** blog (research.google/blog).
- **Meta AI / FAIR**: research publications (ai.meta.com/research).
- **NVIDIA**: Technical Blog (developer.nvidia.com/blog) and NVIDIA Research.
- **Microsoft Research** blog, **Apple Machine Learning Research** (machinelearning.apple.com).
- **Ai2** (Allen Institute for AI): non-profit, releases open models, data and papers.
- **Hugging Face** blog: open-source models and how-to deep dives.

## Engineering decisions ("why did they build it that way?")

For stories like "why move from Python to Rust", the best sources are write-ups by the engineers who did it, and peer-reviewed systems conferences.

- **Peer-reviewed:** USENIX conferences (OSDI, NSDI, ATC), ACM SOSP, and **ACM Queue** (practitioner articles, reviewed by an editorial board).
- **Company engineering blogs with a track record of detailed write-ups:** Anthropic Engineering, Cloudflare blog, Netflix TechBlog, Discord engineering, Dropbox Tech, Figma engineering, Stripe engineering. Several have written about moving hot code to Rust or Go and why.
- How to judge one: good posts give the problem, the numbers before and after, what else they tried, and what it cost them. Be wary of posts that only show the win.
- Caution when telling it: companies rarely publish what failed, so these show one side. Say "here's what they say worked for them", not "Rust is always faster".

## Avoid entirely

- Rewrites of a primary source by aggregators, Medium "AI news" publications, LinkedIn posts and YouTube summaries. For the Rust story above, for example, dozens of sites rewrote Anthropic's post; go to the original.
- Journals on predatory-publisher watch lists, or ones that publish anything for a fee with no real review.
- Retracted papers. Check Retraction Watch or the journal page if a finding seems too good.
- Content farms, "study says" listicles, and social media posts with no link to a paper.

## Hype red flags

If a story has two or more of these, dig deeper or pick a different finding:

1. **Headline words:** "breakthrough", "cure", "proves", "scientists baffled", "rewrites everything we knew".
2. **No paper.** The article links to a press release or nothing at all.
3. **Mice, not people.** Or cells in a dish, or a computer simulation, told as if it happened in humans.
4. **Tiny study.** A handful of participants, no control group, or one lab only.
5. **Correlation sold as cause.** "People who drink coffee live longer" is not "coffee makes you live longer".
6. **Relative risk with no base rate.** "Doubles your risk" means little if the risk went from 1 in a million to 2 in a million.
7. **Preprint told as settled.** No mention that it hasn't been reviewed.
8. **Self-graded.** A company or group announcing its own result with no outside check.
9. **Big numbers, no error bars.** Precise-sounding figures with no uncertainty.
10. **Other experts not quoted, or quoted disagreeing.** If good news coverage has independent scientists raising doubts, say so in the story.

## When telling the story

- Say where it is from in the first chapter ("This comes from a paper in Science, published in October").
- If it is a preprint or debated, say that plainly and early.
- On "sources": give the paper title, authors (first author "and colleagues" is fine when there are many), journal or server, and date.
- Never fill a gap with a guess. "The paper doesn't say" is a fine answer.
