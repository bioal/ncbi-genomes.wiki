```
go data
update_assembly ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt > log 2> err &
disown
```

```
c assembly_summary_refseq.txt l sed 1,2d l cut -f25 l sort l uniq -c > group
```

```
c assembly_summary_refseq.txt l p '$F[24] =~ /vertebrate|plant|fungi|protozoa/ and print' > eukaryotes
c assembly_summary_refseq.txt l p '$F[24] eq "vertebrate_mammalian" and print' > vertebrate_mammalian
```

```
ref eukaryota > eukaryota.jsonl
```

```
for i in $(c ../eukaryotes l cut -f 20); do get_GCF.pl $i; done
```
