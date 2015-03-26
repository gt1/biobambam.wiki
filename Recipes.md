Examples of how data can be manipulated using the biobambam tools.

* [[Downsampling mapped data|Recipes#downsampling-mapped-data]]

## Downsampling mapped data

When downsampling data that has already had duplicates marked you need to ensure that duplicate marking is re-done.

    $ export DS_FACTOR=0.165
    $ export DS_SAMPLE=mydata
    $ export DS_DEPTH=10
    $ export DS_FOLDER=$DS_SAMPLE/downsampled/$DS_DEPTH
    $ export DS_OUTBAM=$DS_FOLDER/$DS_SAMPLE.bam
    $ mkdir -p $DS_FOLDER
    $ bamdownsamplerandom p=$DS_FACTOR filename=$DS_SAMPLE/$DS_SAMPLE.bam level=0 | \
    bammaskflags maskneg=1024 level=0 | \
    bamsort disablevalidation=1 markduplicates=1 index=1 md5=1 \
    indexfilename=$DS_OUTBAM.bai md5filename=$DS_OUTBAM.md5 O=$DS_OUTBAM

As of v0.0.190 you no longer need to include the ``bammaskflags`` line:

    $ export DS_FACTOR=0.165
    $ export DS_SAMPLE=mydata
    $ export DS_DEPTH=10
    $ export DS_FOLDER=$DS_SAMPLE/downsampled/$DS_DEPTH
    $ export DS_OUTBAM=$DS_FOLDER/$DS_SAMPLE.bam
    $ mkdir -p $DS_FOLDER
    $ bamdownsamplerandom p=$DS_FACTOR filename=$DS_SAMPLE/$DS_SAMPLE.bam level=0 | \
    bamsort disablevalidation=1 markduplicates=1 index=1 md5=1 \
    indexfilename=$DS_OUTBAM.bai md5filename=$DS_OUTBAM.md5 O=$DS_OUTBAM