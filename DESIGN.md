# DEADBEAT — design

A Zachtronics-style engineering game about timekeeping and standards,
1650–1930. The player builds clocks, makes them credible, and only then finds
out what is wrong with the world. Static web app, no build step, no server.

## 1. Pitch

You run a clock workshop that slowly becomes an observatory's time service.
Clients send contracts: a tower clock for a town, a clock that will survive a
voyage, a number the Academy needs with an honest error bar. You assemble
movements from parameterised parts (oscillator, escapement, train, power,
compensation, case, mount) and test them on a simulated bench and over
simulated months of weather, voyages and seasons. Each contract is checked
against hidden decks and scored on COST, ERROR and a third figure (§6).

Three ideas carry the game:

1. **The instrument before the discovery.** Every discovery in the campaign is
   a residual that the player would have blamed on their own clock a chapter
   earlier: the noon mark's seasonal wave, a clock that loses two minutes a day
   near the equator, Io's eclipses running eight minutes early and late, and
   finally a wave in the stars themselves. A residual can only be blamed on the
   world once the clock's own errors have been characterised and certified.
   The game never names a phenomenon. Job cards ask for numbers.
2. **The what, never the how.** A contract states the specification and the
   acceptance test. The mechanism is the player's. Decks are chosen so the
   obvious design fails in a way that shows what is wrong: a winter deck
   thickens the oil and the wide-swinging pendulum slows; the ship deck sets
   the pendulum swinging at the sea's period; the second clock on the wall
   locks to the first.
3. **Your instruments become the standard.** A certified regulator or transit
   instrument becomes a library item used by later contracts with its real
   errors, exactly as MachineEpsilon reuses the player's routines. A bad
   certificate biases every measurement that relies on it. If a contract was
   skipped, a Guild reference instrument stands in.

