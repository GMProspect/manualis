# Manualis

*Research on writer-specific handwriting synthesis and simulated pen motion*

Manualis studies how samples of an individual's handwriting can support the synthesis of new text and its representation as ordered pen motion. The project combines handwriting modelling with trajectory-oriented visualization, examining the relationship between the appearance of a written page and the movement needed to produce it.

## Research question

The work explores a sample-based approach for a consenting writer. Instead of training a generative neural model, it investigates the reuse and composition of handwriting specimens. Its scope includes Spanish text, variation between repeated renderings and local processing of the writer's material.

The comparison with neural generation is a motivation for the study, not a general benchmark result. Different handwriting systems use different data, evaluation tasks and output representations; this project does not establish superiority across those systems.

## Visual results

![Variability in synthesized handwriting](figures/fig1_variability.png)

*Repeated realizations of the same text illustrate variation within the synthesis process. Variation alone is not evidence of human-perceived naturalness or a reproduction of the writer's actual writing motion.*

![Simulation of ordered pen trajectories](figures/fig2_toolpath.png)

*Selected trajectory visualization. This is a simulation result, not a photograph of physical pen actuation.*

## Evaluation

The reported evaluation uses word retrieval against the writer's specimens as a computational proxy. Recorded versions improved top-1 retrieval from 0.275 to 0.425, compared with a real-specimen self-retrieval reference of 0.533 under the same evaluation approach.

These values describe that retrieval task. They do not directly measure human reading accuracy, stylistic authenticity or performance on another writer. The result remains below the real-specimen reference, and no independent human legibility study is claimed here.

## Development status

The private implementation includes specimen processing, synthesis and page preparation. Pen-motion generation has been evaluated in simulation. Integration with a physical writing mechanism is a separate development activity and is not presented as completed physical validation.

One specimen collection represents one writer. A new writer requires new material. The simulated stroke sequence also differs from the original writer's actual pen movements, which cannot be recovered uniquely from the visible ink.

## Public scope and attribution

This repository presents selected research results and visual material, rather than a runnable code distribution. The complete implementation, specimen data, detailed methods, motion programs and study tools remain private. The work concerns research and writing assistance using a consenting writer's own material.

The published materials retain their existing [MIT license](LICENSE) and attribution to the Manualis contributors. That license does not grant access to unpublished private materials.
