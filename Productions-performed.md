Productions:

***

* /nfs/dust/cms/group/cms-llp/v0_pfXTag_calo
  * Run on miniAOD
  * Performed with https://github.com/lbenato/LLP2018/commit/586c48c80637952e647860fa23af3cc0fddaea64
  * Fixed gen weights
  * Included Imperial College tagger
  * Gen b-quarks asked to have pT>15 GeV and |eta|<2.4 (not ideal)

***

* /nfs/dust/cms/group/cms-llp/v1_gen_production_calo
  * Run on miniAOD
  * Performed with https://github.com/lbenato/LLP2018/commit/eb587ea60bfbf0fcf1eace79479c83d0efdef840
  * Fixed gen weights
  * Included radius 2D

***

* /nfs/dust/cms/group/cms-llp/v1_pfXTag_NOT_puppi_calo
  * Run on miniAOD
  * Performed with https://github.com/lbenato/LLP2018/commit/07b53eee29db5e7c3bf78dd653bff94f76664972
  * BUG: isPuppi wrongly set to False; hence, the production is actually performed with CHS
  * Fixed gen weights
  * Included Imperial College tagger
  * Included PU jet ID
  * Gen b-quarks asked to have pT>15 GeV and |eta|<2.4 (not ideal)

***

* /nfs/dust/cms/group/cms-llp/v2_pfXTag_puppi_calo
  * Run on miniAOD
  * Performed with https://github.com/lbenato/LLP2018/commit/c2dbf60a7b4e022ad13f80ddec0dda4688ca36a7
  * Fixed gen weights
  * Included Imperial College tagger
  * Included PU jet ID
  * Removed constraints on gen b quarks


***

* /nfs/dust/cms/group/cms-llp/v2_calo_AOD_2017
  * Run on 2017 AOD
  * Performed with https://github.com/lbenato/LLP2018/commit/930736cd55942c3a170d331fd049c6367be6b1af
  * Fixed all the variables according to Caltech
  * Included PFCandidates for graph net studies
  * SUSY submitted without lepton veto; to be applied to the other backgrounds