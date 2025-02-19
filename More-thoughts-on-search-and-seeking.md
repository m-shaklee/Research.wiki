# Overview
Generally, I am interested in modeling a system with features of an infection and immune response to see how they can result in conflicting signals or misdirection so that T cells are unable to reach infected cells and potentially become exhausted and unable to respond further.

The initial idea came from a paper (Levin et al, 2016) doing Agent Based Modeling of an activated T cell searching for an infected cell in lung tissue presenting its cognate antigen. In the system infected cells produced attracting signals which spread outward to reach T cells which were then attracted to the infected cell. The simulations in the paper found that some parameters in the model based on different strains of influenza resulted in conflicting streams of signals which would disrupt the T cells ability to reach any of the infected cells, often getting grouped together in a patch of concentrated signals, resulting in an incoherent response. This could result in those T cells becoming fatigued and unable to respond long term (Dorries, 2001 & Jiang et al, 2020).

A good overview of similar immune models of influenza in the lung is given by Smith & Weaver 2024

# Extensions
Extensions of this observation that are interesting:

- How does the intensity and duration of the signals affects the incoherent response?

- How do multiple and/or contrasting signals contribute? How can decoy receptors modulate a response (Riva et al, 2016)?

- What role does the spatial arrangement of the infected cells and activated T cells coming from lymph nodes play?

- How are the dynamics different if the T cells are memory T cells and respond to signals differently?

- If the T cells undergo apoptosis due to lack of appropriate stimulation does this change the signaling environment?

- How do the dynamics differ in different tissues or different structures within tissues where stimulating signals may vary?

- How does signaling during coinfection dysregulate the T cell response?

Big picture question: What aspects of cytokine signaling and immune environment allow for adequate response in movement toward infected cells and sustained activity rather than exhaustion or getting trapped?

Evolutionary design: Why evolve a chemotaxis system with so many different signals? How does this benefit the ability to respond?

Response depends on cytokines present and receptors expressed to encounter them

# Additional considerations:
It is impossible to disconnect the dynamics of the immune response from those of the viral infection or tumor progression so how should those be incorporated especially with spatial considerations as stressed by Koelle et al 2018

How can we set up a model that can be experimentally validated?

# References: