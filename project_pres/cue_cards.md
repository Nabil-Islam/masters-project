# Cue cards

## 1. Title
- Name, supervisors (Dr Michael Hall, Prof Lachlan Coin), Doherty Institute
- One line: using whole-genome data to predict TB drug resistance, starting from the WHO catalogue

## 2. Tuberculosis at a glance
- Caused by *Mycobacterium tuberculosis*; mainly a lung disease, spread through the air
- Slow-growing bacterium: this is why culture-based testing takes weeks

## 3. TB incidence
- Burden concentrated in a few high-incidence regions (point to the map)
- Still one of the leading infectious causes of death worldwide

## 4. Drug resistance: cases
- Drug-resistant TB is a substantial and persistent share of cases
- Resistant cases need longer, more toxic regimens, so detecting resistance early matters

## 5. Drug resistance: classification
- Walk the hierarchy: mono-resistance -> MDR (INH + RIF) -> pre-XDR (+ fluoroquinolone) -> XDR (+ BDQ or LZD)
- Each step up removes treatment options

## 6. Current WGS pipeline
- Phenotypic testing is slow (~2 weeks or more)
- Targeted molecular assays only cover a few genes
- WGS: sequence the whole genome, call variants, look them up in a catalogue -> resistance prediction

## 7. The WHO catalogue
- International standard for interpreting mutations for drug susceptibility
- Grades each variant 1-5 by strength of association with resistance
- Weakest for newer drugs (BDQ, CFZ, DLM, LZD): few resistant isolates to learn from

## 8. Aims
- 1: find where the catalogue misses resistance (false negatives)
- 2: find candidate variants that could fill those gaps
- 3: build a neural network that starts from the catalogue and learns where it is wrong

## 9. Converting the catalogue for a neural network
- Grades 1-2 (associated with resistance) -> weight 1; everything else -> 0
- So the untrained network reproduces the catalogue's calls exactly
- Training can then only move away from the catalogue where the data supports it

## 10. Updating with expert rules
- Expert rules came with the 2023 update (2nd edition) of the catalogue
- *rpoB* RRDR (codons 426-452): any non-silent change -> RIF
- Every other rule is loss-of-function only (stop, frameshift, start loss, gene deletion; not in-frame indels): *katG* (INH), *pncA* (PZA), *ethA* (ETO), *tlyA* (CAP), *gid* (STP), *Rv0678*/*pepQ* (BDQ, CFZ), *ddn*/*fbiA-C*/*fgd1*/*Rv2983* (DLM)
- Applied to every isolate's variants regardless of phenotype, as TB-Profiler does
- Effects come from the SnpEff annotation in the VCFs
- "WHO + ER" = catalogue plus expert-rule variants: the second model throughout

## 11. Augmenting SNP lists from FN samples
- Idea: variants enriched in isolates TB-Profiler misses could be new resistance markers
- Fisher's test, then filters: lineage markers, already catalogued
- Work in progress: first version used test isolates; enrichment also needs lineage correction
- Not used in the results that follow

## 12. Single neuron
- Input: binary variant vector from each isolate's VCF (~26k variants for WHO, ~29k with expert rules; the diagram says 26k)
- Weights start at catalogue values; sigmoid gives a probability; threshold gives R/S
- One neuron per drug, so every weight belongs to one mutation: interpretable

## 13. All drugs
- 15 outputs, one per drug, sharing the same input
- Each output has its own threshold

## 14. Training schematic
- Train on isolates with phenotypes; loss compares prediction with lab result
- Anchored regularisation keeps weights near catalogue values unless the data says otherwise
- Threshold per drug set to match TB-Profiler's specificity

## 15. Evaluation design
- One fixed split by accession: 80% training (5 CV folds), 20% test, stratified per drug
- Test set held back and used once, for all tools
- Thresholds chosen on a validation fold, never on test
- Converges in ~15 epochs with learning rate 0.01