Per-save hidden truth: the world is ours with a few constants redrawn per save
(Earth's flattening, local gravity, light-time across Earth's orbit, the
Earth's rotation irregularity, material batch coefficients). A Measure contract
cannot be passed from memory, and its answer is revealed after acceptance.

**Audience.** Two players, equally: a trained physicist, and a player with
school algebra who likes orbital mechanics and relativity. Every input is a
part with units and a slider; every result is a plot in s/day. Nothing
requires calculus; everything rewards it. Every table can be exported as CSV.

## 2. Physical model

### 2.1 Units and conventions

SI internally. Rate `y` is fractional, positive = clock gains:
`y = −ΔT/T`; displayed as s/day = 86 400·y. Clock reading `C(t) = ∫(1 + y) dt`.
Temperatures in kelvin internally, °C on screen. Angles in radians internally.

### 2.2 Materials (`materials.js`)

Each material: density ρ, linear expansion α, thermoelastic coefficient of
Young's modulus `e₁ = (1/E) dE/dT` with curvature `e₂`, magnetic class
(none / soft / hard, with remanence and susceptibility), cost per kg.
Brass, steel, iron, zinc, pine (α along grain; humidity term), glass,
mercury (volumetric β), gold, palladium, invar (Ch IV), elinvar (Ch IV).
Nominal values in the Manual. Per save, each *batch* the workshop buys has α
and e₁ drawn within ±5 % of nominal (hidden; measurable on the comparator and
in the oven).

Each part i has its own temperature `T_i`, lagging the air:
`τ_i dT_i/dt = T_air − T_i`, τ_i from mass and surface (rod ≈ 30 min,
mercury jar ≈ 3 h, balance ≈ 10 min, sealed case adds τ_case).

### 2.3 Oscillators (`oscillator.js`)

**Pendulum (compound).** Rod, bob, suspension, optional compensation parts.
θ is the swing angle from true vertical in the swing plane.

```
I θ̈ = −g_eff Σ (m_i − ρ_a V_i) d_i sin θ  − k_s θ_c          restoring
       − c₁ θ̇_c − c₂ θ̇_c|θ̇_c| − τ_c sgn θ̇_c               losses
       + τ_esc(θ_c, θ̇_c, mode)                              escapement
       − Σ m_i d_i a_x cos θ                                 pivot acceleration (ship, wall)

θ_c   = θ − β, θ̇_c = θ̇ − β̇                                case frame (β: case tilt)
I     = Σ I_i(T_i) + k_add ρ_a V_bob ℓ_bob²                  added air mass, k_add by bob shape
g_eff = g(φ, h) + a_z
ρ_a   = P M_air / (R T_air)          open case; sealed case: §2.6
c₁    ∝ μ_air(T)   (continuum viscous, pressure-independent)
c₂    ∝ ρ_a C_d A ℓ³                 (form drag; bob shape sets C_d, A)
```

Gravity and pivot accelerations act in the inertial frame (θ); suspension
deformation, friction, escapement contact and event directions use the case
frame (θ_c). Thermal expansion: each part's lengths scale by
(1 + α_i(T_i − T₀)) at fixed mass; centres of mass d_i, volumes V_i and
inertias I_i are recomputed from the expanded geometry (parallel-axis), so
I_i scales as the square of length and an iron rod warmed 15 K loses
≈ 7.8 s/day.

- Suspension: **knife edge** (k_s = 0, rolling-radius shift of the effective
  pivot, Coulomb loss τ_c) or **spring** (k_s = E(T) w t³ / 12 L_s; no Coulomb
  loss; adds a temperature term through E(T)).
- **Cycloidal cheeks** (Huygens' option): effective length shortens with
  angle so the restoring torque ∝ θ, not sin θ (isochronous), at the price of
  a Coulomb term from the wrapping string and an extra part cost.
- Check value: free pendulum period `T(A) = 4 √(I/(mgd)) K(sin(A/2))`
  ≈ T₀ (1 + A²/16 + 11A⁴/3072).

**Balance wheel with hairspring.**

```
I_b(T) θ̈ = −κ(T, M) θ_c − κ₃ θ_c³ − c θ̇_c − τ_piv sgn θ̇_c + τ_esc
           + τ_mag(θ, heading) + τ_poise(θ, orientation, a)

κ(T, M)   = E(T) w t³ / (12 L) · (1 + k_M M²)                 M: hairspring magnetisation
E(T)      = E₀ [1 + e₁ ΔT + e₂ ΔT²/2]
I_b(T)    = I₀ [1 + 2 α_eff ΔT],  α_eff = α_rim − η_cut (α_brass − α_steel)
κ₃        set by the terminal curve (flat spring, overcoil; isochronism)
τ_mag     = −m_b B_h sin(θ + θ_m − ψ_heading)                 magnetised balance in ship + Earth field
τ_poise   = −m_b e_p |a_⊥| sin(θ + θ_p − θ_a)                 poise error; zero when axis vertical and a = 0
```

- Uncompensated steel spring on a brass rim: rate change
  `y = −½(2α_rim − e₁ − 3α_spring) ΔT` ≈ −10 s/day per K.
- Bimetallic cut rim: η_cut (screw placement) cancels the linear term; e₂
  leaves a parabolic residual ≈ 2 s/day at ±15 K (the "middle temperature"
  residual; Ch III players meet it, Ch IV elinvar removes it).
- Magnetisation M of steel parts rises on events (lightning, stowage next to
  iron) and decays slowly; it changes stiffness (non-directional, ∝ M²) and
  adds a heading-dependent torque (∝ M cos(heading − ψ₀)).

**Foliot.** No restoring force: `I_f θ̈ = τ_esc` only. The verge reverses the
drive at the escape angle ±Θ; the next pallet's engagement is inelastic
(velocity × (1 − k_e), the wheel's reflected inertia). Steady state exists
because of that loss, and by dimensional analysis
`T = c(Θ, k_e) √(I_f / (Q_e ℓ_v))`: rate ∝ √(drive torque). This is the first
lesson.

### 2.4 Escapements (`escapement.js`)

Escape-wheel inertia is neglected (massless wheel); the train's work during
drop is dissipated (the clock's tick). Every escapement is a piecewise torque
law in the case-frame angle θ_c = θ − β, with a discrete mode and events at
mode switches:

```
τ_esc = Q_e(t) [ G(θ_c, mode) − μ_p |G_n(θ_c, mode)| sgn θ̇_c ]
Q_e   = Q_drive · R_train · ε_train(η, T)       or the remontoire spring torque
```

| type | IMPULSE | LOCK / supplementary arc | parameters |
|---|---|---|---|
| verge (foliot or pendulum) | whole arc, torque reverses at ±Θ | recoil: wheel driven back | Θ, pallet lever ℓ_v |
| recoil anchor | window of half-width w centred at θ_beat − s·θ_lead (s = ±1, direction of travel), torque in direction of motion | `G = −ℓ_r` toward centre beyond ±θ_l (recoil) | w, θ_beat, θ_lead, ℓ_r, μ_p |
| Graham deadbeat | as anchor | `G = 0`, friction only (concentric locking face) | w, θ_beat, θ_lead, drop, μ_p |
| detent | one direction only, window at θ_beat − θ_lead | free (detached); small resisting torque over unlocking angle | w, θ_beat, θ_lead, unlock torque |
| remontoire (add-on) | Q_e = k_r φ_r, spring unwinds as wheel advances | rewound every N beats to φ_r0 | k_r, φ_r0, N |
| free pendulum + slave (Ch IV) | gravity arm: fixed energy per impulse, released by the slave's count wheel every 30 slave-seconds, so its timing on the master's swing depends on the slave's phase | free otherwise | arm mass, drop, θ_lead, slave rate offset, synchroniser window and gain |

Two separate parameters: **beat** θ_beat shifts both windows the same way
(a clock out of beat: one impulse early, the other late; their first-order
rate effects cancel, so beat shows as asymmetric ticks and a smaller arc,
not as a rate), and **lead** θ_lead moves both impulses before (> 0) or after
(< 0) the bottom of their own swing (a signed rate change ∝ Q_e). Pallet
asymmetry is a third.

**Airy's theorem, as the engine evaluates it.** For a weakly perturbed
oscillator, write θ = A sin ψ, θ̇ = A ω(A) cos ψ, and put every non-restoring
torque into τ. Averaging over one cycle:

```
⟨dA/dt⟩ = ⟨τ cos ψ⟩ / (I ω)                                  energy balance → steady arc A*
y       = (ω(A) − ω₀)/ω₀  −  ⟨τ sin ψ⟩ / (I ω² A)            rate
```

The first term is the oscillator's own anisochronism (−A²/16 for a pendulum;
+3κ₃A²/(8κ) for a hairspring). The second is the escapement error: torque
weighted by displacement. An impulse symmetric about the bottom of the swing
has ⟨τ sin ψ⟩ = 0 and leaves the period unchanged; impulse before the bottom
gains, after the bottom loses; recoil acts like added stiffness (gains,
∝ Q_e); dead-beat locking friction is symmetric and cancels to first order.
Linear and quadratic drag change only the arc. These are the engine's unit
tests (§8.1) and the content of the SCOPE view (§4.2).

### 2.5 Train, oil, power (`train.js`, `power.js`)

- **Train**: stages k = 1 … n_w from the power source to the escape wheel,
  torque propagated forward from the known input:
  `Q_{k+1} = R_k [Q_k (1 − μ_k) − v_k η ω̄_k]`, ω̄_k the stage's mean speed
  (fixed by the escapement's beat rate). The Coulomb part is ∝ load and the
  viscous part is not, so a heavier drive makes viscous friction a smaller
  fraction (the TOWER lesson). Q_e = Q_{n_w+1}. If Q_e falls below the torque
  needed to complete an impulse against the oscillator, the clock stops (an
  event, logged; restart needs a hand).
- **Oil**: viscosity `η(T, age) = η₀ exp[B(1/T − 1/T₀)] (1 + age/τ_ox)^p`;
  after `age > τ_dry` it migrates away and pivot friction rises steeply. Oil
  grade, jewelled pivots and oil sinks are parts. Re-oiling resets age.
- **Weight drive**: constant torque `m_w g r_drum`; drop height sets run time.
  Winding without maintaining power removes torque for the winding duration.
- **Mainspring**: `Q_s(n) = Q_max [n/n_max]^q · (1 − s · age)` with
  hysteresis between winding and unwinding and slow "set" (s). Going barrel:
  Q_drive = Q_s. **Fusee**: chain from barrel (radius R_b) to a cone whose
  radius profile r(n) the player draws as a 6-knot monotone spline;
  `Q_drive = Q_s(n) r(n) / R_b`. **Maintaining power** is an option on both.
- **Remontoire**: see escapement table; isolates the escapement from train
  variation at the cost of a sawtooth in Q_e.

### 2.6 Compensation and case

- **Gridiron**: n steel and n−1 brass rods; effective length
  `ℓ = ℓ_s(T) − ℓ_b(T)`; null when `α_s L_s = α_b L_b` (batch α hidden).
- **Mercury jar**: column height h_Hg in a glass or steel jar; the mercury's
  centre of mass rises as the rod's falls; lag τ_jar ≫ τ_rod produces
  transients on fast temperature changes.
- **Wood rod**: small α, humidity-driven length change (Ch II humidity is a
  weather series).
- **Invar rod** (Ch IV): α ≈ 1.2 × 10⁻⁶, small residual tunable with a
  compensating collar.
- **Bimetallic balance, elinvar spring**: §2.3.
- **Case**: open, closed (lag), or sealed tank of volume V_t holding gas
  amount n_t: `dn_t/dt = λ_leak (P_air − P_tank)/(R T_t)`, λ by seal grade
  and cost; `P_tank = n_t R T_t / V_t`, `ρ_tank = n_t M_air / V_t`. Sealed,
  density is constant and pressure follows temperature, so a sealed clock has
  no buoyancy temperature term. Drag in the tank: c₁ stays continuum-viscous
  down to ≈ 1 hPa (the game's floor), c₂ ∝ ρ_tank.
- **Mount**: wall (mass M_w, stiffness k_w, damping c_w), pier (stiff, dear),
  bracket; swing-plane orientation χ relative to the wall's compliant
  direction. **Gimbals** for marine use: keep the balance axis within a few
  degrees of vertical; stops at ±γ_g.

### 2.7 Environment (`world/env.js`)

- **Temperature**: site mean + annual + daily sinusoids + weather
  (Ornstein–Uhlenbeck, σ ≈ 3 K, τ ≈ 3 d); indoor rooms low-pass it
  (τ_room); vaults low-pass it heavily (Ch IV: annual swing ≈ 0.5 K).
- **Pressure**: `P = P₀ exp(−h/H)` + weather OU (σ ≈ 8 hPa, τ ≈ 3 d).
- **Gravity**: `g(φ, h) = g_e (1 + β sin²φ) − (2 g_e/R_E) h + δg_site`.
  Hidden per save: flattening f, hence `β = 5m/2 − f` (m = Ω²a/g_e; first
  order), g_e, and δg_site ~ N(0, 3 × 10⁻⁵ g) per station.
- **Ship**: course and heading log; sea state sets roll, pitch, heave spectra
  (sum of 32 sinusoids with seeded phases, peak period 6–14 s); pivot
  accelerations from the clock's position relative to the roll centre;
  hard-iron and induced ship fields in the ship frame plus Earth's horizontal
  field rotated by heading.
- **Wall coupling**: §2.8.
- **Time**: contracts run for days to two years of simulated time.

### 2.8 Two clocks on one support (`coupled.js`)

```
I_j θ̈_j + (restoring, losses)_j = τ_esc,j − m_j d_j ẍ_w cos θ_j cos χ_j
M_w ẍ_w + c_w ẋ_w + k_w x_w = −Σ_j m_j d_j cos χ_j (θ̈_j cos θ_j − θ̇_j² sin θ_j)
```

χ_j is the angle between clock j's swing plane and the support's single
compliant direction; a clock with χ = 90° neither drives nor feels the
support. Integrated directly (Tier 0) for SYMPATHY and for Kater's stand
flexure. Phase locking (in anti-phase for typical parameters) appears without being
programmed; the averaged phase-difference model is fitted from Tier 0 for the
calendar (§2.9).

### 2.9 Multi-rate simulation

Three tiers, each validated against the one below it (§8.1).

**Tier 0 — bench (full dynamics, `bench.js`).** The assembly compiles to a
state vector (θ, θ̇ per oscillator; remontoire angle; wall x_w, ẋ_w), a
right-hand side per mode, and event functions for mode switches. Integrator:
Dormand–Prince 8(5,3) with dense output; rtol 10⁻¹², atol 10⁻¹⁴ rad and
10⁻¹⁴ rad/s scaled by the arc; events located on the dense output (Illinois
method) to 10⁻¹² s; at each event the mode switches and the state is
re-initialised exactly (no step straddles a mode change). Reference runs for
tests are convergence-checked: halving both tolerances changes the measured y
by < 10⁻¹³. Used for the animated bench, the SCOPE view, ship-forced runs,
coupled runs, and validation. Cost ≈ 400 RHS calls per cycle.

**Tier 1 — rate function (`shoot.js`).** For an autonomous configuration
(fixed environment, no ship forcing), find the periodic orbit by shooting on
the Poincaré section θ_c = 0, θ̇_c > 0 with the escapement in its declared
return mode (escapements whose cycle spans several swings, such as the
detent, use the two-swing map; the free pendulum and slave use a vector map
over one 30 s impulse cycle on (master section velocity, slave phase
relative to master, synchroniser state), with hits, misses and slips as
discrete transitions):
solve `P(v) = v` by secant iteration (≤ 6 maps). Returns period T*, arc A*,
energy lost per cycle, Q, the impulse diagram τ(ψ), the two Airy integrals,
and the off-orbit data the calendar needs: the map's multiplier
λ = P′(v*) and the return-time slope ∂T/∂v. Rate
`Y(e) = y(T*(e))` as a function of the environment vector e = (part
temperatures, P, g, Q_drive, oil η, magnetisation, heading). Calls are
memoised; a per-assembly response surface (quadratic in the near-linear
coordinates, Chebyshev in drive torque/oil) is built in a Worker and used only
where its validated error is below 10⁻¹⁰ in y, else the shooter is called.
Non-autonomous cases (ship seas, remontoire cycles, coupled clocks) are
characterised by averaging Tier 0 windows: mean and variance of y per sea
state over 20 windows of 600 s; fitted phase-coupling constant for two clocks.

**Tier 2 — calendar (`calendar.js`).** Environment knots every 10 min
(1 h in vaults); between knots the environment is linear and each lagged part
temperature is solved in closed form (exponential response), so nothing is
sampled coarsely:

```
T_i(t)   closed-form lag response between knots
v        section velocity; near the orbit it relaxes by the return map,
         v − v* ← λ (v − v*) per cycle (τ_A = −T/ln|λ|; ≈ Q/ω for fixed energy
         per impulse, other laws differ)
y(t)     = Y(e(t)) − (1/T*) ∂T/∂v · (v − v*) + y_noise(t)
C(t)     = C(t₀) + ∫ (1 + y) dt     adaptive Gauss–Kronrod, per-step error
                                    ≤ 0.1 μs, steps split at events
y_noise  = random-walk FM + flicker (sum of 4 OU processes) per assembly quality
events   winding, stops, restarts out of beat, re-oiling, transport, repairs,
         magnetisation events, leaks
```

Hybrid oscillators (FREE's master + slave) need not settle to a fixed point
of the 30 s map: a slave that needs one hit every k releases settles on a
period-k orbit. The compiler searches for period-k orbits (k ≤ 8) of the
vector map and uses the composite map and its Jacobian; the neighbourhood
test is on the whole state vector (velocity, relative phase, synchroniser
state), and a slip or change of k hands off to Tier 0.

The linear return map is used only inside a validated neighbourhood
(|v − v*| small enough that the omitted quadratic term, checked against
Tier 0 when the assembly is compiled, contributes < 10⁻¹² in y). A drive
step, winding, stop/restart or anything else that throws the state outside
it hands the clock to Tier 0, which runs until the state is back inside
(a few τ_A; seconds of compute at most), then hands back.

The response surface is cheap and is evaluated at every quadrature node; the
shooter is called only where the surface is marked invalid, or to refresh
the surface when the environment leaves its fitted domain. Sea-state characterisation (≈ 3.3 simulated hours of Tier 0 per
sea-state class, five classes) is done once per assembly in the Worker with a
progress bar. Instruments (§3) sample C(t), the environment and the sky; they
never see Y.

**Model world and real world.** The bench and the sweep (§4.1) run the design
in a *model* world: nominal part dimensions and material coefficients, the
Guild's nominal g and air density, a perfect reference timer. The calendar
runs the *built* clock: hidden batch coefficients and manufacturing
tolerances (rod length ±0.2 mm, bob mass ±0.1 %, …), in the hidden world.
Nothing in the model world depends on a hidden truth; the gap between the
two is what trials and certificates measure.

## 3. Instruments (`instruments/*.js`)

All readings carry noise from a seeded stream keyed by (save, contract, deck,
instrument, night), so re-observing gives new noise but replaying a deck is
deterministic.

| instrument | reads | error model |
|---|---|---|
| noon mark | apparent solar noon | σ ≈ 20 s (penumbra), weather gaps |
| arc scale | pendulum/balance arc | σ 0.05° / 3° |
| thermometer, barometer | T_air, P | σ 0.2 K / 0.5 hPa; thermometer lag 5 min |
| comparator | lengths, α in the oven | σ 2 μm |
| beat chronograph | phase difference of two clocks; coincidences | σ 20 ms (pen); 1 ms electric (Ch IV) |
| transit telescope | clock time of star transits | Mayer model below |
| striding level | transit axis tilt b | σ 0.5″ |
| refractor (Ch IV) | Io eclipse disappearance / reappearance | aperture bias and seeing, below |
| ship log | heading, roll, temperature | as logged by the crew |

**Time scales.** The world keeps true time t (uniform). The Earth's rotation
angle is θ_E(t) = θ_E0 + Ω t + ΔΘ(t), where ΔΘ is the hidden irregularity
(§5.4); local sidereal time is θ_E + longitude, expressed in hours. A star
transits the true meridian when local sidereal time equals its α*. The engine
finds that true instant t_tr, applies the instrument errors in time units, and
samples the clock: the log records C(t_obs). A clock may be regulated to mean
solar or to sidereal time (a part setting); the almanac gives the
conversion (1 sidereal day = 86 164.0905 mean s in this world's mean time).

**Transit telescope.** For a star of apparent right ascension α* and
declination δ at site latitude φ, the observed instant is

```
t_obs = t_tr + [a·A(δ) + b·B(δ) + c·C(δ)] / (15″ per s) + p + ε
A = sin(φ − δ) sec δ,  B = cos(φ − δ) sec δ,  C = sec δ      (upper culmination)
lower culmination: δ → 180° − δ, α* → α* + 12 h
ε ~ N(0, σ_eye² sec²δ),  σ_eye = 0.15 s (eye and ear) / 0.03 s (chronograph key, Ch IV)
```

a/b/c are the azimuth, level and collimation errors (arcseconds), p the
observer's personal equation (hidden, 0.1–0.3 s). The log gives the clock
reading C(t_obs); the player's unknowns per night are the clock correction
ΔC = t − C and a, b, c. Since C(t_obs) = t_obs − ΔC, the observations give
C − t_tr = p − ΔC + (instrument terms), so the fitted correction is ΔC − p.
Since sin φ·A + cos φ·B ≡ 1, transits alone determine only
ΔC − p − b sec φ/15 and a − b tan φ: the level must come from the striding
level, which enters the fit as its own observation. Reversing the telescope
on its pivots flips c; upper and lower culminations of circumpolar stars
(sec δ changes sign) separate c from the rest. p is inseparable from ΔC and
harmless for rates and for every deliverable in the campaign. a, b, c drift
with pier temperature. The almanac's apparent places are exact (declared).
A clear night yields 10–30 stars. The level enters ΔC at
sec φ/15 s per arcsecond (≈ 0.10 s per ″ at Paris), so it dominates: a
single 0.5″ reading costs 51 ms. Ch I–III striding level: σ 0.5″ per reading.
Ch IV: σ 0.2″, the player chooses readings per night (reversed pairs), and b
is modelled as a smooth process (OU, τ ≈ 10 d, plus pier temperature) fitted
jointly across nights. With 8 readings a night that gives ≈ 10 ms per night
in total, and two years of clear nights ≈ 1 ms on an annual term; the
curriculum suite demonstrates this on EARTH's actual plan (§8.2).

**Refractor and Io.** Eclipse events follow Io's circular orbit and
Jupiter's cylindrical shadow. Observed time
`t_obs = t_geom ∓ δ_ap(aperture, seeing) + |r_J − r_E| / c + ε`: an
immersion is seen early and an emersion late by δ_ap (≈ 60 s at 5 cm, 20 s at
20 cm). Immersions are visible before opposition and emersions after, so the
aperture bias is odd about opposition while the light-time term is even.
Earth–Jupiter distance repeats on the synodic period (≈ 399 days), not the
year. Jupiter is unobservable within 20° of the Sun. The almanac lists
Jupiter's distance in Earth-orbit radii as an ordinary column.

## 4. Screen

One screen, ink on cream drafting paper by day; red-on-black observatory lamp
at night (toggle). Thin technical-drawing rules, engraved-label typography.
Original look; no borrowed assets.

```
+------------------+--------------------------------+-------------------------------+
| CONTRACT         | WORKBENCH                      | VIEW  bench|scope|strip|sky|log|
| brief, spec,     | assembly tree:                 |                               |
|  acceptance test |  oscillator / escapement /     | bench: animated movement,     |
| decks (sites,    |  train / power / compensation  |  period, arc, tick audio      |
| seasons, voyages)|  / case / mount                | scope: phase portrait +       |
| memos            | part inspector: parameters,    |  impulse diagram   (earned)   |
| certificates in  |  units, batch, cost            | strip: clock − ref, residual, |
|  use             | section drawing of the movement|  env traces        (earned)   |
| map / itinerary  |  (live)                        | sky: eyepiece, star list,     |
|  (Measure)       | sweep: vary one part, plot y   |  Jupiter                      |
|                  |                                | log + analysis bench          |
+------------------+--------------------------------+-------------------------------+
| ▶ bench 60 s  ⏩ calendar ─day|week|month─  ⏸ | 1736-03-14 · Cayenne · 27 °C | COST ERROR DAYS | DELIVER |
+-----------------------------------------------------------------------------------+
```

### 4.1 Always available

- **Bench**: Tier 0 animation at any speed in the model world (§2.9),
  readouts of period, arc, rate vs the model world's perfect timer.
- **Sweep**: vary one part parameter or model-world environment variable over
  a range, plot rate (Tier 1, model world). This is how the algebra-level
  player experiments; the physicist uses it to check a calculation. Neither
  can see a hidden site: what a clock does at Cayenne is learned at Cayenne.
- **References**: the only clock references are the instruments of §3 (noon
  mark, transit, chronograph against another clock) and certified library
  instruments, each with its own error; STRIP's "reference" is whichever the
  player picks.
- **Calendar**: run the contract's deck (or a trial environment the player
  configures: oven, cold room, rocking table) day by day; schedule
  observations; the log fills.
- **Analysis bench**: the log as a table. Pick a column to explain and
  regressor columns (including derived columns from a small expression
  language: `sin(phi - dec)/cos(dec)`, `t`, `T - 15`); weighted least squares
  with coefficients ± σ (optionally scaled by reduced χ²), residual plot
  against any column, Allan deviation, periodogram, CSV export. It fits only
  what the player chooses.
- **Manual**: in-fiction Horologist's Handbook: parts, instruments and their
  error models, workshop rules (period–length rule, nominal material
  coefficients). It never describes a discovery.

### 4.2 Earned views

- **SCOPE** (earned by delivering PENDULUM): the phase portrait (θ/A against
  θ̇/Aω) from Tier 0, with escapement contact arcs coloured by mode (impulse,
  lock, recoil, drop marks), and the cycle traced live. Delivering DEADBEAT
  adds the **impulse diagram**: τ_esc against phase ψ, with the two weights
  cos ψ and sin ψ drawn under it and the two integrals shown as bars
  ("arc gained per cycle", "rate s/day"), the oscillator's anisochronism bar
  beside them. A change to any part redraws all three bars. Airy's theorem is
  what the player sees when they slide the impulse lead across the bottom of
  the swing.
- **STRIP** (earned by delivering MERIDIAN): cumulative clock − reference,
  its residual after the player's own rate model (from the analysis bench),
  and environment traces (temperatures, pressure, heading, oil age, Jupiter
  distance once observed) on one time axis. Clicking a residual feature
  selects the time range in the log.

## 5. Contracts

### 5.1 Verbs

- **Build**: deliver an assembly. It is run on hidden decks (environment
  profiles over days to months). ERROR = max over decks of
  (spec metric / spec limit); ≤ 1 passes.
- **Measure**: deliver a value v ± σ (σ > 0). Accepted if σ ≤ σ_spec and
  |v − truth| ≤ 3σ. ERROR = σ / σ_spec, σ_spec a public absolute number
  (never a fraction of the truth). On acceptance only "accepted" is shown; z,
  the truth and the calibration strip appear when the whole chapter is
  delivered, so nothing truth-dependent can feed a later Measure in the same
  chapter. (Later
  chapters may legitimately use earlier results.) A rejection says only
  "discrepant with the Society's check", and the next delivery requires at
  least D_min further days of observation (new noise), so bisection is slow
  and costly. The first accepted delivery's score is frozen; anything
  delivered after the truth is revealed is shown unranked.
- **Diagnose**: given a returned instrument and its logs, choose repairs from
  the workshop menu (each has COST and DAYS) and deliver a rate model; both are
  verified on the next hidden deployment.
- **Standardize**: deliver an instrument plus a **certificate**: its rate
  model (`y = y₀ + k_T(T − T₀) + k_P(P − P₀) + drift·t …`, dimensionless y,
  coefficients chosen by the player, each with its σ) and claimed residual
  overlapping Allan deviations σ_y(τ) at the contract's τ list. The Society
  runs it for a validation period ≥ 12 τ_max on hidden days; it passes if each
  measured σ_y(τ) ≤ the claim × k(τ, N), k the 97.5 % χ² bound for that
  estimator and record length (so an honest claim passes ≈ 97 %), and the
  model's predicted phase stays within 3σ of the uncertainty propagated from
  the coefficient covariance. The checker compares against the world's
  uniform time t (not the sky), so nothing in the Earth's rotation can
  contaminate a certificate. In Ch IV a certificate also states an **annual
  systematic bound** in seconds: the checker fits an annual sinusoid to the
  residual phase (C − t − model) over a year of validation, during which the
  Society drives the vault heater on its own schedule of heat pulses; the
  fitted annual amplitude must be ≤ the bound and the heat-pulse responses
  must match the certified k_T within 3σ, so an omitted or mis-measured
  temperature coefficient fails. A contract may replace this check with its
  own (MERIDIAN).
  A passing certificate enters the library; later contracts use the
  instrument with its real behaviour. Re-certifying marks downstream results
  "stale" until re-verified.

### 5.2 Definition format

```js
export default {
  id: 'cayenne', chapter: 2, order: 3, date: '1736',
  title: 'CAYENNE', verb: 'measure',
  brief: `…html…`,                    // what is wanted and how it is checked
  hints: ['…', '…', '…'],             // memos, progressively stronger, opt-in
  parts: ['anchor', 'deadbeat', 'iron-rod', 'gridiron', …],   // catalogue
  instruments: ['transit', 'thermometer', 'arc-scale', 'chronograph'],
  library: ['time-service'],          // certificates used
  sites: ['home', 'cayenne'],
  truth(save) { return { dyGravity: … }; },        // from the per-save world
  decks(rng) { return [{ name, env, voyage, days }, …]; },
  deliver: { kind: 'value', unit: 's/day', sigmaSpec: 0.5, minDaysAfterReject: 20 },
  check(delivery, truth, runs) { return { ok, error, message }; },
  par: { cost, error, days },         // Guild reference figures
  solutions: {                        // curriculum suite only, never shown
    intended:   { assembly: {…}, analysis: 'fit(rate ~ 1 + T) at home; …', expect: 'pass' },
    naive:      { …, expect: 'fail', failsOn: 'temperature confound' },
    priorGuess: { value: 'world mean', expect: 'fail' },
  },
};
```

Decks are deterministic (seeded); each contract has hand-designed decks that
carry the lesson plus random decks that stop special-casing.

### 5.3 Campaign

Each line: contract — verb — what is asked — what the decks force the player
to find. Dates are flavour; order follows the lessons. ★ = optional, never
gates.

**Chapter I · The Tower (1650–1700)**
- 1.1 TOWER — Build — town clock within ±15 min/day across summer, winter and
  year-old oil — verge-and-foliot rate goes as √(drive torque); regulate with
  foliot weights; make viscous friction a small fraction of the drive (heavier
  weight, heavier foliot).
- 1.2 PENDULUM — Build — convert the tower clock to a pendulum; rate within
  ±10 s/day of its mean across the decks — a verge-driven pendulum swings
  wide, and drive changes move the arc, which moves the rate (circular error).
  Small arc with the recoil anchor, or cycloidal cheeks. Trials against the
  noon mark show a slow drift that is not the clock's (unexplained here).
- 1.3 MERIDIAN — Standardize — the town's time service: publish the clock
  correction for 60 check nights; checker: RMS error ≤ 0.5 s and no night
  worse than 1.5 s — build the transit
  instrument, remove azimuth, level and collimation errors with star pairs,
  reversal and the striding level (transits alone cannot separate level from
  azimuth and clock correction). With a credible clock and the stars, the noon mark's
  seasonal wave is visibly the Sun's (never named; the strip shows it).

**Chapter II · The Weight of the World (1720–1830)**
- 2.1 GRIDIRON — Build — regulator within ±0.5 s/day across a year of
  seasons and a cold snap (−15 K in 6 h) — rod-length ratios for the batch
  actually bought (measure α on the comparator, or tune in the oven); mercury
  jar is an alternative that fails the cold snap unless its lag is matched.
- 2.2 DEADBEAT — Build — rate change ≤ 0.3 s/day when drive torque varies
  ±30 % (new oil vs two-year oil, light vs heavy weight) — recoil gains with
  drive; dead-beat locking cancels; impulse symmetric about the bottom leaves
  the period alone; a small positive lead (impulse just before the bottom on
  both swings) cancels the remaining circular error. Setting the clock in beat
  is separate and fixes the arc, not the rate. Earns the impulse diagram.
- 2.3 CAYENNE — Measure — "A report from Cayenne, sixty years old, says a good
  clock lost 2½ minutes a day there. The Academy blames the clockmaker."
  The Academy insists its own clock make the voyage: an iron-rod anchor
  regulator, uncompensated, its rod an old iron of unknown make (α within
  ±25 % of nominal, so nominal tables leave up to ±2 s/day, far outside
  the ±0.3 s/day acceptance window). Deliver its rate change
  Paris → Cayenne due to the site alone, at equal temperature and arc,
  ± σ ≤ 0.1 s/day — Cayenne is 15 K warmer, so ≈ 6 % (≈ 8 s/day) of the change
  is the rod; characterise the clock's temperature coefficient at home first
  (the credibility step: seasons, or a heated room), re-erect the transit at
  Cayenne. (Truth ≈ 61–107 s/day by save.)
- 2.4 FIGURE — Measure — swing an invariable pendulum at stations of the
  player's choice; deliver gravity relative to Paris at each of at least five
  stations, three of them new (each ± σ ≤ 5 × 10⁻⁶, about a fifth of a
  typical local anomaly, each checked against that station's truth, anomaly
  included, so interpolating earlier results cannot pass), and the fractional excess of polar
  over equatorial gravity β ± σ ≤ 6 × 10⁻⁵ — Paris–Cayenne alone gives β to
  ≈ 8 × 10⁻⁵ and cannot supply the new stations; elevation (from the
  barometer) and local anomalies scatter the stations; cheap high-latitude
  stations are on mountains.
- 2.5 KATER — Measure — absolute g at the observatory, ± σ ≤ 2 × 10⁻⁵ g —
  reversible pendulum; Bessel's form
  `4π²/g = (T₁² + T₂²)/(2(h₁+h₂)) + (T₁² − T₂²)/(2(h₁−h₂))` makes h₁ − h₂
  forgiving when the periods are nearly equal and the arms clearly unequal
  (the supplied pendulum starts at h₁/h₂ ≈ 1.5; h₁ = h₂ is degenerate and the
  bench says so); periods by coincidences on the chronograph; arc and air
  corrections; stand flexure does not cancel (measure it statically, or with a
  second pendulum on the same stand: §2.8).

**Chapter III · The Sea (1735–1850)**
- 3.1 LONGITUDE — Build — longitude at landfall within 0.5° after six weeks,
  on five voyages, using the rate model the player supplies from shore trials
  — first the pendulum on the rocking table fails visibly; balance + hairspring
  + detent + bimetallic rim + gimbals; oven trials for the rate model. The
  middle-temperature parabola shows in oven trials; modelling it improves
  ERROR (≈ 0.35° → 0.1° on the tropics deck) but is not needed to pass.
- 3.2 FUSEE — Build — eight-day chronometer, rate variation over the run
  ≤ 1 s/day while the mainspring's torque falls 40 % — fusee profile,
  remontoire, or an isochronised spring (overcoil) with a going barrel; any
  sound method passes. Winding without maintaining power fails the
  "wound at noon" deck.
- 3.3 DRIFT — Diagnose — an iron ship's chronometer came back gaining a
  growing amount; logs of rate, temperature and heading — two faults: oil past
  τ_dry (secular, arc falling, worse in cold) and a magnetised balance spring
  after a storm (step on a known date, heading-correlated). Repairs on the
  menu include several that do nothing for this instrument.

**Chapter IV · The Vault (1890–1930)**
- 4.1 VACUUM — Standardize — master regulator, σ_y(1 d) ≤ 1 × 10⁻⁷,
  σ_y(10 d) ≤ 5 × 10⁻⁸ — open case: buoyancy (slows) and form drag (smaller
  arc, faster) both follow air density, and an arc exists where their
  pressure effects cancel; sealed tank: density constant, so pressure drops
  out except through the leak, whose rate is a cost trade; invar rod.
- 4.2 ★ SYMPATHY — Build — two regulators on one wall must keep the rates
  they are set to (differences 0.5, 2, 5 s/day) within 0.05 s/day — they lock
  in anti-phase; separate piers (dear), a heavy wall, or turning one clock so
  it swings at right angles to the wall's compliant direction (cheap).
- 4.3 FREE — Standardize — free pendulum in vacuum, impulsed every 30 s by a
  gravity arm released from a slave clock; the master's impulse completion
  signals back, and when the slave lags by more than the synchroniser window
  its pendulum is given a fixed extra nudge for one swing (hit), else not
  (miss); slips and lost impulses are possible; σ_y(1 d) ≤ 2 × 10⁻⁸, σ_y(30 d) ≤ 5 × 10⁻⁹,
  validated over a year, and certified annual systematic ≤ 2 ms — impulse
  placement (Airy again, now on a free pendulum), synchroniser gain, vault
  temperature coefficient measured by deliberate heating (the only way to pin
  an annual term: Allan deviations at 1 and 30 days cannot see a 25 ms annual
  wave).
- 4.4 IO — Measure — "An old claim says Io's eclipses run minutes early and
  late over the year. Confirm it with modern clocks or bury it." Time eclipses
  for 14 months with the observatory's certified time service; deliver the
  delay per Earth-orbit radius of Earth–Jupiter distance (seconds),
  ± σ ≤ 1 % — Io's period must be fitted jointly; the signal repeats on
  ≈ 399 days, so a clock with an annual error aliases into it unless certified; immersion vs
  emersion aperture bias is odd about opposition and harmless on balanced
  data, but the decks' weather leaves coverage unbalanced, so it must be
  fitted or paired; the gap near conjunction; the player must trust the clock
  enough to blame the sky.
  (Truth: a/c, 300–700 s per save.)
- 4.5 EARTH — Measure (finale) — the observatory's master clocks and the stars
  disagree by a yearly wave of a few tens of milliseconds. Deliver its
  amplitude (σ ≤ 2 ms) and phase (σ ≤ 0.1 rad); both must pass — at least two
  certified clocks in vaults with independent temperature histories (one
  vault's heater can be driven on any schedule), so environment-driven annual
  terms differ between clocks while the sky's is common; two years of nights
  at ≈ 8 ms each. The last credible instrument shows the Earth is the
  irregular clock (it always was: the wave has been in the sky model since
  1650, far below every earlier clock's noise).

Contracts unlock chapter by chapter; within a chapter, each needs the previous
non-★ contract delivered or requisitioned. ★ never gates.

### 5.4 Hidden truth per save (`world/truth.js`)

| quantity | real | per-save range | used by |
|---|---|---|---|
| flattening f | 1/298.3 | 1/500 – 1/200 | CAYENNE, FIGURE, KATER |
| g_e | 9.780 | ±0.5 % | KATER |
| δg_site | — | N(0, 3 × 10⁻⁵ g) per station | all g work |
| light-time a/c | 499 s | 300 – 700 s | IO |
| Earth rotation | seasonal ≈ 25 ms | annual 15–40 ms, any phase; semiannual; decade random walk | MERIDIAN … EARTH |
| material batches | nominal | ±5 % on α, e₁ | all builds |
| observer personal equation | — | 0.1–0.3 s | transit |

Ranges are set so the best guess available without the contract's own
observations — the world mean, or a prediction from every earlier
*revealed* result — passes on ≤ 10 % of seeds (§8.2). The game tells the player once, at the start, that this
world's constants are not quite ours.

### 5.5 Hints

Two or three memos per contract from the Guild's senior member, closed by
default, progressively stronger. The first restates what the failing deck
shows; the last names the idea in a sentence ("plot the residual against
Jupiter's distance"), never the phenomenon. Opening a memo is recorded on the
score card, no penalty.

### 5.6 No dead ends

Any contract may be *requisitioned*: marked skipped, the Guild reference
assembly or certificate issued to the library, the next contract opened. A
requisitioned Measure issues the Guild's own published value with the
Guild's σ (a noisy measurement, not the truth).

## 6. Scoring

| verb | COST | ERROR | third |
|---|---|---|---|
| Build | parts + labour (guineas) | max over decks of metric/limit | PARTS (count) |
| Measure | instruments + travel | σ / σ_spec | DAYS (contract start → delivery) |
| Diagnose | repairs | post-repair metric/limit | DAYS (bench + repair) |
| Standardize | instrument | max over τ of residual σ_y / spec | DAYS (rating period) |

The score card shows the three figures for the current delivery and each of
three save slots side by side, plus the Guild reference (`par`). Each figure
has a histogram, the **Guild register**: a distribution generated offline by
`scripts/guild.mjs` from the curriculum solutions and parameter-swept
mutations of them, labelled as simulated. No server. When a chapter closes,
each Measure's card adds z = (v − truth)/σ, and a calibration strip across
the player's Measure contracts shows whether their error bars are honest.

## 7. Declared simplifications

Stated in the Manual's appendix so the physicist knows the rules:

- Planar oscillators; no conical motion; no rod flexure (the stand's flexure
  is a lumped spring).
- Massless escape wheel; drop is dissipated work; no tooth-impact dynamics
  except the verge/recoil engagement loss k_e; train compliance neglected
  except the remontoire spring.
- Friction: Coulomb + viscous; Stribeck curves replaced by the oil-age law
  (§2.5).
- Air: density from ideal gas; added mass and drag coefficients by bob shape
  from a table; no humidity in air density (humidity acts only on wood).
- Thermal: one lumped temperature per part.
- Magnetism: one magnetisation scalar per steel part, dipole torque and
  stiffness term only.
- Earth and Jupiter on circular coplanar orbits; Io circular; cylindrical
  shadow; fade time from Io's diameter and orbital speed.
- Almanac apparent places of stars are exact (precession, nutation,
  aberration are absorbed into the almanac); no refraction at the meridian
  beyond a constant absorbed into a.
- The Sun: Keplerian orbit (Kepler's equation solved, fixed eccentricity,
  perihelion and obliquity), projected through the obliquity to right
  ascension; no perturbations. The noon mark sees exactly this Sun.
- Gravity to first order in f; free-air elevation term only.
- Earth rotation: annual + semiannual + random walk; no polar motion.

## 8. Verification

### 8.1 Physics unit tests (`node --test`)

- Integrator: simple pendulum period vs `4√(l/g) K(sin(A/2))` to 10⁻¹¹ at
  A = 1°, 5°, 40°; energy drift of the free pendulum over 10⁴ cycles;
  tolerance-halving convergence for every reference run.
- Airy: harmonic oscillator with a kick of size J at phase ψ_k: measured
  period shift equals `ΔT = J sin ψ_k · T / (2π I ω A)` (±1 %); symmetric
  finite symmetric impulse window → y converges to 0 as the impulse → 0
  (first order); linear drag → y equals the exact −(1 − √(1 − 1/(4Q²))) to
  10⁻¹³; beat offset alone changes y by O(impulse²) while lead changes it at
  first order with the predicted sign.
- Contact friction in the case frame never does positive work
  (τ_f θ̇_c ≤ 0) on a rocking case with θ̇ and θ̇_c of opposite sign.
- Thermal: iron-rod pendulum warmed 15 K loses 7.8 s/day ± 1 % (expanded
  geometry, recomputed inertia).
- Circular error vs series; hairspring κ₃ vs y = +3κ₃A²/(8κ).
- Gridiron null; bimetal null; middle-temperature parabola vs e₂.
- Buoyancy and added mass vs `y = −½ (ρ_a/ρ_bob)(1 + k_add)` for a point bob.
- Foliot: T ∝ √(I_f/Q_e) at fixed Θ, k_e (±10⁻⁹ over a decade of Q_e).
- Shooting vs brute Tier 0 run started on the orbit and continued until the
  per-cycle period changes by < 10⁻¹⁴: |Δy| < 10⁻¹¹. Multiplier λ and ∂T/∂v
  vs finite differences of brute runs.
- Response surface vs shooter at 200 random points plus points dense near
  regime boundaries (stall, arc limits, mode changes): |Δy| < 10⁻¹⁰, else the
  surface marks the region "shoot only".
- Tier 2 vs Tier 0 brute over a 2-day profile (temperature step, pressure
  front, winding, a 30 % drive step): accumulated |ΔC| < 20 μs (≈ 10⁻¹⁰ in
  y), including the Tier 0 hand-offs. Quadrature tested separately against
  closed-form integrals of the lag response (≤ 1 μs over the profile).
- Surface use at a compensation extremum: a balance at its middle-temperature
  turning point, then a 15 K ramp; calendar matches the shooter to 10⁻¹¹.
- FREE: vector map vs Tier 0 over 10⁴ impulse cycles; locking, hit/miss ratio
  vs gain, period-2 and period-3 hit patterns, and a forced slip all
  reproduced, with the calendar's phase matching Tier 0 to 20 μs.
- Synthetic Ch IV recovery: inject a 25 ms annual term in ΔΘ and a known
  vault-temperature annual term in one clock; the intended analysis recovers
  both amplitudes within 2σ on 95 % of seeds.
- Coupled pendulums: anti-phase locking for detuning inside the fitted tongue,
  drifting beats outside; χ = 90° for either clock → no coupling.
- Sealed tank: zero leak → constant ρ_tank and no buoyancy temperature term.
- Transits: simulate with known a, b, c, ΔC and level readings; the joint
  fit recovers ΔC − p, a, b, c within 2σ on 95 % of seeds; without level
  readings the fit reports the degeneracy.
- Equation of time vs an independent implementation (Meeus' low-precision
  Sun with the same orbital elements and no perturbations) to ±1 s; Io
  eclipse times vs an independent closed-form circular-orbit calculation
  (±0.1 s).
- Kater: inferred g error vs period error matches propagation; h₁ = h₂
  rejected.
- Determinism: same save seed → bit-identical logs.

### 8.2 Curriculum suite

For every contract, each listed solution must pass or fail as declared, and
`par` must equal the intended solution's figures. Additionally:

- **Build**: the naive design fails on the intended deck; the intended design
  passes with ERROR ≤ 0.7.
- **Measure**: a scripted **honest analyst** (the intended observation plan
  and fit) passes on ≥ 97 % of 200 seeds; the **naive analyst** (ignores the
  contract's confounder: temperature at CAYENNE, elevation at FIGURE, stand
  flexure at KATER, aperture bias on unbalanced coverage at IO, common vault
  temperature at EARTH) fails on ≥ 80 %; a **nominal-coefficient analyst**
  (corrects CAYENNE's temperature with the Manual's α) fails on ≥ 80 %; the
  **best prior guess** (world mean, plus every earlier log, estimate, Guild
  value and revealed truth the player could have by then, but no new
  observations) passes on ≤ 10 %. Every bot submits at the maximum allowed σ
  (σ_spec), the most forgiving claim, and FIGURE's station thresholds are
  tuned against the strongest prior predictor on the actual station
  catalogue. EARTH's honest analyst uses the stated
  level-reading plan, demonstrating the ≈ 10 ms nightly figure of §3. The honest analyst's σ claims are calibrated: |z| ≤ 1 on 60–76 % of
  seeds.
- **Disclosure**: acceptance, requisition, slot switching, redelivery and
  save import never expose a truth before its chapter closes; a delivery
  after disclosure is unranked.
- **Standardize**: intended certificate passes on ≥ 95 % of seeds; a
  certificate that omits the dominant term fails on ≥ 90 %; in Ch IV a
  certificate with an unmeasured vault-temperature coefficient fails its
  annual-systematic bound on ≥ 90 %.
- **Diagnose**: the shotgun repair (everything) passes with COST ≥ 2 × par;
  any single repair fails; the intended pair passes.
- **Chain**: running the campaign with Guild instruments end to end, every
  Measure truth lies inside the honest analyst's 3σ.

### 8.3 Performance budgets

On a mid-range laptop in one Worker: shooting one environment point ≤ 5 ms;
response surface ≤ 2 s per assembly; one simulated month of calendar with
nightly observations ≤ 100 ms *including* its shooter fallbacks (measured,
not assumed: the calendar logs fallback count and time); sea-state
characterisation ≤ 3 s per class; SYMPATHY Tier 0 run (two clocks, 2 h
simulated) ≤ 3 s. Tests assert these with a generous factor. The first engine
milestone is a benchmark of these numbers on PENDULUM, a balance chronometer
and a free pendulum; if they miss, the architecture is revised before UI
work.

## 9. Code layout

```
index.html
src/physics/ode.js          DOP853, dense output, event location
src/physics/materials.js    material table, batches
src/physics/oscillator.js   pendulum (compound, suspension, cheeks), balance, foliot
src/physics/escapement.js   verge, recoil, deadbeat, detent, remontoire, free-pendulum impulse
src/physics/train.js        ratios, oil, efficiency
src/physics/power.js        weight, mainspring, fusee profile, maintaining power
src/physics/assembly.js     movement JSON → state, RHS per mode, events, cost, parts count
src/physics/bench.js        Tier 0 runs, phase portrait, impulse diagram
src/physics/shoot.js        Tier 1 shooting, rate function, response surface
src/physics/coupled.js      two oscillators + support; ship-forced runs
src/physics/calendar.js     Tier 2 integration, noise, events
src/world/truth.js          per-save hidden constants
src/world/env.js            sites, climate, pressure, voyages, seas, ship fields
src/world/sky.js            Earth rotation, Sun and noon, stars, Jupiter and Io, light-time
src/instruments/*.js        transit, noon mark, chronograph, thermometer, barometer,
                            comparator, arc scale, refractor, ship log
src/analysis/*.js           expressions, WLS, Allan deviation, periodogram, CSV
src/contracts/cNN-*.js      contract definitions; index.js
src/ui/*.js                 screens, workbench, views (canvas), analysis bench, storage
src/worker.js               physics off the main thread
scripts/guild.mjs           offline Guild register histograms
test/*.test.js              unit tests + curriculum suite
```

Plain ES modules; physics, world, instruments and analysis have no DOM
dependency and run under node. Saves in localStorage (three slots per
contract, export/import as JSON); the save seed is part of the save. Small
WebAudio ticks from real Tier 0 tick events (off by default).

## 10. Vertical slice

First the engine benchmark of §8.3. Then build and playtest three contracts
before anything else:

1. **PENDULUM** (Build) — Tier 0 with verge and recoil anchor, compound
   pendulum, weight drive, oil; Tier 1 shooting; the bench, sweep and SCOPE
   (phase portrait only); decks: summer, winter, aged oil. TOWER is issued as
   requisitioned so the player starts with a working foliot clock to convert.
2. **MERIDIAN** (Standardize) — sky (Sun, 40 stars, Earth rotation),
   noon mark, transit with a/b/c, striding level, reversal; Tier 2 calendar
   with temperature; analysis bench; certificate check; STRIP earned.
3. **CAYENNE** (Measure) — gravity model and per-save truth, the Academy's
   supplied uncompensated clock (so GRIDIRON and DEADBEAT are not needed),
   voyage and second site, thermometer, heated room; the Measure delivery,
   rejection rule, z, and (as the slice's last contract) the chapter-close
   truth reveal; the honest/naive/prior-guess curriculum checks.

Slice acceptance tests include the model/real boundary (§2.9): no bench,
sweep or STRIP path returns a hidden quantity, and every reference the player
sees is an instrument with its error.

Together they exercise all three tiers, three of four verbs, both earned views
(the impulse diagram's bars can be stubbed), the library of certificates, and
the theme end to end: a clock good enough to see the Sun is irregular, then
good enough to see gravity is. Discovery quality can only be judged by a human
player; the slice is what the user is asked to try first, by both audiences.

## 11. Open risks

- **Rate precision and speed for Chapter IV.** EARTH needs the calendar's
  rate model accurate to ~10⁻¹⁰ and transients right after winding and
  temperature steps. The return-map transient model and the surface's
  regime handling are the least proven parts; the §8.3 benchmark and the
  synthetic annual-recovery test come first. Clock phase is accumulated with
  compensated summation; that guards float64, not the dynamics.
- **Statistics of certificates.** χ² bounds on overlapping Allan deviations
  over short records are fiddly; thresholds are calibrated by simulation
  against the honest certificate, not taken from a formula.
- **Measure fairness.** Wide per-save ranges (to defeat memory) vs a
  physicist's expectation of real constants; 3σ acceptance vs repeated
  submissions; chapter-close disclosure makes the reveal less immediate.
  Tuned by the curriculum bots (including the best-prior-guess bot), then by
  playtest.
- **The algebra-level player and the analysis bench.** Choosing regressors is
  the real skill of Measure contracts. If it is too bare, she stalls; if it
  suggests regressors, it hands over the discovery. The slice must test this
  with her.
- **Pacing.** IO only needs the MERIDIAN time service (5 s on 500 s); if
  Chapter IV drags it can move to the end of Chapter II (its historical
  place) without other changes.
- **Contract numbers are first estimates.** Every spec, σ_spec and truth range
  in §5 is provisional until the curriculum suite (§8.2) has run on it.
- **Escapement realism.** The massless-wheel piecewise model may not reproduce
  verge or recoil behaviour a horologist would recognise (e.g. tripping,
  setting). If playtest shows implausible stable regimes, add escape-wheel
  inertia as a state.
- **Coupled-clock runtime.** Huygens locking may need hours of simulated time
  at Tier 0; parameters are chosen so locking takes ≤ 2 h, and the calendar
  uses the fitted phase model beyond that.
