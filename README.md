# GENPAT: Anatomy of a Cooperative One Health Genomic Surveillance Platform

## Supplementary Material

Andrea de Ruvo<sup>1,2,\*</sup>, Claire Barbasch<sup>1</sup>, Andrea Bucciacchio<sup>1</sup>, Cesare Cammà<sup>1</sup>, Pierluigi Castelli<sup>1,3</sup>, Alessandro De Luca<sup>1</sup>, Monica Ferrilli<sup>1</sup>, Iolanda Mangone<sup>1</sup>, Nicolas Radomski<sup>1</sup>, Lucia Scarnecchia<sup>1</sup>, Adriano Di Pasquale<sup>1</sup>

<sup>1</sup> Istituto Zooprofilattico Sperimentale dell'Abruzzo e del Molise "G. Caporale" (IZSAM), National Reference Centre for Whole Genome Sequencing of microbial pathogens: database and bioinformatic analysis (GENPAT), Teramo, Italy<br>
<sup>2</sup> Gran Sasso Science Institute (GSSI), Computer Science, L'Aquila, Italy<br>
<sup>3</sup> Università degli Studi di Teramo (UNITE), Cellular and Molecular Biotechnologies, Teramo, Italy<br>
<sup>\*</sup> Corresponding author: a.deruvo@izs.it

