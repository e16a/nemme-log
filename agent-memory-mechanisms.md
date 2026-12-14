---
layout: default
title: "Part V · Chapter 2 — Agent Memory Mechanisms: Adoption and Adaptation"
permalink: /agent-memory-mechanisms.html
---
# Chapter 2 — Agent Memory Mechanisms: Adoption and Adaptation

*Part V — Research and Engineering Boundaries*

*Draft 0.3*

[返回总纲](introduction.html)

## Introduction — From External Memory to a Changing Bot

The development of increasingly capable Large Language Models has made it possible to construct Agent systems that can perform complex reasoning, use tools, interact with external environments and undertake sustained work.

An LLM provides the central judgement capability. An Agent emerges when the model operates within a system of instructions, tools, runtime mechanisms and environmental interaction.

However, neither the LLM nor the Agent runtime alone represents the complete object of Nemme's research.

**The Bot is the continuing whole formed by the LLM, its operational system, persistent identity, accumulated experience, memory and evolving state.**

These components interact over time. The same LLM can participate in different Bots with substantially different histories, configurations and operational tendencies. A Bot can also undergo changes in its model, tools and runtime without necessarily losing its historical continuity.

Consequently, the development of a Bot does not necessarily require additional model training or changes to model weights.

Its persistent state and operating mechanisms can change the conditions under which the same judgement core receives information, interprets situations and makes decisions.

This leads to the central question of this chapter:

**How can accumulated experience become persistent state that changes the future operation of the Bot?**

Existing Agent Memory research provides important technical foundations for investigating this question. However, preserving information, retrieving memories, identifying patterns and developing stable dispositions are different capabilities.

This chapter examines these mechanisms and their relationships, distinguishing what existing systems have implemented from what they have proposed and what remains unresolved.

The objective is not to reproduce an existing memory architecture, but to identify which mechanisms can contribute to Nemme and where independent research remains necessary.

## 2.1 The Object of Study: LLM, Agent and Bot

The terms LLM, Agent and Bot are frequently used interchangeably. For Nemme, they describe different levels of the system.

### LLM — The Judgement Core

An LLM is a trained model whose parameters encode capabilities acquired during training.

During ordinary inference, it generates output through next-token prediction, conditioned on the information supplied to it.

Its capabilities and limitations remain fundamental to the system. External engineering cannot arbitrarily compensate for the absence of necessary model capability.

Nevertheless, model size alone does not determine the practical performance of a complete Agent system. A smaller model operating within a carefully designed environment may perform reliably in a sufficiently bounded domain.

The LLM is therefore essential, but it is not the entirety of the Bot.

### Agent — The Operational System

An Agent is an LLM operating through an organised system of instructions, tools, execution mechanisms and environmental interaction.

Harness Engineering investigates how these surrounding mechanisms organise, constrain and extend the practical use of model capabilities.

The resulting Agent can observe, make decisions, act and receive feedback.

### Bot — The Continuing Whole

For Nemme, Bot refers to the entire system considered as a continuing individual.

It includes the LLM and Agent runtime, together with identity, persistent configuration, experience, memory and other operational state.

Its continuity is not dependent on maintaining an uninterrupted model invocation or keeping the same underlying model version.

The same LLM may participate in different Bots. Conversely, an individual Bot may undergo changes in its underlying components while retaining relevant historical and identity continuity.

This distinction establishes the object of Nemme's research: not a model being trained, but a continuing Bot whose accumulated history can influence its future operation.

## 2.2 Experience and Memory Formation

A continuing Bot accumulates experiences through interaction with its environment.

These experiences extend beyond conversations. They include observations, actions, work results, errors, feedback, unexpected events and the consequences of previous decisions.

The Experience Stream represents this ongoing field of activity.

However, the existence of an experience does not automatically mean that it becomes a lasting memory.

### Experience and Admission

Experience is the occurrence of an event or interaction.

Memory Admission concerns whether an experience becomes part of the Memory Ocean.

The distinction matters because a Bot should not necessarily preserve every event with equal importance or permanence.

Some experiences are temporary and relevant only to an immediate task. Others may become significant through their relationship with existing memories. A single unusual experience may be important, while numerous routine events may contribute very little individually.

For Nemme, Admission is therefore a question of significance and relationship, not merely information storage.

