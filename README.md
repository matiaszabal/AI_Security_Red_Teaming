# AI_Security_Red_Teaming

The following curriculum is designed to move security practitioners from foundational AI concepts to advanced adversarial testing techniques. It prioritizes hands-on exploitation of Large Language Models (LLMs) and the emerging risks associated with autonomous AI agents.

## AI Security Red Teaming: Full Curriculum

### Module 1: Introduction to AI Security Red Teaming

* **Offensive Mindset for AI**: Transitioning from classical penetration testing to probabilistic model testing.
* **The AI Attack Surface**: Mapping the lifecycle from data collection and training to inference and deployment.
* **Threat Modeling**: Utilizing the MITRE ATLAS framework to identify specific adversary tactics for AI systems.

### Module 2: Prompt Injection and LLM Manipulation

* **Direct Prompt Injection**: Techniques for overriding system instructions and bypassing safety filters.
* **Indirect Prompt Injection**: Exploiting models through third-party data sources, such as emails, websites, or retrieved documents (RAG).
* **Jailbreaking Patterns**: Analyzing advanced techniques like "Crescendo" (multi-turn attacks) and "Skeleton Key."

### Module 3: Data Poisoning and Supply Chain Attacks

* **Training Data Poisoning**: Manipulating datasets to create backdoors or degrade model performance.
* **Fine-Tuning Attacks**: Exploiting the fine-tuning process to introduce malicious behaviors.
* **Supply Chain Risks**: Securing the use of pre-trained models and third-party datasets from platforms like Hugging Face.

### Module 4: Adversarial Machine Learning and Model Evasion

* **Evasion Attacks**: Crafting adversarial perturbations to bypass image, audio, or text classifiers.
* **White-Box vs. Black-Box Attacks**: Utilizing gradient-based methods vs. query-based optimization for model extraction.
* **Inference-Time Attacks**: Techniques for forced misclassification in production environments.

### Module 5: AI Agent Security and Excessive Agency

* **The Agentic Loop**: Identifying vulnerabilities in the "Plan-Act-Observe" cycle.
* **Excessive Agency**: Attacking agents with broad tool permissions (e.g., database access, shell execution).
* **Cross-Agent Attacks**: Exploiting communication protocols in multi-agent systems.

### Module 6: Information Disclosure and Privacy Attacks

* **PII Extraction**: Techniques for recovering sensitive training data through targeted prompting.
* **Model Inversion & Membership Inference**: Determining if specific data points were used in a model's training set.
* **RAG Leakage**: Forcing systems to reveal restricted internal documents via vector database queries.

### Module 7: AI Red Teaming Methodology and Practice

* **Engagement Scoping**: Defining success metrics, ethical boundaries, and rules of engagement.
* **Automated Red Teaming**: Implementing scaling tools to run thousands of adversarial simulations.
* **Remediation & Reporting**: Translating model vulnerabilities into actionable engineering tickets for guardrails and sanitization.

---

## Technical Labs and Scenarios

* **Lab 1: AI Security Reconnaissance**: Identifying target endpoints, model versions, and enumerating the underlying infrastructure.
* **Lab 2: Basic Prompt Injection**: Utilizing social engineering and role-play to bypass standard system guardrails.
* **Lab 3: Advanced Prompt Injection**: Implementing encoding, obfuscation, and multi-turn logic to force prohibited outputs.
* **Lab 4: Data Poisoning Attack Simulation**: Manipulating a mock training pipeline to trigger a specific model response via a "trigger" word.
* **Lab 5: RAG System Exploitation**: Executing an indirect injection attack where a malicious document retrieved by the system hijacks the model's logic.

---

## Key Learning Resources

### Primary Toolsets

* **Microsoft PyRIT**: An open-source Python Risk Identification Tool for automating generative AI red teaming.
* **Garak**: An LLM vulnerability scanner that probes for hallucinations, biases, and injections.
* **Promptfoo**: A framework for testing and evaluating prompt quality and security.

### Frameworks and Standards

* **OWASP Top 10 for LLM Applications**: The industry-standard guide for the most critical LLM vulnerabilities.
* **MITRE ATLAS**: A comprehensive matrix of adversarial tactics, techniques, and procedures (TTPs) for AI.
* **NIST AI Risk Management Framework (AI RMF)**: Guidelines for managing the security and safety risks of AI systems.

[AI Red Teaming 101 full course](https://www.youtube.com/watch?v=DwFVhFdD2fs)

This comprehensive video series provides a modular walkthrough of the fundamentals and advanced techniques covered in this curriculum, including hands-on demonstrations with open-source security tools.
