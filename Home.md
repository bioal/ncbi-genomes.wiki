### Get updated information

genome
```
$ go data/ncbi-genomes/
$ update_ncbi ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt > update_assembly.log 2> update_assembly.err &
$ disown
```

ncbigene
```
$ go data/ncbigene/
$ update_ncbi ftp.ncbi.nlm.nih.gov/gene/DATA/gene_info.gz > update_gene_info.log 2> update_gene_info.err &
$ update_ncbi ftp.ncbi.nlm.nih.gov/gene/DATA/gene2refseq.gz > update_gene2refseq.log 2> update_gene2refseq.err &
$ update_ncbi ftp.ncbi.nlm.nih.gov/gene/DATA/gene2pubmed.gz > update_gene2pubmed.log 2> update_gene2pubmed.err &
$ disown
```

orthologs
```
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
