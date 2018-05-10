Welcome to the hw7 wiki!
Task 1
UNSTRANDED

summarizeOverlaps(eByg, bfl, mode="Union", 
					ignore.strand=TRUE, 
                                        # preprocess.reads=invertStrand,
					inter.feature=FALSE, 
                                        singleEnd=FALSE)
POSITIVE STRAND

pos <- values(bf1[strand(bf1) == "+"])
summarizeOverlaps(eByg, pos, mode="Union", 
					ignore.strand=FALSE,
                                        # preprocess.reads=invertStrand,
					inter.feature=FALSE, 
                                        singleEnd=TRUE)
NEGATIVE STRAND
neg <- values(bf1[strand(bf1) == "-"])
summarizeOverlaps(eByg, neg, mode="Union", 
					ignore.strand=FALSE,
                                        # preprocess.reads=invertStrand,
					inter.feature=FALSE, 
                                        singleEnd=TRUE)

Task 3:

Different counting modes are different approaches to resolving reads that overlap multiple features, such as exons, introns, intergenic regions, and so on. 

Intersection strict is used when you only want a read to be counted if the entire read is within a feature. For example, if you had a cDNA library and were interested in knowing the transcript level of ONLY the reads that belong to a known gene set, you would use the Intersection Strict mode.  Gene locations overlap, so In the case where some of the cDNA transcripts came from a a second gene that overlaps the gene of interest, which we are not interested in, we could use the Intersection Strict mode to filter out those unneeded transcripts (the transcript from the non-interest gene would span outside of the boundaries of the gene of interest, and would result in a non-count)

The union mode would be useful if you are interested in mapping transcripts that are unique to only one gene. If you were searching for transcripts that could unambiguously be assigned to one gene and only that one gene, union would be the mode to use, as transcripts with any overlaps between two genes would be filtered out

IntersectionNotEmpty is the most inclusive of approaches, which assigns a hit if any region of a read can be unambiguously assigned to a feature. This would be useful if you were aligning pre-mRNA, containing introns, to a reduced data set of the genome that only cntained sequence information for the coding region of genes. While the introns may not match anything on the reference genome, partial unambiguous hits are counted as a singel hit. 
