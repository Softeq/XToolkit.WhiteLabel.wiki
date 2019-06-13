- WL Core has BootstrapperBase where declared IoC container and setup WL dependencies.

- WL platforms have Ios/DroidBoostrapper classes extended by BootstrapperBase where declared platform-specific dependencies.

Each application must use WL platform-specific bootstrappers for extending.

Playground project contains actual demo.