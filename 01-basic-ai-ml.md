# Basic AI/ML

This file is designed for a verbal interview for an `AI and ML based Advanced Research` role. Every explanation is intentionally phrased in a way that can be spoken clearly.

## 1. Learning Paradigms

### Core Theoretical Concepts

**Supervised Learning**

- Supervised learning uses labeled data, meaning each training example has both input features and a known target output.
- The model learns a mapping from input to output so it can predict labels or values for unseen data.
- It is mainly used for `classification` and `regression`.
- In a financial platform, examples include `fraud detection`, `loan risk scoring`, `customer churn prediction`, and `transaction categorization`.

**Unsupervised Learning**

- Unsupervised learning uses unlabeled data and tries to discover structure, hidden groups, or lower-dimensional patterns.
- It is mainly used for `clustering`, `dimensionality reduction`, and `anomaly detection`.
- In a payments ecosystem, it can help identify unusual transaction behavior, segment merchants, or group customer behavior patterns.

**Reinforcement Learning**

- Reinforcement learning trains an `agent` that interacts with an environment, takes actions, receives rewards or penalties, and learns a policy that maximizes long-term reward.
- Key terms are `agent`, `environment`, `state`, `action`, `reward`, `policy`, and `exploration versus exploitation`.
- It is useful when decisions are sequential and each action affects future states.
- In finance-adjacent systems, reinforcement learning could be useful for dynamic decision policies, adaptive recommendation flows, or resource optimization, but it must be carefully constrained because mistakes can be expensive.

**Classification vs Regression**

- Classification predicts discrete classes such as `fraud` or `not fraud`.
- Regression predicts a continuous value such as `expected transaction volume` or `customer lifetime value`.

**Offline Learning vs Online Learning**

- Offline learning trains periodically on historical data.
- Online learning updates incrementally as new data arrives.
- For fast-changing fraud patterns, online or near-real-time adaptation can be valuable, but strict monitoring is needed to prevent model drift or feedback loops.

### Direct Viva Questions & Answers

**Q: What is the difference between supervised and unsupervised learning?**

- Supervised learning uses labeled data and learns to predict known outputs, while unsupervised learning works on unlabeled data and tries to discover hidden patterns such as clusters or anomalies. In a financial context, fraud classification is supervised, while customer segmentation is unsupervised.

**Q: When would you use reinforcement learning?**

- I would use reinforcement learning when the problem is sequential, the system learns from rewards, and each action influences future outcomes. Examples include adaptive policy optimization, but in a regulated financial environment I would use it carefully because exploration can create operational risk.

**Q: Why is supervised learning more common in production financial systems?**

- It is more common because many business problems have historical labels, such as fraud outcomes or churn labels, and supervised models are easier to evaluate with clear metrics like precision, recall, F1-score, or AUC.

### Scenario-Based / STAR

**Scenario: Fraud Pattern Discovery Beyond Known Labels**

- **Situation:** A payment platform has a supervised fraud model, but fraudsters constantly change behavior, so many emerging attack patterns are not labeled yet.
- **Task:** Improve fraud discovery without relying only on historical labeled fraud cases.
- **Action:** I would combine supervised learning for known fraud signatures with unsupervised anomaly detection and clustering for new behavior discovery. I would analyze feature distributions, transaction velocity, merchant concentration, geographic deviations, and device graph anomalies. I would then send high-risk clusters for analyst review and convert validated patterns into new labels for supervised retraining.
- **Result:** This hybrid approach improves recall for emerging fraud types, shortens detection time, and creates a feedback loop where manual investigations continuously improve the labeled dataset.

### Critical Keywords

- `supervised learning`
- `unsupervised learning`
- `reinforcement learning`
- `classification`
- `regression`
- `labels`
- `clustering`
- `anomaly detection`
- `policy`
- `reward signal`
- `exploration-exploitation trade-off`

## 2. Deep Learning Foundations

### Core Theoretical Concepts

**Deep Learning**

