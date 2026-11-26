# EMerge Nix Flake

Nix flake packaging the [EMerge](https://github.com/FennisRobert/EMerge) Python EM simulation
library (currently v3.0.10). Pardiso (MKL), SuperLU and SPARTA (x86_64/aarch64 Linux, macOS) work
out of the box; UMFPACK uses the custom SuiteSparse build this flake provides; CORVID (EMerge's iterative
solver) is installed by default; cuDSS is opt-in via `emerge.extras`. As upstream, EMerge picks
the solver itself (SPARTA for direct solves above ~10k unknowns, CORVID for iterative ones) unless
a script calls `model.set_solver(...)`. EMerge 3.x compiles its Rust kernels (`emr`) with maturin, so the
first build needs a Rust toolchain (pulled in automatically).

## Quick start — project template

```bash
nix flake init -t github:mayl/EMerge_Nix_Flake
nix run          # runs simulation.py
nix develop      # enter devshell with EMerge on $PATH
```

The template includes a working `simulation.py` (parallel-plate waveguide demo) and a
`flake.nix` wired up to this flake's module.

## What you get

After importing the module, every system in `perSystem` exposes:

| Output | Description |
|--------|-------------|
| `packages.emerge` | The EMerge Python package (wheel) |
| `packages.emerge-env` | Virtualenv with EMerge + all deps + the `emerge.extras` (default UMFPACK + CORVID) (+ `emerge.extraDeps`) |
| `packages.emerge-dev-env` | `emerge-env` + `emerge.devDeps`, from the same package set (the devshell's venv; the same derivation when `devDeps` is empty) |
| `packages.run-emerge-simulation` | Shell wrapper — runs a `.py` file inside the venv with all required env vars set (incl. Qt/PyQt5 for the viewer) |
| `packages.run-emerge-headless` | The same without Qt/PyQt5 (batch jobs, CI, cloud images): `emerge-env`, the OpenGL/X11 libs gmsh links, SuiteSparse, MKL |
| `devShells.default` | Shell with `emerge-dev-env`, uv, PyQt5, and correct `LD_LIBRARY_PATH` / Qt / MKL env vars; `EMERGE_ENV` = the `emerge-env` path |

## Using the module in your own flake

Add the flake as an input, import its module, then configure in `perSystem`:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-parts.url = "github:hercules-ci/flake-parts";
    emerge-flake = {
      url = "github:mayl/EMerge_Nix_Flake";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = inputs@{ flake-parts, ... }:
    flake-parts.lib.mkFlake { inherit inputs; } {
      imports = [ inputs.emerge-flake.flakeModules.default ];

      systems = [ "x86_64-linux" "aarch64-linux" "x86_64-darwin" "aarch64-darwin" ];

      perSystem = { self', pkgs, lib, ... }: {
        # Wire a default package to the simulation runner:
        packages.default = pkgs.writeShellScriptBin "run-simulation" ''
          exec ${lib.getExe self'.packages.run-emerge-simulation} ${./simulation.py} "$@"
        '';
      };
    };
}
```

## Running simulations

`packages.run-emerge-simulation` is a wrapper around the venv's Python interpreter with all
runtime environment variables pre-set (OpenGL, Qt, MKL). Pass your script as the first
argument:

```bash
# nix run style
nix run .#run-emerge-simulation -- my_sim.py

# or wire it as packages.default so that nix run works:
nix run -- my_sim.py
```

## Configuration options

All options live under `emerge.*` in `perSystem`.

### `emerge.extras` — EMerge optional extras

Selects EMerge's own optional-dependency groups (read from its `pyproject.toml`, so the
allowed values track the pinned version). Default `[ "umfpack" "corvid" ]`; setting the option
replaces the default, so keep `corvid` in your list if you want it.

| Extra | Adds |
|-------|------|
| `umfpack` | scikit-umfpack linked against this flake's SuiteSparse |
| `corvid` | CORVID iterative solver (lower memory than a direct solve) |
| `cudss` / `cudss12` | NVIDIA cuDSS GPU solver (Linux; needs the NVIDIA driver's `libcuda` at runtime) |
| `cad` | pygerber + emcad (Gerber / CAD import) |
| `dxf` | ezdxf (DXF import) |
| `spyder` | trame-pyvista, nest_asyncio2, ipywidgets (in-IDE plotting) |

```nix
emerge.extras = [ "umfpack" "corvid" "cad" ];
```

Solvers EMerge can use but whose packages are not in its lockfile — CHOLMOD (scikit-sparse),
MUMPS (`mumps_emerge`), RSLAB — can be added with `pythonOverlay` + `extraDeps`. AASDS is
installed automatically on macOS only.

### `emerge.environment` — environment variables

Exported in the devshell and by both `run-emerge-*` wrappers. Useful EMerge variables:
`EMERGE_STD_LOGLEVEL` / `EMERGE_FILE_LOGLEVEL` (`TRACE` … `CRITICAL`), `EMERGE_DISABLE_SPARTA`
(`1` to skip the SPARTA solver), `EMERGE_BASE_PATH`, and thread counts such as
`MKL_NUM_THREADS` / `OMP_NUM_THREADS` (EMerge only sets defaults for these).

```nix
emerge.environment = {
  EMERGE_STD_LOGLEVEL = "DEBUG";
  MKL_NUM_THREADS = "8";
};
```

### `emerge.extraDeps` — include more Python packages in the venv

EMerge's lockfile contains many packages that are not pulled into the venv by default. Use
`extraDeps` to include them:

```nix
perSystem = { ... }: {
  emerge.extraDeps = {
    "matplotlib" = [ ];          # no extras needed
    "scipy" = [ ];
    "some-package" = [ "extra" ]; # with an optional extra
  };
};
```

The keys must be package names that already appear in EMerge's `uv.lock`. This option only
selects packages from the existing locked set — it does not pull in packages from outside the
lockfile. To add entirely new packages, use `pythonOverlay` instead.

### `emerge.python` — choose the Python interpreter

By default the venv uses the first interpreter in `pkgs.pythonInterpreters` that satisfies
EMerge's `requires-python`. Override it when extra packages need a newer Python:

```nix
perSystem = { pkgs, ... }: {
  emerge.python = pkgs.python312;
};
```

The interpreter must still satisfy EMerge's `requires-python`.

### `emerge.pythonOverlay` — add new Python packages to the set

Use a [pyproject-nix](https://pyproject-nix.github.io/pyproject.nix/) overlay to inject
packages that are not in EMerge's lockfile at all. The overlay follows the standard
`final: prev: { ... }` pattern:

```nix
perSystem = { pkgs, ... }: {
  emerge.pythonOverlay = final: prev: {
    # A package defined in your repo:
    my-analysis-lib = final.callPackage ./my-analysis-lib.nix { };

    # A nixpkgs Python package not in the lockfile:
    h5py = prev.h5py.overrideAttrs (old: {
      buildInputs = (old.buildInputs or []) ++ [ pkgs.hdf5 ];
    });
  };
};
```

After adding a package via `pythonOverlay`, make it available in the venv by also listing it in
`emerge.extraDeps`:

```nix
emerge.extraDeps = {
  "my-analysis-lib" = [ ];
  "h5py" = [ ];
};
```

### `emerge.devDeps` — Python packages for the devshell only

Test and development tools (pytest, linters) that the runners shouldn't carry. They go into
`emerge-dev-env` = `emerge-env` + these, built from the same package set, so the two can't
drift; `emerge-env`, `run-emerge-simulation` and `run-emerge-headless` don't get them. The
devshell exports `EMERGE_ENV` (the `emerge-env` store path) so tools can name the runtime
environment their code was developed against.

```nix
emerge.devDeps = {
  "pytest" = [ ];
};
```

### `emerge.extraPackages` — add programs to the devshell

Adds arbitrary nixpkgs packages to `devShells.default`. This is for programs (CLI tools,
compilers, etc.), not Python libraries.

```nix
perSystem = { pkgs, ... }: {
  emerge.extraPackages = [ pkgs.ripgrep pkgs.gnuplot ];
};
```

### `emerge.suitesparse` — custom SuiteSparse build (advanced)

By default the module uses the SuiteSparse build from this flake. Override this only if you need
a different version or build configuration:

```nix
perSystem = { pkgs, ... }: {
  emerge.suitesparse = pkgs.callPackage ./my-suitesparse.nix { };
};
```

## Supported platforms

`x86_64-linux`, `aarch64-linux`, `x86_64-darwin`, `aarch64-darwin`. Linux is the primary
target; macOS builds are untested.
