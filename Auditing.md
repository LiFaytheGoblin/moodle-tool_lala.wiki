An audit of an AI-integrating system is a method to check different aspects of the system's utility, validity and compliance to ethical values<sup name="text1">[1](#footnote1)</sup>. 

## How to conduct an audit?
An audit of an AI-integrating system starts with the formulation of "auditing criteria" or "claims"<sup name="text1">[1](#footnote1)</sup>. Claims can concern the utility, validity, and ethical values that a system is expected to comply with<sup name="text1">[1](#footnote1)</sup>. For Learning Analytics systems, these could be based on [Prinsloo and Slade's six principles for ethical Learning Analytics](https://doi.org/10.1177/0002764213479366), e.g.<sup name="text2">[2](#footnote2)</sup>:
1. Implications "from system results are understandable to learners".
2. It is made clear "which dimensions of student success cannot be measured".
3. System results are "fair and unbiased with regard to minority groups".

The second step in the audit of a Learning Analytics system is to gather the necessary evidence to prove or disprove the formulated claims <sup name="text1">[1](#footnote1)</sup>. Evidence can be found in the system's documentation, code, or the logs it produces<sup name="text1">[1](#footnote1)</sup>. To gather evidence for some claims, additional experiments need to be conducted. For example for claim #1, one could conduct interviews with students whose teachers have used the Learning Analytics system. For claim #3, one could run the Learning Analytics system on data from majority and minority groups and gather the results produced for each group<sup name="text3">[3](#footnote3)</sup>. 

The third step is to validate the evidence with respect to the claims<sup name="text1">[1](#footnote1)</sup>. This allows auditors to conclude whether a claim is fulfilled by the Learning Analytics system or not. For example, for claim #3 one would compare the quality of the system's results for the different groups, e.g. whether the predictions made about a student's success are equally accurate for both minority and majority groups<sup name="text3">[3](#footnote3)</sup>.

## How can LaLA help with conducting an audit?
The Moodle plugin "Let(')s audit Learning Analytics" (LaLA)  is useful when you want to verify claims of a Moodle Learning Analytics model that require you to validate the following types of [evidence](Evidence):
* data the model was trained on
* features (aka "indicators") used for model input
* predictions made by the model for a test data set
* data related to the training data (e.g. information on student characteristics)

Moodle by default does not provide this evidence to administrators of the Learning Analytics system. 
With LaLA, you can train Moodle Learning Analytics models, have them create predictions, and collect all the evidence you need to validate your claims.

An example analysis of faked predictions and moodle data is provided at [moodle-tool_lala-example-evidence-analysis (Repository)](https://github.com/LiFaytheGoblin/moodle-tool_lala-example-evidence-analysis).

***

<sup name="footnote1">1. Fernsel, L., Kalff, Y. and Simbeck, K. (2024).Assessing the Auditability of AI-integrating Systems: A Framework and Learning Analytics Case Study [↩](#text1)</sup>  
<sup name="footnote2">2. Simbeck, K. (2023). They shall be fair, transparent, and robust: Auditing learning analytics systems. AI and Ethics. https://doi.org/10.1007/s43681-023-00292-7 [↩](#text2)</sup>  
<sup name="footnote3"> 3. Gardner, J., Brooks, C., & Baker, R. (2019). Evaluating the Fairness of Predictive Student Models Through Slicing Analysis. Proceedings of the 9th International Conference on Learning Analytics & Knowledge, 225–234. https://doi.org/10.1145/3303772.3303791.  [↩](#text3)</sup>  