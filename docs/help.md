taf-gffread 0.12.9-r1

GffRead v0.12.9 for GFF/GTF annotation conversion, filtering, validation,
and FASTA sequence extraction. The default command is upstream gffread.

Usage:
  taf-gffread [-h | --help]
  taf-gffread [-v | --version]
  taf-gffread [GFFREAD_OPTIONS...] <annotation.gff|annotation.gtf>
  taf-gffread -- [GFFREAD_ARGS...]
  taf-gffread COMMAND [ARGS...]
  taf-gffread --compile [ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH app help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop wrapper option parsing and pass following args to
                   gffread

Default upstream command:
  taf-gffread -- -h
  taf-gffread -- --version
  taf-gffread -T -o annotation.gtf annotation.gff3

Command mode:
  taf-gffread gffread --version
  taf-gffread gffread -h

Common workflows:
  Convert GFF3 to GTF:
    taf-gffread -T -o annotation.gtf annotation.gff3

  Convert GFF/GTF to BED:
    taf-gffread --bed -o transcripts.bed annotation.gff3

  Extract transcript, CDS, and protein FASTA:
    taf-gffread annotation.gff3 -g genome.fa -w transcripts.fa -x cds.fa -y proteins.fa

  Merge transcripts into loci:
    taf-gffread --merge -o merged.gff3 annotation.gff3

  Sort and write canonical output:
    taf-gffread --sort-by ref.fa.fai -o sorted.gff3 annotation.gff3

  Write an attribute table:
    taf-gffread annotation.gff3 --table @id,@geneid,chr,strand,start,end > table.tsv

Common options:
  -T              Write GTF instead of GFF3
  --gtf           Same conversion direction as -T
  --bed           Write BED output
  --tlf           Write transcript line format output
  -o FILE         Output annotation file; stdout if omitted
  -g FILE         Genomic FASTA used for sequence extraction
  -w FILE         Write spliced transcript sequences
  -x FILE         Write CDS sequences
  -y FILE         Write translated protein sequences
  --merge         Merge transcripts into loci
  --sort-by FILE  Sort by reference order from a .fai-style file
  --table SPEC    Write selected attributes as a tabular report

Inputs and outputs:
  GffRead reads GFF3, GTF, and related transcript annotations from files or
  stdin. Sequence extraction needs a local genome FASTA matching annotation
  reference names. Outputs are usually GFF3, GTF, BED, TLF, FASTA, or TSV.

Packaged commands:
  gffread

Platform:
  Built from the official v0.12.9 source package for linux/amd64 and
  linux/arm64. The source package includes bundled gclib, so the container
  build does not need to clone gclib at build time.

Boundaries:
  This app packages GffRead itself. It does not bundle StringTie, GffCompare,
  aligners, samtools, genome references, annotation databases, or tutorial
  datasets. Smoke tests cover version, help, GFF/GTF/BED conversion, FASTA
  transcript/CDS/protein extraction, and merge output on tiny fixtures; they
  do not replace full annotation validation on real genomes.
