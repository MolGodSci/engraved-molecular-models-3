# Engraved molecular models (part 3)

The collection is split across repositories because of the GitHub size limit. Other parts: [part 1](https://github.com/MolGodSci/engraved-molecular-models), [part 2](https://github.com/MolGodSci/engraved-molecular-models-2).
Each molecule is in exactly one part.

Free, 3D-printable ball-and-stick models of real molecules, with the **element symbol engraved on every atom**.
A student holding the model can read which atom is which and how the atoms are connected, without a colour key and even
from a single-colour print. The models are made for chemistry teachers, students and makers.

Project page: https://molgod.org/engraved-molecular-models/

## What is in this repository

```
models/<CAS>/<name>.stl          the printable mesh (binary STL, coordinates in angstrom)
models/<CAS>/<name>-render.png   a preview render of the same mesh
models/<CAS>/metadata.json       CAS number, name, formula, PubChem CID, SHA-256 of the STL, citation DOI, Commons URL
```

- Geometry comes from PubChem computed 3D conformers; atomic coordinates and connectivity are not changed.
- Each STL is byte-for-byte the same file as the one on Wikimedia Commons (the SHA-256 in `metadata.json` lets you check it).
- **Scale before printing:** STL has no unit and these files are in angstrom, so scale them (for example 10x) in your slicer.
- New molecules are added over time; this list is regenerated on every update.

## Licence

All models, renders and metadata are licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**,
see [LICENSE](LICENSE). Credit "MolGod.org", link to the original and to the licence, say what you changed, and share
adaptations under the same licence. Suggested attribution:

> "<Molecule> 3D model by MolGod.org, https://molgod.org/engraved-molecular-models/, CC BY-SA 4.0"

## How to cite

Please cite the **Zenodo concept DOI** of each molecule (column "Cite" below). It always resolves to the latest version of the
record. This repository has no DOI of its own; it is a mirror for convenient download, not a separate dataset.
`CITATION.cff` describes the collection.

Themed collections of the same models are also deposited in research repositories (B2SHARE, OSF); they are linked from the
project page above.

## Models (40)

| Molecule | CAS | Formula | Cite (Zenodo concept DOI) | Wikimedia Commons | MolGod page | PubChem CID |
|---|---|---|---|---|---|---|
| [(o-Chlorophenyl)acetonitrile](models/2856-63-5/metadata.json) | 2856-63-5 | C8H6ClN | [10.5281/zenodo.24211510](https://doi.org/10.5281/zenodo.24211510) | [Commons](https://commons.wikimedia.org/wiki/File%3A%28o-Chlorophenyl%29acetonitrile-3D-molecular-model-engraved-CAS-2856-63-5.stl) | [molgod.org](https://molgod.org/molecule/2856-63-5/) | [76112](https://pubchem.ncbi.nlm.nih.gov/compound/76112) |
| [1,1'-(1,2-Ethanediylbis(oxy))bis(ethene)](models/764-78-3/metadata.json) | 764-78-3 | C6H10O2 | [10.5281/zenodo.24239039](https://doi.org/10.5281/zenodo.24239039) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C1%27-%281%2C2-Ethanediylbis%28oxy%29%29bis%28ethene%29-3D-molecular-model-engraved-CAS-764-78-3.stl) | [molgod.org](https://molgod.org/molecule/764-78-3/) | [136586](https://pubchem.ncbi.nlm.nih.gov/compound/136586) |
| [1,1-Dipropoxyethane](models/105-82-8/metadata.json) | 105-82-8 | C8H18O2 | [10.5281/zenodo.24489402](https://doi.org/10.5281/zenodo.24489402) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C1-Dipropoxyethane-3D-molecular-model-engraved-CAS-105-82-8.stl) | [molgod.org](https://molgod.org/molecule/105-82-8/) | [66929](https://pubchem.ncbi.nlm.nih.gov/compound/66929) |
| [1,2-Dimethoxyethane](models/110-71-4/metadata.json) | 110-71-4 | C4H10O2 | [10.5281/zenodo.24125592](https://doi.org/10.5281/zenodo.24125592) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C2-Dimethoxyethane-3D-molecular-model-engraved-CAS-110-71-4.stl) | [molgod.org](https://molgod.org/molecule/110-71-4/) | [8071](https://pubchem.ncbi.nlm.nih.gov/compound/8071) |
| [1,2-Ethanediamine, N1,N1-bis(1-methylethyl)](models/121-05-1/metadata.json) | 121-05-1 | C8H20N2 | [10.5281/zenodo.24282516](https://doi.org/10.5281/zenodo.24282516) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C2-Ethanediamine%2C_N1%2CN1-bis%281-methylethyl%29-3D-molecular-model-engraved-CAS-121-05-1.stl) | [molgod.org](https://molgod.org/molecule/121-05-1/) | [8459](https://pubchem.ncbi.nlm.nih.gov/compound/8459) |
| [1,4-Butane sultone](models/1633-83-6/metadata.json) | 1633-83-6 | C4H8O3S | [10.5281/zenodo.24239033](https://doi.org/10.5281/zenodo.24239033) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C4-Butane_sultone-3D-molecular-model-engraved-CAS-1633-83-6.stl) | [molgod.org](https://molgod.org/molecule/1633-83-6/) | [15411](https://pubchem.ncbi.nlm.nih.gov/compound/15411) |
| [1-Ethynyl-2-fluorobenzene](models/766-49-4/metadata.json) | 766-49-4 | C8H5F | [10.5281/zenodo.24211499](https://doi.org/10.5281/zenodo.24211499) | [Commons](https://commons.wikimedia.org/wiki/File%3A1-Ethynyl-2-fluorobenzene-3D-molecular-model-engraved-CAS-766-49-4.stl) | [molgod.org](https://molgod.org/molecule/766-49-4/) | [643358](https://pubchem.ncbi.nlm.nih.gov/compound/643358) |
| [2,2-Bis(bromomethyl)-1,3-propanediol](models/3296-90-0/metadata.json) | 3296-90-0 | C5H10Br2O2 | [10.5281/zenodo.24269568](https://doi.org/10.5281/zenodo.24269568) | [Commons](https://commons.wikimedia.org/wiki/File%3A2%2C2-Bis%28bromomethyl%29-1%2C3-propanediol-3D-molecular-model-engraved-CAS-3296-90-0.stl) | [molgod.org](https://molgod.org/molecule/3296-90-0/) | [18692](https://pubchem.ncbi.nlm.nih.gov/compound/18692) |
| [2,3-Dimethylhydroquinone](models/608-43-5/metadata.json) | 608-43-5 | C8H10O2 | [10.5281/zenodo.24282532](https://doi.org/10.5281/zenodo.24282532) | [Commons](https://commons.wikimedia.org/wiki/File%3A2%2C3-Dimethylhydroquinone-3D-molecular-model-engraved-CAS-608-43-5.stl) | [molgod.org](https://molgod.org/molecule/608-43-5/) | [69100](https://pubchem.ncbi.nlm.nih.gov/compound/69100) |
| [2-Amino-3,5-dibromobenzaldehyde](models/50910-55-9/metadata.json) | 50910-55-9 | C7H5Br2NO | [10.5281/zenodo.24329362](https://doi.org/10.5281/zenodo.24329362) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Amino-3%2C5-dibromobenzaldehyde-3D-molecular-model-engraved-CAS-50910-55-9.stl) | [molgod.org](https://molgod.org/molecule/50910-55-9/) | [688305](https://pubchem.ncbi.nlm.nih.gov/compound/688305) |
| [2-Amino-4-(trifluoromethyl)pyridine](models/106447-97-6/metadata.json) | 106447-97-6 | C6H5F3N2 | [10.5281/zenodo.24493764](https://doi.org/10.5281/zenodo.24493764) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Amino-4-%28trifluoromethyl%29pyridine-3D-molecular-model-engraved-CAS-106447-97-6.stl) | [molgod.org](https://molgod.org/molecule/106447-97-6/) | [2778315](https://pubchem.ncbi.nlm.nih.gov/compound/2778315) |
| [2-Methyl-2-butene](models/513-35-9/metadata.json) | 513-35-9 | C5H10 | [10.5281/zenodo.24396843](https://doi.org/10.5281/zenodo.24396843) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Methyl-2-butene-3D-molecular-model-engraved-CAS-513-35-9.stl) | [molgod.org](https://molgod.org/molecule/513-35-9/) | [10553](https://pubchem.ncbi.nlm.nih.gov/compound/10553) |
| [3-Fluoro-6-methylpyridine-2-carboxylic acid](models/1256806-43-5/metadata.json) | 1256806-43-5 | C7H6FNO2 | [10.5281/zenodo.24329348](https://doi.org/10.5281/zenodo.24329348) | [Commons](https://commons.wikimedia.org/wiki/File%3A3-Fluoro-6-methylpyridine-2-carboxylic_acid-3D-molecular-model-engraved-CAS-1256806-43-5.stl) | [molgod.org](https://molgod.org/molecule/1256806-43-5/) | [53395628](https://pubchem.ncbi.nlm.nih.gov/compound/53395628) |
| [3-Mercaptopropionic Acid](models/107-96-0/metadata.json) | 107-96-0 | C3H6O2S | [10.5281/zenodo.24071960](https://doi.org/10.5281/zenodo.24071960) | [Commons](https://commons.wikimedia.org/wiki/File%3A3-Mercaptopropionic_Acid-3D-molecular-model-engraved-CAS-107-96-0.stl) | [molgod.org](https://molgod.org/molecule/107-96-0/) | [6514](https://pubchem.ncbi.nlm.nih.gov/compound/6514) |
| [3-Methyl-2-pyrazolin-5-one](models/108-26-9/metadata.json) | 108-26-9 | C4H6N2O | [10.5281/zenodo.24083101](https://doi.org/10.5281/zenodo.24083101) | [Commons](https://commons.wikimedia.org/wiki/File%3A3-Methyl-2-pyrazolin-5-one-3D-molecular-model-engraved-CAS-108-26-9.stl) | [molgod.org](https://molgod.org/molecule/108-26-9/) | [7920](https://pubchem.ncbi.nlm.nih.gov/compound/7920) |
| [4-(4'-Hydroxyphenyl)cyclohexanone](models/105640-07-1/metadata.json) | 105640-07-1 | C12H14O2 | [10.5281/zenodo.24550077](https://doi.org/10.5281/zenodo.24550077) | [Commons](https://commons.wikimedia.org/wiki/File%3A4-%284%27-Hydroxyphenyl%29cyclohexanone-3D-molecular-model-engraved-CAS-105640-07-1.stl) | [molgod.org](https://molgod.org/molecule/105640-07-1/) | [4598916](https://pubchem.ncbi.nlm.nih.gov/compound/4598916) |
| [4-Chlorobenzophenone](models/134-85-0/metadata.json) | 134-85-0 | C13H9ClO | [10.5281/zenodo.24329358](https://doi.org/10.5281/zenodo.24329358) | [Commons](https://commons.wikimedia.org/wiki/File%3A4-Chlorobenzophenone-3D-molecular-model-engraved-CAS-134-85-0.stl) | [molgod.org](https://molgod.org/molecule/134-85-0/) | [8653](https://pubchem.ncbi.nlm.nih.gov/compound/8653) |
| [5-Aminoisophthalic acid](models/99-31-0/metadata.json) | 99-31-0 | C8H7NO4 | [10.5281/zenodo.24282487](https://doi.org/10.5281/zenodo.24282487) | [Commons](https://commons.wikimedia.org/wiki/File%3A5-Aminoisophthalic_acid-3D-molecular-model-engraved-CAS-99-31-0.stl) | [molgod.org](https://molgod.org/molecule/99-31-0/) | [66833](https://pubchem.ncbi.nlm.nih.gov/compound/66833) |
| [6-Hydroxy-7-methoxy-3,4-dihydroquinazolin-4-one](models/179688-52-9/metadata.json) | 179688-52-9 | C9H8N2O3 | [10.5281/zenodo.24269554](https://doi.org/10.5281/zenodo.24269554) | [Commons](https://commons.wikimedia.org/wiki/File%3A6-Hydroxy-7-methoxy-3%2C4-dihydroquinazolin-4-one-3D-molecular-model-engraved-CAS-179688-52-9.stl) | [molgod.org](https://molgod.org/molecule/179688-52-9/) | [135446413](https://pubchem.ncbi.nlm.nih.gov/compound/135446413) |
| [Acenaphthylene](models/208-96-8/metadata.json) | 208-96-8 | C12H8 | [10.5281/zenodo.24398652](https://doi.org/10.5281/zenodo.24398652) | [Commons](https://commons.wikimedia.org/wiki/File%3AAcenaphthylene-3D-molecular-model-engraved-CAS-208-96-8.stl) | [molgod.org](https://molgod.org/molecule/208-96-8/) | [9161](https://pubchem.ncbi.nlm.nih.gov/compound/9161) |
| [Adipic acid](models/124-04-9/metadata.json) | 124-04-9 | C6H10O4 | [10.5281/zenodo.24282549](https://doi.org/10.5281/zenodo.24282549) | [Commons](https://commons.wikimedia.org/wiki/File%3AAdipic_acid-3D-molecular-model-engraved-CAS-124-04-9.stl) | [molgod.org](https://molgod.org/molecule/124-04-9/) | [196](https://pubchem.ncbi.nlm.nih.gov/compound/196) |
| [Butyric anhydride](models/106-31-0/metadata.json) | 106-31-0 | C8H14O3 | [10.5281/zenodo.24493361](https://doi.org/10.5281/zenodo.24493361) | [Commons](https://commons.wikimedia.org/wiki/File%3AButyric_anhydride-3D-molecular-model-engraved-CAS-106-31-0.stl) | [molgod.org](https://molgod.org/molecule/106-31-0/) | [7798](https://pubchem.ncbi.nlm.nih.gov/compound/7798) |
| [Di-tert-amyl peroxide](models/10508-09-5/metadata.json) | 10508-09-5 | C10H22O2 | [10.5281/zenodo.24518495](https://doi.org/10.5281/zenodo.24518495) | [Commons](https://commons.wikimedia.org/wiki/File%3ADi-tert-amyl_peroxide-3D-molecular-model-engraved-CAS-10508-09-5.stl) | [molgod.org](https://molgod.org/molecule/10508-09-5/) | [25320](https://pubchem.ncbi.nlm.nih.gov/compound/25320) |
| [Diethyl Phthalate](models/84-66-2/metadata.json) | 84-66-2 | C12H14O4 | [10.5281/zenodo.24082943](https://doi.org/10.5281/zenodo.24082943) | [Commons](https://commons.wikimedia.org/wiki/File%3ADiethyl_Phthalate-3D-molecular-model-engraved-CAS-84-66-2.stl) | [molgod.org](https://molgod.org/molecule/84-66-2/) | [6781](https://pubchem.ncbi.nlm.nih.gov/compound/6781) |
| [Dodecanedioic Acid](models/693-23-2/metadata.json) | 693-23-2 | C12H22O4 | [10.5281/zenodo.24239044](https://doi.org/10.5281/zenodo.24239044) | [Commons](https://commons.wikimedia.org/wiki/File%3ADodecanedioic_Acid-3D-molecular-model-engraved-CAS-693-23-2.stl) | [molgod.org](https://molgod.org/molecule/693-23-2/) | [12736](https://pubchem.ncbi.nlm.nih.gov/compound/12736) |
| [Dopamine](models/51-61-6/metadata.json) | 51-61-6 | C8H11NO2 | [10.5281/zenodo.23718851](https://doi.org/10.5281/zenodo.23718851) | [Commons](https://commons.wikimedia.org/wiki/File%3ADopamine-3D-molecular-model-engraved-CAS-51-61-6.stl) | [molgod.org](https://molgod.org/molecule/51-61-6/) | [681](https://pubchem.ncbi.nlm.nih.gov/compound/681) |
| [Epinephrine](models/51-43-4/metadata.json) | 51-43-4 | C9H13NO3 | [10.5281/zenodo.23718820](https://doi.org/10.5281/zenodo.23718820) | [Commons](https://commons.wikimedia.org/wiki/File%3AEpinephrine-3D-molecular-model-engraved-CAS-51-43-4.stl) | [molgod.org](https://molgod.org/molecule/51-43-4/) | [5816](https://pubchem.ncbi.nlm.nih.gov/compound/5816) |
| [Ethanol](models/64-17-5/metadata.json) | 64-17-5 | C2H6O | [10.5281/zenodo.23838137](https://doi.org/10.5281/zenodo.23838137) | [Commons](https://commons.wikimedia.org/wiki/File%3AEthanol-3D-molecular-model-engraved-CAS-64-17-5.stl) | [molgod.org](https://molgod.org/molecule/64-17-5/) | [702](https://pubchem.ncbi.nlm.nih.gov/compound/702) |
| [Ethanolamine](models/141-43-5/metadata.json) | 141-43-5 | C2H7NO | [10.5281/zenodo.24083154](https://doi.org/10.5281/zenodo.24083154) | [Commons](https://commons.wikimedia.org/wiki/File%3AEthanolamine-3D-molecular-model-engraved-CAS-141-43-5.stl) | [molgod.org](https://molgod.org/molecule/141-43-5/) | [700](https://pubchem.ncbi.nlm.nih.gov/compound/700) |
| [Ethyl cyanoacetate](models/105-56-6/metadata.json) | 105-56-6 | C5H7NO2 | [10.5281/zenodo.24437084](https://doi.org/10.5281/zenodo.24437084) | [Commons](https://commons.wikimedia.org/wiki/File%3AEthyl_cyanoacetate-3D-molecular-model-engraved-CAS-105-56-6.stl) | [molgod.org](https://molgod.org/molecule/105-56-6/) | [7764](https://pubchem.ncbi.nlm.nih.gov/compound/7764) |
| [Gluconic Acid](models/526-95-4/metadata.json) | 526-95-4 | C6H12O7 | [10.5281/zenodo.24126174](https://doi.org/10.5281/zenodo.24126174) | [Commons](https://commons.wikimedia.org/wiki/File%3AGluconic_Acid-3D-molecular-model-engraved-CAS-526-95-4.stl) | [molgod.org](https://molgod.org/molecule/526-95-4/) | [10690](https://pubchem.ncbi.nlm.nih.gov/compound/10690) |
| [Isoquinoline-6-carboxylic acid](models/106778-43-2/metadata.json) | 106778-43-2 | C10H7NO2 | [10.5281/zenodo.24534259](https://doi.org/10.5281/zenodo.24534259) | [Commons](https://commons.wikimedia.org/wiki/File%3AIsoquinoline-6-carboxylic_acid-3D-molecular-model-engraved-CAS-106778-43-2.stl) | [molgod.org](https://molgod.org/molecule/106778-43-2/) | [22128831](https://pubchem.ncbi.nlm.nih.gov/compound/22128831) |
| [L-Arginine](models/74-79-3/metadata.json) | 74-79-3 | C6H14N4O2 | [10.5281/zenodo.24398446](https://doi.org/10.5281/zenodo.24398446) | [Commons](https://commons.wikimedia.org/wiki/File%3AL-Arginine-3D-molecular-model-engraved-CAS-74-79-3.stl) | [molgod.org](https://molgod.org/molecule/74-79-3/) | [6322](https://pubchem.ncbi.nlm.nih.gov/compound/6322) |
| [L-tryptophan zwitterion](models/73-22-3/metadata.json) | 73-22-3 | C11H12N2O2 | [10.5281/zenodo.24186507](https://doi.org/10.5281/zenodo.24186507) | [Commons](https://commons.wikimedia.org/wiki/File%3AL-tryptophan_zwitterion-3D-molecular-model-engraved-CAS-73-22-3.stl) | [molgod.org](https://molgod.org/molecule/73-22-3/) | [6305](https://pubchem.ncbi.nlm.nih.gov/compound/6305) |
| [Methyl acetoacetate](models/105-45-3/metadata.json) | 105-45-3 | C5H8O3 | [10.5281/zenodo.24438030](https://doi.org/10.5281/zenodo.24438030) | [Commons](https://commons.wikimedia.org/wiki/File%3AMethyl_acetoacetate-3D-molecular-model-engraved-CAS-105-45-3.stl) | [molgod.org](https://molgod.org/molecule/105-45-3/) | [7757](https://pubchem.ncbi.nlm.nih.gov/compound/7757) |
| [Methyl cyanoacetate](models/105-34-0/metadata.json) | 105-34-0 | C4H5NO2 | [10.5281/zenodo.24438044](https://doi.org/10.5281/zenodo.24438044) | [Commons](https://commons.wikimedia.org/wiki/File%3AMethyl_cyanoacetate-3D-molecular-model-engraved-CAS-105-34-0.stl) | [molgod.org](https://molgod.org/molecule/105-34-0/) | [7747](https://pubchem.ncbi.nlm.nih.gov/compound/7747) |
| [Methyl hexanoate](models/106-70-7/metadata.json) | 106-70-7 | C7H14O2 | [10.5281/zenodo.24489430](https://doi.org/10.5281/zenodo.24489430) | [Commons](https://commons.wikimedia.org/wiki/File%3AMethyl_hexanoate-3D-molecular-model-engraved-CAS-106-70-7.stl) | [molgod.org](https://molgod.org/molecule/106-70-7/) | [7824](https://pubchem.ncbi.nlm.nih.gov/compound/7824) |
| [P-Cresol](models/106-44-5/metadata.json) | 106-44-5 | C7H8O | [10.5281/zenodo.24493482](https://doi.org/10.5281/zenodo.24493482) | [Commons](https://commons.wikimedia.org/wiki/File%3AP-Cresol-3D-molecular-model-engraved-CAS-106-44-5.stl) | [molgod.org](https://molgod.org/molecule/106-44-5/) | [2879](https://pubchem.ncbi.nlm.nih.gov/compound/2879) |
| [Phosphorus oxychloride](models/10025-87-3/metadata.json) | 10025-87-3 | Cl3OP | [10.5281/zenodo.24437094](https://doi.org/10.5281/zenodo.24437094) | [Commons](https://commons.wikimedia.org/wiki/File%3APhosphorus_oxychloride-3D-molecular-model-engraved-CAS-10025-87-3.stl) | [molgod.org](https://molgod.org/molecule/10025-87-3/) | [24813](https://pubchem.ncbi.nlm.nih.gov/compound/24813) |
| [Vinyl Acetate](models/108-05-4/metadata.json) | 108-05-4 | C4H6O2 | [10.5281/zenodo.24269578](https://doi.org/10.5281/zenodo.24269578) | [Commons](https://commons.wikimedia.org/wiki/File%3AVinyl_Acetate-3D-molecular-model-engraved-CAS-108-05-4.stl) | [molgod.org](https://molgod.org/molecule/108-05-4/) | [7904](https://pubchem.ncbi.nlm.nih.gov/compound/7904) |

## Source structures

Kim, S., Chen, J., Cheng, T., et al. (2025). PubChem 2025 update. *Nucleic Acids Research*, 53(D1), D1516-D1525.
https://doi.org/10.1093/nar/gkae1059

## Contact

Questions, classroom feedback and requests for a molecule by its CAS number: https://molgod.org/contact/