- Deep learning is a subset of machine learning that uses multi-layer neural networks to learn hierarchical feature representations automatically.
- Earlier layers usually learn simple patterns, and deeper layers learn more abstract patterns.

**Overfitting**

- Overfitting happens when a model learns the training data too closely, including noise and accidental patterns, and then performs poorly on unseen data.
- Symptoms include very high training performance but much worse validation or test performance.

**Underfitting**

- Underfitting happens when the model is too simple or not trained properly, so it fails to learn the true pattern even on training data.
- Symptoms include poor performance on both training and validation datasets.

**Bias-Variance Intuition**

- High bias usually leads to underfitting because the model is too simple.
- High variance usually leads to overfitting because the model is too sensitive to training noise.
- A good model balances bias and variance.

**Regularization**

- Regularization reduces overfitting by discouraging overly complex models.
- `L1 regularization` encourages sparsity by pushing some weights toward zero.
- `L2 regularization` penalizes large weights and usually improves smooth generalization.

**Dropout**

- Dropout randomly disables a fraction of neurons during training.
- This prevents the network from relying too heavily on specific neurons and improves generalization.

**Data Augmentation**

- Data augmentation creates modified training examples without changing the label.
- In vision, it includes rotation, cropping, or brightness shifts.
- In NLP, it may include paraphrasing, masking, or back-translation.
- The goal is to increase robustness and reduce overfitting.

**Early Stopping**

- Early stopping monitors validation performance and stops training when performance stops improving.
- It prevents the model from memorizing noise after the useful learning phase.

**Batch Normalization**

- Batch normalization stabilizes training by normalizing intermediate activations, which often improves convergence speed and sometimes regularization.

**Train / Validation / Test Split**

- Training data is used to fit the model.
- Validation data is used for hyperparameter tuning and model selection.
- Test data is used only for final unbiased evaluation.
- Leakage between these sets makes the evaluation unreliable.

### Direct Viva Questions & Answers

**Q: What is overfitting, and how do you prevent it?**

- Overfitting means the model memorizes training patterns and noise instead of learning generalizable structure. I prevent it with regularization, dropout, data augmentation, early stopping, proper train-validation-test split, and by reducing unnecessary model complexity.

**Q: What is the difference between L1 and L2 regularization?**

- L1 regularization adds the absolute value of weights to the loss and can create sparse models by driving some weights to zero. L2 regularization adds the squared magnitude of weights, discourages very large weights, and usually gives smoother generalization.

**Q: Why is data augmentation useful?**

- Data augmentation synthetically increases training diversity, reduces overfitting, and helps the model become robust to real-world variation. In production, it is valuable when labeled data is limited or operational conditions vary.

### Scenario-Based / STAR

**Scenario: Fraud Image Document Verification Model Is Overfitting**

- **Situation:** A document verification model performs extremely well on training data but fails when customers upload photos from low-end devices under poor lighting.
- **Task:** Improve generalization so the model works reliably across real customer conditions.
- **Action:** I would first confirm overfitting by comparing training and validation performance. Then I would strengthen the pipeline using data augmentation for blur, lighting, angle, and occlusion, apply dropout and L2 regularization, reduce unnecessary model complexity if needed, and use a strict validation strategy with representative device distributions.
- **Result:** The expected result is improved validation robustness, better field performance on noisy inputs, and fewer false rejections for legitimate customers.

### Critical Keywords

- `overfitting`
- `underfitting`
- `bias-variance trade-off`
- `regularization`
- `L1`
- `L2`
- `dropout`
- `data augmentation`
- `early stopping`
- `generalization`
- `data leakage`

## 3. Evaluation Metrics For Imbalanced Problems

### Core Theoretical Concepts

**Accuracy**

- Accuracy is the proportion of total predictions that are correct.
- It is useful when classes are balanced and the cost of false positives and false negatives is similar.
- It can be dangerously misleading for imbalanced datasets.

**Precision**

- Precision is the fraction of predicted positive cases that are actually positive.
- It answers: `When the model says fraud, how often is it correct?`
- High precision is important when false positives are expensive, such as blocking legitimate users.

