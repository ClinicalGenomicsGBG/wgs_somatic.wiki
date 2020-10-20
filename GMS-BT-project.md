
Honestly a bit unclear to me exactly what the goals are with this project. It seems to me when looking at the GoogleDoc linked below that the project had a more specific plan for what the bioinformatic-positions in each different region was supposed to be working on. In Gothenburg for instance, it says the position is for working on annotation which to me suggests collaboration on a joint workflow in some way. However other areas of the document suggests that each region is supposed to have a complete workflow set up locally (I guess it doesn't rule out that this workflow is a collaborative project however):

Such as:
"
_Projektet genomförs i följande faser. Syfte med fas 1-2 är att säkerställa att flödet fungerar på respektive center.  Tidsangivelserna är breda så att olika center kan ansluta vid olika tidpunkter._
_Fas 1: Komplett flöde etablerat på respektive center. Detta innebär att hela flödet från prov till analyserat data finns på plats till den grad att centret är redo att gå vidare till Fas 2 _
_Fas 2: ‘Provtryck’ med ca 10 prover slutfört framgångsrikt (per center)_
"

Anyway. As it is now, Stockholm, Lund and Gothenburg has our own pipelines for this project, and other regions which don't have a pipeline will borrow a pipeline of their choosing. Uppsala is probably going to use Balsamic then. 

Maybe some effort should be made to try to develop these pipelines jointly. But before such a decision has been made, I suppose we continue develop this pipeline locally. At least a conversation has begun with Hassan whom develops Stockholms pipeline "Balsamic", so maybe that will result in...something. Or maybe we can at least collaborate on different sub-modules which can each be included in our regional pipelines. Or maybe we simply need to start sharing our evaluation/validation samples, such as the artificial truthset we have created in Gothenburg -- or the data from the reference-sample Hassan has mentioned previously "colo829", in order to compare our analysis which can then be used to learn from each other, or argue for adoption of the method entirely. 

Here is the google doc: (should be kept private perhaps)
[GoogleDoc with GMS BT info (from Valtteri)](https://docs.google.com/document/d/1-op02cYNKcMn3FbFnmnbEs1WNm9uwolyBgZ6pIBLkzk/edit?usp=sharing)

Here is a google sheet with some random notes and information from our local validation project and meetings:
[GoogleSheet with GMS BT info](https://docs.google.com/spreadsheets/d/1ri4_3D6xGyw37pgAP-XSY1WgIdM2_dtv7d9ejjbwMzs/edit?usp=sharing)

On sheet **"GMS BT prover"** are the samples used in our local validation. Many if not all of them were previously run on hg19 reference but they have begun to be re-analysed on hg38 instead. On the column "status" you can see if they have been run or not. Some data is trapped on the HCP, but if they have been sequenced locally the original bcl-files probably remain so you can demultiplex them again.

Results have been saved here:
`/seqstore/webfolders/wgs/barncancer/hg38/`

There is also a directory on VGR network drive "G:" which contains some documents about the project, here:
`SU.Omr4.Labmed.KGG.Gemensam/Genomic Medicine Sweden/GMS Barncancer & Akut leukemi`




