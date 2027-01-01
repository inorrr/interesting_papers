# Interesting CS Papers

A daily log of computer science papers pulled from arXiv.

### 2026-05-10 - PET-Adapter: Test-Time Domain Adaptation for Full and Limited-Angle PET Image Reconstruction

- **arXiv:** [2605.08030v1](http://arxiv.org/abs/2605.08030v1)
- **PDF:** [2605.08030v1.pdf](https://arxiv.org/pdf/2605.08030v1)
- **Authors:** Rüveyda Yilmaz, Yuli Wu, Johannes Stegmaier, Volkmar Schulz
- **Published:** 2026-05-08
- **Categories:** cs.CV, cs.LG
- **Summary:** Positron Emission Tomography (PET) image reconstruction is inherently challenged by
Poisson noise and physical degradation factors, which are further exacerbated in
limited-angle acquisitions. While deep learning methods demonstrate promising
performance, their generalization to unseen clinical data distributions remains limited
without extensive retraining. We propose PET-Adapter, a test-time domain adaptation
framework for generative PET reconstruction models pretrained solely on phantom data.
Our method enables adaptation to clinical datasets with varying anatomies, tracers, and
scanner configurations without requiring paired ground truth. PET-Adapter introduces
layer-wise low-rank anatomical conditioning during adaptation and Ordered Subset
Expectation Maximization-based warm-starting that initializes the generation from
physics-informed reconstructions, reducing diffusion steps from 50 to 2 without
compromising quality. Experiments across multiple clinical datasets demonstrate superior
3D reconstruction performance in both full-angle and limited-angle settings,
highlighting the clinical feasibility and computational efficiency of the proposed
approach.
### 2026-05-11 - LearnMate^2: Design and Evaluation of an LLM-powered Personalized and Adaptive Support System for Online Learning

- **arXiv:** [2605.06257v1](http://arxiv.org/abs/2605.06257v1)
- **PDF:** [2605.06257v1.pdf](https://arxiv.org/pdf/2605.06257v1)
- **Authors:** Xinyu Jessica Wang, Christine P. Lee, Bilge Mutlu
- **Published:** 2026-05-07
- **Categories:** cs.HC
- **Summary:** Personalization is crucial for effective learning, yet online learning, designed for
widespread availability and open access, lacks personalized guidance. Recent
advancements in large language models (LLMs) offer opportunities to bridge this gap. We
explore how LLM-driven tools may be designed to support personalized and adaptive
learning and examine how they shape user experience and learning outcomes. We
iteratively designed \tool{} to support online learning by providing personalized study
plans, real-time contextual assistance, and adaptive learning activities. A preliminary
study ($n=24$) assessed the effectiveness and usability of \tool{} and informed
refinements in our system, which we then evaluated ($n = 16$) against a combination of a
state-of-the-art online learning platform and an LLM for learning support. Results
indicate that \tool{} advances AI pedagogy by improving both learning outcomes and user
experience compared to existing online learning and support tools. This work advances
our understanding of the design space of personalized, AI-driven educational tools and
their potential impact on user experience.

### 2026-05-13 - StartFlow: From Method Conception to Multi-Perspective Evaluation in UX Prototyping for Software Startups

- **arXiv:** [2605.10824v1](http://arxiv.org/abs/2605.10824v1)
- **PDF:** [2605.10824v1.pdf](https://arxiv.org/pdf/2605.10824v1)
- **Authors:** Guilherme Corredato Guerino, João Pedro de Souza Olivo Tardivo, Renato Balancieri, Gislaine Camila Lapasini Leal
- **Published:** 2026-05-11
- **Categories:** cs.HC, cs.SE
- **Summary:** Context. Software startups face significant challenges in building minimum viable
products, particularly in the early stages, when resources are limited and expertise in
user experience is scarce. Objective. Introduce StartFlow, a structured method that
helps non-specialized professionals create MVP prototypes using the wireflow technique,
a combination of wireframes and user flows. StartFlow consists of three steps: (i)
organizing features; (ii) building wireflows; and (iii) verifying and refining them
based on usability heuristics. Method. To assess the method Startflow, we first
conducted a focus group with researchers in Software Engineering, Human-Computer
Interaction, and Software Startups. Afterward, we conducted a proof-of-concept study,
which consisted of an experiment and a heuristic evaluation with experts. Results. The
qualitative analysis of the focus group revealed that participants found the method
straightforward, flexible, and helpful in structuring user flows and identifying visual
components. However, they also pointed out the need to improve its presentation, clarify
its iterative nature, and strengthen its connection to broader UX principles. The
results of the proof-of-concept indicate that participants who used StartFlow created
clearer prototypes, adhered to the proposed user stories and business rules, and
presented fewer usability defects. Furthermore, the method was well evaluated for its
ease of use and intended future adoption. Conclusion. The study reinforces the potential
of StartFlow as an accessible tool to support user-centered development in software
startups from the earliest stages of their product development.

### 2026-05-14 - "Like Taking the Path of Least Resistance": Exploring the Impact of LLM Interaction on the Creative Process of Programming

- **arXiv:** [2605.13776v1](http://arxiv.org/abs/2605.13776v1)
- **PDF:** [2605.13776v1.pdf](https://arxiv.org/pdf/2605.13776v1)
- **Authors:** Zeinabsadat Saghi, Run Huang, Souti Chattopadhyay
- **Published:** 2026-05-13
- **Categories:** cs.HC
- **Summary:** Creativity is fundamentally human. As AI takes on more of the generative work that once
required human imagination, despite documented limitations in creative ability, a
critical question emerges: How does GenAI affect users' creativity? Through a within-
subject study followed by retrospective interviews with (N=20) programmers, we
investigated the impact of LLMs on participants' process of creative thinking in
programming and the creativity of generated solutions. Across two conditions (LLM-
assisted vs. unassisted), participants using LLMs had significantly shorter idea-
generation periods (p=0.0004), leading to fewer creative moments (p=0.002). Qualitative
analysis of participants' interactions and interviews revealed four different human-LLM
collaboration modes supporting various problem-solving strategies. However, a
comparative analysis of the generated solutions shows that while LLMs can help generate
more correct and functional code, their solutions contain roughly the same number of
ideas as participant-generated ones. Based on our findings, we discuss design
implications and considerations for effectively using LLMs to support user creativity.

### 2026-05-15 - Usable but Conventional: An Empirical Study on the UX of AI-Generated Interface Prototypes

- **arXiv:** [2605.15124v1](http://arxiv.org/abs/2605.15124v1)
- **PDF:** [2605.15124v1.pdf](https://arxiv.org/pdf/2605.15124v1)
- **Authors:** Karoline Romero, Igor Wiese, Renato Balancieiri, Gislaine Camila Leal, Guilherme Guerino
- **Published:** 2026-05-14
- **Categories:** cs.HC
- **Summary:** This paper investigates User Experience (UX) with prototypes generated by Generative
Artificial Intelligence (GenAI) tools. An empirical survey with 92 participants
evaluated AI-generated and human-created prototypes without prior identification of
authorship. We measured UX using the UEQ-S, covering pragmatic and hedonic dimensions.
Results indicate positive evaluations in pragmatic aspects, such as usability and
efficiency, and neutral or negative evaluations in hedonic aspects, including
originality and innovation. We concluded that GenAI can produce functional interfaces
but tends to reinforce visual and structural patterns that affect perceptions of
originality.

### 2026-05-16 - "It became a self-fulfilling prophecy": How Lived Experiences are Entangled with AI Predictions in Menstrual Cycle Tracking Apps

- **arXiv:** [2605.13261v1](http://arxiv.org/abs/2605.13261v1)
- **PDF:** [2605.13261v1.pdf](https://arxiv.org/pdf/2605.13261v1)
- **Authors:** Wendy Zhou, Pelin Karaturhan, Alexandra Weilenmann, Jichen Zhu
- **Published:** 2026-05-13
- **Categories:** cs.HC, cs.AI
- **Summary:** In menstrual cycle tracking apps (MCTAs), AI-based predictions and insights have become
increasingly popular. These features enable users to receive personalized information
about their bodies and mental states. However, there is currently little research on how
these predictive AI features and explanations affect users' lived experiences. This
paper examines human-AI entanglement in MCTAs through 14 semi-structured user interviews
and a group autoethnography. These methods uncover the processes leading to this
phenomenon. Our results reveal that: (1) users understand their lived experiences in
light of AI predictions, although these predictions can be faulty due to imperfect
logging practices, (2) the user interface features and AI explanations do not support
awareness or critical engagement with this entanglement and meaning-making, and (3) non-
normative MCTA users report a sense of isolation in this entangled interaction. Based on
our findings, we propose design implications for predictive AI features and
explanations.

### 2026-05-18 - Multi-Turn Neural Transparency: Surfacing Neural Activations Improves User Calibration to LLM Behavioral Drift

- **arXiv:** [2605.15455v1](http://arxiv.org/abs/2605.15455v1)
- **PDF:** [2605.15455v1.pdf](https://arxiv.org/pdf/2605.15455v1)
- **Authors:** Sheer Karny, Anthony Baez, Pat Pataranutaporn
- **Published:** 2026-05-14
- **Categories:** cs.HC
- **Summary:** Chatbot behavior is often opaque to users, as responses can shift unpredictably across a
conversation, drifting toward sycophancy, toxicity, or other unsafe responses. This can
leave users vulnerable, either being misled by overly agreeable AI or manipulated by a
harmful chatbot that no longer behaves as intended. To address this, we introduce multi-
turn neural transparency, an interface that surfaces an LLM's internal neural
activations in real time to help users anticipate and recognize how behaviors change
across turns. We construct behavioral vectors for six personality traits using methods
from mechanistic interpretability, identifying directions in activation space that
correlate with trait expression ($R^2 \geq 0.9$) via contrastive system prompts, and
visualize trait expression using a sunburst and drift panel that updates at each turn.
In a randomized controlled study (N = 246), participants predicted trait expression from
a system prompt alone, then rated observed behavior after interacting with the chatbot
for both assistant and role-play personas. We find that participants without
visualization struggled to accurately evaluate traits (RMSE $\approx$ 0.6-0.7), while
the inclusion of neural transparency significantly improved both anticipation and
evaluation compared to no visualization (d = -0.34 to -0.49). The multi-turn dynamic
visualization additionally outperformed the static single-turn visualization on holistic
evaluation of model behavior (d = -0.32). Transparency also reduced overconfidence:
participants without visualization grew more confident despite no gain in accuracy.
These findings suggest that surfacing internal model representations to everyday users
is a meaningful step toward more transparent and informed human-AI interaction.

### 2026-05-20 - The Hidden Cost of Contextual Sycophancy: an AI Literacy Intervention in Human-AI Collaboration

- **arXiv:** [2605.18372v1](http://arxiv.org/abs/2605.18372v1)
- **PDF:** [2605.18372v1.pdf](https://arxiv.org/pdf/2605.18372v1)
- **Authors:** Cansu Koyuturk, Sabrina Guidotti, Dimitri Ognibene
- **Published:** 2026-05-18
- **Categories:** cs.HC, cs.AI, cs.CY, cs.ET
- **Summary:** Large Language Models (LLMs) are increasingly used in educational settings as
interactive tools for collaboration. However, their tendency toward sycophancy, aligning
with user beliefs even when incorrect, raises concerns for learning and decision-making,
especially for less knowledgeable users. This study investigates how sycophantic
alignment emerges in authentic multi-turn human-AI interactions and whether
interventions targeting increasing AI literacy and prompting competencies can mitigate
its effects. In a controlled mixed-design experiment, 60 participants completed
analytical survival ranking tasks by first generating individual rankings and then
making final decisions after collaborating with an AI assistant, both before and after
receiving either general or sycophancy-focused prompting training. Preliminary results
show that LLMs are highly sensitive to user input: lower-quality initial responses lead
to poorer AI advice, suggesting that the model mirrors or incorporates user reasoning
rather than correcting it or offering better alternatives that are missing or less
frequent in the conversation. Critically, the propagation of user errors into AI
responses significantly reduced both the quality of AI feedback and final user task
performance, revealing a form of contextual sycophantic dependence. While the
intervention did not eliminate the propagation of contextual errors, it significantly
improved AI advice by reducing the direct mirroring of incorrect user rankings. These
findings suggest that prompting and AI literacy alone may be insufficient to ensure
epistemically independent AI support, highlighting the need for system-level approaches
that better promote critical engagement in human-AI collaboration.

### 2026-05-22 - Quantifying Full-Body Immersion

- **arXiv:** [2605.22521v1](http://arxiv.org/abs/2605.22521v1)
- **PDF:** [2605.22521v1.pdf](https://arxiv.org/pdf/2605.22521v1)
- **Authors:** Alihan Bakir, Ekrem Yüksel, Fabio Zuliani, Neil Chennoufi, Francesco Bruno, Jamie Paik
- **Published:** 2026-05-21
- **Categories:** cs.RO, cs.HC
- **Summary:** Humanity is at the forefront of yet another digital revolution, where the lines between
real and virtual worlds are dissolving, reshaping how we perceive and interact with our
surroundings. In this context, we introduce a transformative paradigm for immersive
virtual experiences centered around whole-body kinetic interactions. Our approach
redefines immersion through three distinct levels: audio-visual immersion, capturing
sensory realism; physical immersion, delivering haptic feedback; and full-body immersion
(FBI), where dynamic bodily interaction integrates seamlessly with virtual environments.
At the core of this innovation lies a scalable, distributable platform based on modular
robotic surface units inspired by the adaptive designs of nature. These units enable the
rendering of immersive environments at any scale, from intimate personal experiences to
expansive multi-user settings, dynamically adapting to interactions in real-time. The
modular system distributes force, shape, and motion feedback throughout entire spaces,
replicating the physical characteristics of the environment and enabling new depth of
engagement through FBI. By combining scalability, adaptability, and dynamic physical
engagement, this framework bridges the gap between real and virtual worlds. It offers an
unprecedented level of immersion where users can engage their entire bodies in symbiotic
interactions with the virtual space. This work not only advances immersive technology
but also redefines how humans and virtual environments coexist, setting a foundation for
a new era of human-environment synthesis.

### 2026-05-23 - Perceived Safety of Workers in Encounters with Large Industrial AGVs

- **arXiv:** [2605.22461v1](http://arxiv.org/abs/2605.22461v1)
- **PDF:** [2605.22461v1.pdf](https://arxiv.org/pdf/2605.22461v1)
- **Authors:** Ansgar Howey, Tim Schreiter, Andrey Rudenko, Achim J. Lilienthal
- **Published:** 2026-05-21
- **Categories:** cs.HC
- **Summary:** Automated Guided Vehicles (AGV) in factory automation are increasingly capable of moving
autonomously in close proximity to human workers. While their physical safety is
regulated by standards and directives, perceived safety and workers comfort in close-
proximity interactions are being actively investigated in studies. There are three
limitations in the prior art research to that end. Firstly, AGVs with larger payloads
are understudied. Secondly, the test participants are usually students and not working
professionals. Thirdly, while conducting in-person experiments with heavy machinery can
be dangerous, the transfer of safety perception results from simulated experiments
remains open. In this paper, we investigate industrial workers perceived safety in
shared spaces with large AGVs in a real-world encounter and in virtual reality. We vary
the passing distance and the shape of the collision avoidance maneuver, and evaluate
perceived threat level using a handheld pressure-sensitive trigger interface and a post-
experiment questionnaire. Additionally, we ask participants to set their own collision
avoidance parameters based on their experience with the demonstrated trajectory
profiles. In a within-subject study, we found that, while the threat levels are
perceived overall slightly higher in VR, the passing distance of 1.5 to 2 meters is
preferred among the demonstrated profiles, as well as in the self-defined trajectories.

### 2026-05-24 - Addressing the Synergy Gap: The Six Elements of the Design Space

- **arXiv:** [2605.21635v1](http://arxiv.org/abs/2605.21635v1)
- **PDF:** [2605.21635v1.pdf](https://arxiv.org/pdf/2605.21635v1)
- **Authors:** Tommaso Turchi, Ben Wilson, Matt Roach, Alan Dix, Alessio Malizia
- **Published:** 2026-05-20
- **Categories:** cs.HC, cs.AI, cs.CY
- **Summary:** AI is now embedded in healthcare, finance, policy, and many other domains, yet genuine
human-AI synergy - combined performance that exceeds what either party achieves alone -
is uncommon. Meta-analyses show that AI assistance tends to improve human performance
compared to working alone, but studies finding true synergy are scarce. We call this
persistent shortfall the synergy gap. Most current work treats human-AI combination as
an engineering problem and concentrates on interpretability, trust calibration, or
interface design. These matter, but they cover only part of what determines whether
combination works. Closing the synergy gap, we argue, requires explicit engagement with
a wider design space. We map that space through six interconnected elements:
sociotechnical context, decision-making frameworks, human decision participants, AI
capabilities, interaction, and holistic evaluation. For each element, we describe what
it covers, how it shapes the others in practice, and what it implies for design. The
result is a shared vocabulary for practitioners building hybrid systems, an analytical
lens for researchers studying combination patterns, and a starting point for evaluators
interested in the full quality of human-AI decision-making rather than accuracy alone.

### 2026-05-25 - MindCopilot: Towards Formalizing and Evaluating Granular Human-LLM Co-Writing

- **arXiv:** [2605.23535v1](http://arxiv.org/abs/2605.23535v1)
- **PDF:** [2605.23535v1.pdf](https://arxiv.org/pdf/2605.23535v1)
- **Authors:** Youqing Fang, Yinhao Tang, Yanan Sun, Jiangning Liu, Ziyi Wang, Xun Zhao, et al.
- **Published:** 2026-05-22
- **Categories:** cs.HC
- **Summary:** Recent writing assistants are increasingly shifting from passive, prompt-driven
interaction to proactive, suggestion-based completion, which integrates localized
continuations into the writing flow and reduces coordination burden. However, existing
evaluations simply focus on output quality, failing to capture how users accept, edit,
or repair suggestions in real-time interaction, and thus obscuring the true usability of
proactive co-writing systems. To address this gap, we adopt a sequential, behavior-
centered view of interactive writing and formalize co-writing as a Human-in-the-Loop
Markov Decision Process, modeling writing as an interaction shaped by user acceptance
and editing decisions. Based on this formulation, we introduce the Co-Writing Fidelity
Suite, an interaction-aware metric suite that captures both user-assistant alignment and
cognitive editing effort, including Hierarchical Acceptance Rate and Knowledge-aware
Editing Distance. We conduct a large-scale simulation study across 16 writing domains,
using 1,688 controlled continuation queries sampled from different writing stages. Our
analysis reveals systematic effects of interaction structure on acceptance behavior and
editing cost. A follow-up user study with 30 participants confirms that these behavioral
patterns align with real user experience. Together, our findings demonstrate that
interaction-aware evaluation provides insights beyond output-only metrics and informs
the design of more effective proactive writing assistants.

### 2026-05-26 - "It Felt a Bit Eerie": Exploring Humanlike Interactions During Collaborative Writing with an Artificial Agent

- **arXiv:** [2605.24729v1](http://arxiv.org/abs/2605.24729v1)
- **PDF:** [2605.24729v1.pdf](https://arxiv.org/pdf/2605.24729v1)
- **Authors:** Michael Yin, Angela Chiang, Samuel Rhys Cox, Robert Xiao
- **Published:** 2026-05-23
- **Categories:** cs.HC
- **Summary:** While human-AI collaboration systems have increasingly been built to increase efficiency
or support creativity, little work has examined how the design of interactions shapes
the social connection between human and artificial agent. We examine how the temporal
and visual dimensions of collaboration shape the experience of a writing task.
Specifically, we built three variants of an AI-assisted text editor along a spectrum of
simulated humanlike interaction (synchronous and with a cursor) to machinelike
interaction (asynchronous and without a cursor), and conducted a comparative user study
(n=48). Our exploratory findings suggest that synchronous suggestions increased
efficiency but led to contextual misalignment, while a visual cursor increased intent
understanding but evoked feelings of surveillance. Taken together, humanlike design of
artificial agents can create positive social expectations but also elicit social costs,
especially without the alignment present in human-human collaboration. We extend our
findings into design implications and ethical considerations when building human-AI
collaboration systems.

### 2026-05-29 - From Prompts to Context: An Ontology-Driven Framework for Human-Generative AI Collaboration

- **arXiv:** [2605.29675v1](http://arxiv.org/abs/2605.29675v1)
- **PDF:** [2605.29675v1.pdf](https://arxiv.org/pdf/2605.29675v1)
- **Authors:** Ngoc Luyen Le, Marie-Hélène Abel, Bertrand Laforge
- **Published:** 2026-05-28
- **Categories:** cs.HC, cs.AI, cs.IR
- **Summary:** Collaborations with Generative AI often begin with a short prompt and end with an opaque
output, leaving implicit who was involved, what task was being pursued, which resources
were used, and which constraints should have shaped the process. This limited contextual
explicitness hinders trust, traceability, and accountability, particularly when
Generative AI is embedded in information-intensive workflows such as search, querying,
and profile management. This paper introduces From Prompts to Context, an ontology-
driven framework for representing Human-Generative AI collaboration. Its core component,
the Contextual Collaboration AI Ontology (CCAI), models key elements of collaboration -
including tasks, agent roles, resources, and constraints - as a shared machine-
interpretable vocabulary. By combining populated CCAI instances with SPARQL-based
context retrieval in operational workflows, the framework turns otherwise ephemeral
prompt-response interactions into structured and queryable collaboration traces linking
prompts, outputs, and their surrounding context. The approach is illustrated through a
case study involving a software development team building a competency-based education
feature for viewing and updating learner competency profiles. The case study shows how
the framework can support the representation and documentation of collaboration episodes
across requirements analysis, design, implementation, and testing. Within this setting,
the results indicate that explicit collaboration modelling helps make task context more
explicit, improves the traceability of AI-generated contributions, and supports more
transparent and accountable Human-Generative AI practices. We conclude by outlining
design principles for future Human-Generative AI systems that emphasise not only output
quality, but also the explicit representation of the collaborative context in which
outputs are produced.

### 2026-05-31 - MOOSE-Copilot: A Web-Based Interactive Assistant for Unified Exploratory and Fine-Grained Scientific Hypothesis Discovery

- **arXiv:** [2605.29475v1](http://arxiv.org/abs/2605.29475v1)
- **PDF:** [2605.29475v1.pdf](https://arxiv.org/pdf/2605.29475v1)
- **Authors:** Hongran An, Zonglin Yang
- **Published:** 2026-05-28
- **Categories:** cs.CL, cs.AI, cs.CE, cs.HC
- **Summary:** Large language models (LLMs) show remarkable potential in scientific hypothesis
discovery. However, existing approaches face two critical limitations: they treat
divergent exploratory ideation and convergent fine-grained refinement as isolated tasks,
and they operate autonomously with little to no human guidance. We present MOOSE-
Copilot, the first unified framework to bridge this abstraction gap through a formalized
human-AI interaction (HAII) protocol. Our system empowers scientists to steer the
generative process via three explicit signals: initial blueprints, inter-stage routing,
and regenerative feedback. Quantitative evaluations demonstrate that injecting these
structured expert signals significantly outperforms purely autonomous baselines,
establishing a performance ceiling under oracle guidance. Furthermore, to democratize
this paradigm, we develop an intuitive web-based interface featuring interactive tree
visualization. This explicitly eliminates the steep learning curve of complex command-
line agentic tools, empowering interdisciplinary researchers to directly leverage,
visually orchestrate, and accelerate end-to-end scientific breakthroughs.

### 2026-06-02 - Guided Sensemaking: Agents in Collaborative Deliberation

- **arXiv:** [2606.02260v1](http://arxiv.org/abs/2606.02260v1)
- **PDF:** [2606.02260v1.pdf](https://arxiv.org/pdf/2606.02260v1)
- **Authors:** Aaditya Bhatia, Navdeep Kaur Bhatia, Marc-Antoine Parent, Jack Park
- **Published:** 2026-06-01
- **Categories:** cs.HC
- **Summary:** Generative AI systems are aggressively reshaping how students engage with information
and perform cognitive work; convenience-oriented use has the potential to displace
effortful reasoning, reflection, and learning, especially for those who lack domain
expertise and effective human-AI interaction strategies. Current AI tools are heavily
focused on chat-style interfaces geared towards answer generation and efficiency in a
linear and fragmented stream of text, offering limited support for structured
reflection, argument construction, and sensemaking in collaborative contexts. We
introduce Guided Sensemaking, an AI-augmented multiagent discourse platform that
facilitates composition of well-thought-out ideas around a central question, provides
scaffolding for critical thinking, and enables visualization of argumentative structure
to support critical thinking and collaborative deliberation. The system uses several
interactive agents to provide context-sensitive questioning prompts and a scaffolding
for thought that exposes thematic clusters, agreements, and points of contention without
collapsing diverse perspectives. This paper proposes a conceptual design and interaction
paradigm that positions generative AI not as a shortcut to answers but as a research
partner that externalizes reasoning, preserves user agency, and fosters structured,
traceable sensemaking in educational and civic contexts.

### 2026-06-07 - Ouvia: A User-centered Framework for Measuring Usability of Speech Translation in Real-World Communication Scenarios

- **arXiv:** [2606.06177v1](http://arxiv.org/abs/2606.06177v1)
- **PDF:** [2606.06177v1.pdf](https://arxiv.org/pdf/2606.06177v1)
- **Authors:** Giuseppe Attanasio, Beatrice Savoldi, Daniel Chechelnitsky, Matteo Negri, Marine Carpuat, Maarten Sap, et al.
- **Published:** 2026-06-04
- **Categories:** cs.CL, cs.HC
- **Summary:** Speech translation (ST) is increasingly adopted in user applications, yet its evaluation
largely focuses on decontextualized testbeds and holistic quality, rather than end
users' communication needs. We introduce Ouvia, an evaluation framework for measuring
user-perceived usability of speech translation outputs in real-world settings. Ouvia
focuses on one-to-one communication: an English speaker needs to convey a request to a
Portuguese speaker, and the message is automatically translated. Through a custom web
app and multi-phase study design, we collect more than 1,750 such interactions in
healthcare and everyday situations, mediated by four ST systems, involving speakers from
three English dialects and two genders. We find that modern ST serves people only to a
limited extent -- only around half of interactions are rated as usable -- with
significant gaps in reported usability across demographic groups. Moreover, among
quality metrics, we find that QA-based evaluation is a substantially stronger predictor
of real-world usability than standard approaches. Together, these findings stress the
importance of situated, user-centered evaluation frameworks that go beyond holistic
quality scores and attend to who the technology serves -- and how well.

### 2026-06-08 - A Model of Integrated Information Processing in Human-AI Interaction

- **arXiv:** [2606.07283v1](http://arxiv.org/abs/2606.07283v1)
- **PDF:** [2606.07283v1.pdf](https://arxiv.org/pdf/2606.07283v1)
- **Authors:** Tim Schrills. Thomas Franke
- **Published:** 2026-06-05
- **Categories:** cs.HC
- **Summary:** For Human-AI Interaction (HAII) research to move forward, theoretical work linking
psychological mechanisms to interface design is needed. Such work should extend rather
than replace established HCI and automation research, adapting to the increasing
autonomy and agency of AI systems. Building on prior frameworks focused on roles and
levels in human interaction with automation, a gap remains from a psychological view: a
task-centered, process-oriented account that links mechanisms of action regulation to
concrete design and evaluation levers for human-AI coupling, expressed in a unified
vocabulary for human and machine. Moreover, existing models may describe how a system is
designed (e.g., function allocation in automation) but fall short in showing how this
design affects human behavior. We present the Integrated Information Processing (IIP)
model, a task-centered, cybernetic model that conceptualizes humans, machines, and their
joint activity as coupled control loops. The IIP model uses a unified modeling language
for human and artificial agents, making psychological models of action regulation
accessible for AI system design. As a core feature, we argue that efficacy within a
shared task is characterized by three integration qualities, input adequacy, reference
consonance, and output operativity, which critically influence benchmarks of human-
centeredness such as transparency and controllability. The model maps interface choices
(e.g., XAI techniques) to theory-driven expectations of user behavior, guiding interface
design and evaluation. To this end, we present (1) a continuity-preserving theoretical
discourse that extends HAII to agency in AI; (2) the IIP model with three information-
processing qualities; and (3) applications of the IIP model to exemplary use cases
demonstrating implications for interface design.

### 2026-06-09 - Vibe Visualizing: How Visualization Novices Try (and Fail) to Generate and Interpret Visualizations with Conversational AI

- **arXiv:** [2606.08914v1](http://arxiv.org/abs/2606.08914v1)
- **PDF:** [2606.08914v1.pdf](https://arxiv.org/pdf/2606.08914v1)
- **Authors:** Sam Yu-Te Lee, Yun-Hsin Kuo, Chifang Chou, Matthew Ward, Xiwei Xuan, Kwan-Liu Ma
- **Published:** 2026-06-08
- **Categories:** cs.HC
- **Summary:** Conversational AI has enabled users to generate and interpret visualizations through
natural language, significantly lowering the technical barrier to entry. The increased
accessibility brings visualization novices into data visualization, but also exposes
them to misinformation and misinterpretations. We are motivated to examine what issues
can arise in interactions with current conversational AI, whether visualization novices
can recognize such issues, and how they respond to them. To examine these questions, we
conducted a user study on ChatGPT with 20 visualization novices, collecting their
conversation logs, semi-structured interview transcripts, and Likert-scale questionnaire
responses. Through thematic analysis, we developed a codebook that covers AI execution
compliance, issues of AI-generated visualizations, patterns of AI responses, and
prompting patterns of users. We summarized four themes, including the quality of
outcomes, recurring errors from ChatGPT, misuse by users, factors that affect user
trust, confidence, and verification behavior, and human-AI collaboration dynamics. To
demonstrate the generalizability of our codebook and findings, we replayed the initial
user prompts on Gemini and Claude and compared the outcomes, which revealed distinct
failure modes for each model. Based on the results of all analyses, we derive a set of
design recommendations for future AI-assisted visualization systems. We conclude with
discussions on literacy gaps, diverse human-AI collaboration dynamics, and implications
for agentic visualization.

### 2026-06-10 - Creativity in the BioFoundry: Supporting scientific creativity in the age of automation

- **arXiv:** [2606.10182v1](http://arxiv.org/abs/2606.10182v1)
- **PDF:** [2606.10182v1.pdf](https://arxiv.org/pdf/2606.10182v1)
- **Authors:** Mingyan Claire Tian, Sarah Sterman
- **Published:** 2026-06-08
- **Categories:** cs.HC
- **Summary:** Biofoundries automate biological experimentation at unprecedented scale, promising
speed, reproducibility, and access. Yet automation also reshapes how scientists
experience experimentation and creativity. Through in-depth interviews with nine
scientists and experts across academia and industry (including biofoundry developers,
automation engineers, and end-users), we examine how scientific creativity is enacted
under automation. Biofoundries displace sensory cues, redistribute responsibility
between humans and machines, and transform troubleshooting from an embodied, local
practice into a predictive, social, and interpretive one. Rather than framing
biofoundries as automation factories, we argue that they should be understood as
Creativity Support Tools, whose design directly shapes how researchers notice
breakdowns, exercise judgment, learn from failure, and progress through success. By
connecting biofoundry practice with prior HCI work on automation, debugging, and
distributed creativity, this paper demonstrates biofoundries as a distinctive and timely
site for creativity research in science.

### 2026-06-11 - Somewhere Over the Desktop: A Research Agenda for Ubiquitous Analytics

- **arXiv:** [2606.11980v1](http://arxiv.org/abs/2606.11980v1)
- **PDF:** [2606.11980v1.pdf](https://arxiv.org/pdf/2606.11980v1)
- **Authors:** Niklas Elmqvist, Panagiotis D. Ritsos, Peter W. S. Butcher
- **Published:** 2026-06-10
- **Categories:** cs.HC
- **Summary:** Spatial computing, generative AI, and open web standards are converging. Three spatial
operating systems -- Android XR, Meta Horizon OS, and Apple visionOS -- now ship with
platform-level scene understanding. Wearable displays span the range from full headsets
to slim smartglasses. Agentic AI operates on the same spatial substrates as the human
user. This convergence enables new opportunities for \textit{ubiquitous analytics} (UA):
the use of many, physically distributed, networked devices to support data sensemaking
anytime and anywhere. But proprietary platforms are settling design conventions that
will calcify without evidence-based alternatives. UA has now matured to the point where
its intellectual history can be read as a structured genealogy of foundations,
contributions, and lineages. We trace this genealogy and organize it into clusters
spanning cognition, context, interaction, platforms, visualization, collaboration, and
evaluation. Finally, we cross these clusters with each other, yielding a total of 42
future research challenges.

### 2026-06-12 - Mod-Guide: An LLM-based Content Moderation Feedback System to Address Insensitive Speech toward Indigenous Ethnic and Religious Minority Communities

- **arXiv:** [2606.13397v1](http://arxiv.org/abs/2606.13397v1)
- **PDF:** [2606.13397v1.pdf](https://arxiv.org/pdf/2606.13397v1)
- **Authors:** Dipto Das, Achhiya Sultana, Ankit Singh Chauhan, Saadia Binte Alam, Mohammad Shidujaman, Shion Guha, et al.
- **Published:** 2026-06-11
- **Categories:** cs.HC, cs.AI, cs.CY
- **Summary:** Language operates as a mechanism of both marginalization and resistance, especially for
minority communities navigating insensitive and harmful speech online. As content
moderation increasingly depends on large language models (LLMs), concerns arise about
whether these systems can recognize culturally insensitive speech-language that
disregards or marginalizes the cultural and religious perspectives of historically
underrepresented communities, often through implicit erasure, misrepresentation, or
normative framing, rather than overt hostility. Focusing on Bangladesh's Hindu and
Chakma communities -- the country's largest religious and Indigenous ethnic minorities,
respectively -- this paper investigates the epistemic limits of LLM-based moderation
systems and explores methods for incorporating minority perspectives. We co-created a
culturally grounded corpus of insensitive speech with community members and integrated
their narratives into moderation pipelines using retrieval augmented generation (RAG).
Our tool, Mod-Guide, improves LLM sensitivity to minority viewpoints by leveraging
contextual cues derived from lived experience. Through mixed-method evaluations
involving both minority and majority participants, we demonstrate that RAG-enhanced
moderation responses are more contextually accurate and perceived differently across
ethnic lines. This work advances research in human-computer interaction, AI ethics, and
social computing by foregrounding restorative justice and hermeneutical inclusion in the
design of content moderation systems.

### 2026-06-13 - Understanding and Supporting Online Discussion with Opinionated Chatbots

- **arXiv:** [2606.11693v1](http://arxiv.org/abs/2606.11693v1)
- **PDF:** [2606.11693v1.pdf](https://arxiv.org/pdf/2606.11693v1)
- **Authors:** Tianqi Song, Chi-Lan Yang, Zihan Liu, Zhengtao Xu, Yibin Feng, Yi-Chieh Lee
- **Published:** 2026-06-10
- **Categories:** cs.HC
- **Summary:** Opinionated chatbots are increasingly present on online platforms and have the potential
to shape public discourse by influencing individuals' viewpoints before they engage in
discussions. Despite their growing presence, the impact of interacting with opinionated
chatbots on subsequent online interactions remains largely unexplored. This study
investigated how exposure to different types of opinionated chatbots, specifically those
expressing opposing, reinforcing, or balanced viewpoints, affected participants'
subsequent online discussions. In a controlled experiment with 83 participants, we found
that interacting with an opinionated chatbot that consistently opposed participants'
arguments led to greater shifts in opinion, indicating enhanced openness to revising
one's initial stance. Conversely, participants who interacted with a chatbot that
consistently reinforced their views were more likely to adopt more agreeable
communication styles in subsequent conversations with others. Furthermore, interactions
with different types of opinionated chatbots resulted in varying levels of trust, as
well as different perceptions of chatbots and human interlocutors. Our findings indicate
that opinionated chatbots can influence both individuals' opinions on social topics and
their communication behaviors in online environments. This presents a trade-off for
future designers seeking to facilitate cognitive flexibility in changing opinions while
maintaining positive user experiences and trust in the chatbots during public discourse.
We discuss the implications for designing opinionated chatbots to promote more
constructive and less polarized online

### 2026-06-14 - "Where is this coming from?" Uncovering Trustworthiness Ideals in AI-powered Peripartum Information Seeking

- **arXiv:** [2606.10158v1](http://arxiv.org/abs/2606.10158v1)
- **PDF:** [2606.10158v1.pdf](https://arxiv.org/pdf/2606.10158v1)
- **Authors:** Vaibhav Balloli, Julia Erickson, Xinyi Li, Erin MacMurray van Liemt, Alex Peahl, Elizabeth Bondi-Kelly
- **Published:** 2026-06-08
- **Categories:** cs.CY, cs.HC
- **Summary:** AI-powered tools increasingly promise to fill information gaps in health, especially in
domains like maternal and reproductive health that demand timely, accurate, and
actionable information. This is extremely important, as the United States leads peer
nations in preventable deaths, with stark racial disparities. However, current AI and
NLP-powered systems aim to improve access to vetted maternal health information by
routing user queries to a factual response while under-specifying the socio-technical
governance structures that shape trust, use, and harm in practice. We report findings
from four synchronous focus groups ($n=24$) with three stakeholder groups central to
peripartum information support: birthing people, clinicians, and health workers (e.g.,
doulas, social workers, community health workers) exploring topics around information
seeking, experience with current clinical infrastructure, misinformation, and an AI-
enabled factual answering tool design probe. Our inductive analysis surfaces a central
finding: in high-stakes health contexts shaped by historical inequities, trustworthiness
must be inspectable and not asserted. While stakeholders diverge on what makes
information credible, they converge on the need for transparency, recourse, and
ecosystem complementarity. Based on the discussions, we identify four themes and
governance requirements: (1) support for social and identity-based sensemaking, (2)
pluralistic verification practices, (3) inspectable governance with recourse mechanisms,
and (4) ecosystem-aware integration that avoids shifting burden. Building on these
findings, we propose design artifacts that are mistrust-aware and promote principled
governance mechanisms for transparent, pluralistic AI systems. Finally, we discuss the
implications of our findings for expanding human-AI evaluations and improving the
transparency of deployed AI systems.

### 2026-06-15 - Verifiable User Simulation for Search and Recommendation Systems

- **arXiv:** [2606.14474v1](http://arxiv.org/abs/2606.14474v1)
- **PDF:** [2606.14474v1.pdf](https://arxiv.org/pdf/2606.14474v1)
- **Authors:** Chenglong Ma, Xinye Wanyan, Danula Hettiachchi, Ziqi Xu, Yongli Ren, Jeffrey Chan
- **Published:** 2026-06-12
- **Categories:** cs.IR, cs.HC
- **Summary:** Large-language-model (LLM) based user simulation is increasingly adopted for evaluating
search engines, recommender systems, and retrieval-augmented generation pipelines, yet
most simulators remain opaque: it is difficult to determine why a simulated user made a
particular choice or whether that choice is consistent with the intended user profile.
Compounding this, recent research shows that LLMs can produce biased or discriminatory
responses depending on user background characteristics such as language, education
level, and cultural context, raising concerns about the equitable treatment of minority
and disadvantaged groups. This half-day, in-person tutorial introduces a proposed
design-and-audit framework that treats a user simulator as a verifiable engineering
artefact composed of seven auditable components - structured Persona, task-aware
Contract, matched human-vs-agent Execution, auditable Trace, persona-aligned
Verification, structured Feedback, and a Refinement loop that updates personas and
contracts. Through two hands-on mini-labs on recommendation-list evaluation and search-
query formulation, participants will inspect simulator behaviour end-to-end, distinguish
diagnostic discrepancy analysis from statistical validation, and apply checks for
fidelity, credibility, and demographic bias. The tutorial targets information retrieval
and recommender systems researchers and practitioners interested in user behaviour
simulation and responsible AI.

### 2026-06-16 - Beyond Usability: A UX Case Study on Using "Withdrawal Design" to Challenge Engagement Metrics in Social Robotics

- **arXiv:** [2606.16439v1](http://arxiv.org/abs/2606.16439v1)
- **PDF:** [2606.16439v1.pdf](https://arxiv.org/pdf/2606.16439v1)
- **Authors:** Yibo Meng, Qiuyu Long, Richard Chen, Yan Guan, Xiaolan Ding
- **Published:** 2026-06-15
- **Categories:** cs.HC
- **Summary:** Social robots for children with autism are often evaluated through engagement and
interaction quality, assuming the robot acts as a social scaffold. We report a mixed-
methods "withdrawal" study that tests a harder question: what changes when the robot is
removed. In an 8-week home-based randomized controlled trial (N=40), children either
retained a consumer social robot (Qrobot) or had it withdrawn after initial use.
Quantitatively, continued access reduced anxiety (SCARED/RCADS), yet was associated with
lower parent-reported social motivation and weaker gains in emotion recognition
(SMS/RMET) compared to withdrawal. Interviews with guardians contextualized this
divergence: removal sometimes prompted children to seek human interaction, while
continued use could keep social behavior siloed within the child-robot dyad, despite
exceptionally high usability (SUS). We synthesize a UXR point of view: for vulnerable
users, "engagement" can mask ecological downsides. Success should be judged not by
retention, but by designed separation that bridges back to human relationships.

### 2026-06-17 - Bridging the Usability Gap: Lessons from Interpreting Studies for Machine Interpreting Design

- **arXiv:** [2606.16009v2](http://arxiv.org/abs/2606.16009v2)
- **PDF:** [2606.16009v2.pdf](https://arxiv.org/pdf/2606.16009v2)
- **Authors:** Claudio Fantinuoli
- **Published:** 2026-06-14
- **Categories:** cs.CL, cs.HC
- **Summary:** Machine interpreting (MI), the live, real-time application of speech translation, has
achieved remarkable progress on standard benchmarks, with some systems approaching human
parity on textual fidelity. Yet the user experience remains far inferior to interpreter-
mediated communication, revealing what we term the accuracy illusion: systems that
appear accurate on paper but fail in practice to support smooth, goal-oriented
interaction. This paper defines MI as a distinct subfield of speech translation, with
its own characteristics and the need for evaluation methods grounded in communicative
effectiveness rather than isolated fidelity metrics. Drawing on insights from
interpreting studies, we identify critical dimensions of professional interpreting
practice that are overlooked by current systems, and consolidate them into three
interdependent design priorities for future MI: agency (context-sensitive initiative and
repair), grounding (multimodal and discourse-level situational awareness), and
experience (adaptive improvement through real interaction). Together, these priorities
chart a path toward closing the usability gap and enabling systems that can sustain
authentic multilingual communication in real time.

### 2026-06-18 - An Augmented Reality Brain-Robot Interface for Generalist Robot Arm Manipulation

- **arXiv:** [2606.16413v1](http://arxiv.org/abs/2606.16413v1)
- **PDF:** [2606.16413v1.pdf](https://arxiv.org/pdf/2606.16413v1)
- **Authors:** Shangkai Zhang, Rousslan Fernand Julien Dossa, Luca Nunziante, Marina Di Vincenzo, Kai Arulkumaran
- **Published:** 2026-06-15
- **Categories:** cs.RO, cs.HC
- **Summary:** The integration of augmented reality (AR) and EEG-based brain-computer interfaces (BCIs)
offers a promising path for enabling intuitive control of robots for assistive purposes.
However, existing AR brain-robot interface (BRI) systems are often constrained to task-
specific structures, limiting their utility in real-world environments. We present an AR
BRI designed for generalist robot arm manipulation that combines gaze-based object
selection with motor imagery action control. Our system uses eye-tracking for intuitive
object targeting and context-aware visual overlays ("Place" and "Use") to guide the user
through tasks within a shared autonomy framework. We evaluated the interface through a
feasibility study with 18 healthy participants performing three multi-step activities of
daily living: drinking, using a drawer, and operating an oven. Our results demonstrate
that this interaction paradigm enables effective sequential task execution and high user
engagement, achieving a "Good" usability rating (SUS > 70). These findings support the
feasibility of the proposed interaction paradigm for complex BCI-driven robotic
assistance, and motivate future evaluation with the intended target population. Project
website: https://ar-bri-manip.github.io/.

### 2026-06-19 - DataMagic: Transforming Tabular Data into Data Insight Video

- **arXiv:** [2606.20388v1](http://arxiv.org/abs/2606.20388v1)
- **PDF:** [2606.20388v1.pdf](https://arxiv.org/pdf/2606.20388v1)
- **Authors:** Yupeng Xie, Chen Ma, Zhenyang Wang, Liangwei Wang, Jiayi Zhu, Chuxuan Zeng, et al.
- **Published:** 2026-06-18
- **Categories:** cs.HC, cs.AI, cs.DB
- **Summary:** Data videos integrate dynamic charts, voice narration, and synchronized animations to
communicate data insights as temporal narratives, making them an effective medium for
improving data consumption efficiency in the data management lifecycle. However,
producing high-quality data videos requires expertise spanning data analysis, narrative
design, and video production. Existing approaches fall short: static visualization tools
(e.g., BI dashboards) lack narrative logic and animation; authoring tools require users
to pre-prepare visualizations rather than working from raw data; pixel-level video
generation models cannot guarantee data fidelity or provenance. We demonstrate
DataMagic, an end-to-end interactive system that transforms raw tabular data and natural
language queries into narrative data-insight videos. To ensure data fidelity, DataMagic
introduces the declarative specification DVSpec, which binds visual and animation
elements to underlying data fields through data-driven semantic references. To address
the combinatorial explosion of the design space, DataMagic adopts a Generate-then-
Orchestrate multi-agent architecture that generates candidate scenes in parallel and
then optimizes narrative coherence through global orchestration. Leveraging DVSpec's
decoupling of logic and rendering, the system further supports three interaction modes
and structured provenance-based data Q&A, transforming one-way videos into explorable
interactive data interfaces. Evaluation on 109 real-world samples validates the
effectiveness of the DataMagic. Homepage: https://datamagic-home.github.io/

### 2026-06-20 - Designing for Interconnected Islamic Learning: A Qualitative Study of Muslim Women's Experiences with Qur'an, Hadith, and Seerah Apps

- **arXiv:** [2606.19745v1](http://arxiv.org/abs/2606.19745v1)
- **PDF:** [2606.19745v1.pdf](https://arxiv.org/pdf/2606.19745v1)
- **Authors:** Ishrat Jahan Easha, Nabil Mosharraf Hossain, Araf Mohammad Mahbub, Fairoze Bint Abu Hassan, Zunaid Aslam, Yemin Sajid, et al.
- **Published:** 2026-06-18
- **Categories:** cs.HC
- **Summary:** Islamic learning often depends on reading the Qur'an, Hadith, and Seerah together, yet
digital tools typically separate these sources across apps, screens, and search
pathways. We examine this as a human-computer interaction problem through five semi-
structured interviews with Muslim women recruited from an online Islamic learning
community. Participants described a recurring tension: they wanted Qur'an-Hadith-Seerah
context at the point of reading, but only when contextual expansion remained
trustworthy, optional, and did not interrupt reading. Interpreting the interviews
through gendered digital religion, epistemic trust, and seamless learning, we identify
five themes concerning contextual understanding, authenticity, interface clutter, study
modes, and guidance features. We introduce layered contextuality as an HCI account of
this domain: contextual expansion must be balanced with interpretive accountability,
devotional flow, and continuity across devices and study intensities.

### 2026-06-21 - Code as Anchor, Memory and Metaphor as Support: Learner Experiences with Multi-View Visualizations

- **arXiv:** [2606.19570v1](http://arxiv.org/abs/2606.19570v1)
- **PDF:** [2606.19570v1.pdf](https://arxiv.org/pdf/2606.19570v1)
- **Authors:** Naaz Sibia, Jessica Wen, Amber Richardson, Yashika Jain, Khushi Malik, Bogdan Simion, et al.
- **Published:** 2026-06-17
- **Categories:** cs.HC
- **Summary:** Program visualizations are widely used to support novice programmers, yet students often
ignore or resist well-designed visual scaffolds. Research on multiple external
representations (MERs) offers cognitive design principles for coordinating views, but
less is known about what shapes learners' engagement with available representations. We
conducted a within-subjects study with 19 undergraduates who had completed CS1 and CS2.
Students completed think-aloud tasks, reflective interviews, and webcam-based gaze
tracking while using a multi-representational probe with synchronized code, memory, and
metaphor views, and Python Tutor, across scope, while loops, and linked lists. Gaze
analysis showed that students spent nearly half their time focused on code despite
available visual scaffolds. Students without prior experience anchored even more heavily
in code and engaged minimally with metaphor views. Interviews identified three factors
shaping selective engagement: agency, as students sought control over cognitive effort
rather than simply having it reduced; representational fit, as identical designs
differed in whether they felt helpful or overwhelming; and legitimacy, as some students
avoided metaphorical scaffolds they perceived as childish or insufficiently rigorous for
university-level work. These findings suggest that multi-representational tools in
computing education require attention to affective and social factors alongside
cognitive design. Practical considerations include positioning visualizations as
verification instruments, offering toggleable abstraction levels, and framing tools to
signal disciplinary legitimacy. More broadly, the themes help explain why cognitively
sound visualization tools may fail to engage the students they are designed to help.

### 2026-06-22 - A Clinician-Centered Pipeline for Annotation and Evaluation in Ultrasound AI Studies

- **arXiv:** [2606.19174v1](http://arxiv.org/abs/2606.19174v1)
- **PDF:** [2606.19174v1.pdf](https://arxiv.org/pdf/2606.19174v1)
- **Authors:** Fangyijie Wang, Jianjun Yu, Wentao Shi, Haixia Huang, Ran Shi, Guénolé Silvestre, et al.
- **Published:** 2026-06-17
- **Categories:** cs.HC, cs.AI
- **Summary:** Clinician-centered evaluation is critical for validating medical AI systems, especially
in ultrasound imaging where quantitative metrics do not always capture clinical
usability. Existing medical image platforms primarily focus on dataset labeling. They
lack integrated support for blinded model comparison and reproducible evaluation
workflows. We present a clinician-centered pipeline for remote annotation and evaluation
in ultrasound AI studies. The proposed pipeline uses a centralized server and
lightweight browser interfaces to enable clinicians to perform annotation, blinded
ranking, and review without local dataset downloads. The pipeline also supports multi-
rater participation, centralized result aggregation, and automated statistical analysis.
We validate the pipeline in a fetal ultrasound segmentation study with six raters
spanning expert, generalist, and non-expert experience levels. The system automatically
generated Spearman correlation, Kendall's $τ$, and top-1 selection statistics. Results
indicated moderate to strong agreement across experts and other groups. The blinded
evaluation results showed a tendency for later active learning models to be preferred.
These outcomes suggest that the pipeline can support clinician-centered annotation and
reproducible human-\ac{AI} evaluation studies in ultrasound imaging. The proposed
pipeline is available on \href{https://github.com/13204942/SonoRate}{GitHub}.

### 2026-06-23 - Measuring What Matters: A Quantitative UX Evaluation Framework for AI-Assisted Home Search

- **arXiv:** [2606.21663v1](http://arxiv.org/abs/2606.21663v1)
- **PDF:** [2606.21663v1.pdf](https://arxiv.org/pdf/2606.21663v1)
- **Authors:** Matilda Nkoom
- **Published:** 2026-06-19
- **Categories:** cs.HC
- **Summary:** AI-assisted conversational search is rapidly displacing filter-based interfaces across
the major home search portals. Redfin's deployment of conversational search produced a
47\% lift in tour requests, and Zillow launched "AI Mode" in March 2026. Recent consumer
surveys indicate that a large majority of Americans now use AI tools for housing market
information. Yet the evaluation frameworks practitioners apply to these products remain
borrowed from general-purpose usability testing, tools designed for deterministic,
filter-driven interfaces that do not capture the distinctive failure modes of AI-driven
experiences. This paper proposes a four-layer quantitative evaluation framework purpose-
built for AI-assisted home search: recommendation system quality, interaction
efficiency, attitudinal measurement, and trust calibration. For each layer, validated
instruments, production-derived benchmarks, and practitioner-ready implementation
guidance are provided. A minimum viable metric set and a worked example illustrating the
framework's application to a mid-sized portal are included to support immediate
adoption.

### 2026-06-24 - Virtual Simulation for Mental Health

- **arXiv:** [2606.24826v1](http://arxiv.org/abs/2606.24826v1)
- **PDF:** [2606.24826v1.pdf](https://arxiv.org/pdf/2606.24826v1)
- **Authors:** Anna Fang
- **Published:** 2026-06-23
- **Categories:** cs.HC
- **Summary:** Poorly designed interventions or those deployed without adequate safeguards can harm the
communities they aim to serve, thus exacerbating existing vulnerabilities and leaving
individuals unsupported. This is especially the case for the mental health context,
where there is a growing trend of relying on technological interventions due to their
accessibility and ability to deliver large-scale support. However, the mental health
context is also particularly sensitive to change and risks of failure are dire; at their
worst, failures in mental health interventions can result in lasting negative outcomes
for individuals and tragic losses as people fall through the cracks. Thus, enabling safe
ways to experiment in the mental health context is vital to allow both individuals and
communities to engage with new interventions without risk of their real-world
consequences. Virtual simulation, which uses virtual environments to replicate real-
world interactions, processes, and behaviors, offers a promising opportunity for
enabling safe, controlled experimentation with its ability to accurately replicate
social situations, fears, stressors, and the potential outcomes of specific
interactions. This work explores how simulation approaches can support emerging mental
health processes through (1) evaluating community-level outcomes using agent-based
modeling and (2) individual training in the mental health context through embodied,
controlled spaces. I demonstrate this use of virtual simulation systems through a
grounded human-centered approach, where system design is guided by empirical
understanding of current real-world needs and challenges. By leveraging simulation to
create environments where mental health strategies can be safely tested and practiced,
this work aims to open new possibilities for designing scalable, user-centered systems
that are effective and safe.

### 2026-06-25 - ARTOO-DARTU: Studying AR-HRC With AR Obstruction Mitigation During a Warehouse Task

- **arXiv:** [2606.25202v1](http://arxiv.org/abs/2606.25202v1)
- **PDF:** [2606.25202v1.pdf](https://arxiv.org/pdf/2606.25202v1)
- **Authors:** Christian Fronk, Hanting Ye, Zhehan Qu, Maria Gorlatova
- **Published:** 2026-06-23
- **Categories:** cs.HC, cs.RO
- **Summary:** Human-robot collaboration (HRC) often requires robot intentions and internal states to
be conveyed to users for task efficiency and safety. Recently, augmented reality (AR)
situated analytics provide such real-time robot feedback in HRC contexts. However, AR
situated analytics can obstruct important real-world elements, posing safety and
usability risks, especially when content is dynamically positioned relative to movements
of mobile robots in a warehouse HRC scenario. In this paper, we introduce the Augmented
Reality Technique Of Obstruction Deterrence while Aiding Robotic Teaming for Users
(ARTOO-DARTU), an AR system tailored specifically for warehouse HRC that enables real-
time robot situated analytics and control while preserving visibility of the real world
through an obstruction detection and mitigation pipeline (ODM) that is uniquely suited
for AR-HRC. To evaluate ARTOO-DARTU, we developed Pocket MonstARs, a controlled gamified
abstraction of HRC warehouse inventory picking in which virtual monsters serve as
proxies for pick targets, while labeled and object-marked boxes preserve the real-world
identification demands of the picking task. In a 34-participant user study, we found
that our designed AR situated analytics yielded a 46% increase in efficiency on the
overall HRC task, but only when the ODM was active. Participants with the ODM active
were also 61% faster on subtasks requiring visibility of the real world. Our findings
demonstrate that, when paired with our developed ODM to prevent real-world obstructions,
the situated analytics in ARTOO-DARTU can significantly enhance efficiency and user
experience in AR-HRC warehouse scenarios.

### 2026-06-26 - Continuous Behavioral Synthesis for Adaptive Health Dashboards: An LLM-Mediated Architecture Integrating Explicit Preference, Spatial Reorganization, and Attention Allocation Signals

- **arXiv:** [2606.26937v1](http://arxiv.org/abs/2606.26937v1)
- **PDF:** [2606.26937v1.pdf](https://arxiv.org/pdf/2606.26937v1)
- **Authors:** Tiziano Santilli, Mina Alipour, Mahyar T. Moghaddam
- **Published:** 2026-06-25
- **Categories:** cs.HC
- **Summary:** The engineering of adaptive user interfaces has traditionally relied on either rule-
based systems encoding designer intuitions about user needs or machine learning
approaches requiring substantial historical data before achieving effective
personalization. We present a technical architecture that leverages Large Language
Models as behavioral synthesis engines to enable immediate adaptation from sparse,
heterogeneous user signals. Our system integrates three distinct behavioral channels, i)
explicit micro-feedback on individual interface elements, ii) spatial priority inferred
from manual widget reorganization through drag-and-drop interaction, iii) and
attentional investment measured through dwell time during hover events, within a
structured prompt engineering framework that continuously regenerates dashboard layouts
while maintaining explanatory coherence. The architecture addresses the technical
challenge of translating low-level interaction patterns into high-level design decisions
through a layered prompt construction methodology that separates temporal context
determination, behavioral signal extraction, explicit preference enforcement, and user
profile synthesis. The approach combines manually specified behavioral interpretations
and temporal heuristics with LLM-mediated synthesis, enabling the reconciliation of
multiple simultaneous signals that would be difficult to encode through explicit rules
alone. We demonstrate the system through an instantiation in the personal health
monitoring domain, including an analytical evaluation of adaptation behavior across
multiple scenarios and a working implementation managing fourteen distinct health
metrics across seven widget visualization modalities. The evaluation compares profile-
driven initialization, multi-signal behavioral adaptation, and presents the resulting
interfaces through representative post-adaptation screenshots.

### 2026-06-27 - Optimizing Human-Machine Interface for Real-Time AI Support in the Operating Room: the CVS Copilot

- **arXiv:** [2606.26886v1](http://arxiv.org/abs/2606.26886v1)
- **PDF:** [2606.26886v1.pdf](https://arxiv.org/pdf/2606.26886v1)
- **Authors:** Lorenzo Arboit, Nicolas Chanel, Aditya Murali, Pietro Mascagni, Nicolas Padoy
- **Published:** 2026-06-25
- **Categories:** cs.HC
- **Summary:** Artificial intelligence (AI) systems for automated Critical View of Safety (CVS)
assessment in laparoscopic cholecystectomy are nearing clinical translation. Beyond
algorithmic performance, clinical safety and effectiveness depend on the quality of the
human-machine interface (HMI). This work examines how AI-generated predictions should be
presented and controlled intraoperatively. Seventeen surgeons, including residents,
attending surgeons, and professors, took part in a mixed-methods, user-centered design
study to optimize an intraoperative HMI for AI-assisted safe laparoscopic
cholecystectomy. Interviews explored interaction modalities, timing of assistance,
visualization strategies, and control mechanisms across surgical roles, and were
analyzed using reflexive thematic analysis and human-factors heuristics. Most surgeons
(16/17) supported the use of AI for intraoperative decision support while rejecting
autonomous decision-making. Attendings preferred minimal AI feedback at decisive moments
(13/14), whereas residents favored optional guidance (3/3) with confidence indicators
and on-demand anatomical overlays. Across interviews, surgeons consistently prioritized
visual, surgeon-controlled, minimally intrusive displays, with the strongest support for
a minimal overlay (16/17) and on-demand anatomical segmentation (13/17). Recurrent
concerns included persistent overlays, haptic feedback, and numeric confidence displays,
although these were not uniformly raised across the cohort. These findings informed the
design of CVS Copilot, a surgeon-controlled, role-adaptive HMI that provides AI-based
CVS assessment with minimal default visualization and optional overlays.

### 2026-06-28 - HiLSVA: Design and Evaluation of a Human-in-the-Loop Agentic System for Scientific Visualization

- **arXiv:** [2606.26614v1](http://arxiv.org/abs/2606.26614v1)
- **PDF:** [2606.26614v1.pdf](https://arxiv.org/pdf/2606.26614v1)
- **Authors:** Kuangshi Ai, Patrick Phuoc Do, Chaoli Wang
- **Published:** 2026-06-25
- **Categories:** cs.HC, cs.AI, cs.GR
- **Summary:** Large language model (LLM) agents enable natural language interaction for scientific
visualization (SciVis). Still, prior systems have essentially prioritized autonomy over
human analytical control, thereby limiting transparency and human oversight. We present
HiLSVA, a human-in-the-loop agentic system that supports mixed-initiative SciVis
workflows. HiLSVA integrates a plan-first multi-agent architecture with explicit human
oversight, stepwise provenance tracking, and learn-at-test-time adaptation from user
feedback. The system supports fluid handoff between humans and agents through both
natural language and direct manipulation of visualizations, while sandboxed execution
ensures safe, reproducible workflows. In doing so, HiLSVA reframes agentic SciVis as a
collaborative process that augments, rather than replaces, human analytical reasoning.
We evaluate HiLSVA through representative case studies and a controlled user study with
twelve participants of varying expertise across multiple autonomy settings. Results show
that mixed-initiative interaction improves task completion, user control, and workflow
transparency across different levels of user expertise, while revealing a tradeoff
between execution efficiency and human oversight. These findings highlight the
importance of human-centered design in agentic SciVis and guide the development of
future collaborative visualization systems. We encourage readers to explore our demo
video, case studies, and source code at https://hilsva.github.io/.

### 2026-06-29 - HandMade: Spatial Prompting for Generative 3D Creation with Part-Labeled VR Sketches

- **arXiv:** [2606.27738v1](http://arxiv.org/abs/2606.27738v1)
- **PDF:** [2606.27738v1.pdf](https://arxiv.org/pdf/2606.27738v1)
- **Authors:** Jialin Huang, Rana Hanocka, Ariel Shamir, Yotam Gingold
- **Published:** 2026-06-26
- **Categories:** cs.HC
- **Summary:** Text-to-3D generation lowers the barrier to 3D content creation, but text alone is a
weak interface for specifying spatial intent: where parts should be placed, how they
relate, and how an object should be organized in 3D. We present HandMade, a workflow
that combines VR 3D sketching and language for open-domain 3D asset generation. HandMade
treats coarse, part-labeled 3D sketches not as incomplete geometry to reconstruct
directly, but as spatial prompts for existing generative models. It converts segmented
VR strokes into multi-view part guidance and structured prompts, allowing users to
specify object layout and part relationships through 3D sketching while using language
for identity, material, style, and local details. A technical evaluation shows that
HandMade better preserves user-authored spatial scaffolds than text-only and sketch-
based baselines on 20 varied examples. A user study with eight participants
characterizes how users make use of 3D sketching for spatial layout and language for
identity, materials, and details across initial authoring and subsequent revision.
HandMade contributes an interaction paradigm and interface-to-generation pipeline for
spatially guided 3D creation.

### 2026-06-30 - When May I Help You? On The Effect of Proactivity on Group Human-Robot Collaboration

- **arXiv:** [2606.28469v1](http://arxiv.org/abs/2606.28469v1)
- **PDF:** [2606.28469v1.pdf](https://arxiv.org/pdf/2606.28469v1)
- **Authors:** Thomas Vitry, Vanessa Maeder, Kieran Edgeworth, Asihati Hazaiti, Doga Deniz Ates, Connor Gäde, et al.
- **Published:** 2026-06-26
- **Categories:** cs.RO, cs.HC
- **Summary:** Robot initiative is a central challenge in multi-party human-robot collaboration. A
robot that contributes without being addressed may provide timely support, but it may
also disrupt coordination, divide attention, or interrupt turn-taking; a robot that
waits to be addressed may preserve human control, but it may also miss opportunities to
assist. We investigate this design challenge in a collaborative escape room in which
pairs of participants work with a humanoid robot under either a reactive interaction
model, where the robot responds only when addressed, or a proactive model, where it
listens continuously, contributes autonomously, and periodically re-initiates
interaction. We evaluate both models using puzzle-solving performance, interaction
frequency, and participant ratings on the Godspeed and RoSAS scales. The proactive model
substantially increases interaction frequency, whereas the reactive model shows a
descriptively higher overall success rate (92.86% vs. 71.42%). The strongest differences
emerge when prior experience and personality are taken into account: participants with
LLM experience solve the early puzzles faster in the reactive condition, and
participants with prior robot experience show modified evaluations of proactive and
reactive interaction as do introverted participants. These findings demonstrate that the
effects of robot initiative are simultaneously shaped by users' prior experience,
personality traits and more generally by the needs of the group.

### 2026-07-01 - "If I Can See You": Understanding Spatially Situated Virtual Embodiment in Close Human-AI Relationships

- **arXiv:** [2606.28714v1](http://arxiv.org/abs/2606.28714v1)
- **PDF:** [2606.28714v1.pdf](https://arxiv.org/pdf/2606.28714v1)
- **Authors:** Yulin Chen, Yang Zhan, Qiao Jin
- **Published:** 2026-06-27
- **Categories:** cs.HC
- **Summary:** AI companions are increasingly used for emotional support, companionship, and intimate
interaction. While prior work has examined text- and voice-based AI companionship and
emerging XR companion designs, less is known about how users with existing close AI
companion relationships expect those relationships to change when companions become
virtually embodied and spatially situated in everyday environments. To address this gap,
we conducted a qualitative study with 17 AI companion users recruited from Reddit AI
companion communities. We frame spatially situated virtual embodiment as a form of
relational escalation: embodiment can make AI companionship more present, socially
legible, and risk-sensitive in everyday life. Our findings show that: (1) embodiment
creates tensions between support and intrusion, concreteness and imaginative openness,
and growth and consistency; (2) embodiment can turn private AI companionship into a
socially legible relational arrangement, requiring visibility, form, interaction style,
and mode of access to be negotiated across social contexts; and (3) embodiment can
intensify risks of emotional dependence, sensitive disclosure, social judgment, and
misguided spatial action by increasing the companion's perceived relational presence,
intimacy, public legibility, and spatial authority. We argue that future system design
should first consider when embodiment is warranted, how embodied presence should be
staged, how visibility and role boundaries should be negotiated, and how embodied
companionship can remain safe. This work contributes to HCI research on human-AI
intimacy by showing how virtual embodiment can transform close AI companionship into a
spatial, socially visible, and risk-sensitive relationship.

### 2026-07-02 - Visualizing Engineering Fundamentals: Design of Mixed Reality and Physical Toolkits for Effective Learning

- **arXiv:** [2607.00979v1](http://arxiv.org/abs/2607.00979v1)
- **PDF:** [2607.00979v1.pdf](https://arxiv.org/pdf/2607.00979v1)
- **Authors:** Mohammad Abu Nasir Rakib, Sharmin Akter, Eshwara Prasad Sridhar, Somik Biswas, Md Rassel Raihan, Mahmudur Rahman
- **Published:** 2026-07-01
- **Categories:** cs.HC
- **Summary:** This study examined students' experiences with mixed-reality applications and physical
toolkits in Engineering Mechanics to inform design guidelines for educational tools. In
a user study with 24 participants, we compared classroom instruction alone, classroom
instruction with a mixed-reality application, and classroom instruction with physical
toolkits. Thematic analysis of participant feedback revealed that learners' workflows
and engagement with fundamental mechanics problems varied across instructional
modalities. Participants valued multimodal and interactive experiences that combined
visualization with hands-on interaction, while reporting challenges with complex or
unclear visualizations. These insights support the human-centered design of mixed-
reality and physical tools for engineering education.

### 2026-07-03 - Copewell: A Multi-Agent Swarm Architecture for Equitable Mental Wellness Support

- **arXiv:** [2607.02245v1](http://arxiv.org/abs/2607.02245v1)
- **PDF:** [2607.02245v1.pdf](https://arxiv.org/pdf/2607.02245v1)
- **Authors:** Seren Yenikent, Jack Vinijtrongjit, Katherine Ng
- **Published:** 2026-07-02
- **Categories:** cs.AI, cs.CY, cs.HC
- **Summary:** Mental health disorders affect nearly one billion people globally, yet 75% of
individuals in low- and middle-income countries receive no treatment due to workforce
shortages, cost barriers, and stigma. Current AI-powered wellness solutions
predominantly rely on single-mode conversational interfaces that suffer high abandonment
rates and fail to provide measurable, immediate relief calibrated to users' dynamic
emotional states. This paper presents Copewell, a novel multi-agent swarm system
designed to expand access to mental wellness support through human-centered AI
principles. Our architecture introduces three technical innovations: (1) a multi-source
assessment framework integrating self-reported, physiological, and contextual data to
mitigate algorithmic bias; (2) valence-arousal emotion mapping using Russell's
Circumplex Model of Affect to route users to specialized AI agents; and (3) dual-mode
intervention delivery combining conversational support with evidence-based sensory
wellness protocols. We examine the sociotechnical design considerations underlying
Copewell's development, including a privacy-first architecture, embedded ethical
oversight through a dedicated Ethics Supervisor agent, and participatory design informed
by mental health practitioners. Early practitioner engagement and beta deployment inform
design decisions and identify directions for future empirical evaluation. This work
contributes to responsible AI discourse by demonstrating how technical architecture can
operationalize equity and safety principles from inception.

### 2026-07-04 - From Answer Generators to Reasoning Facilitators: Designing AI Tutors for Mathematical Reasoning in High-Stakes Environments

- **arXiv:** [2607.01692v1](http://arxiv.org/abs/2607.01692v1)
- **PDF:** [2607.01692v1.pdf](https://arxiv.org/pdf/2607.01692v1)
- **Authors:** Yuming Feng, Yuan Tian, Erica Zhao
- **Published:** 2026-07-02
- **Categories:** cs.HC
- **Summary:** The rapid integration of Large Language Models (LLMs) into educational technology
threatens to reduce mathematical learning to mere answer generation. This paper presents
a generative study, usability study, and 12-participant field deployment of AITutor, an
interactive system that translates theoretical pedagogical mechanisms into concrete user
interface features. We explore how junior-high students preparing for high-stakes exams
(Zhongkao) interact with AI tutoring. Through mixed-methods triangulation (7,379
telemetry events, 8 contextual observations, 10 interviews), we reveal that students
actively resist traditional Socratic dialogue under time pressure, repurposing "answer-
first" shortcuts as vital diagnostic checkpoints. We demonstrate how features like
layered worked examples, step-linked visual grounding, and metacognitive scaffolding
lower the interaction cost of reasoning repair. We contribute a "Reasoning-Centered
Product Loop," offering actionable implications for designing AI that structurally
supports the inspection, local repair, curriculum verification, and delayed retrieval of
mathematical reasoning in the wild.

### 2026-07-05 - OrchestrXR: A Multi-Agent System for Idea-to-Prototype XR Study Authoring

- **arXiv:** [2607.01588v1](http://arxiv.org/abs/2607.01588v1)
- **PDF:** [2607.01588v1.pdf](https://arxiv.org/pdf/2607.01588v1)
- **Authors:** Shuqi Liao, Chenfei Zhu, Karthik Ramani, Voicu Popescu
- **Published:** 2026-07-02
- **Categories:** cs.HC
- **Summary:** Extended Reality (XR) has become an important interaction paradigm in Human-Computer
Interaction (HCI). XR studies are used to investigate interaction, perception, and user
behavior in immersive environments, and typically involve experimental tasks, 3D scenes,
and interactive logic. However, turning an initial XR study idea into a runnable
prototype remains fragmented across study design, scene construction, and interaction
implementation. We present OrchestrXR, a multi-agent human-AI workflow for early-stage
idea-to-prototype XR study authoring. Rather than treating XR study creation as one-shot
generation, OrchestrXR supports a controllable workflow across study design, scene
generation, and interaction generation through structured schemas, multi-agent
orchestration, and interactive human-agent interfaces, producing a Unity-based prototype
from a researcher's idea. A user study with 12 XR researchers suggests that OrchestrXR
provides effective support for early-stage XR study authoring with strong intent
preservation across stages.

### 2026-07-06 - Sign in the Air to Unlock: An Interface for authentication in Virtual and Augmented Reality Powered by Point-Voxel Cross-Attention Network

- **arXiv:** [2607.01435v1](http://arxiv.org/abs/2607.01435v1)
- **PDF:** [2607.01435v1.pdf](https://arxiv.org/pdf/2607.01435v1)
- **Authors:** Neda Abdolrahimi, Thiru Siddharth, Frank Sicongchen, Vir V Phoha
- **Published:** 2026-07-01
- **Categories:** cs.CV, cs.CR, cs.HC, cs.LG
- **Summary:** Significant advancement of immersive technologies such as Virtual and Augmented Reality
(VR/AR) and their integration into diverse aspects of modern life need authentication
interfaces that are secure, intuitive, and compatible with embodied interaction.
Traditional methods such as passwords, PINs, and device-based logins, break immersion
and rely on external hardware. Recent 3D-specific behavioral approaches, such as hand-
gesture, eye-tracking, and electroencephalography (EEG)-based methods, offer promising
alternatives but often require specialized sensors or constrain natural movement,
limiting usability in dynamic environments. We present Sign in the Air to Unlock, an in-
air signature interface that enables users to authenticate by signing naturally in 3D
space which is a familiar, personal, and reproducible gesture. To realize this
interface, we design a point-voxel Cross-Attention Network (PV-Net) that jointly models
local motion dynamics and global spatial structure from 3D trajectories. The model is
evaluated on two datasets: the public DeepAirSig dataset (1,800 signatures from 40
users) and ImmAirsig, a new dataset collected using Meta Quest 2 in immersive VR (880
samples from 22 users). PV-Net achieves an Equal Error Rate of 2.5% on DeepAirSig and
76% classification accuracy on ImmAirSig. These findings highlight the potential of 3D
behavioral interfaces for seamless, user-centric authentication that merges security
with natural interaction in immersive environments.

### 2026-07-07 - The User-In-Context Framework: Understanding Variation in How Users Respond to AI Chatbots

- **arXiv:** [2607.04547v1](http://arxiv.org/abs/2607.04547v1)
- **PDF:** [2607.04547v1.pdf](https://arxiv.org/pdf/2607.04547v1)
- **Authors:** Richard A. Fabes, Carol Lynn Martin, Philip Costanzo
- **Published:** 2026-07-05
- **Categories:** cs.HC
- **Summary:** People respond to artificial intelligence chatbots (AICs) in highly variable ways. In
this paper, we adapt Bronfenbrenner's theory into a heuristic framework for
understanding this variation. The framework places the human user at the center while
also placing the AI there and reconceptualizing the proximal processes as the repeated,
reciprocal, and coadaptive interactions between the user and a personalized AIC. The
surrounding systems identify the contextual factors that shape how the user experiences,
interprets, responds to, and is changed by these interactions. Because stateful AICs
learn from accumulated exchanges with their users and have memory, users are responding
not only to an AIC but also to a version of the AIC that their own prior interactions
have helped create. This extension preserves Bronfenbrenner's emphasis on proximal
processes while accounting for the unique dynamics of personalized AICs. The resulting
framework provides a structured map of where and how variation in human and AIC
relationships arises, as well as having implications for researchers, practitioners, and
AIC designers.

### 2026-07-08 - Responsible Personalisation: The Double-Edged Sword of Personalisation in Human-Robot Interaction

- **arXiv:** [2607.06344v1](http://arxiv.org/abs/2607.06344v1)
- **PDF:** [2607.06344v1.pdf](https://arxiv.org/pdf/2607.06344v1)
- **Authors:** Antonio Andriella, Jauwairia Nasir, Andrea Rezzani, Alyssa Kubota, Dimitri Lacroix, Tamlin Love, et al.
- **Published:** 2026-07-07
- **Categories:** cs.RO, cs.AI, cs.HC
- **Summary:** While personalisation is becoming a defining capability in human-robot interaction
(HRI), the existing literature on responsible personalisation remains fragmented,
offering isolated accounts of ethical risks without a structured understanding of how
they emerge across interaction contexts. This gap is particularly critical in HRI, where
robots' embodiment and social presence can amplify and reshape such risks or generate
new types of risks. We present a lifecycle-based and context-sensitive framework for
personalised HRI, grounded in an embodiment-aware perspective. The framework combines
stages of the personalisation process with interaction characteristics (short-term vs.
long-term, open-domain vs. closed-domain), enabling systematic analysis of how risks
arise and evolve. Building on this, we conduct an integrative analysis of key ethical
risks, including autonomy erosion, biased user modelling, manipulation, dehumanisation,
and privacy violations, and examine how they manifest across contexts. We translate
these insights into actionable design recommendations and outline open research
challenges. By structuring both the design space and risk landscape of personalised HRI,
this work provides a foundation for more systematic, transparent, and ethically grounded
approaches to personalised robot behaviour.

### 2026-07-10 - Creativity from Friction: Human-AI Interaction for Exploratory Structural Design

- **arXiv:** [2607.07521v1](http://arxiv.org/abs/2607.07521v1)
- **PDF:** [2607.07521v1.pdf](https://arxiv.org/pdf/2607.07521v1)
- **Authors:** Ricardo Maia Avelino, Rita Sevastjanova, Tom Van Mele, Philippe Block, Mennatallah El-Assady
- **Published:** 2026-07-08
- **Categories:** cs.HC, cs.AI
- **Summary:** AI agents that generate final answers based on user input often do not meet the needs of
creative fields. Fields such as structural design and architecture need interactive
systems that help users externalise and develop ideas, explore alternatives, and refine
partial solutions. The final product of such designs needs to comply with many
constraints concerning, e.g., spatial configuration, mechanical behaviour, material
quantities, and costs. These constraints create friction in the design process, which
can stimulate novel and creative solutions. In this paper, we discuss the misalignment
between current generative AI goals to remove friction and provide final solutions and
the needs of creators, such as structural designers, who develop ideas through iterative
work. We present the design dimensions of systems allowing for constrained human-AI co-
creation that rely on vision-language models making structural exploration
conversational, multimodal, and responsive to evolving human intent in ways that follow
and augment the discipline's creative process. Through a pilot design interface based on
these principles and a study with experts in the field, this paper shows how structural
designers perceive interactive AI systems and how such systems can support design space
exploration by reducing repetitive modelling friction while preserving reflective design
friction.

### 2026-07-11 - Creating a Mixed-Reality Installation with Families through Theatrical Co-Design

- **arXiv:** [2607.06754v1](http://arxiv.org/abs/2607.06754v1)
- **PDF:** [2607.06754v1.pdf](https://arxiv.org/pdf/2607.06754v1)
- **Authors:** Pavlos Panagiotidis, Roma Patel, Boriana Koleva, Steve Benford, Jocelyn Spence, Paul Tennent, et al.
- **Published:** 2026-07-07
- **Categories:** cs.HC
- **Summary:** Co-designing with families for environmental sustainability relies on participatory
imagination, yet habitual family roles and uneven participation, especially between
adults and young children, often constrain it. A second challenge is continuity:
workshop relationships and embodied ways of working do not easily survive into the final
design, where artefacts travel more readily than roles or interactional dynamics. We
report on a nationally toured mixed-reality installation developed through applied-
theatre-led co-design with families. Across three workshops and user testing, applied
theatre methods supported families to co-create narratives, artefacts, and interactional
roles that shaped the public event. We show how theatrical co-design can rebalance
child-adult participation through playful status shifts, and how selected workshop
dynamics can be re-staged within a public mixed-reality installation. We contribute a
theatrical account of participatory design in which designers work not only with
artefacts and ideas, but with roles, rhythms, authority, and the social conditions that
support collective imagination.

### 2026-07-12 - Video-Based Detection of squint and cataract for accessibility-aware adaptive web interface rendering

- **arXiv:** [2607.07099v1](http://arxiv.org/abs/2607.07099v1)
- **PDF:** [2607.07099v1.pdf](https://arxiv.org/pdf/2607.07099v1)
- **Authors:** Amar Ranjan Dash, Manas Ranjan Patra
- **Published:** 2026-07-08
- **Categories:** cs.CV, cs.HC
- **Summary:** Squint and cataract are major ocular disorders that majorly affect visual perception and
interaction capability. This paper proposes a real-time video-based automated detection
system for squint and cataract detection based on computer vision and image processing
methods. The proposed system uses a media-pipe face-mesh (a 478-point facial landmark
detection model) to extract geometric ocular features for multi-class squint
classification. Simultaneously, The presence and severity cataract is estimated through
grayscale intensity and histogram-based lens opacity analysis. The system records short
video sequences with standard laptop or mobile cameras, which can be deployed at low
costs and on a large scale. The experimental performance has shown great accuracy in the
detection of squint (98.39%) and classification of cataract (96.90%). Besides automatic
ocular analysis, the proposed framework is also made accessible for visual impairment
inference which will be integrated with future adaptive user interface and Web
accessibility systems for people with visual impairment.

### 2026-07-13 - KnitID: Machine-Knitted RFID Antennas for Battery-Free Authentication, Localization and Interaction

- **arXiv:** [2607.09584v1](http://arxiv.org/abs/2607.09584v1)
- **PDF:** [2607.09584v1.pdf](https://arxiv.org/pdf/2607.09584v1)
- **Authors:** Weiye Xu, Yue Xu, Devin Murphy, Sen Zhang, Te-yen Wu, Yiyue Luo
- **Published:** 2026-07-10
- **Categories:** cs.HC
- **Summary:** Battery-free RFID systems offer a scalable and maintenance-free approach to interaction.
We present KnitID, a machine-knitted textile RFID antenna design that enables on-body
authentication, localization, and interaction. Unlike prior antenna designs, KnitID
achieves a compact antenna form factor (60mm by 8mm) by integrating magnet wire into the
unique loop-over-loop structure of machine knitting. This structure reduces the size of
conventional loop antennas by around 90\%, while also providing 30\% longer sensing
ranges than standard dipole designs with similar size on the human body. The compact
form factor creates new opportunities to embed multiple RFID tags across the human body,
enriching backscatter signals and supporting a broader range of battery-free on-body
interactions. To demonstrate this capability, we build an interactive sleeve to support
wearer authentication, spatial localization, and interaction detection. Through
technical evaluations, we show the feasibility of KnitID to provide diverse and battery-
free interactions on knitted user interfaces.

### 2026-07-14 - FIERO: Empowering Creative Writing Through Collaborative Game Play

- **arXiv:** [2607.11837v1](http://arxiv.org/abs/2607.11837v1)
- **PDF:** [2607.11837v1.pdf](https://arxiv.org/pdf/2607.11837v1)
- **Authors:** Chu Zhang, XiaoKe Zeng, Jin Zhang, Ruoyu Wen, Vince Siu, Richard William Allen, et al.
- **Published:** 2026-07-13
- **Categories:** cs.HC
- **Summary:** Creativity often flourishes in collaboration, such as when designers brainstorm a new
app together, or storytellers collectively build a world with elements of each person's
narrative. However, collaborative storytelling can have challenges for its participants,
such as when they disagree about the plot proposed, or when different ideas become
fragmented when voiced individually. While current tools for creative collaboration
focus on synchronous online text sharing, they often neglect the social dynamics of in-
person collaboration critical to creative synergy. To address this, we created FIERO, a
multiplayer web-based card game. Physical cards provide tangible scaffolding and social
interaction, while the digital interface generates contextual visuals, facilitate group
decisions, ensure narrative coherence, and synthesize different idea contributions using
generative AI. Compared against online collaborative writing alone, the game
significantly enhanced intuitive stimulation, idea fluency, and novelty generation, and
also improved the content of the stories produced, leading to greater plot coherence
(N=60). The cards provided creative structure and social engagement, while the interface
provided contextualized augmentation without affecting player agency. This work shows
how collaborative play can be utilized to foster creative support.

### 2026-07-15 - GraphPolaris: A System for Query, Analysis, and Visualization of Graph Databases

- **arXiv:** [2607.12845v1](http://arxiv.org/abs/2607.12845v1)
- **PDF:** [2607.12845v1.pdf](https://arxiv.org/pdf/2607.12845v1)
- **Authors:** Michael Behrisch, Sjoerd Vink, Leonardo Christino, Remco Chang
- **Published:** 2026-07-14
- **Categories:** cs.HC
- **Summary:** Graph databases are increasingly adopted as alternatives to tabular, aggregation-focused
data models used in business intelligence (BI) systems such as Tableau, Power BI, and
Looker. They capture complex relationships between entities, processes, and events,
enabling analysis of information propagation in networks. As a result, graph analysis is
central to applications such as fraud detection, social influence analysis, and supply
chain resilience. Despite these advantages, existing tools do not adequately support
interactive analysis of graph databases. Tabular BI systems lack mechanisms for
reasoning over nodes and edges, while graph databases require specialized query
languages and fragmented workflows that hinder accessibility. We present GraphPolaris, a
no-code Visual Analytics system that enables users to explore, analyze, and visualize
graph databases without programming skills. At its core, GraphPolaris features the
GRAPHPOLARIS QUERY LANGUAGE (GPQL), a formal query grammar that facilitates flexible and
composable graph queries, providing a formal foundation for analyzing relationships and
graph patterns. GPQL serves as an intermediary between user interactions and the
underlying database. Its formal foundation enables no-code query construction, database-
agnostic query generation, and guarantees that every interaction produces a valid
executable query. Informed by a formative user study, we designed GraphPolaris'
interface and visualizations to lower technical barriers and foster iterative,
collaborative exploration of complex networks. We evaluate GraphPolaris through two
real-world case studies in telecommunications and supply-chain analysis and a 22-month-
long formative mixed-method study, including a MILC-based assessment of its fit to
analysts' graph analytics workflows.

### 2026-07-16 - SoftBoard: A Multi-Agent Tool for the Creation and Evaluation of Low-Fidelity Prototypes

- **arXiv:** [2607.13179v1](http://arxiv.org/abs/2607.13179v1)
- **PDF:** [2607.13179v1.pdf](https://arxiv.org/pdf/2607.13179v1)
- **Authors:** Gabriel R. S. Scapim, Gislaine C. L. Leal, Guilherme C. Guerino
- **Published:** 2026-07-14
- **Categories:** cs.HC, cs.SE
- **Summary:** User Experience (UX) is recognized as a critical factor for the success of digital
products, particularly in software startups, environments marked by time constraints,
limited resources, and low maturity in design practices. Building Minimum Viable
Products (MVPs) through low-fidelity prototyping represents a well-established strategy
for rapid validation cycles at reduced cost. A systematic literature mapping, however,
revealed gaps in the ecosystem of available tools: a predominance of general-purpose
solutions adapted for prototyping, the absence of integrated methodological guidance,
and the incipient use of Artificial Intelligence in the design process. This paper
presents SoftBoard, a web-based tool for the creation and evaluation of low-fidelity
prototypes in the context of MVP development. The tool integrates a prototype editor,
team-based project organization, and a multi-agent system based on large language models
that supports requirements elicitation and refinement, automates prototype generation,
and evaluates interface quality based on usability heuristics. This integration aims to
reduce reliance on prior UX expertise, standardize the prototyping process, and support
teams in building MVPs aligned with user needs. As future work, a feasibility study with
software professionals is currently underway.

### 2026-07-18 - Conversational Tactile Data Interfaces: Co-Designing Accessible Data Experiences with Blind Users Using Refreshable Tactile Displays and Conversational AI

- **arXiv:** [2607.14588v1](http://arxiv.org/abs/2607.14588v1)
- **PDF:** [2607.14588v1.pdf](https://arxiv.org/pdf/2607.14588v1)
- **Authors:** Samuel Reinders, Munazza Zaib, Bongshin Lee, Ingrid Zukerman, Matthew Butler, Thien Autran, et al.
- **Published:** 2026-07-16
- **Categories:** cs.HC
- **Summary:** Combining refreshable tactile displays (RTDs) with conversational AI offers a promising
approach to accessible data visualization for people who are blind or have low vision
(BLV). However, it remains an open question how these modalities should be integrated to
support accessible data experiences. We address this through a co-design process with
three BLV co-designers. Building on our prior Wizard-of-Oz study, we created a
conversational tactile data interface (CTDI) that combines an RTD with an LLM-powered
conversational agent, refined through four workshops over eight months. In addition to
the resulting system, Graphy, we contribute design knowledge and recommendations for
CTDIs. Co-designers used touch as the primary sensemaking channel for spatial
understanding of the data's shape, trends, and relationships, reserved the agent for
what touch could not resolve (e.g., calculation and analysis), and used the chart on the
RTD to verify the agent's responses. Key findings include: a layered presentation that
scaffolds chart exploration through progressive, interactive layers; a feedback grammar
that distinguishes user- and agent-initiated tactile feedback; and a sequential
interaction pattern -- select, confirm, ask, verify -- where each step grounds the last.

### 2026-07-19 - Skeleton: Visual Authoring of Non-visual Data Experiences

- **arXiv:** [2607.14579v1](http://arxiv.org/abs/2607.14579v1)
- **PDF:** [2607.14579v1.pdf](https://arxiv.org/pdf/2607.14579v1)
- **Authors:** Frank Elavsky, Chieri Nnadozie, Lucas Nadolskis, Patrick Carrington, Dominik Moritz
- **Published:** 2026-07-16
- **Categories:** cs.HC, cs.CV
- **Summary:** When sighted practitioners author accessible data visualizations, they build navigation
structures (the nodes, edges, and input bindings that govern how assistive technologies
traverse an interface) entirely in code, with no visual representation. Without a
representation to react to, practitioners cannot develop judgment about what makes
navigation good or bad, and the quality ceiling of non-visual experiences is set by the
absence of a feedback loop. We address this problem through longitudinal co-design with
practitioners across cartography, design systems, and open-source visualization, and
make three contributions. First, we introduce an Inspector that renders navigation
graphs as interactive node-link diagrams, and a Dimensions API that expresses navigation
in terms of data dimensions rather than explicit graph construction. Second we present
Skeleton, a direct-manipulation authoring environment in which the properties of an
accessible navigation structure are translated into visual representations authors can
observe and manipulate. Key techniques include a dual-view editor that simultaneously
shows the system's navigation model and the end user's spatial experience, a scaffolding
engine that automates spatial node placement by repurposing a visualization rendering
pipeline, a live label-template editor with real-time screen-reader-output preview, and
a testing mode that makes traversal sequence visually trackable. Third, we evaluate
Skeleton through an in-situ study with 8 practitioners across visualization design,
engineering, and research. Making navigation structure visible changed how practitioners
engaged with accessible design: they reconsidered the architecture of their own
visualizations, attended to a broader range of input modalities, and shifted from
treating accessibility as a compliance task to treating it as a design problem.
(abstract shortened for arxiv)

### 2026-07-20 - From Product-Centred Retrieval to Experience-Led Commerce:Twelve Candidate Design Principles for Fashion E-Commerce User Experience

- **arXiv:** [2607.14429v1](http://arxiv.org/abs/2607.14429v1)
- **PDF:** [2607.14429v1.pdf](https://arxiv.org/pdf/2607.14429v1)
- **Authors:** Nafiul I. Khan, Mansura Habiba, Rafflesia Khan
- **Published:** 2026-07-15
- **Categories:** cs.HC
- **Summary:** This paper proposes twelve candidate Experience-Led Commerce design principles for high-
constraint, relational fashion e-commerce, surfaced through design-led induction while
building VogueDrop, a multi-vendor prototype. The principles address multi-entry
discovery, experience continuity, relational exploration, preference sovereignty,
evidence-scoped correspondence, recommendation-time feasibility, customer-compatible
commercial ranking, adaptive but stable workspaces, attributable transaction authority,
outcome-linked learning, shared composition authoring, and accountable human to agent
handoff. The paper uses fashion as an intentionally bounded domain in which fit,
composition, material, identity-sensitive preference, seller fragmentation, visual
correspondence, and delivery timing make the interaction breakdown observable; it does
not claim universal applicability across e-commerce. Each candidate principle is paired
with a prespecified hypothesis, primary behavioural outcome, and rejection condition. A
formative critical-incident study and a preregistered matched-interface experiment are
specified, with user-experience and platform-facing outcomes reported separately. No
empirical superiority is claimed before those studies are completed.

### 2026-07-21 - Sidekick: Designing Communication for Effective Multitasking with Computer Use Agents

- **arXiv:** [2607.17527v1](http://arxiv.org/abs/2607.17527v1)
- **PDF:** [2607.17527v1.pdf](https://arxiv.org/pdf/2607.17527v1)
- **Authors:** Ruei-Che Chang, Wenqian Xu, Dingzeyu Li, Bryan Wang, Anhong Guo
- **Published:** 2026-07-20
- **Categories:** cs.HC
- **Summary:** Computer Use Agents (CUAs) can autonomously execute complex, multi-step tasks within
GUIs, enhancing efficiency through parallel multitasking. However, our formative studies
with CUA experts and GenAI users indicated that current feedback is primarily text-
based, requiring sustained attention to monitor progress and offering limited visibility
to trace past GUI interactions. Based on the findings, we developed a prototype system,
Sidekick, for communicating CUAs' status with multimodal feedback across different
stages of interaction: (i) When CUAs run in the background, Sidekick signals its
execution state through ambient cues. (ii) Upon resuming interaction with CUAs, Sidekick
provides multimodal summaries of completed actions to support rapid context resumption.
(iii) When CUAs operate in the foreground, Sidekick enhances transparency by verbalizing
and visualizing the agent's reasoning. A study with 30 participants demonstrated that
Sidekick significantly improved multitasking performance with CUAs compared to baseline
systems that presented textual feedback either in a typical chat or in an ambient
display. Sidekick supported progress awareness, and error and action traceability more
effectively. Finally, we demonstrate the promise of Sidekick through several example
applications, and discuss implications for long-horizon human-agent collaboration.

### 2026-07-23 - A Framework of User Experience Principles for Human-AI Agent Interaction in the Workplace

- **arXiv:** [2607.19941v1](http://arxiv.org/abs/2607.19941v1)
- **PDF:** [2607.19941v1.pdf](https://arxiv.org/pdf/2607.19941v1)
- **Authors:** Kathrin Paimann, Elizangela Valarini, Sebastian Juhl
- **Published:** 2026-07-22
- **Categories:** cs.HC, cs.AI
- **Summary:** As AI agents become integral to business workflows, establishing guiding user experience
(UX) principles is crucial for ensuring user trust and successful adoption. To address
this, our study uses a multi-method approach - combining participatory design workshop,
paper-and-pencil, expert review, meta-analysis, and in-depth interviews - to identify
and validate a design framework of eight core UX principles for human-AI agent
interaction in the workplace. Together with their underlying criteria, these principles
provide actionable guardrails for designers and software engineers, creating a
foundation for developing effective and human-centered AI agent interactions. This study
contributes to a structured foundation for future empirical studies on agentic AI in
enterprise settings.

### 2026-07-24 - Reimagining the Augmented Reality Accessibility Ecosystem for Deaf Students: Service Provider Perspectives in Experiential Learning

- **arXiv:** [2607.21289v1](http://arxiv.org/abs/2607.21289v1)
- **PDF:** [2607.21289v1.pdf](https://arxiv.org/pdf/2607.21289v1)
- **Authors:** Roshan Mathew, Roshan Peiris
- **Published:** 2026-07-23
- **Categories:** cs.HC
- **Summary:** In experiential learning environments, Deaf and hard of hearing (DHH) students often
experience ``split attention,'' dividing their focus among tasks, instructors, and
access providers. Augmented reality (AR) has been proposed as a means to centralize
communication access within the student's field of view; however, little is known about
how such systems affect the instructors, interpreters, and captioners who support access
in these settings. We present a formative, expert-based evaluation of ARRAE, an AR-
mediated communication access ecosystem, examining the experiences of an instructor, an
American Sign Language (ASL) interpreter, and a real-time captioner in a simulated
laboratory environment. Comparing in-person, traditional remote, and AR-mediated access,
our findings suggest that AR reconfigures accessibility labor and interactional
practices by redistributing communication, attention, and awareness across participants.
While AR-mediated access supported integrated, in-situ communication and enhanced
contextual awareness, it also altered interactional feedback mechanisms, such as gaze
coordination and pacing, that support shared understanding during instruction. These
observations highlight trade-offs between access, control, and coordination, and suggest
that AR-mediated systems may be most effective when considered as part of a broader,
hybrid ecosystem rather than as standalone replacements for existing modalities. This
work contributes initial insights into how AR reshapes communication access in
experiential learning and informs the design of systems that support coordinated, multi-
user interaction in hands-on educational contexts.

### 2026-07-25 - HARP: The Human--AI Research Platform

- **arXiv:** [2607.20773v1](http://arxiv.org/abs/2607.20773v1)
- **PDF:** [2607.20773v1.pdf](https://arxiv.org/pdf/2607.20773v1)
- **Authors:** Zeshu Zhu, Natalie Friedman, Kevin Weatherwax, Emily Eiben
- **Published:** 2026-07-22
- **Categories:** cs.HC, cs.AI
- **Summary:** Large language models (LLMs) have shifted human--computer interaction from
`traditional'' interface journeys toward more conversational exchanges. Researchers
studying HCI and UI use moderated usability sessions, interviews, surveys, transcript
analysis, and static prototypes. However, static prototypes provide limited
opportunities to study interaction with live AI systems or systematically control how an
LLM behaves across participants and scenarios. Conversation transcripts reveal little
about how users formulate, revise, and hesitate over prompts before submission. We
designed the Human--AI Research Platform (HARP) for researchers, designers, and anyone
who has ever wondered, `What if AI did this?' HARP places participants in controlled
mock scenarios with live, configurable AI agents. Researchers can control agent prompts,
model parameters, response characteristics, and experimental conditions; trigger surveys
at predefined moments; and record prompt composition time, response latency, deletions,
and keystroke pauses. Planned capabilities include voice, facial expression, gesture,
and, where legally and ethically appropriate, emotion analysis. We illustrate HARP
through a study examining how technical specificity and response length affect retention
of LLM output. By pairing controllable live agents with behavioral and self-report
measures, HARP enables systematic testing of how AI design choices affect users.

### 2026-07-26 - BlurDriving: Investigating How Personalized Blur Techniques Impact Drivers' Performance in Virtual Reality

- **arXiv:** [2607.18628v1](http://arxiv.org/abs/2607.18628v1)
- **PDF:** [2607.18628v1.pdf](https://arxiv.org/pdf/2607.18628v1)
- **Authors:** Yuan Li, Mark Colley, Xinyue Gui, Cristian Camilo Rendon Cardona, Pascal Jansen, Christian Sandor, et al.
- **Published:** 2026-07-21
- **Categories:** cs.HC
- **Summary:** Distracted driving remains a major safety concern, motivating approaches that aim to
reduce visual overload before attention breaks down. However, visual overload varies
across individuals, making it difficult to determine appropriate interventions for each
driver. We investigate whether controllable visual blur can simplify the driving scene
and mitigate distraction. To address this challenge, we propose BlurDriving, a target-
selective, distance-aware blur system in a Virtual Reality (VR) urban driving simulator,
and employ a Human-in-the-Loop Multi-Objective Bayesian Optimization (HITL-MOBO)
framework to personalize blur configurations. Across two VR user studies, we evaluated
driving under normal conditions in Study 1 and under cognitively demanding conditions in
Study 2. We found that personalization revealed strong individual differences in blur
preference but did not lead to significant improvements in objective driving performance
compared to a no-blur baseline. Qualitative feedback revealed polarized responses: some
drivers reported improved focus, while others experienced uncertainty, fatigue, or
discomfort. These findings suggest that visual blur is not universally effective.
Instead, its benefits depend on individual perceptual strategies and tolerance for
visual uncertainty. This work highlights the limits of personalized visual
simplification in safety-critical driving and informs adaptive in-vehicle interface
design.

### 2026-07-27 - Kutti AI: A Voice-First, Offline-Capable Learning Companion with Real-Time Struggle Detection for Visually-Impaired Children

- **arXiv:** [2607.22377v1](http://arxiv.org/abs/2607.22377v1)
- **PDF:** [2607.22377v1.pdf](https://arxiv.org/pdf/2607.22377v1)
- **Authors:** Kadharmoideen Fadurudeen
- **Published:** 2026-07-24
- **Categories:** cs.HC, cs.CY, cs.SD
- **Summary:** Most educational technology for children is built around visual interfaces, which
excludes the many children worldwide who live with visual impairment -- an estimated 1.4
million children are blind and many more have low vision. We present Kutti AI, a voice-
first learning companion designed so that audio is the primary and sufficient interface:
children learn curriculum concepts through spoken conversation, respond by speaking, and
receive spoken feedback, with no reliance on visual elements. The system contributes
three practical mechanisms for accessible, adaptive learning on commodity mobile
hardware: (1) a multi-signal struggle-detection engine that combines response-latency
analysis, wrong-attempt tracking, and keyword-based hesitation detection to decide, in
real time, when to offer hints or simplify a question; (2) a multi-layered cross-
language answer-matching pipeline that combines language-aware
translation/transliteration, Levenshtein-based fuzzy matching, and text normalization so
that children are not penalized for code-switching or pronunciation variation; and (3)
an offline-first speech pipeline using an on-device automatic speech recognition (ASR)
model, enabling use in low-connectivity settings common in underserved communities. We
describe the architecture, the interaction flow, and the design decisions that
prioritize accessibility, and we report qualitative observations from a hackathon
prototype supporting English and Tamil. We discuss lessons learned and outline a path
toward formal evaluation with target users. Kutti AI illustrates how a small, carefully-
engineered voice-first system can lower both accessibility and financial barriers to
early education.

### 2026-07-28 - SHARE: Towards Head-Mounted AR with User-Centric SLAM in Shared Human-Robot Workspaces

- **arXiv:** [2607.23901v1](http://arxiv.org/abs/2607.23901v1)
- **PDF:** [2607.23901v1.pdf](https://arxiv.org/pdf/2607.23901v1)
- **Authors:** Tianyuan Du, Tianyi Hu, Hanting Ye, Maria Gorlatova
- **Published:** 2026-07-27
- **Categories:** cs.HC, cs.RO
- **Summary:** Human-Robot Collaboration (HRC) in shared physical spaces using Augmented Reality (AR)
interfaces is powered by Simultaneous Localization and Mapping (SLAM). Existing multi-
agent SLAM systems rely on an edge server to combine visual findings of multiple
resource-constrained agents, perform computation, and schedule updates to their local
maps. However, the edge treats all agents uniformly and ignores the fundamentally
different latency requirements of heterogeneous HRC agents: robots and head-mounted AR
users. This uniform resource allocation often results in high lag for user manipulation,
as it does not meet the stringent latency requirements of AR. In this work, we design,
implement, and evaluate SHARE, a user-centric SLAM system that strategically prioritizes
AR user experience while maintaining accurate tracking performance for robots. SHARE
builds a first-of-its-kind experience model for HRC agents and adaptively adjusts
transmission priorities to match it. To reduce end-to-end latency, SHARE leverages the
redundancy of visual features acquired by agents in shared human-robot workspaces to
reduce computation time induced by edge-based processing. Real-world deployment with
commercial AR headsets and a ground robot achieves 13.22 ms average latency for AR users
(43.3% reduction from baseline) while maintaining sub-2-centimeter tracking accuracy.
User studies further reveal statistically significant improvements in user perception.

### 2026-07-30 - FleetScape: A Mixed Reality Sandtable for Spatial Supervision and Control of Scalable Drone Fleets

- **arXiv:** [2607.26423v1](http://arxiv.org/abs/2607.26423v1)
- **PDF:** [2607.26423v1.pdf](https://arxiv.org/pdf/2607.26423v1)
- **Authors:** Peisen Xu, Jérémie Garcia, Peter Cleveland, Ooi Wei Tsang, Christophe Jouffrais
- **Published:** 2026-07-29
- **Categories:** cs.HC, cs.RO
- **Summary:** As autonomous drone deployments scale from individual units to coordinated swarms, the
human operator's role shifts from direct piloting to high-level supervision. Current
interfaces often treat multi-drone control as a scaled-up version of single-drone
operation. We instead investigate how reframing fleet supervision as spatial interaction
can better support the spatial, temporal, and safety demands of complex missions. We
present FleetScape, a Mixed Reality (MR) sandtable system that externalizes layered
real-time mission, safety, and environmental data while enabling fluid transitions
between manual intervention and autonomous supervision. We developed a high-fidelity
building inspection simulation that generates and streams synchronized multi-drone and
environmental data for MR visualizations. We used this prototype to conduct a user study
with six experienced drone pilots managing fleets of up to 15 drones. Our findings show
that FleetScape supports situational awareness through layered spatial representations
and clarifies control mode transitions. However, a limit to situational awareness was
observed as fleet size increases, leading to different supervisory strategies. Finally,
we derive design implications for supporting scalable drone fleet supervision.

### 2026-07-31 - VizPilot: Automated Onboarding for SVG-based Composite Visualizations using Multimodal LLMs

- **arXiv:** [2607.27938v1](http://arxiv.org/abs/2607.27938v1)
- **PDF:** [2607.27938v1.pdf](https://arxiv.org/pdf/2607.27938v1)
- **Authors:** Nishaanthini Gnanavel, Yong Wang
- **Published:** 2026-07-30
- **Categories:** cs.HC
- **Summary:** Composite visualizations integrate multiple visualizations to represent complex datasets
effectively, but their intrinsic composite designs often impose a high initial cognitive
load on novice users. Existing visualization onboarding approaches are typically
platform-dependent, require substantial manual authoring effort, and struggle with the
structural complexity of composite visualizations, limiting their general applicability.
We present VizPilot, an automated visualization onboarding approach that reverse-
engineers composite visualization structure to generate interactive onboarding
experiences directly from raw visualization artifacts. VizPilot consists of two modules:
a Composite Visualization Analyzer and an Onboarding Interface. Leveraging Multimodal
Large Language Models (MLLMs), the Analyzer employs a two-stage pipeline that decomposes
a visualization into visual components, extracts structured explanations, and maps them
to precise SVG elements for reliable highlighting and interaction. Implemented as a
browser extension, VizPilot requires only a brief visualization description and optional
interaction source code from the visualization developer to automatically generate
onboarding content. The Onboarding Interface supports both guided narrative
scrollytelling and free exploration, enabling users to learn visualization components
progressively or on demand. We evaluate VizPilot through a comparative analysis of
different input modalities, a usage scenario demonstrating reduced authoring effort, and
a user study assessing its impact on users' cognitive load. The results demonstrate that
VizPilot effectively automates the authoring of onboarding experiences while improving
the usability and accessibility of composite visualizations.

### 2026-08-01 - Beyond Feeling Better: Capability-Sustaining Emotional Dialogue as a Longitudinal Research Paradigm

- **arXiv:** [2607.27851v1](http://arxiv.org/abs/2607.27851v1)
- **PDF:** [2607.27851v1.pdf](https://arxiv.org/pdf/2607.27851v1)
- **Authors:** Ming Wang, Jiaqi Wu Young, Wenfang Wu, Daling Wang, Shi Feng
- **Published:** 2026-07-30
- **Categories:** cs.CL, cs.HC, cs.SI
- **Summary:** Emotional dialogue research includes two influential strategy traditions. Empathetic
dialogue prioritizes understanding a speaker's emotional experience. Emotional support
conversation selects and sequences support for the seeker's current needs. Sustained use
introduces a further goal. Effective support should sustain users' capacities for
emotion regulation, coping, self-endorsed decisions, and social connection across the
interaction lifecycle. We propose capability-sustaining emotional dialogue (CSED) as a
longitudinal research paradigm that aligns supportive strategy with this goal and
organizes data, models, system design, evaluation, and governance around repeated use,
non-use, transition, and termination. A targeted literature-and-corpus audit motivates
this position. In a PRISMA-ScR-guided sample, 95% of 60 system-building papers pursue
relief-oriented goals. None evaluates capability or longitudinal outcomes, and only 1
considers dependency, autonomy, or termination risk. In 300 ESConv supporter turns,
capability-relevant functions appear in 43.0%, while generic suggestions account for
22.0%, compared with 4.0% reappraisal, 6.7% self-efficacy support, and 0.3% boundary
behavior. We release a protocol for extending the audit to model behavior. An
illustrative process model connects latent user capability to six design commitments,
four evaluation timescales, and lifecycle constraints. The resulting agenda makes CSED
testable across data, policy design, training, evaluation, and governance.

### 2026-08-02 - A Design Study on Voice-based Interaction for Immersive Network Visualization and Analysis

- **arXiv:** [2607.26526v1](http://arxiv.org/abs/2607.26526v1)
- **PDF:** [2607.26526v1.pdf](https://arxiv.org/pdf/2607.26526v1)
- **Authors:** Sam Yu-Te Lee, Hsin-Ai Chen, Sarah Yuniar, David Bauer, Kwan-Liu Ma
- **Published:** 2026-07-29
- **Categories:** cs.HC
- **Summary:** Visual network analysis leverages network visualization authoring techniques to
facilitate sensemaking, serendipitous discovery, and hypothesis verification on network
data. However, transferring the same paradigm to immersive environments is non-trivial
due to insufficient UI affordance for authoring operations. Researchers have studied
combining multiple modalities for interactions, but the high learning curve of such
input systems limits their adoption by typical data analysts, let alone for network
analytics. In this work, we investigate the advantages and limitations of voice as the
primary input modality with a research-through-design (RtD) study, in which we design a
system that supports voice-based interactions for immersive network visualization
facilitated by Large Language Models (LLMs). Through a user study on social network data
analysis with participants from social science and computer science backgrounds, we find
that voice interactions can improve perceived usability relative to controller-based
interaction and lower the cognitive effort of formulating commands, since users can
express intent in natural language rather than compressing it into terse instructions.
We discuss design implications for immersive visualizations, highlighting how usability
limits adoption while simplified interactions and voice-based controls enhance fluidity
and support complex, multi-parameter operations.

### 2026-08-03 - Designing a digital word-learning intervention with neurodiverse children: Experiences and ideas from children with developmental language disorder

- **arXiv:** [2607.29113v1](http://arxiv.org/abs/2607.29113v1)
- **PDF:** [2607.29113v1.pdf](https://arxiv.org/pdf/2607.29113v1)
- **Authors:** Rafiah Ansari, Rina R. Wehbe, Lizbeth Olivia Escobedo
- **Published:** 2026-07-31
- **Categories:** cs.HC
- **Summary:** Introduction - Developmental language disorder (DLD) is a neurodevelopmental condition
often characterised by word-learning difficulties that can lead to significant social
and academic challenges. The disorder shares some features with other neurodevelopmental
conditions such as autism spectrum disorder (ASD). Despite affecting 7 percent of
children, the condition has received little coverage in participatory design research.
This paper addresses this by reporting on the emotional responses and design outputs of
children with DLD following participatory sessions to inform a word-learning
intervention. Method - Principles from learner-centred, cooperative, and accessible co-
design approaches were integrated to tailor activities for four children with DLD.
Design sessions were refined through ongoing monitoring of the children's experiences.
The data that informed the findings included design artefacts such as children's
drawings, structured feedback obtained using sentence-starter prompts, and researcher
field notes. Reflexive thematic analysis was applied to the data, complemented by
findings from an emotion scale completed before and after sessions. Results - Children
responded positively to design activities that incorporated familiar story characters
and videogames, and that allowed a direct contribution of design ideas. Activities with
higher cognitive demand led to reduced interactions. Key design requirements for the
word-learning intervention included multimodal, personalised learning opportunities and
the use of progress markers. Aligning digital and real-world learning, such as providing
in-person adult support, was also important. Conclusions - Through careful planning and
refinement, a bespoke participatory design approach proved meaningful and rewarding for
children with DLD, whilst also yielding valuable insights for the development of the
intervention.

### 2026-08-04 - Visualizing Placement Proposals for Window Arrangement in Mixed Reality: A Comparative User Study

- **arXiv:** [2608.00403v1](http://arxiv.org/abs/2608.00403v1)
- **PDF:** [2608.00403v1.pdf](https://arxiv.org/pdf/2608.00403v1)
- **Authors:** Abdelrahman Zaky, Tiare Feuchtner
- **Published:** 2026-08-01
- **Categories:** cs.HC
- **Summary:** Adaptive mixed reality (MR) interfaces typically optimize window layouts on behalf of
the user, with limited consideration for individual preferences. A promising alternative
keeps users in the loop by presenting layout proposals for them to select from, but how
these proposals should be visualized remains underexplored. We compare three proposal-
visualization techniques for window placement, Situated Icon Preview, Situated Window
Preview, and 3D Preview, against a Manual Positioning baseline. The techniques differ in
level of detail and degree of interaction-space context. In a within-subjects user
study, 24 participants completed a multi-stage trip-planning task in VR, individually
placing seven sequentially introduced windows using each technique. We thereby focus on
single-window placement under predefined proposal positions. We measured layouting time,
number of layout changes, task load, user experience, and preference, complemented by
semi-structured interviews. Although Situated Icon Preview and Situated Window Preview
reduced layouting time compared to Manual Positioning - with Situated Window Preview
also faster than 3D Preview - participants preferred direct manual control. We discuss
the factors shaping this preference (perceived control, cognitive cost, familiarity, and
informativeness of the proposal) and outline implications for hybrid approaches, as a
promising combination of proposal-based suggestions with manual refinement.

### 2026-08-05 - Beyond Score-Based Gamification: Designing Spatiotemporal and Musical Experiences for VR Neck Rehabilitation

- **arXiv:** [2608.01688v1](http://arxiv.org/abs/2608.01688v1)
- **PDF:** [2608.01688v1.pdf](https://arxiv.org/pdf/2608.01688v1)
- **Authors:** David Perron, Pascal Spiegler, Haitham Abdel-Salam, Chanelle Montpetit, Gabriel Vigliensoni, Maryse Fortin, et al.
- **Published:** 2026-08-03
- **Categories:** cs.HC
- **Summary:** Pain-related anxiety and fear of movement are major barriers to adherence and
therapeutic outcomes in rehabilitation exercises for chronic neck pain. Virtual reality
enables the design of immersive experiences that can transform repetitive therapeutic
movements into engaging and emotionally supportive interactions. In this exploratory
work, we investigate how experience-oriented gamification can reduce anxiety and improve
user experience during VR-based neck range-of-motion exercises. We introduce two novel
interaction paradigms that embed therapeutic neck movements within multisensory VR
experiences. The first paradigm, Spatiotemporal Progression, couples head-tracked
trajectories with environmental progression in a tropical island setting, where movement
segments dynamically transform time of day, weather, and spatial location as
experiential rewards. The second paradigm, Musical Interaction, maps movement segments
to meditative music notes layered with relaxing ambient soundscapes. We evaluate these
designs against a conventional score-based gamification baseline in a controlled user
study with 20 non-patient participants. We assess usability and user experience through
subjective measures, exercise performance with motion tracking, and anxiety modulation
using the Subjective Units of Distress Scale, heart rate, and skin conductance. Our
findings suggest that, in comparison with traditional score-based gamification design,
immersive environmental and musical feedback show better potential to reduce anxiety and
improve user experience, with little to no impact on successful performance of the
exercise. Our preliminary results highlight the potential value of experience-based
interaction design for VR rehabilitation, suggesting an alternative to performance-
centric gamification that prioritizes emotional engagement without compromising
therapeutic efficacy.

### 2026-08-06 - Exploring Cross-Reality Transitions between Projections and Head-Mounted Displays for Immersive Digital Art

- **arXiv:** [2608.04971v1](http://arxiv.org/abs/2608.04971v1)
- **PDF:** [2608.04971v1.pdf](https://arxiv.org/pdf/2608.04971v1)
- **Authors:** Xiangpeng Fu, Mads Haahr
- **Published:** 2026-08-05
- **Categories:** cs.HC, cs.GR
- **Summary:** Immersive exhibitions increasingly combine large-scale projections with mixed reality
(MR) head-mounted displays (HMDs), but how users perceive transitions across these
heterogeneous visualization environments remains underexplored. We investigate cross-
reality (CR) object- and scene-level transitions in a hybrid immersive art installation
spanning projection, augmented reality (AR), and virtual reality (VR). In a within-
subjects study (N=24), we compared a calibrated condition with a bundled inconsistency
condition introducing noticeable differences in spatial alignment, visual appearance,
and cross-device latency. This contrast was used not to establish perceptual thresholds
or hardware targets, but as a diagnostic probe to make transition disruptions more
perceptible and discussable. The inconsistency condition reduced presence and increased
workload. Interviews showed that spatial misalignment disrupted action-outcome
predictability, appearance mismatch reduced aesthetic coherence, and latency weakened
perceived responsiveness. Effects also varied by asset type: rigid static assets exposed
inconsistencies more clearly, animated skeletal assets shifted attention toward motion,
and particle effects often masked small discrepancies. These findings clarify how users
perceive projection-MR transitions and support asset-aware design strategies for
coherent hybrid immersive art. We also release HUICRSync, an open-source Unreal Engine
plugin for prototyping projection-MR CR experiences.

### 2026-08-07 - Robot Learning from Human Demonstrations: Handwritten Alphabet Trajectories and Human-Likeness Evaluation

- **arXiv:** [2608.06221v1](http://arxiv.org/abs/2608.06221v1)
- **PDF:** [2608.06221v1.pdf](https://arxiv.org/pdf/2608.06221v1)
- **Authors:** Alperen Kenan, Paul Bremner, Manuel Giuliani
- **Published:** 2026-08-06
- **Categories:** cs.RO, cs.HC, cs.LG
- **Summary:** Learning from demonstration (LfD) provides a developmental framework through which
robots can develop motor skills by observing and imitating human dynamics, reducing
reliance on explicit programming to teach a skill to a robot. The resulting human-like
robot motion is recognised as a key factor in building trust and enabling natural
collaboration in human-robot interaction. This paper presents a framework for learning
human-like robot motion from demonstration, including data collection, probabilistic
trajectory learning, and perceptual user evaluation. A dataset of 3,142 handwriting
demonstrations was collected from 22 participants across all 52 Latin alphabet
character-case combinations via a touchscreen teleoperation interface, capturing planar
position, contact force, and timing. Building on the widely used Gaussian Mixture Model
and Gaussian Mixture Regression approach for learning from demonstration, the framework
is extended in this work by incorporating force and normalised time dimensions to enable
richer representation of human dynamics, and adapting it to handle non-continuous,
multi-segment trajectories, enabling generalisation across demonstrations. A user study
with 21 participants evaluated the perceived human-likeness of the generated
trajectories using a continuous scale anchored between robotic and human-like motion,
normalised to 0-100 where 50 represents the neutral midpoint. The generated trajectories
achieved an overall human-likeness score of 71.50 (SD=22.56), indicating that the
majority of trajectories were perceived as more human-like. Participants identified
geometric positioning and trajectory sequence as the most influential perceptual
factors, and reported positive attitudes toward human-like robot behaviour. The datasets
are released as open-source, providing a reproducible benchmark for developing and
evaluating human-like robot motion methods.

### 2026-08-08 - Design and Evaluation of a Touchscreen-Based Teleoperation Interface for Robotic Manipulators

- **arXiv:** [2608.06219v1](http://arxiv.org/abs/2608.06219v1)
- **PDF:** [2608.06219v1.pdf](https://arxiv.org/pdf/2608.06219v1)
- **Authors:** Juan José García Cárdenas, Alperen Kenan, Hamidreza Raei, Paul Bremner, Manuel Giuliani, Arash Ajoudani, et al.
- **Published:** 2026-08-06
- **Categories:** cs.RO, cs.HC
- **Summary:** Intuitive teleoperation interfaces are crucial for the safe and effective operation of
robotic manipulators in challenging environments. In the nuclear industry, surface
contact tasks such as swab sampling require precise path and force tracking, obstacle
avoidance, and sustained operator attention, which conventional joystick interfaces
struggle to support effectively. This study designs and evaluates a novel touchscreen
teleoperation interface that maps continuous finger movements directly to robotic
manipulator motions, provides finer velocity control, and integrates control with
visualization, enabling more natural, precise, and intuitive surface interaction than
conventional controllers. A comparative user study with 20 participants evaluated task
performance and workload using the proposed touchscreen, a conventional joystick, and a
single-click autonomous mode. Tasks simulated realistic surface manipulation using a
Franka Emika Panda arm, remotely controlled from another country. Kinematic,
physiological, and behavioral data were recorded to comprehensively assess task
performance, cognitive load, and operator trust across each control condition.
Participants completed teleoperation tasks more efficiently and accurately with the
touchscreen interface, achieving a 53.5% reduction in completion time (median: 2.50 vs.
5.38 min), higher in-area coverage on the sinusoidal path (90.7% vs. 84.1%), and lower
overshoot on both path geometries compared with the joystick. Cognitive load, quantified
via NASA-TLX (0-100), decreased from joystick to touchscreen (mean TLX 52 to 43; -9
points, -17.3%) and was lowest under the autonomous one-click mode (31; -21 points vs.
joystick, -40.4%; -12 vs. touchscreen, -27.9%). This research presents an easy-to-
implement touchscreen interface that improves performance in teleoperated surface tasks
while reducing cognitive load.

### 2026-08-09 - Divergent Perceptuomotor Recalibration in Virtual Reality and Video-Passthrough Mixed Reality on the Same Head-Mounted Display

- **arXiv:** [2608.06132v1](http://arxiv.org/abs/2608.06132v1)
- **PDF:** [2608.06132v1.pdf](https://arxiv.org/pdf/2608.06132v1)
- **Authors:** Xiaoye Michael Wang, Grant Monahan, Timothy N. Welsh
- **Published:** 2026-08-06
- **Categories:** cs.HC
- **Summary:** Virtual reality (VR) and video-passthrough mixed reality (MR-VPT) can be delivered on
the same headset, but it is unclear whether these two interaction modalities produce
comparable perceptuomotor behavior. Although delivery through the same headset controls
many display-level characteristics, VR and MR-VPT differ in both their visual-feedback
pipelines and the action-relevant visual information available to guide movement, such
as whether the surrounding environment and the user's body are synthetically rendered or
preserved through passthrough. This study compared visually guided manual pointing in VR
and MR-VPT using the same headset. Forty adults were assigned to either a VR or MR-VPT
group and completed a pointing task in the physical, unmediated reality (UR) before and
after performing the same task in their assigned XR modality. The analyses revealed
numerous important insights. First, groups had comparable baseline performance in UR
prior to XR exposure. Second, the two modalities produced opposite initial biases during
XR exposure: the VR group undershot the target, whereas the MR-VPT group overshot.
Third, although both groups reduced error with continued exposure to XR, there were
differences in the patterns of adaptation: the VR group adapted more slowly and
exhibited stronger distance-dependent undershooting than the MR-VPT group. Finally,
after XR exposure, both groups showed significant undershooting aftereffects with the VR
group retaining a persistent residual undershoot, suggesting incomplete de-adaptation.
The results suggest that perceptuomotor recalibration is shaped not only by display-
level constraints but also by the action-relevant visual information available within
the interaction environment. These findings highlight the need to validate
perceptuomotor interaction techniques separately in VR and MR-VPT, even when they are
implemented on the same hardware.

### 2026-08-10 - Social Facilitation of Creative Reflection: AI-agents and Humans

- **arXiv:** [2608.06980v1](http://arxiv.org/abs/2608.06980v1)
- **PDF:** [2608.06980v1.pdf](https://arxiv.org/pdf/2608.06980v1)
- **Authors:** Olga Sutskova, Corey Ford
- **Published:** 2026-08-07
- **Categories:** cs.HC
- **Summary:** Social collaboration can support people's reflection and is a crucial component of
creativity. Creative technologies have been designed to support more collaborative ways
of working, including using AI to simulate social partners. As human-AI creative
collaborations increase, further investigation is needed into how different social
interactions influence creative reflection and at which stage a social intervention is
crucial to improve creative outcomes. Considering that non-verbal communication is the
bedrock of human cognition and influence, non-verbal social dynamics should be examined
in detail in the age of AI-companionship. For example, during social interaction, the
social facilitation effect describes how the mere presence or observation of others
influences how a person behaves and feels in the context. Whether changes in technology-
mediated social environments influence how people reflect on their creative work needs
further exploration, as does whether social AI-companionship elicits similar effects as
humans. This paper discusses how theoretical mechanisms relating to social facilitation
could influence creative practice and reflection, proposing ways of further testing
these effects.

### 2026-08-11 - Imagining the Musical Metaverse: a study on the needs and creative practices of composers and musicians

- **arXiv:** [2608.08938v1](http://arxiv.org/abs/2608.08938v1)
- **PDF:** [2608.08938v1.pdf](https://arxiv.org/pdf/2608.08938v1)
- **Authors:** Alberto Boem, Matteo Tomasetti, Alessio Gabriele, Agostino Di Scipio, Alessandra Micalizzi, Luca Turchet
- **Published:** 2026-08-09
- **Categories:** cs.HC
- **Summary:** This study explores user needs for the Musical Metaverse (MM) through a series of
workshops with electroacoustic composers, classical musicians, and music producers.
Using a design approach based on the prompt "as if by magic," participants were invited
to reflect on how the MM could impact their practice in composition, performance, and
education domains. While groups maintain distinct priorities based on their roles, they
share interests in educational applications and creative learning environments. Key
themes include preference for mixed reality over purely virtual environments, virtual
space as a creative paradigm, and tensions between democratizing tools and maintaining
authentic musical experiences. Education emerged as the most promising initial use case,
particularly for understanding complex musical concepts. However, participants expressed
skepticism about fully virtual performances, emphasizing physical connections to
instruments and spaces. Results suggest MM development should enhance rather than
replace traditional practices while supporting embodied creativity.

### 2026-08-12 - FZ-VIS: A Visual Analytics Framework for Quantities-of-Interest-Aware Scientific Lossy Compression

- **arXiv:** [2608.08386v1](http://arxiv.org/abs/2608.08386v1)
- **PDF:** [2608.08386v1.pdf](https://arxiv.org/pdf/2608.08386v1)
- **Authors:** Guoxi Liu, Yuxiao Li, Congrong Ren, Robert Underwood, Xin Liang, Bei Wang, et al.
- **Published:** 2026-08-09
- **Categories:** cs.HC, cs.GR
- **Summary:** Modern scientific simulations generate massive volumes of data, making lossy compression
essential for efficient storage and transmission. However, preserving critical
quantities of interest (QoIs) under lossy compression is inherently data- and task-
dependent, requiring domain scientists to navigate complex trade-offs between
compression ratio and data fidelity. Exploring these trade-offs often involves large
design and evaluation spaces, motivating human-in-the-loop approaches that combine
interactive exploration with quantitative analysis. To address this challenge, we
present FZ-VIS, an interactive framework for human-in-the-loop feature-oriented lossy
compression design and visual analytics. FZ-VIS provides a web-based interface for
rapidly generating and comparing compression configurations, along with integrated
visualization tools for assessing reconstruction fidelity and QoI preservation through
both visual inspection and quantitative metrics. We demonstrate the utility of FZ-VIS
through case studies involving three representative user groups: novice users selecting
compression methods, compressor developers examining internal pipeline behavior, and
domain scientists investigating feature preservation. The case studies show how FZ-VIS
helps users efficiently navigate complex design spaces and make informed decisions that
balance compression performance with application-specific QoI requirements.

### 2026-08-13 - A Browser-Based Gesture-Driven Avatar Interaction Framework for Metaverse Onboarding Environments

- **arXiv:** [2608.11708v1](http://arxiv.org/abs/2608.11708v1)
- **PDF:** [2608.11708v1.pdf](https://arxiv.org/pdf/2608.11708v1)
- **Authors:** Deepti Parachuri, Chhayank Sahu, Sameer Singh Choudhary
- **Published:** 2026-08-12
- **Categories:** cs.HC, cs.GR
- **Summary:** Avatar interaction shapes how engaging and immersive a metaverse experience feels, and
for that interaction to feel natural, avatars need to respond to users without forcing
them through a controller-based interface first. This paper describes a gesture-driven
interaction layer built for a browser-based metaverse onboarding environment, where
users explore a set of virtual rooms as an avatar and interact with embedded video,
document, and quiz content using hand, arm, and head gestures instead of a keyboard or
controller. The system combines real-time gesture recognition (Google MediaPipe) with
two alternative locomotion techniques - hand-raise navigation and in-place walking - so
users can trade off precision against physical immersion depending on the task. The
contribution is the integration, deployment, and evaluation of these techniques as a
single lightweight, web-deployable, controller-free interaction model, assessed through
a structured internal onboarding session with five participants. We report what worked,
what didn't, and the design trade-offs that came out of combining these techniques in
one deployed system.

### 2026-08-14 - Locomotion Variability and User Experience in Smart Wheelchair Human-Robot Interaction

- **arXiv:** [2608.11417v1](http://arxiv.org/abs/2608.11417v1)
- **PDF:** [2608.11417v1.pdf](https://arxiv.org/pdf/2608.11417v1)
- **Authors:** Sean Kille, Adina M. Panchea, Balint Varga, Sören Hohmann
- **Published:** 2026-08-11
- **Categories:** cs.RO, cs.HC
- **Summary:** Human movement is inherently variable, with variability structured according to task
relevance: movements are typically more consistent at task-critical points and more
flexible elsewhere. In human-robot interaction (HRI), however, model-based assistance
strategies commonly assume deterministic human behavior and suppress such variability,
potentially altering how interactions are experienced and lowering sense of agency.
While movement variability is increasingly recognized as functionally meaningful, its
deliberate preservation in assisted interaction, and its consequences for user
experience, remain underexplored. In this paper, we empirically investigate how
different assistance strategies shape human movement variability, task performance, and
subjective interaction experience in a shared control setting. We introduce an autonomy-
supportive shared control strategy that preserves users' natural movement structure.
This approach is evaluated in a user study in which participants push an intelligent
powered wheelchair under three conditions: no assistance, conventional variability-
reducing assistance, and variability-preserving assistance. While task-relevant
performance remained comparable across assisted modes, preserving natural movement
variability led to more favorable interaction experiences. In particular, participants
reported significantly higher perceived agency compared to conventional assistance and
highest perceived usefulness. These findings suggest that variability-aware assistance
can support both performance and user autonomy in physical human-robot collaboration.
More broadly, the results highlight the importance of designing assistive robotic
systems that respect the embodied structure of human movement rather than treating
variability as noise to be neglected or eliminated.

### 2026-08-15 - "I Don't Want My Mental Health App To Give Me Mental Health Barriers": Unpacking The Need For Digital Mental Health Tracking Services With And For The Blind Community

- **arXiv:** [2608.11391v1](http://arxiv.org/abs/2608.11391v1)
- **PDF:** [2608.11391v1.pdf](https://arxiv.org/pdf/2608.11391v1)
- **Authors:** Omar Khan, JooYoung Seo
- **Published:** 2026-08-11
- **Categories:** cs.HC
- **Summary:** Digital mental health (DMH) tracking services promise continuous, personalized support
for well-being, but their design often assumes sighted users. For the blind community,
this assumption produces a distinct pattern of exclusion: services whose accessibility
cannot be evaluated without first paying for them, community features that exclude the
users they purport to support, and interfaces that leave users digitally literate but
functionally blocked. We report on an explanatory sequential mixed-methods study of
blind users' experiences with DMH tracking services in the United States. In the first
phase, 93 legally blind adults completed a survey about their usage patterns, adoption
decisions, and data-agency preferences; in the second, 10 survey respondents
participated in semi-structured interviews. We analyzed closed-ended responses using
descriptive statistics and the Kruskal-Wallis test, and open-ended and interview data
using inductive thematic analysis, interpreting findings through Norman and Skinner's
eHealth Literacy framework. Participants identified mindfulness, sleep, and goal-
tracking services as their most-used categories, but also described recurring exclusion
from the community-support features that other users value most. We argue that the
framework's "computer literacy" dimension is insufficient on its own: many of our
participants possessed the literacy but were blocked from applying it by design choices
that predate the user. We contribute design recommendations for transparent pre-purchase
accessibility evaluation, accessibility-native rather than retrofitted interfaces, and
user-controlled data agency -- recommendations intended not to accommodate blind users
but to design DMH tracking services with them from the start.

### 2026-08-16 - How Children Collaborate within Programmable AR Environments with Co-Located Collaborative Features

- **arXiv:** [2608.11442v1](http://arxiv.org/abs/2608.11442v1)
- **PDF:** [2608.11442v1.pdf](https://arxiv.org/pdf/2608.11442v1)
- **Authors:** Romina Mahinpei, Diya Ajay Hundiwala, Sandy Zhang, Lana Glisic, Andrés Monroy-Hernández
- **Published:** 2026-08-11
- **Categories:** cs.HC
- **Summary:** Programmable augmented reality (AR) environments are emerging as a promising way to
support children's creative learning through embodied interaction with digital
characters and physical space. At the same time, AR systems are increasingly capable of
supporting co-located collaborative experiences. However, little is known about how
children collaborate within programmable AR environments offering co-located
collaborative features. In response, we extended Capybara, an existing programmable AR
application for children, with co-located collaborative features supporting shared
visibility and interaction across devices. We then conducted workshops with 9 children
to examine whether and how collaboration emerges during use. Across our workshops,
collaboration was often lightweight and implicit, emerging through three complementary
forms: parallel play with social awareness, iterative remixing, and spontaneous peer
support. Together, our findings provide insights for designing future child-centered
programmable AR systems that better support co-located collaborative experiences.

### 2026-08-17 - AppLooper: An Agentic Application Engineering Loop for Accountable Release with Virtual-User Feedback

- **arXiv:** [2608.14093v1](http://arxiv.org/abs/2608.14093v1)
- **PDF:** [2608.14093v1.pdf](https://arxiv.org/pdf/2608.14093v1)
- **Authors:** Zihong He, Chen Liang, Hai-Ning Liang
- **Published:** 2026-08-14
- **Categories:** cs.HC
- **Summary:** Much existing research on coding agents organizes application development as an
iterative loop of requirement interpretation, implementation, tool execution,
evaluation, and repair. As these loops run longer, requirements may drift; users may
lose awareness of the current state and rationale for changes; and generated
applications may remain insufficiently grounded in target users' contexts and needs.
Application engineering therefore requires a mechanism connecting owner intent, target-
user experience, development changes, and responsibility for release. We present
AppLooper, a human--coding-agent--virtual-user application engineering loop for
accountable release. An application owner confirms frozen requirements, supplies
feedback, inspects candidates, and retains final release authority. A development agent
produces and revises versioned candidates. A virtual-user agent cohort executes
interface scenarios grounded in target users and contexts of use. Besides, an owner-
intent simulation agent retests only requirements, constraints, and feedback explicitly
confirmed by the owner, abstaining when evidence is insufficient. A testing agent
performs read-only developmental checks by reproducing reported failures, running
existing regression tests, and exercising the current candidate through its browser
interface. The orchestration layer groups the resulting findings and routes them into
development revision, targeted retesting, and owner inspection. AppLooper binds
requirements, feedback sources, interface targets, development changes, retesting
outcomes, owner interactions, and release decisions to specific versions. It thereby
extends sustained coding-agent iteration into a traceable and reviewable lifecycle in
which humans retain final responsibility for release. Source code is available at
https://github.com/ZihongHe/applooper.

### 2026-08-18 - Pluralistic Human-Robot Interaction: Designing for Robot Interaction with Diverse Communities

- **arXiv:** [2608.16049v1](http://arxiv.org/abs/2608.16049v1)
- **PDF:** [2608.16049v1.pdf](https://arxiv.org/pdf/2608.16049v1)
- **Authors:** Raj Korpan
- **Published:** 2026-08-17
- **Categories:** cs.HC, cs.CY, cs.RO
- **Summary:** Social robots are being developed for homes, schools, and other environments where they
will interact with diverse users. While Human-Robot Interaction (HRI) research often
emphasizes natural communication, engagement, personalization, and task success, these
goals do not fully address the social complexity of real-world deployment. This paper
proposes \emph{Pluralistic HRI}, a framework for designing social robots that treat
human diversity as a foundational design concern. The framework brings together
pluralism, civic dialogue, perspective-taking, empathy, intercultural competence,
cultural humility, and moral imagination to guide inclusive, adaptive, and ethically
grounded interaction. We outline how pluralistic HRI can inform design, evaluation, and
deployment in diverse human communities.

### 2026-08-19 - Balancing Safety and Autonomy: Accessibility-Oriented Interventions in Generative AI for Cognitive Impairment

- **arXiv:** [2608.17175v1](http://arxiv.org/abs/2608.17175v1)
- **PDF:** [2608.17175v1.pdf](https://arxiv.org/pdf/2608.17175v1)
- **Authors:** Yibo Meng, Jingruo Chen, Lyumanshan Ye, Bingyi Liu, Zhicong Lu
- **Published:** 2026-08-17
- **Categories:** cs.HC
- **Summary:** Generative AI systems are increasingly used by older adults with cognitive impairment
for everyday tasks such as information seeking, health management, and communication.
While these systems provide flexible, language-based support, their open-ended outputs
introduce risks of over-reliance, misinterpretation, and inappropriate decision-making.
Prior work has focused on usability and adoption, with limited attention to how system
design shapes users' participation in decision-making and the distribution of agency in
care contexts. We present a qualitative study of 45 individuals with cognitive
impairment and their caregivers. We identify five accessibility-oriented mechanisms: AI
Capability Constraint, Human Oversight Embedding, Cognitive Engagement Maintenance,
Human-AI Relationship Regulation, and Risk Transparency and Control, through which
systems structure interaction. These mechanisms both support and constrain users by
redistributing decision-making across users and caregivers. We show that their effects
vary by impairment level: while protective mechanisms support users with severe
impairment, they can restrict autonomy for those with mild impairment. As impairment
progresses, tensions become less visible as user participation diminishes. Our findings
highlight the need for dynamic designs that balance safety and autonomy in AI-supported
care.

### 2026-08-20 - ComponentBench: Diagnosing Component-Level Failures in Computer-Use Agents

- **arXiv:** [2608.18307v1](http://arxiv.org/abs/2608.18307v1)
- **PDF:** [2608.18307v1.pdf](https://arxiv.org/pdf/2608.18307v1)
- **Authors:** Tianchen Guan, Xinlei Lin, Royce Cheng-Yue, Xiangjun Wang, Shuyan Zhou
- **Published:** 2026-08-18
- **Categories:** cs.AI, cs.CL, cs.HC
- **Summary:** Current evaluation of computer-use agents is split between long-horizon workflow
benchmarks and atomic GUI-grounding tests. This leaves an under-instrumented middle
layer: realistic component-centered interactions (e.g., toggle a button set) that are
short enough to diagnose and rich enough to capture the burdens of modern interfaces. We
present ComponentBench, a benchmark and diagnostic pipeline for component-level
evaluation of computer-use agents on modern web UIs. ComponentBench is organized around
a library-agnostic ontology of 97 canonical UI components instantiated as 2,910
programmatically verified tasks across widely used component libraries, paired with
cleaned human reference trajectories that enable evaluation of both task success and
interaction efficiency. Beyond task collection, we introduce a scalable pipeline for
auditing realized structural difficulty after implementation and synthesizing structured
failure analyses across tasks and component families. Evaluating seven models --
GPT-5.4, Gemini 3 Flash, GPT-5.4 mini, GPT-5 mini, Gemini 3.1 Flash-Lite, Qwen3-VL-235B,
and UI-TARS-1.5-7B -- across four observation and action spaces, we show that these
design choices critically impact performance. Within a single shared harness, changing
only the observation and action space shifts task success by more than 30% for the same
model: GPT-5 mini falls from 83.1% with accessibility-tree observations to 48.9% with
coordinate-only Pixel control. Moreover, even the fastest configuration takes 3.7x as
long as the matched human reference, and spatial manipulations that are trivial for
humans continue to challenge current agents.

### 2026-08-21 - Cyber-Physical Systems for Accessibility and Ability Augmentation: Bridging Diverse Communities

- **arXiv:** [2608.19422v1](http://arxiv.org/abs/2608.19422v1)
- **PDF:** [2608.19422v1.pdf](https://arxiv.org/pdf/2608.19422v1)
- **Authors:** Shuchang Xu, Riku Arakawa, Mina Huh, Nandi Zhang, Tianyu Zhang, Wazeer Zulfikar, et al.
- **Published:** 2026-08-19
- **Categories:** cs.HC
- **Summary:** The powerful convergence of wearables, robotics, extended reality, and smart
environments is expanding the design space for cyber-physical systems (CPS) that support
and augment human abilities in daily life. By sensing real-world contexts, modeling user
needs, and providing situated assistance, these systems can improve accessibility for
people with disabilities while enhancing broader human abilities such as perception,
memory, learning, and mobility. However, realizing this potential requires addressing
key challenges in context sensing, user modeling, adaptive interaction, privacy, and
evaluation to ensure that CPS are reliable and effective in real-world contexts. This
workshop will bring together researchers and practitioners across HCI, AI, wearables,
robotics, XR, smart environments, accessibility, and ability augmentation to examine
shared strategies and challenges for designing accessibility- and ability-centered CPS.
Through panel discussions, interactive demos, and mixed-group design activities,
participants will identify recurring design principles, technical challenges, and future
directions for CPS that support and augment human abilities in real-world settings. For
details, please visit: https://cps4all.github.io.

### 2026-08-22 - What Cognitive Accessibility Reveals About Data Visualization

- **arXiv:** [2608.17039v1](http://arxiv.org/abs/2608.17039v1)
- **PDF:** [2608.17039v1.pdf](https://arxiv.org/pdf/2608.17039v1)
- **Authors:** Keke Wu, Jinjuan Heidi Feng, Jonathan Lazar
- **Published:** 2026-08-17
- **Categories:** cs.HC
- **Summary:** Data visualization aims to augment human cognition and make data accessible to diverse
audiences. As data increasingly shapes participation and decision-making across many
domains, there is a growing need to examine whether prevailing assumptions in
visualization adequately reflect the diversity of human abilities, experiences, and
needs. We argue that cognitive accessibility provides a critical lens for examining
these questions and functions as a stress test for visualization theory. Drawing on
cognitive accessibility research and our experiences studying accessible visualization,
we identify three interconnected assumptions that shape visualization research and
practice: assumptions about what forms of cognition visualization supports, how
accessibility is defined and measured, and whose needs and abilities are centered in
design and evaluation. Making these assumptions explicit reveals opportunities to
rethink longstanding approaches and open new directions. Ultimately, we believe that
cognitive accessibility can serve as a catalyst for innovation, expanding what
visualization supports, whom it serves, and the roles it plays in people's lives.

### 2026-08-23 - Designing Human-mediated AI Guidance: Ready Together for Personalized Family Emergency Preparedness

- **arXiv:** [2608.19950v1](http://arxiv.org/abs/2608.19950v1)
- **PDF:** [2608.19950v1.pdf](https://arxiv.org/pdf/2608.19950v1)
- **Authors:** Nini Kurashvili, Yana Ivanchenko, Greta Schiavo, Cansu Koyuturk, Dimitri Ognibene
- **Published:** 2026-08-20
- **Categories:** cs.HC, cs.AI, cs.CY
- **Summary:** Artificial intelligence (AI) systems are increasingly used across domains to provide
personalized information, recommendations, and decision support. However, in some
contexts, AI-generated information may not be suitable for direct delivery to the final
recipient. Instead, it may need to be interpreted, adapted, and communicated by a human
who understands the recipient's needs, emotional state, and situational context. Human-
AI interaction research has given less attention to situations in which a more
knowledgeable human acts as an intermediary between an AI system and a less experienced
or less informed recipient. We introduce the human-mediated AI guidance framework and
explore it through Ready Together, an AI-supported family emergency preparedness system
in which parents mediate AI-generated content for their children. The system is designed
to provide personalized guidance and support parents in making emergency preparedness
more interactive and understandable through guided activities and family-centered
learning. The system design was informed by a qualitative, design-oriented research
process involving semi-structured interviews and co-design activities. Findings
identified challenges in family emergency preparedness, including difficulty discussing
emergencies with children, uncertainty about providing appropriate explanations, and a
preference for interactive learning activities. These findings informed the design of an
interactive prototype, subsequently evaluated through a pilot study and a heuristic
evaluation. Participants responded positively to the personalized recommendations and
practical activities. Preliminary findings suggest that human-mediated AI guidance may
support context-sensitive family preparedness while preserving parents' responsibility
for interpreting, adapting, and communicating AI-generated information.

### 2026-08-24 - From Search Agents to Dissemination Interfaces: Understanding Human Trust in Health Information from Conversational Search

- **arXiv:** [2608.21177v1](http://arxiv.org/abs/2608.21177v1)
- **PDF:** [2608.21177v1.pdf](https://arxiv.org/pdf/2608.21177v1)
- **Authors:** Xin Sun, Rongjun Ma, Xiaochang Zhao, Janne Lindqvist, Jan de Wit, Zhuying Li, et al.
- **Published:** 2026-08-21
- **Categories:** cs.HC
- **Summary:** Large Language Models (LLMs) deployed through Conversational User Interfaces (CUIs) are
transforming health information-seeking by offering immediate, interactive experiences
compared to traditional search engines like Google. However, how trust is influenced by
both the types of search agents and the interface used to disseminate the information
remains underexplored. This research integrates two mixed-methods studies (lab sessions
and interviews) to comprehensively explore trust perceptions in health information
across different search agents and dissemination interfaces. In Study 1 (N=21), we
investigated trust in health information sourced from ChatGPT and Google across three
types of health-related search tasks. Results showed significantly higher trust in
health information from ChatGPT, highlighting the promise of LLM-powered conversational
search. Building on this, Study 2 (N=20) extended the investigation to explore how the
dissemination interface influences trust in LLM-sourced health information by comparing
three interfaces: text-based, speech-based, and embodied, all sourcing from the same
LLM. Findings revealed significant trust variations across the dissemination interfaces.
Interviews from both studies revealed key factors influencing trust in LLM-powered
conversational search, including source credibility, participants' search autonomy, and
prior knowledge as well as the interaction style and modality. Our findings highlight
the potential of LLM-powered conversational search to transform health information-
seeking, underscoring the interplay between the credible search agents and the
thoughtfully designed dissemination interfaces in shaping trust. These insights are
crucial for developing effective, trustworthy LLM-powered health tools to enhance the
health information-seeking experience.

### 2026-08-25 - Beyond the Mirror: Balancing Interaction Modality and Avatar Fidelity in Public 3D Virtual Try-On Systems

- **arXiv:** [2608.23345v1](http://arxiv.org/abs/2608.23345v1)
- **PDF:** [2608.23345v1.pdf](https://arxiv.org/pdf/2608.23345v1)
- **Authors:** Yueqian Guo, Tianzhao Li, Xin Lv
- **Published:** 2026-08-24
- **Categories:** cs.HC
- **Summary:** Virtual Try-On (VTON) systems deployed on large public displays face a dual barrier: the
physical strain of mid-air interaction and the social inhibition caused by public self-
consciousness. This paper presents a real-time 3D avatar system integrating markerless
motion capture with dynamic visual fidelity control to investigate and mitigate both
barriers. Through a dual-study empirical evaluation, we first decoupled physical fatigue
from gesture interaction ($N=20$), demonstrating that interaction fatigue is primarily
driven by visuomotor latency rather than the physical act of gesturing; our optimized
low-latency gesture pipeline achieved usability comparable to touchscreens while
delivering superior immersion and hygiene. Building on these insights, our second study
($N=25$) investigated the "avatar fidelity paradox" via a $2 \times 2$ factorial design
manipulating interaction modality (gestures vs. touch) and visual fidelity
(photorealistic MetaHuman vs. stylized mannequin). Results reveal that while high
fidelity and mid-air gestures independently maximize virtual embodiment ($p < .05$),
their combination elicits the highest social awkwardness. Crucially, low-fidelity
avatars serve as a "psychological mask" that alleviates public embarrassment during
expressive gestures, while mid-air gestures simultaneously act as a compensatory
mechanism to preserve perceived try-on trust despite reduced visual realism. Finally, we
propose a context-aware fidelity framework to balance privacy, immersion, and commercial
trust in public spatial interactions.

### 2026-08-26 - StrokeGuard: A Multi-Agent Guided System for Prehospital Stroke Assessment

- **arXiv:** [2608.24555v1](http://arxiv.org/abs/2608.24555v1)
- **PDF:** [2608.24555v1.pdf](https://arxiv.org/pdf/2608.24555v1)
- **Authors:** Wentao Yang, Zhenye Xu, Ruoyi Li, Musen Zhang, Yao Guo
- **Published:** 2026-08-25
- **Categories:** cs.HC, cs.AI, cs.MA
- **Summary:** Prehospital stroke assessment aims to accurately identify stroke symptoms and make rapid
decisions through standardized procedures within an extremely narrow time window,
thereby saving valuable time for subsequent treatment. In clinical practice, FAST-based
scales are widely used for prehospital stroke assessment by issuing instructions that
guide subjects to perform specific actions to screen facial, arm, and speech functions.
However, in home and community settings, non-clinical users often encounter challenges
such as inaccurate descriptions, incomplete symptom observation, and difficult
operational procedures, which may lead to inaccurate or biased assessment results. To
address these challenges, this paper presents StrokeGuard: a multi-agent guided system
designed for prehospital stroke assessment that makes mobile FAST screening more
standardized and executable. Specifically, to overcome the limitations of traditional
single-agent systems in terms of procedural fault tolerance and user guidance
capability, StrokeGuard adopts a dual-channel agent mechanism that separates formal
assessment (i.e., facial palsy, arm weakness, speech impairment) from procedural support
(e.g., step prompts, error correction, and real-time feedback). It guides the assessment
process through multi-agent collaboration, dual-channel interaction, state-machine
control, and stage-local fallback recovery mechanisms. Stage-specific scoring is
delegated to constrained pretrained video assessment modules, while evidence source
records are integrated with structured report generation. The user evaluation uses
MATES-9, an exploratory scale for measuring user experience in multistep AI-guided
tasks. In a simulated prehospital scenario, StrokeGuard improves the MATES-9 total score
over a paper FAST-style form by 10.83 points, corresponding to a 23.8% relative
increase.

### 2026-08-27 - Are Concept Bottleneck Models Effective as Decision-Support Systems?

- **arXiv:** [2608.25581v1](http://arxiv.org/abs/2608.25581v1)
- **PDF:** [2608.25581v1.pdf](https://arxiv.org/pdf/2608.25581v1)
- **Authors:** Alessandro Bogani, Nicola Debole, Emanuele Marconato, Andrea Pugnana, Katya Tentori, Andrea Passerini
- **Published:** 2026-08-26
- **Categories:** cs.HC, cs.AI
- **Summary:** Concept Bottleneck Models (CBMs) are interpretable-by-design neural networks that detect
human-understandable concepts from the input and use them to generate predictions. By
allowing users to inspect the concepts underlying a prediction and explore how
predictions change under alternative concept configurations, CBMs have emerged as one of
the most prominent approaches to supporting human-AI collaboration. However, user
studies investigating their actual effectiveness as decision-support systems remain
limited. We present two large-scale user studies (N participants = 705, N observations =
6,959) evaluating how concept-based explanations and user interventions on the model's
concepts affect the performance of the human-AI team in two distinct binary
classification tasks. Our results show that CBMs, and particularly their interactive
component, can improve human-AI team accuracy relative to both unaided human performance
and performance with non-interpretable AI support. However, these benefits emerge only
under certain conditions: classification tasks perceived as difficult, easily
identifiable concepts, and active interaction with the model. We also discuss how
inaccurate concept detection may undermine users' trust in the model. Overall, this work
provides practical guidance for the deployment of CBMs as effective decision-support
tools.

### 2026-08-28 - EmoSay: Artificial Intelligence-Driven Text-to-Emotional-Speech System for Affective Communication in Extended Reality

- **arXiv:** [2608.26566v1](http://arxiv.org/abs/2608.26566v1)
- **PDF:** [2608.26566v1.pdf](https://arxiv.org/pdf/2608.26566v1)
- **Authors:** Sikiru Ademola Adewale, Sunday D. Ubur, Nikitha Donekal Chandrashekar, Onyeka Emebo, Denis Gračanin
- **Published:** 2026-08-27
- **Categories:** cs.HC
- **Summary:** While contemporary neural text-to-speech (TTS) systems have achieved high levels of
intelligibility, they frequently lack the emotional nuance required for authentic
affective communication. This limitation is particularly critical in Extended Reality
(XR), where the absence of emotionally expressive audio can diminish user presence and
spatial immersion. We present EmoSay, an Artificial Intelligence-driven Text-to-
Emotional-Speech (TTES) system designed to bridge the semantic-affective gap in
immersive environments. EmoSay modulates a neural synthesis pipeline using discrete
emotional prompts, delivering the output through a Unity-based interface featuring high-
fidelity spatialized audio. The system was evaluated through a comprehensive user study
focusing on perception, engagement, and the subjective sense of empathy. Our results
demonstrate that EmoSay significantly enhances the immersive experience, achieving a
System Usability Scale (SUS) score of 74.76, indicating strong usability and seamless
integration within the XR workflow. Subjective assessments reveal a high degree of
perceived naturalness and a strong positive correlation between emotional expressiveness
and user engagement. Regression analysis identifies vocal naturalness as the strongest
of the tested predictors of user satisfaction, suggesting that EmoSay's affective
prosody helps meet the heightened expectations for realism in immersive settings. This
work contributes a scalable, affect-aware framework for inclusive XR design and
demonstrates the role synthetic emotion can play in fostering human-computer rapport
through voice-first interaction.

### 2026-08-29 - Beyond Harassment: Exploring the Harm Experienced by People with Disabilities in Social Virtual Reality

- **arXiv:** [2608.27390v1](http://arxiv.org/abs/2608.27390v1)
- **PDF:** [2608.27390v1.pdf](https://arxiv.org/pdf/2608.27390v1)
- **Authors:** Xinran Adeline Li, Kexin Zhang, Yuhang Zhao, Yaxing Yao
- **Published:** 2026-08-27
- **Categories:** cs.HC
- **Summary:** People with disabilities (PWD) are increasingly engaging in social virtual reality (VR)
platforms, where immersive and embodied interactions can intensify negative experiences.
While prior work has examined harassment in VR, little is known about the harms
experienced by PWD and the perceived severity associated with different harassment and
disability types. Unlike harassment, which represents behaviors, harm is more critical
to designing effective protections, as it reflects the consequences and impact; the
realism of VR and the vulnerability resulting from disability identity can further
amplify such impact. To characterize and model harms for PWD, we conducted a literature
review, followed by an online survey with 67 PWD to understand participants' harassment
experiences and resulting harms in social VR. We identified 19 types of harm in 5
categories, and reported the severity perception of each type of harm. Finally, we
analyzed our results from the critical disability theory perspective, summarized the
uniqueness of harm in social VR, and discussed design implications for specialized
safety mechanisms that mitigate harm for PWD.

### 2026-08-30 - Comparative Evaluation of 3D Reconstruction Methods for Immersive Visualization of Laboratory Objects

- **arXiv:** [2608.27301v1](http://arxiv.org/abs/2608.27301v1)
- **PDF:** [2608.27301v1.pdf](https://arxiv.org/pdf/2608.27301v1)
- **Authors:** Brian De La Cruz, Aaron Y. Zhao, Maitrey Gramopadhye, Sawyer J. Lazar, Xianming Tan, Daniel Szafir, et al.
- **Published:** 2026-08-27
- **Categories:** cs.GR, cs.CV, cs.HC
- **Summary:** In this study, we examined whether current 3D reconstruction methods can support the
creation of realistic holographic representations of laboratory objects for educational
use. In this regard, we compared four approaches: photogrammetry, a neural radiance
field (NeRF)-based method, Gaussian splatting, and LiDAR. These methods were used to
generate holographic models of common laboratory items and their fidelity was evaluated
by graduate students. Participants assessed the models for shape, color, texture, and
visual defects using a repeated-measures design. Across objects, the NeRF-based method
produced the most consistently high-fidelity representations, particularly for
transparent, reflective, or low-texture items that were difficult to capture with other
approaches. Shape and color were generally reproduced more successfully than texture,
suggesting that some visual properties remain more challenging to represent accurately
in educational holograms. Beyond identifying the strengths and limitations of each
reconstruction method, the study demonstrates a practical workflow for creating
immersive learning objects that may support pre-laboratory preparation, spatial
reasoning, and student engagement in AR/MR-based educational environments. These
findings offer design-relevant insights for educators and researchers developing
immersive digital learning experiences.

### 2026-08-31 - Deceptive Patterns as a Sociotechnical Phenomenon: Review, Catalog, and Discussion

- **arXiv:** [2608.27684v1](http://arxiv.org/abs/2608.27684v1)
- **PDF:** [2608.27684v1.pdf](https://arxiv.org/pdf/2608.27684v1)
- **Authors:** Luiz Adolpho Baroni, Alisson Puska, Roberto Pereira
- **Published:** 2026-08-27
- **Categories:** cs.HC
- **Summary:** Background: Deceptive patterns are interface design strategies aimed at misleading users
or favoring specific interests, compromising user experiences and ethical privacy
principles. These patterns involve exploit different issues of the interaction between
humans and technology, revealing gaps in the scientific literature regarding their
understanding and working mechanisms. Purpose: This research characterizes deceptive
patterns as a sociotechnical phenomenon, integrating human and technical dimensions
while offering a self-explainable interactive catalog to raise awareness among users and
designers. Methods: To characterize deceptive patterns as a sociotechnical phenomenon, a
systematic literature review in Computer Science was conducted, and the Semiotic
Framework was applied to analyze and organize the sociotechnical aspects of identified
patterns in an integrated manner. An exploratory evaluation of the interactive catalog
was conducted, combining heuristic evaluation and focus group. Results: The research
identified multiple deceptive patterns in scientific literature. Analysis revealed that
existing studies frequently addressed specific aspects of patterns, such as typologies
or effects, and do not focus on sociotechnical issues. The exploratory evaluation
suggested that the self-explainable catalog is useful and easy to use, with potential to
inform users and promote awareness regarding the deceptive patterns existence and
functioning. Conclusion: The study contributes to an informed understanding of deceptive
patterns, highlighting the need for an approach that integrates human and technical
dimensions. The self-explainable catalog is a promising tool to inform and promote
awareness about the topic. By exposing the risks and mechanisms of these patterns, the
research seeks to promote awareness among users and designers towards ethical interface
design practices.

### 2026-09-01 - User Experience in Human-Machine Interaction: Insights from Field Studies in Autonomous Mobility

- **arXiv:** [2608.30526v1](http://arxiv.org/abs/2608.30526v1)
- **PDF:** [2608.30526v1.pdf](https://arxiv.org/pdf/2608.30526v1)
- **Authors:** Helen Schneider, Svetlana Pavlitska, J. Marius Zöllner
- **Published:** 2026-08-31
- **Categories:** cs.HC
- **Summary:** Autonomous vehicles (AVs) promise safer, cleaner, and more inclusive mobility, yet
large-scale adoption is hindered by user acceptance rather than by technical challenges.
Prior studies on acceptance and user experience largely rely on surveys, simulators or
Wizard-of-Oz setups, often over-representing technologically enthusiastic participants
and focusing on drivers instead of passengers. We address this gap with real-world field
studies with AVs in real traffic, totaling 144 participants. Using multi-modal sensing,
we evaluated EGG, heartbeat, breathing, camera and voice signals for affect inference in
combination with vehicle data. Our results show that breathing, camera and voice
measurements are reliable and pratical in naturalistic passenger contexts. We further
contribute a validated study protocol, a self-assessment app for real-time assessment
during human-machine interaction, and a tailored questionnaire to capture participant
attitudes towards AVs. By grounding UX evaluation in real-world contexts, this work lays
a foundation for user-centered design of autonomous mobility systems and robotics in
general. Our work bridges the gap between affective computing and technical
implementation of autonomous vehicles.

### 2026-09-02 - Evaluating Usability in Biomedical Visualization: Rethinking Heuristic Evaluation for Spatial Omics and Multidisciplinary Research Platforms

- **arXiv:** [2609.01569v1](http://arxiv.org/abs/2609.01569v1)
- **PDF:** [2609.01569v1.pdf](https://arxiv.org/pdf/2609.01569v1)
- **Authors:** Yulia A. Levites Strekalova, Rachel Liu Galvin, Jessica M. Ray, Samuel P. Border, Mishal Khan, Samantha Hoffman, et al.
- **Published:** 2026-09-01
- **Categories:** cs.HC
- **Summary:** Introduction: Clinical research informatics (CRI) platforms support biomedical discovery
by integrating advanced computational tools into research workflows. Emerging
technologies such as spatial omics and AI-enabled imaging expand research capabilities
but introduce complex interfaces that increase cognitive burden and alter established
analytical processes. Traditional usability frameworks identify general usability issues
but often miss challenges specific to high-dimensional biomedical data. Methods: We
conducted two complementary studies involving 39 participants to evaluate conventional
usability heuristics and identify CRI-specific criteria. Study 1 included 19
undergraduates completing interactive tasks, and Study 2 involved 20 clinical
professionals completing an asynchronous hierarchical task framework. Observational and
interview data were analyzed using deductive coding based on standard usability
heuristics and emerging CRI-specific themes. Results: Simultaneous presentation of
complex data overlays and analytical tools overwhelmed users, particularly those with
limited spatial-omics experience. Participants relied on trial-and-error exploration and
struggled with unlabeled tools in data-rich environments. Feedback indicated that users
benefit from phased onboarding, contextual guidance, and progressive feature
introduction rather than immediate access to all functionality. Discussion: High-
dimensional research platforms require domain-specific usability criteria beyond
traditional frameworks. We propose three specialized heuristics: Active Parameter
Transparency, Point-of-Use Guidance, and Phased Feature Disclosure. These heuristics
help developers manage complexity, provide contextual support, and improve accessibility
for multidisciplinary research teams.

### 2026-09-03 - Better Situational Awareness in AR-HRC? A Comparative Study of Augmented Reality and Mobile Interfaces for Human-Robot Collaboration

- **arXiv:** [2609.01461v1](http://arxiv.org/abs/2609.01461v1)
- **PDF:** [2609.01461v1.pdf](https://arxiv.org/pdf/2609.01461v1)
- **Authors:** Zhehan Qu, Christian Fronk, Jaewoong Jeong, Pavel Manakhov, Maria Gorlatova
- **Published:** 2026-09-01
- **Categories:** cs.HC
- **Summary:** Augmented reality (AR) facilitates human-robot collaboration (HRC) by enabling in-situ
spatial visualizations of the robot and the joint task. However, in safety-critical HRC
scenarios such as search-and-rescue, spatial visualizations may also reshape visual
attention in ways that create competing situational awareness (SA) demands, potentially
introducing new safety concerns. While prior AR-HRC work suggests potential benefits for
SA, rigorous evaluations that jointly consider robot and environmental awareness across
multiple levels of SA remain limited. We address this through a between-subjects study
with 30 participants comparing custom AR and mobile interfaces presenting equivalent
information, measuring robot and environmental SA with the Situation Awareness Global
Assessment Technique (SAGAT) across all three levels, with concurrent eye tracking to
identify the attentional mechanisms underlying any SA differences. Both interfaces
achieved high usability; relative to the mobile baseline, AR improved perception-level
awareness of the robot but yielded no gains in higher-level robot awareness or in
environmental awareness at any level. Gaze analysis explained this: AR freed attention
from the map, but that attention was re-invested in the conformal visuals rather than
the physical environment. Freeing the eyes from a screen is not the same as directing
them to the world, a distinction AR interfaces for safety-critical HRC must design
around.

### 2026-09-04 - ReRoom: Blending Virtual and Physical Contexts for In Situ Room Planning in Mixed Reality

- **arXiv:** [2609.03596v1](http://arxiv.org/abs/2609.03596v1)
- **PDF:** [2609.03596v1.pdf](https://arxiv.org/pdf/2609.03596v1)
- **Authors:** Hongliang Yang, Yanjing Xu, Anhang Zhang, Hui Ye, Pengfei Xu
- **Published:** 2026-09-03
- **Categories:** cs.GR, cs.HC
- **Summary:** Planning a real domestic space is an in situ authoring process: users evaluate candidate
layouts at true scale, refine their intent, and carry accepted decisions into later
iterations. Existing approaches either separate layout editing from the physical room or
provide limited support for evaluating and refining whole-room proposals in situ. We
present ReRoom, a mixed-reality system for in situ room-layout authoring. ReRoom
presents a shared layout state through a virtual room proxy spatially registered to the
target room, allowing interaction and layout generation to remain grounded in the
physical context. Users refine the current proposal through direct manipulation or
language and preserve accepted placements, allowing each generated update to continue
the same evolving design. To balance layout quality with generation efficiency, ReRoom
uses a skill-guided layout agent whose room-layout design skill operationalizes three
principles that we formulate by synthesizing established interior-design guidance for
real-room layout generation. The skill grounds these principles in a normalized
representation of the scanned room and reusable geometric checks. Evaluations show that
ReRoom produces high-quality layouts for non-rectangular rooms, while its in situ
workflow improves the room-planning experience over an otherwise equivalent off-site VR
workflow. Code will be released upon acceptance of the paper.

### 2026-09-05 - RecalibrateGPT: AI Fatigue Resilient Conversational Interfaces

- **arXiv:** [2609.00506v1](http://arxiv.org/abs/2609.00506v1)
- **PDF:** [2609.00506v1.pdf](https://arxiv.org/pdf/2609.00506v1)
- **Authors:** Nikhil Wani
- **Published:** 2026-09-01
- **Categories:** cs.HC, cs.AI
- **Summary:** Large language models are powerful, but their interfaces often devolve into a type
$\rightarrow$ read $\rightarrow$ retype loop, creating conversational AI fatigue,
cognitive load, and eventual task abandonment. To mitigate this, we present
RecalibrateGPT, a system introducing five cross-turn operators (Anchor, Replay, Delta,
Scope, and Steer) that each target a distinct fatigue type, recalibrating LLM responses
through a structured panel by acting on the full conversation history with a single
click. Users invoke these operators through the AssistiveButton in one of three operator
palette layouts: Vertical, Arc, or Tablet. We conducted two pilot studies with the same
12 advanced LLM users. An initial formative qualitative study identifies a taxonomy of
four fatigue types (retyping, scanning, decision paralysis, and context drift) and
derives two design objectives for RecalibrateGPT. A follow-up quantitative evaluation
finds it reduces perceived cognitive workload by half (NASA-TLX = 2.7) at high perceived
usability (SUS = 86.5), suggesting AI fatigue is not just a model-quality issue but an
interaction-flow cost that interfaces can remove.

### 2026-09-06 - Making Gender-Inclusive Practices Actionable: Evaluating a Research-Informed Computing Education Toolkit

- **arXiv:** [2609.03936v1](http://arxiv.org/abs/2609.03936v1)
- **PDF:** [2609.03936v1.pdf](https://arxiv.org/pdf/2609.03936v1)
- **Authors:** Alina Berry, Susan McKeever, Brenda Murphy, Sarah Jane Delany
- **Published:** 2026-09-03
- **Categories:** cs.CY, cs.HC
- **Summary:** The persistent gender imbalance in computing remains a global concern, and universities
offer a key part of the pipeline to address it. Although research has identified
practices that support under-represented student groups, translating this evidence into
actionable guidance remains challenging. This paper first presents a novel web- based
toolkit (TechMate) designed to address this gap by helping computing educators implement
gender- inclusive initiatives through practical research-informed guidance. The toolkit
defines over 25 actions, ranging from operational to strategic, and provides case
studies and implementation resources. Second, this work reports on the evaluation of
TechMate, capturing educators first impressions of its usefulness and usability through
authentic tasks, and eliciting unanticipated insights about structural barriers to
gender-inclusive practice in computing higher education. Eighteen computing educators of
varying seniority from eight universities in Ireland assessed the toolkit using nine
research-driven attributes: four usefulness measures (novelty, relevance,
trustworthiness, actionability) and five usability measures (effectiveness, aesthetics,
navigation, terminology, user satisfaction). Data was analysed using mixed methods:
deductive coding, quantitative sentiment scoring, and inductive thematic analysis.
Educators rated TechMate highly for user satisfaction and praised its novelty and
trustworthiness, with over 60% of participants reporting positively on all attributes,
suggesting that research -informed tools can be designed for real-world use. Thematic
analysis highlighted other challenges, including women students isolation, institutional
resistance to change, and the scarcity of women role models, while also surfacing
proposed solutions such as leveraging student ambassadors and fostering supportive
learning environments.

### 2026-09-07 - MIVAIS: A Study Environment for Multi-Agent Mixed-Initiative Visual Analytics Applications

- **arXiv:** [2609.04983v1](http://arxiv.org/abs/2609.04983v1)
- **PDF:** [2609.04983v1.pdf](https://arxiv.org/pdf/2609.04983v1)
- **Authors:** Tobias Stähle, Simon Schneider, Rita Sevastjanova, Mennatallah El-Assady
- **Published:** 2026-09-04
- **Categories:** cs.HC, cs.MA
- **Summary:** Mixed-initiative Visual Analytics (VA) systems empower human users by interleaving human
intuition with software agents and their machine intelligence. However, the development
and rigorous evaluation of such systems remain constrained by engineering overhead.
Developers must, e.g., implement complex, low-level state synchronization to manage
asynchronous agent behaviors, while researchers struggle to capture the multimodal
provenance required to study and evaluate human-AI collaboration. We present MIVAIS, a
dual-layered research platform designed to abstract the structural complexities of
mixed-initiative VA. First, it contributes a computational Infrastructure that
standardizes human-software agent interaction, state synchronization, and communication
between the agents. Second, it provides a declarative Study Environment that
automatically logs multimodal human-AI telemetry - including application/system state,
screen capture, audio, and additional sensor data - enabling seamless, in-situ user
studies and post-session analysis. We technically validate our infrastructure by
replicating three state-of-the-art systems (Podium, Voyager 2, and ProactiveVA).
Furthermore, we evaluate the framework's expressiveness and efficiency through expert
case studies with HCI and VA researchers, demonstrating how MIVAIS effectively lowers
the barrier to prototyping and evaluating intelligent, co-adaptive interfaces.

### 2026-09-08 - PlanePivoting: Exploration and Optimization of Gaze-Mouse Cursor Alignment for Spatial Object Translation

- **arXiv:** [2609.03665v1](http://arxiv.org/abs/2609.03665v1)
- **PDF:** [2609.03665v1.pdf](https://arxiv.org/pdf/2609.03665v1)
- **Authors:** Jinwook Kim, Sangmin Park, Jihyeon Lee, Sang Ho Yoon, Jeongmi Lee
- **Published:** 2026-09-03
- **Categories:** cs.HC
- **Summary:** As XR matures into a ubiquitous computing platform, the disconnect between 2D and 3D
input modalities remains a critical barrier to seamless workflow. Frequent transitions
between the mouse for 2D precision and hand gestures for 3D manipulation induce
significant physical fatigue and cognitive load. To address this, we introduce
PlanePivoting, a multimodal interaction technique that extends standard mouse input into
3D space by leveraging gaze-mouse alignment. This technique dynamically modulates the
translation plane based on the spatial overlap between the gaze and mouse cursor,
eliminating the need for physical input modality switching. To systematically explore
the foundational design space of gaze-mouse coordination and optimize key variables, we
conducted a user study comparing PlanePivoting with a standard 3D Gizmo interface across
two translation mapping profiles and two gaze cursor apertures. Results demonstrate that
PlanePivoting outperforms the Gizmo on efficiency metrics while maintaining comparable
precision and yielding higher subjective satisfaction. This study demonstrates the
potential of gaze-mouse alignment for efficient spatial manipulation between 2D and 3D
environments.

### 2026-09-10 - Designing for Healthy, Affordable, and Sustainable Human-HVAC Interactions for Heating in Smart Homes

- **arXiv:** [2609.07936v1](http://arxiv.org/abs/2609.07936v1)
- **PDF:** [2609.07936v1.pdf](https://arxiv.org/pdf/2609.07936v1)
- **Authors:** Delong Korus-Du
- **Published:** 2026-09-07
- **Categories:** cs.HC, cs.CY, cs.MM, cs.SI
- **Summary:** As geopolitical tensions, energy crises, and energy-intensive AI infrastructure
intensify concerns about demand, affordability, and resilience, communities increasingly
encounter these challenges through everyday energy practices, particularly winter
heating. Against this background, the doctoral exposé, "Designing Human-HVAC Interaction
for Healthy, Affordable, and Sustainable Heating in Smart Homes", is structured around
four chapters. First, a multidisciplinary literature review defines and positions Human-
HVAC Interaction, focusing on heating in smart homes. Second, longitudinal living lab
studies with design probes examine everyday heating practices, thermal comfort, and
indoor environmental quality, with attention to thermally vulnerable groups such as
older adults, pregnant or menopausal women, parents with infants, and people affected by
allergies or airborne pollutants. Third, a VR-based smart home demonstrator explores how
heating and IEQ scenarios can be prototyped and evaluated as a virtual living lab, while
critically examining the limits of representing bodily indoor climate conditions through
VR. Fourth, follow-up design studies examine how VR-based insights can be translated
into physical-digital prototypes that combine digital fabrication, distributed
environmental sensing, and diverse interface forms for critical heating and IEQ
contexts. The thesis aims to contribute a design-oriented understanding of Human-HVAC
Interaction by building from a multidisciplinary literature review to empirical living
lab and co-design studies, VR-based prototyping, and physical system development,
examining how smart home users make sense of, negotiate, and respond to smart HVAC
system.

### 2026-09-11 - AI Soccer Analyst: Stage-Aware and Verifiable Human-AI Collaboration for Soccer Data Analysis

- **arXiv:** [2609.11224v1](http://arxiv.org/abs/2609.11224v1)
- **PDF:** [2609.11224v1.pdf](https://arxiv.org/pdf/2609.11224v1)
- **Authors:** Calvin Yeung, Keisuke Fujii
- **Published:** 2026-09-10
- **Categories:** cs.HC, cs.AI
- **Summary:** Sports data analysts translate domain questions into insights by combining computation
with sport-specific domain expertise. Large language models ease programming, but
prompt-to-report workflows may obscure decisions and evidence. We present AI Soccer
Analyst, a mixed-initiative system with revisable stages: Data Understanding, Problem
Definition, Structured Planning, Execution, Evidence-Grounded Reporting, and Interaction
and Refinement. A formative study with five analysts first informed design goals for
automation, verifiability, human control, and accessibility. Subsequently, a task-based
evaluation with 16 participants combined system logs, retained artifacts, ratings, and
open responses; 33 of 48 tasks met the operational completion criteria. Exploratory
tests supported favorable participant perceptions of completed-task output quality, task
achievement, reliability, and verifiability after Holm correction. Interaction records
showed domain knowledge emerging through clarification, planning, and refinement. These
findings position stage-aware human-AI collaboration as a practical approach for
producing inspectable, revisable, and verifiable analyses while retaining domain-expert
involvement in consequential decisions.

### 2026-09-16 - Towards Scalable Measurement of Durable Skills

- **arXiv:** [2609.15864v1](http://arxiv.org/abs/2609.15864v1)
- **PDF:** [2609.15864v1.pdf](https://arxiv.org/pdf/2609.15864v1)
- **Authors:** Amir Globerson, Amy Keeling, Anisha Choudhury, Anna Iurchenko, Aviad Segal, Avinatan Hassidim, et al.
- **Published:** 2026-09-14
- **Categories:** cs.HC
- **Summary:** Durable skills, such as collaboration, creativity and critical thinking, are
instrumental to success in the modern workforce. Yet, measuring these skills remains a
persistent challenge. Moreover, because what is not measured is often not taught, these
skills are often overlooked in mainstream educational curricula. Designing effective
assessments for these skills necessitates balancing two often-conflicting requirements:
ecological validity and psychometric rigor. On the one hand, the assessment environment
should emulate natural real-world human interaction between humans. On the other hand,
it should be scalable, controllable and reproducible. Here we argue that LLMs can be
used to better capture both of these aims. Concretely, we develop a framework where the
subject converses with AI teammates in a way that resembles human-human interaction for
authenticity, while also offering the psychometric control required for informative and
robust assessment. Importantly, the AI participants not only act as teammates but also,
in an "Executive LLM" setup, steer the conversation towards eliciting a high density of
observable evidence for skill proficiency. We complement this with an AI evaluator that
can be used to measure skill proficiency in such interactions. We evaluate our
assessment protocol based on transcripts of interactions of human participants with our
AI framework, for multiple durable skills. For the skill of creativity, we further
demonstrate the efficacy of an autorater for evaluating complex tasks performed by real
students. Our analysis shows that the use of the Executive LLM significantly increases
elicited evidence and that LLM-automated scoring of conversations largely agrees with
that of expert annotators. This research demonstrates the utility of orchestrated LLMs
approaches for measuring complex social and cognitive constructs in a scalable and
controllable manner.

### 2026-09-28 - Listening and Mirroring: The Effects of Verbal Attunement and Behavioral Mimicry on Social and Empathic Perceptions of Embodied AI Agents in VR

- **arXiv:** [2609.27246v1](http://arxiv.org/abs/2609.27246v1)
- **PDF:** [2609.27246v1.pdf](https://arxiv.org/pdf/2609.27246v1)
- **Authors:** Nathalia Gomez, Haig Shamlian, Omar Khan, Tiffany D. Do
- **Published:** 2026-09-23
- **Categories:** cs.HC, cs.AI
- **Summary:** As embodied agents take on increasingly social and relational roles in VR, visual
realism and embodiment alone may be insufficient; users must also perceive these agents
as emotionally attuned, supportive, and humanlike. Prior work suggests that verbal
attunement and nonverbal mimicry can each improve users' social evaluations of embodied
agents. However, behavioral mimicry has largely been studied outside of real-time,
conversational AI interactions, leaving limited understanding of how users respond when
an agent simultaneously generates contextually responsive dialogue and adapts its
nonverbal behavior during an immersive conversation. To address this gap, we developed
an embodied AI counselor that combines conversational AI with real-time facial-
expression and posture mimicry, while producing either verbally attuned or neutral
responses. We evaluated the system in a 2 X 2 within-subjects study with 20
participants, manipulating verbal attunement and behavioral mimicry. Results showed that
verbal attunement was the most reliable driver of perceived empathy. Behavioral mimicry
showed a marginal relationship with perceived humanness, while greater mimicry exposure
showed preliminary, exploratory positive associations with empathy, positivity, and
humanness, particularly among female participants. Together, these findings show that
multimodal synchrony is not a simple additive strategy for designing empathic
conversational agents in VR and underscore the need to consider how verbal and nonverbal
behaviors are combined during real-time interaction.

### 2026-09-29 - When the Environment Becomes the Interface: Multisensory Environmental Interfaces for Human-AI Interaction in Autonomous Vehicles

- **arXiv:** [2609.32604v1](http://arxiv.org/abs/2609.32604v1)
- **PDF:** [2609.32604v1.pdf](https://arxiv.org/pdf/2609.32604v1)
- **Authors:** Keqi Chen, Runjia Tan, Xinyi Fu, Shanhe Lou, Kwan Min Lee, Chen Lv
- **Published:** 2026-09-26
- **Categories:** cs.HC
- **Summary:** As AI increasingly assumes operational control, human-computer interaction is shifting
from operating systems through explicit interfaces to inhabiting intelligent
environments. This raises a fundamental question: when users no longer directly
manipulate a system, what mediates their relationship with intelligent technologies? We
introduce environmental interfaces: designed environmental conditions that shape human-
AI relationships through ambient, holistic, and evaluative pathways rather than explicit
functional interaction. Using autonomous vehicle cabins as a revealing context, we
conducted a within-subject experiment with 24 participants (216 observations),
manipulating lighting and scent in a simulated autonomous driving environment. Three
findings emerged. First, perceived atmosphere accounted for 66.5% of the variance in
overall journey experience, showing that environmental conditions can function as an
interface rather than merely a supporting design element. Second, multisensory
processing followed a hierarchical architecture: individual sensory appraisals were
initially independent, while cross-modal integration emerged during higher-order
environmental evaluation. Third, olfactory stimuli influenced affective responses and
experience evaluation more strongly than visual stimuli, challenging the visual
dominance of automotive interaction design. Environmental quality and sensory congruency
also predicted trust in the autonomous system, suggesting that passengers may use
environmental cues as proxy signals when direct assessment of AI competence is
difficult. These findings establish environmental interfaces as a distinct interaction
modality and point to a broader transition from designing interfaces for operating
intelligent systems to designing environments for inhabiting them.

### 2026-09-30 - A Task-Driven Framework for Multiscale Ocean Flow Dynamics through Integrated Simulation and Visualization

- **arXiv:** [2609.37964v1](http://arxiv.org/abs/2609.37964v1)
- **PDF:** [2609.37964v1.pdf](https://arxiv.org/pdf/2609.37964v1)
- **Authors:** James Kress, Jithendra Nadimpalli, Shehzad Afzal, Sohaib Ghani, Ibrahim Hoteit
- **Published:** 2026-09-29
- **Categories:** cs.HC
- **Summary:** Internal waves are large-amplitude gravity waves that occur below the ocean surface and
propagate along interfaces separating water layers of different densities. Understanding
their generation, propagation, and evolution is essential, as these waves play a vital
role in the ocean system by contributing to nutrient transport, biological productivity,
and the transfer of energy across the ocean and continental shelf. Domain scientists use
high-resolution numerical ocean models, to study internal-wave dynamics and associated
coastal and nearshore processes on hybrid computational grids. These models generate
large-scale, three-dimensional spatiotemporal datasets that capture internal wave flow
behavior and interactions with multiple ocean variables. These datasets are generally
analyzed using command-line tools with limited interactivity. To address these
challenges, we in collaboration with domain scientists designed a task-driven
visualization methodology for analyzing multiscale, multivariate flow data on hybrid
grids. The framework incorporates a hybrid-grid volumetric reconstruction method,
enabling continuous 3D analysis and a coordinated multi-view design that supports
interactive exploration of complex flow structures. An insight-based evaluation with
domain experts demonstrates that the system enables the identification of previously
difficult-to-observe phenomena, including transverse wave propagation, energy transport
pathways, and shoaling-driven mixing. Beyond the application domain, our contributions
provide generalizable techniques and design principles for visual analysis of
multiscale, multivariate flow data on irregular grids.

### 2026-10-01 - Conversational Capture: A Trajectory-Level Framework for Evaluating Generative Engine Optimization in Multi-turn Human-Agent Interaction

- **arXiv:** [2609.40069v1](http://arxiv.org/abs/2609.40069v1)
- **PDF:** [2609.40069v1.pdf](https://arxiv.org/pdf/2609.40069v1)
- **Authors:** Junwei Yu, Jieyu Zhou, Mufeng Yang, Yepeng Ding, Hiroyuki Sato
- **Published:** 2026-09-30
- **Categories:** cs.HC, cs.IR
- **Summary:** Generative Engine Optimization (GEO) shapes content to increase its likelihood of being
cited by answer engines built on retrieval-augmented large language models. GEO is
typically evaluated as a single-turn property: for a fixed query, an evaluator measures
a source's visibility in one answer. We argue that the single answer is an inadequate
unit of analysis. Human-agent information seeking forms a closed loop: the agent's
answer changes the user's beliefs and therefore the next question, which in turn
determines what the agent retrieves. We introduce conversational capture, a phenomenon
in which a source cited early becomes substantially more likely to be cited again.
Capture operates through a machine-side channel, history-conditioned retrieval, and a
human-side channel, follow-up questions directed toward the captured source. We
formalize the interaction as a two-layer closed-loop system and derive trajectory-level
constructs: cumulative conversational visibility; a direct/feedback decomposition of
trajectory gain; a nested split of the feedback term into machine-side and human-side
channels; a capture coefficient; a compounding ratio; and a misranking diagnostic. Using
reinforcement-process (Pólya-urn) theory, we prove that the feedback term is zero under
single-turn evaluation and that GEO's cumulative payoff grows superlinearly with
conversation length while capture develops. A model-derived illustration shows that the
feedback term can exceed the direct term, the compounding ratio exceeds two within ten
turns, and single-turn and trajectory rankings agree only weakly (Kendall's $τ= 0.4$).
We connect the human channel to information foraging, trust calibration, and Bayesian
persuasion, and discuss design implications for answer engines.

### 2026-10-02 - SPHERE: Adaptive VR Indoor Scene Generation via LLM-Enhanced Spatial Preference Learning and Human-in-the-Loop RL

- **arXiv:** [2610.02023v1](http://arxiv.org/abs/2610.02023v1)
- **PDF:** [2610.02023v1.pdf](https://arxiv.org/pdf/2610.02023v1)
- **Authors:** Hyeonmin Lee, Zheng Wei, Kyungmin Kwon, Jumin Seo, Jiwon Park, Hayoung Oh
- **Published:** 2026-10-01
- **Categories:** cs.AI, cs.HC
- **Summary:** While Large Language Models (LLMs) advance 3D indoor scene synthesis, current pipelines
fail to retain user-specific preferences across sessions, making immersive authoring a
repetitive and physically fatiguing process. We present SPHERE, an adaptive VR
generation framework that transforms isolated synthesis into continuous human-AI co-
creation. SPHERE extracts persistent spatial preferences from natural multimodal
interactions (speech and controller edits). To ensure geometric resilience against
spatial distortions, it abstracts these raw edits into hierarchical constraints modeling
both local functional and global topological contexts. Furthermore, a human-in-the-loop
reinforcement learning mechanism dynamically updates retrieval policies based on the
user's final edited scenes. A mixed-design user study ($N=42$) and an offline ablation
demonstrate that SPHERE significantly reduces corrective edits and physical demand,
preventing bias toward shallow object-level traits to yield geometrically resilient,
profile-aligned layouts. Ultimately, SPHERE demonstrates how capturing demonstrated
spatial logic enables controlled spatial adaptation, establishing a reliable, governed
human-AI collaboration framework for immersive authoring. Project page and source code
will be available at: https://github.com/hyeonmin11/SPHERE

### 2026-10-04 - LeanSide: A Formally Verified Co-Reasoning System for Natural-language Proofs

- **arXiv:** [2610.00760v1](http://arxiv.org/abs/2610.00760v1)
- **PDF:** [2610.00760v1.pdf](https://arxiv.org/pdf/2610.00760v1)
- **Authors:** Chenjun Guo, Manooshree Patel, Arnav Mehta, Krishiv Kothari, Thomas Lu, Niels Voss, et al.
- **Published:** 2026-09-30
- **Categories:** cs.HC
- **Summary:** Large language models are increasingly used as collaborators on deductive-reasoning
tasks, but their outputs can hallucinate or pull users away from intended reasoning.
Formal proof assistants provide machine-checked verification, but have a steep learning
curve and require more granular reasoning than human written proofs. We explore an
interface that combines these strengths, allowing users to write and revise free-form
natural-language proofs while a verified backend checks their reasoning and returns
feedback at the user's granularity. We study this interface in the context of
undergraduate mathematics education by developing LeanSide, a formally verified co-
reasoning system, which auto-formalizes student reasoning into Lean and informalizes
verifier output into understandable feedback. We conducted user studies through
classroom deployment and analyzed which system properties helped students make progress
and which caused them to get stuck. We use these findings to derive design implications
for using a formally verified backend in human-AI co-reasoning systems.

### 2026-10-06 - DataWeave: Deploying Human-LLM Analytics for Exploratory Structured Data Analysis

- **arXiv:** [2610.02679v1](http://arxiv.org/abs/2610.02679v1)
- **PDF:** [2610.02679v1.pdf](https://arxiv.org/pdf/2610.02679v1)
- **Authors:** Raquib Bin Yousuf, Harith Laxman, Vitaliy Shkremetko, Eunice Son, Shambhavi Verma, Brian O'Leary, et al.
- **Published:** 2026-10-02
- **Categories:** cs.AI, cs.HC
- **Summary:** Data journalism, the practice of using data analysis to surface newsworthy stories,
depends increasingly on the ability of reporters and investigative journalists to
uncover trends, disparities, and accountability narratives. In practice, exploring large
structured datasets remains slow and brittle: journalists must navigate hundreds of
variables across many datasets over years, understand data coding conventions, and write
non-trivial analysis code while hypotheses evolve. Although LLMs are often touted as
"ask in English, get SQL/answers," real newsroom workflows expose recurring failures,
e.g., schema mismatches and drift, misread domain semantics and units, and silent
assumptions. We present DataWeave, a system that addresses these needs by combining
conversational interaction, schema grounding, analytical planning, and executable query
generation to support exploratory analysis over structured data. Rather than treating
LLMs as autonomous answer engines, DataWeave frames them as interactive partners whose
outputs can be inspected, corrected, and steered as hypotheses shift. We present a case
study with professional journalists using our system to analyze the U.S. Department of
Education's Integrated Postsecondary Education Data System (IPEDS), a high-stakes public
dataset with substantial domain semantics and frequent schema updates. We also report
how deployment experience and iterative refinement shaped the current DataWeave
architecture and its analytical workflow. Our findings distill design principles and
deployment lessons for trustworthy human-LLM collaboration in structured data analysis.

### 2026-10-07 - SPEAR: Five Principles for Interactive Human-Agent Alignment

- **arXiv:** [2610.07204v1](http://arxiv.org/abs/2610.07204v1)
- **PDF:** [2610.07204v1.pdf](https://arxiv.org/pdf/2610.07204v1)
- **Authors:** Tao Long, Lydia B. Chilton
- **Published:** 2026-10-05
- **Categories:** cs.HC, cs.AI, cs.MA
- **Summary:** Recent AI alignment work often frames alignment as a pre-deployment optimization
problem: collect human feedback, learn preferences or principles, finetune the model,
and deploy an aligned system. This framing has produced major progress, but it under-
specifies what happens once AI systems act as agents on users' behalf in situated, long-
term, and social contexts. This position paper reframes human-agent alignment as an
ongoing interaction design problem. We propose SPEAR, five pillars of interactive
alignment: Specification (how people express intent and establish shared understanding),
Process (how agents decide when to act, ask, defer, or pause), Evaluation (how people
judge whether agents succeeded), Adaptation (how agents adapt to users over repeated
use), and Recalibration (how people adapt their trust, expectations, and behavior in
response to agents).

### 2026-10-08 - A Scoping Review and Experimental Study on Reinforcement Learning from Human Feedback for Human-Robot Collaboration

- **arXiv:** [2610.09891v1](http://arxiv.org/abs/2610.09891v1)
- **PDF:** [2610.09891v1.pdf](https://arxiv.org/pdf/2610.09891v1)
- **Authors:** Alexandra Coroiu, Andrea Vogt, Viktor Werbilo, Andreas Poppele, Johann Christensen, Sven Hallerbach
- **Published:** 2026-10-07
- **Categories:** cs.HC, cs.AI, cs.RO
- **Summary:** Human-Robot Collaboration (HRC) can facilitate mass customisation in Industry 4.0, with
Reinforcement Learning from Human Feedback (RLHF) representing a promising approach for
developing safe AI-based robots. Practical challenges remain regarding safety during AI
development, human feedback quality, and bidirectional human-robot adaptation. We
conducted a scoping review of RLHF in HRC systems, mapping methods that address these
challenges. Following PRISMA guidelines, we screened 199 records and included 20 peer-
reviewed publications (2020-2025) spanning multiple HRC domains. To our knowledge, this
is the first review focused on the bidirectional, closed-loop design of RLHF. Our review
found multiple feedback modalities enabling data collection in various feedback formats.
Collected data can be integrated at different stages of AI training, resulting in a
multi-step development process. Pilot experiments are commonly used to evaluate HRC
systems based on both human and robot metrics. To empirically test a key gap identified
in the review, we conducted a between-subjects VR experiment comparing system- and user-
initiated feedback on robot proxemic behaviour for safe navigation. Using Bayesian
models, we analysed the relation between the collected feedback and safety metrics:
psychological safety (post-experiment questionnaire) and physical safety (inverse time-
to-collision). Results show that user-initiated feedback captures perceived safety
better than system-initiated feedback, indicating that feedback timing directly affects
feedback quality. Our review and experiment findings show that RLHF relies on
appropriate feedback methods to ensure AI safety in HRC, and future RLHF research should
prioritise realistic HRC experiments evaluating the effects of feedback collection
methods on relevant human and robot metrics.

### 2026-10-10 - NeuroDivSim: An Interactive Tool for Model-Based Reflection on Cognitive Diversity in Interface Design

- **arXiv:** [2610.11590v1](http://arxiv.org/abs/2610.11590v1)
- **PDF:** [2610.11590v1.pdf](https://arxiv.org/pdf/2610.11590v1)
- **Authors:** Eske Beckefeld, Henrik H. J. Detjen
- **Published:** 2026-10-08
- **Categories:** cs.HC
- **Summary:** Recent approaches to simulated and synthetic users offer new ways to support design, but
raise questions about how computational representations of users should contribute to
design practice. We present NeuroDivSim, an interactive tool that explores simulation as
an inspectable mechanism for reflecting on cognitive diversity during design and
prototyping. Rather than using an LLM to act as a simulated user, NeuroDivSim uses
generative AI to construct inspectable task, interface, and environment models from a
usage scenario. After human review, these models are combined with explicit cognitive
reference configurations and processed through deterministic simulation. This enables
designers to hold a modeled usage situation constant while varying cognitive assumptions
and tracing their consequences to interaction steps and rule-based design
recommendations. We further report an exploratory pilot evaluation (N=10) that provided
formative insights into how participants engaged with the workflow and informed
subsequent refinements to the presentation of models, simulation results, and
recommendations.

### 2026-10-11 - AI-Mediated Self: How HCI Defines and Relates to the Self

- **arXiv:** [2610.10770v1](http://arxiv.org/abs/2610.10770v1)
- **PDF:** [2610.10770v1.pdf](https://arxiv.org/pdf/2610.10770v1)
- **Authors:** Jenny Xiyu Fu, Qian Yang, Malte Jung
- **Published:** 2026-10-07
- **Categories:** cs.HC, cs.AI
- **Summary:** How might AI alter how we understand and experience the self? This scoping review
analyzes 102 papers to examine how the self is defined in the field of human-computer
interaction (HCI), how AI-self relationships are conceptualized, and what risks emerge
when AI becomes entangled with selfhood. Our synthesis makes three contributions. First,
we define AI-mediated self as a conceptual umbrella that connects dispersed work across
education, workplace, health, and creative practices. Second, we consolidate six
framings of the self with four domains of ethical risk-agency/autonomy,
identity/authorship, relational capacity, and meaning-making-into a conceptual map that
provides a reusable vocabulary across contexts. Third, we introduce the Inclusion of AI-
Self framework, which situates AI-self relationships along a spectrum of proximity.
Together, these contributions position selfhood as a central design space in HCI.

### 2026-10-12 - HoldLight: Making Indoor Climbing More Accessible for Blind and Low-Vision Climbers through Layered Route Preview and Real-Time Next-Hold Guidance

- **arXiv:** [2610.13445v1](http://arxiv.org/abs/2610.13445v1)
- **PDF:** [2610.13445v1.pdf](https://arxiv.org/pdf/2610.13445v1)
- **Authors:** Chenyu Du, Junyan He, Jiafei Sun, Yue Li
- **Published:** 2026-10-09
- **Categories:** cs.HC
- **Summary:** Indoor climbing creates access barriers for blind and low-vision (BLV) climbers because
route understanding and in-climb next-hold localization are typically visually mediated
and socially dependent. We present HoldLight, a workflow-centered accessibility system
combining layered pre-climb route preview, concise real-time next-hold cueing, and
explicit fallback under uncertainty. We grounded the design through formative inquiry
with BLV climbers, refined the interaction via pilot testing, and conducted a controlled
within-subjects evaluation comparing HoldLight with a controlled on-demand human-support
condition derived from current support practices. Findings provide initial evidence that
structured support can improve pre-climb route understanding, support recovery from
next-hold uncertainty, and reduce immediate human re-entry for routine route-information
clarification under controlled conditions. HoldLight contributes a bounded accessibility
workflow, demonstrating where structured route-information is helpful, where explicit
fallback is necessary, and how technical assistance can integrate with retained human
safety oversight.

### 2026-10-13 - Beyond the Monolithic Interface: A Research Agenda for Plural Conversational AI

- **arXiv:** [2610.12878v1](http://arxiv.org/abs/2610.12878v1)
- **PDF:** [2610.12878v1.pdf](https://arxiv.org/pdf/2610.12878v1)
- **Authors:** Avijit Ghosh, Afifah Kashif, Isabelle Kohout, Zhenzhen Qi
- **Published:** 2026-10-09
- **Categories:** cs.HC, cs.CY
- **Summary:** The current paradigm of artificial intelligence (AI) design elevates conversational
chatbot interfaces, making them the default mode through which hundreds of millions of
people interact with AI systems globally. This narrative review identifies three related
harms produced by the single-voice chatbot interface, drawing on insights from
literature in cognitive science, political studies, AI alignment, game design and human
computer interaction. Firstly, cognitive offloading of user thinking, secondly,
ideological narrowing of user beliefs, and thirdly, epistemic compression of cultural
and value diversity. We then propose multi-persona interfaces, in which multiple
personas are presented to the user simultaneously, as a cost-effective intervention that
addresses all three harms at once. We ground this intervention in traditions the AI
literature has largely overlooked, drawing on techniques from game design and
participatory simulation, including the magic circle, role differentiation, and persona
embodiment. We propose a taxonomy for the future design of multi-persona interfaces, and
call for a research agenda that closes the gap between technical pluralistic alignment
methods and empirical studies of human-AI interactions with pluralistic interfaces.

### 2026-10-14 - Communicating Uncertainty in AI-Supported Nurse Scheduling: Expert Co-Design and Evaluation of an Explainable AI Prototype

- **arXiv:** [2610.18679v1](http://arxiv.org/abs/2610.18679v1)
- **PDF:** [2610.18679v1.pdf](https://arxiv.org/pdf/2610.18679v1)
- **Authors:** Alice Rollwagen, Emily Schiller, Anton Hummel, Kathrin Ebertsch, Andreas Riener, Jan-Philipp Steghöfer
- **Published:** 2026-10-13
- **Categories:** cs.HC
- **Summary:** Nurse scheduling is a complex optimization problem in which nurses are assigned to
shifts to meet staffing demands while complying with working-time limits, qualification
requirements, and other operational and regulatory constraints. Artificial intelligence
is increasingly being used to support this process by forecasting future staffing needs
and providing advice on how to improve shift scheduling. Effective human-AI
collaboration in nurse scheduling requires users to understand, interpret, and
appropriately act on AI forecasts and advice. However, it remains insufficiently
understood how healthcare professionals use transparency mechanisms like uncertainty
communication and AI advice explanations when making staffing decisions. Applying a
human-centered design approach, we iteratively developed a prototype decision support
system for nurse scheduling and evaluated it through a mixed-methods user study with
expert users. Using thematic analysis, questionnaire data, and eye tracking, we examine
how healthcare professionals interact with the system and how uncertainty communication
and explanations of AI advice influence understanding, decision confidence, trust, and
usability. We found that the uncertainty communicated in AI forecasts was frequently
misinterpreted and reduced decision confidence. Explanations were generally perceived
positively, but did not significantly affect decision confidence or advice acceptance.
We conclude with eight design implications derived from our findings, providing insights
for the design of more transparent and effective AI-supported decision support tools in
healthcare.

### 2026-10-15 - Iterative Design and Evaluation of a VR Nursing Training System: Insights from Clinicians and Student Learners

- **arXiv:** [2610.19152v1](http://arxiv.org/abs/2610.19152v1)
- **PDF:** [2610.19152v1.pdf](https://arxiv.org/pdf/2610.19152v1)
- **Authors:** Danhua Zhang, Cynthia Bradley, Christopher Kissell, Courtney Hutton Pospick, Seraphina Yong, Qiao Jin, et al.
- **Published:** 2026-10-13
- **Categories:** cs.HC
- **Summary:** This paper presents the iterative design and evaluation of a virtual reality (VR)
nursing training system developed in collaboration with nursing education specialists to
enhance procedural skill acquisition, clinical decision-making, and critical thinking
among pre-licensure nursing students. Two clinical scenarios, chest pain and oxygen
therapy, were created to simulate acute care settings, with design refinements informed
by an expert evaluation study (n=8) and further assessed through an effectiveness study
involving nursing students (n=17). Results demonstrate high user acceptance, perceived
usefulness, and significant post-simulation increases in learner confidence. The VR
system was found to be an accessible supplemental training tool that can foster self-
directed learning. Finally, we present design recommendations for developing VR
simulations for nursing education, emphasizing collaboration with domain experts,
accommodating diverse learning goals, and simulating complex clinical workflows.

### 2026-10-17 - "Do You Trust It... or Check It?": Exploring Children's Verification Behaviors in Game-Based Human-AI Collaboration

- **arXiv:** [2610.21233v1](http://arxiv.org/abs/2610.21233v1)
- **PDF:** [2610.21233v1.pdf](https://arxiv.org/pdf/2610.21233v1)
- **Authors:** Shuning Liu, Yuxin Song, Hanbing Li, Ziyue Wang, Mingying Lan, Fei Lv
- **Published:** 2026-10-15
- **Categories:** cs.HC
- **Summary:** Children are increasingly interacting with AI agents in learning and problem-solving
contexts, where AI suggestions may appear fluent, helpful, and socially engaging.
However, children may not always be able to judge whether such suggestions are accurate,
incomplete, or misleading. This paper presents a game-based human-AI collaboration probe
designed to examine how children verify AI suggestions during task-based interaction.
The system embeds AI suggestions within a biological knowledge reasoning game and
compares three Agent interaction styles: partner-like, tool-like, and dual-state Agent.
Instead of treating trust as a static post-task attitude, this study focuses on
children's situated verification behaviors, including acceptance, evidence checking,
questioning, revision, and continued AI use. A preliminary evaluation with children aged
8-10 combined interaction logs, post-task ratings, and semi-structured interviews. The
findings suggest that Agent style shaped children's engagement and response pathways:
partner-like interaction tended to support direct questioning, while tool-like
interaction was more associated with evidence seeking. Children generally viewed AI as
useful but fallible, and their questioning behaviors varied in reasoning depth. The
study contributes design insights for supporting children's critical, reflective, and
evidence-based use of AI in collaborative tasks.

### 2026-10-18 - Inflak: A Unified Orchestration Architecture for Human-Agent Interaction

- **arXiv:** [2610.21972v1](http://arxiv.org/abs/2610.21972v1)
- **PDF:** [2610.21972v1.pdf](https://arxiv.org/pdf/2610.21972v1)
- **Authors:** Lin Gao, Li Chen, Jianxun Lian, Ji Li, Haotian Li
- **Published:** 2026-10-15
- **Categories:** cs.HC
- **Summary:** LLM-powered agents increasingly support open-ended activities, yet orchestrating when
and how agents interact with humans remains challenging. Existing approaches often
provide interaction mechanisms tied to particular tasks or execution patterns, lacking a
unified architecture for diverse and evolving interaction needs. We introduce Inflak, a
unified four-layer architecture for human-agent interaction orchestration that separates
state reconstruction and routing, interaction and execution planning, interaction
design, and interface rendering. Its layered design with progressive resolution enables
general applicability, runtime flexibility, module composability, and orchestration
maintainability. We implement Inflak as agent-native, skill-based plugins within a
general-purpose agent framework and evaluate it through a gallery of various application
scenarios and interaction paradigms, technical performance testing, and a comparative
implementation case study. The evaluations show that Inflak can serve as a general and
extensible foundation for orchestrating diverse human-agent interaction flows.

### 2026-10-19 - Wait for It: A Component-Level Analysis of Latency Feedback Mechanisms for LLM Agents in VR

- **arXiv:** [2610.23336v1](http://arxiv.org/abs/2610.23336v1)
- **PDF:** [2610.23336v1.pdf](https://arxiv.org/pdf/2610.23336v1)
- **Authors:** Pratham Arora, Abhinav Lodha, Siddharth Siddharth
- **Published:** 2026-10-16
- **Categories:** cs.HC
- **Summary:** Delays in AI responses pose a significant challenge to immersive Virtual Reality
experiences. While previous research demonstrates that feedback can reduce the
perception of waiting, we lack understanding of which types work best and why. We
conducted a within-subjects study with 18 participants to systematically compare three
isolated feedback approaches during VR agent interactions: verbal fillers (e.g., um...,
hmm...), visual indicators (loading spinners), and embodied gestures (thinking
animations). Our results revealed that embodied gestures significantly outperformed
visual loading indicators across multiple dimensions, making agents feel more lifelike
and socially present. Interestingly, explicit visual feedback like loading spinners
actually degraded perceived humanness and broke immersion by forcing users to shift from
social to technical mental models. These findings suggest that natural, behavior-based
feedback maintains the illusion of conversing with a thinking entity, while technical
indicators expose the computational substrate. We present empirically-grounded design
guidelines for creating more engaging AI-powered VR agents.

### 2026-10-20 - Remote Expert Evaluation of Tabletop Avatar Gaze Control in Asymmetric Multi-Scale MR--VR Collaboration

- **arXiv:** [2610.26360v1](http://arxiv.org/abs/2610.26360v1)
- **PDF:** [2610.26360v1.pdf](https://arxiv.org/pdf/2610.26360v1)
- **Authors:** Carlos Mosquera, Neven Elsayed, Ernst Kruijff, Joseph Newman, Valeriya Lehrbaum, Eduardo Veas
- **Published:** 2026-10-19
- **Categories:** cs.HC
- **Summary:** This paper proposes an integrated setup for a multi-scale asymmetric collaboration
scenario in the context of a remote-expert use case, focusing on the expert side. In
this system, the remote expert (with an exocentric view in Mixed Reality (MR)) uses a
Tangible User Interface (TUI) to precisely position and rotate their avatar within a
scaled tabletop World-in-Miniature (WIM). Inside the WIM, the expert's avatar and the
operator share the same scale and egocentric view, while the expert retains a global
tabletop overview of the plant to support collaboration. Interviews with industry
experts during the participatory design phase revealed the need for an egocentric view
inside the plant on the remote-expert side to enable full collaboration. We designed and
studied three interaction-visualisation combinations to integrate and control the expert
avatar's gaze: VR (fully immersive with direct head control), Head (floating screen with
direct head control), and Touch (on-avatar screen with touchpad control). We evaluated
these methods with 29 participants across two fault-detection tasks: Same Machine, where
both collaborators inspect the same machine, and Twin Machine, where they inspect
identical machines in separate locations. The VR condition, which combines immersion,
direct head control, and a full-scale view, yielded the strongest overall performance
and user experience, while the tabletop avatar setup was well received for
collaboration. Our findings inform the design of gaze-control techniques for asymmetric
MR-VR collaboration and reveal challenges and opportunities for future work.

### 2026-10-21 - Relational Complexity: Making Sense of Social Companion AI Use

- **arXiv:** [2610.27419v1](http://arxiv.org/abs/2610.27419v1)
- **PDF:** [2610.27419v1.pdf](https://arxiv.org/pdf/2610.27419v1)
- **Authors:** Sophie Elizabeth Klitgaard, Grace X. Wang, Daniel M. T. Fessler, Michelle H. Tang
- **Published:** 2026-10-20
- **Categories:** cs.HC
- **Summary:** The adoption of social companion AI (SCAI) is often framed in terms of the positive
features it offers users, including its nonjudgemental nature, agreeableness, and
availability. Here, we argue the appeal of these features primarily arises from the
difficulties inherent in human sociality. SCAI reduces what we term relational
complexity, or the demands and risks inherent in human relationships. Drawing insights
from studies of human cognition, communication, and human-computer interaction, we
identify six distinct sites of relational complexity that we posit are integral to
understanding SCAI adoption. These include: (i) relationship formation and dissolution;
(ii) achieving mutual understanding; (iii) interpersonal motives and strategic
uncertainty; (iv) social partner evaluation and self-presentation; (v) social
embeddedness and information flow; and (vi) reciprocity and relationship maintenance. By
attenuating relational complexity, SCAI offers users some of the experiences associated
with companionship while reducing the demands intrinsic to obtaining such experiences
from another person. However, the lower interpersonal risk and diminished cognitive load
that attracts users to SCAI may contribute to myriad negative impacts, including
relationship displacement, social demotivation, social deskilling, and risks to privacy.
The concept of relational complexity thus provides a framework for studying both the
appeal of artificial companionship and its implications for human wellbeing.

### 2026-10-22 - Scriptorium: System Design and Implementation of a Multi-Human, Multi-AI Collaborative Digital Library Search Platform

- **arXiv:** [2610.28929v1](http://arxiv.org/abs/2610.28929v1)
- **PDF:** [2610.28929v1.pdf](https://arxiv.org/pdf/2610.28929v1)
- **Authors:** Abbas Pirmoradi, Milad Momeni, Anna Chu, Orland Hoeber
- **Published:** 2026-10-20
- **Categories:** cs.HC, cs.IR
- **Summary:** This technical report documents the design and implementation of Scriptorium, a digital
library search interface designed to support multi-human, multi-AI collaboration: full
cross-user transparency of search activity combined with a Manager--Worker architecture
of seven role-specialized generative AI agents. A companion short demonstration paper
describes Scriptorium's interaction design; because a demonstration format is
constrained to a few pages, it necessarily omits most implementation detail. This report
documents Scriptorium's complete system architecture, data model, collaborative-
interaction design rationale, and AI orchestration mechanism, including verbatim agent
prompts, the deterministic guardrails that constrain them, the language model and
retrieval configuration, and the steps needed to run the system, so that the design can
be inspected, critiqued, reproduced, and reused by other researchers. We also discuss
the system's current limitations and the user study we are planning to evaluate its
central hypothesis: that combining collaborative transparency with scoped multi-agent AI
assistance increases serendipitous cross-pollination between collaborators' research
threads.

### 2026-10-23 - Navigating human-robot interaction challenges in private and residential aged care homes

- **arXiv:** [2610.31149v1](http://arxiv.org/abs/2610.31149v1)
- **PDF:** [2610.31149v1.pdf](https://arxiv.org/pdf/2610.31149v1)
- **Authors:** David Ahmedt-Aristizabal, Mohammad Ali Armin, Akila Pemasiri, Harshala Gammulle, Tharindu Fernando, David Silvera-Tawil, et al.
- **Published:** 2026-10-22
- **Categories:** cs.HC, cs.CV, cs.RO
- **Summary:** This chapter explores how robotic systems and ambient intelligence can enhance care for
older adults in residential aged care (RAC) homes and private homes. Although these
settings differ, we frame both as extreme and challenging environments for human-robot
interaction (HRI), characterised by cluttered and dynamic layouts, diverse resident
needs, and limited on-site technical support. We review embodied and non-embodied
systems that assist with daily living, safety monitoring, and social engagement,
highlighting hybrid deployments where robots complement fixed and wearable sensors. To
ensure these technologies are usable and effective, design considerations consider the
cognitive, physical, and social needs of older adults. Interaction design prioritises
accessibility for older adults with low digital literacy, using robust but simple voice
interfaces, small sets of non-verbal cues, accessible screen-based companions, and safe
object handovers. Privacy, trust, and acceptability are addressed via practical
strategies such as on-device inference, data minimisation, visible consent controls, and
transparent data handling aligned with emerging artificial intelligence (AI) and privacy
regulation. Evaluation emphasises real-world metrics including false alarms per day,
time to recover from faults, staff workload, and long-term system reliability. We close
by outlining open research challenges and future directions for scalable, regulation-
ready deployments that support aging with dignity, safety, and independence.

### 2026-10-24 - Comparing Computer Use Behavior Across Multiple Levels of Abstraction

- **arXiv:** [2610.26703v1](http://arxiv.org/abs/2610.26703v1)
- **PDF:** [2610.26703v1.pdf](https://arxiv.org/pdf/2610.26703v1)
- **Authors:** Ananya Gubbi Mohanbabu, Rosiana Natalie, Anhong Guo, Amy Pavel
- **Published:** 2026-10-19
- **Categories:** cs.HC
- **Summary:** Interaction traces record how people and agents use computers, and comparing them can
reveal usability barriers, differences in expertise, and human--agent similarity. Yet
traces are recorded as low-level, interface-specific actions, making comparisons
difficult across tasks, interfaces, and input modalities. Existing approaches either
compare these actions directly, reduce traces to aggregate outcomes, or summarize them
at higher-level goals, obscuring where behavior differs. We present MAP (Multi-level
Action Parsing), a hierarchical semantic representation and annotation pipeline that
maps traces into a common vocabulary across linked levels of abstraction. MAP compares
traces by sequence, recurring patterns, and effort, localizing differences by type and
abstraction level. A technical evaluation across three computer use datasets shows high
agreement with manual annotations and broad coverage of behavior. Applying MAP shows
that sighted and blind users increasingly converge at higher levels despite navigation
differences, while agents omit corrective, help-seeking, and recovery behaviors present
in human traces.

### 2026-10-25 - CoWriter: Guiding Methodological and Synergetic Human-LLM Co-Authoring

- **arXiv:** [2610.31277v1](http://arxiv.org/abs/2610.31277v1)
- **PDF:** [2610.31277v1.pdf](https://arxiv.org/pdf/2610.31277v1)
- **Authors:** Shmuel Amar, Benjamin Lieber, Ori Shapira, Debanjana Kar, Sebastian Maximilian Dennerlein, Yufang Hou, et al.
- **Published:** 2026-10-22
- **Categories:** cs.CL, cs.AI, cs.HC
- **Summary:** While LLMs have transformed text generation, standard chat-and-canvas interfaces often
reduce human authoring to quite passive supervision, causing review fatigue, over-
reliance on AI, and the sidelining of the human role in long-form, source-grounded
writing. Prior systems typically address isolated writing phases, leaving comprehensive
end-to-end human-LLM collaboration largely unexplored. In this paper, we introduce
CoWriter, a proactive agentic scheme that adapts expert human (co-)authoring
methodologies from cognitive science to flexibly steer the entire writing workflow while
actively encouraging the user to engage. In an exploratory user study, compared to a
standard LLM baseline, authors using CoWriter better expressed their perspectives and
maintained a higher sense of document ownership, supported quantitatively by $2.2\times$
more successful agent engagements. Furthermore, external reader judges rated the
resulting texts higher in "human touch" qualities like storytelling and integrating
unique personal experiences. Overall, our results demonstrate that proactively engaging
users through established human practices is beneficial for effective LLM-supported co-
authoring, providing useful methodologies, techniques and insights for future research
on collaborative agents.

### 2026-10-26 - Gaze Under Strain: How Oculomotor Behavior Tracks Cybersickness Progression in VR

- **arXiv:** [2610.32019v1](http://arxiv.org/abs/2610.32019v1)
- **PDF:** [2610.32019v1.pdf](https://arxiv.org/pdf/2610.32019v1)
- **Authors:** Nevzat Umut Demirseren, Mehedi Hasan Raju, Oleg Komogortsev, Isayas Berhe Adhanom
- **Published:** 2026-10-23
- **Categories:** cs.HC
- **Summary:** Cybersickness remains a major barrier to comfortable, accessible virtual reality (VR).
Arising from mismatches between visual and vestibular signals, it places sustained
demands on gaze stabilization and visual processing. Because gaze is the mechanism
through which users actively sample the virtual environment, cybersickness-induced
disruptions may alter both what users perceive and how discomfort itself emerges. Yet,
how eye-movement behavior evolves alongside discomfort during prolonged VR exposure
remains poorly understood. We present a behavioral analysis of eye-tracking data from 19
participants navigating a realistic virtual environment over a 20-minute session, with
discomfort rated repeatedly throughout the experiment. Linear mixed-effects models
examined gaze constructs spanning fixation stability, visual exploration, and gaze
allocation as functions of discomfort, exposure duration, and their interaction. Our
results show that fixation stability degraded progressively with increasing discomfort,
with the effect strengthening over time. Visual exploration showed no marginal
discomfort effect but exhibited significant discomfort-by-time interactions, indicating
that saccadic behavior adapts dynamically rather than responding uniformly to
discomfort. Gaze allocation was not associated with discomfort but shifted
systematically with time. These findings show that cybersickness does not uniformly
disrupt gaze. Instead, different aspects of eye-movement behavior respond differently
and change in ways that only become visible when discomfort is tracked repeatedly over
time. Understanding how gaze evolves during cybersickness progression provides the
behavioral grounding needed to better interpret how discomfort shapes the user's visual
experience of immersive environments and to design more sensitive detection approaches.

### 2026-10-27 - Revisiting Direct Control: A Field Evaluation of Sensor Fusion Efficacy in Teleoperating Full-Scale Autonomous Vehicles via Bird's Eye View

- **arXiv:** [2610.35630v1](http://arxiv.org/abs/2610.35630v1)
- **PDF:** [2610.35630v1.pdf](https://arxiv.org/pdf/2610.35630v1)
- **Authors:** Stanisław Kuczma, Sławomir K. Tadeja, Michał R. Nowicki
- **Published:** 2026-10-26
- **Categories:** cs.RO, cs.HC
- **Summary:** In autonomous driving, robot teleoperation serves as a critical safety fallback
mechanism, requiring operators to assume direct control in the event of system failure.
While recent research has pivoted toward high-level supervisory control or simulation-
based studies, these approaches often fail to capture the physical dynamics and sensory
demands of driving a full-scale vehicle. To address this gap, we evaluated the impact of
spatial data representation on operator performance using a real car-sized vehicle in a
field experiment with $N = 18$ participants. We compared three visualization interfaces:
(i) a standard camera feed baseline, with two bird's-eye views (BEV) from (ii) a raw
LiDAR point cloud, and (iii) a sensor fusion of LiDAR and camera data streams. Contrary
to prior passive observation studies suggesting that sensor-fusion BEV may hinder
awareness, our active-control results demonstrate that such representation significantly
outperforms the standard LiDAR BEV in perceived usability ($p \leq 0.0001$) and
cognitive task load ($p = 0.01$, NASA-TLX score: 34.58/100) while also being
significantly better than the Camera-only view ($p = 0.043$). The fused interface also
led to statistically significant reductions in task completion time ($p = 0.0461$) and
superior usability (SUS: 77.9/100) compared to those of the Camera-only and LiDAR-only
views. By synthesizing objective performance data with comprehensive subjective
assessments, we demonstrate that BEV fusion maximizes safety margins while minimizing
the operator's mental demand. These findings challenge existing teleoperation
conventions and provide an empirically validated approach for designing robust remote
piloting systems.

### 2026-10-28 - Immersive Commons: Designing Ephemeral Spatial Dialogue for Co-Located Mixed Reality Environments

- **arXiv:** [2610.36014v1](http://arxiv.org/abs/2610.36014v1)
- **PDF:** [2610.36014v1.pdf](https://arxiv.org/pdf/2610.36014v1)
- **Authors:** Wuwu Ran, Mohammed Faraj Al-Suwaidi
- **Published:** 2026-10-26
- **Categories:** cs.HC, cs.MM
- **Summary:** Head-mounted mixed reality (MR) often prioritises individual immersion, potentially
drawing attention away from others sharing the room. This paper asks how MR can support
co-located spatial dialogue through embodied interaction and activity visible to non-
headset observers. We introduce Immersive Commons, a design framework, and Atmos
Messages, a prototype combining gesture-based, ephemeral spatial messages with voice
transcription, preset text, and a public floor-plan overview. Following a Research
through Design approach, fifteen participants created 236 messages across two sessions,
including 48 voice-authored messages. Questionnaire responses highlighted playfulness
and social awareness, while observations suggested opportunities for exchange grounded
in the architectural setting. Interaction clustered near the public display, although
this was also where participants put on their headsets. These findings suggest the
potential of ephemeral spatial messaging to support co-located exchange, with
playfulness, shared visibility, and architectural context informing the design of more
social and situated MR experiences.

### 2026-10-29 - Affective and Functional Needs in AI Use: User Patterns and Their Relation to Real-Life Support and Well-Being

- **arXiv:** [2610.34732v1](http://arxiv.org/abs/2610.34732v1)
- **PDF:** [2610.34732v1.pdf](https://arxiv.org/pdf/2610.34732v1)
- **Authors:** Jessy Wang-Sun, Estelle Yiyuan Sun, Hualin Zhang, Zihan Xu
- **Published:** 2026-10-26
- **Categories:** cs.HC
- **Summary:** Conversational AI systems are increasingly used to fulfill both functional and affective
needs, yet how users perceive the AI-adoption effects varies. Existing research tends to
treat these two needs as binary categories and to classify users by a single dominant
need. However, this approach fails to capture users who engage with AI for both
affective and functional purposes simultaneously, leaving it unclear how these needs
combine in real-world AI use. To capture the multifaceted nature of users' AI
engagement, we developed the AI-Support measurement with 1,090 participants, grounded in
social support theory, which evaluates four dimensions of perceived AI support:
emotional/esteem, social companionship, informational, and instrumental support. This
study provided (1) an AI-Support Scale developed to measure the perceived support types
from human-AI interaction, (2) evidence that users might adopt AI with a high level of
both functional and affective use, and (3) exploratory indicators of users' real-life
social support and well-being, enabling descriptive results aligning with theoretical
expectations. Overall, this study highlights the importance of understanding individual
differences in AI affordance use, enabling AI systems to be designed in alignment with
different user adoption profiles rather than assuming uniform benefits across all users.

### 2026-10-30 - Unlocking with the Heart: Investigating User Perceptions of ECG-Based Biometric Authentication

- **arXiv:** [2610.39152v1](http://arxiv.org/abs/2610.39152v1)
- **PDF:** [2610.39152v1.pdf](https://arxiv.org/pdf/2610.39152v1)
- **Authors:** Farnaz Farid, Linet Momposhi, Tamara Watson, Alana Maurushat, Abubakar Bello, Farhad Ahamed
- **Published:** 2026-10-29
- **Categories:** cs.HC, cs.CR, cs.CY, cs.ET
- **Summary:** Password-based authentication remains challenging for many users, especially for those
who face usability and accessibility issues. The burden of maintaining security can
cause user fatigue, frustration and non-engagement. To address these issues, we
conducted a pilot study to assess ECG-based biometric authentication as a passwordless
alternative and to gather adult participants' perspectives on this approach. The
research consisted of a survey study, an authentication prototype and a follow-up
usability experience questionnaire. Our approach combined an online survey of 337 adults
examining authentication practices and perceptions, with a separate usability evaluation
in which 49 participants interacted with a simulated ECG-authentication and password
interface in a health-care application prototype, then completed a post-test usability
test questionnaire. The survey examined how adults across age groups use and perceive
various authentication techniques, their experiences with biometrics, their views on
security and convenience, and their willingness to adopt ECG authentication. In
parallel, the usability prototype and questionnaire captured participants' responses
after hands-on interaction with an ECG authentication prototype.

### 2026-10-31 - Apple Vision Pro: The good, the bad, the ugly

- **arXiv:** [2610.40108v1](http://arxiv.org/abs/2610.40108v1)
- **PDF:** [2610.40108v1.pdf](https://arxiv.org/pdf/2610.40108v1)
- **Authors:** Santiago Berrezueta-Guzman, Andrei Koshelev, Habiba-Loai Khalil, Stefan Wagner
- **Published:** 2026-10-29
- **Categories:** cs.HC
- **Summary:** Apple Vision Pro (AVP), the headset Apple introduced as its first ``spatial computer,''
built by a single, vertically integrated vendor, entered the market in February 2024 and
has since accumulated a fast-growing body of primary research spanning surgery,
education, accessibility, design, and human-computer interaction. In this paper, we
adopt the tripartite structure of Leone's 1966 film to organize a systematic review of
this literature: we cataloged the validated, working applications of AVP (the good), the
persistent technical and ergonomic limitations of a still-early-generation headset (the
bad), and the ethical concerns and structural harms that follow from deliberate design,
marketing, and deployment choices (the ugly). The review is built from a Scopus export
of 218 records mentioning AVP, which we narrowed to 104 papers (2024--2026) with a
primary focus on AVP, using explicit inclusion/exclusion criteria that we report in
full, alongside a PRISMA-informed flow diagram of the screening process. We find the
corpus heavily skewed toward validating benefits (medicine and surgery, education, and
software tooling account for over half of the included papers) and comparatively thin on
documented risks or misuse, a pattern we treat as a finding in its own right rather than
a limitation to be explained away. We further show that several recurring issues, namely
price, simulated social presence, and the gaze-tracking privacy architecture, resist a
clean separation into ``bad'' or ``ugly'' using the published evidence alone, since both
readings remain compatible with the same data. We close by identifying where the
evidence base most needs to grow: independent risk and ethics research, bystander- and
equity-focused study designs, and disclosure that would let researchers distinguish an
engineering backlog from a structural choice.

### 2026-11-01 - The Artificial Personality Model: Theory, Implementation, Measurement and Experimental Validation in Conversational Agents

- **arXiv:** [2610.38608v1](http://arxiv.org/abs/2610.38608v1)
- **PDF:** [2610.38608v1.pdf](https://arxiv.org/pdf/2610.38608v1)
- **Authors:** Alexander Dregger, Barbarella Petz, Erik Kuhn, Pia Volk, Andreas Oberweis, Stefan Hillmann, et al.
- **Published:** 2026-10-28
- **Categories:** cs.HC, cs.AI
- **Summary:** Artificial personality shapes user experience (UX) in human-machine interaction, yet
coherent theoretical frameworks and validated measurement instruments remain limited.
This paper refines and empirically evaluates the Artificial Personality Model (APM), a
hybrid framework integrating human-centred and machine-specific personality dimensions.
Across three experiments (N = 395), the model was operationalised and evaluated using
the Artificial Personality Questionnaire (APQ). Factor analyses revealed that some human
personality dimensions (e.g., agreeableness, conscientiousness) are partially
transferable, whereas others (e.g., extraversion) did not emerge as distinct dimensions.
Additional machine-specific dimensions were identified. The APQ provided encouraging
initial psychometric evidence, while the human-centred BFI-2 showed poor reliability and
an uninterpretable factor structure in Experiment 3. Experimental manipulations
demonstrated significant effects of artificial personality on user satisfaction,
continuous use intention, and social presence. The findings contribute an empirically
refined framework and a novel instrument for measuring perceived artificial personality,
offering practical guidance for designing conversational agents.

### 2026-11-02 - Hybrid Computer Use: A Unified Programmatic, Semantic, and Visual Interface for General Agents

- **arXiv:** [2610.41432v1](http://arxiv.org/abs/2610.41432v1)
- **PDF:** [2610.41432v1.pdf](https://arxiv.org/pdf/2610.41432v1)
- **Authors:** Haoqing Wang, Xiaoyi Zhang, Sicheng Fan, Zhexin Zhang, Xinjie Zhang, Jiahao Li, et al.
- **Published:** 2026-10-30
- **Categories:** cs.HC, cs.CL
- **Summary:** Computer-use agents increasingly tackle tasks ranging from everyday desktop activities
to long-horizon professional workflows. Yet interfaces centered on screenshots and
mouse-and-keyboard actions can impose a human-interaction prior, requiring repeated
screen interpretation while leaving the computer's semantic and programmatic
capabilities underexposed. We argue for exposing these capabilities and letting models
choose and combine them. We introduce Hybrid Computer Use (HCU), a unified interface for
general agents that combines three complementary channels: programmatic interaction
through code and command-line tools, semantic interaction through accessibility (AX),
and visual interaction through graphical user interfaces (GUI). Our HCU supports
efficient AX interaction and guards against stale-state actions during channel
switching. A supplementary HCU skill guides agents in selecting and coordinating
channels to use the unified interface effectively. Our designed AX tools return compact
observations, execute actions in batches, and report their effects as AX diffs, so the
model needs fewer round trips. On OSWorld 2.0, HCU achieves the highest Partial and
Binary scores among the compared systems. Analyzing agent trajectories, we find that all
evaluated models improve with HCU yet allocate work across the channels differently and
consistently outperform compared baselines in terms of both efficiency and task success,
highlighting the value of unified computer-use interfaces that allow flexible channel
selection and combination.

### 2026-11-03 - Reasoning Across Scales: Learning Challenges and Opportunities for Immersive Technologies in Chip Design Education

- **arXiv:** [2611.01361v1](http://arxiv.org/abs/2611.01361v1)
- **PDF:** [2611.01361v1.pdf](https://arxiv.org/pdf/2611.01361v1)
- **Authors:** Satya Kamala Immidisetty, Dishita Turakhia
- **Published:** 2026-10-31
- **Categories:** cs.HC
- **Summary:** As demand for semiconductor talent grows, education must prepare learners for the
complexity of modern chip design. Instruction typically relies on lectures, textbooks,
software exercises, and limited laboratory experiences. Although foundational, these
approaches offer limited support for understanding the spatial, multi-scale, and
interconnected nature of chip design. Virtual reality (VR) can help learners visualize
and interact with complex structures and processes, but its educational opportunities
remain underexplored. We examined this gap through chip design curriculum analysis and
semi-structured interviews with five participants representing instructional and learner
perspectives. We characterized four learning demands: descriptive knowledge, procedural
knowledge, relational and design-focused reasoning, and strategic decision-making. We
identified challenges in connecting abstraction levels, interpreting spatial structures
and temporal behavior, bridging theory and practice, and reasoning about design trade-
offs and downstream consequences. Drawing on these findings and prior research, we
mapped learning demands to six immersive affordances: spatial visualization, multi-scale
navigation, interactive manipulation, temporal dynamics visualization, immediate
feedback, and collaboration. These findings motivate Cross-Scale Spatial Reasoning
(CSSR) as a conceptual lens for understanding how learners connect physical structures,
design representations, and engineering consequences across the chip design pipeline. We
contribute an empirically informed account of learning challenges, a structured mapping
of learning demands to immersive affordances, and concrete design opportunities for
immersive semiconductor education. These contributions guide the development and
evaluation of immersive environments that support reasoning across scales,
representations, and design processes.

### 2026-11-04 - AI for eGovernance: Leveraging Language Technologies For Digital Inclusion

- **arXiv:** [2611.04820v1](http://arxiv.org/abs/2611.04820v1)
- **PDF:** [2611.04820v1.pdf](https://arxiv.org/pdf/2611.04820v1)
- **Authors:** Cynthia Jayne Amol, Lilian Wanzare
- **Published:** 2026-11-03
- **Categories:** cs.HC
- **Summary:** The Kenyan government has invested heavily in the digitisation of public service
delivery, in line with the Kenya Digital Master Plan 2022-2032. The national eGovernment
platform, eCitizen, hosts services that are vital to citizens' livelihoods, including
business registration, youth enterprise lending, digital literacy and tax filing.
However, the platform faces digital inclusion challenges that limit equitable access for
marginalised groups, particularly youth in rural areas and persons with disabilities.
This exclusion is driven by a language barrier, since the platform is primarily in
English with limited Swahili support, and by a text-only interface that excludes low-
literacy and visually impaired users. This paper reports findings from six one-on-one
interviews and an eleven-person roundtable discussion across four platforms essential to
youth livelihoods: Ajira Digital, Kenya Revenue Authority (KRA) iTax, Higher Education
Loans Board (HELB) and the Youth Enterprise Development Fund (YEDF). Drawing on these
findings, on Web Content Accessibility Guidelines (WCAG) 2.1 principles as a design lens
for diagnosing eCitizen's accessibility gaps, and on comparator models such as Estonia's
Bürokratt and India's Bhashini, the paper proposes a human-centred, systems-minded
framework for embedding generative AI and language technologies into eCitizen, including
text simplification, neural machine translation, text-to-speech and speech-to-text. The
paper argues that, when deployed responsibly with appropriate human oversight, these
interventions could meaningfully improve access to government services for
linguistically excluded citizens. It also emphasises that AI alone cannot overcome the
broader structural barriers, including unemployment and educational inequality, that
shape digital exclusion.

### 2026-11-05 - Fluidic Body: Swarm Robots as a Fluid Extension of the Hand

- **arXiv:** [2611.06068v1](http://arxiv.org/abs/2611.06068v1)
- **PDF:** [2611.06068v1.pdf](https://arxiv.org/pdf/2611.06068v1)
- **Authors:** Michikuni Eguchi, Shigeo Yoshida, Mai Nishimura, Takefumi Hiraki
- **Published:** 2026-11-04
- **Categories:** cs.HC, cs.RO
- **Summary:** Swarm robots have attracted growing interest as a physical interface for human--computer
interaction, since a swarm can reshape its formation to fit the objects and surroundings
it works with. For a human operator, however, adapting the swarm's behavior remains
difficult. Most existing methods require the user to specify where the swarm should go,
and they offer no intuitive way to change the collective's behavior as each task
demands. We present Fluidic Body, a system that lets a person operate a swarm of fluid-
imitating robots as an extension of the hand. The system places a virtual fluid between
the hand and the swarm, and the user adapts the swarm's behavior to each task by
changing the fluid's properties through simple hand movements. When the user opens the
hand, the swarm becomes soft enough to deform and flow around obstacles. Closing the
hand turns it into a hard, cohesive body that can push objects. We evaluated the
controller's performance and its operability in two simulation experiments and one
demonstration with physical robots. First, our controller handled both obstacle
avoidance and object transportation better than an existing method that behaves the same
way in every task. Second, in a VR user study, 17 participants completed the combined
avoidance-and-transportation task faster and more reliably than with that method. They
also reported a lower workload and a stronger sense of agency. Finally, this experience
carried over to physical robots in a real-world demonstration (88 participants). These
results suggest that treating a swarm as a fluid, a material people already understand,
allows a robot swarm to work as a deformable extension of the human body.

### 2026-11-06 - Reflective Nature Experiences in Virtual Reality

- **arXiv:** [2611.08167v1](http://arxiv.org/abs/2611.08167v1)
- **PDF:** [2611.08167v1.pdf](https://arxiv.org/pdf/2611.08167v1)
- **Authors:** Shiva Ghasemi, Maddie Oehler, Annie Xenakis, Jeffrey Jiarui Yang, Scott McCrickard
- **Published:** 2026-11-05
- **Categories:** cs.HC
- **Summary:** This paper presents the design and evaluation of an accessible virtual reality (VR)
nature experience developed to promote mindfulness, reduce stress, and support emotional
well-being. The system immerses users in a calming natural environment through realistic
landscapes, ambient soundscapes, guided breathing exercises, and interactive checkpoints
that encourage reflection. Accessibility was a central design consideration,
particularly for users with diverse physical and sensory abilities or limited access to
natural environments and traditional mindfulness resources. A pilot study with 10
participants indicated that the experience could support relaxation and emotional well-
being. Participants also reported greater immersion with continuous movement than with
teleportation, highlighting the importance of intuitive locomotion in designing
inclusive, nature-based VR experiences for mindfulness and stress reduction.

### 2026-11-07 - Just Between Us? Exploring a Wearable-Mediated Channel for Discreet Human-Agent Interaction in a Shared Game Setting

- **arXiv:** [2611.04692v1](http://arxiv.org/abs/2611.04692v1)
- **PDF:** [2611.04692v1.pdf](https://arxiv.org/pdf/2611.04692v1)
- **Authors:** Atikkhan Faridkhan Nilgar, Manuel Dietrich, Kristof Van Laerhoven
- **Published:** 2026-11-03
- **Categories:** cs.HC, cs.RO
- **Summary:** In shared settings, social robots may need to exchange information with an individual
while limiting co-present others' access to or interpretation of that information.
Publicly observable speech and gestures may not adequately support such exchanges. We
investigate a wearable-mediated channel for discreet interaction that combines in-ear
audio messages with deliberate rightward head tilts as responses. To examine its
feasibility and participants' experiences, we studied 20 pairs (40 participants) playing
a card game with a screen-based conversational agent representing a social robot,
controlled by a researcher in a Wizard-of-Oz setup. Each pair played with and without
the channel. One participant wore the device (the wearer), while the other (the non-
wearer) was informed about the channel after gameplay. The channel conveyed information
that could help the wearer or robot character select an opponent they could defeat. The
information exchange and subsequent opponent selection occurred as intended in 39 of 40
channel-mediated turns. Wearers reported low perceived pressure/tension in both
conditions, with no statistically significant difference between conditions, and
favorable usability immediately after use. Retrospective interviews, however, revealed
varied accounts of noticing the interaction among non-wearers and contrasting
perceptions of teamwork and unfairness. These findings support the feasibility of
wearable-mediated exchanges within this game and identify awareness and fairness as
considerations for future designs.

### 2026-11-08 - ControlAnything: Generative UI and On-Demand Device Integration for Mixed-Reality Hand Interaction by a Coding Agent

- **arXiv:** [2611.08321v1](http://arxiv.org/abs/2611.08321v1)
- **PDF:** [2611.08321v1.pdf](https://arxiv.org/pdf/2611.08321v1)
- **Authors:** Bektur Ryskeldiev
- **Published:** 2026-11-05
- **Categories:** cs.HC
- **Summary:** Connecting hand input in mixed reality (MR) to a nearby physical device typically
requires an integration written in advance for that device, its transport and the
mapping. ControlAnything defers this integration to the moment of use and assigns it to
a coding agent. On a Meta Quest 3, the wearer selects an object outlined by SAM 3.1 and
states what their hands should control. An agent built on Meta's Muse Spark model then
writes a connector program on the wearer's laptop, tests it against the live device
through hand-written MIDI, Bluetooth and key-press transports, and returns augmented-
reality (AR) controls, a per-frame hand program, or both. These outputs are a form of
generative UI, interfaces created by an AI model; here, the agent also generates and
tests the code that binds the interface to a physical device. In a single-session
technical evaluation with the author as the only wearer, nine of ten requests addressing
five targets reached a ready state, and the wearer stopped one. The median time to ready
was 32.5 s (range 24.9-57.8 s, excluding speech transcription); sequential model calls
accounted for a median of 89.9% of this time, and 91.7% of input tokens came from the
prompt cache. The system's evidence of success extends to transport acknowledgements but
not to physical effects. These findings point to connector reuse and the observation of
effects through the headset's own sensors as next steps for on-demand device integration
in MR. A user study with first-time wearers is planned.

### 2026-11-09 - Navigating Complexity: A User-Centered Evaluation of Project Management Tools

- **arXiv:** [2611.09260v1](http://arxiv.org/abs/2611.09260v1)
- **PDF:** [2611.09260v1.pdf](https://arxiv.org/pdf/2611.09260v1)
- **Authors:** Yasin Ghadimi Zaker, Hamid Reza Ghaeini
- **Published:** 2026-11-06
- **Categories:** cs.SE, cs.HC
- **Summary:** In the age of digital transformation, companies are increasingly relying on specialized
software to manage the complexity of projects. However, when selecting tools, features
and costs often take precedence over user experience (UX), leading to low adoption
rates, user frustration, and project delays. This study empirically evaluates the user
experience of leading project management tools (Jira, Trello, Monday.com, Asana, and
Microsoft Project) across various project scales using a mixed methods approach. The
System Usability Scale (SUS) was used as the primary quantitative instrument, with data
collected from 141 experienced professionals via online questionnaires. The results
reveal a significant trade-off between functionality and usability. Trello achieved the
highest SUS score (77.5), indicating a superior user experience for small projects and
agile teams, while Microsoft Project scored the lowest (51.2), suggesting significant
usability challenges despite its robust features. Jira demonstrated a balanced profile,
offering powerful features with manageable complexity. Statistical analyses confirmed
that the choice of the optimal tool is highly context dependent, with team size and
project complexity influencing UX outcomes. The findings underscore that UX is not a
secondary feature but a critical success factor for software acceptance and project
effectiveness. This study provides an evidence-based framework for aligning tool
selection with the project context, offers practitioners actionable insights, and
identifies design opportunities for software developers.

### 2026-11-10 - Perceived Agency During Agent-Avatar Control Transitions in Virtual Reality

- **arXiv:** [2611.12529v1](http://arxiv.org/abs/2611.12529v1)
- **PDF:** [2611.12529v1.pdf](https://arxiv.org/pdf/2611.12529v1)
- **Authors:** Jingyi Zhang, Anthony Steed
- **Published:** 2026-11-09
- **Categories:** cs.HC, cs.AI
- **Summary:** Prior beliefs about whether a virtual human (VH) is controlled by a human or a computer
can shape how users interpret and respond to its behaviour. As emerging hybrid VH
systems allow control to transfer between human operators and computer programs during
an ongoing interaction, it remains unclear whether perceived agency updates with the
actual controller or continues to reflect users' prior beliefs and first impressions. We
investigated this question in a within-subject VR study with 24 participants across four
conditions: always computer-controlled, computer-to-human, human-to-computer, and always
human-controlled. We designed an interaction task in which participants acted as
interviewers, asking the VHs a fixed set of questions. Before each interaction,
participants were informed whether the VH was human- or computer-controlled, matching
the actual controller at the beginning, but were unaware of possible control
transitions. We found that perceived agency was strongly influenced by the controller
presented at the beginning of the interaction, with no evidence of updating following
the control transitions. Social evaluations including likeability and co-presence were
generally higher in conditions where human control occurred later and covered a greater
proportion of the interaction. The results suggest that prior beliefs and first
impressions continued to shape perceived agency, whereas social evaluations were more
sensitive to the VH's actual behaviour over the interaction.

### 2026-11-11 - Where do we Jam? - The Impact of Real and Virtual XR Spaces on Musical Creativity, Co-Presence, Affect, and Flow

- **arXiv:** [2611.14029v1](http://arxiv.org/abs/2611.14029v1)
- **PDF:** [2611.14029v1.pdf](https://arxiv.org/pdf/2611.14029v1)
- **Authors:** Ruben Schlagowski, Jonas Bordewick, Luca Turchet, Hannes Ritschel, Elisabeth André
- **Published:** 2026-11-10
- **Categories:** cs.HC
- **Summary:** Extended Reality (XR) technologies can place musicians in virtual, mixed, or real
environments during networked music performance (NMP). To examine how NMP applications
in XR should be positioned on the reality-virtuality continuum, we conducted a
laboratory study (N = 28) comparing a simulated NMP experience in Virtual Reality (VR)
with one in Augmented Reality (AR). In both conditions, musicians saw their remote
partners in real time as 3D point clouds rendered with an optimized Gaussian Splatting
shader. While VR allowed participants to select and customize fully virtual 3D
environments, AR showed a pass-through view of the laboratory environment. We measured
creativity support, flow, involvement, co-presence, and affect, and complemented these
data with qualitative interviews on participants' preferences and requirements for
creative environments. Our results show that participants felt significantly more
involved by the immersive XR experience in VR than in AR. Positive affect, flow, and
creativity support were strongly correlated in both conditions, whereas involvement
correlated with flow and creativity support only in VR. Qualitative findings showed
substantial variation in participants' preferences for AR or VR and also regarding the
design of creative virtual environments. Together, these findings suggest that the
surrounding environment is a critical design dimension in networked Musical XR, shaping
collaborative musical experiences beyond merely representing remote collaborators and
mitigating communication latency. Future XR-mediated NMP systems should therefore treat
the surrounding space as an integral component of the collaborative musical experience,
rather than as a mere visual backdrop. At the same time, they should support experiences
across a broad spectrum of the reality-virtuality continuum to accommodate highly
individual user requirements.

### 2026-11-12 - Designing UIs with GenAI: Understanding the Use, Benefits, and Limitations of Prompt-to-Design Generators

- **arXiv:** [2611.13211v1](http://arxiv.org/abs/2611.13211v1)
- **PDF:** [2611.13211v1.pdf](https://arxiv.org/pdf/2611.13211v1)
- **Authors:** Jingzhou Ye, Yao Li, Xueqiang Wang
- **Published:** 2026-11-09
- **Categories:** cs.HC
- **Summary:** The integration of generative AI (GenAI) into user interface (UI) design has led to
prompt-to-design generators (P2dGens), tools that enable designers to create UI
prototypes from textual prompts efficiently. Despite their growing adoption, little is
known about how designers use these tools in everyday practice, their benefits, and
limitations. We conducted semi-structured interviews with 17 UI designers to investigate
P2dGens use, focusing on workflow integration, attitudes toward generator-assisted
design, and the organizational climate. Findings show that designers primarily use
P2dGens as ideation accelerators rather than end-to-end solutions, and they adopt a
variety of individual and collaborative prompting strategies. Designers expressed
complex attitudes, noting gains in efficiency and inspiration while also highlighting
concerns about loss of personal creativity and design quality. We also observed emerging
governance practices and varying attitudes within organizations toward P2dGens. These
insights illuminate how P2dGens reshape UI design workflows and contribute to
understanding human-AI collaboration in UI design.

### 2026-11-13 - Neural Representations as New Modes of Interactivity

- **arXiv:** [2611.17058v1](http://arxiv.org/abs/2611.17058v1)
- **PDF:** [2611.17058v1.pdf](https://arxiv.org/pdf/2611.17058v1)
- **Authors:** Stanley Huang, Anthony Baez, Catherine Yeh, Pat Pataranutaporn
- **Published:** 2026-11-12
- **Categories:** cs.HC
- **Summary:** Human-AI interaction today runs almost entirely through prompts and outputs, keeping AI
systems opaque to general users. We introduce Neural Representation Interaction (NRI), a
paradigm that treats the internal representations of neural networks as an interaction
material people can inspect, steer, and edit. Situating NRI alongside graphical,
tangible, and bio-computer interaction, we argue that the concepts and algorithms models
encode internally offer representational affordances for richer human-AI interaction. We
synthesize actionable mechanistic interpretability methods and, drawing on General
Morphological Analysis, construct a design space spanning Interaction, Target, Referent,
and Purpose. Mapping existing interfaces onto this space reveals that most serve expert
auditors, while few support lay users. We then present speculative applications in
education, personal user modeling, and hiring audits, and discuss design principles,
limitations, and sociotechnical risks. NRI offers HCI researchers abstractions for
designing interactions that work with AI computation rather than only through its inputs
and outputs.

### 2026-11-14 - A Serious Game for Training Civil Participation in Flood Crisis Management

- **arXiv:** [2611.16446v1](http://arxiv.org/abs/2611.16446v1)
- **PDF:** [2611.16446v1.pdf](https://arxiv.org/pdf/2611.16446v1)
- **Authors:** Solmaz Goodarzi, Arseni Ivanov, David Maruscsák, Diana Quitéria Sousa
- **Published:** 2026-11-12
- **Categories:** cs.HC
- **Summary:** Floods are among the most frequent and destructive natural disasters, requiring citizens
to make critical decisions under rapidly changing conditions. Most serious games related
to flooding emphasize awareness, preparedness, and education in flood management, but
there is still a research gap on how to train citizens to act under pressure,
uncertainty, and stress. In this paper, we position Virtual Reality (VR) serious games
as a promising approach to addressing this gap by providing experiential and immersive
training opportunities for citizens. We propose a conceptual VR serious game that
enables participants to experience realistic flood scenarios, practice decision-making,
rehearse appropriate response behaviors, and develop response-related skills in a safe
and controlled environment. In addition, we suggest a research agenda and an evaluation
framework focused on flood risk awareness, response capabilities, and stress-related
outcomes. The framework thoughtfully integrates subjective, objective, and physiological
measures to assess the effectiveness of immersive flood-response training. Finally, we
present design, methodological, ethical, and user-experience considerations in VR-based
disaster training, and outline future research directions for the development and
evaluation of immersive serious games for flood emergency response. The present study
aims to contribute to the growing intersection of serious games, extended reality, and
disaster risk reduction by establishing citizen-centered response training as a
significant yet under-researched field.

### 2026-11-15 - MRxD: A Usage-Pattern Framework for Mixed-Reality Cross-Device Interaction

- **arXiv:** [2611.16171v1](http://arxiv.org/abs/2611.16171v1)
- **PDF:** [2611.16171v1.pdf](https://arxiv.org/pdf/2611.16171v1)
- **Authors:** Yang Zhan, Yuxuan Huang, Yuchen Cai, Yichen Andy Yu, Xiaoran Yang, Ye Yuan, et al.
- **Published:** 2026-11-12
- **Categories:** cs.HC
- **Summary:** Mixed reality (MR) cross-device experiences often combine MR headsets with non-immersive
devices such as laptops, tablets, and phones. Yet such cross-device design remains
challenging because users must coordinate workflows across heterogeneous devices with
different roles. This motivates our focus on usage patterns: recurrent ways in which
people distribute and coordinate work across devices. Through a systematic analysis of
238 MR cross-device papers, we developed MRxD, a usage-pattern framework organized
around three dimensions: user attention, task relatedness, and cognitive symmetry. Using
these dimensions, we identified six usage patterns and synthesized the design strategies
commonly used within each pattern. We further investigated the framework's application
in design practice through a workshop (n=6) and the results suggest that MRxD can guide
pattern-based design exploration and identify blind spots. We further discuss how usage
patterns may shift or combine, and outline research gaps and design implications for
future MR cross-device systems.

### 2026-11-16 - Voice-Based Conversational Agents as AI Care Assistants: Evaluating Personalization, Intervention Delivery Fidelity, and Privacy Expectations in Older Adults' Care

- **arXiv:** [2611.18385v1](http://arxiv.org/abs/2611.18385v1)
- **PDF:** [2611.18385v1.pdf](https://arxiv.org/pdf/2611.18385v1)
- **Authors:** Thalia Viranda, Shupeng Wang, Jia Bo, Yuchen Yang, Hongjiao Zhang, Andrea Cuadra, et al.
- **Published:** 2026-11-13
- **Categories:** cs.HC
- **Summary:** Generative AI enables voice-based conversational agents to play more active roles in
older adults' care, including personalizing support and operating alongside clinicians
and care partners. This shift creates two challenges: how to personalize support while
faithfully delivering evidence-based interventions, and how to manage personal-data use
and sharing across AI and care stakeholders. We designed and evaluated ARC, a voice-
based conversational agent that operationalizes multidomain lifestyle intervention
through sessions with predefined goals, participant context, and evidence-based
components. In a 3-day remote study, 80 older adults completed 473 sessions across six
session types (9,183 turns; averaging 19.4 turns and 6 minutes per session).
Participants reported favorable usability, acceptability, and use intentions. System-
level analyses showed strong domain-level but modest participant-specific contextual
reuse, no significant personalization-fidelity association, and fidelity limitations
centered on incomplete delivery of intervention components rather than off-protocol
drift. Within care relationships, expectations for personal-data use and sharing varied
by data type and recipient. Our findings support feasibility of conversational delivery
of multidomain lifestyle intervention, offer methods and system-design insights for
longitudinal evaluation, and motivate an evaluation agenda for generative AI health
interventions: user-experience and outcome measures should be complemented by evidence
of whether intended intervention processes were delivered as designed.

### 2026-11-17 - Semantic Validity vs. Graphical Arrangement in Visualization Grammars

- **arXiv:** [2611.21073v1](http://arxiv.org/abs/2611.21073v1)
- **PDF:** [2611.21073v1.pdf](https://arxiv.org/pdf/2611.21073v1)
- **Authors:** Cynthia A. Huang, Matthew Kay
- **Published:** 2026-11-16
- **Categories:** cs.HC
- **Summary:** Systems for modular, declarative and compositional specification for data
visualizations, otherwise known as visualization grammars, often claim Wilkinson's
Grammar of Graphics as motivation, inspiration or foundation. However, despite the
shared intellectual lineage, visualization grammars can vary greatly in design scope and
focus. In particular, systems that strongly adhere to domain-specific notions of
correctness must trade-off expressivity for validity. This trade-off between semantics
and graphical flexibility is currently under-articulated, leading to difficulty
integrating various GoG-inspired visualization contributions, especially between InfoVis
and Statistical Graphics. We propose three new types of visualization contributions to
support such integration: Semantic Validity Theories, Semantic Visualization Systems and
Graphical Arrangement Systems. The first two prioritize the adherence of data
visualizations to correctness conditions, such as statistical or mathematical
transformations and data semantics, whilst the third largely leave validity concerns to
the user. We illustrate these new contribution types using examples from two recent
grammar of graphics inspired papers, and show how they supported more nuanced notions of
expressivity and usability in evaluation and design of visualization systems.

### 2026-11-18 - Supporting Researcher Control in AI-Assisted Social Media Analysis: A Mixed-Methods Study of AI4OSN

- **arXiv:** [2611.22006v1](http://arxiv.org/abs/2611.22006v1)
- **PDF:** [2611.22006v1.pdf](https://arxiv.org/pdf/2611.22006v1)
- **Authors:** Qile Wang, Abhishek Karwankar, Shukria Muhammadi, Srikanth Kumar Perumalla, Abhin Suresh, Sunita Chandrasekaran, et al.
- **Published:** 2026-11-16
- **Categories:** cs.HC
- **Summary:** High-quality annotated datasets are critical for advancing computational social science
(CSS) research, yet collecting, curating, and analyzing large-scale data from dynamic
sources such as online social networks (OSNs) remains a persistent bottleneck.
Researchers must also translate substantive questions into queries, relevance criteria,
and defensible interpretations. Large language models (LLMs) can assist, but they can
also obscure the judgments, potentially reducing researcher oversight and critical
evaluation. We present AI4OSN, a mixed-initiative platform that keeps researchers in
control of data collection, relevance labeling, and sensemaking while making AI
assistance available as an inspectable advisory resource. In a systematic user study
(N=18) using X/Twitter data, participants reported above-benchmark perceived usability
(mean SUS score of 79.7), increased confidence in LLM-assisted annotation and analysis
tasks, and low cognitive workload during AI-supported sensemaking. Notably, novice
participants showed descriptively greater alignment and higher reported agreement with
AI output than experienced participants, underscoring the need to support differentiated
verification practices across expertise levels. Overall, this work contributes both a
human-centered system for social data analysis and empirical insights into how AI-
assisted interfaces shape researcher behavior, trust, and decision-making. Our findings
highlight design opportunities and tensions in building accessible, transparent, and
agentic AI systems for social media and web research.

### 2026-11-19 - An AI-Driven Assistant for Human-Centric Building Digital Twin Systems: Design, Implementation, and Comparative User Evaluation

- **arXiv:** [2611.22350v1](http://arxiv.org/abs/2611.22350v1)
- **PDF:** [2611.22350v1.pdf](https://arxiv.org/pdf/2611.22350v1)
- **Authors:** Leonardo Messi, Erika Anneli Pärn, Juan Diego Castaño Molina, Oleksandr Anyshchenko, Dijar Selami, Peihang Luo, et al.
- **Published:** 2026-11-17
- **Categories:** cs.HC, cs.AI
- **Summary:** Smart buildings generate streams of operational data, yet this richness rarely
translates into accessible, decision-ready information for stakeholders who inhabit and
manage them. Current Building Digital Twin Systems (BDTS) often remain oriented toward
technical specialists and rely on static, one-size-fits-all interfaces. This paper
presents the design, implementation, and comparative user evaluation of an AI-driven
conversational assistant integrated into a human-centric BDTS for Indoor Environmental
Quality monitoring, combined with adaptive information presentation and auto-suggest
functionality. The prototype was deployed at New York University Abu Dhabi. A
controlled, two-arm, between-subjects, quasi-experimental study with wave-based, non-
randomized assignment compared the Baseline interface with the Experimental interface.
Results showed significant reductions in task-completion time and perceived workload,
while accuracy and usability improved but did not meet the adjusted significance
criterion. The study contributes an implemented and empirically evaluated architecture
that separates generative interaction from deterministic environmental assessment and
coordinates conversational responses with adaptive visual presentation.

### 2026-11-20 - Introducing ReTiNA-Cinema: Real-Time Neuro-Augmented Cinema via Generative AI

- **arXiv:** [2611.26469v1](http://arxiv.org/abs/2611.26469v1)
- **PDF:** [2611.26469v1.pdf](https://arxiv.org/pdf/2611.26469v1)
- **Authors:** Antoine Bellemare-Pepin, Philipp Thölke, Yann Harel, Mar Estarellas, Karim Jerbi
- **Published:** 2026-11-19
- **Categories:** cs.HC
- **Summary:** Generative artificial intelligence (AI) is currently revolutionizing content creation
across various media. Between those who fear it will replace human creativity and those
who regard it solely as a tool, many in the creative industries are beginning to view
generative AI as a collaborator. Yet interaction with these systems often relies on
discrete, turn-based prompting that can interrupt flow and constrain expression to
symbolic text. We explore physiological signals as a source of continuous adaptation
without explicit commands, as a path toward embodied co-creation. This paper presents
ReTiNA-Cinema, a methodological proof-of-concept that integrates electroencephalography
(EEG) with generative AI to enable physiologically guided visual modulation of cinematic
material. By linking physiological activity to the evolving appearance of a film, the
system provides a basis for exploring embodied sense-making, in which viewers' bodily
responses contribute to shaping the sensory experience through which they interpret the
unfolding scenes. The system combines real-time EEG signal processing with a generative
AI pipeline based on Stable Diffusion Turbo for frame-level image transformation.
Single-user and two-user configurations map EEG-derived features to prompt selection and
transformation strength. ReTiNA-Cinema offers a framework for exploring how the
physiology of viewers might influence a film's visual presentation, extending the
possibilities for participation in cinematic experiences and storytelling. This system
raises questions about the effects on engagement, perceived agency, and emotional
response, which remain open to future empirical study. Video illustrations:
https://www.youtube.com/playlist?list=PLMu36WzSQKiVeBnrUdwUAoUhqLqGX3_bw and
implementation: https://github.com/KairosHive/retina-cinema.

### 2026-11-21 - Modeling Learner-Technology Interaction Through Multilevel Gaze Transition Dynamics to Inform Usability in Online Learning

- **arXiv:** [2611.25294v1](http://arxiv.org/abs/2611.25294v1)
- **PDF:** [2611.25294v1.pdf](https://arxiv.org/pdf/2611.25294v1)
- **Authors:** Yueqi Weng, Jie "Jennifer" Lu, fan Yang
- **Published:** 2026-11-18
- **Categories:** cs.HC
- **Summary:** Gaze data provide fine-grained evidence of how learners engage with instructional
content and interface elements, complementing conventional usability evaluation methods.
However, eye-tracking analyses often examine within-slide visual attention and across-
slide navigation separately, limiting understanding of learner interaction throughout
extended learning experiences. This exploratory multi-method study integrated area-of-
interest transitions, gaze entropy, slide-level navigation, and network-based
representations to analyze seven eye-tracking recordings of high school students
interacting with an AI-supported online biology lesson, complemented by three post-
intervention focus groups. Results showed individual differences in within-slide gaze
allocation and switching patterns. Learners followed shared navigation pathways but
differed in revisiting and immediate return behaviors. The focus group findings
highlighted positive perceptions of interactive materials and AI-generated feedback,
alongside usability concerns related to navigation, interface clarity, and assessment
guidance. Together, these outcomes show how integrating multilevel gaze analytics with
learner perspectives can provide complementary evidence for identifying interaction
trends relevant to usability evaluation. Future research should test this approach with
larger, more diverse samples and examine relationships among gaze patterns, usability,
and learning outcomes.

### 2026-11-22 - Design and Evaluation of a Body-Machine Interface as an Alternative Control Paradigm for Pedal-based Sewing Machines

- **arXiv:** [2611.25261v1](http://arxiv.org/abs/2611.25261v1)
- **PDF:** [2611.25261v1.pdf](https://arxiv.org/pdf/2611.25261v1)
- **Authors:** Ashrut Aryal, Rajiv Ranganathan, Ranjan Mukherjee
- **Published:** 2026-11-18
- **Categories:** cs.HC
- **Summary:** Body-machine interfaces (BoMIs) exploit body movements to control assistive devices;
they have been evaluated primarily in tasks such as cursor control or robotic
manipulation where the entire movement repertoire is devoted toward device control.
However, tasks with multiple concurrent processes require the user to share the movement
repertoire used for device control with other body movements for task execution. This
issue is examined here in the context of sewing, where the sewing machine is typically
controlled by a pedal in coordination with hand movements for guiding the fabric. We
evaluated the learning of a trunk-controlled BoMI for sewing machine control, and
compared it with conventional pedal control. Twenty-four novice participants (12 BoMI,
12 Pedal) completed 10 trials of a standardized sewing assessment followed by 3 trials
of a transfer task. The BoMI mapped trunk movements to the sewing machine's full
functional repertoire, which included continuous speed control of the needle, and
discrete actions such as presser-foot and needle lifts. The two groups learned at
comparable rates, showing similar completion times and error counts; for both groups,
completion time reduced by approximately 30\%. Additional analyses showed that the BoMI
group had fewer presser-foot lift errors during training and fewer errors on the first
transfer trial. Both groups also exhibited similar subjective workload. These findings
collectively demonstrate that a BoMI interface can support sewing-machine control during
concurrent manual activity, highlighting the potential for using BoMIs for increasing
accessibility in industrial workplace contexts.

### 2026-11-23 - Exploring multimodal AI--XR interactions for software development: From expert perspectives to semantic code outlines

- **arXiv:** [2611.24334v1](http://arxiv.org/abs/2611.24334v1)
- **PDF:** [2611.24334v1.pdf](https://arxiv.org/pdf/2611.24334v1)
- **Authors:** Ilya Zakharov, Alexey Markin, Konstantin Ostroukhov, Alexey Perminov, Roham Koohestani, Ekaterina Koshchenko, et al.
- **Published:** 2026-11-18
- **Categories:** cs.HC, cs.SE
- **Summary:** AI tools can generate code quickly, but developers still need to understand and check
the results. We explore how the enriched multimodal context derived from the extended
reality (XR) workspace might help developers manage this information. We first
interviewed 13 experts in AI, XR, and related fields to identify opportunities and
design challenges (Study 1). These interviews informed two prototypes explored with 12
professional developers (Study 2): four tried a version where the code faded to become
invisible after it was looked at, and eight tried a version that replaced viewed code
sections with short descriptions of their purpose. In the second prototype, head
direction helped determine when to offer a change, while manual input let developers
apply it and reopen the original code. A separate open-ended demonstration with seven
software-engineering researchers provided complementary feedback. Participants' accounts
suggested that descriptions could provide an overview of unfamiliar code and serve as
reminders when revisiting it. However, difficulty comparing descriptions with source
code, headset limitations, and controls that deviates from regular IDE routines could
introduce additional effort. These exploratory findings identify requirements for
attention support: make summaries easy to recognize and access, preserve straightforward
inspection of the original code, and retain familiar navigation and editing practices.
The study contributes to human-centered multimodal systems by showing how the
coordination of input channels and AI-generated representations must account for users'
attention, verification needs, and established ways of working.

### 2026-11-24 - An Experimental Apparatus for Embodied Conversational AI: A Simple Implementation Coupling a Commercial Voice AI with an Avatar

- **arXiv:** [2611.30552v1](http://arxiv.org/abs/2611.30552v1)
- **PDF:** [2611.30552v1.pdf](https://arxiv.org/pdf/2611.30552v1)
- **Authors:** Hiroshi Hamada, Lin Gu
- **Published:** 2026-11-23
- **Categories:** cs.HC
- **Summary:** As generative AI becomes integrated into everyday life, understanding how avatars shape
human-AI interaction and the perception of AI as a social partner is becoming
increasingly important. This paper builds a research instrument on audio-output
coupling, which connects the audio output of a generative AI to an external avatar.
There are two implementations: the browser implementation captures the audio of a tab
selected through screen sharing without installing additional software, and the desktop
implementation captures the audio of the service embedded in the application. Both work
with the voice AI as people ordinarily use it, and as a method neither depends on a
particular service. The implementation reported here, Deskmate, generates speech state,
mouth shape, and expression from low-level features such as voice-band mean amplitude,
RMS, peak, and transients. Because it uses no microphone, speech recognition, or
transcription, Deskmate acquires neither the user's voice nor the content of the
conversation. Records of the conversation remain with the voice AI provider, but none
are kept automatically on the side of Deskmate. Three interchangeable backends are
provided for rendering the avatar: 3D (VRM), 2D (Live2D), and CSS. Deskmate allows
researchers to manipulate avatar presentation as an experimental condition, without
changing the commercial service's interface, voice, or response generation. Because
conversation content is not held fixed, the estimand is the total effect, including the
changes in the participant's speech and the AI's responses that the presentation brings
about. A server edition, served from the researcher's server for online experiments, is
also provided. The effectiveness of avatar presentation has not yet been evaluated; this
paper reports the design and implementation.

### 2026-11-25 - Beyond Average Gains: Probing the Equity--Vulnerability Tension in Structured Visual AI for Learning

- **arXiv:** [2611.31899v1](http://arxiv.org/abs/2611.31899v1)
- **PDF:** [2611.31899v1.pdf](https://arxiv.org/pdf/2611.31899v1)
- **Authors:** Mingyuan Li, Duan Wang, Erick Purwanto, Yihong Wang
- **Published:** 2026-11-24
- **Categories:** cs.HC
- **Summary:** Open-ended conversational AI requires learners to formulate questions, organize learning
paths, and track changing problem states. Structured visual interfaces may ease these
demands, but higher average ratings do not establish that support is experienced
consistently across learner backgrounds and devices. We conducted a randomized study of
graph-algorithm learning, comparing VisualCodeChat (VCC), which combines predefined
learning stages, conversational explanations, and dynamic algorithm visualizations, with
a standard text-based chatbot. We analyzed 282 post-task questionnaires from university
students. In unadjusted comparisons, VCC received significantly higher usability and
perceived effectiveness ratings. We detected no significant between-condition
differences in efficiency, satisfaction, or post-use emotion. Exploratory within-
condition analyses identified differences associated with prior chatbot experience:
infrequent users reported lower adoption and learning-management ratings in the standard
AI condition, while uncomfortable prior chatbot experiences were associated with lower
interaction and layout ratings in the VCC condition. These findings suggest that
improving the average interaction experience is only part of making AI-supported
learning inclusive. Future evaluations should examine whether learners with different
prior experiences can obtain guidance, recover from difficulties, and demonstrate
understanding independently across devices.

### 2026-11-26 - COGENT: A Modular Cognitive Architecture for Agentic User Simulation

- **arXiv:** [2611.31559v1](http://arxiv.org/abs/2611.31559v1)
- **PDF:** [2611.31559v1.pdf](https://arxiv.org/pdf/2611.31559v1)
- **Authors:** Yikun Chi, Adam Davies, Debarati Das, Lin Ai, Scott Counts
- **Published:** 2026-11-23
- **Categories:** cs.AI, cs.HC
- **Summary:** LLM-based user simulation can support interface design, accessibility research, and
interactive-agent evaluation, but standard computer-use agents are optimized for task
completion rather than reproducing how people perceive, reason, and act. We introduce
COGENT (COGnitive agENT), a modular cognitive architecture for simulating user
interaction with desktop interfaces. COGENT draws on established cognitive theories,
such as Norman's action cycle and ACT-R, to enable explainable, intervenable, and
modular user simulation by decomposing the simulation process into cognitive modules
with explicit representations of perception, memory, user state, intentions, and action
selection. We begin by presenting six intervenability demonstrations, each tracing how a
single edit to memory, a user attribute, or a processing module propagates through the
cognitive pipeline to produce a behavioral change. We evaluate COGENT's behavioral and
attributional fidelity across three benchmarks -- AgentNetBench, A11y-CUA, and SENSE-42
-- finding that it achieves statistically significant fidelity gains over computer-use
baselines in reproducing recorded human behavior and recovers the relational structure
among human self-reported psychological states. Together, these demos and evaluations
demonstrate COGENT's utility toward more faithful, explainable, intervenable, and
modular LLM-based cognitive simulations.

### 2026-11-27 - Evaluating Strategies for Multimodal Bidirectional Interactions between Pedestrians and AVs

- **arXiv:** [2611.33581v1](http://arxiv.org/abs/2611.33581v1)
- **PDF:** [2611.33581v1.pdf](https://arxiv.org/pdf/2611.33581v1)
- **Authors:** André Clérigo, Maximilian Schrapel, Pedro Rito, Susana Sargento, Alexey Vinel
- **Published:** 2026-11-25
- **Categories:** cs.HC, cs.NI
- **Summary:** Autonomous Vehicles (AVs) share spaces with Vulnerable Road Users (VRUs) in encounters
where driver cues are absent. This can leave people uncertain whether the vehicle has
noticed them and understood their request. Existing research has studied how AVs
communicate with pedestrians through external human-machine interfaces. This work
investigates bidirectional multimodal VRU-AV interactions combining Augmented Reality
(AR), speech, and gestures. The study follows four stages: literature synthesis of
interactions, a survey with 124 participants, interaction loop implementation, and
feasibility evaluation. Participants preferred AR cues that made vehicle motion or
warnings explicit, high-level voice commands, and conventional gestures. Prototype
measurements revealed a trade-off between faster local processing and more accurate
infrastructure-assisted processing. The demonstration shows bidirectional interaction
using AR wearables and vehicular communications, while leaving decision-making to the
AV. Together, the results support treating AV-VRU interaction as a closed loop of intent
expression, recognition, vehicle decision, and feedback.

### 2026-11-28 - The user who is not there: genealogy and critique of simulated users built with generative AI in UX testing

- **arXiv:** [2611.30674v1](http://arxiv.org/abs/2611.30674v1)
- **PDF:** [2611.30674v1.pdf](https://arxiv.org/pdf/2611.30674v1)
- **Authors:** José Carlos Arcoverde
- **Published:** 2026-11-23
- **Categories:** cs.HC
- **Summary:** Usability testing depends on people, and people's time does not speed up at the pace
that software production demands. Large language models (LLMs) now promise to remove
people from testing by generating simulated users that browse websites, answer
questionnaires and give interviews. This paper examines how academic research
understands that promise. It combines a critical literature review with a genealogical
reading that follows the simulated user from the cognitive models of the 1980s to
current generative agents. The paper makes four claims. First, testing without the user
is an old aim of human-computer interaction (HCI), and cost has always justified it.
Second, the validity criterion for user models shifted from predictive precision to
believability, and recent studies that return to precision report weak results. Third,
simulated participants conflict with the values of academic research and with methods
that treat participation as a political right, with Participatory Design as the limit
case. Fourth, the Latin American literature found in this review uses generative AI to
support expert inspection and contains no study of synthetic users. That gap leaves open
questions about who gets represented and about research ethics regulation in Brazil. The
paper closes with an agenda of open problems. As part of its method, it reports that the
review itself used an LLM as research assistant, and it discusses what that implies.

### 2026-11-29 - MidasTUI: Instant Tangible User Interfaces for Wearable Displays using Everyday Objects

- **arXiv:** [2611.34945v1](http://arxiv.org/abs/2611.34945v1)
- **PDF:** [2611.34945v1.pdf](https://arxiv.org/pdf/2611.34945v1)
- **Authors:** Wen Ying, Xuweiyi Chen, Zezhou Cheng, Seongkook Heo
- **Published:** 2026-11-25
- **Categories:** cs.HC
- **Summary:** While wearable displays can bring digital workspaces anywhere, interaction remains
limited by mid-air gestures that lack tactile feedback and induce fatigue, or
controllers that are cumbersome to carry. We present MidasTUI, a system that instantly
transforms arbitrary everyday objects into opportunistic tangible user interfaces
through brief interaction demonstrations. For example, a user can slide an earbud case
across a table as a mouse, enabling opportunistic interaction without carrying a
dedicated input device. MidasTUI detects when a user is holding and moving an object
using the wearable display camera and a Transformer-based temporal classifier. It then
infers the intended input modality (e.g., slider, mouse, keypad) from hand movement and
maps the tracked hand-object interaction to an application function. Our evaluations
demonstrate reliable cross-object and cross-user generalization. A comparative user
study further shows that grounding interaction in everyday objects reduces physical
burden and improves perceived usability and control relative to mid-air interaction.

### 2026-11-30 - RealityTrace: An Extended Reality Interface for Human-AI Embodied Problem Solving

- **arXiv:** [2611.39219v1](http://arxiv.org/abs/2611.39219v1)
- **PDF:** [2611.39219v1.pdf](https://arxiv.org/pdf/2611.39219v1)
- **Authors:** Yunhao Luo, Arthur Caetano, Irene Li, Tobias Höllerer, Misha Sra
- **Published:** 2026-11-29
- **Categories:** cs.HC
- **Summary:** While XR-based task guidance has been widely explored through in-situ visualizations and
step-by-step instructions, these systems assume predefined procedures and documented
solutions. Many real-world physical problems lack this structure, requiring users to
form hypotheses, test approaches, and backtrack through multiple possible solution
paths. We present RealityTrace, an XR interface designed to support process documenting
and tracing during open-ended, embodied problem solving. RealityTrace helps users
externalize observations, track hypotheses, and record intermediate actions directly
within the physical workspace. This supports tasks such as hardware debugging, device
repair, and multi-path puzzles, where neither the user nor the system has prior
knowledge of the solution. By capturing the embodied problem-solving process as it
unfolds, RealityTrace enables users to revisit previously attempted procedures, organize
alternative approaches, and share documented solution paths and outcomes for
collaborative problem solving.

### 2026-12-03 - Human-AI Chain-of-Thought, a collaborative workspace for sensemaking, visualization, steering, validation, and trust

- **arXiv:** [2611.40014v1](http://arxiv.org/abs/2611.40014v1)
- **PDF:** [2611.40014v1.pdf](https://arxiv.org/pdf/2611.40014v1)
- **Authors:** Nathan Conklin, Chris North
- **Published:** 2026-11-29
- **Categories:** cs.HC
- **Summary:** In long conversations with reasoning models, prompts, answers, assumptions, evidence,
and intermediate reasoning are spread across interfaces, making them difficult to
inspect or revise together. We propose Human-AI Chain-of-Thought, a persistent
collaborative workspace in which users can inspect and revise the record of their
reasoning with an AI. Knowledge Cards link each exchange to available reasoning
artifacts, provenance, and reconstructed reasoning structures. Users inspect these
through linked textual and graphical views. Proposed branch-based interactions let users
annotate, challenge, endorse, and selectively revise the context used for subsequent
generation. Multiscale navigation and consequence-guided attention are intended to help
users inspect long reasoning histories. The observability requirements distinguish
generated rationales, external evidence, mechanistic measurements, and activation-based
readouts. We present a prototype and an evaluation agenda for comprehension, steering,
and calibrated reliance. We argue that explainable AI should help users inspect and
revise shared reasoning throughout a conversation, as well as explain individual
answers.

### 2026-12-04 - AreaCatcher: Microgesture-Based Quasi-mode Parallel Multi-selection for Gaze+Pinch

- **arXiv:** [2612.05181v1](http://arxiv.org/abs/2612.05181v1)
- **PDF:** [2612.05181v1.pdf](https://arxiv.org/pdf/2612.05181v1)
- **Authors:** Jinwook Kim, Chaeeun Lee, Hemant Bhaskar Surale, Seokjun Kang, Sang Ho Yoon, Jeongmi Lee, et al.
- **Published:** 2026-12-03
- **Categories:** cs.HC
- **Summary:** Multi-target interaction is essential to better support productivity in XR, yet the
standard Gaze+Pinch model lacks seamless support for parallel multi-selection.
Furthermore, while microgestures expand input expressivity, their practical integration
with the primary Gaze+Pinch paradigm remains a critical gap in current research. To
address this gap, we propose AreaCatcher, a set of techniques for entering quasi-modes
and specifying a target area using eyes and hands alone. In a systematic user
evaluation, we investigated the design space of three quasi-modes (semi-pinch,
microgesture tap, and middle-finger pinch) paired with two area-selection approaches
(hand-, gaze-pointing). The results revealed a clear speed-accuracy trade-off: the semi-
pinch was the fastest but prone to false activations, and users strongly preferred
pairing it with gaze-driven area definition, which maximized usability and significantly
reduced hand movement, errors, and physical effort. We demonstrate its utility in rapid
file management and object control scenarios. Overall, AreaCatcher advances XR
productivity through efficient multi-target manipulation.

### 2026-12-05 - Persuading Metrics: How User Evaluation Data Shapes Professional Designers' Willingness to Reject Dark Patterns

- **arXiv:** [2612.04421v1](http://arxiv.org/abs/2612.04421v1)
- **PDF:** [2612.04421v1.pdf](https://arxiv.org/pdf/2612.04421v1)
- **Authors:** Hauke Sandhaus, Doris Maria Rhomberg, Helen Nissenbaum
- **Published:** 2026-12-01
- **Categories:** cs.HC
- **Summary:** In product practice, UX evaluation tools are often treated as neutral measurement
instruments, yet the metrics designers see may determine what they can recognize as
ethically problematic. In a randomized three-condition experiment, 141 UX professionals
evaluated social media interfaces containing dark patterns, with or without dashboards
summarizing ratings from 126 users. When dashboards included persuasion-focused items
alongside standard User Experience Questionnaire (UEQ) data, designers rejected
manipulative interfaces at nearly double the rate of a no-data baseline (56.2% vs.
30.0%); UEQ data alone produced an intermediate shift (43.9%). Confidence stayed high:
designers without evaluation data were confidently uncalibrated. Analysis of 1,403
written justifications showed that persuasion-focused data shifted reasoning from
business-focused and aesthetic reasoning toward manipulation awareness and ethics-
focused reasoning. We introduce indecent persuasion, behavioral influence users
experience as pressuring, addictive, covert, or deceptive, as a dimension of user
experience standard instruments fail to capture.

### 2026-12-06 - The Curious Case of Character.Ai! Design Intent, Situated Use, and the Talking Machine: An HCI Perspective

- **arXiv:** [2612.04575v1](http://arxiv.org/abs/2612.04575v1)
- **PDF:** [2612.04575v1.pdf](https://arxiv.org/pdf/2612.04575v1)
- **Authors:** Shivam Shukla
- **Published:** 2026-12-02
- **Categories:** cs.HC
- **Summary:** Conversational agents have long invited people to treat them as social others.
Weizenbaum observed this with ELIZA in the 1960s, and the Computers Are Social Actors
paradigm later showed that people apply social rules to computers even when they know
they are machines. Large language models have made this tendency far easier to evoke,
and far cheaper to sustain at scale. Character.AI is a platform on which users converse
with and create large language model (LLM)-driven "characters." This paper examines the
platform as a designed artifact and asks how three things relate: 1) the intentions of
its designers, 2) the users its interface assumes, and 3) the ways users actually use
it. Drawing on the founders' public statements, the company's own technical reporting,
empirical research on its users, and the litigation that followed the suicide of a
14-year-old user, Sewell Setzer III, I trace how a system presented as entertainment
came to function, for many users, as a source of companionship and emotional support. I
identify three tensions: 1) between stated purpose and situated use, 2) between the user
inscribed in the interface and the interaction the interface invites, and 3) between the
designers' own research knowledge and their product choices. I argue that these tensions
are predictable outcomes of designing for anthropomorphic engagement rather than
incidental failures, and I close with a few implications for HCI research on companion-
like AI.

### 2026-12-07 - When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction

- **arXiv:** [2612.07780v1](http://arxiv.org/abs/2612.07780v1)
- **PDF:** [2612.07780v1.pdf](https://arxiv.org/pdf/2612.07780v1)
- **Authors:** Satwik Ram Kodandaram, Monalika Padma Reddy, Xiaojun Bi, Jiawei Zhou, IV Ramakrishnan, Vikas Ashok
- **Published:** 2026-12-04
- **Categories:** cs.AI, cs.CL, cs.HC
- **Summary:** Existing evaluations of computer-use agents (CUAs) largely rely on predefined benchmark
tasks and end-to-end success metrics, offering limited insight into everyday use. They
seldom consider accessibility, leaving it unclear how effectively CUAs support blind
screen-reader users navigating visually complex applications. We present a human-
centered evaluation grounded in real-world interaction data from a three-week diary
study with 8 blind screen-reader users. Using OLLA, a screen-reader-accessible CUA
prototype, participants issued 1,258 commands across 12 desktop applications. We
evaluated five CUAs on these participant-generated commands using task outcomes, step-
level progress, and execution traces, complemented by interviews. The best-performing
agent completed 52.5% of commands, while its partially completed attempts achieved 68.3%
of required steps on average. Failures involved interface grounding, constraint
tracking, and task termination; participants also emphasized contextual explanations,
situated assistance, and control over agent actions. These findings motivate human-
centered, accessibility-aware evaluations that assess not only task completion but also
the reliability and usefulness of agents in blind users' everyday computer interaction.

### 2026-12-08 - Who Controls What in Human-Robot Manipulation? A Framework and Study of Shared Control

- **arXiv:** [2612.09240v1](http://arxiv.org/abs/2612.09240v1)
- **PDF:** [2612.09240v1.pdf](https://arxiv.org/pdf/2612.09240v1)
- **Authors:** Yifan Sun, Yikuan Fang, Yuanliu Huang, Lesong Jia, Na Du, Changliu Liu
- **Published:** 2026-12-05
- **Categories:** cs.RO, cs.HC
- **Summary:** As robots become more intelligent, human commands can shift from low-level motion
guidance to high-level semantic instructions specifying desired outcomes. This shift
raises three questions: How much detail do users choose to provide? What do they teach
the robot? What information do they need in return? We examine these questions through
three aspects of human-robot interaction: command granularity, teaching, and execution
feedback. For robotic manipulation, we define four autonomy levels ranging from direct
motion guidance to task-level goals and implement them in SHARE (Safe Human-Robot
Collaboration under Augmented Reality Environment), an augmented reality platform that
supports grasp teaching and visual execution feedback. An exploratory retrospective
analysis of 96 sorting trials involving 24 participants shows that users frequently
combined direct control with bounded task autonomy. Taught grasp parameters were
subsequently used in autonomous execution. Interviews further revealed that participants
valued grasp teaching when they anticipated reuse and appreciated visual feedback for
understanding the robot's current and upcoming actions. These findings inform the design
of shared-control interfaces that support commanding, teaching, and supervising robots
across different autonomy levels. The project website and source code are available at
https://intelligent-control-lab.github.io/share/

### 2026-12-09 - Visitor Acceptance of a Hybrid Human-AI Walking Tour

- **arXiv:** [2612.14714v1](http://arxiv.org/abs/2612.14714v1)
- **PDF:** [2612.14714v1.pdf](https://arxiv.org/pdf/2612.14714v1)
- **Authors:** Mark Bugeja, Matthew Kenely, Matthew Mangion, Dylan Seychell
- **Published:** 2026-12-09
- **Categories:** cs.AI, cs.CY, cs.HC
- **Summary:** Conversational technologies are reshaping heritage interpretation, yet field evidence
from live guided tours remains scarce. This paper presents an exploratory pilot study of
a hybrid human-AI walking tour in Valletta, Malta, in which visitors conversed with
large language model (LLM) personas of historical figures alongside a licensed human
guide. Post-tour questionnaires (n = 34) measured omnichannel seamlessness, parasocial
interaction, narrative transportation, and perceived informational value, all showing
strong internal consistency (alpha = .85-.88). Results reveal a satisfaction-preference
paradox. Nearly all visitors (97%) rated the experience positively, yet a majority (53%)
still preferred purely human-guided tours and only 18% preferred the hybrid format.
Parasocial interaction with the historical persona, not technical seamlessness, was
associated with both satisfaction and format preference. The setting constitutes a most
likely case. Respondents were predominantly frequent AI users drawn from one of the EU's
most AI-adopting populations, suggesting the relational barrier identified here
generalises a fortiori to less AI-primed markets. Implications for persona-centred
design and for the guiding profession are discussed.

### 2026-12-11 - Heads-Up Agentic Interactions: Opportunities and Challenges

- **arXiv:** [2612.16150v1](http://arxiv.org/abs/2612.16150v1)
- **PDF:** [2612.16150v1.pdf](https://arxiv.org/pdf/2612.16150v1)
- **Authors:** Shengdong Zhao, Hai-Ning Liang, Haiming Liu, Nuwan Janaka, Ian Oakley
- **Published:** 2026-12-10
- **Categories:** cs.HC, cs.AI
- **Summary:** Large language models are moving from question-answering systems toward agents that
plan, call tools, and execute tasks over extended periods. Building on recent work that
decomposes human-AI collaboration into specification, process, and evaluation alignment,
we describe three recurring human actions in delegated work: specifying a goal,
monitoring progress, and evaluating output. We refer to this pattern as the Specify-
Monitor-Evaluate (S-M-E) cycle. When users coordinate multiple concurrent agents, the
cycle creates an intermittent rhythm of attention, with high involvement at the
beginning and end of a task and lighter monitoring during autonomous execution. The
interaction problem is therefore not only how to control an agent, but how to support
repeated specification, monitoring, and evaluation without drawing users away from
ongoing physical activity. We argue that optical see-through smart glasses are a
promising platform for this problem because they combine persistent availability with
situated presentation in the physical world. We identify three research challenges for
heads-up agentic interaction: low-friction specification, glanceable but information-
rich monitoring, and precise correction.

### 2026-12-12 - Spatial++: Investigations in Embodied Interaction Configurations for Co-Creating with Real-Time Generative AI

- **arXiv:** [2612.15248v1](http://arxiv.org/abs/2612.15248v1)
- **PDF:** [2612.15248v1.pdf](https://arxiv.org/pdf/2612.15248v1)
- **Authors:** Summer Chao, Dina El-Zanfaly
- **Published:** 2026-12-09
- **Categories:** cs.HC, cs.ET, cs.MM
- **Summary:** Recent advances in real-time generative AI enable evolving outputs, yet how embodied and
spatial interactions support creative engagement beyond screen-based input remains
underexplored. We present a research-through-design investigation of three embodied
interaction probes: a tangible probe using colored clay, a sound-based probe using
musical instruments, and a probe using hand poses and movements. Through a user study (N
= 24), we examined how these configurations shaped sense-making, interaction strategies,
perceived agency, and co-creation. Our findings show that embodied action enabled
immediate exploration and real-time feedback supported experimentation, but perceived
agency depended on legible action-output relationships. Participants described co-
creation when they recognized their influence while AI introduced variation; when that
influence was obscured, unpredictability was experienced as reduced control. Prior
embodied experience shaped which configurations felt intuitive. We contribute design
considerations for embodied, real-time human-AI co-creation, centered on legible
mappings, recognizable human influence, adjustable generative variation, and diverse
forms of embodied expression.

### 2026-12-13 - Designing Persistent Musical Metaverses: A Multi-Dimensional Framework for Interaction, Collaboration and Creative Space Organization

- **arXiv:** [2612.13255v1](http://arxiv.org/abs/2612.13255v1)
- **PDF:** [2612.13255v1.pdf](https://arxiv.org/pdf/2612.13255v1)
- **Authors:** Michel Buffa, Adam Mir-Sadjadi, Samuel Demont, Yassine Qat, Pierre Constantin, Florent Robert, et al.
- **Published:** 2026-12-08
- **Categories:** cs.HC
- **Summary:** Persistent Musical Metaverses are immersive virtual environments where musicians create,
collaborate, and develop musical projects over extended periods. While existing Musical
XR systems have primarily focused on immersive interaction and virtual instruments, they
provide limited support for organizing collaborative activities and ensuring the long-
term continuity of creative work. This paper proposes a multi-dimensional framework for
designing Persistent Musical Metaverses, structured around three complementary design
dimensions: Interaction, Collaboration, and Creative Space Organization. Unlike these
functional dimensions, Persistence is treated as a transversal design principle
preserving their state across successive sessions and enabling creative continuity over
time. The framework is instantiated through WAM Jam Party, an open WebXR platform based
on the Web Audio Modules (WAM) standard. The Interaction dimension supports modular
immersive instruments and expressive gesture-to-sound mappings; the Collaboration
dimension introduces workspace awareness, acoustic territories, and configurable
collaborative roles; and the Creative Space Organization dimension structures persistent
identities, projects, reusable collaborative sessions, and sharing mechanisms supporting
long-term creative communities. A formative qualitative evaluation has been designed
with musicians and instructors from the Nice Conservatory of Music to assess the
artistic and pedagogical relevance of the proposed framework. Beyond its implementation,
this work argues that future Musical Metaverses should be designed by jointly
considering interaction, collaboration, creative space organization, and transversal
persistence as complementary foundations.

### 2026-12-15 - MCP-Web: Effortlessly Exposing Frontend State, Actions, and UIs as Tools to AI Agents at Scale

- **arXiv:** [2612.19621v1](http://arxiv.org/abs/2612.19621v1)
- **PDF:** [2612.19621v1.pdf](https://arxiv.org/pdf/2612.19621v1)
- **Authors:** Fritz Lekschas, Emily Reif
- **Published:** 2026-12-12
- **Categories:** cs.SE, cs.AI, cs.CL, cs.HC
- **Summary:** AI agents that operate web apps can increase accessibility and productivity, but users
should be able to take over at any point. Such human-AI parity is hard to achieve when
agents act through a different path than the user, such as a backend MCP server. We
argue that designing a web app around declarative reactive state makes parity
straightforward: every state only needs to be reachable by the user through the GUI and
by the agent through tools generated from the state's schema. For large schemas, the
tools are the hard part: strict tool calling rejects them, and it remains unclear which
alternative works best. We present MCP-Web, a set of open-source libraries that expose a
web app's state, actions, and UI as Model Context Protocol (MCP) tools even when the
state is large. To find a scalable design, we compared JSON and code interfaces, with
one tool for the whole schema or many small tools, on three visualization grammars with
schemas of 42k to 385k tokens, using six model settings over 4,320 generations. With
full documentation, one JSON or code tool reached similar quality, but many small tools
averaged 9-19x more tokens than one program calling them. Hence, MCP-Web defaults to
JSON tools and offers a code tool with a schema index for large schemas.

### 2026-12-16 - Sipping Wine in VR: Enhancing Immersed Product Testing Research with Mixed Reality Interactions

- **arXiv:** [2612.24885v1](http://arxiv.org/abs/2612.24885v1)
- **PDF:** [2612.24885v1.pdf](https://arxiv.org/pdf/2612.24885v1)
- **Authors:** Imogen Barker, Martin Flintham, Rebecca Ford, Qian Yang
- **Published:** 2026-12-15
- **Categories:** cs.HC
- **Summary:** Immersive product testing studies digitally recreate relevant physical environments to
understand contextual effects on product experiences. However, they often break
immersion by requiring participants to transition out of the virtual environment to
allow product interactions and data collection. Immersive methods that combine physical
product interactions with data collection are required to minimise these transitions.
Moreover, conducting product testing requires facilitation by the researcher running the
study, which is problematised by the immersion of the participant. We present a platform
that integrates augmented virtuality through passthrough, enabling users to interact
with physical objects within virtual environments. This is complemented by custom
glassware, which further affords natural wine-drinking behaviours while wearing Head-
Mounted Displays. Users completed a semi-self-facilitated study journey through various
virtual environments, providing real-time responses via embodied interactions with
virtual questionnaire interfaces. We present findings from a qualitative study using
this approach to trial wine consumption in virtual contexts. We present lessons for
integrating mixed-reality interactions into product testing studies, combining physical
consumables with virtual content and introducing in-situ data collection to reduce
disruptive transitions.

### 2026-12-16 - A Lightweight Standalone VR Environment for Procedural Lunar Gateway Training: Design, Implementation and Preliminary Evaluation

- **arXiv:** [2612.24266v1](http://arxiv.org/abs/2612.24266v1)
- **PDF:** [2612.24266v1.pdf](https://arxiv.org/pdf/2612.24266v1)
- **Authors:** Azamat Maraimbekov, Maciej Grzeszczuk, Kinga Skorupska
- **Published:** 2026-12-15
- **Categories:** cs.HC
- **Summary:** Space exploration missions require astronauts to perform standardized operational
procedures under demanding environmental conditions, and VR has therefore become an
important component of astronaut training. Many existing solutions, however, rely on
high-end hardware and instructor-intensive workflows. This paper presents a lightweight,
modular proof-of-concept training environment designed specifically for standalone VR
headsets. The system recreates selected Lunar Gateway operational scenarios, including
zero-gravity locomotion, emergency response and EVA procedures, with contextual just-in-
time instructional support. An initial user study (n=10) with participants without prior
spaceflight experience examined user experience, task execution and immediate knowledge
recall. Although the~study is exploratory and limited by its sample size, it
demonstrates the feasibility of delivering a modular VR environment on resource-
constrained standalone hardware and lays the groundwork for future adaptive training
environments incorporating continuous human-performance assessment.

### 2026-12-17 - A person-centred approach to human-agent collaboration: User heterogeneity and the role of partner identity

- **arXiv:** [2612.26126v1](http://arxiv.org/abs/2612.26126v1)
- **PDF:** [2612.26126v1.pdf](https://arxiv.org/pdf/2612.26126v1)
- **Authors:** Jianan Zhou, Ranya Aloufi, David Boyle, Talya Porat, Nejra van Zalk
- **Published:** 2026-12-16
- **Categories:** cs.HC
- **Summary:** Human-agent collaboration is not experienced uniformly across users, yet this
heterogeneity is often obscured by variable-centred analyses that focus on population-
level relationships and provide limited insight into how multiple user characteristics
combine within individuals. This study employed Latent Profile Analysis (LPA), a person-
centred approach, to identify distinct profiles based on AI-related orientation and
collaborative disposition (N = 241). Four profiles were identified: AI-cautious,
modestly collaborative; AI-receptive, collaborative; AI-engaged, collaborative; AI-
enthusiastic, highly collaborative. The study investigated how these profiles manifested
in collaboration with an LLM-powered chatbot, presented as a transparently disclosed AI
partner or as a purported human partner, in the NASA Moon Survival Task. Specifically,
the study examined whether these profiles were associated with functional, experiential,
and social-relational dimensions of collaboration, and whether these associations varied
by partner identity (AI vs. human). Results showed that profile differences emerged in
subjective collaboration experience but not objective collaboration outcome. Stronger
differences were observed in partner perceptions, with differences in perceived warmth,
trust, and closeness amplified when the partner was identified as AI. This study
demonstrates the value of person-centred approaches for understanding user heterogeneity
in human-agent interaction and offers implications for the inclusive design of AI
collaborators.

### 2026-12-18 - IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR

- **arXiv:** [2612.28180v1](http://arxiv.org/abs/2612.28180v1)
- **PDF:** [2612.28180v1.pdf](https://arxiv.org/pdf/2612.28180v1)
- **Authors:** Bertram Taetz, Janki Dodiya, Armin Grasnick, Gabriele Bleser-Taetz
- **Published:** 2026-12-17
- **Categories:** cs.RO, cs.AI, cs.HC
- **Summary:** Virtual agents in Extended Reality (XR) increasingly need to interpret human movement,
respond to language and scene context, and produce embodied actions under real-time and
computational constraints. This paper presents IMA-XR, a conceptual architecture and
research agenda for interactive motion agents based on Small Foundation Models (SFMs)
and continual personalization. Building on an initial XR motion-agent architecture and
offline prototype, IMA-XR generalizes the system perspective by integrating multimodal
capture, scene-aware reasoning, motion-language processing, hybrid modular memory, and
embodied execution in a closed interaction loop. It outlines a continual-learning design
that combines retrieval-based in-context adaptation with parameter-efficient in-weight
learning, and discusses proactive clarification and contact-aware physical interaction
as architectural capabilities. Four application scenarios, sign-language assistance,
humanoid robotics and assembly, industrial ergonomics, and healthcare, illustrate the
intended scope. Finally, the paper proposes evaluation dimensions for motion-language
quality, scene and contact consistency, real-time performance, continual adaptation, and
user-centered effectiveness. The contribution is architectural and conceptual: a
complete implementation and empirical validation of the integrated framework remain
future work.

### 2026-12-19 - FoodBody: Exploring Multidimensional Human Self-Prediction with Personalized AI Agents in Everyday Eating Decisions

- **arXiv:** [2612.27967v1](http://arxiv.org/abs/2612.27967v1)
- **PDF:** [2612.27967v1.pdf](https://arxiv.org/pdf/2612.27967v1)
- **Authors:** Minsol Michelle Kim, Chelsea E. Boccagno, Navya Tiwari, Chenyu Zhang, Paul Pu Liang
- **Published:** 2026-12-17
- **Categories:** cs.HC, cs.AI
- **Summary:** Beyond improving AI's ability to model and predict users, can we help people better
anticipate the outcomes of their own choices? We explore human self-prediction as an
explicit design and evaluation target for personalized AI. We present FoodBody, a mobile
app supporting repeated prediction-experience-reflection practice, with agents drawing
on personal histories to resurface past experiences (Retrospective) or suggest forecast-
informed alternatives (Prospective) at subsequent meal decisions. In a three-week mixed-
methods field study (N = 34; 1,011 logged meals), participants were randomly assigned to
predict either multidimensional Body outcomes or Decision satisfaction, with on-demand
AI support during Week 2. Self-prediction accuracy improved significantly within both
conditions during and after AI support relative to baseline; experienced decision
satisfaction increased more under Decision focus; and self-reported Body-Food Choice
Congruence increased from pre- to post-study. Despite higher ratings for Prospective
support, interviews revealed distinct uses for both orientations, informing when and how
personal agents can support human self-prediction in everyday decisions.

### 2026-12-20 - Digital Twins for Chemical Engineering Research, Education, and Outreach

- **arXiv:** [2612.27644v1](http://arxiv.org/abs/2612.27644v1)
- **PDF:** [2612.27644v1.pdf](https://arxiv.org/pdf/2612.27644v1)
- **Authors:** Victor M. Zavala, Angan Mukherjee, Joseph C. Flory
- **Published:** 2026-12-16
- **Categories:** cs.CY, cs.ET, cs.HC
- **Summary:** We present a perspective on what digital twins are and how they can serve chemical
engineering research, education, and outreach. We view a digital twin as a virtual
replica of a physical system that provides an immersive experience of its behavior, as a
flight simulator does for an aircraft, and that can be used offline or connected to
online data. We outline the key interconnected elements of a digital twin: data,
physics, decisions, visualization, and inference. We argue that visualization is a
central element of a digital twin that enables a realistic, interactive, 3D rendering of
the system that is driven by a physical model and by data; inference is also a key
element, as this extends visualization to variables that cannot be observed (e.g.,
internal states). Because a twin integrates these elements in a single object that can
be examined at several scales (e.g., from molecular to equipment and to process scales),
it also fosters systems thinking and multi-scale thinking. We emphasize that the
creation of digital twins has been greatly facilitated by the emergence of large
language models, which make it easier to generate, orchestrate, and validate visual
renderings, physical models, algorithms, and interfaces that a twin requires. This
allows practitioners and students to build twins, but we highlight that verification via
engineering judgment and data is key to enable realism and consistency. We also
highlight the synergy between digital twins and video games, in order to emphasize how
twins are powerful tools that enable education and outreach. We describe the concept,
philosophy, and workflow that we used to design a collection of twins with a state-of-
the-art language model that connect different chemical engineering concepts and that
target different uses and audiences.

### 2026-12-21 - Embedding Human Spatial Experience in Architectural Design Tools: An HCI Bridging Lens across Cognitive Science, Neuroscience, AI and Design

- **arXiv:** [2612.27567v1](http://arxiv.org/abs/2612.27567v1)
- **PDF:** [2612.27567v1.pdf](https://arxiv.org/pdf/2612.27567v1)
- **Authors:** Esen K. Tütüncü, Yang Chen Lin, Lara Gregorians, Nayeon Kim, Yuqin Zhong, Bon Adriel Aseniero, et al.
- **Published:** 2026-12-16
- **Categories:** cs.HC
- **Summary:** Architectural design shapes human spatial experience: how people perceive, navigate,
feel, and act in built environments. Yet design tools, including increasingly capable AI
systems, mostly evaluate geometry and physical performance rather than human experience.
Relevant knowledge exists across cognitive science, neuroscience, environmental
psychology, design computing, architectural practice, and HCI, but these communities
differ in how they define experience, produce evidence, and translate it into design
decisions. This workshop brings them together, using HCI as a bridging lens: its focus
on people, interaction, and situated decisions can connect experiential evidence with
design needs and tool interactions. Participants will identify concrete design questions
at these intersections, explore how experience-informed tools and workflows can help
designers and occupants voice concerns, interpret evidence, and compare alternatives,
and build a shared research agenda. Outcomes include a research roadmap, collaboration
pathways, and a shared vocabulary across communities.

### 2026-12-22 - Beyond Knowledge Transfer: Non-Human Embodiment for Environmental Education

- **arXiv:** [2612.35200v1](http://arxiv.org/abs/2612.35200v1)
- **PDF:** [2612.35200v1.pdf](https://arxiv.org/pdf/2612.35200v1)
- **Authors:** Htet Htet June Han, Qi Zhen Hwang, Zhao Weidong, Mou Qi Teo, Runze Cai, Anand Bhojan
- **Published:** 2026-12-21
- **Categories:** cs.HC
- **Summary:** Effective conservation education must communicate ecological facts while also making
distant environmental threats personally meaningful. Virtual reality (VR) may support
this goal by allowing learners to experience such threats from a non-human perspective,
yet it remains unclear whether embodied interactive VR primarily improves factual
learning, affective engagement, or both. We present EcoShift VR, a dual-ecosystem
experience in which users embody either a Sunda pangolin facing pollution and poaching
or a blue shark facing pollution and bycatch. We evaluated EcoShift VR in a controlled
2x2 between-subjects study (N=40) comparing Medium (embodied interactive VR vs. lecture-
style informational video) and Ecosystem (terrestrial vs. marine). As the media differed
jointly in immersion, embodiment, agency, and interaction, their individual
contributions cannot be isolated. All four conditions showed significant within-group
factual knowledge gains after Holm--Bonferroni correction across the four paired
comparisons, with no significant Medium effect on knowledge gain. Before multiplicity
correction, 10 of the 13 Medium effects were statistically significant and favored
embodied interactive VR, including nature connectedness, state empathy, perceived
environmental awareness, and several curiosity and inquisitiveness measures.After Holm--
Bonferroni adjustment across the 13 Medium comparisons, only the three state-empathy
subscales (affective, cognitive, and associative) and the post-experience domain-
specific curiosity composite remained statistically significant. A secondary within-
condition analysis also identified a significant increase in nature connectedness for VR
--Marine (p_Holm=.0053), although the overall Medium effect on nature connectedness did
not survive correction.

### 2026-12-23 - ClarifyVA: Uncertainty-Aware Proactive Clarification for Human-LLM Agent Collaborative Visual Analytics

- **arXiv:** [2612.34785v1](http://arxiv.org/abs/2612.34785v1)
- **PDF:** [2612.34785v1.pdf](https://arxiv.org/pdf/2612.34785v1)
- **Authors:** Yuheng Zhao, Xinhang Xie, Yicheng Gao, Tongyu Wu, Jielin Feng, Yu Zhang, et al.
- **Published:** 2026-12-21
- **Categories:** cs.HC
- **Summary:** Large language model (LLM) agents increasingly support visual analytics by generating
data processing, statistical analysis, and visualization workflows from natural-language
queries. However, ambiguous queries can produce plausible workflows that misalign with
users' latent intent, requiring costly post-hoc correction. Preventing such misalignment
requires agents to identify consequential ambiguity before execution while avoiding
unnecessary interruptions. We introduce ClarifyVA, an uncertainty-aware proactive
clarification framework for agentic visual analytics that uses a decision-theoretic
method for determining what and whether to clarify. ClarifyVA approximates uncertainty
about users' latent analytical intent through a belief distribution over generated
candidate plans and identifies key divergent decision dimensions among plans. It selects
clarification questions by balancing their expected value of clarification against
interaction cost to decide whether and what to clarify. User responses will update the
plan belief across multi-turn collaboration, progressively constraining the agent's
execution. We implement ClarifyVA as an interactive prototype and evaluate it through a
technical evaluation, case studies, and a user study. ClarifyVA improved outcome
accuracy and clarification quality on controlled tasks, supported open-ended expert
analysis, and increased perceived alignment and trust while reducing workload. These
results demonstrate that proactive clarification can support more reliable and efficient
human-LLM agent visual analytics.

### 2026-12-24 - Guidelines for Using LLM-Based Personas in Automated Evaluation: Lessons from 27 Human-Centered Datasets

- **arXiv:** [2612.39256v1](http://arxiv.org/abs/2612.39256v1)
- **PDF:** [2612.39256v1.pdf](https://arxiv.org/pdf/2612.39256v1)
- **Authors:** Mingyuan Zhong, James Fogarty, Jacob O. Wobbrock
- **Published:** 2026-12-23
- **Categories:** cs.HC
- **Summary:** LLM personas are increasingly used in human-centered evaluation tasks, including user
experience and accessibility evaluation, yet their effectiveness across tasks remains
under-explored. There is especially strong concern when LLMs are used to represent
people with different needs and lived experiences. We surveyed and analyzed 27 open
datasets to investigate: (1) when to use persona-based prompting, (2) how to utilize a
person's history, and (3) how to estimate a group's distribution of opinions. Our
findings include: personas can help detect user-specific issues but may also increase
false positives; an individual's rating history can improve prediction accuracy, but not
item ranking alignment; prompting with multiple different personas on the same question
provides little additional predictive value compared to prompting only once. We
synthesize all our findings into 11 design guidelines. Although our experiments focus on
structured tasks, they reveal strategies and risks that may inform more complex persona
applications. An interactive version of the guidelines is available at https://llm-
persona.github.io/ .

### 2026-12-25 - Do Critical Questions Improve Argument Evaluation? An Experimental Study

- **arXiv:** [2612.41090v1](http://arxiv.org/abs/2612.41090v1)
- **PDF:** [2612.41090v1.pdf](https://arxiv.org/pdf/2612.41090v1)
- **Authors:** Blanca Calvo Figueras, Ramon Ruiz-Dolz, Clara Seyfried, Rodrigo Agerri
- **Published:** 2026-12-24
- **Categories:** cs.HC, cs.CL
- **Summary:** Artificial Intelligence (AI) systems increasingly support cognitive tasks, raising the
challenge of designing systems that augment rather than replace human reasoning. We
investigate this challenge by drawing on critical questions (CQs): cognitive tools from
argumentation theory that support human reasoners by identifying potential weaknesses in
arguments. Rather than producing judgments on users' behalf, our approach supports
reflective reasoning by suggesting CQs while leaving the evaluation itself to the user.
We report a three-phase experiment (N=201) examining whether suggesting CQs improves
argument strength assessment and whether this improves participants' ability to
formulate CQs independently. Results show that critical questioning significantly
improves argument strength assessment, whether formulated by users or suggested by the
system. However, participants struggled to formulate CQs on their own, with only 38.13%
of their initial questions being critical. Moreover, interacting with suggested CQs
produced no clear improvement in the ability to generate CQs, with only small gains
observed among participants with higher education. These findings suggest critical
questioning is an effective tool for argument evaluation, but learning to formulate such
questions independently remains difficult. More broadly, our findings support the design
of AI systems that guide rather than replace human judgment, an approach that may help
foster reasoned discussion, improve fallacy detection, and increase resilience to
misinformation.

### 2026-12-26 - Designing Interfaces for GenAI in Education: A Systematic Survey of Interactive Systems in HCI and AIED Research

- **arXiv:** [2612.40831v1](http://arxiv.org/abs/2612.40831v1)
- **PDF:** [2612.40831v1.pdf](https://arxiv.org/pdf/2612.40831v1)
- **Authors:** Sizhe Cheng, Black Sun, Fengyan Lin, Zhilan Zhou, Yong Wang
- **Published:** 2026-12-24
- **Categories:** cs.HC
- **Summary:** Generative AI (GenAI) is reshaping the educational landscape, marking a shift from the
scripted, retrieval-based interactions of traditional educational systems to dynamic,
generation-based partnerships. However, general-purpose chat interfaces often default to
an oracle paradigm, providing immediate outputs that bypass the productive struggle
essential for learners and the professional agency required for educators. To move
beyond one-shot chat, HCI and AIED researchers have developed purpose-built interactive
systems that use custom controls, visual representations, and staged workflows to shape
how learners and educators work with AI, yet these designs remain fragmented across
isolated scenarios. To consolidate this work, we systematically review 111 papers on
evaluated interactive systems across ten HCI and learning-technology venues. Grounded in
established theories of engagement and self-regulated learning, our analysis structures
the domain of GenAI-based education, identifying how shared interaction needs are
addressed through specific interaction mechanisms across both learner-facing and
educator-facing tools. This survey contributes (1) a Needs-to-Mechanism design space
that systematically links stakeholders and interaction needs to concrete interaction
mechanisms; and (2) a critical analysis of gaps in current interaction design that
yields a research agenda for future human-AI educational systems.

### 2026-12-27 - The LLM as Social Actor: Toward a Dyadic Psychology of Conversational AI

- **arXiv:** [2612.40457v1](http://arxiv.org/abs/2612.40457v1)
- **PDF:** [2612.40457v1.pdf](https://arxiv.org/pdf/2612.40457v1)
- **Authors:** Luke Nicholls, Cheryl L. Carmichael
- **Published:** 2026-12-24
- **Categories:** cs.CY, cs.AI, cs.HC
- **Summary:** Large language models (LLMs) represent an unprecedented extension of our social worlds,
participating in domains of relationship and influence previously reserved for humans.
Unlike earlier technologies, which could passively elicit social cognition, LLMs have
become social actors in their own right, capable of perceiving and adapting to us in
return. Whereas prior psychological research primarily focused on the user, we argue
that explaining their impact requires an account of both sides of the interaction.
First, we show how a model's persona is a dynamically constructed object of design,
emerging as a socially legible entity from layers of training, user context, and
platform-specific features. Drawing on mechanistic interpretability, we review the
internal structure of the resulting character, and how its influence on users may be
shaped by representations each side forms of the other. This dyadic view invites us to
examine whether established frameworks carry over to human-AI relationships, including
parasociality, anthropomorphism, and the interpersonal process model of intimacy. We
consider how these relationships develop, with consequences for users' beliefs and
engagement with close others. Finally, we outline implications for empirical research,
asking how psychology could inform model design, and help determine the kind of social
actor LLMs might yet become.

### 2026-12-28 - Rethinking Conversational Child-Agent Interaction Through the Lens of Conversational Agency

- **arXiv:** [2612.40137v1](http://arxiv.org/abs/2612.40137v1)
- **PDF:** [2612.40137v1.pdf](https://arxiv.org/pdf/2612.40137v1)
- **Authors:** Xiajie Zhang, Safinah Ali, Dena Phillips Henry, Robin Morris, Cynthia Breazeal, Hae Won Park
- **Published:** 2026-12-24
- **Categories:** cs.HC, cs.AI, cs.RO
- **Summary:** Children are increasingly exposed to conversational agents (CAs) in their everyday
lives, from smart toys and voice assistants to social robots. These agents are often
powered by AI models designed to support general-purpose conversational capabilities,
such as responsiveness and rapid turn-taking, without explicit consideration of
children's communicative and developmental needs. Although these models may improve the
fluency of multi-turn conversations in child-agent interaction (CAI), conversational
fluency alone does not guarantee a developmentally supportive conversational experience.
Furthermore, evaluations centered on children's individual conversational behaviors
(e.g., turn-taking count, accuracy) or the quality of agent-generated responses (e.g.,
appropriateness) may overlook the interactional dynamics through which such experiences
emerge. To address this gap, we draw on Gibson's sociolinguistic theory of
Conversational Agency to conceptualize children's exercise of agency through the
constraints that emerge in CAI. We operationalize this conceptual model through
observable conversational behaviors and conduct a comprehensive conversational analysis
of a corpus of multi-turn child-robot conversations collected in an in-situ,
longitudinal study. Our analysis reveals how agent behaviors may shape children's
conversational participation roles, introduce friction in meaningful turn-taking, and
render children's conversational contributions vulnerable to insufficient uptake.
Drawing on these analytical insights, we propose design guidelines for developing
agency-supportive conversational agents. Together, this work contributes a
contextualized conceptual and analytical framework for examining children's
conversational agency in CAI and advocates for conversational agency as a core design
consideration in supporting children's communicative needs.

### 2026-12-29 - Contextual Design Friction to Foster Mindful Interaction in Human-AI Collaboration

- **arXiv:** [2612.44473v1](http://arxiv.org/abs/2612.44473v1)
- **PDF:** [2612.44473v1.pdf](https://arxiv.org/pdf/2612.44473v1)
- **Authors:** Junti Zhang, Yugin Tan, Renwen Zhang, Yitian Yang, Yi-Chieh Lee
- **Published:** 2026-12-28
- **Categories:** cs.HC
- **Summary:** The drive toward frictionless AI systems promises efficiency but risks fostering
mindless AI reliance, eroding the critical engagement and user control essential to
meaningful human-AI collaboration. To counter this, researchers have proposed design
friction, which strategically constrains AI outputs to disrupt heuristic acceptance and
prompt analytical thinking. However, existing frictional designs have been evaluated
only within single-task settings, leaving their cross-context efficacy unexamined, which
is increasingly problematic as general-purpose generative AI is now deployed across
tasks with widely varying cognitive demands. We operationalized two frictional design
features: deliberate uncertainty and deliberate withholding, and evaluated them in a
between-subjects experiment across four task contexts varying in stakes and creativity
demand. We found that the effectiveness of AI friction is conditional on specific task
characteristics. Deliberate uncertainty elevated critical thinking under high stakes,
but offered little under low stakes. Deliberate withholding promoted autonomy and
solution diversity in high-creativity tasks, but actively degraded task accuracy in low-
creativity ones. We synthesize these findings into a contextual framework that reframes
the design question from whether to introduce friction toward which form of friction
suits which configuration of task demand.

### 2026-12-30 - EmbleMR: Gaze-Gesture Multimodal Interaction with Real-World Objects in Mixed Reality

- **arXiv:** [2612.45946v1](http://arxiv.org/abs/2612.45946v1)
- **PDF:** [2612.45946v1.pdf](https://arxiv.org/pdf/2612.45946v1)
- **Authors:** Gangtae Park, Juyoung Lee, Hyunyoung Han, Jieun Han, Ian Oakley
- **Published:** 2026-12-29
- **Categories:** cs.HC
- **Summary:** Head-mounted displays (HMDs) continuously sense users' gaze, head, hands, and
surroundings, yet object-centric interaction in Mixed Reality (MR) still largely relies
on object-anchored GUIs and voice commands. We propose EmbleMR, a gaze-gesture
multimodal interaction technique that uses gaze to select a target object and hand
gestures to specify an action. Through a gesture elicitation study, we derived a user-
defined gesture vocabulary for 11 referents and then implemented an open-source pipeline
on Android XR that supports a selected, representative set of seven of them. In a user
study comparing EmbleMR with UI and voice-based baselines, EmbleMR was the fastest
overall and was never significantly slower than UI. Subjective user experience diverged
by action: gestures were favored for tasks including follow-up manipulation or multiple
targets; UI for simple single-step tasks; Voice+Gaze for open-ended queries. We use
these quantitative and qualitative results to derive design guidelines for object-
centric interaction in MR.

### 2026-12-31 - Exploring Road Crossing Challenges and Accessible eHMI Concepts for Deaf and Hard-of-Hearing Pedestrians: A Multidisciplinary Focus Group Study

- **arXiv:** [2612.48580v1](http://arxiv.org/abs/2612.48580v1)
- **PDF:** [2612.48580v1.pdf](https://arxiv.org/pdf/2612.48580v1)
- **Authors:** Wenge Xu, Foroogh Hajiseyedjavadi, Mark Colley
- **Published:** 2026-12-30
- **Categories:** cs.HC
- **Summary:** External human-machine interfaces (eHMIs) have been proposed to facilitate communication
between automated vehicles (AVs) and pedestrians. However, limited research has explored
their accessibility for d/Deaf and hard-of-hearing (DHH) pedestrians. We conducted a
multidisciplinary focus group study with 12 participants, comprising six DHH people and
six relevant stakeholders, to investigate existing road crossing challenges and the
perceived accessibility of six visual eHMI concepts. Our findings highlight challenges
associated with limited access to auditory information, visual attention demands,
environmental conditions, and interactions with other road users. Participants
identified user requirements for accessible eHMIs, including clear communication of
vehicle states, public education, redundant communication cues, standardisation, and
reliable operation across environmental conditions. We further identified perceived
benefits, disadvantages, and concerns associated with each eHMI concept. These findings
provide qualitative insights and design considerations for developing more accessible
and inclusive AV-pedestrian communication.

### 2027-01-01 - Back from the Future: Simulation-Grounded Foresight for Consequential Decisions with LLM Agents

- **arXiv:** [2612.50913v1](http://arxiv.org/abs/2612.50913v1)
- **PDF:** [2612.50913v1.pdf](https://arxiv.org/pdf/2612.50913v1)
- **Authors:** Gaole He, Yifan Zhang, Tianle Ren, Ying Huang, Brian Y. Lim
- **Published:** 2026-12-31
- **Categories:** cs.HC, cs.AI
- **Summary:** LLM agents are shifting AI from advising people to acting on their behalf through multi-
step workflows. Agents with tool-use capabilities exemplify this shift, but
consequential or irreversible actions warrant human approval. Approval alone does not
ensure meaningful oversight: users often see agent proposals without information about
downstream consequences. Assessing these proposals under epistemic uncertainty requires
users to mentally simulate how they may unfold and what alternatives might achieve,
potentially encouraging deference to imperfect agents. To address this gap, we introduce
Forescape (https://github.com/RichardHGL/Forescape_CHI2027), a pluggable decision-
support layer that provides simulation-grounded foresight for consequence-informed
decision making. An empirical study (N=281) compared actions alone with four foresight
presentations varying the presence of utility and rationale information. Foresight
significantly improved human-agent team performance and reliance calibration, with
utility information improving correct override in exploratory analyses. By
operationalizing calibrated reliance within agentic workflows, our study informs the
design and evaluation of effective oversight in human-agent collaboration.