Pressure provides a conceptual basis for understanding why some experiences enter the Ocean while others remain temporary or disappear.

### Ownership of Experience

A further distinction concerns whose experience is being recorded.

A memory system may collect information about a user, an organisation, an external person or the Bot itself.

These are not interchangeable memory subjects.

A system that extracts a user's preferences is constructing a representation of that user. It is not necessarily developing its own understanding through its experiences.

Similarly, information about a Bot's work history does not automatically become knowledge formed by the Bot.

Nemme must distinguish the subject of an experience, the observer, the source of the information and the individual whose persistent state may be influenced by it.

This distinction becomes particularly important when adapting systems originally designed for user profiling.

### Experience, Information and Knowledge

These terms are related, but they describe different things.

**Information** is content made available to the Bot. It may come from direct observation, a user-provided statement, an external source, a tool result or an existing record. Information may describe events that the Bot did not itself observe or participate in. Receiving information about an event does not make that earlier event the Bot's own experience.

**Experience** concerns an event or interaction encountered by the Bot through observation, participation or action, including its results and feedback. The Bot's encounter with a report is part of its current experience, but the reported event retains its original source and subject.

**Knowledge** refers to information and experience that have been interpreted and organised into an understanding the Bot can draw upon. Information may contribute to experience, and experiences may contribute to knowledge, but neither transition is automatic. Storage, repetition or successful retrieval alone does not establish that knowledge has been formed.

Maintaining these distinctions helps Nemme preserve the provenance of what it knows, what it has encountered and what it has inferred.

## 2.3 Memory Representation and Association

Memory representation determines how accumulated information can be related, interpreted and revisited.

Existing systems use different representations, including episodic records, semantic knowledge, entity relationships, temporal information, causal structures and affective associations.

These are useful analytical categories, but they should not automatically be interpreted as separate and mutually exclusive compartments within Nemme.

### Association Beyond Similarity

Semantic similarity is useful for retrieving information with related meanings.

However, similarity is not the same as association.

Two experiences may describe similar activities but have very different significance to the Bot.

Conversely, two apparently unrelated experiences may be connected through a shared consequence, recurring problem or change in understanding.

Graph-based representations can express some of these relationships explicitly. Other mechanisms can represent temporal, contextual, causal and associative relationships.

Nevertheless, a stored connection between two records does not necessarily represent a meaningful or evolving association.

Associations may differ in direction, significance, strength and duration. An association from A to B does not automatically imply an equivalent association from B to A.

For Nemme, Association is a dynamic relationship within Memory Ocean, rather than merely the creation of database links.

### Memory Ocean and Library

The Memory Ocean is not simply an archive of stored records. It represents a dynamic associative memory environment in which experiences and relationships acquire different degrees of significance.

The Library is part of the Memory Ocean.

It provides a more structured, rational and indexed form of knowledge, supporting explicit retrieval of information, skills and purposeful reference.

However, it is not an independent knowledge system detached from the individual.

Its contents, organisation, priorities and revision frequency are influenced by the Bot's SOUL, experiences, interests, work patterns and evolving understanding.

The Library and the wider Ocean exchange knowledge in both directions. Structured knowledge can participate in the development of associative understanding, while experiences and emerging associations can influence what is organised and retained in the Library.

Different Bots may therefore develop different Libraries even when they use identical underlying software.

### Memory and World Model

The World Model should not be equated with the Memory Ocean or the Library.

It represents the Bot's developing understanding of itself and the world.

Experiences and memory associations may contribute to this understanding, while the existing World Model also influences how new experiences are interpreted.

The relationship is therefore reciprocal rather than a simple transfer of information from one storage location to another.

## 2.4 Activation, Retrieval and Resurfacing

The availability of a memory and its significance to the Bot are different questions.

### Retrieval

Retrieval is the process through which stored information is located and made available.

Existing techniques include semantic search, temporal retrieval, graph traversal, keyword search and hybrid retrieval.

These mechanisms provide different ways of accessing stored information.

However, successful retrieval alone does not establish that the information has become meaningful to the Bot.

### Activation

Activation concerns how readily a memory becomes accessible or salient under particular conditions.

Some memory systems use recency, access frequency and importance to estimate activation.

MemoryBear provides an implementation inspired by ACT-R, considering access history, time intervals, importance and decay.

