### Use only one file

This command :

```
version_test/main.py --reads your_actual_path/version_test/test/test_file_1.fastq -t 2 --trim no --output your_actual_path/test_single_read/
```

produces a log which begins by 

``` 
By Default, OneKP database is taken
Any family which is in database are specified

 Checking dependencies ...
         Found Diamond.
         Found cutadapt
Any trimming
```

and finish by :

```
 Computed slope are needed to predict the genome sample size


 Compute the slope thanks computed coverage like in wiki

```

The contents of the output folder are as follows:

```
best_hit_per_read:
sorted_input_0_merged.tsv

cmds:
diamond.cmds

deviant_genes:
deviant_file_liste.txt

filtered_sample:
df_with_sample_and_coverage.tsv  sorted_input_0_merged.tsv

ref_prot_length:
ref_prot.tsv

Sample_mapped:
finished.txt  input_0_merged.tsv  test_file_1.fastq.out

Sample_number_nucleotides:
New_Input_File.txt

Sample_Size:

Trimmed_directory:
```

The computed depth (which is in filtered_sampele/df_with_sample_and_coverage.tsv) for this sample is : 0.006157765284609979.


 ### Use only several files

The multi_files.txt contains :
```
your_actual_path/version_test/test/test_file_1.fastq your_actual_path/version_test/test/test_file_2.fastq

``` 
This command :

```
version_test/main.py --multi_files your_actual_path/multi_files_test.txt -t 2 --trim no --output your_actual_path/test_multi_files/
```

producess a log which begins by 

``` 
By Default, OneKP database is taken
Any family which is in database are specified

 Checking dependencies ...
         Found Diamond.
         Found cutadapt
Any trimming
/env/cns/home/pguenzit/version_test/test/test_file_1.fastq

```

and finish by :

```

 Computed slope are needed to predict the genome sample size


 Compute the slope thanks computed coverage like in wiki


```
The contents of the output folder are as follows:

```
best_hit_per_read:
sorted_input_0_merged.tsv

cmds:
diamond.cmds

deviant_genes:
deviant_file_liste.txt

filtered_sample:
df_with_sample_and_coverage.tsv  sorted_input_0_merged.tsv

ref_prot_length:
ref_prot.tsv

Sample_mapped:
finished.txt  input_0_merged.tsv  test_file_1.fastq.out  test_file_2.fastq.out

Sample_number_nucleotides:
New_Input_File.txt

Sample_Size:

Trimmed_directory:

```

The computed depth (which is in filtered_sampele/df_with_sample_and_coverage.tsv) for this sample is : 0.02358411528150134.

