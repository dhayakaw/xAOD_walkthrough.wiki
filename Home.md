Welcome to the xAOD_walkthrough wiki!

# xAOD_walkthrough
Analysis framework based on Base,2.1.30 with SUSYTools-00-05-00-26.

## Contents of the package ----
./MyAnalysis : analysis package for EventLoop.<br>
./lsfoutput  : empty directory to store LSF outputs (only for login.icepp.jp).<br>
./result     : empty directory to store results of each EventLoop process will be in this directory.<br>
./share      : contains misc. files (e.g. install.sh, GRL.xml, XSDB.txt).<br>
./analysis/  : analysis codes<br>
  --mkBasicPlots : ROOT script to make distributions of Data/MC.<br>

## Usage -----
kinit [your account]@CERN.CH #not necessary but recommended<br>
./share/install.sh #setting up RootCore and installing all necessary packages<br>

## Tips / example -----
$source rcSetup.sh<br>
$rc find_packages<br>
$rc compile<br>
$testRun -D test -n 10<br>
$source share/runOnLocal.sh [Dataset directory] [Signal selection]<br>
$source share/runOnLSF.sh [Dataset directory] [Signal selection]<br>