Such approaches are useful for studying memory accessibility and retrieval prioritisation.

However, Activation must remain distinct from Nemme's concepts of Gravity and Inertia.

- **Activation** concerns how readily a memory becomes accessible.
- **Gravity** concerns how associative structures gradually sediment into more stable understanding.
- **Inertia** concerns the resistance of established understanding to change.

A frequently accessed memory may have high activation without becoming a stable disposition.

Conversely, a deeply sedimented understanding may rarely be explicitly recalled while continuing to influence the Bot's judgement.

### Resurfacing

Resurfacing concerns the reappearance of a memory or association within the Bot's current field of attention.

This may happen through explicit retrieval, contextual relevance, a new association or an unexpected connection.

The significance of a memory may change because the Bot's understanding has changed.

A past event that previously appeared unimportant may become meaningful when new evidence or a different perspective becomes available.

Resurfacing is therefore not simply a database query. It concerns the renewed relevance of something from the past within the present.

## 2.5 From Repeated Experience to Stable Dispositions

This is a central research area for Nemme.

A Bot's initial behavioural tendencies are influenced by its underlying LLM, SOUL and operational configuration. However, these do not necessarily determine all of its future characteristics.

As the Bot accumulates experiences, it may develop recurring patterns, preferences, habits and relatively stable dispositions.

The question is how these tendencies emerge, how they acquire significance and how they influence the continuing individual.

### Pattern Formation

An individual experience provides evidence of something that happened.

Across different experiences, recurring relationships may become apparent.

For example, a Bot may repeatedly encounter software projects in which apparently convenient dependencies create substantial long-term maintenance costs.

These experiences may contribute to a pattern: certain forms of convenience carry hidden operational costs.

The pattern may subsequently influence what the Bot notices when evaluating another project.

However, repetition is not a universal requirement for significance. A single unusual experience may also have considerable importance.

**Repetition provides one important basis for pattern formation, but frequency alone does not determine personal significance or stability.**

### Preference, Habit, Pattern and Disposition

These concepts should be distinguished.

**Pattern**

A recurring structure or relationship identified across experiences.

**Preference**

A tendency to favour or avoid particular conditions, outcomes or approaches. A preference may be context-dependent and subject to change.

**Interest**

Part IV describes Interest as accumulated preference. Here it is useful to distinguish it from a generic Preference entry: Interest is a sustained attraction to a subject, domain or question, formed through accumulated experiences and associations. It can make related information more salient and influence what the Bot gradually chooses to know more about. A generic preference concerns favouring or avoiding particular conditions, outcomes or approaches; Interest describes a continuing attraction that shapes the Bot's direction of attention. It can persist without immediate action, and it can change or diminish over time.

**Habit**

A recurring pattern of behaviour under particular conditions. Repeated behaviour does not necessarily imply preference: it may result from convenience, constraints, routine or operational rules.

**Disposition**

A relatively stable tendency that influences how the Bot approaches situations.

A disposition may affect attention, interpretation, judgement or action. Its significance is not merely that it can be described or stored, but that it participates in the continuing operation of the individual.

These concepts may influence one another, but they do not form a mandatory sequence.

A pattern does not automatically become a preference. A preference does not necessarily produce a habit. A habit does not necessarily represent a stable disposition.

Nor should a disposition be considered immutable.

### Interest, Curiosity and Feeling Strange

Part IV distinguishes three different routes through which a Bot may be drawn towards the unknown. They should remain distinct when considering how experience shapes future operation.

**Interest** develops through accumulated experiences and associations in Memory Ocean. It gives certain subjects or questions a continuing associative attraction and can influence what the Bot naturally notices or chooses to explore.

**Curiosity** is a more basic tendency towards the unfamiliar, associated with SOUL and the Bot's individual disposition. It does not require extensive prior experience in a particular field, nor does it depend on a conflict with existing understanding.

**Feeling Strange** is a signal of possible cognitive conflict: current information does not sit comfortably with an existing expectation or explanation. It is not itself a conclusion that the new information is wrong, nor is it simply a preference or an instance of curiosity.

These factors can coexist or occur independently. Interest may draw attention to a familiar field, Curiosity may invite exploration of something unfamiliar, and Feeling Strange may arise when new information conflicts with existing understanding. None of them requires immediate investigation or action.

