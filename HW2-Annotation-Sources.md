# Objectives 
- [x] Find an annotation data set
- [x] Answer the journal questions
- [x] Update student wiki 
- [x] Finish assignment by **2023-02-28 23:59**

| Duration |  |
| - | - |
| Time Estimated (hr) | 5 |
| Time Taken (hr) | 2 |
| Date Started | 2023-02-27 |
| Date Completed | 2023-02-27 |

# 1. Ensembl
[Ensembl website](https://www.ensembl.org/index.html?redirect=no)

[Ensembl US east mirror website](https://useast.ensembl.org/index.html) (nearest)

[Ensembl human (homo sapiens)](https://useast.ensembl.org/Homo_sapiens/Info/Index)
>  Ensembl is a genome browser for vertebrate genomes that supports comparative genomics, evolution, sequence variation and transcriptional regulation research. 
>  Ensembl annotates genes, computes multiple alignments, predicts regulatory function and collects disease data. 
>  Ensembl tools include BLAST, BLAT, BioMart and the Variant Effect Predictor (VEP) for all supported species.
 

# 2. Questions
**1. What sort of data is it? What sort of information does it offer us?**

Ensembl is an annotation data set containing many vertebrate genomes, like humans, mice, zebrafish, etc. It offers information on species like *genome assembly* (DNA sequence), *gene annotation* (protein-coding and non-coding genes, splice variants, etc), *comparative genomics* (homologues, gene trees, etc), *regulation* (DNA methylation, histone modifications, etc), and *variation* (short sequence variants, longer structural variants, etc). It also provides useful tools include BLAST, BLAT, BioMart and the Variant Effect Predictor (VEP) for all supported species.

**2. When and where was it published? Was it published?**

[The Ensembl project](http://web.archive.org/web/20000815203739/http://www.ensembl.org/) was started in 1999, and its website was launched in July 2000. 
It is based at the [European Molecular Biology Laboratory's European Bioinformatics Institute](http://www.ebi.ac.uk/), which is located on the [Wellcome Genome Campus](https://www.wellcomegenomecampus.org/) in Hinxton, south of the city of Cambridge, United Kingdom. Its earliest paper, [The Ensembl genome database project](https://academic.oup.com/nar/article/30/1/38/1332872), was published in *Nucleic Acid Research* on January 1st, 2002. The latest publication was [Ensembl 2022](https://academic.oup.com/nar/article/50/D1/D988/6430486?login=false) in *Nucleic Acid Research* on January 7th, 2022. For more scientific publications of Ensembl, check [Ensembl publications](https://www.ensembl.org/info/about/publications.html).

**3. Is this annotation set updated regularly or is it a static source?**

Ensembl is updated regularly. The most recent release is *Ensembl Release 109 (Feb 2023)*. For more release information, check [Ensembl blog](https://www.ensembl.info/category/01-release/).

**4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

Information about accessing Ensembl data can be found on [FTP Download website](https://www.ensembl.org/info/data/ftp/index.html). It can be downloaded via a browser from their [FTP site](https://ftp.ensembl.org/pub/). Notably, Ensembl data can be accessed by BioMart, the R package we used in the course.

**5. How is the data formatted and released? Does it exist in some sort of standard file format?**

Ensembl contains many data formats like FASTA for sequences, EMBL and GenBank for annotated sequences, GVF and VCF for variation, etc. However, [MySQL](https://ftp.ensembl.org/pub/release-109/mysql/) can be used for the whole databases, which data exit as `.txt.gz` files.

**6. What identifiers are associated with these annotations?**

Ensembl has its unique identifier, Ensembl gene id (ENSG), for [gene annotation](https://www.ensembl.org/info/genome/genebuild/index.html#:~:text=Gene%20annotation%20is%20the%20plotting,genome%2Dwide%20determination%20of%20transcripts.).

# Conclusion
Ensembl is definitely a useful and comprehensive database for bioinformatics. Like NCBI, it also provides useful tools like BLAST. Also, we learned how to use BioMart to connect the Ensembl database in assignment 1.

# References
* Fiona Cunningham , James E. Allen, Jamie Allen, Jorge Alvarez-Jarreta, M. Ridwan Amode, Irina M. Armean , Olanrewaju Austine-Orimoloye, Andrey G. Azov, If Barnes, Ruth Bennett, Andrew Berry, Jyothish Bhai, Alexandra Bignell, Konstantinos Billis , Sanjay Boddu, Lucy Brooks, Mehrnaz Charkhchi, Carla Cummins , Luca Da Rin Fioretto, Claire Davidson, Kamalkumar Dodiya, Sarah Donaldson, Bilal El Houdaigui, Tamara El Naboulsi, Reham Fatima, Carlos Garcia Giron , Thiago Genez, Jose Gonzalez Martinez, Cristina Guijarro-Clarke, Arthur Gymer, Matthew Hardy, Zoe Hollis, Thibaut Hourlier , Toby Hunt, Thomas Juettemann , Vinay Kaikala, Mike Kay, Ilias Lavidas, Tuan Le, Diana Lemos, José Carlos Marugán, Shamika Mohanan, Aleena Mushtaq, Marc Naven, Denye N. Ogeh, Anne Parker, Andrew Parton, Malcolm Perry, Ivana Piliˇzota, Irina Prosovetskaia, Manoj Pandian Sakthivel, Ahamed Imran Abdul Salam, Bianca M. Schmitt, Helen Schuilenburg, Dan Sheppard, José G. Pérez-Silva, William Stark, Emily Steed, Kyösti Sutinen, Ranjit Sukumaran, Dulika Sumathipala, Marie-Marthe Suner, Michal Szpak, Anja Thormann, Francesca Floriana Tricomi, David Urbina-G ́omez, Andres Veidenberg, Thomas A. Walsh, Brandon Walts, Natalie Willhoft, Andrea Winterbottom, Elizabeth Wass, Marc Chakiachvili, Bethany Flint, Adam Frankish , Stefano Giorgetti, Leanne Haggerty, Sarah E. Hunt , Garth R. IIsley, Jane E. Loveland , Fergal J. Martin , Benjamin Moore, Jonathan M. Mudge, Matthieu Muffato, Emily Perry , Magali Ruffier , John Tate, David Thybert, Stephen J. Trevanion, Sarah Dyer, Peter W. Harrison , Kevin L. Howe , Andrew D. Yates , Daniel R. Zerbino and Paul Flicek
Ensembl 2022.
Nucleic Acids Res. 2022, vol. 50(1):D988-D995
PubMed PMID: 34791404.
[doi:10.1093/nar/gkab1049](https://doi.org/10.1093/nar/gkab1049)
* T. Hubbard, D. Barker, E. Birney, G. Cameron, Y. Chen, L. Clark, T. Cox, J. Cuff, V. Curwen, T. Down, R. Durbin, E. Eyras, J. Gilbert, M. Hammond, L. Huminiecki, A. Kasprzyk, H. Lehvaslaiho, P. Lijnzaad, C. Melsopp, E. Mongin, R. Pettett, M. Pocock, S. Potter, A. Rust, E. Schmidt, S. Searle, G. Slater, J. Smith, W. Spooner, A. Stabenau, J. Stalker, E. Stupka, A. Ureta-Vidal, I. Vastrik, M. Clamp, The Ensembl genome database project, Nucleic Acids Research, Volume 30, Issue 1, 1 January 2002, Pages 38–41, https://doi.org/10.1093/nar/30.1.38