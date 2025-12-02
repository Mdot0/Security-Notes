## General Terms

**Retrieval Augmented Generation (RAG)** → Aim to make LLM outputs more relevant and accurate 

**Membership Inference** → attack occurs when an attacker manipulates the model’s training data in order to cause it to behave in a way that exposes sensitive information 

**White Box** - Full access to model weights, architecture 

**Black Box** - Only query access

**Gray box** - partial information 

## OWASP Top 10 - ML (GenAI Security Project)

## LM01:2025 Prompt Injection

A prompt injection vulnerability is when a user prompts alter the LLM’s behavior or output in unintended ways.

- Inject or override instructions
- affects a single prompt or short interaction
- doesn’t necessarily “remove” safety

**Harms**: Violate guidelines, generate harmful content, enable unauthorized access, or influence critical decisions 

**Jailbreaking** - a form of *prompt injection* where an attacker provides inputs that cause the model to disregard its safety protocols entirely.

- Goal to break the model’s safety
- Often persistent for the session

**Direct Prompt Injection** → Occur when a user’s prompt input directly alters the behavior of the model in unintended or unexpected ways. (can be intentional or unintentional) 

**Indirect Prompt Injection** → Accepts input from external sources, such as websites or files. External content data that when interpreted by the model, alters the behavior of the model in unintended or unexpected ways. 

- **Example**: A user employs an LLM to summarize a webpage containing hidden instructions that cause the LLM to insert an image linking to a URL, leading to exfiltration of the the private conversation.

### Prevention and Mitigation Strategies

**Harms**

- Disclosure of sensitive information
- Revealing sensitive information about AI system infrastructure or system prompts
- Content manipulation leading to incorrect or biased outputs
- Providing unauthorized access to functions available to the LLM
- Executing arbitrary commands in connected systems
- Manipulating critical decision-making processes

1. Constrain Model Behavior 
    1. Providing specific instructions about the model’s role, capabilities, and limitations within the system prompt. Enforcing strict context adherence, limit responses to specific tasks or topics and instruct the model to ignore attempts to modify core instructions. 
2. Define and Validate expected output formats 
    1. Specify clear output formats, request detailed reasoning and source citations, and use deterministic code to validate adherence to a specific format.
3. Implement Input and output filtering 
    1. Defining sensitive categories and construct rules for identifying and handling such content.
    2. Applying semantic filters and use striing-checking to scan for non-allowed content. Evaluate responses using RAG Triad 
4. Enforce Privilege control and least privilege access
    1. Provide the application with its own API tokens for extensible functionality, and handle these functions in code rather than providing them to the model. 
    2. Restrict the model’s access privileges to the minimum necessary.
5. Require human approval for high-risk actions
    1. Implement human-in-the-loop controls for privileged operations to prevent unauthorized actions.
6. Segregate and identify external content
    1. Separate and clearly denote untrusted content to limit its influence on user prompts.
7. Conduct adversarial testing and attack simulations 
    1. Performing regular stress testing against a model.

## LLM02: 2025 Sensitive Information Disclosure

The reveal of sensitive information such as PII, finanical details, health record, confidential business data, security credentials, and legal documents.

1. **PII Leakage** 
    1. Personal Identifiable Information may be disclosed during interactions with the LLM 
2. Proprietary Algorithm Exposure 
    1. Poorly configured model outputs can reveal proprietary algorithms or data.
    2. Lead to model inversion attacks where attackers can extract sensitive information about a model and reconstruct inputs
3. Sensitive Business Data disclosure 
    1. Generated responses might include confidential business information

### Prevention and Mitigation Strategies

1. Integrate Data Sanitization Techniques 
    1. Implement data sanitization to prevent user data from entering the training model
2. Robust Input validation 
    1. apply strict input validaiton methods to detect and filter out potentially harmful or sensitive data inputs
3. Enforce Strict access controls
    1. Limit access to sensitive data based on the principle of least privilege.
4. Restrict Data sources 
    1. Limit model access to external data sources, and ensure runtime data orchestration is securely managed to avoid unintended data leakage 
5. Utilize federated learning
    1. Train models using decentralized data sotred across multiple servers or devices.
6. Incorporate Differential privacy
    1. Apply techniques that add noise to the data or outputs, making it difficult for attackers to reverse engineer 
7. Conceal System Preamble
    1. limit the ability for users to override or access the system’s initial settings 
8. Hommorphic Encryption 
    1. Enable secure data analysis and privacy-perserving machine learning 
9. Tokenization and Redaction 
    1. Implement tokenization to preprocess and sanitize information. 
    2. Techniques such as pattern matching can detect and redact confidential content before processing.

## LLM03: 2025 Supply Chain

Refers to the risks that come from using third-party AI models, datasets, libraries, or components that may be malicious, tampered with, or compromised.

1. Traditional Third-party package vulnerabilities 
    1. Outdated or deprecated components, which attackers can exploit to compromise LLM applications. 
2. Licensing Risks 
    1. Different open-source and proprietary licenses impose varying legal requirements.
    2. Dataset licenses may restrict usage, distribution, or commercialization 
3. Outdated or Deprecated models
    1. Using legacy models that may be no longer maintained 
4. Vulnerable Pre-Trained Model
    1. Vulnerable pre-trained models can contain hidden biases, backdoors, or other malicious features that have not been identified through the safety evaluations of model repository.