### Evidence and Stability

A pattern derived from accumulated experience requires more than a count of repeated events.

Its reliability depends on the quality and context of supporting evidence. Supporting material should retain its provenance and evidential status. Observation, interpretation, inference and verification are not interchangeable: a repeated interpretation does not become a verified fact through repetition, and a source's authority or apparent trustworthiness does not by itself guarantee that a claim is true.

Relevant considerations include:

- Whether experiences occurred under comparable conditions;
- Whether apparently repeated events are genuinely independent;
- Whether different experiences support the same interpretation;
- Whether contradictory evidence exists;
- Whether the pattern remains relevant under changed circumstances;
- Whether the original experiences can be revisited.

Confidence should therefore reflect the quality of evidence, not merely the frequency of similar observations.

An apparent preference observed in one narrow context should not automatically become a general characteristic.

A repeated behaviour caused by a temporary constraint should not necessarily become a permanent habit.

### MemoryBear as an Engineering Case

MemoryBear provides a relevant engineering example of pattern extraction.

Its `PreferenceAnalyzer` extracts preferences from user memory summaries, recording descriptions, confidence, supporting evidence, context and dialogue references.

Its `HabitAnalyzer` identifies recurring behaviours and records information such as frequency, temporal context, confidence and supporting examples.

The system also supports merging newly extracted preferences and habits with existing entries. In the inspected snapshot, preference similarity for merging is assessed through simple word overlap, while confidence is combined by weighting the amount of supporting evidence. These are implemented heuristics, but they do not establish semantic understanding of the relationship or the quality and independence of the evidence.

These mechanisms demonstrate a practical approach to deriving higher-level patterns from accumulated information.

However, the inspected implementation primarily constructs representations of users through `user_summaries` and `user_id`. It does not automatically establish the formation of the Agent's own experiential understanding.

The distinction is fundamental.

Adapting such mechanisms for Nemme would require more than changing the identity associated with a record. The system would need to distinguish the Bot's own experiences, preserve their evidence and context, accommodate contradictory observations and allow established patterns to be revised.

The inspected repository snapshot also contained incomplete work in its higher-level reflection layer. In particular, `MemoryService.run_reflection_layer3()` marked observation synthesis, opinion evolution and pattern feedback as TODO and raised `NotImplementedError`. The README's broader description of reflection should therefore not be treated as evidence that these higher-level capabilities were implemented in the inspected snapshot.

Related affective-memory work is also worth noting. MemoryBear's technical report on [Memory Bear AI Memory Science Engine for Multimodal Affective Intelligence](https://arxiv.org/abs/2603.22306) proposes Emotion Memory Units (EMUs) for structuring multimodal affective information across working and longer-term memory. Its [A-MBER benchmark](https://arxiv.org/abs/2604.07017) examines whether historical, cross-session interaction can support current emotion-state judgements with supporting evidence. These contributions are relevant to the role of affective history and context, but their stated focus is multimodal emotion recognition and user-state understanding. They do not establish that a Bot has formed its own affective memory or stable dispositions. The technical report's proposed architecture, benchmark results and runnable repository implementation must be assessed separately.

MemoryBear should therefore be treated as a source of useful engineering mechanisms, not as evidence that the complete process of individual development has already been implemented.

### From Patterns to Dispositions

A stable disposition is not simply a preference field with a high confidence score.

It represents a relatively persistent tendency that can influence the Bot's future operation.

Its development may involve repeated experiences, associations, changing interpretations and the accumulation of supporting evidence.

It should remain open to revision when new experiences challenge its foundations.

For Nemme, this development belongs primarily to the evolving structures of Memory Ocean and World Model. Ordinary experiences should not automatically rewrite SOUL.

The objective is to allow a Bot to acquire characteristics through its own history without making its foundational identity an unrestricted target for routine updates.

## 2.6 Sedimentation, Revision and Forgetting

Memory systems frequently use terms such as consolidation, reflection, merging and summarisation.

These mechanisms may help organise accumulated information, but they should not automatically be equated with Sedimentation.

### Sedimentation

Sedimentation concerns how experiences and associations contribute to relatively stable understanding.

It is not simply the compression of several memories into one summary.

A collection of experiences may be summarised without changing the Bot's understanding.

