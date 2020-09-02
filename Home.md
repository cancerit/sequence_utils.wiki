Welcome to the sequence_utils wiki!

Some examples of different ways of working with tools and input files to generate relevant context information are housed here.

## Sequence context of regions processed by CaVEMan

[CaVEMan](https://github.com/cancerit/cgpCaVEManWrapper) processing generates a bed file listing regions that were not processed due to coverage or other reference file limitations.

This script is an example of how you can gather the per-chromosome sequence context counts for regions that were processed. `bedtools` and `context_counter` must be available on path:

`context_counter_inverse.sh`

```bash
#!/usr/bin/env bash

echoerr() { echo -e "$*" >&2; }

if [[ $# -lt 3 ]]; then
  echoerr "Run context counts excluding regions"
  echoerr "USAGE: "
  echoerr "\tcontext_counter_inverse.sh genome.fa exclude.bed[.gz] outfile.txt contig [context-len]"
  echoerr "\t - contig: contig/chrom of interest"
  echoerr "\t - context-len: default value 3"
  exit 1
fi

# fail on error or undef
set -eu

# parse arguments
FA=$1
EXCLUDE=$2
OUTFILE=$3
CONTIG=$4
CONTEXT=3
if [[ $# -eq 5 ]]; then
  CONTEXT=$5
fi

# temp space
TDIR=$(mktemp -d)
# cleanup on completion and various failure states
trap "rm -rf $TDIR" 0 2 3 15

# get requested chromosome from ref
grep -P "^$CONTIG\t" ${FA}.fai | perl -ane 'printf qq{%s\t0\t%d\n}, $F[0], $F[1];' | sort -k 1,1V -k2,2n -k3,3n > $TDIR/primary.bed

# decompress exclude (works even if not compressed)
gunzip -fc $EXCLUDE | sort -k 1,1V -k2,2n -k3,3n > $TDIR/secondary.bed

# removes ranges in "-b" from "-a"
bedtools subtract -a $TDIR/primary.bed -b $TDIR/secondary.bed > $TDIR/wanted.bed

# do not use exec or "trap" will not trigger at correct time
# run context_counter with the constructed file
context_counter -i 0 -c $CONTEXT -f $FA -s $TDIR/wanted.bed -o $OUTFILE
```