# Overview
The peptide LqhIII is an alpha-like scorpion toxin characterized to interact with voltage gated sodium channels within both insects and mammals [1]. The toxin consists of an alpha helix and a three stranded beta sheet, stabilized by multiple disulfide bridges formed by cystine, cystine interactions. These interactions form the bioactive site within the toxin [2]. The site consists of a five residue turn within the conserved alpha-like toxin motif: QPENC. The alpha-like toxin motif as well as potential interactions between the C-terminal tail allow the peptide LqhIII to bind and delay the inactivation of voltage-gated sodium channel. This mechanism results in prolonged influx of sodium ions into the cell and the known symptoms of myocardial damage, heart failure and changes in blood pressure [3]. 


The LqhIII binding site within with sodium channel provides more information into the mechanism in which the alpha like toxin affects the confirmation of the channel. This interaction can be understood in Nav1.5, the sodium channel within the model organism Rattus norvegicus. The LqhIII binding site was identified within the S3-S4 loop of the fourth domain present within the ion channel, commonly identified as site three. This site is characterized by the helix cap motif: GLALSDLIQKYFF. When LqhIII binds to site three of the sodium channel, a conformational change occurs to stabilize the fourth domain, thus causing the delay in the inactivation of the sodium channel. 


The specificity of the LqhIII to the site three motif found within the sodium channel also makes it a strong candidate to produce therapeutic drugs. The specificity found within this ligand and substrate can be expanded upon alternative proteins by identifying the site 3 motif within their structure. A strong contender for this method is cardiac sarcomere proteins responsible for muscle cell contraction within the heart. A majority of these proteins are characterized by intrinsically disordered regions (IDRs) which lack a stable tertiary structure and instead find their final conformation in the primary structure. Due to the structure of IDRs, commonly used methods such as NMR and X-ray crystallography are difficult to conduct, thus little is understood about their structure. However, previous research found that these disordered regions still play a role in the biological function of the protein [4]. The application of the LqhIII toxin to similar motifs within the cardiac sarcomere proteins would help increase the understanding of the binding mechanisms present within IDRs. Therefore, we propose the use of three known cardiac sarcomere proteins ABLIM1, MYBPC and MYL2 to determine if the site 3 motif is present and if so, if LqhIII interacts. 

## Sources:
1. Cataldi, M. “Scorpion-Toxins Lqh III☆.” In Reference Module in Biomedical Sciences. Elsevier, 2016. 
Chen, H., Gordon, D., & Heinemann, S. H. (2000). Modulation of cloned skeletal muscle sodium channels by the scorpion toxins Lqh II, Lqh III, and Lqh alphaIT. Pflugers Archiv : European journal of physiology, 439(4), 423–432 
2. Dal Belo, C. A., Hyslop, S., & Carlini, C. R. (2025). Properties and Pharmacology of Scorpion Toxins and Their Biotechnological Potential in Agriculture and Medicine. Toxins, 17(10), 497. 
3. Karbat, I., Kahn, R., Cohen, L., Ilan, N., Gilles, N., Corzo, G., Froy, O., Gur, M., Albrecht, G., Heinemann, S. H., Gordon, D., & Gurevitz, M. (2007). The unique pharmacology of the scorpion alpha-like toxin Lqh3 is associated with its flexible C-tail. The FEBS journal, 274(8), 1918–1931 
4. Sun, B., & Kekenes-Huskey, P. M. (2023). Myofilament-associated proteins with intrinsic disorder (MAPIDs) and their resolution by computational modeling. Quarterly Reviews of Biophysics, 56, e2

# Context 
Intrinsically Disordered Regions (IDRs) are regions of proteins that lack stable 3D structure and are of particular interest due to their involvement in human disease. The putative binding of LqhIII to the IDRs of cardiac muscle regulators ABLIM1, MYBPC, and MYL2 may be a scaffold for the engineering of a selective inhibitor. 

# Goals 
* Given that LqhIII can bind to the S3-S4 loop in NaV1.5 sodium channels, identify candidate regions within the IDRs of ABLIM1, MYBPC, and MYL2 that LqhIII can bind to
* Predict amino acid residues involved in the interaction between LqhIII and the muscle regulator proteins
* Use molecular vision software and energy calculations to determine if site directed mutagenesis can optimize interactions between LqhIII and the muscle regulator proteins

# Proposed Solution

