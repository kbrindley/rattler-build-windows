.. code-block::

   > conda create --name rattler-build-windows --channel conda-forge rattler-build
   > conda activate rattler-build-windows
   (rattler-build-windows) > rattler-build build --recipe recipe --channel conda-forge

    ╭─ Finding outputs from recipe
    │ ⚠ warning invalid url for `GitSource` `..`: relative URL without a base
    │ ⚠ warning attempting to parse as path
    │ ⚠ warning invalid url for `GitSource` `..`: relative URL without a base
    │ ⚠ warning attempting to parse as path
    │ Found 1 variants
    │
    │ Build variant: hello-world-1.0.0-h9490d1a_0
    │
    │ ╭─────────────────┬──────────╮
    │ │ Variant         ┆ Version  │
    │ ╞═════════════════╪══════════╡
    │ │ target_platform ┆ "win-64" │
    │ ╰─────────────────┴──────────╯
    │
    ╰─────────────────── (took 0 seconds)

    ╭─ Running build for recipe: hello-world-1.0.0-h9490d1a_0
    │
    │ ╭─ Fetching source code
    │ │ Fetching source from git repo: ".."
   Cloning into 'C:\Users\roppenheimer\rattler-build-windows\output\src_cache\rattler-build-windows'...
   remote: Enumerating objects: 25, done.
   remote: Counting objects: 100% (25/25), done.
   remote: Compressing objects: 100% (16/16), done.
   Receiving objects: 100% (25/25), done.
   Resolving deltas: 100% (4/4), done.
   remote: Total 25 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
   Downloading rattler-build-paxton.svg (26 KB)
   Error downloading object: rattler-build-paxton.svg (d1e708e): Smudge error: Error downloading rattler-build-paxton.svg
   (d1e708e898be4a056d25c661229300480771286c0ebffd7a29ddc3a71eb5b2a5): batch request: missing protocol: "<unknown>"

   Errors logged to
   'C:\Users\roppenheimer\rattler-build-windows\output\src_cache\rattler-build-windows\.git\lfs\logs\20260108T094515.6950407.log'.
   Use `git lfs logs last` to view the log.
   error: external filter 'git-lfs filter-process' failed
   fatal: rattler-build-paxton.svg: smudge filter lfs failed
   warning: Clone succeeded, but checkout failed.
   You can inspect what was checked out with 'git status'
   and retry with 'git restore --source=HEAD :/'

    │ │ × error Command failed: "C:\\Program Files\\Git\\cmd\\git.exe" "clone" "--progress" "--recursive"
   "file://C:\\Users\\roppenheimer\\rattler-build-windows/.git"
   "C:\\Users\\roppenheimer\\rattler-build-windows\\output\\src_cache\\rattler-build-windows"
    │ │ × error Command output:
    │ │ × error Command stderr:
    │ │
    │ ╰─────────────────── (took 2 seconds)
    │
    ╰─────────────────── (took 2 seconds)
   Error:   × Failed to run git command: failed to run command: "C:\\Program Files\\Git\\cmd\\git.exe" "clone" "--progress"
   "--recursive" "file://C:\\Users\\roppenheimer\\rattler-build-windows/.git"
   "C:\\Users\\roppenheimer\\rattler-build-windows\\output\
     │ \src_cache\\rattler-build-windows"

.. code-block::

   (rattler-build-windows) PS C:\Users\roppenheimer\rattler-build-windows> git clone --progress --recursive C:\\Users\\roppenheimer\\rattler-build-windows/.git C:\\Users\\roppenheimer\\rattler-build-windows\\output\\manual-clone
   Cloning into 'C:\\Users\\roppenheimer\\rattler-build-windows\\output\\manual-clone'...
   done.
   Filtering content: 100% (1/1), 25.43 KiB | 24.00 KiB/s, done.