## 16. Specificity figure (establish this first)
- How to read it: blue = TB-Profiler; hollow = untrained catalogue model; filled = trained; stem = change from training
- Same test isolates for everyone
- Trained models sit at or just above TB-Profiler: by design, thresholds set to match it
- So the next slide compares sensitivity on equal footing
- Untrained catalogue models already sit close to TB-Profiler's specificity

## 17. Sensitivity figure
- Specificity fixed at TB-Profiler's level, so this is a fair comparison
- Stems show what training buys over the catalogue: EMB, the FQs, CFZ, LZD
- Red and green nearly overlap: the expert rules add little over the catalogue alone
- Point to fluoroquinolones: biggest gap to TB-Profiler, already there before training
- Newer drugs (BDQ, CFZ, DLM, LZD): low for every tool, few resistant isolates

## 18. Candidate mutations: first-line
- Volcano: x = effect (log odds ratio), y = significance
- Busy top-right: decades of selection pressure, possible compensatory mutations
- Exploratory: all isolates, not corrected for related strains

## 19. Candidate mutations: second-line group A
- FQs, BDQ, LZD: sparser; few resistant isolates for the newer drugs

## 20. Candidate mutations: second-line group B
- CFZ, cycloserine; terizidone not in the dataset
- CFZ caution: much of its signal came from one cluster of related isolates

## 21. Candidate mutations: second-line group C
- DLM, ETO, AMK, PAS
- ETO busy: shared mechanisms with INH (*inhA*)

## 22. Group C: drugs not in dataset
- No phenotype data for pretomanid or prothionamide

## 23. Model performance (key slide)
- Fair comparison: same isolates, same specificity as TB-Profiler
- Training improves on the catalogue it starts from: EMB 0.81 -> 0.87, LFX 0.72 -> 0.76, MFX 0.73 -> 0.77, CFZ 0.03 -> 0.13
- Close to TB-Profiler on most drugs: within 0.03 for INH, RIF, EMB, STP; DLM tied (0.17)
- ~0.05-0.10 behind for AMK, KAN, CAP, ETO, PZA
- Biggest gap: fluoroquinolones (LFX -0.14, MFX -0.16), present before training, so it points at the features
- Newer drugs: differences of 1-5 isolates (BDQ 5 vs 10 of 23), so treat as uncertain
- WHO + ER ~ WHO: the expert rules, applied as WHO defines them, add little on this data
- Penalising false positives more in the loss didn't help (negative result)
- **If asked about earlier results:** an earlier version showed a large DLM gain (0.48). Two causes: expert-rule variants were collected from resistant isolates only (test set included), and some rules were applied more broadly than WHO specifies (any missense rather than loss-of-function). Fixing both removed the gain.

## 24. Candidate mutations: summary
- First-line busy, second-line sparse
- Class imbalance: rare resistance can't pass the significance filters
- These plots are the first, unstratified pass
- Re-analysis controlling for lineage and MDR status (CMH test) removes most candidates: EMB 303 -> 1, CAP -> 0
- What survives for ETO is mostly one outbreak cluster (lineage 4.8, one study) -> bacterial GWAS next

## 25. PE/PPE genes
- ~10% of the genome usually masked; we kept it in
- It does contain FN-associated variants (e.g. *PPE54*, *PPE51*, *PPE50*)
- Caveat: *PPE54* is enriched across RIF, INH and EMB, which is the pattern of an MDR-linked variant; controlling for MDR removes most such signals
- Treat these as candidates, not mechanisms

