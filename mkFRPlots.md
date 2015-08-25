About real efficiency, fake rate  

# Region  
GT1S3B: #signal >=1, #base ==3, mSFOS=true  

# Commands  
## login.icepp.jp  
$source share/runOnLSF.sh [Dataset directory] GT1S3B  
$source share/mergeRootFiles.sh hXXXX (XXXX: number)  
$cd analysis/mkFRPlots/  
$root -q -b -n 'mkFRPlots.C+O("hXXXX","GT1S3B")'  