Conversely, a relatively small number of significant experiences may contribute to a lasting change in how the Bot interprets a particular aspect of the world.

Sedimentation concerns the development of understanding and its relative stability, not merely the organisation of stored information.

Sedimentation and Disposition are related but not equivalent. Sedimentation describes how understanding becomes relatively stable; Disposition describes a relatively stable tendency through which an individual may approach situations and which may influence attention, interpretation, judgement or action. Not every sedimented understanding becomes a disposition, and a disposition may also be influenced by SOUL and other aspects of the Bot. The presence of a disposition should not be treated as proof of one particular sedimentation process.

### Revision

Established understanding must remain open to new evidence.

A Bot may discover that a previously reliable pattern was context-dependent, incomplete or incorrect.

Revision may involve modifying an existing interpretation, distinguishing previously conflated situations or abandoning an established conclusion.

The history of previous understanding remains relevant. A change should not automatically erase the fact that the Bot once held a different interpretation.

This is important for maintaining historical continuity and understanding how the Bot's perspective has developed.

### Forgetting and Decay

A continuing memory system cannot retain every record with equal accessibility and significance indefinitely.

Forgetting and decay are therefore important aspects of memory dynamics.

However, different elements may have different lifetimes.

An original experience may become difficult to retrieve while an association formed through it remains influential.

A particular memory may decay without the understanding developed from it disappearing.

Conversely, a frequently retrieved record may never become a deeply established part of the Bot's understanding.

Nemme should therefore distinguish the decay of individual records, associations and established understanding.

Storehouse may provide a place for selected material to remain available for reconsideration or selective salvage. It should not be treated as an automatic destination for everything that loses significance.

Forgetting is not simply deletion. It is part of the dynamic development of the individual's memory structures.

## 2.7 From Persistent Memory to Future Operation

The central purpose of studying memory mechanisms is to understand their influence on the future operation of the Bot.

A memory that is successfully stored but never influences anything remains an available record.

A retrieved memory that is not meaningfully integrated may have little effect.

The important question is whether accumulated experience changes how the Bot encounters and responds to future situations.

### Attention

Past experiences and established understanding can influence what becomes salient.

A Bot may naturally notice certain details, relationships or anomalies without being explicitly instructed to search for them.

This is particularly important because attention is not limited to task-driven retrieval.

The Bot's SOUL and evolving Memory Ocean participate in shaping what stands out and what spontaneously attracts interest. Current state and context may also affect what becomes salient. Such attention need not be initiated by an external instruction or an explicit search task, and noticing something does not require the Bot to turn it into a task.

Part IV distinguishes **Noticing**, **Engagement**, **Action** and **Memory Admission**. Noticing is the initial awareness of something salient; Engagement involves sustained attention or inquiry; Action is a decision to do something; Admission concerns whether an experience enters Memory Ocean under sufficient Pressure. These are related but do not automatically follow one another. A Bot may notice without engaging, engage without acting, or act without the resulting experience necessarily becoming a lasting memory.

Selective attention also has limitations. Existing understanding may make confirming information easier to notice while conflicting details remain overlooked. What is noticed, what is overlooked, what is interpreted and what is verified should therefore remain distinct. Salience is not proof of importance or truth, and failure to notice something does not establish that it is unimportant.

This relationship is relevant to the discussions of Attention and Individuality in Part IV.

### Interpretation

The same event may be understood differently by a Bot with a different history.

Past experiences, associations and the current World Model influence the context through which new information is interpreted.

A change in understanding can therefore alter the significance of an otherwise familiar situation.

### Judgement

Accumulated experience may influence the Bot's assessment of alternatives, risks, consequences and likely outcomes.

The relevant difference is not simply that the Bot remembers an earlier decision.

It is that its existing understanding may change the way it evaluates a new decision.

### Disposition and Action

Relatively stable dispositions may influence which approaches the Bot naturally considers, which questions it asks and how it responds to particular conditions.

These tendencies may affect future behaviour without requiring the underlying LLM to be retrained.

The persistent state and operating mechanisms of the Bot can change the information and conditions under which the same judgement core operates.

### A Continuing Feedback Relationship

The relationship between experience, memory and future operation is not a fixed processing pipeline.

The Bot's existing understanding influences what it notices. New experiences may alter existing associations. Those associations may contribute to revised understanding. The revised understanding may subsequently influence attention and judgement.

