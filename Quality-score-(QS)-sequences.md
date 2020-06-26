### _quality score (QS) sequences_

**_gsufsort_** can also output (command ``--qs``) the _Quality Scores_ (QS) permuted according to the BWT symbols:

This option is valid only for ``.fastq`` or ``.fq`` files.

#### Running example

Given the first DNA read in ``dataset/reads.fastq``:

```sh
head -4 dataset/reads.fastq 
@HWI-ST928:79:C0GNWACXX:6:1101:1184:2104 1:N:0:TAAGGCGATATCCTCT
AGTTAGGACTATTCGAACATTATGTCACAAACGTGATGTCACAAAGCCGAATTGTCTGGAGTTAAGACTATACGAACATTATGAAACAAACGTGATGTCAC
+
@C@FDEDDHHGHHJIIGGHJJIJGIJIHGIIFGEFIIJJJGHIGGF@DHEHIIIIJIIGGIIIGE@CEEHHEE@B?AAECDDCDDCCCBB<=<?<?CCC>A
```

Then, run:

```sh
./gsufsort dataset/reads.fastq --docs 1 --bwt --qs
```

```sh
## gsufsort ##
## store_to_disk ##
dataset/reads.fastq.bwt	103 bytes (n = 103)
dataset/reads.fastq.bwt.qs	103 bytes (n = 103)
```

The _QS_ permuted sequence is written at ``dataset/reads.fastq.bwt.qs``:

```sh
tail dataset/reads.fastq.bwt.qs 
ACCHHD@ICGIIHCDJJBIHBI@DGGFGEC?JFAGHE>CIGCIJ?GFEH@BICDIDEJDEEI<EGDI?JII<FG@IH@EEJHCGJHID=GJ<IIIICAHGH
```

**_gsufsort_** can invert the __QS permuted sequence__ together with the BWT (options ``--ibwt --qs``).

```sh
./gsufsort --ibwt --qs dataset/reads.fastq.bwt
```

See the resulting file:

```sh
less +1 dataset/reads.fastq.iqs
@C@FDEDDHHGHHJIIGGHJJIJGIJIHGIIFGEFIIJJJGHIGGF@DHEHIIIIJIIGGIIIGE@CEEHHEE@B?AAECDDCDDCCCBB<=<?<?CCC>A
```

Compare the output with the original file:

```sh
head -4 dataset/reads.fastq | sed -n 4~4p - | diff -s dataset/reads.fastq.iqs -
Files dataset/reads.fastq.iqs and - are identical
```