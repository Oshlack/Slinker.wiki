# Welcome to Slinker!

Slinker is a superTranscript generation and visualisation method. Slinker builds on the concept of visualisation using superTranscripts, but uses genome-guided assembly rather than predefined annotation to incorporate the novel transcribed regions of interest into a reference. Through this, Slinker retains novel transcribed regions outside of annotated exons such as novel exons, retained introns, alternate splicing, truncated exons, and extended exons. 

<hr>

<i><strong>IMPORTANT</strong>: Please ensure your Plotly version is at least version 4. Previous versions could send your resulting visualisations to their Cloud Studio (https://plotly.com/chart-studio/). This was removed as the default behaviour from 4 onwards, in which plotly is exclusively *offline* - see here (https://medium.com/plotly/plotly-py-4-0-is-here-offline-only-express-first-displayable-anywhere-fc444e5659ee). Though there are some safeguards in place to prevent previous versions (the installation process enforces a particular version and a check during runtime to check version), just double check for your own sanity!</i>

<hr>

# Background

Genomic events often reverberate through to the transcriptome. Through these events gene products can be inhibited, upregulated, or modified in such a way as to disrupt typical function. Therefore, understanding how a genomic variant has altered transcription can potentially offer insight into a causal mechanism for pathogenesis or potential targets for therapeutic intervention.

## Novel Splicing Events

So what CAN happen when we have an altered transcript? Lots of things! Many of which are outlined in Marek Cmero's fine cryptic variant caller, [MINTIE](https://www.biorxiv.org/content/10.1101/2020.06.03.131532v1). But a very interesting subset are "Novel Splice Variants", depicted in Figure 2 of Marek's paper. 





<img style="display:block; margin-left: auto; margin-right: auto;" src="https://github.com/Oshlack/Slinker/blob/main/images/the-problem-solution.png" alt="Novel Splice Variants and Slinker solution" width="75%"/>





  


