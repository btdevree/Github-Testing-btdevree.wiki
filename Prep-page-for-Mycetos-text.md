# Project Strategy Overview

This project seeks to identify peptides and related compounds that help inform us of the mechanisms _Madurella mycetomatis_ uses to evade clearance by the immune system. The primary goal is to find information about what investigations routes might be productive, the secondary goal is to find hit compounds that can be modified or used as controls to find new lead compounds. Additionally, we keep a close eye out for opportunities to rationally test existing approved and experimental therapeutics based on new hypotheses.

Note that the original author of this page, Brian DeVree (btdevree), is an experienced biochemist but is new to mycetoma research (as of 2026). It is expected that some of the questions asked are already answered in the literature, but hopefully having both the questions and answers recorded may also help future new contributors become informed quickly as well.

## Organization

This page is organized with a series of hypotheses and related questions, some of which are specific and others very general. They are numbered for easier reference in comments and contributions, and the intention is that each hypothesis is updated with new suggestions and information from the Mycetos community. Suggested compounds are collected, along with not-yet-completed methods for finding compounds, and sorted into groups based on the model systems and types of experiments needed to test them effectively. Tag compound names in **bold** once in the text for easier retrieval.  

## Hypotheses

### Hyp 1: General features of disease etiology 
From information collected in reviews, mycetoma is caused by at least 80 different species of fungus and bacteria, and is associated with arid regions and soil poor in calcium and sodium ([El Yachioui et al. 2021](https://doi.org/10.1007/s00253-025-13580-5)). Patient populations skew towards people with low socio-economic status, poor access to healthcare, who work in agriculture, and are most frequently young and otherwise healthy males, but the disease is not strictly confined to this demographic ([Clark et al. 2024](https://doi.org/10.1093/mmy/myae044)).

This information restricts the most likely mechanisms of the disease etiology substantially. The high number of causative species and the fact that they can belong to several different genera and kingdoms of life is highly suggestive that the fundamental feature(s) that lead to persistent infection is caused by, 
1)  General and common molecules created or derived from the fungus/bacteria rather than highly human-specific toxins or effectors typical of co-evolved pathogens and/or,
2)  Dysfunction or deficiency of the human immune system that is common, i.e., not caused by rare mutations.

Additionally, the arid and ion-poor environment might be expected to lead to organisms that can naturally form highly protective cell walls and/or biofilm structures to protect from desiccation as well as be expected to aggressively acquire and store essential nutrients like calcium and sodium during brief wet periods.

TO DO
Research - Does _Madurella_ have any identifiable quorum sensing or social genes? Does it make unusual toughening modifications to its cell wall that humans lack effective PAMP response to or lack _in-situ_ degredation capacity for cleanup? 

MOLECULES
None suggested 

### Hyp 2: Detoxification of zinc and copper neutrophil/macrophage attack