**Recall**

- Recall is the fraction of actual positive cases that the model successfully finds.
- It answers: `Out of all real fraud cases, how many did we catch?`
- High recall is important when missing a positive case is expensive.

**F1-Score**

- F1-score is the harmonic mean of precision and recall.
- It is useful when classes are imbalanced and both false positives and false negatives matter.

**Confusion Matrix**

- The confusion matrix contains `true positives`, `true negatives`, `false positives`, and `false negatives`.
- It gives the base counts behind all classification metrics.

**Why Accuracy Fails In Fraud Detection**

- Suppose 99.5% of transactions are legitimate.
- A model that predicts every transaction as legitimate gets 99.5% accuracy but catches zero fraud.
- That model is useless in practice.

**Precision-Recall Trade-off**

- Increasing recall often lowers precision because the model flags more cases.
- Increasing precision often lowers recall because the model becomes more selective.
- The correct threshold depends on business cost, investigation capacity, and customer impact.

**ROC-AUC vs PR-AUC**

- `ROC-AUC` measures ranking quality across thresholds using true positive rate and false positive rate.
- `PR-AUC` is often more informative for highly imbalanced problems because it focuses on precision and recall for the positive class.

**Threshold Tuning**

- Many models output scores or probabilities, not only labels.
- Threshold tuning changes the business trade-off between false positives and false negatives.
- In fraud detection, the optimal threshold depends on fraud loss, review cost, customer friction, and regulatory obligations.

### Direct Viva Questions & Answers

**Q: Why is accuracy not enough for fraud detection?**

- Fraud datasets are highly imbalanced, so a model can have very high accuracy simply by predicting the majority class. That hides the real business problem. For fraud, I focus more on precision, recall, F1-score, PR-AUC, and the confusion matrix.

**Q: When would you prioritize precision over recall?**

- I would prioritize precision when false positives create high operational cost or customer frustration, for example when blocking legitimate transactions or forcing unnecessary manual review.

**Q: When would you prioritize recall over precision?**

- I would prioritize recall when missing a positive case is very costly, for example when undetected fraud causes direct financial loss, reputational damage, or downstream money laundering risk.

**Q: What is F1-score?**

- F1-score is the harmonic mean of precision and recall. It gives a balanced single metric when both false positives and false negatives matter and the dataset is imbalanced.

### Scenario-Based / STAR

**Scenario: Fraud Model Is Triggering Too Many False Alarms**

- **Situation:** The fraud team reports that the model catches many suspicious transactions, but manual investigators are overwhelmed and customers complain about blocked legitimate payments.
- **Task:** Improve the operating point without sharply increasing fraud losses.
- **Action:** I would analyze the confusion matrix, segment errors by transaction type, and review precision and recall at multiple thresholds. I would estimate the cost of false positives versus false negatives, then tune the threshold, possibly introduce risk bands such as `approve`, `review`, and `block`, and retrain the model using better features that separate legitimate edge cases from real fraud.
- **Result:** The system should achieve a healthier balance between fraud capture and customer experience, with reduced analyst overload and better business-aligned decision thresholds.

### Critical Keywords

- `accuracy`
- `precision`
- `recall`
- `F1-score`
- `confusion matrix`
- `true positive`
- `false positive`
- `false negative`
- `class imbalance`
- `threshold tuning`
- `PR-AUC`
- `ROC-AUC`

## 4. CNNs vs Transformers

### Core Theoretical Concepts

**CNN Intuition**

- A Convolutional Neural Network, or CNN, is designed to learn local spatial patterns such as edges, textures, and shapes.
- Convolution filters slide across the input and reuse the same weights, which makes CNNs efficient for grid-like data such as images.
- CNNs exploit `local connectivity` and `translation invariance`.

**Transformer Intuition**

- A Transformer uses `self-attention` to model relationships between elements in a sequence or token set.
- Instead of processing only local neighborhoods, it can directly capture long-range dependencies and contextual relationships.
- Transformers are especially strong for language, sequence modeling, and increasingly for multimodal and vision tasks.

