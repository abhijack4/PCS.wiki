
WITH params AS (
    SELECT 
        CAST(SYSTIMESTAMP AT TIME ZONE 'US/Arizona' AS TIMESTAMP) current_datetime
    FROM dual
),
run_sequence AS (
    SELECT COUNT(*)+1  AS run_seq
	
	from
ESS_REQUEST_HISTORY ERH,
ESS_REQUEST_PROPERTY ERP
WHERE 1=1
AND ERH.REQUESTID=ERP.REQUESTID
AND ERP.NAME='submit.argument4'
AND ERH.DEFINITION='JobDefinition://oracle/apps/ess/custom/Integrations/OTC/AR_TRANSACTION_JOB'
AND ERH.EXECUTABLE_STATUS = 'SUCCEEDED'
AND ERP.VALUE= '0'
--AND TRUNC(erh.processstart) = TRUNC(SYSDATE)
AND TRUNC(CAST(FROM_TZ(CAST(erh.processstart AS TIMESTAMP), 'UTC') AT TIME ZONE 'US/Arizona' AS DATE)) = TRUNC( CAST(SYSTIMESTAMP AT TIME ZONE 'US/Arizona' AS DATE))
),
base_filename AS (
    SELECT
        'Transaction_Prod_W' ||run_seq || '_' || TO_CHAR(current_datetime, 'YYYYMMDD_HH24MISS') || '.txt' AS filename
    FROM params, run_sequence
)
-- =======================================================
-- DATA FILE (WHEN DATA EXISTS)
-- =======================================================
SELECT '1' KEY
, 'TRANSACTIONS_LAYOUT' TEMPLATE
, 'eText' TEMPLATE_FORMAT
, 'en-US' LOCALE
, 'Text' OUTPUT_FORMAT
, 'true' SAVE_OUTPUT
, 'FTP' DEL_CHANNEL
, 'RSI_SFTP_SERVER' PARAMETER1  
, :username PARAMETER2
, :password PARAMETER3
, '/Webcollect/ARInvoices/Out/File' PARAMETER4
, bf.filename  PARAMETER5
, 'true' PARAMETER6
FROM base_filename bf