## 26. Limitations
- Few resistant isolates for BDQ, LZD, DLM, CFZ (23-30 in test): wide uncertainty; one split, no confidence intervals yet
- Low-frequency (heteroresistant) variants not called: likely the FQ gap (*gyrA*/*gyrB* mutations are well catalogued, so they're being missed, not unknown)
- Features are individual variants: a frameshift never seen in training carries little signal, even though the rule covers it
- Enrichment: lineage and MDR now controlled; clonal clusters below the resolution of the lineage calls remain (ETO)

## 27. Next steps
- McNemar tests and confidence intervals; thresholds from all 5 CV folds instead of one
- Features: minor-allele calls first (FQ gap), then gene-level loss-of-function
- Class imbalance for rare drugs: resampling / augmentation (note: class weighting is already a version of this and didn't help at matched specificity)
- Bacterial GWAS with relatedness correction, then rebuild the filtered model
- Richer architectures: cross-resistance layer (built), CNNs on sequence context (could generalise to unseen variants), weighed against interpretability
- More resistant isolates for newer drugs (BPaLM); candidates after re-analysis

## 28. Acknowledgements
- Thank supervisors (Michael Hall, Lachlan Coin) and the Coin lab
- Leave this slide up during questions

## 29. References
- (Skip unless asked)

## 30. Supplementary: F1
- Backup only; F1 combines precision and sensitivity

## 31. Supplementary: weighted loss
- Backup for "how did you tune the loss?"
- α: extra weight on resistant isolates; λ: false-positive cost; γ: focus that cost on actual false positives
- 27 settings, 5-fold CV, best was the original loss

## Likely questions
- **Why not the filtered SNPs?** Chosen partly using test isolates, and confounded by related isolates (CFZ: 269 variants from ~18 isolates). Re-run stratified by lineage and MDR status removes most candidates; what survives for ETO is one outbreak cluster. A bacterial GWAS is the next step. The WHO and ER results don't depend on it.
- **Earlier results showed more wins?** Two separate fixes changed the numbers. The earlier comparison ran the model at lower specificity than TB-Profiler, on different isolates. And the earlier expert-rule list was collected from resistant isolates only, with some rules applied more broadly than WHO specifies. Fixing both gives the current results.
- **So does it beat TB-Profiler?** Not yet. At matched specificity it comes close on most drugs and is clearly behind on the fluoroquinolones. It does improve on the catalogue it starts from.
- **Are the differences significant?** Not formally tested yet. For the newer drugs they are 1-5 isolates, so likely within noise. McNemar tests and confidence intervals are next.
- **Why not a deeper network?** The gap is in the features; a more complex model can't use information that isn't in the input. A CNN over gene sequence is the one architecture change that could add information, by generalising to unseen variants.
- **What about resampling for the rare drugs?** Over- and under-sampling do much the same job as class weights, which I tuned across 27 settings with no gain at matched specificity. Imputing missing phenotypes from correlated drugs is the more promising version of that idea.
- **Why compare with TB-Profiler?** Widely used, open-source, built on the same WHO catalogue: it's catalogue lookup done well, so it shows whether learning adds anything. Its calls were available per isolate, so both tools are compared on the same isolates at the same specificity. Call it the reference tool, not the gold standard (that's phenotypic testing).
- **Why build on the WHO catalogue?** Far more evidence than I could learn alone (~50k isolates; I have ~100 resistant for BDQ). Trusted and interpretable: every weight is one mutation, anchored to its catalogue value. Clean comparison: the untrained model *is* the catalogue.
- **Isn't that circular? The catalogue may include your isolates.** Partly, yes: makes the starting point optimistic, but equally for TB-Profiler, so the comparison stays fair.
- **Why focus on false negatives over false positives?** FN: resistant infection treated as susceptible: treatment failure, more resistance, onward spread. FP: unnecessary second-line drugs, serious but recoverable. FNs are also where unknown mechanisms are. Design follows: hold FP rate at TB-Profiler's level, then recover as many FNs as possible. Caveats: some FNs are phenotype errors (EMB, PZA testing less reliable) or low-frequency variants.
- **Expert rules use phenotypes too, don't they?** Yes, WHO's (e.g. cross-drug grade upgrades), but from WHO's data: external evidence. The issue here is that *this study's* phenotypes, test isolates included, decided which variants became features.
- **Was the ER issue leakage or selection bias?** Both: feature selection using the outcome (selection bias), and it used test labels (leakage). Plain version: "the test isolates helped decide which variants went into the model." Now fixed: rules are applied to every isolate regardless of phenotype.
- **Then what's the actual contribution?** A working prototype: a catalogue-initialised, interpretable model evaluated fairly against TB-Profiler at matched specificity; training improves on the catalogue; and a diagnosis of where the remaining gap lies (features, not training), with clear next steps.
