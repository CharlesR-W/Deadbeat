# Deadbeat

An engineering game about timekeeping and standards, 1650–1930, in the spirit
of KOHCTPYKTOP and [MachineEpsilon](../MachineEpsilon/DESIGN.md).

You assemble clocks from parameterised parts (pendulum or balance wheel,
verge / anchor / dead-beat / detent escapements, gear train and oil, weight or
mainspring with fusee, thermal compensation, sealed case, gimbals) and run them
through simulated months of seasons, voyages and weather. Contracts ask you to
**Build** a movement to a spec, **Measure** a number with an honest error bar
against this save's hidden truth, **Diagnose** a returned instrument, or
**Standardize** an instrument that later contracts rely on.

The theme: a discovery about the world is possible only once your instrument
is credible. The game never names what you find; you find it in the residuals,
once you trust your clock enough to blame the world.

- Physics: a nonlinear ODE bench for the oscillator and escapement, a
  periodic-orbit shooter for the rate function, and a fast calendar integrator
  for months of environment (DESIGN §2.9).
- Static web app, plain ES modules, no build step, no server; physics runs
  under node for the test suites.

**Read first:** [`DESIGN.md`](DESIGN.md). The first build target is the
three-contract vertical slice (DESIGN §10): PENDULUM, MERIDIAN, CAYENNE.

Status: design only.