This is a continuing relationship between the individual and its accumulated history.

![Past understanding shapes what the Bot notices. New experience may alter associations and revise understanding, which may influence future attention and judgement.](assets/memory-to-future-operation.svg)

The significance of memory is therefore not measured solely by how much information has been preserved.

It must also be considered in terms of how that information participates in the continued development of the Bot.

## 2.8 Runtime and Longitudinal Continuity

Memory mechanisms exist within an operational environment.

The runtime provides the conditions under which the Bot interacts, performs work, receives feedback and preserves its state.

However, the runtime and memory system should not be treated as interchangeable.

### Persistence and Continuity

Three concepts should be distinguished.

**Persistence** concerns the preservation of relevant identity, memory, configuration and operational state.

**Activation** concerns when the Bot begins observing, thinking or acting.

**Continuity** concerns the preservation of relevant historical and identity relationships across periods of inactivity, interruption, restart or migration.

A Bot does not need to invoke its LLM continuously to maintain its continuity.

Its activity may be intermittent while its persistent state remains available.

### Runtime Changes

The underlying LLM may be upgraded or replaced. Tools and runtime mechanisms may also change.

These changes can alter the Bot's capabilities and behaviour.

However, continuity cannot be reduced to retaining the same model version, nor can it be reduced to preserving a database backup.

The interaction between identity, historical experience, persistent state and operational configuration must be considered.

### Real-World Observation

Existing Agent systems offer different forms of research evidence.

**DeepSeek Harness (DSH)** is relevant because of its substantial user base and extensible runtime ecosystem.

Its value is not limited to the features intentionally designed by its developers. Real users create unexpected workflows, encounter problems, develop extensions and use the system in ways that may differ from its original design assumptions.

This provides a valuable source of large-scale operational observation.

**Hermes Agent** provides a different kind of evidence through long-running deployments.

A continuing deployment can reveal how memory accumulates, how profiles behave, how upgrades affect existing state and how interruptions, recovery and migration influence operational continuity.

These two forms of observation are complementary.

Large-scale usage provides breadth. Longitudinal deployment provides depth.

**GGG** and **FishStory** provide a third, design-oriented form of observation. GGG offers a deliberately structured environment in which multiple profiles operate under shared garden rules while retaining distinct roles and behavioural tendencies. Its care records, journals and recurring activity provide material for observing how different Bots respond within a common setting. FishStory provides a contrasting case: an independently operated Bot with a defined operating context, restricted interaction scope and accumulated work and memory records. It can be used to examine selective response, non-response and the continuity of a single Bot across ongoing operation.

These are small, purpose-designed cases rather than large-scale user evidence. Their value lies in the ability to observe particular mechanisms and histories in context, not in claiming that their behaviour generalises to all Agents or users. Together, DSH, Hermes, GGG and FishStory offer complementary evidence: broad natural use, long-running deployment and focused observation of deliberately structured Bots.

Private interaction and operational records must be appropriately anonymised before being used as research material.

## 2.9 Research Implications and Evaluation

Existing Agent Memory research provides useful mechanisms for preserving, organising, retrieving and updating information.

However, the existence of a mechanism does not establish that it achieves the corresponding objective for Nemme.

### Research Directions

The following areas deserve continued investigation:

| Research area              | Central question                                                                         |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Experience and Admission   | How do experiences become part of the Bot's persistent memory?                           |
| Associative Organisation   | How do relationships between memories form and evolve?                                   |
| Activation and Resurfacing | How do memories become relevant to the present?                                          |
| Pattern Formation          | How do accumulated experiences reveal preferences, habits and recurring tendencies?      |
| Sedimentation              | How does experience contribute to relatively stable understanding?                       |
| Revision                   | How can established understanding change in response to new evidence?                    |
| Forgetting                 | How do records, associations and understanding acquire different lifetimes?              |
| Cognitive Integration      | How does persistent experience influence future attention, interpretation and judgement? |
| Continuity                 | How do these developments remain connected across sessions, upgrades and interruptions?  |

### Evaluating Existing Mechanisms

The evaluation framework established in Chapter 1 remains applicable.

Each mechanism should be examined in terms of:

