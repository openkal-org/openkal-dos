# openkal-dos

An implementation of [openkal](https://github.com/openkal-org/openkal) on DOS, through a DPMI host.

**Technical experiment only.** It exists to test that openkal's interfaces, its C library and its
C++ run-time reach a system as distant as DOS. It carries no stability guarantee and no support;
its interfaces, its hand-over and its stub may change in any release.

A program names the target and nothing else: the row `i686-dos-musl`, its conventions, its seal
and its runner are [openkal-platform](https://github.com/openkal-org/openkal-platform)'s, with
openkal-musl and openkal-llvm-runtime above this implementation, so a DOS program is C++23 with
`import std`.

```toml
[target.i686-dos-musl]
platform = "openkal-platform@0.33.0"
runner   = { enabled = true }   # the platform states the machine runner off until a project enables it
```

```sh
mcpp build --target i686-dos-musl      # hello.exe: the stub and an ELF32 i386 executable
mcpp run   --target i686-dos-musl      # run by dirun under DOSBox Staging, with CWSDPMI beside it
```

| | |
|---|---|
| Release | 0.4.0, for openkal 0.27 (`openkal-dos-tools` 0.3.0: `okdos seal`, `okdos check`) |
| The program | a 16-bit MZ stub that finds or starts a 32-bit DPMI host, then an ELF32 i386 executable linked at its address |
| Example | `examples/hello` sorts its arguments, throws and catches an exception across a frame, reads `PATH` and returns 7 |

## Documentation

- [Design notes](docs/design.md): the program and its stub, the stack, the hand-over record, the
  two arrangements, and what a program receives.
- [Changes](docs/changes.md): what each release added or changed.

## License

Apache-2.0.
