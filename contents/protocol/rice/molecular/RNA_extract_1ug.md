# <b>RNA extraction ( &le; 1 <i>&mu;</i>g )</b>

### <a href='https://www.qiagen.com/tw/products/discovery-and-translational-research/dna-rna-purification/rna-purification/total-rna/rneasy-kits'>RNeasy&reg; Micro Kit</a> ( <a href='https://www.qiagen.com/en-US/resources/download/KitHandbook/hb-1920-003-hb-rneasy-micro-0321-ww'>Manual</a> )

# Preparation

| Chemical                                           | Concentration  | Amount per sample | Location        |
| :---                                               | :---:          | ---:              | :---:           |
| <i>&beta;</i>-mercaptoethanol ( <i>&beta;</i>-ME ) | &minus;        | 3.5 &mu;L         | Toxic (b)       |
| Buffer RLT mixture <sup>&alpha;</sup>              | &minus;        | 350 &mu;L         | RNA bench       |
| Buffer RW1 <sup>&beta;</sup>                       | &minus;        | 700 &mu;L         | RNA bench       |
| Buffer RPE mixture <sup>&gamma;</sup>              | &minus;        | 500 &mu;L         | RNA bench       |
| Buffer RDD                                         | &minus;        | 70 &mu;L          | 4&deg;C (b)     |
| DNAse I incubation mix <sup>&delta;</sup>          | &minus;        | 80 &mu;L          | fresh-prepared  |
| Ethanol (EtOH) (for RNA use)                       | &geq; 96%      | &mdash;           | &#8548;         |
| Ethanol (EtOH)                                     | 80%            | 500 &mu;L         | fresh-prepared  |
| Ethanol (EtOH)                                     | 70%            | 350 &mu;L         | fresh-prepared  |
|||||

<div style='font-size: 1em; text-align: justify;'>
  <sup>&alpha;</sup> <b>Buffer RLT mixture</b>: Add 10 <i>&mu;</i>L <i>&beta;</i>-mercaptoethanol ( <i>&beta;</i>-ME ) to 1 mL Buffer RLT. The mixture can be stored at room temperature for up to 1 month. Buffer RLT contains a high concentration of guanidine isothiocycanate, which supports the binding of RNA to the silica membrane. The <i>&beta;</i>-mercaptoethanol should be added to Buffer RLT to inactivate RNases.
  <br>
  <sup>&beta;</sup> <b>Buffer RW1</b> contains a guanidine salt, as well as ethanol, and is used as a stringent washing buffer that efficiently removes biomolecules such as carbohydrates, proteins, fatty acids etc., that are non-specifically bound to the silica membrane. At the same time, RNA molecules larger than 200 bases remain bound to the column.
  <br>
  <sup>&gamma;</sup> <b>Buffer RPE working solution</b>: Add 4 volumes of &geq; 96% ethanol to Buffer RPE. In this case, add 2000 &mu;L ethanol to 500 &mu;L Buffer RPE. It is a mild washing buffer for removing traces of salts, which are still on the column due to buffers used earlier in the protocol.
  <br>
  <sup>&delta;</sup> <b>DNase &#8544; incubation mix</b>: Add <b style='color: olive'>10 &mu;L DNase &#8544; stock solution</b> to <b style='color: olive'>70 &mu;L Buffer RDD</b>, mix by inverting the tube, and put on ice.
</div>

> - <b>DNase &#8544; stock solution</b>: Located at 4&deg;C (b). Dissolve the lyophilized DNase &#8544; in 550 &mu;L RNase-free water. To avoid loss of DNase &#8544;, do not open the vial. Inject RNase-free water into the vial using an RNase-free needle and syringe. Mix gently by inverting the vial. Do not vortex. Store the stock solution as single use aliquots at &minus;20&deg;C (9 months) or 4&deg;C (1 month). Do not refreeze after thawing.
> - <b>Buffer RDD</b>: Located at 4&deg;C (b), in the same box with the DNase &#8544; stock solution. It provides efficient on-column digestion of DNA and also ensures that the RNA remains bound to the column.

# Procedure

