SELECT DISTINCT '1' as KEY,
'SAS AR INVOICES NOT SENT TO CUSTOMERS REPORT' AS TEMPLATE,
'en-US' AS LOCALE,
'EXCEL' AS OUTPUT_FORMAT,
'true' AS SAVE_OUTPUT,
'EMAIL' AS DEL_CHANNEL,
'SAS AR INVOICES NOT SENT TO CUSTOMERS REPORT'||' '||To_Char(SYSDATE,'dd-mm-yyyy') OUTPUT_NAME ,
'tejashwini.kh.external@sas.com' AS PARAMETER1, --Replace with the correct recipient
'tejashwini.kh.external@sas.com' AS PARAMETER2, --CC mail address
'bipublisher-report@oracle.com' AS PARAMETER3,--From Email
'AR Invoices not sent to customers' AS PARAMETER4,--Email Subject
'true' AS PARAMETER6,--Notify
--Build the HTML email body
'Hi,<br/>' ||
'Please find your invoice details below: <br/><br/>' ||
'<html><body>' ||
'<table border="1">' ||
'<tr><th>Business Unit</th><th>Transaction Number</th><th>Transaction Class</th><th>Source</th>' ||
'<th>Type</th><th>Date</th><th>Complete Flag</th><th>Amount</th><th>Currency</th>
<th>ContextValue</th>
<th>PA_Dff_Interfaced</th>
<th>Description</th>
<th>TaxClassificationCode</th>
<th>MIMIC_Invoice</th>
<th>GSA_IndicatorFlag</th>
<th>EDA_LocationCode</th>
<th>VAT_Number</th>
<th>Instructions</th>
<th>EmailAddress</th>
<th>EdicomInvoiceStatus</th></tr>' ||
LISTAGG('<tr>'||
'<td>'||BusinessUnit || '</td>' ||
'<td>' ||TransactionNumber || '</td>' ||
'<td>'||Class || '</td>' ||
'<td>' ||TransactionSource || '</td>' ||
'<td>' ||TransactionTypeName || '</td>' ||
'<td>' || TransactionDate || '</td>' ||
'<td>' ||Complete || '</td>' ||
'<td>' || InvoiceAmount ||'</td>' ||
'<td>' ||InvoiceCurrency || '</td>' ||
'<td>' ||ContextValue			|| '</td>' ||
'<td>' ||PA_Dff_Interfaced      || '</td>' ||
'<td>' ||Description            || '</td>' ||
'<td>' ||TaxClassificationCode  || '</td>' ||
'<td>' ||MIMIC_Invoice          || '</td>' ||
'<td>' ||GSA_IndicatorFlag      || '</td>' ||
'<td>' ||EDA_LocationCode       || '</td>' ||
'<td>' ||VAT_Number             || '</td>' ||
'<td>' ||Instructions           || '</td>' ||
'<td>' ||EmailAddress           || '</td>' ||
'<td>' ||EdicomInvoiceStatus    || '</td>' ||
'</tr>','')
WITHIN GROUP (ORDER BY TransactionNumber) ||'</table>' ||'</body></html>' AS PARAMETER5 -- Email Body
FROM
(
SELECT
BusinessUnit
,TransactionNumber
,Class
,TransactionSource
,TransactionTypeName
,TransactionDate
,Complete
,InvoiceAmount
,InvoiceCurrency
,ContextValue
,PA_Dff_Interfaced
,Description
,TaxClassificationCode
,MIMIC_Invoice
,GSA_IndicatorFlag
,EDA_LocationCode
,VAT_Number
,Instructions
,EmailAddress
,'TO Length : ' || TO_CHAR_LENGTH
 || CHR(13)||CHR(10) ||
 'CC Length : ' || CC_CHAR_LENGTH
 || CHR(13)||CHR(10) ||
 'BCC Length : ' || BCC_CHAR_LENGTH AS EMAIL_CHAR_LENGTH_DETAILS
 ,TO_CHAR_LENGTH
,CC_CHAR_LENGTH
,BCC_CHAR_LENGTH
,TD,SLESS,SYS
,EdicomInvoiceStatus
,CASE WHEN InvoiceAmount = '0' OR
MIMIC_Invoice = 'Yes' OR
UPPER(Instructions) like '%INTERNAL%' OR
UPPER(Instructions) LIKE '%DEDUCTION%' OR
UPPER(Instructions) LIKE '%DRAW%DOWN%' OR
UPPER(Instructions) LIKE '%DO%NOT%SEND%'
THEN 'Update Edicom Invoice Status as DNS'
 WHEN VAT_Number IS NULL THEN 'Update Customer Tax Registration Number'
WHEN GSA_IndicatorFlag = 'Y' AND EDA_LocationCode IS NULL THEN 'Update Edi location code'
WHEN (TO_CHAR_LENGTH > 100 or CC_CHAR_LENGTH > 100 or BCC_CHAR_LENGTH >100) THEN 'Reduce Email Address Length' end AS Action
from
(
SELECT
HOU.NAME BusinessUnit,
RCTA.TRX_NUMBER TransactionNumber,
RCTA.TRX_CLASS Class,
RBSA.NAME TransactionSource,
RCTTA.NAME TransactionTypeName,
To_char(RCTA.TRX_DATE, 'DD-MON-RRRR', 'nls_date_language=American') TransactionDate,
RCTA.COMPLETE_FLAG Complete,
SUM(RCTLA.EXTENDED_AMOUNT) InvoiceAmount,
RCTA.INVOICE_CURRENCY_CODE InvoiceCurrency,
RCTA.INTERFACE_HEADER_CONTEXT ContextValue,
RCTA.ATTRIBUTE1 PA_Dff_Interfaced,
RCTLA.DESCRIPTION Description, --optional
RCTLA.TAX_CLASSIFICATION_CODE TaxClassificationCode, --optional
RCTA.ORG_ID, --optional
CASE WHEN RCTLA.TAX_CLASSIFICATION_CODE = 'GIDB_MIMIC_RATE' OR RCTLA.DESCRIPTION LIKE '%{GIDB Invoice|Mimic%' THEN 'Yes' else 'No' end as MIMIC_Invoice,
(SELECT HOP.GSA_INDICATOR_FLAG FROM HZ_ORGANIZATION_PROFILES HOP WHERE HOP.PARTY_ID = HCA.PARTY_ID ) GSA_IndicatorFlag,
HCA.ATTRIBUTE8 EDA_LocationCode,
ZR.REGISTRATION_NUMBER VAT_Number,
RCTA.ATTRIBUTE7 Instructions,
RCTA.ATTRIBUTE4 EmailAddress,
    /* TO character length */
CASE WHEN INSTR(RCTA.ATTRIBUTE4, 'TO:') > 0 THEN LENGTH(SUBSTR(RCTA.ATTRIBUTE4,INSTR(RCTA.ATTRIBUTE4, 'TO:') + 3,CASE WHEN INSTR(RCTA.ATTRIBUTE4, ';CC:') > 0 THEN INSTR(RCTA.ATTRIBUTE4, ';CC:') - (INSTR(RCTA.ATTRIBUTE4, 'TO:') + 3) WHEN INSTR(RCTA.ATTRIBUTE4, ';BCC:') > 0 THEN INSTR(RCTA.ATTRIBUTE4, ';BCC:') - (INSTR(RCTA.ATTRIBUTE4, 'TO:') + 3) ELSE LENGTH(RCTA.ATTRIBUTE4) END
)) ELSE 0 END AS TO_CHAR_LENGTH,
    /* CC character length */
CASE WHEN INSTR(RCTA.ATTRIBUTE4, 'CC:') > 0 THEN LENGTH(SUBSTR(RCTA.ATTRIBUTE4,INSTR(RCTA.ATTRIBUTE4, 'CC:') + 3,CASE WHEN INSTR(RCTA.ATTRIBUTE4, ';BCC:') > 0 THEN INSTR(RCTA.ATTRIBUTE4, ';BCC:') - (INSTR(RCTA.ATTRIBUTE4, 'CC:') + 3) ELSE LENGTH(RCTA.ATTRIBUTE4) END )) ELSE 0 END AS CC_CHAR_LENGTH,
    /* BCC character length */
CASE WHEN INSTR(RCTA.ATTRIBUTE4, 'BCC:') > 0 THEN LENGTH(SUBSTR(RCTA.ATTRIBUTE4,INSTR(RCTA.ATTRIBUTE4, 'BCC:') + 4)) ELSE 0 END AS BCC_CHAR_LENGTH,
TRUNC(TRX_DATE) TD,
 TRUNC(SYSDATE) - 1 SLESS,
 TRUNC(SYSDATE) SYS,
TRIM(RCTA.ATTRIBUTE9) EdicomInvoiceStatus
FROM RA_CUSTOMER_TRX_ALL RCTA,
RA_CUSTOMER_TRX_LINES_ALL RCTLA,
HR_OPERATING_UNITS HOU,
RA_CUST_TRX_TYPES_ALL RCTTA,
RA_BATCH_SOURCES_ALL RBSA,
 HZ_CUST_ACCOUNTS HCA,
 ZX_PARTY_TAX_PROFILE ZPTP,
 ZX_REGISTRATIONS ZR
 
WHERE
RCTA.ORG_ID = HOU.ORGANIZATION_ID
AND RCTA.CUST_TRX_TYPE_SEQ_ID = RCTTA.CUST_TRX_TYPE_SEQ_ID  
AND RCTA.BATCH_SOURCE_SEQ_ID = RBSA.BATCH_SOURCE_SEQ_ID  
AND RCTA.CUSTOMER_TRX_ID = RCTLA.CUSTOMER_TRX_ID
AND ( UPPER(NVL(RCTA.ATTRIBUTE9,'X')) != 'CONFIRMED' OR UPPER(NVL(RCTA.ATTRIBUTE9,'X')) NOT LIKE '%DNS%')
  AND RCTA.BILL_TO_CUSTOMER_ID = HCA.CUST_ACCOUNT_ID  
  AND HCA.PARTY_ID = ZPTP.PARTY_ID
  AND ZPTP.PARTY_TAX_PROFILE_ID = ZR.PARTY_TAX_PROFILE_ID  
  AND ZR.REGISTRATION_TYPE_CODE = 'VAT'
  AND ZR.EFFECTIVE_TO IS NULL
--AND HOU.NAME IN ( '670_PT_EUR' )
--AND RCTA.TRX_NUMBER in ( '70000182')
 AND ((COALESCE(NULL,:P_BU) IS NULL) OR (HOU.NAME IN (:P_BU)))
AND TRUNC(RCTA.TRX_DATE) BETWEEN NVL(:P_TRX_FROM_DATE,TRUNC(RCTA.CREATION_DATE)) AND NVL(:P_TRX_TO_DATE,TRUNC(RCTA.CREATION_DATE))
/* AND (
(:P_BU IS NULL or HOU.NAME IN (:P_BU))
AND (
(
-- If both date parameters are missing, apply the 60 day default RANGE
:P_TRX_FROM_DATE IS NULL AND :P_TRX_TO_DATE IS NULL AND
TRUNC(RCTA.TRX_DATE) BETWEEN TRUNC(SYSDATE)-59 AND TRUNC(SYSDATE)
)
or
(
-- If only from date is missing assume it to be 60 days before the to date if the to date is within 60 days from today
:P_TRX_FROM_DATE is null and :P_TRX_TO_DATE is not null and
TRUNC(RCTA.TRX_DATE) BETWEEN TRUNC(:P_TRX_TO_DATE) - least(trunc(:P_TRX_TO_DATE) - TRUNC(SYSDATE)+59, 59) and trunc(:P_TRX_TO_DATE)
)
or
(
-- If only to date is missing assume it to be today but not extending more than 60 days from FROM date
:P_TRX_FROM_DATE is not null and :P_TRX_TO_DATE is null and
TRUNC(RCTA.TRX_DATE) BETWEEN TRUNC(:P_TRX_FROM_DATE) AND TRUNC(:P_TRX_FROM_DATE)+least(trunc(SYSDATE) - TRUNC(:P_TRX_FROM_DATE),59)
)
or
TRUNC(RCTA.TRX_DATE) BETWEEN TRUNC(NVL(:P_TRX_FROM_DATE,NVL(:P_TRX_TO_DATE, SYSDATE) - 59)) AND TRUNC(NVL(:P_TRX_TO_DATE, SYSDATE))

or
(
-- If both to date and from date are provided
:P_TRX_FROM_DATE is not null and :P_TRX_TO_DATE is not null and
TRUNC(RCTA.TRX_DATE) BETWEEN TRUNC(:P_TRX_FROM_DATE) AND TRUNC(:P_TRX_TO_DATE)
)
)
) */

group by
HOU.NAME,
RCTA.TRX_NUMBER,
RCTA.TRX_CLASS,
RBSA.NAME,
RCTTA.NAME,
RCTA.TRX_DATE,
RCTA.COMPLETE_FLAG,
RCTA.INVOICE_CURRENCY_CODE,
RCTA.INTERFACE_HEADER_CONTEXT,
RCTA.ATTRIBUTE1,
RCTLA.DESCRIPTION,
RCTLA.TAX_CLASSIFICATION_CODE,RCTA.ORG_ID,HCA.PARTY_ID,
RCTA.ATTRIBUTE7,
RCTA.ATTRIBUTE4,
RCTA.ATTRIBUTE9,
HCA.ATTRIBUTE8,
ZR.REGISTRATION_NUMBER
order by RCTA.TRX_DATE desc
)
)