**Key Difference**

- CNNs have a strong inductive bias for spatial locality.
- Transformers have a stronger ability to model global context, but often require more data and compute.

**When To Use CNNs**

- Use CNNs when data is image-like, local features matter, compute efficiency matters, or the dataset size is moderate.

**When To Use Transformers**

- Use Transformers when context across distant positions matters, such as language understanding, sequence modeling, document intelligence, or behavior sequences over time.

**Vision Transformers**

- Transformers can also be used for vision by splitting images into patches and attending across them.
- They work very well at scale, but typically benefit from larger datasets or pretraining.

### Direct Viva Questions & Answers

**Q: Why are CNNs effective for image data?**

- CNNs are effective for image data because convolution layers capture local spatial patterns, reuse weights efficiently, and build hierarchical visual features from edges to textures to object-level structures.

**Q: Why are Transformers strong for NLP?**

- Transformers are strong for NLP because self-attention can capture contextual dependencies between words across long distances, which is critical for meaning, ambiguity resolution, and sequence understanding.

**Q: How would you choose between a CNN and a Transformer?**

- I would choose based on data modality, context length, compute budget, dataset size, and latency requirements. For visual pattern recognition with strong local structure, CNNs are efficient. For long-range contextual relationships, especially in text or event sequences, Transformers are usually stronger.

### Scenario-Based / STAR

**Scenario: Choosing A Model For Transaction Narrative Understanding**

- **Situation:** A financial platform wants to classify customer support messages and transaction narratives to identify fraud complaints, failed cash-out issues, and urgent service incidents.
- **Task:** Select a model family suitable for understanding context-rich text.
- **Action:** I would choose a Transformer-based architecture because word meaning depends heavily on context and long-range dependencies. I would fine-tune a pretrained language model, evaluate precision and recall by class, and optimize inference latency for production use.
- **Result:** The system should classify customer intent more accurately than shallow models, improve routing speed, and surface risk-related cases faster.

### Critical Keywords

- `CNN`
- `convolution`
- `local receptive field`
- `weight sharing`
- `spatial hierarchy`
- `Transformer`
- `self-attention`
- `contextual representation`
- `long-range dependency`
- `inductive bias`

## 5. Other High-Value AI/ML Topics You Should Expect

### Core Theoretical Concepts

**Feature Engineering**

- Feature engineering means designing informative input variables that make patterns easier for models to learn.
- In financial systems, useful features include transaction velocity, merchant diversity, device consistency, account age, average amount, and graph-based relationships.

**Data Leakage**

- Data leakage occurs when information from the future or from the target unintentionally enters training features.
- It creates unrealistically high validation performance and weak real-world performance.
- In fraud problems, leakage often appears when post-transaction investigation signals leak into pre-transaction prediction features.

**Cross-Validation**

- Cross-validation evaluates model robustness across multiple data splits.
- It is useful when data is limited, but in temporal problems you should use time-aware validation rather than random splits.

**Concept Drift / Model Drift**

- Drift means the real-world data distribution changes over time.
- Fraud patterns, customer behavior, merchant behavior, and device usage can all shift.
- A production ML system must monitor drift and retrain when performance degrades.

**Interpretability / Explainability**

- Explainability means understanding why a model made a prediction.
- In finance, explainability matters for auditability, debugging, trust, and compliance.
- Even when deep models are used, teams often need feature importance, reason codes, or interpretable fallback rules.

**Class Imbalance Handling**

- Strategies include resampling, class weighting, threshold tuning, anomaly detection, and business rule layering.
- The best approach depends on data quality and the real cost structure.

**Ensemble Methods**

- Ensembles combine multiple models to improve robustness and predictive performance.
- Examples include bagging, boosting, and stacking.
- In production risk systems, ensembles are often strong but can increase complexity and latency.

**Monitoring In Production**

