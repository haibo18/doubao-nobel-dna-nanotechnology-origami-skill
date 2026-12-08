# DNA Nanotechnology and DNA Origami: Programmable Molecular Self-Assembly (Seeman–Rothemund–Shih)

- Date: 2026-12-09 01:10 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved

## Background

DNA is usually treated as the carrier of genetic information. DNA nanotechnology instead uses the sequence specificity of complementary base pairing (A–T, G–C) as a programmable molecular engineering language: single strands and short oligonucleotide "staple strands" self-assemble into designed two- and three-dimensional nanostructures and nanomechanical devices. It sits at the intersection of chemistry and nanoscience: the central problem is how sequence design and strand hybridization organize molecular building blocks into structures of defined geometry that can addressably array other molecules.

**Milestone papers**:

- Nadrian C. Seeman, "Nucleic acid junctions and lattices", *Journal of Theoretical Biology* 99(2):237–247, November 1982, DOI 10.1016/0022-5193(82)90002-9. The paper envisaged assembling branched DNA junctions through sticky-end complementarity into ordered two-/three-dimensional lattices, laying the conceptual foundation for using DNA as a non-biological programmable material.
- Bernard Yurke, Andrew J. Turberfield, Allen P. Mills Jr., Friedrich C. Simmel, Jennifer L. Neumann, "A DNA-fuelled molecular machine made of DNA", *Nature* 406:605–608, 2000, DOI 10.1038/35020524. A DNA tweezer driven by strand displacement, cycled open and closed by a "fuel strand", an early representative of DNA nanomechanics.
- Paul W. K. Rothemund, "Folding DNA to create nanoscale shapes and patterns", *Nature* 440:297–302, 16 March 2006, DOI 10.1038/nature04586. The DNA origami method: a single ~7-kilobase scaffold strand together with more than 200 short oligonucleotide staples self-assembles in one step into arbitrary two-dimensional shapes about 100 nm across with a spatial resolution of about 6 nm (squares, disks, five-pointed stars, smileys), programmable with words and images on the surface, and further assembled into extended lattices and a hexamer of triangles (~30-megadalton molecular complex).
- William M. Shih, Joel D. Quispe, Gerald F. Joyce, "A 1.7-kilobase single-stranded DNA that folds into a nanoscale octahedron", *Nature* 427:618–621, 2004, DOI 10.1038/nature02307.
- Shawn M. Douglas, Hendrik Dietz, Tim Liedl, Björn Högberg, Franziska Graf, William M. Shih, "Self-assembly of DNA into nanoscale three-dimensional shapes", *Nature* 459:414–418, 2009, DOI 10.1038/nature08016; Hendrik Dietz, Shawn M. Douglas, William M. Shih, "Folding DNA into twisted and curved nanoscale shapes", *Science* 325(5941):725–730, 2009, DOI 10.1126/science.1174251. Extending origami from two to three dimensions, and realizing twisted and curved nanoscale shapes.
- Shawn M. Douglas, Ido Bachelet, George M. Church, "A Logic-Gated Nanorobot for Targeted Transport of Molecular Payloads", *Science* 335(6070):831–834, 17 February 2012, DOI 10.1126/science.1214081. An aptamer-encoded logic-gated DNA origami nanorobot (hexagonal barrel, ~35×35×45 nm; 7308-base M13mp18-derived scaffold, 196 staple strands) that recognizes cell-surface proteins, opens conditionally, and releases payloads such as antibody fragments.

**Key researchers**:

- **Nadrian C. "Ned" Seeman**: born 16 December 1945 in Chicago; died 16 November 2021. BSc University of Chicago (1966), PhD in crystallography/biochemistry University of Pittsburgh (1970), postdoctoral MIT (with Alexander Rich); SUNY Albany, then New York University Department of Chemistry from 1988. Widely recognized as the founder of DNA nanotechnology: assembled the first three-dimensional DNA cube in 1991 and realized designed three-dimensional DNA crystals in 2009; Feynman Prize in Nanotechnology 1995; shared the 2010 Kavli Prize in Nanoscience with Donald Eigler.
- **Paul W. K. Rothemund**: California Institute of Technology (Caltech), inventor of the DNA origami method.
- **William M. Shih**: Harvard Wyss Institute for Biologically Inspired Engineering / Dana–Farber Cancer Institute, leading figure in three-dimensional DNA origami and DNA nanostructures.
- **Hendrik Dietz**: Technical University of Munich, leading figure in twisted/curved three-dimensional DNA structures and DNA assemblies.
- **Shawn M. Douglas, George M. Church, Ido Bachelet**: Harvard Wyss Institute team, logic-gated DNA nanorobot.
- **Bernard Yurke**: formerly Bell Labs/Lucent, leading figure in DNA tweezers and strand-displacement molecular machines.

**Applications and fabrication**: The origami scaffold is typically a single-stranded DNA derived from M13mp18 phage (~7308 nucleotides), while staples are chemically synthesized oligonucleotides. Design uses computer-aided tools such as caDNAno; after mixing, one-pot annealing (rapid heating followed by slow cooling) completes self-assembly; products are characterized by transmission electron microscopy (TEM) and electron cryotomography. Potential applications include programmable nanomedicine and targeted delivery carriers, templated site-specific arrangement of metal nanoparticles/proteins, nanophotonic and plasmonic structures, DNA computing and nanomechanical devices, and directed-orientation tools to aid crystallization of biological macromolecules.

As of this survey, DNA nanotechnology and DNA origami as a direction have not yet received the Nobel Prize in Chemistry.

## Proposition

The open goal recorded here is not to restate existing self-assembly results, but to formalize the design-and-assembly relationship along the chain "sequence design – strand hybridization – geometric structure – addressable arrangement" as a statement to be verified:

1. **Sequence–structure assemblability**: given a target three-dimensional shape and the scaffold/staple sequence design, under thermal annealing and strand-displacement dynamics, whether the structure folds into the target conformation at sufficient yield. A formalizable open question is under what conditions sequence complementarity and staple layout together with the target geometry make the target configuration free-energy stable and foldable without misfolding.
2. **Addressable arrangement and functional integration**: the positional precision and orthogonality of site-specific attachment of other molecules (nanoparticles, proteins, dyes, payloads) onto a folded structure. A formalizable open question is the site specificity, orthogonality, and structure-retention boundary of multi-component co-assembly.

The Topic.lean in this repository records the above only as a stub; the proof goal is marked sorry and is not proved.

## Expected Contribution

- Theoretical: reduce base complementarity, strand hybridization, and self-assembly thermodynamics to an analyzable sequence–geometry mapping, providing a formal basis for design rules and the yield/stability limits of programmable molecular self-assembly.
- Applied: DNA nanostructures support targeted drug and payload delivery, templated arrays of nanoparticles and proteins, nanophotonic devices, DNA computing, and nanomechanical systems; the structures serve as addressable platforms for multi-component nanoengineering.
- Formalization: if assemblability conditions, or the site specificity and orthogonality of multi-component co-assembly, are later stated and proved rigorously in Lean 4 / Mathlib, it can serve as a demonstrative case for formalizing programmable molecular self-assembly.

## Limits and Risks

- Selection nature: "likely to be awarded" is a judgment based on public visibility, citation impact, and existing milestones (2010 Kavli Prize in Nanoscience, highly cited milestone papers, etc.). It is not a prize prediction and does not claim that this repository holds original research.
- Era and award conventions: DNA nanotechnology began in the early 1980s and origami matured in 2006; attribution for an interdisciplinary nanostructure direction is uncertain. The founder Seeman died in 2021, and the Nobel Prize is by convention not awarded posthumously; attribution among living contributors (Rothemund, Shih, Dietz, etc.) and the possible combination of co-recipients cannot be foreseen.
- Evidence boundary: most biomedical and device applications remain at the proof-of-concept or prototype stage; structural stability in physiological media, nuclease degradation, large-scale synthesis cost and yield, and defect control in large three-dimensional assemblies remain open difficulties. This topic records the main research line and propositions to be verified; it makes no empirical claim about any specific delivery efficacy or device performance.
- Overlap and avoided awards: Charpentier/Doudna (2020, genome editing), Feringa/Stoddart/Tour (2016, synthetic molecular machines), Bertozzi/Meldal/Sharpless (2022, click chemistry and bioorthogonal chemistry), and List/MacMillan (2021, asymmetric organocatalysis) have already been awarded and are not listed as candidates. This topic focuses on self-assembly chemistry using DNA as a programmable structural material, and differs in principle from the covered synthetic gene circuits, NGS DNA sequencing, and PROTAC degradation directions.
- Toolchain boundary: the cloud runtime has no Lean toolchain or Mathlib cache installed; lake build passing is not guaranteed, and the sorry in Topic.lean does not mean a completed proof.

