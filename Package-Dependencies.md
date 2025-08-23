# Package Dependencies

| <br>Depends On                  | <br>GUI | <br>Engine | Dependent<br>Engine Api | Package<br>Agent Core | <br>Extensibility | <br>Agents
--------------------------------- | :-----: | :--------: | :---------------------: | :-------------------: | :---: | :---: |
**TestCentric.Engine**            |    X    |            |                         |                       |
**TestCentric.Engine.Api**        |    X    |     X      |                         |         X             |       |   X   |
**TestCentric.Agent.Core**        |         |            |                         |                       |       |   X   |
**TestCentric.Extensibility**     |    X    |     X      |                         |         X             |       |   X   |
**TestCentric.Extensibility.Api** |         |            |          X              |                       |
**TestCentric.Metadata**          |         |     X      |                         |         X             |   X   |   X   |
**TestCentric.InternalTrace**     |    X    |     X      |          X              |         X             |   X   |   X   |

## Notes

1. Agent Dependencies in the table reflect the dependencies used by our own agents. It's possible to write 3rd party agents that depend solely on the two API packages.

2. Our agents consist of  two different assemblies: a launcher and the agent itself. The dependencies shown are for the engine. The launcher depends only on **TestCentric.Engine.Api**.