<div style='border-left: 5px solid #cc3300; text-align: justify'>
  <ul>
    <li>Ensure that all instruments are properly sterilized before starting the experiment to prevent RNA contamination and eliminate residual RNase activity.</li>
    <li>Perform all procedures prior to the elution step in a fume hood due to the hazardous nature of <i>&beta;</i>-mercaptoethanol (<i>&beta;</i>-ME).</li>
  </ul>
</div>

## **Step 1: Cell lysis**

1. Put in 3 beads in each 1.5 mL microcentrifuge tube. Prepare <b style='color: darkorange'>350 &mu;L Buffer RLT mixture</b> ( contains 1% <i>&beta;</i>-ME ) into the eppendorf and put in ice to pre-cold the buffer.

2. Flash freeze samples with liquid nitrogen, dissect &leq; 5 mg samples and immediately submerge them into the pre-colded Buffer RLT mixture.

> - The rice root tip weight is approximately: [ 17.7, 20.6, 19.7, 21.2, 22.3 ] mg cm<sup>-1</sup>/ 10 root-tips &approx; <b style='color: darkorange'>0.2 mg / mm</b>. So the maximum is 10 root tips ( cut 2.5 mm ).
> - Put the tissue into an eppendorf, slightly centrifuge to spin down the tissue to the bottom of the eppendorf. If the tissue is not used immediately, store the sample at &minus;80&deg;C.

3. Disrupt the tissue using Tissue Grinder ( <b style='color:darkorange'>30 hits / sec</b>, <b style='color:darkorange'>10 mins</b> ).

> - Place a thick layer of tissue paper between the tissue grinder adapter cover and the eppendorf tube caps to boost grinding efficiency and prevent the tube caps from popping open during high-speed reciprocal shaking.

4. (optional) Water bath ( <b style='color: red'>56&deg;C</b>, <b style='color: red'>1 min</b> ). Help to disrupt the tissue and release RNA.

> - This step will increase the RNA concentration by approximately 2–3 fold; however, it will also noticeably compromise RNA integrity. Therefore, this step is not recommended for RNA-seq applications.

5. Now we get the <b style='color: darkorange'>raw lysate</b>.

## **Step 2: Collect the lysate supernatant**

1. Centrifuge the raw lysate ( <b style='color: darkorange'>3 mins, 15000 rpm</b> ).

2. Carefully take the supernatant to a new eppendorf, and then place on ice.

3. Add <b style='color: darkorange'>350 &mu;L 70% EtOH</b> into the sample, mix well with pipetting. <i><b style='color: red'>DO NOT centrifuge</b></i>. Proceed to the next step immediately.

## **Step 3: Wash (1)**

1. Transfer the sample ( including any precipitate that may have formed ) to an <b style='color: darkorange'>RNeasy MinElute&reg; spin column</b> in a <b style='color: darkorange'>2 mL collection tube</b>. 

2. Close the lid and centrifuge ( <b style='color: darkorange'>4&deg;C, 1 min, &geq; 15000 rpm</b> ). <b>Discard the flow-through and reuse the collection tube</b> for the next step.

3. Add <b style='color: darkorange'>350 &mu;L Buffer RW1</b> to the RNeasy MinElute&reg; spin column. 

4. Close the lid and centrifuge ( <b style='color: darkorange'>4&deg;C, 1 min, &geq; 15000 rpm</b> ). <b>Discard the flow-through and reuse the collection tube</b> for the next step.

## **Step 4: Digest DNA**

1. Add the <b style='color: darkorange'>DNase I incubation mix (80 &mu;L)</b> to the RNeasy MinElute&reg; spin column membrane. Place on benchtop at room temperature for <b style='color: darkorange'>15 mins ~ 1 hour</b>.

> -  Be sure to add the DNase I incubation mix directly to the RNeasy MinElute spin column membrane. DNase digestion will be incomplete if part of the mix sticks to the walls or the O-ring of the spin column
> - The <b>DNase I incubation mix (80 &mu;L)</b> should be fresh-prepared. Add 10 µL DNase I stock solution to 70 µL Buffer RDD, mix by inverting the tube, and put on ice. Please refer to the first page for details.

## **Step 5: Wash (2)**