## References

1. Seeman, N. C., "Nucleic acid junctions and lattices", *J. Theor. Biol.* 99(2):237–247 (1982), DOI 10.1016/0022-5193(82)90002-9 (DNA branched-junction and lattice self-assembly concept). — https://www.sciencedirect.com/science/article/pii/0022519382900029
2. Rothemund, P. W. K., "Folding DNA to create nanoscale shapes and patterns", *Nature* 440:297–302 (2006), DOI 10.1038/nature04586 (DNA origami; 7 kb scaffold + 200+ staples; ~100 nm, 6 nm resolution). — https://www.nature.com/articles/nature04586
3. Yurke, B.; Turberfield, A. J.; Mills, A. P. Jr.; Simmel, F. C.; Neumann, J. L., "A DNA-fuelled molecular machine made of DNA", *Nature* 406:605–608 (2000), DOI 10.1038/35020524 (strand-displacement DNA tweezer). — https://www.nature.com/articles/35020524
4. Douglas, S. M.; Dietz, H.; Liedl, T.; Högberg, B.; Graf, F.; Shih, W. M., "Self-assembly of DNA into nanoscale three-dimensional shapes", *Nature* 459:414–418 (2009), DOI 10.1038/nature08016 (three-dimensional DNA origami). — https://www.nature.com/articles/nature08016
5. Dietz, H.; Douglas, S. M.; Shih, W. M., "Folding DNA into twisted and curved nanoscale shapes", *Science* 325:725–730 (2009), DOI 10.1126/science.1174251. — https://www.science.org/doi/10.1126/science.1174251
6. Douglas, S. M.; Bachelet, I.; Church, G. M., "A Logic-Gated Nanorobot for Targeted Transport of Molecular Payloads", *Science* 335:831–834 (2012), DOI 10.1126/science.1214081 (aptamer logic-gated DNA origami nanorobot; 7308 nt M13mp18 scaffold, 196 staples). — https://www.science.org/doi/10.1126/science.1214081
7. The Kavli Prize 2010, Nanoscience: Nadrian Seeman and Donald Eigler (for unprecedented methods to control matter on the nanoscale; Seeman invented DNA nanotechnology). — https://www.kavliprize.org/prizes/nanoscience/2010
8. NYU Chemistry: "NYU Chemistry Remembers Ned Seeman 1945–2021" (biography; DNA cube/truncated octahedron/Borromean rings/DNA walker and assembly line; 2009 three-dimensional DNA crystals). — https://as.nyu.edu/chemistry/news/fall-2021/nyu-chemistry-remembers-ned-seeman-1945-2021.html
9. Nature obituary: "Ned Seeman (1945–2021)", *Nature* (2021) (first to recognize DNA as a material for designing programmable nanostructures and nanomachines; turning chemistry into an information science). — https://www.nature.com/articles/d41586-021-03709-7

## Repository Structure

- README.md: Chinese summary (this file).
- README.en.md: English summary, section-aligned with the Chinese version.
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily; candidateStatement and theorem candidate; sorry is the open goal).
- lakefile.toml: Lake project configuration; defaultTargets and lean_lib named NobelDaily.
- lean-toolchain: pinned toolchain leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores the .lake build directory, olean/ilean intermediates, and lake-manifest.json.
- CHANGELOG.md: bilingual version changelog.

## License

The code and documentation in this repository are licensed under Apache-2.0; works and papers listed in References retain copyright with their respective authors and publishers.