Supplementary material to the article accepted for publication in *Veterinaria Italiana* 62(4), 2026. DOI: [10.12834/VetIt.4098.42296.1](https://doi.org/10.12834/VetIt.4098.42296.1)

References to sections of the main article are given by section name, in italics.

### Contents

- [S1. Analytical stage nomenclature and result layout](#s1-analytical-stage-nomenclature-and-result-layout)
- [S2. Tracing a result to its inputs, executions and software versions](#s2-tracing-a-result-to-its-inputs-executions-and-software-versions)
- [S3. Adding an analysis, worked through](#s3-adding-an-analysis-worked-through)
- [S4. Supported pathogens and analytical pipelines](#s4-supported-pathogens-and-analytical-pipelines)
- [S5. NGSManager, the general characterisation procedure](#s5-ngsmanager-the-general-characterisation-procedure)
- [S6. Custom pages of the user interface](#s6-custom-pages-of-the-user-interface)
- [S7. Terms and abbreviations](#s7-terms-and-abbreviations)
- [References](#references)

---

## S1. Analytical stage nomenclature and result layout

The analysis layer is modular at three levels, and its central architectural principle is that analytical components are composed through typed data artefacts rather than through dependencies specific to a procedure: a step declares the classes of artefact it accepts and, where required for downstream selection, the class of artefact it produces, so that the same step can be reused wherever compatible inputs are available.

- A **step** is the unit of work, one analysis performed by one tool, and its stage prefix states where it belongs in the analytical chain ([Table S1](#table-s1)).
- A **module**, also called a **procedure**, composes registered steps for a pathogen or a purpose: it is a registered object with a workflow file of its own, it declares the classes of artefact it accepts, and it is what an execution names.
- A **multi-sample workflow** is a module that operates on sets of genomes for clustering, alignment or pangenome analysis.

Cross-cutting logic (parameter handling, writing of the execution settings, alignment and clustering primitives) is factored into shared component libraries.

<a id="table-s1"></a>
**Table S1.** Stage prefixes defined for analytical identifiers.

| Prefix | Stage |
|:--|:--|
| `0SQ` | sequencing and raw data |
| `1PP` | preprocessing |
| `2AS` | assembly or mapping |
| `2MG` | metagenomics |
| `3TX` | taxonomy |
| `4AN` | annotation and antimicrobial resistance |
| `4TY` | typing |
| `5XT` | packaged pipeline, raw output |

This typing by artefact allows existing steps to be recombined into new modules and new steps to be incorporated wherever compatible input artefacts are produced. The catalogue covers intake and quality, preprocessing, assembly and mapping, metagenomics, taxonomy and contamination, annotation and antimicrobial resistance, typing and lineage, and cross-sample analysis. Organisms in current operational use are listed by pipeline family in [S4](#s4-supported-pathogens-and-analytical-pipelines).

### Result code

Every result carries a result code in the database of the form

```
<date>-<sequence>-<stage>_<analysis>-<method>
```

- **date**: the date of the execution or, for results that enter the platform, of their upload or import;
- **sequence**: the sequencing run of the sample from which the result was computed;
- **stage, analysis and method**: the stage prefix of [Table S1](#table-s1), the analysis and the method.

An example is `260924-16209784-2AS_denovo-shovill`. The stage and the method are explicit in the result code and in the name of the result directory, whereas individual filenames inside the directory may keep a product name specific to the tool.

### Two rules for production

Two rules keep the catalogue manageable in production.

1. Results are published under `<storage-root>/<year>/<sample>/<stage>/<sequence>-<execution>_<method>/`, with separate `result`, `meta` and `qc` directories.
2. The procedure used for official typing is released as a versioned procedure that fixes the list of steps and the version of every tool and reference database it uses.

Several complete pipelines are already registered as modules in this way, among them the general NGSManager module for bacterial and viral characterisation ([S5](#s5-ngsmanager-the-general-characterisation-procedure)), the pipelines developed with the International Atomic Energy Agency (IAEA) for avian influenza virus, lumpy skin disease virus, *Brucella* and *Salmonella*, and the European Food Safety Authority (EFSA) One Health module that prepares sequences for the European authority's One Health whole-genome sequencing (WGS) system. A pipeline developed elsewhere and packaged as a whole, such as one of the IAEA pipelines for bacteria, can instead run as a single step under the `5XT` prefix of [Table S1](#table-s1).

### Governance of the catalogue

In the shared service, analytical extensibility is decentralised while production governance remains centralised. Participating laboratories can propose new steps and modules, but one accountable team at the hosting institution controls their validation, release, versioning and retirement. This separation allows contributions from several organisations while limiting configuration drift, and it ensures that a module name refers to the same maintained analytical definition across the service. The trade-off is a concentration of governance responsibility, since the stability of the catalogue depends on the capacity of the central team to validate and maintain proposed extensions, which can become an operational bottleneck if that process is not adequately resourced.

---

## S2. Tracing a result to its inputs, executions and software versions

The platform spans three technologies: a database that carries much of the business logic, Java services and a workflow engine. A job orchestrator connects the last two. Each of them keeps its own catalogues, but the bindings that cross technology boundaries, from a class to its visibility rule, from a step to its entry point, from a result to its location and its lineage, are not held in a registry that all three must consult: they are resolved by making names carry the binding.

- The visibility rule of a class is a view whose name derives from the name of the class.
- The entry point of a pipeline step is the name of its file.
- Scripts with a reserved prefix are re-executed at every application boot.

The same principle governs results. Every analytical product is identified by the result code of [S1](#result-code), which fixes the date, the sequence from which the result was computed and the stage, analysis and method that produced it, and which serves as the join key between the database and the filesystem.

Every step is also required to write its **execution settings** in a machine-readable file naming the identifiers of its inputs, its parameters and the execution references that produced it: the pipeline commit and date, the orchestrator build and the workflow-engine version. The obligation binds every step added under the integration requirements; coverage among entries that predate it is partial, which is why the traversal below reports what each document actually carries rather than assuming the full set. Results that enter the platform rather than being computed, such as uploaded reads or sequences imported from NCBI, have no execution, and results computed during the processing of a sequencing run are imported without an execution record.

The result code places a result under its sample, sequence, stage and method, but it does not by itself record which earlier result a step consumed; the edges from one result to its parent are supplied by the execution settings, which are written when the step runs rather than reconstructed afterwards.

For example, in [Figure S1](#figure-s1) the assembly computed from sequence `10000001` has a result code of the form `<date>-10000001-2AS_denovo-shovill`, in which the date is that of its execution. The sequence component identifies one sequencing run carried out by a laboratory, and it is therefore an identity rather than a container: it says which material the result was computed from.

<a id="figure-s1"></a>
<p align="center"><a href="figures/FigureS1.svg"><img src="figures/FigureS1.svg" alt="Figure S1" width="100%"></a></p>

**Figure S1.** One sample as actually traversed, then anonymised: only the sample, identity and sequence codes are substituted. Results are filed under an *analysed identity*, the same material as known to another system, and this sample has three, one of which carries no analyses. Each sequencing is a sequence of its own with its own chain of seventeen results, and the three ran under different revisions of the pipeline, about three weeks apart, which is why the revision has to be recorded per execution rather than looked up afterwards. The lower row expands four of the seventeen results of sequence `10000001` (dotted connector): the trimmed reads feed both the taxonomic classification and the assembly, and the assembly feeds multilocus sequence typing (MLST); the images beneath each result are those declared for that stage and method. Solid arrows link a sample to its identities and sequences, dashed arrows show the revision under which a sequence was analysed and, in the lower row, the lineage that each downstream run declared, not an order inferred from the stages. Blue boxes are the sample, its identities and its sequences, orange boxes the pipeline revisions, red boxes the results, and white boxes with an orange border the declared container images.

[Figure S1](#figure-s1) shows the chain of one sample as actually traversed. Three sources are joined by the same convention:

1. the **result codes** in the database give stage, method, sequence and date;
2. the **pipeline repository**, keyed by the stage–method pair, gives the container images declared for it;
3. the **execution settings** that each step wrote beside its output give what that run recorded of itself.

Only the last of these is evidence of the execution, because the declared versions are those that the catalogue holds now, whereas the revision, engine version and command in the execution settings are those of the run. Reading them also turns the lineage from an inference into a record, since the edges become what each run declared its input to be instead of an order guessed from the stages. The traversal was automated by a script that joins the three sources and was run on the sample shown here; the resulting chain and the execution settings it read provide the inspected evidence for this scenario. Exact reproduction still depends on immutable commits, image digests and pinned reference data.

The chain is also not the whole shape. A sample may be sequenced more than once, and the same input may be analysed more than once (a method revised, a parameter changed, a run repeated after a failure), so what hangs off a sample is a fan rather than a line. Repetition is common enough to need a rule rather than a convention of tidiness, and it is legitimate when it happens: a second sequencing of the same material, a method revised between one run and the next. Something therefore has to say which result counts, or every consumer invents its own rule. The configured best-of strategy selects the result to be taken as current, and designation by a curator is one of the strategies available, alongside the most recent result, the best value of a quality metric and the preferred method (main article, *Several results for one sample*). The selected result is what reporting, downstream analyses and the interface read, so the question "what is the typing of this sample" has one answer even when the graph behind it has many.

Convention-based integration is what makes modularity safe rather than merely convenient: a contributor adds a step, or a class, without editing a registry owned by another team. The price is that missing names fail differently at different boundaries. An unmatched analytical input path yields an empty channel, whereas an omission in the data model is caught by the structural and coverage controls of the information model.

### S2.1 Execution settings in operation

The execution settings carry the identifiers of a result's inputs, its parameters and an execution reference. This supports audit of a result belonging to one organisation without consulting another organisation's data. These execution settings provide **analytical traceability**, defined here as the ability to identify the inputs, parameters and execution associated with a result. Exact **computational reproducibility** requires the additional ability to resolve that execution immutably to the code revision, container image and reference data used. The operational evidence presented here therefore demonstrates traceability, whereas reproducibility remains conditional on these immutable references.

---

## S3. Adding an analysis, worked through

The main article states what adding an analysis costs and what binds its two halves. This note walks one addition through, naming the records involved. The names are those of the reference deployment; what does not change is the shape of the operation, which is a term, a record and a set of relations. The addition does not require rebuilding or redeploying the platform services, and nothing has to be pre-installed on the compute nodes; the workflow itself is analytical code, released through the governed catalogue and fetched at execution time.

The example is a species-identification method added under an analysis that already exists.

### S3.1 Decide the name before anything else

The composed identifier is the only thing that binds the two halves, so it is decided first and then not changed. It is written `step_<stage>_<analysis>__<method>`, with two underscores before the method. The example below is a real addition to the catalogue:

```
step_3TX_species__blast
```

`3TX` is the taxonomy stage of [Table S1](#table-s1). What is shared across the systems is the pair *stage-and-analysis* plus *method*; each system composes that pair with its own prefix and separator:

| Where | Form |
|:--|:--|
| step record and workflow file | `step_3TX_species__blast` |
| result identifier | `…-3TX_species-blast` (hyphen, no `step_` prefix) |
| results directory | the method |

Recognising a step across the three therefore means recognising the pair, not matching a literal string. The analysis `3TX_species` had already carried the methods `kmerfinder`, `mash`, `vdabricate` and `kleborate`. Only the method was therefore new. Had the analysis been new as well it would have required its own term, and a new stage would have required a prefix agreed across the catalogue, the directory layout and the identifiers of every result produced under it.

### S3.2 The analysis layer: one file

One workflow file, in the `steps` directory of the analysis code base, named for the identifier:

```
steps/step_3TX_species__blast.nf
```

Every executable step added under the integration requirements is required to have one such file, named in this way. The obligation binds what is added; the catalogue also carries entries that are not a tool run at all, namely imports and curation steps, and those have no workflow file of their own. The file:

- exposes an implicit Nextflow entry workflow;
- obtains its input through the shared accessor rather than composing paths;
- for each Nextflow process it comprises, declares a container image and version and processor and memory settings (a step may compose more than one process, each with its own declaration);
- publishes into the directory triple `result`, `meta` and `qc`;
- writes the execution settings, naming inputs, parameters and code revision;
- is safe to re-run.

The file is not pre-installed on the orchestrator or on the compute nodes; how it reaches the machine that runs it is described in [S3.6](#s36-how-the-file-reaches-the-machine-that-runs-it).

### S3.3 The information layer: the records

Five objects are involved ([Table S2](#table-s2)), of which two are vocabulary terms shared with the sample model and three belong to the analysis catalogue. The identifiers are case-sensitive and an adopting institution may model them differently.

<a id="table-s2"></a>
**Table S2.** Records involved in adding one step. The names are the logical ones used in this paper: the two vocabulary classes still carry their original Italian identifiers in the running system and are being aligned to the names shown here.

| Record | What it holds | For this example |
|:--|:--|:--|
| `t_analysis` | the analysis, in the same controlled vocabulary the samples reference | `3TX_species`, already present, nothing to do |
| `t_analysis_method` | the method, in the same vocabulary | `blast`, added |
| `m_step` | the step record: its code, the two references above, and the parameters the interface offers at launch | one row, code `step_3TX_species__blast` |
| `m_result_type` | the vocabulary of artefact classes, ten terms: `fastq`, `fastq_trimmed`, `fasta`, `fasta_scaffolds`, `bam`, `vcf`, `gff`, `allelic_profile`, `chewbbaca_allelic_profile`, `snippy` (the output directory of the snippy variant caller) | declare what the step accepts, and what it produces if something downstream consumes it by type |
| `m_download_template` | how an output is packaged for download; thirty-one templates exist | attach one, or reuse the template of a sibling method |

The two vocabulary references are recorded twice, and both are needed: as columns of the step record and as relations to the same terms. On an existing step both are populated, and a step carrying the column without the relation appears unattached in the interface.

The artefact types are declared on both sides of the join, through two different relations: what a step *accepts*, and what it *produces*. Across the catalogue there are 107 declarations of the first kind and 56 of the second, over 86 steps. The asymmetry is not an oversight to copy: declaring what a step accepts is what allows the platform to offer it the right results at launch, whereas the output type is required only where something downstream selects by it.

### S3.4 What to check, because none of it raises an error

An incomplete registration is not detected when it is made: none of the mismatches below raises an error at registration time, and what does fail (a missing file, an image that cannot be pulled) fails only when the step is run. The verification is therefore a checklist rather than a build log:

- Does the step appear in the launch interface for the intended material?
- Does the platform offer the results it should accept, and only those?
- Does an execution reach a node that can pull the image?
- Does the result land in the expected directory, and does its identifier carry the same stage-analysis and method as the workflow file?
- Is the download template attached, or does the packaged output come back empty?

The two asymmetric outcomes differ in their consequences. A workflow file without its step record runs perfectly well and is invisible to everyone who would launch it. A step record without its file is offered in the interface and fails when selected, the worse of the two, because it reaches users.

### S3.5 A typical analytical flow

A typical analytical flow has five steps ([Figure S2](#figure-s2)):

1. a user requests an analysis of selected samples through the application server, in the CMDBuild interface, and bitw2 writes the request as a job document to a queue;
2. the orchestrator reads the queue and dispatches the corresponding jobs to the workers;
3. the workers run the versioned analytical steps;
4. the result files, such as trimmed reads and assemblies, are stored on the shared filesystem;
5. the application server records the outcome of the execution, and the results are shown to the user through CMDBuild.

<a id="figure-s2"></a>
<p align="center"><a href="figures/FigureS2.svg"><img src="figures/FigureS2.svg" alt="Figure S2" width="100%"></a></p>

**Figure S2.** A typical analytical flow as a sequence diagram. Each column is a component, with time running downwards; solid arrows are requests and dashed arrows are replies. The numbers on the left are the five steps listed above. All components except the user belong to the infrastructure layer (orange dashed frame).

### S3.6 How the file reaches the machine that runs it

An adopter next asks where the workflow file has to be put for the orchestrator to find it. The answer is that no copy of it is installed anywhere: the code a run executes is resolved and fetched when the run starts, rather than placed on the orchestrator or on the compute nodes in advance. [Figure S3](#figure-s3) follows one execution from the commit to the result.

<a id="figure-s3"></a>
<p align="center"><a href="figures/FigureS3.svg"><img src="figures/FigureS3.svg" alt="Figure S3" width="100%"></a></p>

**Figure S3.** How a newly added step reaches the machine that executes it. The platform sends a job document, never code: the compute node fetches the analysis code base at the revision the job resolves to, and pulls the container images its processes declare. Nothing is installed in advance for a new step, which is why the addition is complete once the file is committed and the step registered. Because both fetches happen when the run starts, the revision and the image are properties of the execution rather than of the installation.

The platform never sends code. It writes a job document naming the step, its inputs and the identity of the user on whose behalf the work is done, and leaves it in the queue directory; the input is named by the identifier of the result that supplies it, not by a path. The orchestrator polls the queue and selects an agent by label, and that agent obtains its own checkout of the analysis code base at the revision the job resolves to; the workflow engine then runs each of the step's processes inside the container image it declares, pulled from the registry. Two fetches therefore happen on the compute node, at the moment of running and not before: the code, and the image.

What the orchestrator holds is a separate matter, and a deployment one: whether it carries a single generic job that runs whatever the queue document names, or one job per procedure, is an arrangement of the installation rather than something a new step changes. The property that belongs to the architecture is the one above, that the code and the image are fetched when the run starts, and it is what makes the revision a property of the execution.

Adding a step is therefore finished when it is committed and registered. Which repository the file is committed to, and whether a procedure name follows a branch or a tag, is a decision of the hosting institution rather than a property of the architecture; following a branch means that a later commit changes what the same procedure name runs, so that two runs a month apart may resolve it to different code.

---

## S4. Supported pathogens and analytical pipelines

The architecture is organism-agnostic: provided that suitable modules, reference resources, typing schemas, persisted metrics and quality rules already exist, adding a pathogen means adding catalogue terms and species detail (main article, *Extensible core model*) rather than changing the platform, and missing steps can be added as in [S3](#s3-adding-an-analysis-worked-through). Validation and routine operation are nevertheless necessarily concrete. [Table S3](#table-s3) lists the organisms in operational use at the time of writing, the analytical pipeline family applied to each, the epidemiological context it serves, and the activities it supports. The list reflects what is deployed today, not the ceiling of what the architecture can host.

<a id="table-s3"></a>
**Table S3.** Organisms in operational use, grouped by pathogen class, with the analytical pipeline family, the epidemiological context and the activities each supports. SNP, single-nucleotide polymorphism; VCF, variant call format; cgMLST and wgMLST, core-genome and whole-genome multilocus sequence typing.

| Organism | Pipeline | Context | Activities |
|:--|:--|:--|:--|
| ***Viruses*** | | | |
| West Nile virus, dengue virus, Rift Valley fever virus, bluetongue virus | SNP-based | Vector-borne disease | Surveillance; phylogeographic analyses |
| SARS-CoV-2 | VCF-based | Public health | Variant evolution |
| African swine fever virus | VCF-based | Animal health | Subtype presence across geographical areas |
| Lumpy skin disease virus | VCF-based | Animal health | Subtype presence across geographical areas |
| Avian influenza virus, Newcastle disease virus | IAEA workflows with pathotyping | Animal health | Pathotype characterisation |
| ***Bacteria*** | | | |
| *Listeria monocytogenes*, *Campylobacter*, *Salmonella* | cgMLST, wgMLST | Foodborne disease | Foodborne surveillance and outbreak investigation |
| *Brucella* | cgMLST | Animal health | Outbreak investigation; disease monitoring under animal movements |
| *Klebsiella pneumoniae*, *Acinetobacter*, *Pseudomonas* | cgMLST, antimicrobial resistance | Public health | Antimicrobial-resistance characterisation; outbreak investigation in hospitals |

---

## S5. NGSManager, the general characterisation procedure

NGSManager is the general procedure with which the platform characterises bacterial and viral sequences. It is a module in the sense of the main article (*Steps and modules*): it contains no analytical code of its own, but composes steps already registered in the catalogue, and a public release is distributed with the COHESIVE Information System under the GNU Affero General Public License [[1]](#ref-ngsmanager).

The procedure starts from one of three inputs:

- the reads of a sequencing run, already converted and demultiplexed upstream by the software of the sequencer and listed in the sample sheet of the run;
- the raw reads of a sample (FASTQ);
- an assembly (FASTA).

It routes each sample by its declared organism, so that a single launch serves bacteria and the viruses for which a dedicated branch exists, while other viruses receive the common read processing. Every stage is a separate step that publishes its own typed result, so each of them can also be launched on its own or reused by other procedures, among them those developed with the IAEA and for reporting to EFSA. [Table S4](#table-s4) lists the steps that the procedure composes in the version operated in October 2026.

<a id="table-s4"></a>
**Table S4.** Steps composed by NGSManager in the version operated in October 2026, by input and organism. Each step runs only when it applies to the organism and to the inputs available. Stage prefixes as in [Table S1](#table-s1).

| Input or organism | Steps (stage, tool) |
|:--|:--|
| Sequencing run | import of the reads listed in the sample sheet of the run (0SQ); conversion and demultiplexing are done upstream by the software of the sequencer |
| Raw reads, every organism | read quality (0SQ, FastQC [[2]](#ref-andrews_fastqc) or NanoPlot [[3]](#ref-decoster2023nanopack2)); trimming (1PP, fastp [[4]](#ref-chen2018fastp)); coverage estimate (2AS); taxonomic screening (3TX, Kraken2 [[5]](#ref-wood2019kraken2)) |
| Bacteria | de novo assembly (2AS, Shovill [[6]](#ref-seemann_shovill)); species identification and contamination check (3TX, KmerFinder [[7](#ref-hasman2014kmerfinder), [8](#ref-larsen2014kmerfinder)] and ConFindr [[9]](#ref-low2019confindr)); MLST (4TY, mlst [[10](#ref-seemann_mlst), [11](#ref-jolley2018bigsdb)]); cgMLST and wgMLST (4TY, chewBBACA [[12]](#ref-silva2018chewbbaca)); serotyping (4TY, SeqSero [[13]](#ref-zhang2019seqsero2) and seq_typing [[14]](#ref-machado_seqtyping)); typing of the *Bacillus cereus* group (4TY, BTyper3 [[15]](#ref-carroll2020btyper3)); antimicrobial resistance, virulence and plasmids (4AN, ResFinder [[16]](#ref-bortolaia2020resfinder), AMRFinderPlus [[17]](#ref-feldgarden2021amrfinderplus), StarAMR [[18]](#ref-bharat2022staramr), PlasmidFinder [[19]](#ref-carattoli2014plasmidfinder) and pathotyping); annotation (4AN, Prokka [[20]](#ref-seemann2014prokka)); *flaA* typing for *Campylobacter* (4TY) |
| *Brucella* | in addition, reference mapping (2AS, Snippy [[21]](#ref-seemann_snippy)) |
| *Klebsiella* | in addition, species, MLST and resistance (3TX, 4TY and 4AN, Kleborate [[22]](#ref-lam2021kleborate)) |
| SARS-CoV-2 | mapping and consensus (2AS, iVar [[23]](#ref-grubaugh2019ivar)); lineage (4TY, Pangolin [[24]](#ref-otoole2021pangolin)) |
| West Nile virus | mapping (2AS, iVar and minimap2 [[25]](#ref-li2018minimap2)); lineage (4TY); Nextstrain nomenclature (4TY) |
| Lumpy skin disease virus | mapping (2AS, iVar); lineage (4TY, VAPOR [[26]](#ref-southgate2020vapor) with a reference set for this virus) |
| African swine fever virus | mapping (2AS, iVar); host-filtered de novo assembly (1PP and 2AS, Bowtie2 [[27]](#ref-langmead2012bowtie2) and SPAdes [[28]](#ref-bankevich2012spades)) |
| Assembly (FASTA) | assembly quality (QUAST [[29]](#ref-gurevich2013quast)), then the typing steps of its organism |

---

## S6. Custom pages of the user interface

The interface that users of GENPAT work with is a set of custom pages added to the user interface of CMDBuild. Each custom page is registered as a user-interface component of the platform, is granted to roles like any other object of the information model and is reached through the menus that are configured for each profile. [Table S5](#table-s5) groups the pages in operation in October 2026 by the task they support. A new page is written and built with the user interface by a software developer, while granting it to a role, or withdrawing it, and placing it in the menus of a profile are changes of configuration.

<a id="table-s5"></a>
**Table S5.** Custom pages of the GENPAT user interface in operation in October 2026, grouped by task.

| Task | Pages |
|:--|:--|
| Entering samples and metadata | upload of samples and files; addition and editing of metadata, including the metadata of partner networks; viewing of metadata; import of sequences from the National Center for Biotechnology Information (NCBI); import of lineages assigned by GISAID |
| Running and inspecting analyses | launching analyses on selected samples; viewing quality-control reports of raw reads; tree viewer; downloads |
| Grouping samples | management of tags; management of the cart |
| Presentation | dashboards; reports and their PDF rendering; generic pages and welcome page |
| Exchange | pre-acceptance of shipments declared by partner laboratories |
| Administration | menu manager and menu families; wizard for adding users; administrative utilities; publication of notifications |

---

## S7. Terms and abbreviations

### Terms

The definitions below give the meaning of the terms used throughout the article; the main article refers to them by number (for example, *Supplementary Note S7, D4*).

| | Term | Meaning |
|:--|:--|:--|
| D1 | **Configuration** and **configuration envelope** | a change made through configuration alters records of the platform, not its source code, and needs no new software release; the configuration envelope is the set of changes that can be made in this way |
| D2 | **Authorised user** | a user whose role allows a given configuration change within a given scope |
| D3 | **Role**, **profile** and **scope** | a user profile combines a role, such as LAB, Official or Project, with nodes of the metadata hierarchies (data provider, pathogen species, tags), and states what a group of users may see and do: which samples, fields, menus, analyses and downloads they can use; the scope is the part of the data on which a user may act |
| D4 | **Installation** and **tenant** | an installation (also node, instance or deployment) is one running copy of the platform; a tenant is an organisation at the root of a data provider hierarchy, which works in a shared installation and sees only the data it is entitled to |
| D5 | **Data provider** (or **requester**) and **source domain** | the data provider is the unit on whose behalf a sample is submitted, such as a competent authority, an institute or a laboratory; data providers form a hierarchy whose top is the tenant; a source domain is a named source of data or of terms, such as the records of an institution or a catalogue of species or matrix codes, and is recorded in the source field (S) of each metadata table |
| D6 | **Sample typology** and **upload profile** | the typology is the category of a sample, such as official samples, project material or proficiency testing, and decides how the sample is received and checked; an upload profile sets the files and checks that a role uses when uploading samples |
| D7 | **Sampling reason**, **tag** and **cart** | a sampling reason records why a sample was collected, such as a monitoring plan or an outbreak investigation; a tag is a named, persistent group of samples, created by users and kept over time, and tags are one kind of sampling reason; the cart is the current selection of samples of a user, cleared at logout |
| D8 | **Alias** | the code that a sample has in another system, such as the laboratory information management system (LIMS) or NCBI |
| D9 | **Catalogue** (controlled list) and **mapping** | a catalogue, also called a controlled list, vocabulary or dictionary, holds the allowed values of a field, such as species, matrices or sampling places, each with its source; a mapping links a term of one catalogue to the corresponding term of another, such as FoodEx2 or the NCBI Taxonomy |
| D10 | **Step**, **module** and **multi-sample analysis** | a step is a registered single-sample analysis, usually one versioned tool in a container, whose inputs, outputs and post-processing are declared once; a module, also called a procedure or pipeline, combines registered steps through a workflow file; a multi-sample analysis works on a collection of samples; the registered steps and modules form the catalogue of analyses, which runs on compute workers |
| D11 | **Typed result** and **execution settings** | a typed result is recorded together with its type, such as an assembly or an allelic profile, so that later steps can find it by type rather than by file name; its execution settings record how it was produced: its sample, inputs, parameters, execution and tool versions |
| D12 | **Quality rule** and **quality verdict** | a quality rule compares a value measured on a sample or on its results with a threshold; if at least one rule applies to a sample, the rules give it one quality verdict: OK, WARNING, FAIL or NONCOMPLETE |
| D13 | **Adapter** | code developed for one external system, such as an authority, a public archive or a laboratory information system |
| D14 | **Governance layer** and **infrastructure layer** | the governance layer holds the records that decide what the platform does, in five parts: information model, analysis integration, quality rules, access policy and interoperability; the infrastructure layer is made of the servers and services that run the work |
| D15 | **Epi-data** | the epidemiological data of a sample: pathogen species, matrix, host species, sampling place and sampling date |
| D16 | **Post-processing** | the part of a step that turns the files written by a tool into a result recorded by the platform |
| D17 | **Worker** | a computer that runs the analyses |

### Abbreviations

| Abbreviation | Meaning |
|:--|:--|
| BLAST | Basic Local Alignment Search Tool |
| cgMLST | core-genome multilocus sequence typing |
| COHESIVE | One Health Structure in Europe, an integrative project of the One Health European Joint Programme |
| CPU | central processing unit |
| ECDC | European Centre for Disease Prevention and Control |
| EFSA | European Food Safety Authority |
| EU | European Union |
| EUPAHW | European Partnership on Animal Health and Welfare |
| FAO | Food and Agriculture Organization of the United Nations |
| FASTA | text format for nucleotide sequences, used here for assemblies |
| FASTQ | text format for sequencing reads with their quality scores |
| FoodEx2 | food classification and description system of EFSA, revision 2 |
| IAEA | International Atomic Energy Agency |
| ISO/IEC | International Organization for Standardization / International Electrotechnical Commission |
| IT | information technology |
| IZSAM | Istituto Zooprofilattico Sperimentale dell'Abruzzo e del Molise "G. Caporale" |
| JIP AH&W | Joint International Programming on Animal Health and Welfare |
| LIMS | laboratory information management system |
| MCP | Model Context Protocol |
| MedNet 4OH | Mediterranean Network for One Health |
| MLST | multilocus sequence typing |
| NCBI | National Center for Biotechnology Information |
| NGS | next-generation sequencing |
| RC | Ricerca Corrente, the current-research funding of the Italian Ministry of Health |
| SPREAD | Spatiotemporal Pathogen Relationships and Epidemiological Analysis Dashboard |
| VETLAB | Veterinary Diagnostic Laboratory Network |

---

## References

1. <a id="ref-ngsmanager"></a>GENPAT–IZSAM (2026). *COHESIVE NGSManager: open-source Nextflow workflows for the analysis of microbial sequencing data.* <https://github.com/genpat-it/cohesive-ngsmanager>
2. <a id="ref-andrews_fastqc"></a>Andrews S (2026). *FastQC: a quality control tool for high throughput sequence data.* <https://www.bioinformatics.babraham.ac.uk/projects/fastqc/>
3. <a id="ref-decoster2023nanopack2"></a>De Coster W, Rademakers R (2023). NanoPack2: population-scale evaluation of long-read sequencing data. *Bioinformatics* 39(5): btad311. <https://doi.org/10.1093/bioinformatics/btad311>
4. <a id="ref-chen2018fastp"></a>Chen S, Zhou Y, Chen Y, Gu J (2018). fastp: an ultra-fast all-in-one FASTQ preprocessor. *Bioinformatics* 34(17): i884–i890. <https://doi.org/10.1093/bioinformatics/bty560>
5. <a id="ref-wood2019kraken2"></a>Wood DE, Lu J, Langmead B (2019). Improved metagenomic analysis with Kraken 2. *Genome Biology* 20(1): 257. <https://doi.org/10.1186/s13059-019-1891-0>
6. <a id="ref-seemann_shovill"></a>Seemann T (2026). *Shovill: faster SPAdes assembly of Illumina reads.* <https://github.com/tseemann/shovill>
7. <a id="ref-hasman2014kmerfinder"></a>Hasman H, Saputra D, Sicheritz-Ponten T, et al. (2014). Rapid whole-genome sequencing for detection and characterization of microorganisms directly from clinical samples. *Journal of Clinical Microbiology* 52(1): 139–146. <https://doi.org/10.1128/JCM.02452-13>
8. <a id="ref-larsen2014kmerfinder"></a>Larsen MV, Cosentino S, Lukjancenko O, et al. (2014). Benchmarking of methods for genomic taxonomy. *Journal of Clinical Microbiology* 52(5): 1529–1539. <https://doi.org/10.1128/JCM.02981-13>
9. <a id="ref-low2019confindr"></a>Low AJ, Koziol AG, Manninger PA, Blais B, Carrillo CD (2019). ConFindr: rapid detection of intraspecies and cross-species contamination in bacterial whole-genome sequence data. *PeerJ* 7: e6995. <https://doi.org/10.7717/peerj.6995>
10. <a id="ref-seemann_mlst"></a>Seemann T (2026). *mlst: scan contig files against PubMLST typing schemes.* <https://github.com/tseemann/mlst>
11. <a id="ref-jolley2018bigsdb"></a>Jolley KA, Bray JE, Maiden MCJ (2018). Open-access bacterial population genomics: BIGSdb software, the PubMLST.org website and their applications. *Wellcome Open Research* 3: 124. <https://doi.org/10.12688/wellcomeopenres.14826.1>
12. <a id="ref-silva2018chewbbaca"></a>Silva M, Machado MP, Silva DN, et al. (2018). chewBBACA: a complete suite for gene-by-gene schema creation and strain identification. *Microbial Genomics* 4(3): e000166. <https://doi.org/10.1099/mgen.0.000166>
13. <a id="ref-zhang2019seqsero2"></a>Zhang S, den Bakker HC, Li S, et al. (2019). SeqSero2: rapid and improved *Salmonella* serotype determination using whole-genome sequencing data. *Applied and Environmental Microbiology* 85(23): e01746-19. <https://doi.org/10.1128/AEM.01746-19>
14. <a id="ref-machado_seqtyping"></a>Machado MP, Halkilahti J, Mendes I, et al. (2026). *seq_typing: determines which reference sequence is more likely to be present in a given sample.* <https://github.com/B-UMMI/seq_typing>
15. <a id="ref-carroll2020btyper3"></a>Carroll LM, Cheng RA, Kovac J (2020). No assembly required: using BTyper3 to assess the congruency of a proposed taxonomic framework for the *Bacillus cereus* group with historical typing methods. *Frontiers in Microbiology* 11: 580691. <https://doi.org/10.3389/fmicb.2020.580691>
16. <a id="ref-bortolaia2020resfinder"></a>Bortolaia V, Kaas RS, Ruppe E, et al. (2020). ResFinder 4.0 for predictions of phenotypes from genotypes. *Journal of Antimicrobial Chemotherapy* 75(12): 3491–3500. <https://doi.org/10.1093/jac/dkaa345>
17. <a id="ref-feldgarden2021amrfinderplus"></a>Feldgarden M, Brover V, Gonzalez-Escalona N, et al. (2021). AMRFinderPlus and the Reference Gene Catalog facilitate examination of the genomic links among antimicrobial resistance, stress response, and virulence. *Scientific Reports* 11(1): 12728. <https://doi.org/10.1038/s41598-021-91456-0>
18. <a id="ref-bharat2022staramr"></a>Bharat A, Petkau A, Avery BP, et al. (2022). Correlation between phenotypic and in silico detection of antimicrobial resistance in *Salmonella enterica* in Canada using Staramr. *Microorganisms* 10(2): 292. <https://doi.org/10.3390/microorganisms10020292>
19. <a id="ref-carattoli2014plasmidfinder"></a>Carattoli A, Zankari E, García-Fernández A, et al. (2014). In silico detection and typing of plasmids using PlasmidFinder and plasmid multilocus sequence typing. *Antimicrobial Agents and Chemotherapy* 58(7): 3895–3903. <https://doi.org/10.1128/AAC.02412-14>
20. <a id="ref-seemann2014prokka"></a>Seemann T (2014). Prokka: rapid prokaryotic genome annotation. *Bioinformatics* 30(14): 2068–2069. <https://doi.org/10.1093/bioinformatics/btu153>
21. <a id="ref-seemann_snippy"></a>Seemann T (2026). *Snippy: rapid haploid variant calling and core genome alignment.* <https://github.com/tseemann/snippy>
22. <a id="ref-lam2021kleborate"></a>Lam MMC, Wick RR, Watts SC, Cerdeira LT, Wyres KL, Holt KE (2021). A genomic surveillance framework and genotyping tool for *Klebsiella pneumoniae* and its related species complex. *Nature Communications* 12(1): 4188. <https://doi.org/10.1038/s41467-021-24448-3>
23. <a id="ref-grubaugh2019ivar"></a>Grubaugh ND, Gangavarapu K, Quick J, et al. (2019). An amplicon-based sequencing framework for accurately measuring intrahost virus diversity using PrimalSeq and iVar. *Genome Biology* 20(1): 8. <https://doi.org/10.1186/s13059-018-1618-7>
24. <a id="ref-otoole2021pangolin"></a>O'Toole Á, Scher E, Underwood A, et al. (2021). Assignment of epidemiological lineages in an emerging pandemic using the pangolin tool. *Virus Evolution* 7(2): veab064. <https://doi.org/10.1093/ve/veab064>
25. <a id="ref-li2018minimap2"></a>Li H (2018). Minimap2: pairwise alignment for nucleotide sequences. *Bioinformatics* 34(18): 3094–3100. <https://doi.org/10.1093/bioinformatics/bty191>
26. <a id="ref-southgate2020vapor"></a>Southgate JA, Bull MJ, Brown CM, et al. (2020). Influenza classification from short reads with VAPOR facilitates robust mapping pipelines and zoonotic strain detection for routine surveillance applications. *Bioinformatics* 36(6): 1681–1688. <https://doi.org/10.1093/bioinformatics/btz814>
27. <a id="ref-langmead2012bowtie2"></a>Langmead B, Salzberg SL (2012). Fast gapped-read alignment with Bowtie 2. *Nature Methods* 9(4): 357–359. <https://doi.org/10.1038/nmeth.1923>
28. <a id="ref-bankevich2012spades"></a>Bankevich A, Nurk S, Antipov D, et al. (2012). SPAdes: a new genome assembly algorithm and its applications to single-cell sequencing. *Journal of Computational Biology* 19(5): 455–477. <https://doi.org/10.1089/cmb.2012.0021>
29. <a id="ref-gurevich2013quast"></a>Gurevich A, Saveliev V, Vyahhi N, Tesler G (2013). QUAST: quality assessment tool for genome assemblies. *Bioinformatics* 29(8): 1072–1075. <https://doi.org/10.1093/bioinformatics/btt086>
