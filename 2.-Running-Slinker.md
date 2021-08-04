# Let's fire it up

Running Slinker is as simple as setting up some initial parameters and then executing a command in the terminal. The bpipe pipeline will do the rest.

## Setup Paramenters

Each of these parameters need a value assigned:

* `case_sample=<some_id_in_sample>`

The `case_sample` parameter tells the pipeline that a particular sample is of interest. Basically, this parameter can be any string that is included in the sample path.

* `gene=<gene_name>`

A gene name using the HUGO naming conventions. I.e. IKZF1 or BCR or ABL1.

* `genome=38` or `genome=19`

Hopefully self explanatory. What reference are your input samples aligned to?

* `results=/path/to/output/`

Where do you want the results saved?

* `threads=4`

Set the number of threads open to the pipeline.

* `samples=$(ls $PWD/*.bam)` in a folder with only the bam files of interest (case and controls)` or
  `samples="/path/to/sample1_Aligned.sortedByCoord.out.bam /path/to/sample2_Aligned.sortedByCoord.out.bam`

Pass the samples, including paths, into a variable. These can be simlinks in a folder or you can just manually add each. 

## Setup Tools

Now obviously if you already have other methods of using these tools (modules/previous installations/whatever). Just make sure that the following paths are set and Slinker will run.

<ol>
<li><strong>Bpipe</strong><br/>
In the bpipe installation directory, add the bin folder to the path:
`export PATH=<bpipe_installation_folder>/bin/:$PATH`<li>
<li><strong>stringtie</strong>
In the stringtie installation directory, set this environment variable:
`export stringtie=<stringtie_installation_folder>/stringtie`</li>
<li><strong>STAR</strong>
In the STAR installation directory, set this environmental variable:
`export star=<star_installation_folder/source/STAR`</li>
</ol>


## And GO!

You've done the heavy lifting. Hopefully you can figure out better internal processes that will speed that up for you. But not just simply run the below snippet and you will start getting results.

`bpipe -p case_sample=$case_sample -p gene=$gene -p genome=$genome -p a_mem=20000000000 -p g_mem=20000000000 -p results=$results -p threads=$threads $SLINKERDIR/workflows/slinker.groovy $samples`

