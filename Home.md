assembly_summary_refseq.txt を ~/data/ncbi-genomes/ に毎日ダウンロードしている.

真核生物においてreferenceとなっている生物を抜き出し、FASTAファイルをダウンロードするには、
```
$ cat ~/data/ncbi-genomes/assembly_summary_refseq.txt | extract_organisms.pl -er > assembly_summary_refseq.eukaryote_reference
$ cat assembly_summary_refseq.eukaryote_reference | get_faa_files.pl -o faa > download.log 2> download.err
$ gz faa/*.gz
```

### Get updated information

```
$ go data/ncbi-genomes/
$ update_ncbi ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt > update_assembly.log 2> update_assembly.err &
$ disown
```

```
$ go data/ncbigene/
$ update_ncbi ftp.ncbi.nlm.nih.gov/gene/DATA/gene_info.gz > update_gene_info.log 2> update_gene_info.err &
$ update_ncbi ftp.ncbi.nlm.nih.gov/gene/DATA/gene2refseq.gz > update_gene2refseq.log 2> update_gene2refseq.err &
$ update_ncbi ftp.ncbi.nlm.nih.gov/gene/DATA/gene2pubmed.gz > update_gene2pubmed.log 2> update_gene2pubmed.err &
$ update_ncbi ftp.ncbi.nlm.nih.gov/gene/DATA/gene_orthologs.gz > update_gene_orthologs.log 2> update_gene_orthologs.err  &
$ disown
```

### Extract subsets

```
c assembly_summary_refseq.txt l sed 1,2d l cut -f25 l sort l uniq -c > group
```

```
c assembly_summary_refseq.txt l p '$F[24] =~ /vertebrate|plant|fungi|protozoa/ and print' > eukaryotes
c assembly_summary_refseq.txt l p '$F[24] eq "vertebrate_mammalian" and print' > vertebrate_mammalian
```

### Get metadata

```
ref eukaryota > eukaryota.jsonl
```

### Download proteomes

```
for i in $(c ../eukaryotes l cut -f 20); do get_GCF.pl $i; done
```

# Human

```
$ c ~/github/bioal/ncbi-genomes/data/assembly_summary_refseq.txt l extract_organisms.pl human > assembly_summary_refseq.tsv
```

## Human T2T genome
NCBI
```
$ get.file ftp.ncbi.nlm.nih.gov/genomes/all/GCF/009/914/755/GCF_009914755.1_T2T-CHM13v2.0/GCF_009914755.1_T2T-CHM13v2.0_genomic.fna.gz
$ gz GCF_009914755.1_T2T-CHM13v2.0_genomic.fna.gz
$ mkdir t2t
$ go t2t
$ c ../GCF_009914755.1_T2T-CHM13v2.0_genomic.fna l divide_fasta_by_chr.pl &
```
UCSC
```
$ curl -LOR https://hgdownload.soe.ucsc.edu/goldenPath/hs1/bigZips/hs1.fa.gz
$ gz hs1.fa.gz
$ mkdir hs1
$ go hs1
$ c ../hs1.fa l divide_fasta_by_chr.pl &
```
diff
```
$ diff -r t2t hs1
Only in hs1: chrM.fa
```
* UCSCの方にだけ、chrMがある.
* 小文字マスクの場所は、だいぶ違っている。

## Human T2T paralog

The T2Tgenome has now been decoded, allowing accurate identification of paralogs for the first time.

This has made it possible to analyze paranagogous promoters.

```
$ cd ~/data/human/
$ ln -s GCF_009914755.1_T2T-CHM13v2.0_protein.faa chm13
$ diamond.pl chm13 chm13 > log 2> err &
```
dgx1におけるdiamondの所要時間: 6分10秒