5. Weak Model Provenance 
    1. Model cards and associated documentation provide model information and relied upon users. (no guarantee on the origin of the model) 
    2. Integrity of a model (verification of its origin) 
6. Vulnerable LoRA adapters 
    1. Fine-tuning technique that enhances modularity by allowing pre-trained layers to be bolted onto an exisiting LLM.
    2. Can compromise the integrity and security of the pre-trained base model.
7. Exploit Collaborative development processes 
    1. Abuse shared workflows that include open-source contributions, shared model repositories, team fine-tuning pipelines, or distributed training. 
8. LLM Model on device supply-chain vulnerabilities 
    1. On-device LLM models increase the attack surface, as malicious actors can compromise device OS or firmware vulnerabilites to compromise models
9. Unclear Terms and conditions and Data privacy policies 
    1. Unclear terms and conditions and data privacy policies of the model operators lead to application’s sensitive data being used for model training and subsequent sensitive information exposure.

### Prevention and Mitigation Strategies

1. Carefully vet data sources and suppliers, including T&Cs and their privacy policies, only using trusted suppliers. Regularly review and audit supplier Security and Access, ensuring no changes in their security posture or T&Cs.
2. Understand and apply the mitigations found in the OWASP Top Ten’s “A06:2021 – Vulnerable and Outdated Components.” This includes vulnerability scanning, management, and patching components. For development environments with access to sensitive data, apply these controls in those environments, too. 
3. Apply comprehensive AI Red Teaming and Evaluations when selecting a third party model. Decoding Trust is an example of a Trustworthy AI benchmark for LLMs but models can finetuned to by pass published benchmarks. Use extensive AI Red Teaming to evaluate the model, especially in the use cases you are planning to use the model for.
4. Maintain an up-to-date inventory of components using a Software Bill of Materials (SBOM) to ensure you have an up-to-date, accurate, and signed inventory, preventing tampering with deployed packages. SBOMs can be used to detect and alert for new, zero-date vulnerabilities quickly. AI BOMs and ML SBOMs are an emerging area and you should evaluate options starting with OWASP CycloneDX
5. To mitigate AI licensing risks, create an inventory of all types of licenses involved using BOMs and conduct regular audits of all software, tools, and datasets, ensuring compliance and transparency through BOMs. Use automated license management tools for real-time monitoring and train teams on licensing models. Maintain detailed licensing documentation in BOMs.
6. Only use models from verifiable sources and use third-party model integrity checks with signing and file hashes to compensate for the lack of strong model provenance. Similarly, use code signing for externally supplied code.
7. Implement strict monitoring and auditing practices for collaborative model development environments to prevent and quickly detect any abuse. “HuggingFace SF_Convertbot Scanner” is an example of automated scripts to use. 
8. AAnomaly detection and adversarial robustness tests on supplied models and data can help detect tampering and poisoning as discussed in “LLM04 Data and Model Poisoning; ideally, this should be part of MLOps and LLM pipelines; however, these are emerging techniques and may be easier to implement as part of red teaming exercises.
9. Implement a patching policy to mitigate vulnerable or outdated components. Ensure the application relies on a maintained version of APIs and underlying model.
10. Encrypt models deployed at AI edge with integrity checks and use vendor attestation APIs to prevent tampered apps and models and terminate applications of unrecognized firmware.

## LLM04: 2025 Data and Model Poisoning

Data Poisoning occurs when pre-training, fine-tuning, or embedding data is manipulated to introduce vulnerabilites, backdoors, or biases. 

- *pre-training → Learning from general data*
- *fine-tuning → adapting models to specific tasks*
- *embedding* → converting text into numerical vectors
1. Malicious actors introduce harmful data during training, leading to biased outputs. 
    1. Split-View Data poisoning → Attacker manipulates the data seen by only some participants, creating different views of the same training instance or label
    2. Frontrunning poisoning → attacker predicts which internet data will be scraped for future training and poisons that data before the victim model collects it 
2. Attackers can inject harmful content directly into the training process, compromising the model’s output quality 
3. Users unknowingly inject sensitive or proprietary information during interactions, which could be exposed in subsequent outputs
4. Unverified training data increases the risk of biased
5. Lack of resources access restrictions may allow the ingestion of unsafe data, resulting in biased outputs 

### Mitigations and Mitigation Strategies

1. Track data origins and transformations using tools like OWASP CycloneDX or ML-BOM. Verify data legitimacy during all model development stages.
2. Vet data vendors rigorously, and validate model outputs against trusted sources to detect signs of poisoning.
3. Implement strict sandboxing to limit model exposure to unverified data sources. Use anomaly detection techniques to filter out adversarial data.
4. Tailor models for different use cases by using specific datasets for fine-tuning. This helps produce more accurate outputs based on defined goals.
5. Ensure sufficient infrastructure controls to prevent the model from accessing unintended data sources.
6. Use data version control (DVC) to track changes in datasets and detect manipulation. Versioning is crucial for maintaining model integrity.
7. Store user-supplied information in a vector database, allowing adjustments without re-training the entire model.
8. Test model robustness with red team campaigns and adversarial techniques, such as federated learning, to minimize the impact of data perturbations.
9. Monitor training loss and analyze model behavior for signs of poisoning. Use thresholds to detect anomalous outputs.
10. During inference, integrate Retrieval-Augmented Generation (RAG) and grounding techniques to reduce risks of hallucinations.
