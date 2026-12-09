

**TASK** Let's do the whole process using galaxy. Upload the reference genome NC_000913.3_MG1655.fasta and the paired fastq files SRR1030347_1.fastq.interval.fq and SRR1030347_2.fastq.interval.fq into Galaxy. Check the fastq quality and perform any necessary filtering using trimmomatic or with any of the tools we saw before. Next, perform an alignment with bwa mem of the paired reads (you need to select the option of paired reads) against the reference genome (choose one from history). Next, download the bam file that was created. Also, download the companion bai index file (you need to press on the download icon to have the option to download the bam and the bai files).

Input data

Upload these files with Upload Data:

NC_000913.3_MG1655.fasta (datatype: fasta)
SRR1030347_1.fastq.interval.fq (datatype: fastqsanger)
SRR1030347_2.fastq.interval.fq (datatype: fastqsanger)

Step 1: Quality control 
Run FastQC on both FASTQ files.
Open the HTML reports and check Per base sequence quality, Adapter Content and Overrepresented sequences.

Step 2: Trimming with Trimmomatic
Open Trimmomatic.
Set Paired-end mode and select the two FASTQ files as forward and reverse reads.
Choose the adapter option that matches your data, or skip adapter clipping if none is present.
Add trimming steps, for example:
SLIDINGWINDOW:4:20 (sliding window, 4 bases, mean quality 20)
MINLEN:36 (discard reads shorter than 36 bp)
Run the tool. It produces four outputs:
R1 paired
R2 paired
R1 unpaired
R2 unpaired

Use the two paired outputs for alignment.

Step 3: Alignment with BWA-MEM2
Open BWA-MEM2 (or Map with BWA-MEM if BWA-MEM2 is not available).
Set Reference genome to the FASTA, using Use a genome from history and build index.
Set Single or paired reads to Paired-end.
Select the trimmed R1 paired as forward reads and R2 paired as reverse reads.
Keep the default parameters.
Run the tool. The output is an unsorted BAM file.

Step 4: Sort the BAM by coordinate
Open Samtools sort (or SAMtools Sort).
Select the BAM from Step 3.
Set the sort order to coordinate.
Run the tool.

Step 5: Convert BAM to SAM
Open Convert BAM to SAM (or Samtools view).
Select the sorted BAM from Step 4.
Set the output format to SAM.
Run the tool.
Rename the output to SRR1030347.alignment.sam if you want to keep the original file name.

Step 7: View and analyse the header
Open the SAM output.
Find the header lines, which start with @. You can also run Samtools view with the header only option (-H) to produce a file with only the header.
Answer these questions:


**Discussion**
Why must the BAM be sorted and indexed before variant calling?
Why do we keep the paired outputs from Trimmomatic and not the unpaired ones?

<br/>

**NOTE**: Assess how well you achieve the learning outcome. For this, see how well you responded to the different questions during the activities and also make the following questions to yourself.

* Did you broadly understand the challenges of aligning millions of short reads to a genome?

* Did you broadly understand the assumptions underlying the use of burrows-wheeler aligners?

* Could you use bwa to align reads to a reference genome?

* Do you know what is the most common alignment format these aligners use?

* Do you broadly understand the contents of a SAM/BAM file and the difference between SAM and BAM?

<br/>

### Back

Back to [main page](../index.md).