- A production ML system should monitor data drift, prediction drift, latency, calibration, false positive rate, false negative rate, and business impact.

### Direct Viva Questions & Answers

**Q: What is data leakage?**

- Data leakage happens when training includes information that would not truly be available at prediction time. It causes inflated offline metrics and poor production performance. In financial ML, preventing leakage is essential for trustworthy deployment.

**Q: Why is explainability important in AI for financial systems?**

- Explainability is important because financial decisions often affect trust, compliance, customer experience, and operational accountability. Teams need to understand model behavior, justify actions, and debug failure modes.

**Q: What is concept drift?**

- Concept drift means the statistical properties of data or label relationships change over time. In fraud detection this is common because attacker strategies evolve, so the model must be monitored and periodically retrained.

### Scenario-Based / STAR

**Scenario: Production Fraud Model Performance Drops Suddenly**

- **Situation:** A fraud model that performed well last quarter starts missing new fraud patterns after a major merchant campaign and a shift in customer behavior.
- **Task:** Diagnose and recover production model performance without disrupting transaction flow.
- **Action:** I would first verify whether the drop is due to data quality, label delay, or concept drift. I would compare current feature distributions to the training baseline, audit the pipeline for leakage or broken features, review precision and recall by segment, and deploy an updated model or fallback risk rules if necessary. I would also establish drift monitoring and a retraining trigger policy.
- **Result:** This restores model reliability, improves resilience to evolving fraud patterns, and reduces the chance of repeated silent degradation.

### Critical Keywords

- `feature engineering`
- `data leakage`
- `cross-validation`
- `time-aware split`
- `concept drift`
- `model monitoring`
- `explainability`
- `class weighting`
- `resampling`
- `ensemble`
- `calibration`

## 6. High-Scoring Rapid Answer Templates

### Template: Define And Apply

- `The concept means...`
- `The key difference is...`
- `In a financial platform, this matters because...`
- `So the practical decision is...`

### Template: Compare Two Metrics

- `Accuracy measures overall correctness, but in imbalanced fraud data it can be misleading.`
- `Precision tells me how reliable positive predictions are.`
- `Recall tells me how many real positive cases I capture.`
- `For fraud, I usually optimize based on business cost, not accuracy alone.`

### Template: Model Choice

- `I would choose the model based on data type, scale, interpretability, latency, and risk tolerance.`
- `If local spatial features dominate, CNN is efficient.`
- `If long-range contextual relationships dominate, Transformer is stronger.`
- `In production, I would validate the choice with offline metrics and deployment constraints.`

## 7. Bangladesh-Specific AI/ML Angles

### Core Theoretical Concepts

**Why Bangladesh Context Matters**

- In Bangladesh, a large mobile financial service must support users across cities, towns, and rural areas with very different device quality, connectivity quality, and digital literacy.
- That means AI systems should not only optimize accuracy, but also `robustness`, `fairness`, `latency`, and `operational explainability`.

**Relevant Local AI/ML Problem Types**

- `Fraud detection` for suspicious cash-out, account takeover, promotional abuse, mule accounts, and abnormal agent behavior.
- `Customer support NLP` for Bangla, English, and mixed-language complaint classification.
- `Document and face verification` under poor lighting, blur, low-resolution cameras, and inconsistent capture angles.
- `Demand forecasting` for merchant payments, salary disbursement, and festival-driven usage spikes.
- `Agent risk scoring` based on unusual transaction concentration, repeated identity patterns, or location inconsistency.

**Bangla And Mixed-Language NLP**

- Many real user interactions in Bangladesh can contain Bangla script, English words, Romanized Bangla, abbreviations, and spelling variation.
- This makes text normalization, tokenization, and dataset quality especially important.
- A strong viva answer can mention that model quality depends heavily on `language preprocessing`, `domain vocabulary`, and `real local data`.

### Direct Viva Questions & Answers

**Q: What AI problem is especially relevant for a Bangladeshi mobile financial service?**

