Filtering
By default all variants are marked as "PASS" from a VCF file. The other two options are "LowQC" and "FAIL". Below is an example of the set of filters (look at conf.pm for actual values) that are applied to each row in a VCF file. Fields from the vcf file specified are used as filters. PASS and LowQC variants are inserted into the database, FAIL variants are excluded.

Example Filters:
Structural Variants 
	LowQC: 
		10 < Qual < 25
	FAIL: 
		Qual <= 10 OR
		Gap <= 1500 OR
		NormalAlleleRatio >= 0.01

CNV
	LowQC: 
		-1 < Log2FC < 1
	FAIL:
		-0.5 <= Log2FC <= 0.5 OR
		cnv length > 25,000,000  

LumosVar CNV
	LowQC:
		-1 < Log2FC < 1 OR
		SVLEN > 2,5000,000
	
Merged VCF
	LowQC: 
		CALLERS_COUNT <= 1

GATK Haplo Caller
	LowQC:
		Qual <= 500
	FAIL:
		Qual <= 300

Seurat Point Mutation Caller
	LowQC:
		Qual <= 20 OR
                    AR1 >= 0.02 OR
                    AR2 <= 0.05 OR
                    ARDIFF <= 0.1
	FAIL:
		Qual < 20 OR
		AR1 >= 0.03 OR
		AR2 <= 0.03

LumosVar Point Mutation Caller
	LowQC:
		filter != SomaticPASS
	FAIL:
		filter == REJECT OR
		filter == GermlineHetPASS OR
		filter == GermlineHetLowQC OR
		filter == GermlineHomPASS OR
		filter == GermlineHomLowQC
				 
Cuffdiff
	LowQC:
		QVALUE > 0.05 OR
		SIGNIFICANT != 'yes' OR
		-2 < LOG2FC < 2
	FAIL:
		-1.9 < LOG2FC < 1.9 OR
		PVALUE > 0.01 OR
		LOG2FC == (-)inf

Deseq
	LowQC:
		PADJ > 0.05 OR
		PADJ == 'NA' OR
		-2 < LOG2FC < 2
	FAIL:
		PVALUE > 0.01 OR
		PVALUE == NA OR
		-1.9 < LOG2FC < 1.9 OR
		LOG2FC == (-)inf

Tophat Fusion
	LowQC:
		Qual < 100
	FAIL:
		Qual <= 10