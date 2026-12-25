\# OpenRails Enhanced



\*\*Bringing more realistic nighttime environments to Open Rails.\*\*



!\[Base](https://img.shields.io/badge/Open%20Rails-1.5.1-orange)

!\[Platform](https://img.shields.io/badge/Platform-Windows-blue)

!\[License](https://img.shields.io/badge/License-GPL--3.0-green)

!\[Status](https://img.shields.io/badge/Status-Experimental-yellow)



\## Overview



OpenRails Enhanced is an unofficial, open-source fork of Open Rails 1.5.1 focused on improving nighttime rendering, station lighting and environmental realism while maintaining efficient rendering performance.



The project introduces an independent dynamic station lighting system that allows stationary light sources to illuminate surrounding scenery without relying on locomotive headlights.



\## Key Features



\- Independent dynamic station lighting.

\- Support for up to 50 active stationary light sources.

\- Light detection range of up to 1,200 metres.

\- Individual light radius of 30 metres.

\- Spatial grouping of light sources.

\- Balanced illumination with overlap intensity control.

\- Automatic nighttime lighting activation.

\- Improved day/night texture transitions.

\- Compatibility with existing locomotive headlights.

\- Route-specific lighting configuration through CSV files.



\## Technical Architecture



The lighting system integrates directly with the existing Open Rails rendering engine using C# and HLSL.



| Component | Responsibility |

|---|---|

| Materials.cs | Station light loading, selection and management |

| Shaders.cs | Communication between the rendering engine and shader |

| SceneryShader.fx | Dynamic illumination and intensity control |

| Scenery.cs | Day/night texture loading improvements |

| StationLights.csv | Route-specific stationary light definitions |



\## Performance



The project is designed with performance-conscious rendering in mind, including spatial light grouping, distance-based selection and daytime lighting bypass.



Initial testing has been conducted on Intel Iris Xe integrated graphics. Performance may vary depending on hardware, route complexity, scenery density and simulator settings.



\## Compatibility



\- Base simulator: Open Rails 1.5.1

\- Operating system: Windows

\- Graphics: Compatible Shader Model 4.0 hardware and runtime

\- Route configuration: StationLights.csv



This is an experimental development version. Universal route compatibility and reproducible release builds are still being validated.



\## Installation and Developer Guide



For complete instructions, refer to the \[Build and Installation Guide](BUILD.md).



The guide includes:



\- Repository cloning and updating.

\- Build prerequisites and dependency configuration.

\- Source code compilation.

\- Manual installation and restoration.

\- Station lighting configuration.

\- Troubleshooting and known limitations.



\## Project Status



Active development has been discontinued in favor of newer Open Rails versions.



This repository remains available as an experimental proof of concept for educational purposes and independent community development.



Source compilation has been successfully verified in the original development environment. No precompiled binary release or automated installer is provided.



Developers are welcome to fork, modify and extend this project under the applicable license.



\## Contributing



Contributions, bug reports, performance feedback and technical suggestions are welcome.



When reporting an issue, please include your hardware specifications, route name, simulator settings and relevant log files.



\## Acknowledgements



OpenRails Enhanced is based on the original Open Rails project.



Full credit goes to the Open Rails developers, contributors and community for developing and maintaining the original simulator.



\- Original project: https://github.com/openrails/openrails

\- Official website: https://openrails.org

\- Upstream version: Open Rails 1.5.1

\- Upstream base commit: 611b019



OpenRails Enhanced is an independent community project and is not an official Open Rails release.



\## License



This project retains the GNU General Public License v3 of the upstream Open Rails project. Original copyright notices and applicable third-party licenses are preserved.



See the LICENSE file for details.



Third-party routes, rolling stock, scenery models and textures are not included as part of this project.

