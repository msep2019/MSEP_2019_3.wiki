# Model Driven Systems-of-Systems Security
[[Project proppsal]]

[[Systems-of-Systems]] (SoS) are large-scale concurrent and distributed systems composed of complex systems (Jamshidi, 2008), e.g. Internet of things, smart grids, smart cities, transportation systems. In recent years, there is a growing interest in SoS, their architecture and specially their security. However, SoS differentiating characteristics, such as emergent behavior and managerial and operational independence of its constituents, may introduce specific issues that makes them exposed to severe security attacks.

If security were taken into consideration only at the end of the SoS development life-cycle, all posterior modifications and analysis would be very expensive. That is why security has to be taken into account as soon as possible in the design of an SoS (Lukasik, 2013). For this, our team proposed a new modeling language, based on [[SysML]], called [[SoSSec]] (ElHachem, 2017), (ElHachem, 2016), to model, simulate and predict SoS security.

This language comprises three components: an abstract syntax/[[MetaModel]] (set of concepts and relations), a graphical concrete syntax (set of predefined icons) and semantics/meaning (inherited from [[Multi-Agent Systems]] – MAS). SoSSec is used to describe an SoS secure model, which is then simulated using MAS techniques. The software tools related to these components have already been defined, such as the graphical editor as an extension of [[Papyrus]], the code generation/model transformations towards MAS, the [[JADE]] MAS simulation platform and extension. 

In addition, the SoSSec method offers a custom [[log file|SoSSec log files]] issued from the execution/simulation of the secure SoS architecture and capturing and revealing the information needed to predict and analyze the possible cascades of triggered vulnerabilities (sequences of vulnerabilities triggered and connected through the [[Constituent System]] (CS) interactions, in consequence of one or many successful matching and validated pre-conditions).

We plan to further explore the SoSSec simulation results ([[log files|SoSSec log files]]) through machine learning (text mining, content-based filtering, or other approaches...) and visualization techniques to picture the cascading attacks, and give a feedback to the software and security architect to propose/model a new architecture alternative that includes effective security mechanisms to prevent the discovered cascading attacks. This feedback will be integrated into the SoSSec [[modeling tool]].

##  Expected Contributions
Your expected contributions are the following:
1. You will contribute to conceiving and developing the module that will analyze the
MAS simulation results (log files). This module may be based on data analysis to
automatically track-back vulnerabilities, in order to identify the sequences of
vulnerabilities (cascading attacks).
2. You will work on integrating this feedback in the SoSSec [[modeling tool]], in order to
give a visual and more meaningful feedback to the architects.
### Abbreviation
CSs	Constituent  Systems

SoS	Systems-of-Systems

MDE 	Model Driven Engineering

MAS	Muli-Agent Systems

SoSSec  Systems-of-Systems  Security

ADLs	Architectural Description Language

SysMl 	System Modeling Language

DEVS	Discrete  Event  System Specification

JADE 	Java  Agent  DEvelopment  Framework
