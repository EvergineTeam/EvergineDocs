# Queries and State

---

The `MujocoPhysicsManager` answers questions about the simulation without changing it: what a ray hits, what is touching what, how a point of a robot moves with its joints. It also saves and restores the complete simulation state, which makes the simulation reproducible.

All queries read the state of the last step. Call them from `PhysicsStepCompleted`, or from anywhere once the frame's steps have run.

## Ray Casts

```csharp
if (physics.RayCast(origin, Vector3.Down, 5f, out MRayHit hit, ignore: robotBase))
{
    float clearance = hit.Distance;
    MCollider surface = hit.Collider;   // null when the geom belongs to an MRobot
}
```

| MRayHit | Description |
| --- | --- |
| **Collider** | The collider hit, or null for a geom of an `MRobot`. |
| **GeomId** | The geom hit, in the compiled model. |
| **Point**, **Normal** | The world point hit and the surface normal there. |
| **Distance** | The distance from the origin of the ray. |

The direction does not need to be normalized. `ignore` names a body the ray passes through, usually the one casting it. For a sensor that a controller reads every step, a [`Rangefinder` sensor](sensors.md) does the same inside the step.

## Contacts

| Method | Description |
| --- | --- |
| **GetContacts(list)** | Fills a list with every contact of the last step. |
| **AreInContact(first, second)** | Whether two colliders touched in the last step. |
| **GetContactForce(collider)** | The total normal force a collider received in the last step, in newtons. |
| **FindCollider(geomId)** | The collider a geom of the compiled model comes from. |

```csharp
private readonly List<MContact> contacts = new List<MContact>();

private void OnStepCompleted(object sender, float timestep)
{
    physics.GetContacts(this.contacts);   // reuses the list: no allocation per step
    foreach (MContact contact in this.contacts)
    {
        if (contact.NormalForce > 50f)
        {
            Trace.WriteLine($"{contact.First?.Owner.Name} hit {contact.Second?.Owner.Name} at {contact.Position}");
        }
    }
}
```

| MContact | Description |
| --- | --- |
| **First**, **Second** | The colliders, or null for geoms of an `MRobot`. |
| **FirstGeomId**, **SecondGeomId** | The geoms in the compiled model. |
| **Position** | The world position of the contact. |
| **Normal** | The contact normal, from the first geom to the second. |
| **Distance** | The signed distance between the geoms; negative is penetration. |
| **NormalForce** | The normal force the contact transmits, in newtons. |

## Jacobians

A **Jacobian** maps the joint velocities of the whole model to the velocity of one point. It is the building block of inverse kinematics, operational space control and contact force estimation.

| Method | Description |
| --- | --- |
| **GetSiteJacobian(site, translation, rotation)** | The 3 × `DofCount` translational and rotational Jacobians of an [`MSite`](sensors.md#msite), row major. Pass null for the one you do not need. |
| **GetBodyJacobian(body, translation, rotation)** | The same for the origin of a body. |

The arm of the [pick and place sample](samples.md) moves its suction cup with **resolved rate control**: every step it asks for the Jacobian of the cup's site and solves for the joint velocities that shrink the error between the cup and its target, damped so it stays well behaved near singular poses.

```csharp
double[] jacp = new double[3 * physics.DofCount];
double[] jacr = new double[3 * physics.DofCount];

physics.PhysicsStepStarting += (sender, timestep) =>
{
    physics.GetSiteJacobian(tcp, jacp, jacr);
    Vector3 error = target - tcp.WorldPosition;

    // Damped least squares: dq = Jᵀ (J Jᵀ + λ² I)⁻¹ e, restricted to the arm's own joints,
    // whose columns start at each joint's VelocityAddress.
    // ...
    for (int i = 0; i < joints.Length; i++)
    {
        servos[i].Control += (float)(dq[i] * timestep);
    }
};
```

> [!NOTE]
> The Jacobian has one column per degree of freedom of the **whole** model, objects included. A joint's column is its `VelocityAddress`, which can change when the model is compiled again, so look it up in `ModelCompiled` or on every step rather than once.

## Saving and Restoring the State

`GetState` copies the complete integration state, time, positions, velocities, actuator activations, controls, applied forces, mocap poses, constraint states and the solver's warm start, into an array. `SetState` puts it back. Restoring a state and stepping replays the simulation **bit for bit**, which is what episode resets, rollouts, and comparing two controllers from the same starting point need.

```csharp
double[] snapshot = new double[physics.GetStateSize()];
physics.GetState(snapshot);

// ...try something...
physics.Step(500);

physics.SetState(snapshot);   // back exactly to where it was
```

The size of the state depends on the model, so a state saved before a recompilation is not valid after it. `ResetSimulation` returns to the state the model was compiled in.
