<p align="center">
  <img src="https://raw.githubusercontent.com/MechanicsDSL/mechanicsdsl/main/docs/images/logo.png" alt="MechanicsDSL logo" width="360">
</p>

<h1 align="center">mechanicsdsl-unity</h1>

<p align="center"><em>From a Lagrangian to physics components for Unity, Unreal Engine, Godot and .NET.</em></p>

<p align="center">
  <a href="https://pypi.org/project/mechanicsdsl-unity/"><img src="https://img.shields.io/pypi/v/mechanicsdsl-unity" alt="PyPI version"></a>
  <a href="https://github.com/MechanicsDSL/mechanicsdsl-unity/actions/workflows/ci.yml"><img src="https://github.com/MechanicsDSL/mechanicsdsl-unity/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <img src="https://img.shields.io/badge/Unity-2021.3%2B-black" alt="Unity 2021.3 or later">
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License"></a>
  <a href="https://doi.org/10.5281/zenodo.17771023"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.17771023.svg" alt="DOI"></a>
</p>

Write a physical system in [MechanicsDSL](https://github.com/MechanicsDSL/mechanicsdsl),
and `mechanicsdsl-unity` derives its equations of motion and writes a component for your
game engine. The component integrates those equations itself, instead of using the
engine's rigid-body physics, and reports its own energy drift.

The repository holds two things: a **code generator** for four engines, and a **Unity
package** of ready-made pendulum components.

## The generator

```bash
pip install mechanicsdsl-unity
```

Save this as `spring_mass.msl`:

```latex
\system{spring_mass}
\defvar{x}{Position}{m}
\parameter{m}{1.0}{kg}
\parameter{k}{10.0}{N/m}
\lagrangian{0.5*m*\dot{x}^2 - 0.5*k*x^2}
\initial{x=0.5, x_dot=0.0}
```

```bash
mechanicsdsl-unity generate spring_mass.msl --target unity  -o Assets/Generated/
mechanicsdsl-unity generate double_pendulum --target unreal -o Source/MyGame/
mechanicsdsl-unity generate double_pendulum --target godot  -o scripts/
mechanicsdsl-unity generate double_pendulum --target csharp -o lib/
```

| Target | Output | What you get |
|--------|--------|--------------|
| `unity` | `<Name>Component.cs` | `MonoBehaviour` with Inspector parameters, sub-steps, pause, `GetState`/`SetState`, live energy and drift, and an `OnStateUpdate` event |
| `unreal` | `<Name>Dynamics.h`, `<Name>Component.h/.cpp` | Unreal Engine 5 `UActorComponent`, usable from Blueprints, over plain C++17 dynamics |
| `godot` | `<name>_dynamics.gd` | Godot 4 `Node` in GDScript with `@export` parameters and a `state_updated` signal |
| `csharp` | `<Name>Dynamics.cs` | A .NET class with no engine dependency, for Godot C#, MonoGame, Stride or a server |

`generate --all-presets` writes every built-in system; `targets`, `presets` and `inspect`
list the targets, the systems and one system's equations.

## The Unity package

Clone it into your project's `Packages/` folder:

```bash
cd MyUnityProject/Packages
git clone https://github.com/MechanicsDSL/mechanicsdsl-unity.git com.mechanicsdsl.unity
```

Installing through **Add package from git URL** does not work yet. Unity ignores files
that lack `.meta` files in packages installed that way, and this repository does not
include them.

Then add **MechanicsDSL → Classical → Pendulum** to a GameObject, drag a sphere onto
**Bob Transform** and press Play.

| Component | Purpose |
|-----------|---------|
| `PendulumComponent` | Pendulum |
| `DoublePendulumComponent` | Double pendulum |
| `CoupledPendulumsComponent` | Two pendulums joined by a spring |
| `ConservationMonitor` | On-screen energy drift |
| `PhaseSpaceTrail` | Draws angle against angular velocity as a trail |
| `MechanicsDSLMath` | RK4, symplectic Euler and angle helpers |

The two pendulum components have custom Inspectors with a live readout and a Reset
button. In-editor tests are in `Tests/Runtime`; run them from
**Window → General → Test Runner → PlayMode**.

## What is checked

- The .NET class is compiled with warnings as errors, run for 1,000 steps and compared
  with a Python reference to 1e-12, where a C# compiler is available.
- The Unity and Unreal components are compiled against small stand-ins for each engine's
  API, and the Unreal one is run to check its energy drift.
- GDScript expressions are evaluated against SymPy.
- **None of the automated tests runs inside a real editor.** Try generated code in your
  own engine version before relying on it.

## Documentation

[Getting started](docs/getting_started.md) ·
[Component reference](docs/components_reference.md) ·
[Adding systems](docs/adding_systems.md)

## Requirements

Python 3.9 or later; tested on 3.10 to 3.13. Use `mechanicsdsl-core` 2.2.1 or
later: earlier versions simulate a coordinate declared as `Length` wrongly while
reporting success.

## Citing

> Parsons, N. *MechanicsDSL: A Domain-Specific Language and compiler for physical
> systems*. Zenodo. [doi:10.5281/zenodo.17771023](https://doi.org/10.5281/zenodo.17771023)

Metadata for this repository is in [CITATION.cff](CITATION.cff).

## Contributing

Reports from inside the real editors are especially welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT; see [LICENSE](LICENSE).
