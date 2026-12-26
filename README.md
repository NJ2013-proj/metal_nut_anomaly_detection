# metal_nut_anomaly_detection

##Problem
[Finding a defective nut is a challenge in factory floor, and defects cant be classified in one category, since new kind of defects appear anytime. This project finds defects by learning only how the good nuts looks.]

## How it works
[A pretrained CNN turns patches of good images into features, and a sample of them is stored in a memory bank. Each patch of a new image is compared with the bank.]

##Results
Image AUROC 0.99 (MVTec AD, metal_nut)

##Limitations
[Thin scratches are located less precisely.
Defects aren't specified]

## How to run
Open the notebook in Colab with a GPU and run all the cells.

##Credit
MVTec AD dataset, CC BY-NC-SA 4.0
