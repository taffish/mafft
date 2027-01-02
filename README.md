# MAFFT

MAFFT builds multiple sequence alignments from FASTA records and can combine existing alignments.

MAFFT is developed by the [MAFFT project](https://mafft.cbrc.jp/alignment/software/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `mafft` · `7.526-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/mafft/7.526-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/mafft) and [GHCR](https://github.com/taffish/mafft/pkgs/container/mafft).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

MAFFT 7.526 defaults to `mafft` for multiple sequence alignment. Name it explicitly before a filename.

- Presets include `linsi`, `ginsi`, `einsi`, `fftns`, `mafft-qinsi` and `mafft-xinsi`. The last can fail on arm64 with an mxscarna error.
- `mafft-profile` joins alignments, `mafft-distance` reports distances and `mafft-sparsecore.rb` runs sparse-core alignment.
- `mafft-homologs.rb` can send queries to NCBI by default, even with `-h`, and needs external PSI-BLAST and a database for local searches. DASH mode can also send data remotely.

Several optional modes need external programs, including FASTA, LAST and CONTRAfold. Legacy `--blastpair` requires external `formatdb` and `blastall`. Use fresh output paths and verify the files because a successful exit can accompany empty or overwritten results.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install mafft 7.526-r1
```

## Quick Start

Start with a copy of the FASTA file `in.fa` in a fresh writable directory. The shell truncates `aligned.fa` even if the command fails.

```sh
taf-mafft-v7.526-r1 --auto --thread 1 --quiet in.fa > aligned.fa
```

Check that `aligned.fa` contains the expected sequence IDs and aligned rows.

## Usage

### Install and check the command

Install the exact release with

```sh
taf update
taf install mafft 7.526-r1
taf-mafft --version
taf-mafft -- --version
```

A local checkout can also be installed with `taf install --from .` once the
matching image is available. Use `taf-mafft --help` for the package guide.
MAFFT writes its own version and help to stderr. `taf-mafft -- --help` and
`taf-mafft mafft --help` normally exit 1. `taf-mafft -- --man` writes the
manual to stdout.

### First run

Work in a new writable directory. This small synthetic example checks file
handling. The output should have three records with the original names and
equal row lengths. A dash selects stdin in the third command.

```sh
printf '>one\nACGUACGUACGU\n>two\nACGUCGUUACGU\n>three\nACGUUGCAACGU\n' > in.fa
taf-mafft --auto --thread 1 --quiet in.fa > aligned.fa
cat in.fa | taf-mafft --quiet - > piped.fa
taf-mafft mafft in.fa > default.fa
taf-mafft --treeout --distout --out result.fa in.fa
taf-mafft mafft-distance in.fa > pairs.txt
```

An option in first position selects `mafft`. A plain first word selects a
command in the image. Always give the command explicitly for a filename
alone. Both `taf-mafft in.fa` and `taf-mafft -- in.fa` try to execute `in.fa`.
The delimiter ends wrapper option parsing and command selection still
applies. Use `taf-mafft --compile --version` to preview the command that
`taf-mafft -- --version` runs. The preview consumes the wrapper option itself.

TAFFISH 0.13.0 renders these commands as shell code. Use simple, trusted
filenames without whitespace or shell metacharacters. Quoting a name only
in the invoking shell can still split it in the generated command. For an
existing name with a space, copy the file to a simple name in the work
directory and check the preview. Keep the main input last. MAFFT itself
can split a `--seed` path at spaces even when it receives a single argument.
In that case it can report `Cannot open` for just the first part of the
name. Use a simple name for each seed copy too.

#### Batch input and the interactive menu

In scripts, use `taf-mafft mafft in.fa` or pipe nonempty data to
`taf-mafft --quiet -`. Both `taf-mafft` alone and `taf-mafft mafft`
without arguments try the interactive menu even with data in the pipe.
Without a controlling terminal, MAFFT can report a `/dev/tty` error and
exit 0 without a result. An explicit `-` with an empty stream can also
exit 0 without records, this time with no menu error.

For the menu, use a host terminal and select a new output path. The menu
uses shell redirection and can overwrite an existing file. Docker and
Podman also need a container terminal. The default `-i` alone left
`/dev/tty` unavailable in both. We used the engine's `--tty` run option
in addition to `-i`. Apptainer worked directly with the host terminal.
If the `more` pager opens, press `q` and then press Enter at the exit prompt.
Read back the file after the menu closes.

### Optional tools and data transfer

The examples above run offline. The following external requirements apply
to additional upstream modes. Obtain any optional software and data from
their respective providers under their own terms. They must be visible
inside the container. Mount existing databases read-only and keep
temporary files separate.

- `--fastapair` and `--fastaparttree` require FASTA/fasta34, optionally via
  `FASTA_4_MAFFT`. LAST needs `lastal` and `lastdb`. LaRA, FOLDALIGN,
  DAFS and CONTRAfold need their own binaries in the locations expected
  by MAFFT. The included `contrafoldwrap` still needs `contrafold`.
- Avoid `--blastpair` in the stock image. This legacy path needs a private,
  writable `$HOME/tmp` and external `formatdb` and `blastall`. It can fail
  with `Cannot open datafile` before invoking them. Temporary copies of
  input can remain there after failure.
- Use `mafft-homologs.rb --help` to display usage. The short option `-h`
  can continue processing input. In offline tests, both `-l` and `-l -h`
  with an input file attempted a local search and printed an alignment
  with exit 0 despite missing `psiblast`. Check the local database,
  `psiblast` and search results separately. The upstream script defaults
  to a remote search without `-l`, so even `-h` with input can send data
  to NCBI BLAST. We did not run the remote search. The bundled
  DASH client for `--dash` can send data to the DASH service. Keep private
  data away from remote modes. The MAFFTash and SEEKQUENCER helper scripts
  were checked for syntax only. No remote service or external database was
  validated.

### TAFFISH help

```sh
taf-mafft-v7.526-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/mafft/7.526-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Commands and outputs

| Command or options after `taf-mafft` | Input and expected output |
| --- | --- |
| `mafft in.fa`, `--auto --thread 8 in.fa` | Nonempty FASTA file, alignment on stdout. `--thread -1` asks MAFFT to select the thread count. |
| `linsi --thread 1 in.fa`, `ginsi`, `einsi` | Upstream presets also installed as `mafft-linsi`, `mafft-ginsi` and `mafft-einsi`. Each takes a final input file. |
| `fftns in.fa`, `fftnsi`, `nwns`, `nwnsi` | The corresponding `mafft-fftns`, `mafft-fftnsi`, `mafft-nwns` and `mafft-nwnsi` also select presets. |
| `mafft-qinsi in.fa`, `mafft-xinsi in.fa` | Extension presets. Use their full names. See the arm64 limitation below. |
| `mafft-profile group1.fa group2.fa` | Two aligned inputs. Writes a combined FASTA alignment to stdout and creates `pre` and `trace` here. |
| `mafft-distance in.fa` | One text line per pair, for example `1-2 d=… l=12,12`. `-p -i in.fa` requests a numbered matrix. |
| `mafft-sparsecore.rb -i in.fa` | Ruby driver. Read the alignment on stdout. Omitting `-i` reports a missing input. |
| `--seed other.fa in.fa`, `--add other.fa in.fa`, `--addprofile other.fa in.fa` | Additional input precedes the final file. With `--add`, `in.fa` must already be aligned. Seed identifiers can gain a `_seed_` prefix. Added profiles must fit one branch of the guide tree. |
| `--clustalout` or `--phylipout` | Change stdout format. `--reorder` can change record order. Use `--inputorder` for input order. |
| `--treeout --distout --out result.fa in.fa` | Writes `result.fa` and requests `in.fa.tree` and `in.fa.hat2` beside the input. `--distoutclustalo in.fa` requests `in.fa.clodist`. |

Preset names are links to the upstream driver. Its invocation name determines
the preset. The 7.526 source changes an internal distance-output default in
`core/pairlocalalign.c` from `c` to `h`. Both explicit output switches remain
available. Check each format with its own reader.

### Protect inputs and verify results

- Use fresh, distinct filenames. Shell `>` truncates its destination even if
  the command fails. `--out in.fa in.fa` can replace the original. Existing
  side files can also be replaced. `mafft-profile` writes `pre` and `trace`
  even when the second file is missing. Keep backups outside the work area.
- Inspect stderr even on exit 0. Confirm each output is new and read it
  back. Check the expected record names and count, row lengths, and the
  contents of any requested side files. Check the input copies too.
- For `--add other.fa in.fa`, the **last file** must be an existing
  alignment with equal row lengths. The added record can have a different
  length. Unequal rows in `in.fa` can give exit 0 with no records on
  stdout or a zero-byte `--out` file, even if it held data before.
  An old map can survive unchanged. In one test `--treeout --distout`
  wrote a new tree and distance file while the main result was empty.
  Omit `--quiet`, which can hide the error. Check stderr or the new
  entries in the `--progress` log for `must be aligned`. Retry with a
  copy of the existing alignment and fresh paths. Verify the new records
  by name, count and width, then check any new map against those rows.
  Restore overwritten files from a separate backup.
- `--distoutclustalo` writes at most **five bytes** per row label in
  `.clodist`. With `--seed`, two distinct names in the output and tree,
  `_seed_l1` and `_seed_l2`, both appeared as `_seed`. All five rows
  were present, with different values in the two identically labeled
  rows. A lookup by label can silently lose a row. Check for duplicates
  and match each data row to a full identifier using independently
  verified row order. If the order is uncertain, avoid using the file
  for that lookup. On this input `--distout` retained both names in
  `.hat2`, a different format that requires a compatible reader.
- Use `--debug` only in a new private working directory. MAFFT installs an
  exit handler before it checks the main input. Even `--debug missing.fa`
  with a missing file can exit 1 and overwrite `debuginfo.tgz` in the
  current directory with an archive containing only an empty directory.
  An earlier option error such as `--debug --linelength 0` can leave an
  old archive untouched. Keep backups elsewhere. Check that any archive
  is new and inspect it privately. It can contain input and intermediate
  files. Protect it as you would the originals.
- Reserve `debuginfo.tgz` for the archive. With `--debug --out debuginfo.tgz`,
  the exit handler replaced the text result with the archive on exit 0.
  Any path to that same file can put an input copy or log at risk too.
  Keep input, output, progress log and archive separate. With
  `--debug --out result.fa` we could read back both files.
- `--thread junk`, `--linelength 0`, `--op -0.1`, the disabled
  `--pdbfilelist`, a nonexistent `--anchors` file and a relative
  `--progress` path can each print a diagnostic and exit 0 without an
  alignment. Other values can fail differently. For example, `--thread 1x`
  exited 1. Omit disabled options, use defaults or valid values such as
  `--thread 1` and check all required input files inside the container.
- Give `--progress` a separate, new, writable absolute path inside the
  bound directory. MAFFT can append to an existing file. Check the new
  log and the actual output separately.
- On macOS with rootless Podman, we deleted files on the host and
  immediately reused the same paths. The next `--debug` run printed the
  main output and exited 0 but failed to create the archive. Reusing a
  deleted `--progress` path gave a file error and exit 1. Reusing a log
  just truncated on the host left NUL bytes before the new log entries
  on exit 0. We saw these effects with both the upstream command and
  the wrapper. Use a new private directory for each run and verify the
  archive and log contents on the host. Fresh directories worked here.
- With the default strategy, `--core` can fail to load the internal
  `hat2` file, report `Make hat2.` and still exit 0. We saw empty FASTA
  output or just a header with `--clustalout`. In our test, adding
  `--distout` produced records and a new `.hat2` file. We also obtained
  records with `--distoutclustalo`, which writes `.clodist`. Verify both
  the records and the requested distance file for your input.
- That `--core` failure and an empty stream with `-` can each truncate
  an existing `--out` file to zero bytes and return 0. A missing input
  file caused an earlier failure and left the old output intact.
  Never reuse an output path or infer success from the file's presence.
- With `--treeout --distout -`, MAFFT builds side filenames from `-`
  and the copy commands can fail. A read-only input directory can also
  block both writes. In either case, MAFFT can return 0 with complete
  main output and neither requested file. Use a named copy in a writable
  directory and check both `.tree` and `.hat2` beside that copy.
- A writable directory alone cannot ensure a new distance file. We saw
  `cp: cannot stat` and exit 0 with `--parttree --distout` (no new `.hat2`)
  and `--dpparttree --distoutclustalo` (no new `.clodist`). An old file
  can remain unchanged. The main output on stdout or in `--out` can still
  contain all records, and `--treeout` can write a fresh `.tree`.
  With `--parttree --distout`, adding `--core` still gave `Make hat2.`
  and truncated an old `--out` to zero bytes on exit 0. The default
  method with `--distout` restored the records and distance file in
  this test. Check each result separately in a new directory.
- With `--globalpair` or `--parttree`, `--sparsepickup 2` kept all three
  test records in the main output, reported a copy error for `notused`
  and exited 0. The input's `.notused` file was absent or still held old
  data. With the default method we got two records and a new `.notused`
  containing the third. Selecting all three wrote a new, empty file.
  Start with no side files, inspect stderr and check that the two sets
  have the expected counts and cover the input names exactly once.
- Avoid requesting `--distout` or `--distoutclustalo` when MAFFT uses a
  compact tree with `--large` (also `--memsavetree`), `--stepadd` or
  `--youngestlinkage`. On a short input with the default pair method,
  we saw `Segmentation fault` and exit 1 in both MAFFT and the wrapper.
  This happened even without `--treeout`. There were no records on stdout
  and no new `--out`, `.tree`, `.hat2`, `.clodist` or `.notused` file.
  Old results stayed in place. The `--debug` handler could still write
  `debuginfo.tgz` with an input copy. A separate `--progress` log can
  also grow. Protect the archive and logs too.
  We got records and a tree after dropping the distance request. For a
  distance file we used the default tree in a separate run. Change the
  method only if appropriate. Use fresh paths, check the exit status and
  stderr, then read back each requested file and verify all record names.
- With `--treeout --distout --globalpair --large` or
  `--treeout --distoutclustalo --localpair --stepadd`, we got all records
  and a new tree. MAFFT printed `cp: cannot stat` and exited 0. The old
  `.hat2` or `.clodist` file stayed unchanged. These modes can also
  create `$HOME/maffttmp` when `MAFFT_TMPDIR` is unset. Allow private
  writable scratch space. Dropping `--large` or `--stepadd` respectively
  restored the distance files in these tests. Verify each new file
  separately, even if the tree looks complete. With `--globalpair --large`
  and `--distout`, `--core` could still empty `--out` on exit 0. For
  `--add --mapout`, verify the new `.map` file too. Other presets and
  inputs can behave differently.
- Some combinations stop **before** MAFFT writes the results. With an
  active `--large` or `--stepadd`, check for the following even if you
  have removed the distance request.

  | Effective options | What we saw on short inputs |
  | --- | --- |
  | `--nodeout` with `--globalpair`, `--localpair` or `--genafpair` | Exit 1 with `illegal option ^`. With `--globalpair --large`, replacing `--nodeout` with `--treeout` gave records and a tree, but still no requested distance file. Dropping `--large` instead gave records, node details and distances. |
  | `--shortlongpair` or `--longshortpair` | Exit 1 with an unsupported combination. A later `--localpair` still failed. Replacing the short/long option with `--localpair` gave records and a tree but no requested distance file. A later `--genafpair` also reached the copy error. Removing the compact tree option restored the requested distance file with `--shortlongpair`. |
  | `--seed` with global, local or `--genafpair` pairing | Exit 1 with `nkozo != nseed`. We tested a two-record file and also two groups. Removing the compact tree option gave five and seven records respectively. An empty `--seedtable` with `--globalpair --large` reached the output stage instead. With default pairing, `--seed` can trigger an automatic switch to iteration, which the compact tree rejects. |

  On early exit we got no records, new `--out`, tree, distance file or
  requested map. Old files remained. The debug archive could still be
  replaced and a progress log could grow. By contrast, when only the
  distance copy failed, `--add extra.fa --mapout` could write a new
  `extra.fa.map`. With `--add` and `--mapout` or `--mapoutfile`, MAFFT
  keeps the original width and can omit letters from the added record.
  Check for `-` in the map's last column. Keep the original file and
  verify the mapped positions against the new rows. Use fresh paths.
- `--nodeout` requests a tree with node details. On a short input,
  `--auto` chose iteration and rejected `--nodeout` with exit 1 before
  writing the main result or tree, even with `--maxiterate 0 --retree 0`.
  The automatic choice depends on the input. Replace `--nodeout` with
  `--treeout` if you need only the tree. Adding `--treeout` does not clear
  `--nodeout`. If you need details, check the new `.tree` for both
  `Density` and `Node info`. With default pairing we got records and a
  tree without these sections on exit 0 when using `--large`, `--stepadd`,
  `--youngestlinkage`, `--pileup` or `--randomchain` separately. We saw
  the same omission with `--parttree`. On that input, `--nodeout` alone
  gave both sections. Check preset defaults too. With
  `--nodeout --distout --maxiterate 0 --large`, `mafft-qinsi` used global
  pairing and failed, while `mafft-xinsi` gave both sections on this input.
- Check which method actually ran. A later `--large` can replace `--pileup`.
  With `--large --memsavetreex`, MAFFT reported `Use conventional tree`
  on our tiny input and wrote the distance file. The actual choice can
  depend on the input. In a separate `--distout` test,
  placing `--globalpair` after `--parttree` restored `.hat2`.
  Presets set defaults and `--auto` can change the method according to
  the input. These file checks apply to the tested combinations. Only
  change the method if it suits the intended operation.
- Avoid `taf-mafft --scarnapair in.fa` on its own. On our short input,
  MAFFT reported `Cannot open hat4` and exited 1 without records. The
  ordinary driver does not prepare that internal file just because
  `--scarnapair` was selected. We also saw this failure with
  `--nodeout --distout` and when `--scarnapair` followed `--globalpair`
  with `--large`. No new main output, tree or distance file appeared.
  With `--debug --out saved.fa` the old output stayed in place while the
  archive was replaced. Protect existing files and check each new result.
  Adding `--mccaskill` gave records on this input and, when requested,
  a tree with node details and a distance file. This changes the settings.
  A later `--genafpair` or a choice made by `--auto` can also change the
  method. Use only settings appropriate for the intended task. We have no
  verified equivalent workaround for the original call.
- Omit `--quiet` when investigating a failure. `--addprofile` can reject a
  group with exit 1 and no diagnostic in quiet mode. Check the reported
  grouping requirement before retrying.
- On arm64, `mafft-xinsi` failed with `Error in mxscarna` on a tiny,
  mostly A input. Quiet mode suppressed the message. The same case ran
  on amd64. Both architectures also passed a different tiny input with
  the same preset. Discard incomplete output. If the failure recurs,
  verify the intended command on amd64 and check the result. Changing
  presets changes the operation.

## Technical Details

Release: [v7.526-r1](https://github.com/taffish/mafft/tree/v7.526-r1) · [Package manifest](https://github.com/taffish/mafft/blob/f6fd05415d4986516628f2b87822110bbf919ec5/taffish.toml) · Image: `ghcr.io/taffish/mafft:7.526-r1`

<details>
<summary>Package overview</summary>

`taf-mafft` runs [MAFFT](https://mafft.cbrc.jp/alignment/software/) and its
upstream extensions. The package version is `7.526-r1`. The program reports
`v7.526 (2024/Apr/26)`. The container is `ghcr.io/taffish/mafft:7.526-r1`.

</details>

<details>
<summary>Platforms and storage</summary>

The Linux image is built natively for `linux/amd64` and `linux/arm64`.
Docker and rootless Podman were exercised on both architectures. An
ordinary user also ran the amd64 image as a read-only Apptainer SIF.
To select the backend for a version check, use one of

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-mafft -- --version
TAFFISH_CONTAINER_BACKEND=podman taf-mafft -- --version
TAFFISH_CONTAINER_BACKEND=apptainer taf-mafft -- --version
```

Keep files under the bound working directory and check host permissions
and ownership. Allow writable temporary space under `/tmp`. The package
has no managed databases, download helper, service, MPI build or GUI.

</details>

<details>
<summary>Source and verification</summary>

The [7.526 tag](https://gitlab.com/sysimm/mafft/-/tags/v7.526) resolves to
`ee9799916df6a5d5103d46d54933f8eb6d28e244`. The
[archive](https://gitlab.com/sysimm/mafft/-/archive/ee9799916df6a5d5103d46d54933f8eb6d28e244/mafft-ee9799916df6a5d5103d46d54933f8eb6d28e244.tar.gz)
includes the extensions. Its SHA-256 is
`7897aec89f651458a05f8ee3cbafe526fbb309e86025eb329059ecdf9a72886a`.
The separate [source page](https://mafft.cbrc.jp/alignment/software/source.html)
listed 7.525 downloads at packaging time.

`docker/Dockerfile` pins the Debian 12 slim base index, verifies the archive
and compiles the unmodified core, extension helpers and Go DASH client into
`/opt/mafft`. Debian packages follow signed Bookworm updates. The runtime
includes Bash, gawk, Perl, libwww-perl, Ruby, lynx, man-db, file and gzip.
Executables are under `bin` and `libexec/mafft`. The image retains the
upstream manual pages, documentation and examples. Offline smoke checks
cover command presence, versions, help, interpreters, linkage and short
synthetic inputs. These checks establish software behavior only.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BSD-3-Clause AND LicenseRef-MAFFT-extensions.

### Licenses and credit

The TAFFISH wrapper uses [Apache-2.0](LICENSE). MAFFT core is copyright
2009 Kazutaka Katoh under BSD-3-Clause. Retain notices, conditions and
disclaimers and observe the restriction on endorsement. The extensions
have separate terms. Review `license`, `license.extensions`,
`MXSCARNA.README`, `ProbConsRNA.README`, `Vienna.COPYING` and `Go.copyright`
in `/opt/mafft/share/doc/mafft`.

Credit Yasuo Tabei and colleagues for MXSCARNA, the University of Tokyo,
Computational Biology Research Center (CBRC), AIST, Chuong Do for ProbCons,
Hisanori Kiryu for Rfold, Ivo L. Hofacker and colleagues for the Vienna RNA
Package and the Institute for Theoretical Chemistry, University of Vienna.
ProbCons is described as public domain in the United States. The MXSCARNA
and Vienna terms permit research, educational and commercial use and
modification with proper credit. Redistribution of the software or derived
works for a fee is restricted to media costs. Contact the respective
authors before inclusion in a commercial product.

Cite [Katoh and Standley 2013](https://doi.org/10.1093/molbev/mst010)
(PMID 23329690) and [Katoh et al. 2002](https://doi.org/10.1093/nar/gkf436)
(PMID 12136088). See the extension notices for additional references.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
