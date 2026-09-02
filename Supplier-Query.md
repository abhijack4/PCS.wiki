SELECT *
  FROM
      (SELECT PS.segment1 Supplier_number
            , PS.vendor_name Supplier_name
            , PSS.vendor_site_code Site
            , ZR.registration_number tax_registration_number
            , FABU.bu_name Business_Unit
            , (SELECT PMT_METHOD_TL.payment_method_name
                 FROM iby_external_payees_all PAYEES
                    , iby_ext_party_pmt_mthds PMT_METHOD
                    , iby_payment_methods_tl PMT_METHOD_TL
                 WHERE PMT_METHOD.ext_pmt_party_id = PAYEES.ext_payee_id
                   AND PAYEES.payee_party_id = PS.party_id
                   AND PAYEES.supplier_site_id = PSS.vendor_site_id
                   AND TRUNC(SYSDATE) BETWEEN TRUNC(PAYEES.start_date) AND TRUNC(PAYEES.end_date)
                   AND PMT_METHOD.payment_method_code = PMT_METHOD_TL.payment_method_code
                   AND PMT_METHOD.primary_flag = 'Y'
                   AND PMT_METHOD_TL.language = USERENV('LANG')
              ) Payment_Method
            , (SELECT ATL.name
                 FROM ap_terms_tl ATL
                WHERE ATL.term_id = PSS.terms_id
                  AND ATL.language = USERENV('LANG')
              ) Payment_Terms
            , (SELECT meaning 
                 FROM fnd_lookup_values_vl FLVV
                WHERE FLVV.lookup_type = 'PAY GROUP'
                  AND FLVV.lookup_code = PSS.pay_group_lookup_code
                  AND TRUNC(SYSDATE) BETWEEN TRUNC(NVL(FLVV.start_date_active,SYSDATE)) AND TRUNC(NVL(FLVV.end_date_active,SYSDATE+1))
              ) Pay_Group
            , (SELECT CAB.home_country
                 FROM ce_banks_v CAB
                    , iby_ext_bank_accounts_v IEBA
                WHERE CAB.bank_party_id = IEBA.bank_party_id
                  AND IEBA.ext_bank_account_id = ASSGN.ext_bank_account_id
                  AND CAB.bank_name = ASSGN.bank_name
                  AND TRUNC(SYSDATE) BETWEEN TRUNC(CAB.start_date) AND TRUNC(CAB.end_date)
               ) Bank_Country
            , ASSGN.Bank_Name
            , ASSGN.Bank_Number Bank_Code
            , ASSGN.Branch_Name
            , ASSGN.Branch_Number
            , ASSGN.Account_Number
            ,(SELECT account_suffix
                FROM iby_ext_bank_accounts_v PAY
               WHERE PAY.ext_bank_account_id = ASSGN.ext_bank_account_id
             ) Account_Suffix
            , (SELECT CBB.eft_swift_code
                 FROM ce_bank_branches_v CBB
                    , iby_ext_bank_accounts_v IEBA
                WHERE CBB.branch_party_id = IEBA.branch_party_id
                  AND IEBA.ext_bank_account_id = ASSGN.ext_bank_account_id
                  AND CBB.bank_name = ASSGN.bank_name
                  AND CBB.branch_number = ASSGN.branch_number
                  AND TRUNC(SYSDATE) BETWEEN TRUNC(CBB.start_date) AND TRUNC(CBB.end_date)
              ) BIC
            , ASSGN.IBAN
            , PSS.attribute2 BPAY_Biller_Code
            , (SELECT IEPA.remit_advice_email
                 FROM iby_external_payees_all IEPA
                WHERE IEPA.payee_party_id = ASSGN.party_id
                  AND IEPA.supplier_site_id = PSS.vendor_site_id
              ) Remit_Email_Address
            , CASE WHEN FND_GLOBAL.territory IN ('US', 'CA') THEN TO_CHAR(ASSGN.START_DATE, 'MM/DD/YYYY HH:MI AM')
                   WHEN FND_GLOBAL.territory IN ('NZ', 'AU') THEN TO_CHAR(ASSGN.START_DATE, 'DD/MM/YYYY HH:MI AM')
                   ELSE TO_CHAR(ASSGN.START_DATE, 'DD/MM/YYYY HH:MI AM')
              END start_date
            , CASE WHEN ASSGN.end_date LIKE '%4712%' THEN NULL
                   ELSE ( CASE WHEN FND_GLOBAL.territory IN ('US', 'CA') THEN TO_CHAR(ASSGN.END_DATE, 'MM/DD/YYYY HH:MI AM')
                               WHEN FND_GLOBAL.territory IN ('NZ', 'AU') THEN TO_CHAR(ASSGN.END_DATE, 'DD/MM/YYYY HH:MI AM')
                          ELSE TO_CHAR(ASSGN.END_DATE, 'DD/MM/YYYY HH:MI AM')
                          END
                        )
              END end_date
            , NVL((SELECT PPNF.full_name
                     FROM per_users PU
                        , per_person_names_f PPNF
                    WHERE PU.person_id = PPNF.person_id
                      AND PPNF.name_type = 'GLOBAL'
                      AND TRUNC(SYSDATE) BETWEEN TRUNC(PPNF.effective_start_date) AND TRUNC(PPNF.effective_end_date)
                      AND PU.username = ASSGN.last_updated_by
                  ), ASSGN.last_updated_by) last_updated_by
         FROM poz_suppliers_v PS
            , poz_supplier_sites_all_m PSS
            , fun_all_business_units_v FABU
            , iby_payee_assigned_bankacct_v ASSGN
            , zx_party_tax_profile     ZPTP
            , zx_registrations         ZR
        WHERE PS.vendor_id       = PSS.vendor_id
          AND PSS.vendor_site_id = ASSGN.supplier_site_id
          AND FABU.bu_id  = PSS.prc_bu_id
          AND ZR.party_tax_profile_id(+) =  ZPTP.party_tax_profile_id
          AND PSS.party_site_id       =  ZPTP.party_id(+)
        ) 