taf-mafft 7.525-r3

TAFFISH package for MAFFT 7.525, built from the official with-extensions
source archive. The default in-container command is mafft.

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
  --               Pass following arguments to the default mafft command

Examples:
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
  linsi, ginsi, einsi, fftns, fftnsi, nwns, nwnsi, and their mafft-* forms are
  upstream MAFFT strategy aliases. Upstream installs them as symlinks to the
  same mafft driver script, which selects a preset from the invoked name.

Help:
  taf-mafft --help          Show this TAFFISH wrapper help
  taf-mafft -- --help       Show upstream mafft --help
  taf-mafft -- --version    Show upstream MAFFT version
  taf-mafft -- --man        Show upstream MAFFT man page
  taf-mafft mafft --help    Run mafft --help by command mode

Command mode:
  The first non-option argument is treated as an executable inside the MAFFT
  container. Use this for aliases and helpers:

    taf-mafft mafft-linsi --help
    taf-mafft mafft-ginsi --help
    taf-mafft mafft-einsi --help
    taf-mafft mafft-homologs.rb --help
    taf-mafft mafft-sparsecore.rb

Notes:
  Alignments are written to stdout by default; redirect output explicitly.
  Use --thread N for a fixed thread count, or --thread -1 for MAFFT automatic
  thread selection. The image includes mxscarnamod, so Q-INS-i and X-INS-i
  paths are available. DASH is included but uses a remote service.

Included commands:
  mafft, linsi, ginsi, einsi, fftns, fftnsi, nwns, nwnsi, mafft-linsi,
  mafft-ginsi, mafft-einsi, mafft-qinsi, mafft-xinsi, mafft-profile,
  mafft-distance, mafft-homologs.rb, mafft-sparsecore.rb.

Boundaries:
  FASTA/fasta34, LAST, LaRA, FOLDALIGN, DAFS, external CONTRAfold, BLAST+/
  psiblast databases, and remote web services are not bundled.
