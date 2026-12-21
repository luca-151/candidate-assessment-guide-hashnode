---
title: "A resume is a query, not a document: Abhishek Choudhary on Versume and version control for CVs"
seoTitle: "Versume: Abhishek Choudhary Interview"
datePublished: 2026-12-16T09:01:44.169Z
cuid: cmxpwir2h000002pd3sfo5ujc
slug: a-resume-is-a-query-not-a-document-abhishek-choudhary-on-versume-and-version-control-for-cvs
cover: https://cdn.hashnode.com/uploads/covers/6b08293e575ddf024f3392f4/c72afb06-7cc6-4ddb-935f-b09827d38c4b.png
tags: artificial-intelligence, hiring, careers

---

Abhishek Choudhary is the maker of [Versume](https://www.producthunt.com/products/versume), a free, local-first resume builder that treats a CV like a codebase: immutable versions, named branches, composition on a visual node canvas, and a WebAssembly pdfTeX engine that compiles real PDFs in the browser. There is no account and no server for the compile path; state lives in IndexedDB with full-history export. He launched it free on Product Hunt for people who already manage their work like source code.

![Versume logo](https://cdn.hashnode.com/uploads/covers/6b08293e575ddf024f3392f4/f370cb27-82b0-47e3-9fdc-3e15da010752.png align="center")

## What problem does version control solve for a CV?

There is a thread in r/resumes that is the entire problem statement: someone with 41 tailored applications and 41 files named like resume, company, v3, final, FINAL. A filename convention is doing the job of a database.

A file named resume_final_v3 fails on four things. It carries no name for intent, where a branch such as acme-staff-swe or short-cv is a name attached to intent. It has no lineage, so you cannot answer which version you forked from which, or what you changed after sending the Acme version. It offers no safety, so editing is scary and people make copies instead of experimenting. And copies can be destroyed, where deleting a Versume branch deletes only the pointer, not the versions.

The core problem is that you tell different, equally true stories to different employers, and you must never lose track of which one went where. In a market where people report hundreds or thousands of applications across a search, being told that is not what is on the CV you sent us is a fatal and entirely avoidable sentence. A named branch makes the artifact you send a first-class object with a name, a message and a timestamp, and main never moves while you are tailoring.

## Why a visual node canvas?

Because a resume is not a document. It is a query over a corpus of your experience, and tailoring is a change to the query, not to the corpus. Most of the tailoring loop people describe, 30 to 90 minutes per application, is not writing. It is selecting, reordering and re-emphasizing. A document editor makes you do that destructively inside one artifact, so you end up with dozens of divergent copies of the truth.

Versume makes the selection itself the editable object. Identity, sections, entries, a template and filters are nodes, and the wires into the output node decide what gets generated and in exactly what order. Content is stored once and referenced many times. Reordering is a wire, not a cut and paste. Filters are composable and deterministic: a keyword boost filter re-scores entries against the posting and bolds matching terms at compile time, with no model in the loop.

From one corpus of around 40 entries, a Staff SWE branch can put experience first with a keyword filter on distributed systems, Kubernetes and p99, while a Founding Engineer branch wires projects and open source above experience, disables three infrastructure entries without deleting their data, and uses a different summary and template. Two very different one-page resumes from one body of truth, in minutes rather than a 45-minute rewrite. The honest limitation is that the canvas is more expressive than most people need on day one, which is why every new resume starts from a sensible wired graph and there is a plain LaTeX editor. The canvas pays off the third time you tailor, not the first.

## Why local-first and privacy?

Because a resume is the most sensitive single file most people own, and the category asks for far more trust than it earns. The file holds your full name, phone, home address, complete employment history, and the fact that you are looking at all, which is career-damaging if it leaks. The standard offer in exchange is uploading that to a database, handing over an email, and then being asked for money to download the PDF of your own work.

Local-first buys zero friction, with the first real PDF compiling in the first minute; durability, because the app is a static export and your history is a JSON file you already hold; a format that stays yours, since real LaTeX is plain text that opens anywhere forever; and trust, because no account means nothing to breach and nothing to sell.

The criticism deserves naming: local storage is not the whole privacy story if the product calls an AI API. That is correct, and it is why I am precise about which path is which. The compile path is entirely local, from graph to LaTeX to pdfTeX in WebAssembly to PDF, with zero requests. The only two things that ever leave the browser are explicit, per-action, opt-in calls: the AI edit, which sends your LaTeX source to Gemini, and the job-link fetch, which sends a URL to Jina Reader. Decline both and the tool still produces a compiled, tailored PDF. The other honest costs are that clearing site data loses IndexedDB work, which is why full-history export is prominent, and that there is no cross-device sync today.

## How do you keep the AI honest?

Structurally, in layers, because prompt instructions alone are not a guarantee. The model never gets a blank page: its input is your complete existing LaTeX source, and there is no generate-me-a-resume path at all. Its job is selection, ordering and phrasing, not authorship. A hard rule in the system instruction, at low temperature, says never to invent employers, degrees, metrics or skills that are not already present. The human is the only write path: the result lands as a pending revision to discard or apply, so every AI change is reviewable and reversible. And most tailoring does not need a model at all, because the keyword filter does the ATS-facing work deterministically.

What is not finished is that prompt rules are guidance rather than enforcement. The real fix is shrinking the action space to a closed set of mutations, each carrying a reason, so that adding a new employer or skill is not expressible. That provider is deliberately not shipped yet, because I would rather ship document-level tailoring with the weaker guarantee than graph-level tailoring without the strong one.

The candidate argument is incentive-based: you own the interview. Invented claims die in round two, and they also cost the person who referred you. Having every claim on your resume traceable to something you actually did is the most defensive position available to an applicant.

## Who is Versume really for?

People who already manage their work like source code: software engineers, researchers, PhD students, infrastructure and platform people, founders, anyone with a GitHub link on their CV. It is explicitly not for someone who wants a beautiful template in five minutes and never touches it again. Template galleries do that better.

Free, local and MIT is not generosity as marketing; it is incentive alignment. The template-and-paywall model is a tax on anxiety, and the audience most likely to value this is precisely the audience most allergic to it. The real cost is that I lose the billing signal, so the roadmap is driven by what people ask for rather than what would upsell.

What I have learned from use so far: branching clicks instantly while the canvas does not, because naming a branch after a company is intuitive. Fixing a compile error gets used before tailoring to a job description, because trust in the compiler precedes trust in the AI. Merge is the most requested feature. Backup anxiety is immediate, with people exporting the full-history JSON in the first session unprompted. And the manual LaTeX override gets heavy use, because no generator wins every argument about spacing and emphasis.

## What separates a strong application when both sides use AI?

Once both sides generate, prose stops being a signal. Verifiable specifics are the signal. Generic polish now has negative expected value: employers report turning away genuine candidates whose applications looked AI-generated. Rewrite the structure with a model, but keep the voice and the specifics human.

Defensible specificity survives questioning: cutting p99 checkout latency from 340ms to 90ms by replacing a per-cart fan-out with a batched read cache survives ten minutes of questioning, where experience with performance optimization does not survive ten seconds. My rule for my own resume is that any bullet I cannot interrogate myself gets rewritten or deleted. A footprint matters too: repositories, posts, a talk, a shipped feature with your name on it. A model can phrase anything, but it cannot manufacture an independent trace of your work.

Play the machine correctly without writing for it. Use a single column, one page, dates in one consistent format, and a PDF with a clean text layer. Keyword coverage is a threshold, not an objective function. Eight strong entries that genuinely map onto the posting beat twenty shallow ones. And because tailoring is near-free now, the edge has moved to process: the right branch per role, a short specific first message, fast follow-up, and talking to someone at the company before you apply. Volume is the strategy of last resort. AI collapsed the cost of claiming, which made claims worthless. What is scarce is evidence and the ability to explain a hard decision out loud.

## What advice would you give a candidate job searching in 2027?

Keep a master record of your work while you work, not the night before you apply, with one entry per project, the metric and the artifact link, written in the month it happened. Own the source, in plain text, LaTeX or JSON in a file you control. Tailor everything, inflate nothing. Make one part of your profile impossible to fake. Get demonstrably good at working with AI and be able to prove it, showing your system, what it caught, and the decisions you overrode it on.

Instrument your funnel like a system: if screens are low, it is the document; if onsites are low, it is the interview. Version what you send, with one named branch per company, and never edit a branch you have already sent. Protect your search, and do not job-hunt from company hardware or accounts. Chase leverage, not titles: ownership and surface area, the systems you owned and the decisions you can defend under questioning. Keep your network warm before you need it, because in a one-in-twenty funnel the referral is not a nice-to-have. It is the only stage you control.

---

*Versume is a free, local-first resume builder with version control for CVs. Find it on* [*Product Hunt*](https://www.producthunt.com/products/versume)*.*