One feature of grains from _Madurella mycetomatis_ is that they are substantially enriched in zinc and copper compared to surrounding tissues ([Ibrahim et al. 2013](https://doi.org/10.1371/journal.pone.0057774)). This is particulary interesting, as one of the anti-microbial actions of neutrophils and macrophages is to attempt to flood a target in a phagosome with toxic levels of zinc and copper while at the same time depriving them of iron and manganese ions ([Niederweis et al. 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4521620/)). This is accompanied by a flood of reactive oxygen species, mainly hydrogen peroxide, into the phagosome region by stimulation of multiple pathways to create a "respiratory burst" designed to kill the microbe  ([Canton et al. 2021](https://doi.org/10.3389/fimmu.2021.734229)). Copper ion can participate in a Fenton-like reaction with the hydrogen peroxide to generate highly reactive, short lived hydroxyl radical molecules that further increases the toxicity of the respiratory burst inside the phagosome vesicle or invaginated region ([Leng et al. 2026](https://doi.org/10.3390/vetsci13060511)). It is also noted in this review that copper promotes activation of the NF-&kappa;B pathway that leads to macrophages switching to the anti-inflammatory M2 type that cleans up the infection site after the initial agressive immune response.  

_Mycobacterium tuberculosis_, the causitive agent of tuberculosis, is known to resist zinc influx by induction of gene _CtpC_, a P<sub>1</sub>-type heavy metal-transporting ATPases ([Botella et al. 2011](https://doi.org/10.1016/j.chom.2011.08.006)). The elevated copper and zinc concentration in a mycetoma grain is also suggestive of proteins or chemicals with ion binding sites that get caught in the cement matric or melanized layers. Potential interventions points might disrupt this process, but simple experiments could also be designed (maybe have already been done?) by adding extra ions or chelators to developing grains. 

To DO
- Examine _Madurella mycetomatis_ genome for P<sub>1</sub> ATPases, search for known molecules that inhibit this target class
- Look for abundently secreted metal binding proteins in _Madurella mycetomatis_ gene expression & proteomics datasets
- Look for known inhibitors of macrophage copper/zinc transporters

### Hyp 3: Calcium sequestration and storage links bone degradation and grain cement formation

One consequence of _Madurella mycetomatis_ living with calcium poor soils and arid seasons might be an aggressive approach to calcium intake, when available, and sequestration for hard times. This behavior would be consistent with mycetoma's more aggressive expansion into bone compared to its slower progression through other types of tissues ([El Yachioui et al. 2025](https://doi.org/10.1007/s00253-025-13580-5)).

A mechanism like this would likely be mediated by fungal secretion of high-affinity calcium binding chemicals or proteins that are re-internalized by cell surface receptors or collected by endocytosis, similar to iron siderophore systems. The calcium would then be deposited into vacuoles for future use. A review with known families of fungal calcium ion channels and pumps can be found here ([Lange and Pieter 2020](https://doi.org/10.3389/fmicb.2019.03100)) and has good starting points for comparison to _Madurella mycetomatis_ genes.

An additional possibility might be a mechanism where something from _Madurella mycetomatis_ activates existing osteoclasts in the bone tissue, causing bone degradation unbalanced by sufficient osteoblast activity. This would suggest looking for cytokine-like ligands that mimic receptor activator of nuclear factor kappa-B ligand (RANKL), osteoprotegerin (OPG) or other TNF family cytokines. It seems reasonable that such ligands might also work against other phagocytosing cells such as the macrophages and neutrophils that fail to correctly clear the mycetoma grain.

To DO
- Examine _Madurella mycetomatis_ genome for calcium channels, search for known molecules that inhibit this target class
- Look for abundently secreted calcium binding proteins in _Madurella mycetomatis_ gene expression & proteomics datasets
- Look for TNF family ligands in _Madurella mycetomatis_, test any known TNF family inhibitors

### Hyp 4: Vitamin D deficiency or interference enables bone degradation and inhibits macrophage phagosome function
Another potential cause of both increased susceptibility to bone loss due to _Madurella mycetomatis_ infection and impaired macrophage function could be vitamin D deficiency. 

It is important for serum calcium levels to be maintained at a very tight level, which is a process controlled by parathyroid hormone (PTH) and calcitriol, the active form of vitamin D. When sufficient vitamin D is available, these two hormones stimulate calcium release into blood form, in order of preference, 1) increased intestinal intake, 2) improved recovery in the kidneys, and 3) increased demineralization of bone. When vitamin D is deficient, calcium homeostasis inappropriately relies too heavily on bone demineralization, the last-preferred calcium source ([Bikle 2025](https://www.ncbi.nlm.nih.gov/books/NBK278935/)), and would presumably lead to less resistance to other stressors that cause bone demineralization as well, such as mycetoma infection. 

Separate from its job as a calcium regulator along the PTH, calcitriol also has a prominent role in the immune system, generally enhancing the innate immune response primary mediated by neutrophils and macrophages and suppressing/delaying the adaptive immune response driven by dendritic and T/B cells ([Bikle 2025](https://www.ncbi.nlm.nih.gov/books/NBK278935/)). One of the mechanisms used by tuberculosis to hide inside macrophages is to interfere with the vitamin D signaling pathway to prevent effective phagocytosis response and release of antimicrobial peptides ([Martino et al. 2019](https://doi.org/10.3389/fped.2019.00350)). In fact, it is thought that early successes of intervention in tuberculosis cases by giving cod liver oil and spending time in sunny sanitoriums were likely underpinned in alleviating vitamin D deficiency in patients ([Martineau 2021](https://doi.org/10.1017/S0029665111003326)). 

It is worth noting that vitamin D is deficiency is common, with about half of people globally having less than adequate levels and 15% having deficient levels ([Cui et al. 2023](https://doi.org/10.3389/fnut.2023.1070808)). If a person is not able to gain enough vitamin D by sun exposure, it is not very easy to get sufficient levels by diet without access to fatty fish or fortified milk/grain products, which would be influenced significantly by poverty in many countries and could be a link to mycetoma's prevalence in people with low socioeconomic status.

Vitamin D is well studied and many potential points of intervention can be found to test the hypothesis.

TO DO:
- Phosphate co-regulation with vitamin D - Fibroblast growth factor 23.
- Application of LL-37 or SAAP-148 mimic stimulated innate response.
- Application of IFN-&gamma; counters vitamin D inhibition of presentation to T cells.
- Application of IL-10 mimics vitamin D stimulation of Treg, allowing greater immune tolerance.
- Skin wounding upregulates CYP27B1 expression (and conversation of vitamin D metabolites into calcitriol) in keratinocytes, could be a side-effect of surgery that helps with mycetoma clearance.
- Processing of Cathelicidin into LL-37 requires neutrophil enzyme Proteinase 3 (PRTN3), look for _Madurella mycetomatis_ protease inhibitors that hit this.

### Hyp 5: Iron siderophore inhibits immune response

During an infection, it the human immune system works to inhibit access of the microbe to iron. A common counter to this low iron availability is for the microbe to secrete siderophores, high-affinity iron-binding molecules that bind what little iron remains and are taken back into the cell by a specific transporter. Recent work by [Abugessaisa et al. 2025](https://doi.org/10.1038/s41467-025-60875-2) shows that _Madurella mycetomatis_ is no different in this regard and synthesizes a fusarinine C-type extracellular siderophore. A straightforward intervention strategy is to test treatment with any existing siderophore synthesis enzyme inhibitors to deprive _M. mycetomatis_ of this ability.

An interesting possibility is that, at least in the context of mycetoma disease, the primary function of siderophore activity might be local depletion of iron for use by neutrophils and macrophages using a mechanism outside of these cells' own signaling network for controlling iron metabolism. Iron deficiency is associated with macrophage M2-type activation, where the cells are more focused on tissue repair than aggressive antimicrobial activity, and seems to generally decrease neutrophil activity, possibly with an increased propensity for release of neutrophil extracellular traps ([Ni et al. 2022](https://doi.org/10.3389/fimmu.2022.816282)). Especially considering _Madurella mycetomatis'_ established propensity to shrug off the ROS-based attacks from these phagocytic cells, it could be imagined that a slow innate immunity attack on the fungus might end up leaving an excess of exhausted cells around the fungal grain, providing a source of necrotic tissue as a fungal nutrient source. It is noted in [Abugessaisa et al. 2025](https://doi.org/10.1038/s41467-025-60875-2) that _M. mycetomatis_ can obtain iron directly from loaded ferritin, an intracellular iron storage protein that is highly conserved throughout all life, without prior release of the iron into solution, providing the fungus with an alternative route to obtain iron from the cytoplasmic contents of the immune cells originally sent to attack it.

TO DO:
- Test addition of iron chelators or loaded ferritin to animal models to see grain growth and disease progression.
- Genetic or pharmacological analysis to see if an iron sidrophore importer exists in _M. mycetomatis_.
- Does ferritin stimulate endocytosis in _M. mycetomatis_? Is _M. mycetomatis_ siderophore able to enter human immune cells?

### Hyp 6: Oxidized lipids - leukotriene-like and endocannabinoid-like compounds manipulate neutrophil and macrophages response and pain perception 

It is notable that a mycetoma grain is both lipid-rich and is the site of both melanization and attack by ROS generation. This might create an environment where the lipid molecules can be modified into bioactive lipid compounds, albeit in a pretty chaotic chemical environment. Unfortunately, I have so far failed to identify any detailed studies of the lipid species created by _M. mycetomatis_ or similar fungi, but it is common in general for filamentous fungi to incorporate long-chain polyunsaturated fatty acids like arachidonic and linoleic acid in their cell membranes and for use in their own signaling pathways ([Lin and Peng 2025](https://doi.org/10.1080/21505594.2025.2561826)). Various types of oxylipins can be created by pathogenic fungi using oxygenases, producing eicosanoids from arachidonic acid precursors that have action against mammalian systems or jasmonic acid-type compounds from linoleic acid with activity against plants ([Fischer and Keller 2016](https://doi.org/10.1007/s12275-016-5620-z). Similar reactions could be made directly by the various ROS species present at the interface between immune cells and _M. mycetomatis_ cell walls, or catalyzed by oxygenases expected to be present for melanization, such as cytochrome P450s (heme containing) or laccases (multicopper active site).

A curious feature of mycetoma is that the lesions are typically painless, even when the wounds are quite extensive and appear like they should be quite painful. It has been suggested that the fungus itself might make anesthetic compounds, although I have not been able to identify any studies that identify such compounds or confirm other aspects of this hypothesis. In support of this theory, however, this does seem to be the only possibility that can cause analgesia and also agrees with the finding that mycetoma lesions tend to spare nerves from damage ([Fahal et al. 2025](https://doi.org/10.1038/s41467-025-64908-8)). I would propose that a good candidate for such an anesthetic compound might be the arachidonic acid-derived endocannabinoids ([Barrie and Manolios 2017](https://doi.org/10.5152/eurjrheum.2017.17025)) and/or other similar N-acylethanolamine compounds from other fatty acid precursors, especially as they require relativly simple and common enzymatic processing ([Uyama et al. 2025](https://doi.org/10.3390/ijms26073359)). These compounds could likely target the endocannabinoid CB2 receptor in particular, is known to be antinoicecptive and found throughout peripheral tissues, but the CB1, PPARα, TRPV1, GPR55, GPR119, and GPR119 receptors are also reported to respond to ths type of lipid and have anti-inflammatory effects. Additionally, it is notable how many synthetic cannibinoid agonists have ring structures even when the endocannibinoids themselves do not ([Vemuri and Makriyannis 2015](https://doi.org/10.1002/cpt.115)), and it is easy to imagine the how the action of cyclooxygenases and melanin laccases on unsaturated lipids at the macrophage-fungal interface might create modified N-acylethanolamine-type molecules that can similarly act as CB1 or CB2 agonists but that are not normal human metabolites. 

TO DO:
- Can pain-supressing endocanniboid-like or N-acylethanolamine compounds be isolated from grains? 
- Clinical question: do mycetoma legions also supress response to painful heat due to TRPV1 interaction?
- Clinical question: have systematic trials with combination therapy of antifungal and COX2 inhibitors been tested, as suggested by the case study reported by [Dupont et al. 2016](https://doi.org/10.1016/j.mycmed.2016.03.003)? NOTE: related case study with sporotrichosis here ([Seibert et al. 2022](https://doi.org/10.1016/j.riam.2022.01.003)), but I can't get the paper.
- Quite a few existing drugs are available to modify these pathways and enzymes, but we would probably need a good mammalian _in vivo_ disease model with lipidomics support to design quality studies.

### Hyp 7: Oxidized lipids - macrophage becomes foam cell-like

Macrophages and some other cell types are known to be transformed into a phenotype characterized by reduced motility and an extensive collection intracellular lipid bodies, known as foam cells for their histological appearance. These cells are well known as major contributors to arterial plaque development in atherosclerosis, but are also found to contribute to the pathology of Alzheimer's disease and diabetes. Interestingly, tuberculosis granulomas also create foam cells that include mycolic acid, a very long lipid that comes from the pathogen, as opposed to the cholesterol accumulation derived from oxidized LDL particles typically found in foam cells during atherosclerosis ([Florance and Ramasubbu 2022](https://doi.org/10.3390/ijms24010589)).

A lot of work is currently being done to understand this phenomenon from not only the diverse research areas mentioned above, but additionally from those pursuing anti-cancer immunotherapy, as foam cell-type macrophages are also commonly found in tumors and appear to be important in preventing immune system recognition of the cancerous cells ([Wu et al. 2019](https://doi.org/10.15252/emmm.201910698)). With so many large fields of research contributing to the work, there are lots of existing drugs, genes, and procedures ready to test for relevance to mycetoma, but it does also mean that the body of literature on the topic is massive and will take an extra-long time to survey. So far, the most interesting candidate gene I have come across is CD36, a macrophage cell-signalling scavenger receptor and long chain fatty acid transporter that is also found in a number of other cell types. Besides being closely linked to enabling the foam-cell phenotype, it is also a known target of regulation by both tuberculosis and leishmania pathogens that hide inside macrophages and a known target for binding of malaria protein PfEMP1 ([Hsieh et al. 2016](https://doi.org/10.1038/ncomms12837)) and helps direct an effective innate immune response in the inital phase of malaria infection ([Thylur et al. 2017](https://doi.org/10.1074/jbc.M117.781294)). CD36 KO mice are viable, and naturally mutated or CD36 deficient phenotypes are found in human, so genetic analysis and high-quality mouse studies should be quite possible on this receptor.

TO DO:
- Does CD36 transport lipids from _M. mycetomatis_, either something unusual like mycolic acid accumulation from TB or oxidized lipids from ROS activity?
- Find CD36 inhibitor drugs to test with human blood samples and mouse CD36 KO studies.
- Comorbidity with malaria, genetic analysis to see if CD36 mutants are depleated/enriched in patients. 
- Make PfEMP1 CIDRα2.8 and other CD36-binding CIDR domains.
- See if HMM model from Hsieh et al. can also find _M. mycetomatis_ protein domains that match.

### Hyp 8: Necrotroph lifestyle - melanization protects from plant defense compounds and neutrophil attack

It is suggested that _Madurella mycetomatis_ is normally a soil fungus, gaining nutrition primarily through necrotrophic metabolism of biomass and is associated with acacia species, which are commonly thorny and provide the deep inoculation needed to initiate the disease ([Hassan et al. 2021](https://doi.org/10.1093/trstmh/trab076)). It is also capable of melanization, giving the mycetoma grains from this species their characteristic dark black color. One major class of commonly secreted enzymes the participate in both lignified biomass degradation and melanization are the multicopper-containing laccase enzymes. These enzymes transfer electrons from phenolic compounds to molecular oxygen, releasing 2 water molecules for every 4 phenolic free radicals produced, and these radicals can polymerize to become large complex polymers like lignin or melanin. Alternatively, the laccases can oxidize the phenolic parts of the polymers themselves and the free radical causes breakage of existing linkages and eventual breakdown into more oxidized fragments. Laccases can also be used to create or destroy soluble aromatic-containing molecules like fungal pigments and plant defense compounds like flavonoids and alkaloids ([Li et al 2026](https://doi.org/10.1038/s42003-026-10224-w)).

[Lim et al. 2022](https://doi.org/10.1093/mmy/myac003) applied several melanization inhibitors to _Galleria mellonella_ larvae infected with _M. mycetomatis_, targeting the pathways that create the reduced phenolic precursor compounds that are subsequently polymerized. While the effects of the inhibitors were complex, the study did establish that, 1) inhibition of melanization increases effectiveness of the antifungal itraconazole, 2) melanization of the grains requires a capsule, but the grains can form without capsules and remain toxic even without melanization, and 3) there are signs that DHN-, DOPA-, and HGA-based melanization pathways are all possible in _M. mycetomatis_ and likely can be induced under the appropriate conditions. It may also be possible to weaken the fungus by inhibition of the final oxidation and polymerization reactions that take place outside of the plasma membrane, catalyzed by phenoloxidases such as tyrosinase and laccase. The laccases in particular are known to support promiscuous activity ([Molpeceres et al. 2026](https://doi.org/10.1021/acscatal.6c02012)) and might also modify endogenous compounds involved in the immune response to mycetoma infection, and the high concentration of copper found in the grains would be consistent with the involvement of large quantities of these multi-copper enzymes.

TO DO:
- Identify any multicopper phenoloxidases secreted by _M. mycetomatis_, especially those induced in the grains. Test effect of recombinant enzymes on human or mouse peripheral blood mononuclear cells.
- The cystine-rich peptide PhenolOxidase Inhibitor (**POI**) from housefly is endogenously conjugated with dopamine and inhibits phenoloxidase ([Daquinag et al. 1999](https://doi.org/10.1021/bi9819834)), should test this and search for related peptides.
- Nasty chemicals like cyanide and azide are known to inhibit copper enzymes, but are there any related compounds with less-broad toxicity for testing?


### Hyp 9: Necrotroph lifestyle - hypersensitive response effectors also hit old pathway or basic metablites in humans
saponin degrdation enzymes, bcspl1 induce hr
### Hyp 10: Symbiotic lifestyle - calcium signalling of others from common symbiotic signaling pathway manipulates immune response
Ca++ pulses
### Hyp 11: Symbiotic lifestyle - glycosaminoglycan is shared target of plant symbiosis and mammealian fungal recognition
NOD factors, aggrecan binding GlcNAc, LysM domains