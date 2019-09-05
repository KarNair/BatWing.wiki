Following Genome Assembly, it is essential to identify the genes and other genetic elements present in the genome. This process called Annotation, can be done using either an automated pipeline or a manual pipeline. Automated pipelines are easier to run, but have a higher error probability. Therefore, manual approach was adopted for this project.

Maker2 pipeline adapted from [me] was used to annotate the genome, with a few modifications. Given that we have an assembled genome, and transcriptome, it was ideal to do the annotation at his stage.


The following steps were followed for manual annotation using Maker2.

## Step 1

Create Maker Control files.
```sh
maker -CTL
```

This creates a bunch of control files, of which, only _maker_opts.ctl_ needs to be modified. 
Open _maker_opts.ctl_ in a text editor and make the following modifications.

```sh
genome=reference.fasta

organism_type=eukaryotic

est=trinity.fasta

est2genome=1
```

Setting est2genome=1 enables gene prediction only on RNA evidence.

Run the following script in the same folder as the control files.
```sh
maker
```
The above command will create a _reference.maker.output_ folder

## Step 2


### Snap Training



