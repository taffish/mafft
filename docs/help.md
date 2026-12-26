taf-mafft 7.526-r1 with MAFFT extensions. Use a fresh writable directory.
Usage: taf-mafft mafft INPUT.fa or taf-mafft COMMAND [ARGS...] (alias/helper)
  taf-mafft [OPTIONS...] INPUT.fa       An option first selects mafft
  taf-mafft -h or --help for this guide, -v or --version for package details
  taf-mafft --compile [ARGS...] previews the generated shell code.
-- ends wrapper options. A first filename still selects a command.
taf-mafft -- --help (usually exit 1) and taf-mafft -- --version use stderr.
Try taf-mafft --compile --version. See taf-mafft -- --man.
Avoid spaces and shell metacharacters. TAFFISH 0.13.0 can split quoted
paths. MAFFT can also split a --seed path at spaces and fail to open it.
taf-mafft and taf-mafft mafft alone try the menu even on a pipe. A /dev/tty
error or empty stdin (-) can mean exit 0 and no rows. Use explicit input.
Menus need a fresh name and host TTY. Docker and Podman also need --tty.

Examples (use --thread N or --thread -1 for auto):
  printf '>one\nACGUACGUACGU\n>two\nACGUCGUUACGU\n>three\nACGUUGCAACGU\n' > in.fa
  taf-mafft --auto --thread 1 --quiet in.fa > aligned.fa
  cat in.fa | taf-mafft --quiet - > piped.fa
  taf-mafft linsi --thread 1 in.fa > local.fa
  taf-mafft --treeout --distout --out result.fa in.fa
  taf-mafft mafft-distance in.fa > pairs.txt
  Use nonempty FASTA. Check names, equal row lengths, result.fa, in.fa.tree
  and in.fa.hat2 above. mafft-distance prints one line per pair.
Presets include linsi, ginsi, einsi, fftns, fftnsi, nwns and nwnsi.
Use mafft- forms too. Always use full names for mafft-qinsi and mafft-xinsi.
  taf-mafft mafft-profile group1.fa group2.fa > joined.fa  # aligned FASTA
  taf-mafft mafft-sparsecore.rb -i in.fa > sparse.fa
  taf-mafft mafft-homologs.rb --help
Protect your files:
  Back up elsewhere. Shell > truncates on failure. --out may replace input.
  Side files can overwrite. mafft-profile writes pre and trace even when
  file two is missing. Check --mapout and --mapoutfile for omitted letters.
  --add needs an aligned last file. Unequal row widths there can truncate
  or create an empty --out on exit 0, leaving an old map even with a new
  tree and distances. --quiet can hide this. Check stderr or --progress.
  Use fresh paths and verify new rows, names, counts and any requested map.
  --distoutclustalo caps .clodist labels at five bytes. Two --seed rows
  both read _seed. Check each row by full ID and verified order. Avoid
  label-only lookups. --distout kept both IDs here in another format (.hat2).
  Use --debug in a new private directory. Reserve all paths to debuginfo.tgz.
  The exit handler can replace it on missing input (exit 1). Earlier option
  errors can leave it stale. --debug --out debuginfo.tgz left only the archive
  on exit 0. Check privately for input and temp files. Keep all paths separate.
  Check stderr and read back every fresh result even on exit 0. --thread junk,
  --linelength 0, --op -0.1, the disabled --pdbfilelist, a missing --anchors
  file or relative --progress can give a diagnostic, exit 0 and no alignment.
  --thread 1x exited 1. Check inputs. Use defaults or valid values like --thread 1.
  --progress can append. Give it a new, separate writable absolute path.
  On Mac Podman, immediate reuse after host deletion left no --debug archive
  on exit 0 or failed with --progress (exit 1). A host-truncated log gained
  NUL bytes on exit 0. Use a new directory each time and verify host files.
  Default --core can lack hat2 ("Make hat2."), giving no rows or a Clustal
  header only. This or empty stdin (-) can empty --out on exit 0. A missing
  input can leave it intact. Try --distout for --core. Check rows and .hat2.
  --treeout --distout with stdin or no write access can lose both files
  on exit 0 with full stdout. Use a named copy in a writable directory.
  Even there --parttree or --dpparttree can give full output and a new
  requested tree but a copy error on exit 0. Check .tree and .hat2
  (--distout) or .clodist (--distoutclustalo). With --parttree --distout,
  --core still emptied --out on exit 0.
  With --globalpair or --parttree, --sparsepickup 2 kept all three rows
  and failed to copy .notused on exit 0. The default gave two plus one
  in .notused. Selecting all three wrote an empty file. Check both sets.
  Avoid --distout or --distoutclustalo with active --large (--memsavetree),
  --stepadd or --youngestlinkage. With default pairing we saw exit 1 and
  "Segmentation fault". No rows or new --out, tree, distance or .notused.
  Omitting distances helped here. Check each file beside the input.
  --globalpair --large or --localpair --stepadd can create $HOME/maffttmp
  and exit 0 with full rows, a new tree and a distance copy error. Even
  here --core can empty --out. Old distance files can survive.
  With --large or --stepadd and --globalpair, --localpair or --genafpair,
  --nodeout or --seed can stop the run even without a distance request.
  So can --shortlongpair (--longshortpair), even with a later --localpair.
  Exit 1 can leave output, tree, distances and maps stale while --debug or
  --progress still writes. Try the default tree if appropriate.
  Check the actual method, presets and later options. On our short input
  --auto chose iteration and rejected --nodeout even with --maxiterate 0.
  Replace --nodeout with --treeout if a tree alone suffices. For node
  details try --nodeout alone. Verify Density and Node info in the new .tree.
  Both were missing with --large, --stepadd, --youngestlinkage, --parttree,
  --pileup or --randomchain in separate tests. Check names and counts.
  Avoid --scarnapair alone. We saw "Cannot open hat4", exit 1 and no new
  results even with tree or distance requests. --debug can still overwrite.
  Adding --mccaskill gave rows here but changes the settings. Verify each file.
  Omit --quiet. --addprofile needs the added group on one tree branch.
  On arm64, mafft-xinsi gave "Error in mxscarna" on a tiny, mostly A input
  that ran on amd64. Discard partial results. Do not silently change presets.
Dependencies and network:
  Examples run offline. FASTA/fasta34, LAST, LaRA, FOLDALIGN, DAFS, CONTRAfold,
  BLAST tools and databases are external. Avoid --blastpair. It needs legacy
  formatdb, blastall and private writable $HOME/tmp, where files may remain.
  Use mafft-homologs.rb --help. Both -l and -l -h with input ran locally
  and printed an alignment with exit 0 despite missing psiblast. Check
  the search. Even with -h, the default path can send input to NCBI.
  --dash can send input to DASH. Avoid private data. Both services are untested.
Backends on Linux amd64 (Docker and Podman also on arm64):
  TAFFISH_CONTAINER_BACKEND=docker taf-mafft -- --version
  TAFFISH_CONTAINER_BACKEND=podman taf-mafft -- --version
  TAFFISH_CONTAINER_BACKEND=apptainer taf-mafft -- --version
  Work under the bound current directory. Check host ownership and writes.
