# Windows x64 object generation

Select `--target=x86_64-pc-windows-msvc` explicitly, including on a Windows host.
`bb` reads BB IR or textual LLVM IR and writes AMD64 COFF objects. The
optimizer, register allocator, instruction encoder and object writer run in
Blood. An external linker builds the PE executable or DLL. The main Blood
compiler's default build path is unchanged.

## Build the tools

The CLI packages live outside the root workspace. From the repository root
on a Linux host with Blood installed, use a temporary workspace for both tools.

```sh
stage=$(mktemp -d)
mkdir -p "$stage/tools"
cp -R std backend "$stage/"
cp -R tools/bb tools/bbtool "$stage/tools/"
printf '%s\n' 'Workspace { members: ["std", "backend/*", "tools/bb", "tools/bbtool"] }' > "$stage/workspace.blood"
cd "$stage"
blood build bb.main -o "$stage/bb"
blood build bbtool.main -o "$stage/bbtool"
```

To build the Windows tools from this workspace, configure the MSVC and Windows
SDK library paths for the host linker and add `--target x86_64-pc-windows-msvc`
to the two `blood build` commands, using `bb.exe` and `bbtool.exe` as outputs.

## Smoke test

Save the following as `win-demo.ll`.

```llvm
target triple = "x86_64-pc-windows-msvc"
define i32 @entry() {
entry:
  ret i32 42
}
```

Run these commands from an x64 Visual Studio developer PowerShell with
`bb.exe` in the current directory. The exit code should be 42.

```powershell
.\bb.exe compile win-demo.ll --target=x86_64-pc-windows-msvc -O2 -o win-demo.obj
link.exe /nologo /nodefaultlib /subsystem:console /entry:entry /out:win-demo.exe win-demo.obj
.\win-demo.exe
$LASTEXITCODE
```

The same object also works with `lld-link`. Use
`llvm-readobj --file-headers --unwind win-demo.obj` to inspect the machine
type and unwind records. This leaf needs no
unwind entry. A function with a fixed stack allocation does.

## Verify the Blood runtime

For an existing Blood build, `bbtool blood-bb` routes single IR compiles to
`bb`. It forwards the final link and other compiler work to `BB_REAL_CC`.
A cross-build needs a Clang driver with `lld-link` and the Windows SDK, UCRT
and MSVC library directories on `LIB`. Starting in the repository root with
the host binaries from the build above, run each verification package in
its own checkout directory outside the root workspace.

```sh
export BB_BIN="$stage/bb" BB_REAL_CC="$(command -v clang)"
export BB_CC_TARGET=x86_64-pc-windows-msvc BB_CC_OPT=O2
export BLOOD_BB_CACHE_DIR="$stage/cache"
cp -R tools/verify/windows-abi/exe tools/verify/windows-abi/dll "$stage/"
(cd "$stage/exe" && "$stage/bbtool" blood-bb build win_m1_exe.main --target "$BB_CC_TARGET" -o "$stage/win_m1_exe.exe")
(cd "$stage/dll" && "$stage/bbtool" blood-bb build win_m1_dll --cdylib --target "$BB_CC_TARGET" --emit-header "$stage/win_m1_dll.h" -o "$stage/win_m1_dll.dll")
```

[The native verification harness](../../tools/verify/windows-abi/run_proof_windows.ps1)
specifies the environment variables, binary I/O expectations and trap checks.
Use the generated header and import library with [its C driver](../../tools/verify/windows-abi/c_abi_driver.c).
Check for `WIN_M1_EXE_ALL_PASS`, `WIN_M1_DLL_ALL_PASS` and, after the driver's
`--trigger-ffi-trap`, `WIN_M1_FFI_TRAP_PASS`. The EXE's `--trigger-trap` is
expected to exit 101 and report a backtrace.

## Scope

- The x86-64-v3 baseline applies. The target accepts the MSVC triple, including
  Clang's version suffix, and driver aliases `x64-windows` and `x86_64-windows`.
  Windows ARM64 and MinGW are unsupported.
- [The ABI contract](CONTRACT.md) covers positional register slots, shadow
  space, stack arguments, varargs, nonvolatile saves and `sret`. Lower C
  aggregates and vector arguments to their ABI forms before importing IR.
  Interoperability across compilers uses the C convention.
- Object output supports static TLS, COMDATs, linker options, DLL exports
  and native `.pdata`/`.xdata` unwind records. Function imports can use import
  library thunks. Imported DLL data, CodeView/PDB emission, language-specific
  exception handlers and BigObj are outside this implementation.
- With `build-manifest --lto --whole-program`, keep custom process entry points
  and runtime hooks named only by linker flags in `@llvm.used`. The optimizer
  preserves DLL exports and callbacks referenced by address from other shards.
- Win64 uses the regular emitter at all optimization levels, including
  `-O0` or a request for `--tpde`. ELF unwind switches leave mandatory Windows
  unwind records intact. `bld` does not link PE images.
