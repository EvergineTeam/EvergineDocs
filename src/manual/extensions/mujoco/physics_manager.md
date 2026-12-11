# Physics Manager

---

The `MujocoPhysicsManager` is the MuJoCo world of a scene. It holds the simulation options, turns the M components into a compiled model, steps it every frame, and answers the [queries](queries.md). Register it with `UseMujocoPhysics` (see [Getting Started](getting_started.md#switching-a-scene-to-mujoco)).

Every option below is a field of MuJoCo's `mjOption`, under the name it has in the [MuJoCo documentation](https://mujoco.readthedocs.io/en/stable/XMLreference.html#option). All of them can be changed while the scene runs and take effect on the next step, without compiling the model again.

## Simulation Settings

| Property | Default | Description |
| --- | --- | --- |
| **Timestep** | 0.002 | The duration of one step, in seconds. MuJoCo models usually run at 1 or 2 ms: contacts get stiffer and more accurate with a smaller step. |
| **Gravity** | 0,-9.81,0 | The gravity of the world, Y-up like the rest of Evergine. |
| **Integrator** | `ImplicitFast` | `Euler`, `RungeKutta4`, `Implicit`, `ImplicitFast` or `Discrete`. `ImplicitFast` is the one MuJoCo recommends for robots with stiff servos and joint damping, which is why it is the default here rather than MuJoCo's `Euler`. |
| **TimeScale** | 1 | Multiplies the frame time. `0.5` is slow motion, `0` freezes the simulation. |
| **MaxStepsPerFrame** | 100 | The most steps one frame may run. When a frame takes longer, the extra time is dropped instead of simulated later, so a hitch does not snowball. |
| **IsSimulationEnabled** | true | Pauses the automatic stepping. Manual `Step` calls still work. |

## Solver Settings

| Property | Default | Description |
| --- | --- | --- |
| **Solver** | `Newton` | `PGS`, `CG` or `Newton`, the algorithm that solves contact, limit, equality and friction forces. |
| **Iterations** | 100 | The most iterations of the solver per step. Newton usually converges in a handful. |
| **LineSearchIterations** | 50 | The most line search iterations of the CG and Newton solvers. |
| **Tolerance** | 1e-8 | The solver stops once its improvement falls below this. |
| **NoSlipIterations** | 0 | Iterations of the no-slip solver that runs after the main one and removes the residual slip of soft contacts. A few of them stop a grasped object from creeping out of the fingers. |
| **FrictionCone** | `Elliptic` | `Pyramidal` or `Elliptic`. The elliptic cone is the accurate one, and the one grasping needs. |
| **ImpedanceRatio** | 1 | The ratio of frictional to normal contact impedance. Above 1, friction is harder than penetration, which reduces slip in grasps with the elliptic cone. |

## Contact Settings

| Property | Default | Description |
| --- | --- | --- |
| **ContactsEnabled** | true | Turns every contact off, which leaves joints, limits and constraints. Useful to watch a mechanism move through itself. |
| **MultiContactEnabled** | true | Convex shapes generate several contacts per pair instead of one, so a box rests flat instead of rocking on a single point. |
| **SpeculativeContactsEnabled** | false | Creates contacts before the shapes touch, from their velocities, so fast thin objects do not tunnel through each other (MuJoCo 4). |
| **FrictionMixing** | `Maximum` | How the friction of two colliders with the same priority combines: `Maximum`, `Geometric` or `Minimum` (MuJoCo 4.1). |
| **SolverMixing** | `Average` | How the stiffness and damping of two colliders combine: `Average`, or `Series`, which lets the softer surface dominate like two springs in series (MuJoCo 4.1). |

## Other Settings

| Property | Default | Description |
| --- | --- | --- |
| **GravityEnabled** | true | Turns gravity off without changing `Gravity`. |
| **LimitsEnabled** | true | Turns joint limits off. |
| **WarmStartEnabled** | true | Starts the solver from the solution of the previous step. |
| **SleepEnabled** | false | Island sleeping (MuJoCo 4): groups of bodies at rest stop being simulated until something touches them. Worth it in scenes with many objects lying around. |
| **EnergyEnabled** | false | Computes `KineticEnergy` and `PotentialEnergy` every step. |
| **MediumDensity** | 0 | The density of the medium, for the drag and lift MuJoCo computes from the shape of every body. Air is about 1.2. |
| **MediumViscosity** | 0 | The viscosity of the medium. |
| **Wind** | 0,0,0 | The velocity of the medium. |

## The Frame Loop

![What the manager does every frame](images/mujoco_frame_loop.png)

The simulation runs at its own fixed rate. Each frame the manager adds the frame time to an accumulator and runs one `mj_step` for every whole `Timestep` in it, so at 2 ms steps and 60 fps, a frame runs about eight steps. Code that controls a robot belongs in `PhysicsStepStarting`, which fires before each of those steps, and not in a behavior's `Update`, which fires once per frame.

| Event | When | Typical use |
| --- | --- | --- |
| **PhysicsStepStarting** | Before every step, with the step duration. Positions, velocities and sensors describe the state the step starts from. | Read the state, write actuator controls, apply forces. |
| **PhysicsStepCompleted** | After every step, with the step duration. | Read sensors and contacts, record a trajectory. |
| **SimulationUpdated** | Once per frame, after the poses were written to the transforms. | Cameras that follow a robot, on-screen readouts. |
| **ModelCompiled** | After every compilation, once the state was carried over. | Look up model ids, set a starting pose. |

```csharp
public class Balancer : Behavior
{
    [BindComponent]
    private MActuator wheel = null;

    [BindComponent]
    private MSensor tilt = null;

    protected override void OnActivated()
    {
        base.OnActivated();
        this.wheel.Manager.PhysicsStepStarting += this.OnStep;
    }

    protected override void OnDeactivated()
    {
        this.wheel.Manager.PhysicsStepStarting -= this.OnStep;
        base.OnDeactivated();
    }

    // Runs at the physics rate, every Timestep seconds, whatever the frame rate is.
    private void OnStep(object sender, float timestep)
    {
        this.wheel.Control = 40f * this.tilt.Value;
    }

    protected override void Update(TimeSpan gameTime)
    {
    }
}
```

## Stepping by Hand

A training loop, a test or a tool may want the simulation to advance on its own schedule rather than with the frame time.

```csharp
physics.IsSimulationEnabled = false;   // The frame loop no longer steps...

physics.Step(10);                      // ...and this runs exactly ten steps, then writes the poses once.
physics.ResetSimulation();             // Back to the state the model was compiled in.
```

`FlushPending` compiles the model right away if a component changed, instead of waiting for the next frame, which a test needs before it reads `NativeModel`. `InvalidateModel` forces a recompilation before the next step.

## Model Information

| Property | Description |
| --- | --- |
| **HasModel** | Whether there is a compiled model. |
| **CompileError** | The MuJoCo error of the last compilation, or an empty string. |
| **ModelVersion** | How many times the model has been compiled. |
| **Time** | The simulated time, in seconds. |
| **DofCount** | The degrees of freedom of the model: 6 per free body, 1 per hinge or slider, 3 per ball joint. |
| **ActuatorCount** | The number of actuators. |
| **ContactCount** | The number of contacts the last step found. |
| **KineticEnergy**, **PotentialEnergy** | The energy of the system, in joules, when `EnergyEnabled` is set. |
| **GetNativeVersion()** | The version of the native MuJoCo library, such as `4.1.0`. |

> [!IMPORTANT]
> A model is compiled when a component is added, removed or changed, which takes from a fraction of a millisecond to a few milliseconds depending on its size. Change components when the scene is built or when something really changes, not every frame: to move things every step, write a joint position, an actuator control or a kinematic body's transform, none of which recompiles anything.
