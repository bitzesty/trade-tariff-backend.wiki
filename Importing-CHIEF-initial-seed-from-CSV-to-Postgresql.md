```sql
-- Create temporary table to store CVS contents

CREATE TEMPORARY TABLE temp_chief_tamf
(
  fe_tsmp timestamp without time zone,
  msrgp_code varchar(255),
  msr_type varchar(255),
  tty_code varchar(255),
  tar_msr_no varchar(255),
  current_ind varchar(255),
  adval1_rate varchar(255),
  adval2_rate varchar(255),
  ai_factor varchar(255),
  cmdty_dmql varchar(255),
  cmdty_dmql_uoq varchar(255),
  cngp_code varchar(255),
  cntry_disp varchar(255),
  cntry_orig varchar(255),
  duty_type varchar(255),
  ec_supplement varchar(255),
  ec_exch_rate varchar(255),
  spcl_inst varchar(255),
  spfc1_cmpd_uoq varchar(255),
  spfc1_rate varchar(255),
  spfc1_uoq varchar(255),
  spfc2_rate varchar(255),
  spfc2_uoq varchar(255),
  spfc3_rate varchar(255),
  spfc3_uoq varchar(255),
  tamf_dt varchar(255),
  tamf_sta varchar(255),
  tamf_ty varchar(255)
);

-- Move contents from CVS to temporary table

COPY temp_chief_tamf FROM 'data/tariff/CHIEF_INITIAL_CSV/TAMF.csv' WITH CSV HEADER;


-- Insert into desired table from temporary table

INSERT INTO chief_tamf (fe_tsmp, msrgp_code, msr_type, tty_code, tar_msr_no, adval1_rate, adval2_rate, ai_factor, cmdty_dmql, cmdty_dmql_uoq, cngp_code, cntry_disp, cntry_orig, duty_type, ec_supplement, ec_exch_rate, spcl_inst, spfc1_cmpd_uoq, spfc1_rate, spfc1_uoq, spfc2_rate, spfc2_uoq, spfc3_rate, spfc3_uoq, tamf_dt, tamf_sta, tamf_ty, amend_indicator)
SELECT  fe_tsmp,
        NULLIF(msrgp_code, '') AS msrgp_code, 
        NULLIF(msr_type, '') AS msr_type, 
        NULLIF(tty_code, '') AS tty_code, 
        NULLIF(tar_msr_no, '') AS tar_msr_no, 
        NULLIF(adval1_rate, '')::numeric AS adval1_rate, 
        NULLIF(adval2_rate, '')::numeric AS adval2_rate, 
        NULLIF(ai_factor, '') as ai_factor, 
        NULLIF(cmdty_dmql, '')::numeric AS cmdty_dmql, 
        NULLIF(cmdty_dmql_uoq, '') as cmdty_dmql_uoq, 
        NULLIF(cngp_code, '') as cngp_code, 
        NULLIF(cntry_disp, '') as cntry_disp, 
        NULLIF(cntry_orig, '') as cntry_orig, 
        NULLIF(duty_type, '') as duty_type, 
        NULLIF(ec_supplement, '') as ec_supplement, 
        NULLIF(ec_exch_rate, '') as ec_exch_rate, 
        NULLIF(spcl_inst, '') as spcl_inst, 
        NULLIF(spfc1_cmpd_uoq, '') as spfc1_cmpd_uoq, 
        NULLIF(spfc1_rate, '')::numeric AS spfc1_rate, 
        NULLIF(spfc1_uoq, '') as spfc1_uoq, 
        NULLIF(spfc2_rate, '')::numeric AS spfc2_rate, 
        NULLIF(spfc2_uoq, '') as spfc2_uoq, 
        NULLIF(spfc3_rate, '')::numeric AS spfc3_rate, 
        NULLIF(spfc3_uoq, '') as spfc3_uoq, 
        NULLIF(tamf_dt, '') as tamf_dt, 
        NULLIF(tamf_sta, '') as tamf_sta, 
        NULLIF(tamf_ty, '') as tamf_ty, 
        'I' AS amend_indicator
FROM temp_chief_tamf WHERE msrgp_code NOT IN ('EX', 'VT', 'DL', 'PR', 'DP', 'DO', 'HO');


-- Drop temporary table
DROP TABLE temp_chief_tamf;
```