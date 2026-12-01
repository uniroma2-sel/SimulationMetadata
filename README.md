# Simulation Metadata Library

A SysML v2 library of metadata for annotating system models with the information
needed to generate and configure their simulation. The annotated model is the input of
the transformation that generates a [Sys-SL](https://github.com/uniroma2-sel/Sys-SL)
simulation, which can be executed either as a local simulation or as a set of HLA
federates.

The annotations do not change the semantics of the annotated elements: they add the
information that SysML v2 does not natively provide, i.e., the identification of the
systems to be simulated and their allocation to HLA federates, the redundancy of
components in standby, the probability distributions of the execution time of the
actions and of the failure and repair events of the parts, and the workload of the
system.

## Usage

Add `SimulationMetadata.sysml` to your SysML v2 workspace and import the library
package:

```sysml
private import SimulationMetadata::*;
```

## Metadata

| Metadata | Applied to | Purpose |
|---|---|---|
| `SimulationConfig` | verification or analysis case usage | Simulation settings: local or distributed mode, replications, duration, time unit, seed, RTI connection, output folder. |
| `SimulatedSystem` | part of the subject of the case, or a variant of one of its variation parts | Identifies a system to be simulated and how its tokens are generated (number of tokens, inter-arrival distribution). |
| `Federate` (specializes `SimulatedSystem`) | as `SimulatedSystem` | Simulated system executed as an HLA federate: federate name, lookahead, controller role, and whether its code has to be generated or the federate already exists. |
| `ActionPerformanceConfig` | action usage or action definition | Probability distribution of the service time of the action. |
| `PartReliabilityConfig` | part usage or part definition | Distributions of the time to failure and of the time to repair, token and queue policies on failure, switchover time of redundant parts. |
| `RedundantComponent` | part usage or part definition | The subparts are alternatives in hot or cold standby. An annotation on a usage takes precedence over one on its definition. |

Probability distributions are specified by name (`Deterministic`, `Exponential`,
`Normal`, `LogNormal`) and by a comma-separated list of `name=value` parameters,
expressed in the domain of the modeled random variable (e.g., `mean=420.0,std=130.0`
for a log-normal repair time, `mean=86400.0` for an exponential time to failure).

## Example

```sysml
private import SimulationMetadata::*;

metadata simCfg : SimulationConfig about vc1 {
    mode           = SimulationModeKind::DISTRIBUTED;
    federationName = "Fed1";
    simEngine      = "Sys-SL";
    replications   = 1;
    duration       = 3600.0;
    timeUnit       = TimeUnitKind::seconds;
    precision      = 2;
    seed           = 1237651428;
    rtiHostName    = "localhost";
    rtiPortNumber  = 8989;
    outputFolder   = "results";
}
metadata fedA : Federate about SubsystemA {
    numberOfTokens     = 1000;
    interarrivalPDF    = "Deterministic";
    interarrivalParams = "value=120";
    federateName       = "A";
    lookahead          = 0.1;
    isController       = true;
    generateCode       = true;
}
metadata acquireCfg : ActionPerformanceConfig about SubsystemA::flowA::acquire {
    serviceTimePDF    = "Normal";
    serviceTimeParams = "mu=2.0,sigma=0.3";
}
metadata sensorCfg : PartReliabilityConfig about Sensor {
    mttfPDF        = "Exponential";
    mttfParams     = "mean=86400.0";
    mttrPDF        = "LogNormal";
    mttrParams     = "mean=420.0,std=130.0";
    tokenOnFailure = TokenPolicy::RESTART;
    queueOnFailure = QueuePolicy::KEEP;
}
```

A complete case study (the SkyWatch drone surveillance system) is available in the
`src/test/models` folder of the [Sys-SL repository](https://github.com/uniroma2-sel/Sys-SL).

## License

MIT License. See [LICENSE](LICENSE).