- Fraud detection is highly relevant, but so are customer support NLP, eKYC document verification, and forecasting transaction spikes during salary periods or major festivals. A strong production system must combine model quality with operational safety and low-latency decision making.

**Q: Why is NLP harder in a Bangladeshi customer support setting?**

- It is harder because user text may appear in Bangla, English, or mixed forms with spelling variation and informal wording. So preprocessing, labeling quality, and domain-specific vocabulary become critical for model performance.

**Q: What makes computer vision harder in local onboarding flows?**

- Local onboarding can involve low-end cameras, blur, poor lighting, compression artifacts, and inconsistent document capture. That means the model must be robust to noisy inputs and should be evaluated on realistic field data, not only clean samples.

### Scenario-Based / STAR

**Scenario: Bangla And Banglish Complaint Classification**

- **Situation:** A support system receives complaints in Bangla script, English, and Romanized Bangla, and the current classifier performs poorly on mixed-language inputs.
- **Task:** Improve intent classification so urgent fraud or failed transaction complaints are routed faster.
- **Action:** I would first analyze the language distribution and label quality, then build a preprocessing layer for normalization, spelling variation handling, and domain terms. I would fine-tune a Transformer-based model on real support data and evaluate separately for Bangla, English, and mixed-language segments.
- **Result:** The model becomes more useful in real customer operations, not just in clean benchmark settings, and urgent support tickets can be prioritized more accurately.

### Critical Keywords

- `eKYC`
- `NLP`
- `Bangla text normalization`
- `Romanized Bangla`
- `fraud detection`
- `agent risk scoring`
- `demand forecasting`
- `noisy image data`
- `robustness`
- `production explainability`

## 8. Bangladesh-Focused Follow-Up Topics

### Core Theoretical Concepts

**Fairness And Inclusion**

- In a financial inclusion context, models should not unfairly penalize users from low-data or noisy-data environments.
- If one customer segment has worse document quality or weaker connectivity, the system should not silently degrade their experience without monitoring.

**Human-In-The-Loop Systems**

- In high-risk workflows such as fraud review or onboarding rejection, human review remains important.
- A strong practical answer is that AI should often support analysts and operations teams rather than operate as a fully opaque system.

**Delayed Labels**

- In real fraud pipelines, the true label may arrive late because investigation takes time.
- This affects evaluation, retraining cadence, and how quickly the team can measure model quality.

### Direct Viva Questions & Answers

**Q: Why is human-in-the-loop important in financial AI?**

- It is important because many high-risk decisions require oversight, auditability, and controlled escalation. In practice, AI often prioritizes, scores, or routes cases, while human teams review difficult or high-impact decisions.

**Q: What is a common practical challenge in fraud model evaluation?**

- A common challenge is delayed labels. Fraud confirmation may come later through investigation, so offline evaluation and retraining must account for label latency and incomplete outcomes.

### Scenario-Based / STAR

**Scenario: False Rejection In Low-Quality Onboarding Images**

- **Situation:** Users from low-end devices face higher onboarding rejection rates because image quality is poor.
- **Task:** Improve fairness and reduce unnecessary rejection without lowering security too much.
- **Action:** I would segment error rates by device and image quality, improve augmentation and quality assessment, and route borderline cases to assisted review rather than auto-rejecting them.
- **Result:** The onboarding flow becomes more inclusive while maintaining fraud control and user trust.

### Critical Keywords

- `financial inclusion`
- `human-in-the-loop`
- `label delay`
- `assisted review`
- `fairness monitoring`
- `segment-wise evaluation`

## 9. Final Revision Checklist

- Can I explain `supervised`, `unsupervised`, and `reinforcement learning` in under 30 seconds each?
- Can I clearly state why `accuracy` is not enough for fraud detection?
- Can I explain `precision-recall trade-off` using a business example?
- Can I compare `CNN` and `Transformer` without going too mathematical?
- Can I define `overfitting`, `underfitting`, `regularization`, `dropout`, and `data leakage` cleanly?
- Can I describe how I would monitor a production ML model in a large financial system?
