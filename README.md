# LiteBox

> A security-focused library OS

> [!NOTE]  
> This project is currently actively evolving and improving. While we are
> working toward a stable release, some APIs and interfaces may change as the
> design continues to mature. You are welcome to explore and experiment, but if
> you need long-term stability, it may be best to wait for a stable release, or
> be prepared to adapt to updates along the way.

This workspace runs x86-64 Linux ELF programs on x86-64 Windows. It combines the Linux ABI shim (north), the Windows userland platform (south), and the LiteBox library OS.

## Build and run

On x86-64 Windows, build both the runner and the ELF syscall rewriter:

```powershell
cargo build --locked --release -p litebox_runner_linux_on_windows_userland -p litebox_syscall_rewriter
```

Prepare a guest root directory with your executable and, for dynamic binaries, its ELF interpreter and shared libraries at their expected guest paths. Rewrite the ELF files with `litebox_syscall_rewriter` before archiving them. For example, for a statically linked executable:

```powershell
New-Item -ItemType Directory -Force rootfs/bin
./target/release/litebox_syscall_rewriter.exe ./hello -o ./rootfs/bin/hello
tar -cf rootfs.tar -C rootfs .
./target/release/litebox_runner_linux_on_windows_userland.exe --initial-files rootfs.tar /bin/hello
```

## Tests

Run the Windows loader integration tests using the bundled ELF fixtures:

```powershell
cargo test --locked -p litebox_runner_linux_on_windows_userland --test loader
```

The separate `run` integration suite uses a WSL Linux distribution for its guest files.

The 9P tests require `diod`, and the syscall rewriter snapshot test requires GNU `objdump`.
They are ignored by default. With the relevant tool on `PATH`, opt in to the corresponding suite:

```text
cargo test --locked -p litebox --lib fs::nine_p::tests -- --ignored
cargo test --locked -p litebox_syscall_rewriter --test snapshot_tests -- --ignored
```

## Contributing

See the following files for details:

- [CONTRIBUTING.md](./CONTRIBUTING.md)
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
- [SECURITY.md](./SECURITY.md)
- [SUPPORT.md](./SUPPORT.md)

## License

MIT License.  See [./LICENSE](./LICENSE) for details.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft 
trademarks or logos is subject to and must follow 
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.
Any use of third-party trademarks or logos are subject to those third-party's policies.
