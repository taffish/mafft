# taf-mafft Help

TAFFISH package for MAFFT 7.525, built from the official with-extensions
source archive. The default in-container command is `mafft`.

Usage:
  taf-mafft [-h | --help]
  taf-mafft [-v | --version]
  taf-mafft [MAFFT_OPTIONS...] INPUT.fa
  taf-mafft -- [UPSTREAM_MAFFT_OPTIONS...]
  taf-mafft COMMAND [ARGS...]
  taf-mafft --compile [ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH help
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Pass following arguments to the default `mafft` command

Common examples:
  taf-mafft --auto --thread 8 input.fa > aligned.fa
  taf-mafft linsi --thread 8 input.fa > linsi.fa
  taf-mafft ginsi --thread 8 input.fa > ginsi.fa
  taf-mafft einsi --thread 8 input.fa > einsi.fa
  taf-mafft fftns input.fa > fftns.fa
  taf-mafft mafft-qinsi rna.fa > qinsi.fa
  taf-mafft mafft-xinsi rna.fa > xinsi.fa
  taf-mafft mafft-profile group1.fa group2.fa > profile.fa
  taf-mafft mafft-distance input.fa > distance.tsv

Alias relationship:
  `linsi`, `ginsi`, `einsi`, `fftns`, `fftnsi`, `nwns`, `nwnsi`, and their
  `mafft-*` forms are upstream MAFFT strategy aliases, not independent tools.
  Upstream installs them as symlinks to the same `mafft` driver script, which
  selects a preset from the invoked command name. For example:

  linsi / mafft-linsi ~= mafft --localpair --maxiterate 1000
  ginsi / mafft-ginsi ~= mafft --globalpair --maxiterate 1000
  einsi / mafft-einsi ~= mafft --genafpair --maxiterate 1000

Wrapper help vs upstream help:
  taf-mafft --help          Show this TAFFISH wrapper help
  taf-mafft -- --help       Show upstream `mafft --help`
  taf-mafft -- --version    Show upstream MAFFT version
  taf-mafft -- --man        Show upstream MAFFT man page
  taf-mafft mafft --help    Run `mafft --help` by command mode

Command mode:
  The first non-option argument is treated as an executable inside the MAFFT
  container. Use this for aliases and helpers:

  taf-mafft mafft-linsi --help
  taf-mafft mafft-ginsi --help
  taf-mafft mafft-einsi --help
  taf-mafft mafft-homologs.rb --help
  taf-mafft mafft-sparsecore.rb

Notes:
  - Alignments are written to stdout by default; redirect output explicitly.
  - Use `--thread N` for a fixed thread count, or `--thread -1` for MAFFT's
    own automatic thread selection.
  - Input, profile, seed, and output files must be reachable from the current
    working directory mounted into the container.
  - The image includes the with-extensions helper `mxscarnamod`, so Q-INS-i
    and X-INS-i paths are available.
  - The image also includes the upstream DASH client, but DASH uses a remote
    service and may require network access.

Included public commands:
  mafft
  linsi, ginsi, einsi
  fftns, fftnsi, nwns, nwnsi
  mafft-linsi, mafft-ginsi, mafft-einsi
  mafft-qinsi, mafft-xinsi
  mafft-profile, mafft-distance
  mafft-homologs.rb, mafft-sparsecore.rb

Boundaries:
  - FASTA/fasta34, LAST, LaRA, FOLDALIGN, DAFS, external CONTRAfold,
    BLAST+/psiblast databases, and remote web services are not bundled.
  - `mafft-homologs.rb -l` requires local BLAST+/psiblast and a local database.
  - Remote helper paths can depend on network access and external service
    availability, so they are not covered by offline smoke tests.

Container:
  image:    ghcr.io/taffish/mafft:7.525-r1
  platforms: linux/amd64, linux/arm64
  install:  /opt/mafft

Upstream:
  project:  MAFFT
  version:  7.525
  source:   https://mafft.cbrc.jp/alignment/software/source.html
  archive:  mafft-7.525-with-extensions-src.tgz
  license:  BSD-3-Clause for core MAFFT, with extension component terms in
            upstream `license.extensions`
  citation: Katoh and Standley 2013, doi:10.1093/molbev/mst010;
            Katoh et al. 2002, doi:10.1093/nar/gkf436
