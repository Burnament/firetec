# FIRETEC: model and integration guide

FIRETEC, commonly coupled with HIGRAD, is a Los Alamos research model for interactions among vegetation, combustion, heat transfer and atmospheric flow. It supports investigation of mechanisms behind wildfire behaviour.

## Formulation and scientific context

A three-dimensional coupled atmosphere–fire formulation represents interacting flow, thermal and fuel processes using resolved and parameterized physics. The 2002 paper demonstrates this research approach.

Linn, Reisner, Colman and Winterkamp (2002) anchor the model’s research lineage. QUIC-Fire is a related faster framework, not another name for FIRETEC; evaluations against FIRETEC are model comparisons rather than observed-fire validation.

## Inputs and outputs

**Inputs.** Three-dimensional vegetation structure and fuel properties; moisture; terrain; atmospheric flow and boundary conditions; ignition and numerical grid settings.

**Outputs.** Three-dimensional fire, fuel and atmospheric fields. A tournament perimeter requires an explicit ground projection, consumption or thermal criterion and cumulative time convention.

## Scope and limitations

Subgrid parameterizations and fuel representation remain necessary. Computing costs and detailed initialization distinguish FIRETEC experiments from rapid landscape models; a similar perimeter does not imply equivalent resolved processes.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a FIRETEC simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Establish access with the FIRETEC custodians and obtain the matching build and input documentation. Pin the HIGRAD/FIRETEC revision, parallel runtime, hardware and reference case before implementing an adapter.

**Access and rights.** Do not assume unrestricted engine redistribution from public papers or related LANL repositories. Confirm access and license terms for the exact engine; auxiliary vegetation tools have separate licenses.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `firetec` as the `model_id` in a genuine FIRETEC run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. Native FIRETEC execution and an end-to-end FIRETEC adapter have not
been implemented or scientifically validated here.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [2002 foundational paper](https://doi.org/10.1071/WF02007)
- [LANL vegetation construction tool](https://github.com/lanl/Trees)
- [LANL model project presentation](https://www.nmlegis.gov/handouts/STTC%20072925%20Item%207%20FireTEC%20Fire%20Modeling%20Project.pdf)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.