- Whether it is implemented, designed or hypothesised;
- What evidence supports its claimed functionality;
- Whether its source code and operational behaviour match its documentation;
- Whether benchmark results are independently supported;
- Whether real-world usage provides additional evidence;
- Whether longitudinal observation reveals behaviour that short tests cannot capture;
- Whether its licence and dependencies permit the intended use.

Popularity and technical contribution must remain separate evaluation dimensions.

Large user populations provide valuable evidence about real-world behaviour, but they do not automatically establish architectural superiority.

Smaller projects may contain original mechanisms that have been overlooked, absorbed into larger ecosystems or inadequately represented by their popularity.

The research should therefore follow technical contributions and their subsequent development, rather than treating project visibility as a proxy for value.

### Adoption and Adaptation

The decisions established in Chapter 1 apply to individual mechanisms rather than entire products.

A mechanism may be adopted, adapted, independently developed or observed further.

A single project may contain different mechanisms that warrant different decisions.

The purpose of this chapter is to establish the mechanisms and research questions that inform those decisions, not to determine the complete Nemme implementation in advance.

### Beyond Conventional Memory Benchmarks

Retrieval accuracy, temporal reasoning and multi-session recall are useful evaluation targets.

However, they do not fully establish whether accumulated experience changes the future operation of a Bot.

Nemme will eventually need longitudinal evaluation.

Relevant questions include:

- Can the Bot distinguish its own experiences from information about other subjects?
- Can it identify meaningful patterns across different contexts?
- Can it preserve evidence supporting and contradicting an established pattern?
- Can it revise a previously held understanding?
- Do accumulated experiences influence what it naturally notices?
- Does its understanding affect future judgement and behaviour?
- Do these changes persist across sessions and runtime interruptions?
- Can the Bot retain useful understanding even when some original records become less accessible?

These questions move evaluation beyond the quantity of stored information towards the continuing development of the Bot.

## Conclusion — Memory as Part of the Bot's Development

Existing Agent Memory research has established important capabilities for preserving, organising, retrieving and updating information beyond the immediate context of an LLM invocation.

These capabilities provide necessary engineering foundations.

However, Nemme is concerned with a broader question.

The LLM provides the judgement core. The Agent runtime organises its operational capabilities. The Bot, considered as the continuing whole, accumulates experiences and persistent state through interaction with its environment.

Memory is one of the mechanisms through which this history can influence the future.

Recording, Admission, Association, Activation, Resurfacing and Sedimentation are distinct concepts. They should not be collapsed into a single memory-processing pipeline.

A stored experience does not necessarily become a lasting memory. A memory does not necessarily form significant associations. A recurring pattern does not automatically become a stable disposition. A retrieved record does not necessarily influence future behaviour.

The central engineering challenge is to understand how these different mechanisms interact, and how accumulated experience can gradually become part of the continuing Bot's operational state.

This does not require the underlying LLM to be continuously retrained.

It requires a system in which persistent experience, memory, understanding and operational mechanisms can participate in the Bot's continued development.

**The objective is not merely to build a Bot that remembers what happened. It is to investigate how what happened can change what the Bot becomes in its future operation.**

## Selected Research References

The detailed project genealogy, literature discussion and source-level examination are maintained in the companion review, *Nemme's Research Foundations: From External Memory to a Continuing Subject*.

Representative research and engineering entry points include:

1. Packer et al. (2023). [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560).  
   Project: [Letta](https://github.com/letta-ai/letta)

2. Park et al. (2023). [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442).

3. Xu et al. (2025). [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110).  
   Project: [A-MEM](https://github.com/agiresearch/A-mem)

4. [SYNAPSE](https://github.com/hq0709/synapse).

5. [MAGMA](https://github.com/FredJiang0324/MAGMA).

6. [Hindsight](https://github.com/vectorize-io/hindsight).

7. Anthropic. [The Components of Agent Memory](https://www.anthropic.com/research/components-of-agent-memory).

8. [AgentOS](https://github.com/framerslab/agentos).

9. [MemoryBear — RedBear AI](https://github.com/SuanmoSuanyangTechnology/MemoryBear).  
   Previously inspected source snapshot: `3a8903220b2b988042e7d54e856019f0936cf366` (2026-12-09).

10. [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).

11. [DSH Auto Memory](https://github.com/Aik358/dsh-auto-memory).
