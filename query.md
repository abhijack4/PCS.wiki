WITH invoice_flags AS (
    SELECT aia.invoice_id,
           gl.currency_code AS Functional_Currency,
           MAX(CASE 
               WHEN aida.posted_flag = 'Y' THEN 'Final Accounted' 
               WHEN aida.posted_flag = 'N' AND aida.accounting_date IS NOT NULL THEN 'Draft' 
               ELSE 'Not Accounted' 
           END) AS accounting_status,
           MAX(CASE 
               WHEN aida.amount > 0 THEN aida.amount 
               ELSE NULL 
           END) AS entered_debit,
           MAX(CASE 
               WHEN NVL(aida.base_amount, aida.amount) > 0 THEN NVL(aida.base_amount, aida.amount) 
               ELSE NULL 
           END) AS accounted_debit,
           MAX(LENGTH(TO_CHAR(TRUNC(ABS(aida.amount))))) AS entered_amount_length,
           MAX(LENGTH(TO_CHAR(TRUNC(ABS(NVL(aida.base_amount, aida.amount)))))) AS accounted_amount_length,
           MAX(LENGTH(TO_CHAR(TRUNC(ABS(aia.invoice_amount))))) AS invoice_amount_length,
           aia.invoice_currency_code AS Foreign_Currency
    FROM ap_invoices_all aia
    LEFT JOIN gl_ledgers gl ON gl.ledger_id = aia.set_of_books_id
    LEFT JOIN ap_invoice_distributions_all aida ON aia.invoice_id = aida.invoice_id
    WHERE aia.creation_date >= NVL(:P_From_Date, aia.creation_date)
      AND aia.creation_date <= NVL(:P_To_Date, aia.creation_date)
    GROUP BY aia.invoice_id, gl.currency_code, aia.invoice_currency_code
    HAVING MAX(LENGTH(TO_CHAR(TRUNC(ABS(NVL(aida.base_amount, aida.amount)))))) >= 15
        OR MAX(LENGTH(TO_CHAR(TRUNC(ABS(aia.invoice_amount))))) >= 15
)
SELECT * FROM
(
    SELECT '1' KEY,
           aia.invoice_num AS invoice_number,
           TO_CHAR(aia.invoice_amount, 'FM999,999,999,999,999,999,999,999,999,999.00') AS invoice_amount,
           TO_CHAR(aia.invoice_date, 'DD-MON-RRRR', 'nls_date_language=American') AS invoice_date,
           TO_CHAR(aia.creation_date, 'DD-MON-RRRR', 'nls_date_language=American') AS invoice_creation_date,
           aia.approval_status AS validation_status,
           aila.line_number AS invoice_line_number,
           TO_CHAR(aila.amount, 'FM999,999,999,999,999,999,999,999,999,999.00') AS invoice_line_amount,
           HOUFT.name AS business_unit,
           aps.segment1 AS supplier_number,
           hp.party_name AS supplier_name,
           pha.segment1 AS po_number,
           aila.po_header_id AS PO_ID,
           aila.line_type_lookup_code AS line_type,
           f.accounting_status,
           TO_CHAR(f.entered_debit, 'FM999,999,999,999,999,999,999,999,999,999.00') AS entered_debit,
           TO_CHAR(f.accounted_debit, 'FM999,999,999,999,999,999,999,999,999,999.00') AS accounted_debit,
           f.entered_amount_length,
           f.accounted_amount_length,
           f.invoice_amount_length,
           f.Functional_Currency,
           f.Foreign_currency
    FROM ap_invoices_all aia
    JOIN invoice_flags f ON aia.invoice_id = f.invoice_id
    JOIN HR_ORGANIZATION_UNITS_F_TL HOUFT ON aia.org_id = HOUFT.organization_id AND HOUFT.LANGUAGE = 'US'
    JOIN ap_invoice_lines_all aila ON aia.invoice_id = aila.invoice_id
    JOIN poz_suppliers aps ON aia.vendor_id = aps.vendor_id
    JOIN hz_parties hp ON aps.party_id = hp.party_id
    LEFT JOIN po_headers_all pha ON aila.po_header_id = pha.po_header_id
    WHERE aila.line_type_lookup_code NOT IN ('AWT', 'TAX')
      AND ((COALESCE(NULL, :P_BU) IS NULL) OR (HOUFT.name IN (:P_BU)))
      AND aia.creation_date BETWEEN
          (
              CASE
                  WHEN (SELECT MAX(SUBMISSION)
                        FROM FUSION.REQUEST_HISTORY
                        WHERE UPPER(DEFINITION) LIKE UPPER('%INVOICEAMOUNT15DIGITTEST')
                          AND JOBTYPE = 'JobType://oracle/as/ess/ext/BIPJobType'
                          AND EXECUTABLE_STATUS = 'SUCCEEDED'
                       ) IS NULL
                  THEN TRUNC(SYSDATE) - (365 * 5)
                  ELSE (SELECT MAX(SUBMISSION)
                        FROM FUSION.REQUEST_HISTORY
                        WHERE UPPER(DEFINITION) LIKE UPPER('%INVOICEAMOUNT15DIGITTEST')
                          AND JOBTYPE = 'JobType://oracle/as/ess/ext/BIPJobType'
                          AND EXECUTABLE_STATUS = 'SUCCEEDED'
                       )
              END
          )
          AND ROUND(SYSTIMESTAMP + 1)

    UNION

    SELECT '1' KEY,
           NULL invoice_number,
           NULL invoice_amount,
           NULL invoice_date,
           NULL invoice_creation_date,
           NULL validation_status,
           NULL invoice_line_number,
           NULL invoice_line_amount,
           NULL business_unit,
           NULL supplier_number,
           NULL supplier_name,
           NULL po_number,
           NULL PO_ID,
           NULL line_type,
           NULL accounting_status,
           NULL entered_debit,
           NULL accounted_debit,
           NULL entered_amount_length,
           NULL accounted_amount_length,
           NULL invoice_amount_length,
           NULL Functional_Currency,
           NULL Foreign_currency
    FROM DUAL
    WHERE NOT EXISTS (
        SELECT 1
        FROM ap_invoices_all aia
        JOIN invoice_flags f ON aia.invoice_id = f.invoice_id
        JOIN HR_ORGANIZATION_UNITS_F_TL HOUFT ON aia.org_id = HOUFT.organization_id AND HOUFT.LANGUAGE = 'US'
        JOIN ap_invoice_lines_all aila ON aia.invoice_id = aila.invoice_id
        JOIN poz_suppliers aps ON aia.vendor_id = aps.vendor_id
        JOIN hz_parties hp ON aps.party_id = hp.party_id
        LEFT JOIN po_headers_all pha ON aila.po_header_id = pha.po_header_id
        WHERE aila.line_type_lookup_code NOT IN ('AWT', 'TAX')
          AND ((COALESCE(NULL, :P_BU) IS NULL) OR (HOUFT.name IN (:P_BU)))
          AND aia.creation_date BETWEEN
              (
                  CASE
                      WHEN (SELECT MAX(SUBMISSION)
                            FROM FUSION.REQUEST_HISTORY
                            WHERE UPPER(DEFINITION) LIKE UPPER('%INVOICEAMOUNT15DIGITTEST')
                              AND JOBTYPE = 'JobType://oracle/as/ess/ext/BIPJobType'
                              AND EXECUTABLE_STATUS = 'SUCCEEDED'
                           ) IS NULL
                      THEN TRUNC(SYSDATE) - (365 * 5)
                      ELSE (SELECT MAX(SUBMISSION)
                            FROM FUSION.REQUEST_HISTORY
                            WHERE UPPER(DEFINITION) LIKE UPPER('%INVOICEAMOUNT15DIGITTEST')
                              AND JOBTYPE = 'JobType://oracle/as/ess/ext/BIPJobType'
                              AND EXECUTABLE_STATUS = 'SUCCEEDED'
                           )
                  END
              )
              AND ROUND(SYSTIMESTAMP + 1)
    )
)
ORDER BY business_unit, invoice_creation_date, invoice_number, invoice_line_number