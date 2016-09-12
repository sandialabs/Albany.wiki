## Rationale

Due to expanding use of Albany, there are cases in which
the target problem to be solved does not fit well into
the existing range of generality, and users have
to either add capability to the Piro-Thyra-NOX-LOCA
stack or write their own alternatives.
We refer to said stack and the Albany classes directly
associated to it as the "Driver" portion of Albany.

Two examples where the Driver stack was augmented to
handle more cases are:

* Adaptivity: the LOCA/NOX adaptive stepping system was added
* Dynamics: support for `x_dot_dot` was added through the Driver stack

Two examples where new `Thyra::ModelEvaluator`s were created to
support coupled problems are:

* QCAD: coupling a Poisson equation with Schrodinger's equation.
* SchqarzMultiscale: coupling multiple scales

In those cases, `Albany::SolverFactory::createAndGetAlbanyAppT`
is extended to construct a different system of `Thyra::ModelEvaluators`.

In pursuit of a one-way coupled Thermal-Plasticity problem with
adaptivity, we are considering creating a separate executable which
omits the use of the Piro driver layer but continues to reuse
the code in which the simulation logic mainly resides, meaning
the various `PHX::Evaluator` classes as well as the `Albany::Discretization`
logic.
We refer to the set of reused components as the "Library" portion
of Albany.

This page documents the plan and progress along this approach.

## Class Graph

This GraphViz plot illustrates our current plan regarding which
major Albany classes fall into the Driver versus Library categories,
as well as some key relationships that couple said classes:

[[images/albany_lib.png]]
