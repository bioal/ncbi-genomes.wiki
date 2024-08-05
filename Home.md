### Get updated information

genome
```
$ go data
$ update_assembly ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt > log 2> err &
$ disown
```

ncbigene
```
$ go ~/github/dbcls/ncbigene-rdf/data
$ update_assembly ftp.ncbi.nlm.nih.gov/gene/DATA/gene_info.gz > gene_info.log 2> gene_info.err &
$ disown
$ update_assembly ftp.ncbi.nlm.nih.gov/gene/DATA/gene2refseq.gz > gene2refseq.log 2> gene2refseq.err &
$ disown
```

orthologs
```
$ ~/github/dbcls/ncbi-orthologs-rdf/data
$ update_assembly ftp.ncbi.nlm.nih.gov/gene/DATA/gene_orthologs.gz > gene_orthologs.log 2> gene_orthologs.err  &
$ disown
```

```
$ update_assembly ftp.ncbi.nlm.nih.gov/gene/DATA/gene2refseq.gz > gene2refseq.log 2> gene2refseq.err &
$ update_assembly ftp.ncbi.nlm.nih.gov/gene/DATA/gene2pubmed.gz > gene2pubmed.log 2> gene2pubmed.err &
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
