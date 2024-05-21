# totalnum_tools
Tools that assist with analytics on i2b2 patient count data.

## About the Patient Counting Scripts

The i2b2 patient counting scripts are part of the [main i2b2 data repository](https://github.com/i2b2/i2b2-data). They are documented in detail in the [i2b2 installation guide](https://community.i2b2.org/wiki/pages/viewpage.action?pageId=83001346). Here we provide information so that ENACT Sites can use the DQ Explorer with the output of these scripts.

## To participate in the ENACT Data Quality initiatives (for ENACT sites):

1. *Run the Scripts*. The scripts will count the total number of patients for every item in your ontology, and fill these in the c_totalnum column of your ontology tables. This will display in the i2b2 query tool (not SHRINE), to help researchers pick ontology items that have data behind them.
2. *Export the obfuscated totalnum_report table as a CSV file*. This file can be loaded into the DQ Explorer to find data quality problems through comparison with ENACT network averages. 
3. *Consider being a part of ENACT network-wide statistics*. The obfuscated reports of sites’ totalnums can be submitted to ENACT. These reports will be aggregated and average percents (not counts) of patients will be computed and used by the DQ Explorer tool. The obfuscated patient counts are only used to generate network-wide percentages. Also, we don’t expect submitting a patient count report will require any changes to your IRB – it is the same as submitting counts through SHRINE, at a larger scale. Contact information for submission will be posted on the ENACT Tech List.

# Running totalnum scripts
## Fast counting (requires i2b2 1.8.0, Microsoft SqlServer, and the ENACT ontology)
1. `exec FastTotalnumPrep or exec FastTotalnumPrep 'dbo'`(Run once when ontology changes.)
2. `exec FastTotalnumCount` (Actual counting, takes several hours.)
3. `exec FastTotalnumOutput or exec FastTotalnumOutput 'dbo','@'` (Output results to report table and ontology tables.)
## Classic counting (requires i2b2 1.7.12 or later; works on all database platforms and ontologies)
- Oracle:
`begin`
    `RUNTOTALNUM('observation_fact','<database_name>');`
`end;`
- Postgres: `select RUNTOTALNUM('observation_fact','public')` 
- Sql Server:
`exec RunTotalnum 'observation_fact','dbo','@'`

Note that fast counting works with ENACT-OMOP, but classic counting does not.