![Untitled1](https://github.com/user-attachments/assets/76ca157e-e936-4e54-b9d6-94593972a99a)

## Retrieve Protein Sequences from UniProt
The first step of this project is retrieving the protein sequences required for this analysis. Protein sequences will be downloaded from UniProt using Biopython. The script will take a list of UniProt accession IDs as input and retrieve the corresponding FASTA files for the protein sequences. Proteins used in this analysis include the scorpion toxin LqhIII, Nav1.5 cardiac sodium channel, and three muscle regulatory proteins of interest: ABLIM1, MYBPC, and MYL2. The UniProt accession IDS for sequence retrieval are listed below.

![Untitled](https://github.com/user-attachments/assets/de668a95-bfec-43ef-8951-6678d998c34d)

The output of this step will be the FASTA files containing amino acid sequences for each protein. Then, these sequences will be used as inputs for downstream motif identification and scanning analyses.

## Identify Conserved Motifs in the Nav1.5 Loop
The next step is identifying conserved sequence motifs within the region of the Nav1.5 sodium channel that interacts with the toxin LqhIII. Motif identification will be performed using the MEME Suite tool FIMO (Find Individual Motif Occurrences), which scans protein sequences for occurrences of known motifs.
The primary regions of interest are the loop of the LqhIII toxin and the S3-S4 loop of the Nav1.5 sodium channel. The toxin loop sequence is AQPENCVYHCFP, while the Nav1.5 S3-S4 loop contains the sequence GLALSDLIQKYFF. Within the S3-S4 loop, the motif LSDLIQ is of particular interest because it contains conserved residues that could contribute to toxin binding. There is also a variant of this motif, LSSLIQ, that will also be included in the search. These motifs can be used as references when scanning other proteins for similar sequences.

## Identify Toxin Residues Important for Binding vs Structural Stability
Before engineering mutations, we must identify which residues in the LqhIII toxin are responsible for binding interactions and maintaining the toxin’s structural integrity. Preserving the toxin’s native fold is important to make sure that future engineered variants are still structurally stable and functional. 
To accomplish this, we will analyze known structural information for LqhIII and its interaction with the Nav1.5 sodium channel. Residues located in the toxin’s loop region are expected to be important for target recognition and binding. These residues can be compared with known structural elements that stabilize the toxin’s fold, such as secondary structures and disulfide bonds.
Structural visualization using PyMOL will be used to map these residues onto the toxin structure. This analysis will help categorize toxin residues into 2 categories: important for binding and important for maintaining structure. This classification will guide future toxin mutation and engineering steps. 

## Scan Muscle Proteins for Similar Motifs
After the motifs of interest have been defined, the sequences of the muscle proteins ABLIM1, MYBPC, and MYL2 will be scanned to identify regions that resemble the Nav1.5 motif. The FASTA sequences retrieved in Step 1 are the input sequences for this analysis.
Motif scanning will be performed again using the MEME Suite FIMO tool. The motifs defined in step 2 will be used as query motifs, and FIMO will search the muscle protein sequences for statistically significant matches. The output of this analysis will be a table listing all candidate motif occurrences detected within the proteins.
The output table will include information such as the name of the protein, start and end positions of the motif, the matching peptide sequence, and a similarity or statistical score indicating how well the region matches the reference motif. These results will provide an initial set of candidate regions that may mimic the Nav1.5 toxin-binding site.

## Score and Rank Candidate Regions
After candidate motifs have been identified, they will be evaluated based on their similarity to the reference Nav1.5 motif. Several criteria will be considered, such as sequence similarity to the reference motif, presence of conserved residues, and the level of local sequence conservation within the motif.
Using these criteria, candidate regions will be ranked according to their likelihood of functioning as potential toxin-binding motifs. The top three to five candidates from each protein will be selected for further structural analysis, depending on how many strong matches are identified in the motif search. These top-ranked regions will be primary targets for structure prediction experiments.

## Repeat Protocol for Phase 2 Analysis
After completing an initial motif search and ranking process, the protocol will be repeated for a second set of structural motifs, including the beta-sheet motif of the LqhIII toxin and the S2 helix cap residues of the Nav1.5 sodium channel.
These regions could represent alternative interaction interfaces between the toxin and the sodium channel. By repeating the protocol with new reference sequences, additional candidate motifs may be identified in the muscle proteins.

## Generate FASTA Inputs for Structure Prediction
Once candidate sequences have been selected, FASTA files will be generated in a format compatible with the provided Chai-1 structure prediction pipeline used in the provided Colab notebook. Each FASTA input will contain two sequences: the toxin sequence and the candidate muscle protein motif identified during motif scanning. These FASTA inputs will allow the structure prediction pipeline to model potential interactions between the toxin and candidate muscle protein regions. The FASTA files will follow the format shown in the provided example, shown below:
>protein|name=toxin
TOXIN_SEQUENCE

>protein|name=muscle_protein
CANDIDATE_SEQUENCE

## Run Colab Notebook with Chai-1 for interaction Prediction
The prepared FASTA inputs will then be used in the provided Colab notebook to run the Chai-1 structure prediction pipeline. Chai-1 is designed to model protein-protein or protein-peptide interactions and can generate predicted structures for complexes formed between toxin and candidate protein regions. Each candidate motif will be evaluated individually by submitting its corresponding FASTA input to the pipeline. The notebook will generate predicted structural models and associated confidence metrics for each interaction.

## Design and Evaluate Toxin Mutations
After candidate muscle protein motifs have been identified and their interactions with the native toxin have been modeled, the next step is to design mutations to the LqhIII toxin that may improve binding to the identified motifs. Residues previously identified as likely binding residues will be considered for mutation, while residues important for maintaining the toxin’s structural fold will be preserved. Mutations will be designed to improve binding between the toxin and candidate muscle protein motifs, such as forming hydrogen bonds, electrostatic interactions, or hydrophobic contacts.
Computational tools such as Rosetta or AlphaFold structure prediction tools will be used to model the mutated toxin sequences and evaluate their structural stability. These tools will predict how mutations affect the folding of the toxin and its interaction with the muscle protein motif. Predicted structures and associated energy scores will be used to assess whether the mutations maintain the toxin’s native fold and improve binding interactions. 

## Visualize and Evaluate Structural Predictions
Finally, the predicted structures generated by Chai-1 will be visualized and evaluated using PyMOL. Visualization will allow us to inspect the orientation of the toxin relative to the candidate muscle protein region and assess whether the predicted binding interaction is structurally plausible. Key features to examine will include the binding orientation of the toxin relative to the candidate motif, the presence of potential interaction interfaces, and whether key residues from the toxin and candidate protein region are forming stabilizing bonds. For engineered toxin variants, we will also assess whether the predicted structures preserve the native fold of the toxin while improving binding. These structural observations will help prioritize toxin variants for future experimental validation. 

# Milestones
![Untitled2](https://github.com/user-attachments/assets/69382963-037b-4a5a-9191-c2aa5178ac21)
![Untitled3](https://github.com/user-attachments/assets/25ffe987-f248-40c4-8054-7c5f5fcca477)
