- WL Core has BootstrapperBase where declared DI container and setup WL dependencies.
- WL platforms have Ios/DroidBoostrapperBase classes extended by BootstrapperBase where declared platform-specific dependencies.

Each application must use WL platform-specific bootstrappers for extending.

Playground project contains an actual demo.