1. Add <b style='color: darkorange'>350 &mu;L Buffer RW1</b> to the RNeasy MinElute&reg; spin column. Close the lid and centrifuge ( <b style='color: darkorange'>4&deg;C, 1 min, &geq; 15000 rpm</b> ). <b>Discard the flow-through and collection tube</b>.

2. Place the RNeasy MinElute&reg; spin column in a <b style='color: darkorange'>new 2 mL collection tube</b> (supplied). 

3. Add <b style='color: darkorange'>500 &mu;L Buffer RPE</b> to the spin column. Close the lid and centrifuge ( <b style='color: darkorange'>4&deg;C, 1 min, &geq; 15000 rpm</b> ). <b>Discard the flow-through and reuse the collection tube</b>.

4. Add <b style='color: darkorange'>500 &mu;L 80% EtOH</b> to the spin column. Close the lid and centrifuge 2 times ( <b style='color: darkorange'>2 &times; 2 mins, &geq; 15000 rpm</b> ). <b>Discard the flow-through and collection tube</b>.

> -  After centrifugation, carefully remove the RNeasy MinElute spin column from the collection tube so that the column does not contact the flow-through. Otherwise, carryover of ethanol will occur.

5. Place the RNeasy MinElute&reg; spin column in a <b style='color: darkorange'>new 2 mL collection tube</b> (supplied). Open the lid and centrifuge at full speed ( <b style='color: darkorange'>4&deg;C, 15 mins, &geq; 15000 rpm</b> ) to dry the membrane. <b>Discard the flow-through and collection tube</b>.

> - To avoid damage to their lids, place the spin columns into the centrifuge with at least one empty position between columns. Orient the lids so that they point in a direction opposite to the rotation of the rotor (e.g., if the rotor rotates counterclockwise, orient the lids pointing to clockwise)

## **Step 6: Elute RNA**

1. Place the RNeasy MinElute&reg; spin column in a <b style='color: orange'>new 1.5 mL RNase-free low-binding collection tube</b> (supplied). 

2. Add <b style='color: darkorange'>14 <i>&micro;</i>L RNase-free water</b> directly to the center of the spin column membrane. Close the lid gently.

3. Centrifuge at full speed ( <b style='color: darkorange'>4&deg;C, 1 ~ <u>15 mins</u>, &geq; 15000 rpm</b> ) to elute the RNA.

> - If high RNA concentration is required, repeat the elution step using the eluate. The RNA yield will be 15&ndash;30% less than that obtained using a second volume of RNase-free water, but the final RNA concentration will be higher.

4. Store the RNA eluate at <b>&minus;20&deg;C</b> ( few weeks ) or <b>&minus;80&deg;C</b> ( > 1 year ).

<br>
<hr><h2 style="text-align: center">Done !!!</h2><hr>

<br>

# RNA quality & quantity measurement

|                                                | NanoDrop&trade;   | Qubit&trade; |
| :----------:                                   | :---:             | :---:        |
| Concentration ( &gt; 100 ng / <i>u</i>L )      | &check;           | &check;      |
| Concentration ( &lt; 10 ng / <i>u</i>L )       |                   | &check;      |
| Require high precision                         |                   | &check;      |
||||

<br>

# Materials Provided by the kit

> Buffer RLT (store at 15 - 25&deg;C)  
> Buffer RPE (working solution) (store at 15 - 25&deg;C)  
> Buffer RDD (store at 15 - 25&deg;C)  
> Buffer RW1 (store at 15 - 25&deg;C)  
> DNase Set (RNase-Free) (store at 2 - 8&deg;C)  
> RNeasy MinElute&reg; spin columns (store at 2 - 8&deg;C)  
> 2 mL collection tube  
> 1.5 mL collection tube  

- Buffer RLT is a lysis buffer for lysing cells and tissues
- Buffer RPE is a 55 ml concentrated buffer for washing membrane-bound RNA
- Buffer RDD provides efficient on-column digestion of DNA and also ensures that the RNA remains bound to the column
- Buffer RW1 is for washing membrane-bound RNA
- <b style='color: violet'>RNeasy MinElute&reg; spin columns</b> ( pink color lid ) stored at 4&deg;C, b cabinet
