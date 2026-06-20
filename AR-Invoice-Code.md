create or replace PACKAGE BODY "RSI_OTC_AR_INV_TRANSFORM_AND_LOAD" AS
/***************************************************************************************************
File Name:          RSI_OTC_AR_INV_TRANSFORM_AND_LOAD.pkb
Package:            RSI_OTC_AR_INV_TRANSFORM_AND_LOAD
Create Date:        2025-XX-XX
Description:        Package body to validate and transform the InfoPro Invoice details and Import into fusion as part of OTC-I-042
****************************************************************************************************
/***************************************************************************************************/
    -- Procedure to validate InfoPro Invoice Lines
    PROCEDURE infopro_inv_line_validation (
        p_instance_id IN VARCHAR2,
        p_batch_num   IN NUMBER,
        p_file_name   IN VARCHAR2
    ) AS

        l_error_flag               VARCHAR2(10) := 0;
        l_err_count                NUMBER := 0;
        l_status                   VARCHAR2(25);
        l_err_msg                  VARCHAR2(4000);
        TYPE validate_record_new IS
            TABLE OF rsi_otc_ar_invoices_infopro_tbl%rowtype INDEX BY PLS_INTEGER;
        validate_record_values     validate_record_new;
        TYPE t_errors IS
            TABLE OF VARCHAR2(4000) INDEX BY PLS_INTEGER;
        TYPE t_oracle_bill_to_site_nums IS
            TABLE OF rsi_otc_ar_invoices_infopro_tbl.oracle_bill_to_site_num%TYPE INDEX BY PLS_INTEGER;
        v_oracle_bill_to_site_nums t_oracle_bill_to_site_nums;
        v_errors                   t_errors;
        v_seq_num                  NUMBER := 0;
        k                          NUMBER := 0;
        v_gl_date                  DATE := TO_DATE('20180101', 'YYYYMMDD');
        v_fromdate                 DATE;
        l_errors                   CLOB;
        v_validated_count          NUMBER := 0;
    BEGIN
        SELECT
            *
        BULK COLLECT
        INTO validate_record_values
        FROM
            rsi_otc_ar_invoices_infopro_tbl
        WHERE
                batch_num = p_batch_num
            AND instance_id = p_instance_id;

		-- Debugging: Check if any records were fetched
        dbms_output.put_line('Records to validate: ' || validate_record_values.count);
        FOR k IN 1..validate_record_values.count LOOP
            v_errors(k) := '';
            v_seq_num := validate_record_values(k).seq_num;
            dbms_output.put_line('Processing Line# ' || v_seq_num);

            /* IF validate_record_values(k).acct IS NULL THEN
                v_errors(k) := 'ACCT is null; ';
            END IF;

            IF validate_record_values(k).site IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Site is null; ';
            END IF; */

            IF validate_record_values(k).oracle_bill_to_acct_num IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle BILL-TO Account# is null; ';
            END IF;

            IF validate_record_values(k).oracle_bill_to_site_num IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle BILL-TO Site# is null; ';
            END IF;

            IF
                validate_record_values(k).oracle_bill_to_acct_num IS NOT NULL
                AND check_customer_exists(validate_record_values(k).oracle_bill_to_acct_num) IS NULL
            THEN
                v_errors(k) := v_errors(k)
                               || 'BILL-TO Account# is not present in Oracle Fusion; ';
            END IF;

            IF
                validate_record_values(k).oracle_bill_to_site_num IS NOT NULL
                AND check_bill_to_site_exists(validate_record_values(k).oracle_bill_to_acct_num, validate_record_values(k).oracle_bill_to_site_num)
                IS NULL
            THEN
                v_errors(k) := v_errors(k)
                               || 'BILL-TO Site# is not present in Oracle Fusion; ';
            END IF;

            /* IF validate_record_values(k).oracle_ship_to_acct_num IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle SHIP-TO Account# is null; ';
            END IF;

            IF validate_record_values(k).oracle_ship_to_site_num IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle SHIP-TO Site# is null; ';
            END IF; */

            IF
                validate_record_values(k).oracle_ship_to_acct_num IS NOT NULL
                AND validate_record_values(k).oracle_ship_to_site_num IS NULL
            THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle SHIP-TO Site# must be populated when SHIP-TO Account# is populated; ';
            END IF;

            IF
                validate_record_values(k).oracle_ship_to_acct_num IS NULL
                AND validate_record_values(k).oracle_ship_to_site_num IS NOT NULL
            THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle SHIP-TO Account# must be populated when SHIP-TO Site# is populated; ';
            END IF;

            IF validate_record_values(k).fromdate IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'FromDate is null; ';
            END IF;

            v_fromdate := to_date(validate_record_values(k).fromdate, 'YYYYMMDD');
            IF v_fromdate < v_gl_date THEN
                v_errors(k) := v_errors(k)
                               || 'FromDate is before the first open GL period (Jan 2018); ';
            END IF;

            IF validate_record_values(k).todate IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'ToDate is null; ';
            END IF;

            IF validate_record_values(k).recurring_chg_freq IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Recurring_Chg_Freq is null; ';
            END IF;

            IF validate_record_values(k).charge_code IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Charge_Code is null; ';
            END IF;

            IF validate_record_values(k).charge_code_desc IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Charge_Code_Desc is null; ';
            END IF;

            IF validate_record_values(k).charge_amount IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Charge_Amount is null; ';
            END IF;

            /* IF validate_record_values(k).original_charge IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Original_Charge is null; ';
            END IF; */

            /* IF validate_record_values(k).oracle_division IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle_Division is null; ';
            END IF;

            IF validate_record_values(k).oracle_lob IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle_Lob is null; ';
            END IF;

            IF validate_record_values(k).oracle_local IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Oracle_Local is null; ';
            END IF; */

            /* IF validate_record_values(k).quantity IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Quantity is null; ';
            END IF; */

            IF validate_record_values(k).charge_rate IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Charge_Rate is null; ';
            END IF;

            IF validate_record_values(k).infopro_obligation_id IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'InfoPro_Obligation_ID is null; ';
            END IF;

            IF validate_record_values(k).business_unit IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Business_Unit is null; ';
            END IF;

            IF validate_record_values(k).currency IS NULL THEN
                v_errors(k) := v_errors(k)
                               || 'Currency is null; ';
            END IF;

			-- If there are any errors, set the status to 'ERROR'
            IF v_errors(k) IS NOT NULL THEN
                validate_record_values(k).status := 'ERROR';
                validate_record_values(k).error_msg := v_errors(k);
                validate_record_values(k).seq_num := v_seq_num;
                dbms_output.put_line('Error in Line# ' || v_seq_num);
            END IF;

            dbms_output.put_line('Error in Line# '
                                 || v_seq_num
                                 || '-'
                                 || v_errors(k));

        END LOOP;

  -- Now, perform the bulk insert into the error table for records with errors

        BEGIN
            FORALL k IN INDICES OF validate_record_values SAVE EXCEPTIONS
                UPDATE rsi_otc_ar_invoices_infopro_tbl
                SET
                    status = validate_record_values(k).status,
                    error_msg = validate_record_values(k).error_msg
                WHERE
                        seq_num = validate_record_values(k).seq_num
                    AND validate_record_values(k).status = 'ERROR'
                    AND instance_id = p_instance_id
                    AND batch_num = p_batch_num;

        EXCEPTION
            WHEN OTHERS THEN
                l_err_count := SQL%bulk_exceptions.count;
                FOR i IN 1..l_err_count LOOP
				-- Print out details of each error during bulk insert
                    l_err_msg := 'Error#: '
                                 || i
                                 || '; Array index: '
                                 || SQL%bulk_exceptions(i).error_index
                                 || ': '
                                 || sqlerrm(-SQL%bulk_exceptions(i).error_code);
                END LOOP;

                l_errors := sqlerrm;
                INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                    job_name,
                    filename,
                    instance_id,
                    status,
                    error_msg,
                    created_date,
                    validated_record_count
                ) VALUES (
                    'RSI_INFOPRO_VALIDATE_DATA'
                    || p_batch_num
                    || '_'
                    || upper(replace(p_instance_id, '-', '_')),
                    p_file_name,
                    p_instance_id,
                    'FAILED',
                    l_errors,
                    sysdate,
                    v_validated_count
                );

                COMMIT;
        END;

        COMMIT; 

		/* UPDATE rsi_ar_invoices_infopro_tbl tbl1
            SET STATUS = 'ERROR',
                ERROR_MSG = ERROR_MSG||'ERROR IN ONE OR MORE LINES'
          WHERE 1 = 1
                AND EXISTS
                       (SELECT Seq_Num
                          FROM rsi_ar_invoices_infopro_tbl tbl2
                         WHERE     STATUS = 'ERROR'
                               AND tbl1.InfoPro_Obligation_ID = tbl2.InfoPro_Obligation_ID
                             ); */

        SELECT DISTINCT
            oracle_bill_to_site_num
        BULK COLLECT
        INTO v_oracle_bill_to_site_nums
        FROM
            rsi_otc_ar_invoices_infopro_tbl
        WHERE
                status = 'ERROR'
            AND instance_id = p_instance_id
            AND batch_num = p_batch_num;

		-- Perform the Update using FORALL for the collected IDs
        BEGIN
            FORALL i IN 1..v_oracle_bill_to_site_nums.count
                UPDATE rsi_otc_ar_invoices_infopro_tbl
                SET
                    status = 'ERROR',
                    error_msg = error_msg || 'ERROR IN ONE OR MORE LINES'
                WHERE
                        oracle_bill_to_site_num = v_oracle_bill_to_site_nums(i)
                    AND status NOT IN ( 'ERROR' )
                    AND instance_id = p_instance_id
                    AND batch_num = p_batch_num;

        EXCEPTION
            WHEN OTHERS THEN
                l_errors := sqlerrm;
                INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                    job_name,
                    filename,
                    instance_id,
                    status,
                    error_msg,
                    created_date,
                    validated_record_count
                ) VALUES (
                    'RSI_INFOPRO_VALIDATE_DATA'
                    || p_batch_num
                    || '_'
                    || upper(replace(p_instance_id, '-', '_')),
                    p_file_name,
                    p_instance_id,
                    'FAILED',
                    l_errors,
                    sysdate,
                    v_validated_count
                );

                COMMIT;
        END;

        INSERT INTO rsi_otc_ar_invoices_infopro_err_tbl
            ( SELECT
                *
            FROM
                rsi_otc_ar_invoices_infopro_tbl
            WHERE
                    status = 'ERROR'
                AND instance_id = p_instance_id
                AND batch_num = p_batch_num
            );

        DELETE FROM rsi_otc_ar_invoices_infopro_tbl
        WHERE
                status = 'ERROR'
            AND instance_id = p_instance_id
            AND batch_num = p_batch_num;
--Redesign
        COMMIT;
        EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
        SELECT /*+ PARALLEL(2) */
            COUNT(1)
        INTO v_validated_count
        FROM
            rsi_otc_ar_invoices_infopro_tbl
        WHERE
            instance_id = p_instance_id;

        INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
            job_name,
            filename,
            instance_id,
            status,
            error_msg,
            created_date,
            validated_record_count
        ) VALUES (
            'RSI_INFOPRO_VALIDATE_DATA'
            || p_batch_num
            || '_'
            || upper(replace(p_instance_id, '-', '_')),
            p_file_name,
            p_instance_id,
            'SUCCESS',
            NULL,
            sysdate,
            v_validated_count
        );

        COMMIT;
/*         p_err_buff := 'Invoice Lines Validation Completed Successfully';
        p_ret_code := 0; */
--Redesign
    EXCEPTION
        WHEN OTHERS THEN
--Redesign
/*             p_err_buff := sqlerrm;
            p_ret_code := -1; -- Indicating failure */
            l_errors := sqlerrm;
            ROLLBACK;
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date,
                validated_record_count
            ) VALUES (
                'RSI_INFOPRO_VALIDATE_DATA'
                || p_batch_num
                || '_'
                || upper(replace(p_instance_id, '-', '_')),
                p_file_name,
                p_instance_id,
                'FAILED',
                l_errors,
                sysdate,
                v_validated_count
            );

            COMMIT;
            RAISE;
--Redesign
    END infopro_inv_line_validation;
--Start V1.1
/*---------------------------------------------------------------------------------------------------------	
    PROCEDURE:         INFOPRO_INV_LINE_REPROCESS_VALIDATION
    Description:       Procedure to Re validate for re processing and load data into stage table
    Parameters:
    Name                     IN/OUT       Datatype          Description 
    -------------------      --------   ----------------  ----------------------------------------------
	p_instance_id              IN          VARCHAR2          This parameter Contains the OIC INSTANCE ID which invokes thos PRC
	p_filename                 IN		   VARCHAR2		     This parameter Contains the File name for to add in stage table for Reprocessing
	p_insert           	       IN		   VARCHAR2		     This parameter Contains Y/N which decided to do validation part of interting part when invoked 												
    p_ret_code                 OUT         NUMBER            This parameter Returns 0/-1 which is a indictor as ERROR code where 0 for Success and -1 for Error
	p_err_buff                 OUT         VARCHAR2          This Parameter Returns the status of process done either validated successfully or Interted successfully or got errored out
****************************************************************************************************/
    PROCEDURE infopro_inv_line_reprocess_validation (
        p_instance_id IN VARCHAR2,
        p_filename    IN VARCHAR2,
        p_insert      IN VARCHAR2
    ) AS

        l_error_flag                     VARCHAR2(10) := 0;
        l_err_count                      NUMBER := 0;
        l_status                         VARCHAR2(25);
        l_err_msg                        VARCHAR2(4000);
        TYPE validate_record_reprocess IS
            TABLE OF rsi_otc_ar_invoices_infopro_err_tbl%rowtype INDEX BY PLS_INTEGER;
        validate_reprocess_record_values validate_record_reprocess;
        TYPE t_errors IS
            TABLE OF VARCHAR2(4000) INDEX BY PLS_INTEGER;
        v_errors                         t_errors;
        v_seq_num                        NUMBER := 0;
        k                                NUMBER := 0;
        v_gl_date                        DATE := TO_DATE('20180101', 'YYYYMMDD');
        v_fromdate                       DATE;
        l_errors                         CLOB;
        v_total_count                    NUMBER := 0;
    BEGIN
-- Now, perform the re validation for records from error table which have status as REPROCESS and ERROR
        IF p_insert = 'N' THEN
       /*SELECT
                roaiiet.*
            BULK COLLECT
            INTO validate_reprocess_record_values
            FROM
                rsi_otc_ar_invoices_infopro_err_tbl roaiiet,
				rsi_otc_common_cust_sites_tbl roccst
            WHERE
                    1 = 1
                AND roaiiet.error_msg IN ( 'BILL-TO Account# is not present in Oracle Fusion; ', 'BILL-TO Site# is not present in Oracle Fusion; ',
                'BILL-TO Account# is not present in Oracle Fusion; BILL-TO Site# is not present in Oracle Fusion; ', 'ERROR IN ONE OR MORE LINES' )
                AND roaiiet.status IN ( 'ERROR', 'REPROCESS' )
				AND roaiiet.oracle_bill_to_acct_num =roccst.account_number 
				AND roaiiet.oracle_bill_to_site_num = roccst.party_site_number ;
		-- Debugging: Check if any records were fetched
        --dbms_output.put_line('Records to validate: ' || validate_reprocess_record_values.count);

     BEGIN
                FORALL k IN INDICES OF validate_reprocess_record_values SAVE EXCEPTIONS
                    UPDATE rsi_otc_ar_invoices_infopro_err_tbl
                    SET
                        status = 'REPROCESS'
                    WHERE
                            seq_num = validate_reprocess_record_values(k).seq_num;*/

            BEGIN
                MERGE INTO rsi_otc_ar_invoices_infopro_err_tbl t
                USING (
                          SELECT
                              roaiiet.*
                          FROM
                              rsi_otc_ar_invoices_infopro_err_tbl roaiiet,
                              rsi_otc_common_cust_sites_tbl       roccst
                          WHERE
                                  1 = 1
                              AND roaiiet.error_msg IN ( 'BILL-TO Account# is not present in Oracle Fusion; ', 'BILL-TO Site# is not present in Oracle Fusion; ',
                              'BILL-TO Account# is not present in Oracle Fusion; BILL-TO Site# is not present in Oracle Fusion; ', 'ERROR IN ONE OR MORE LINES' )
                              AND roaiiet.status IN ( 'ERROR', 'REPROCESS' )
                              AND roaiiet.oracle_bill_to_acct_num = roccst.account_number
                              AND roaiiet.oracle_bill_to_site_num = roccst.party_site_number
                      )
                d ON ( t.seq_num = d.seq_num )
                WHEN MATCHED THEN UPDATE
                SET status = 'REPROCESS'
                WHERE
                    1 = 1;
--Redesign		
                COMMIT;
                EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
                SELECT /*+ PARALLEL(4) */
                    COUNT(1)
                INTO v_total_count
                FROM
                    rsi_otc_ar_invoices_infopro_err_tbl
                WHERE
                    status = 'REPROCESS';

                INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                    job_name,
                    filename,
                    instance_id,
                    status,
                    error_msg,
                    created_date,
                    total_count
                ) VALUES (
                    'RSI_INFOPRO_REPROCESS_DATA_'
                    || upper(replace(p_instance_id, '-', '_')),
                    p_filename,
                    p_instance_id,
                    'SUCCESS',
                    NULL,
                    sysdate,
                    v_total_count
                );

                COMMIT;
            EXCEPTION
                WHEN OTHERS THEN
                    l_errors := sqlerrm;
                    ROLLBACK;
                    INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                        job_name,
                        filename,
                        instance_id,
                        status,
                        error_msg,
                        created_date,
                        total_count
                    ) VALUES (
                        'RSI_INFOPRO_REPROCESS_DATA_'
                        || upper(replace(p_instance_id, '-', '_')),
                        p_filename,
                        p_instance_id,
                        'FAILED',
                        l_errors,
                        sysdate,
                        v_total_count
                    );

                    COMMIT;
--Redesign					
                    RAISE;
					/*l_err_count := SQL%bulk_exceptions.count;
                    FOR i IN 1..l_err_count LOOP
				-- Print out details of each error during bulk insert
                        l_err_msg := 'Error#: '
                                     || i
                                     || '; Array index: '
                                     || SQL%bulk_exceptions(i).error_index
                                     || ': '
                                     || sqlerrm(-SQL%bulk_exceptions(i).error_code);
                    END LOOP;*/

            END;
/* 
            p_err_buff := 'Invoice Lines Re Validation Completed for Re Processing Successfully';
            p_ret_code := 0; */

        END IF;
  -- Now, perform the bulk insert into the stg table for records from error table which have status as REPROCESS				
        IF p_insert = 'Y' THEN
            INSERT INTO rsi_otc_ar_invoices_infopro_tbl (
                line_num,
                subline_num,
                invoice_num,
                obligation_date,
                oracle_bill_to_acct_num,
                oracle_bill_to_site_num,
                oracle_ship_to_acct_num,
                oracle_ship_to_site_num,
                container_grp,
                contract_num,
                contract_group,
                payment_terms,
                invoice_date,
                fromdate,
                todate,
                recurring_chg_freq,
                charge_code,
                charge_code_desc,
                charge_amount,
                original_charge,
                container_type,
                container_size,
                compactor,
                container_description,
                special_handling_code,
                disposal_tkt_num,
                disposal_tkt_seq,
                igrevd,
                landfill_code,
                landfill_price_code,
                uom,
                po_num,
                acct_type,
                print_note,
                charge_note,
                receipt_num,
                oracle_division,
                oracle_lob,
                oracle_local,
                schedule,
                quantity,
                charge_rate,
                site_po_num,
                source_code,
                infopro_obligation_id,
                tax_line_identifier,
                landfill_price_code_desc,
                business_unit,
                currency,
                quantity_on_order,
                bill_code,
                consolidation_flag,
                consolidation_desc,
                infopro_site_name,
                service_site_address,
                service_site_city,
                service_site_state,
                service_site_zip,
                infopro_site_number,
                infopro_company,
                infopro_account,
                status,
                filename,
                instance_id
            )
                ( SELECT
                    line_num,
                    subline_num,
                    invoice_num,
                    obligation_date,
                    oracle_bill_to_acct_num,
                    oracle_bill_to_site_num,
                    oracle_ship_to_acct_num,
                    oracle_ship_to_site_num,
                    container_grp,
                    contract_num,
                    contract_group,
                    payment_terms,
                    invoice_date,
                    fromdate,
                    todate,
                    recurring_chg_freq,
                    charge_code,
                    charge_code_desc,
                    charge_amount,
                    original_charge,
                    container_type,
                    container_size,
                    compactor,
                    container_description,
                    special_handling_code,
                    disposal_tkt_num,
                    disposal_tkt_seq,
                    igrevd,
                    landfill_code,
                    landfill_price_code,
                    uom,
                    po_num,
                    acct_type,
                    print_note,
                    charge_note,
                    receipt_num,
                    oracle_division,
                    oracle_lob,
                    oracle_local,
                    schedule,
                    quantity,
                    charge_rate,
                    site_po_num,
                    source_code,
                    infopro_obligation_id,
                    tax_line_identifier,
                    landfill_price_code_desc,
                    business_unit,
                    currency,
                    quantity_on_order,
                    bill_code,
                    consolidation_flag,
                    consolidation_desc,
                    infopro_site_name,
                    service_site_address,
                    service_site_city,
                    service_site_state,
                    service_site_zip,
                    infopro_site_number,
                    infopro_company,
                    infopro_account,
                    'NEW',
                    p_filename,
                    p_instance_id
                FROM
                    rsi_otc_ar_invoices_infopro_err_tbl
                WHERE
                    status = 'REPROCESS'
                );
--Redesign
            COMMIT;
            EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
            SELECT /*+ PARALLEL(4) */
                COUNT(1)
            INTO v_total_count
            FROM
                rsi_otc_ar_invoices_infopro_tbl
            WHERE
                instance_id = p_instance_id;
			--Redesign
/*             p_err_buff := 'Invoice Lines Loaded to Stage Table for Re Processing Successfully';
            p_ret_code := 0; */

            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date,
                total_count
            ) VALUES (
                'RSI_INFOPRO_REPROCESS_DATA_'
                || upper(replace(p_instance_id, '-', '_')),
                p_filename,
                p_instance_id,
                'SUCCESS',
                NULL,
                sysdate,
                v_total_count
            );

            COMMIT;
--Redesign
        END IF;

    EXCEPTION
        WHEN OTHERS THEN
--Redesign
/*             p_err_buff := sqlerrm;
            p_ret_code := -1; -- Indicating failure */
            l_errors := sqlerrm;
            ROLLBACK;
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date,
                total_count
            ) VALUES (
                'RSI_INFOPRO_REPROCESS_DATA_'
                || upper(replace(p_instance_id, '-', '_')),
                p_filename,
                p_instance_id,
                'FAILED',
                l_errors,
                sysdate,
                v_total_count
            );
--Redesign
            COMMIT;
            RAISE;
    END infopro_inv_line_reprocess_validation;
--End V1.1
	-- Procedure to transform and load data

    PROCEDURE transform_and_load_data (
        p_instance_id IN VARCHAR2,
        p_batch_num   IN NUMBER,
        p_file_name   IN VARCHAR2
    ) IS
		-- These types are defined correctly at the spec level
        TYPE rsi_ar_invoices_infopro_tab IS
            TABLE OF rsi_ar_invoices_infopro_row;
        TYPE rsi_ar_inv_infopro_iface_tab IS
            TABLE OF rsi_ar_inv_infopro_iface_row;
        l_ar_inv_infopro_data  rsi_ar_invoices_infopro_tab := rsi_ar_invoices_infopro_tab();
        l_ar_inv_iface         rsi_ar_inv_infopro_iface_tab := rsi_ar_inv_infopro_iface_tab();
        l_err_msg              VARCHAR2(4000) := NULL;
        l_err_count            NUMBER := 0;
        v_do_not_defer         BOOLEAN;
        v_exists               NUMBER(1);
        v_parent_context       VARCHAR2(30);
        v_parent_attr1         VARCHAR2(30);
        v_parent_attr2         VARCHAR2(30);
        v_parent_attr3         VARCHAR2(30);
        v_parent_attr4         VARCHAR2(30);
        v_parent_attr5         VARCHAR2(30);
        v_parent_attr6         VARCHAR2(30);
        v_parent_attr7         VARCHAR2(30);
        v_parent_attr8         VARCHAR2(30);
        v_parent_attr9         VARCHAR2(30);
        v_parent_attr10        VARCHAR2(30);
        v_parent_attr11        VARCHAR2(30);
        v_parent_attr12        VARCHAR2(30);
        v_parent_attr13        VARCHAR2(30);
        v_parent_attr14        VARCHAR2(30);
        v_parent_attr15        VARCHAR2(30);
        l_previous_trx_grp_ref VARCHAR2(200);
        l_current_trx_grp_ref  VARCHAR2(200);
        v_obligation_date      DATE;
        v_from_date            DATE;
        v_to_date              DATE;
        l_errors               CLOB;
        v_processed_count      NUMBER := 0;
        CURSOR c_ar_inv_data IS
        SELECT
            rit.*,
            cs.customer_ar_division AS divison,
            cs.invoice_by_po_type,
            cs.payment_term         AS pmt_terms
        FROM
                 rsi_otc_ar_invoices_infopro_tbl rit
            JOIN rsi_otc_common_cust_sites_tbl cs ON cs.party_site_number = rit.oracle_bill_to_site_num
        WHERE
                rit.batch_num = p_batch_num
            AND rit.instance_id = p_instance_id
            AND rit.status = 'TRANSFORMED'
        ORDER BY
            rit.infopro_obligation_id,
            to_number(rit.line_num),
            to_number(rit.subline_num);

    BEGIN
		-- Fetch records into the collection for transformation
        OPEN c_ar_inv_data;
        LOOP
            FETCH c_ar_inv_data
            BULK COLLECT INTO l_ar_inv_infopro_data LIMIT 5000;
      --  CLOSE c_ar_inv_data;
            EXIT WHEN l_ar_inv_infopro_data.count = 0;

		-- Process and transform records
            FOR i IN 1..l_ar_inv_infopro_data.count LOOP
                l_current_trx_grp_ref := NULL;
                dbms_output.put_line(l_ar_inv_infopro_data(i).seq_num);
                l_ar_inv_iface.extend;
                l_ar_inv_iface(l_ar_inv_iface.last).seq_num := l_ar_inv_infopro_data(i).seq_num;
                l_ar_inv_iface(l_ar_inv_iface.last).line_type :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).tax_line_identifier = 'TAX' THEN
                            'TAX'
                        ELSE 'LINE'
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).trx_date := to_char(to_date(l_ar_inv_infopro_data(i).obligation_date, 'YYYYMMDD'),
                'YYYY/MM/DD');

                l_ar_inv_iface(l_ar_inv_iface.last).gl_date := l_ar_inv_iface(l_ar_inv_iface.last).trx_date;

                l_ar_inv_iface(l_ar_inv_iface.last).bill_customer_account_number := l_ar_inv_infopro_data(i).oracle_bill_to_acct_num;
                l_ar_inv_iface(l_ar_inv_iface.last).bill_customer_site_number := l_ar_inv_infopro_data(i).oracle_bill_to_site_num;
                l_ar_inv_iface(l_ar_inv_iface.last).ship_customer_account_number := l_ar_inv_infopro_data(i).oracle_ship_to_acct_num;
                l_ar_inv_iface(l_ar_inv_iface.last).ship_customer_site_number := l_ar_inv_infopro_data(i).oracle_ship_to_site_num;
                l_ar_inv_iface(l_ar_inv_iface.last).term_name := l_ar_inv_infopro_data(i).pmt_terms;
                l_ar_inv_iface(l_ar_inv_iface.last).description := l_ar_inv_infopro_data(i).charge_code_desc;
                l_ar_inv_iface(l_ar_inv_iface.last).uom_code := nvl(l_ar_inv_infopro_data(i).uom, 'EA');

                l_ar_inv_iface(l_ar_inv_iface.last).quantity :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).quantity = 0 THEN
                            1
                        ELSE nvl(l_ar_inv_infopro_data(i).quantity, 1)
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).unit_selling_price :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).quantity = 0 THEN
                            l_ar_inv_infopro_data(i).charge_amount
                        ELSE round(l_ar_inv_infopro_data(i).charge_amount / l_ar_inv_infopro_data(i).quantity, 2)
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).amount := round(l_ar_inv_iface(l_ar_inv_iface.last).quantity * l_ar_inv_iface(l_ar_inv_iface.
                last).unit_selling_price, 2);

                l_ar_inv_iface(l_ar_inv_iface.last).bu_name := l_ar_inv_infopro_data(i).business_unit;
                l_ar_inv_iface(l_ar_inv_iface.last).currency_code := l_ar_inv_infopro_data(i).currency;
                l_ar_inv_iface(l_ar_inv_iface.last).batch_source_name := 'RSI_INFOPRO_BILLING';
                l_ar_inv_iface(l_ar_inv_iface.last).cust_trx_type_name := 'RSI INVOICE';
                l_ar_inv_iface(l_ar_inv_iface.last).conversion_type := 'User';
                l_ar_inv_iface(l_ar_inv_iface.last).conversion_rate := 1;
                l_ar_inv_iface(l_ar_inv_iface.last).conversion_date := l_ar_inv_iface(l_ar_inv_iface.last).trx_date;

                l_ar_inv_iface(l_ar_inv_iface.last).header_attribute_category := 'RSI INVOICE';
--Start V1.2			
            --l_ar_inv_iface(l_ar_inv_iface.last).header_attribute1 := l_ar_inv_infopro_data(i).infopro_obligation_id;
--End V1.2			
                l_ar_inv_iface(l_ar_inv_iface.last).header_attribute2 := l_ar_inv_infopro_data(i).divison;
--Start V1.2			
                l_ar_inv_iface(l_ar_inv_iface.last).header_attribute6 := l_ar_inv_infopro_data(i).filename;
--End V1.2				
                l_ar_inv_iface(l_ar_inv_iface.last).invoicing_rule_name := 'Advance Invoice';
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_context := 'RSI INV LINE TRX';
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute1 :=
                    CASE l_ar_inv_infopro_data(i).invoice_by_po_type
                        WHEN 'SERVICE PO' THEN
                            nvl(nullif(l_ar_inv_infopro_data(i).po_num, ''), l_ar_inv_infopro_data(i).infopro_obligation_id)
                            || lpad(l_ar_inv_infopro_data(i).line_num, 5, '0')
                            || l_ar_inv_infopro_data(i).subline_num
                        WHEN 'SITE PO' THEN
                            nvl(nullif(l_ar_inv_infopro_data(i).site_po_num, ''), l_ar_inv_infopro_data(i).infopro_obligation_id)
                            || lpad(l_ar_inv_infopro_data(i).line_num, 5, '0')
                            || l_ar_inv_infopro_data(i).subline_num
                        ELSE -- Fallback for any other outcome, including NULL
                         l_ar_inv_infopro_data(i).infopro_obligation_id
                             || lpad(l_ar_inv_infopro_data(i).line_num, 5, '0')
                             || l_ar_inv_infopro_data(i).subline_num
                    END;
--Start V1.1
            --l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute2 := nvl(l_ar_inv_infopro_data(i).infopro_site_number, 'NA');
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute2 := nvl(l_ar_inv_infopro_data(i).infopro_site_number, 'None');

            --l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute3 := nvl(l_ar_inv_infopro_data(i).container_grp, 'NA');
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute3 := nvl(l_ar_inv_infopro_data(i).container_grp, 'None');
--End V1.1			
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute4 := l_ar_inv_infopro_data(i).fromdate
                                                                                 || '|'
                                                                                 || l_ar_inv_infopro_data(i).todate
                                                                                 || '|'
                                                                                 || l_ar_inv_infopro_data(i).original_charge;

                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute5 := l_ar_inv_infopro_data(i).disposal_tkt_num
                                                                                 || '|'
                                                                                 || l_ar_inv_infopro_data(i).disposal_tkt_seq
                                                                                 || '|'
                                                                                 || l_ar_inv_infopro_data(i).receipt_num;

                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute6 := l_ar_inv_infopro_data(i).source_code
                                                                                 || '|'
                                                                                 || l_ar_inv_infopro_data(i).bill_code;
--Start V1.1
            /* l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute7 := nvl(l_ar_inv_infopro_data(i).po_num, 'NA');

            l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute8 := nvl(l_ar_inv_infopro_data(i).site_po_num, 'NA');

            l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute9 := nvl(l_ar_inv_infopro_data(i).charge_code_desc, 'NA');

            l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute10 := nvl(l_ar_inv_infopro_data(i).oracle_division, 'NA'); */

                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute7 := nvl(l_ar_inv_infopro_data(i).po_num, 'None');

                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute8 := nvl(l_ar_inv_infopro_data(i).site_po_num, 'None');

                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute9 := nvl(l_ar_inv_infopro_data(i).charge_code_desc, 'None');

                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute10 := nvl(l_ar_inv_infopro_data(i).oracle_division, 'None');

--End V1.1
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute11 := substr(l_ar_inv_infopro_data(i).consolidation_flag
                                                                                         || '|'
                                                                                         || l_ar_inv_infopro_data(i).consolidation_desc,
                                                                                         1, 30);
--Start V1.1
            --l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute12 := 'NA';
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute12 := 'None';
--End V1.1			
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute13 := NULL
                                                                                  || '|'
                                                                                  || NULL
                                                                                  || '|'
                                                                                  || NULL;
--Start V1.1
            --l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute14 := 'NA';
--Start V1.2			
            --l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute14 := 'None';
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute14 := l_ar_inv_infopro_data(i).infopro_obligation_id;
--End V1.2			
--End V1.1		
--Start V1.2	
            /* l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute15 :=
                CASE l_ar_inv_infopro_data(i).invoice_by_po_type
                    WHEN 'SERVICE PO' THEN
                        nvl(nullif(l_ar_inv_infopro_data(i).po_num, ''), l_ar_inv_infopro_data(i).infopro_obligation_id)
                        || l_ar_inv_infopro_data(i).oracle_bill_to_site_num
                    WHEN 'SITE PO' THEN
                        nvl(nullif(l_ar_inv_infopro_data(i).site_po_num, ''), l_ar_inv_infopro_data(i).infopro_obligation_id)
                        || l_ar_inv_infopro_data(i).oracle_bill_to_site_num
                    ELSE -- Fallback for any other outcome, including NULL
                     l_ar_inv_infopro_data(i).infopro_obligation_id
                         || l_ar_inv_infopro_data(i).oracle_bill_to_site_num
                END; */
                l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute15 :=
                    CASE l_ar_inv_infopro_data(i).invoice_by_po_type
                        WHEN 'SERVICE PO' THEN
                            l_ar_inv_infopro_data(i).po_num
                            || l_ar_inv_infopro_data(i).oracle_bill_to_site_num
                        WHEN 'SITE PO' THEN
                            l_ar_inv_infopro_data(i).site_po_num
                            || l_ar_inv_infopro_data(i).oracle_bill_to_site_num
                        ELSE -- Fallback for any other outcome, including NULL
                         l_ar_inv_infopro_data(i).oracle_bill_to_site_num
                    END;

--End V1.2				

                l_current_trx_grp_ref := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute1
                                         || l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute14
                                         || l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute15;

                IF l_ar_inv_infopro_data(i).subline_num = '0' THEN
				-- This is a parent line, store its attributes
                    v_parent_context := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_context;
                    v_parent_attr1 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute1;
                    v_parent_attr2 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute2;
                    v_parent_attr3 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute3;
                    v_parent_attr4 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute4;
                    v_parent_attr5 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute5;
                    v_parent_attr6 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute6;
                    v_parent_attr7 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute7;
                    v_parent_attr8 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute8;
                    v_parent_attr9 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute9;
                    v_parent_attr10 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute10;
                    v_parent_attr11 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute11;
                    v_parent_attr12 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute12;
                    v_parent_attr13 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute13;
                    v_parent_attr14 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute14;
                    v_parent_attr15 := l_ar_inv_iface(l_ar_inv_iface.last).interface_line_attribute15;
                ELSIF
                    to_number(l_ar_inv_infopro_data(i).subline_num) > 0
                    AND l_current_trx_grp_ref <> l_previous_trx_grp_ref
                THEN
                    v_parent_context := NULL;
                    v_parent_attr1 := NULL;
                    v_parent_attr2 := NULL;
                    v_parent_attr3 := NULL;
                    v_parent_attr4 := NULL;
                    v_parent_attr5 := NULL;
                    v_parent_attr6 := NULL;
                    v_parent_attr7 := NULL;
                    v_parent_attr8 := NULL;
                    v_parent_attr9 := NULL;
                    v_parent_attr10 := NULL;
                    v_parent_attr11 := NULL;
                    v_parent_attr12 := NULL;
                    v_parent_attr13 := NULL;
                    v_parent_attr14 := NULL;
                    v_parent_attr15 := NULL;
                ELSE
				-- This is a subline, link to the parent line's stored attributes
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_context := v_parent_context;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute1 := v_parent_attr1;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute2 := v_parent_attr2;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute3 := v_parent_attr3;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute4 := v_parent_attr4;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute5 := v_parent_attr5;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute6 := v_parent_attr6;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute7 := v_parent_attr7;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute8 := v_parent_attr8;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute9 := v_parent_attr9;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute10 := v_parent_attr10;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute11 := v_parent_attr11;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute12 := v_parent_attr12;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute13 := v_parent_attr13;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute14 := v_parent_attr14;
                    l_ar_inv_iface(l_ar_inv_iface.last).link_to_line_attribute15 := v_parent_attr15;
                END IF;

                l_ar_inv_iface(l_ar_inv_iface.last).attribute_category := 'RSI CHARGE LINE';
                l_ar_inv_iface(l_ar_inv_iface.last).attribute1 := l_ar_inv_infopro_data(i).charge_code;
                l_ar_inv_iface(l_ar_inv_iface.last).attribute2 := l_ar_inv_infopro_data(i).recurring_chg_freq;
                l_ar_inv_iface(l_ar_inv_iface.last).attribute3 :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).acct_type = 'T' THEN
                            'T'
                        ELSE 'P'
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).attribute4 := l_ar_inv_infopro_data(i).oracle_division;
                l_ar_inv_iface(l_ar_inv_iface.last).attribute5 := l_ar_inv_infopro_data(i).oracle_lob;
                l_ar_inv_iface(l_ar_inv_iface.last).attribute6 := l_ar_inv_infopro_data(i).oracle_local;
                l_ar_inv_iface(l_ar_inv_iface.last).attribute7 := l_ar_inv_infopro_data(i).container_type
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).container_size
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).container_description
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).quantity_on_order
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).schedule;

                l_ar_inv_iface(l_ar_inv_iface.last).attribute8 := l_ar_inv_infopro_data(i).contract_num
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).contract_group
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).compactor
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).special_handling_code
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).infopro_company
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).infopro_account;

                l_ar_inv_iface(l_ar_inv_iface.last).attribute9 := l_ar_inv_infopro_data(i).landfill_code
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).landfill_price_code
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).landfill_price_code_desc
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).print_note
                                                                  || '|'
                                                                  || l_ar_inv_infopro_data(i).charge_note;

                l_ar_inv_iface(l_ar_inv_iface.last).attribute10 := l_ar_inv_infopro_data(i).infopro_site_name;
                l_ar_inv_iface(l_ar_inv_iface.last).attribute11 := l_ar_inv_infopro_data(i).service_site_address;
                l_ar_inv_iface(l_ar_inv_iface.last).attribute12 := l_ar_inv_infopro_data(i).service_site_city
                                                                   || '|'
                                                                   || l_ar_inv_infopro_data(i).service_site_state
                                                                   || '|'
                                                                   || l_ar_inv_infopro_data(i).service_site_zip;

                l_ar_inv_iface(l_ar_inv_iface.last).purchase_order :=
                    CASE l_ar_inv_infopro_data(i).invoice_by_po_type
                        WHEN 'SERVICE PO' THEN
                            nvl(l_ar_inv_infopro_data(i).po_num, '')
                        WHEN 'SITE PO' THEN
                            nvl(l_ar_inv_infopro_data(i).site_po_num, '')
                        ELSE -- Fallback for any other outcome, including NULL
                         NULL
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).tax_regime_code :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).subline_num = '0' THEN
                            NULL
                        ELSE 'RSI-OTC P2 TAX REGIME'
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).tax :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).subline_num = '0' THEN
                            NULL
                        ELSE 'RSI-OTC P2 TAX TYPE' || l_ar_inv_infopro_data(i).subline_num
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).tax_status_code :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).subline_num = '0' THEN
                            NULL
                        ELSE 'RSI-OTC P2 TAX STATUS'
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).tax_rate_code :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).subline_num = '0' THEN
                            NULL
                        ELSE 'RSI-OTC P2 TAX RATE CODE' || l_ar_inv_infopro_data(i).subline_num
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).tax_jurisdiction_code :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).subline_num = '0' THEN
                            NULL
                        ELSE 'RSI-OTC P2 TAX JURISDICTION'
                    END;

                l_ar_inv_iface(l_ar_inv_iface.last).tax_rate :=
                    CASE
                        WHEN l_ar_inv_infopro_data(i).subline_num = '0' THEN
                            NULL
                        ELSE l_ar_inv_infopro_data(i).charge_rate
                    END;

                BEGIN
                    SELECT
                        1
                    INTO v_exists
                    FROM
                        dual
                    WHERE
                        EXISTS (
                            SELECT
                                1
                            FROM
                                rsi_otc_ar_charge_codes_not_deferred_tbl lt
                            WHERE
                                lt.lookup_code = l_ar_inv_infopro_data(i).charge_code
                        );

                    v_do_not_defer := true; -- If SELECT succeeds, record exists
                EXCEPTION
                    WHEN no_data_found THEN
                        v_do_not_defer := false; -- If no record is found, set to FALSE
                END;

                v_obligation_date := to_date(l_ar_inv_infopro_data(i).obligation_date, 'YYYYMMDD');
                v_from_date := to_date(l_ar_inv_infopro_data(i).fromdate, 'YYYYMMDD');
                v_to_date := to_date(l_ar_inv_infopro_data(i).todate, 'YYYYMMDD');

			-- To check if FromDate is in a prior period to the obligation date, and not in the same period
			/*IF v_from_date < TRUNC(v_obligation_date, 'MM') THEN
				-- Set FromDate to the first day of the obligation date's month
				v_from_date := TRUNC(v_obligation_date, 'MM');
			END IF;*/

			-- logic for setting the ACCOUNTING_RULE_NAME and RULE_START_DATE/RULE_END_DATE
                IF v_do_not_defer OR (
                    v_obligation_date >= v_from_date
                    AND v_from_date = v_to_date
                ) THEN
                    l_ar_inv_iface(l_ar_inv_iface.last).accounting_rule_name := 'Immediate';
                    l_ar_inv_iface(l_ar_inv_iface.last).rule_start_date := to_char(v_obligation_date, 'YYYY/MM/DD');
                ELSIF (
                    v_obligation_date <= v_from_date
                    AND NOT v_do_not_defer
                    AND v_from_date != v_to_date
                ) THEN
				-- This condition specifically handles the case where the obligation date is before FromDate,
				-- FromDate is not equal to ToDate, and the charge code is not in the do not defer list.
                    l_ar_inv_iface(l_ar_inv_iface.last).accounting_rule_name := 'Daily Rate All Periods';
                    l_ar_inv_iface(l_ar_inv_iface.last).rule_start_date := to_char(v_from_date, 'YYYY/MM/DD');
                    l_ar_inv_iface(l_ar_inv_iface.last).rule_end_date := to_char(v_to_date, 'YYYY/MM/DD');
                ELSIF (
                    v_obligation_date > v_from_date
                    AND NOT v_do_not_defer
                    AND v_from_date != v_to_date
                ) THEN
				-- Handles the case for when obligation date is after FromDate, charge is not in do not defer list,
				-- and FromDate is not equal to ToDate
                    l_ar_inv_iface(l_ar_inv_iface.last).accounting_rule_name := 'Daily Rate All Periods';
                    l_ar_inv_iface(l_ar_inv_iface.last).rule_start_date := to_char(v_from_date, 'YYYY/MM/DD');
                    l_ar_inv_iface(l_ar_inv_iface.last).rule_end_date := to_char(v_to_date, 'YYYY/MM/DD');
                ELSE
				-- Default to Immediate if none of the conditions are met
                    l_ar_inv_iface(l_ar_inv_iface.last).accounting_rule_name := 'Immediate';
                    l_ar_inv_iface(l_ar_inv_iface.last).rule_start_date := to_char(v_from_date, 'YYYY/MM/DD');
                END IF;

			-- Assign batch number directly as it's part of the procedure's input
                l_ar_inv_iface(l_ar_inv_iface.last).batch_num := p_batch_num;
                l_ar_inv_iface(l_ar_inv_iface.last).filename := l_ar_inv_infopro_data(i).filename;
                l_ar_inv_iface(l_ar_inv_iface.last).instance_id := l_ar_inv_infopro_data(i).instance_id;
                l_ar_inv_iface(l_ar_inv_iface.last).status := 'PROCESSED';
                l_previous_trx_grp_ref := l_current_trx_grp_ref;
            END LOOP;

		-- Insert l_AR_INV_IFACE into an actual database table

            BEGIN
                FORALL i IN INDICES OF l_ar_inv_iface SAVE EXCEPTIONS
                    INSERT INTO rsi_otc_ar_inv_infopro_iface_tbl VALUES l_ar_inv_iface ( i );

            EXCEPTION
                WHEN OTHERS THEN
                    l_err_count := SQL%bulk_exceptions.count;
                    FOR i IN 1..l_err_count LOOP
				-- Print out details of each error during bulk insert
                        l_err_msg := 'Error#: '
                                     || i
                                     || '; Array index: '
                                     || SQL%bulk_exceptions(i).error_index
                                     || ': '
                                     || sqlerrm(-SQL%bulk_exceptions(i).error_code);
                    END LOOP;

                    dbms_output.put_line('Error:' || l_err_msg);
            END;

            FORALL i IN l_ar_inv_infopro_data.first..l_ar_inv_infopro_data.last
                UPDATE rsi_otc_ar_invoices_infopro_tbl
                SET
                    status = 'INTERFACED'
                WHERE
                        1 = 1
                    AND seq_num = l_ar_inv_infopro_data(i).seq_num
                    AND batch_num = p_batch_num
                    AND l_ar_inv_infopro_data(i).error_msg IS NULL
                    AND instance_id = p_instance_id; --Redesign

            FORALL i IN l_ar_inv_infopro_data.first..l_ar_inv_infopro_data.last
                UPDATE rsi_otc_ar_invoices_infopro_tbl
                SET
                    status = 'ERROR',
                    error_msg = substr(l_ar_inv_infopro_data(i).error_msg, 1, 4000)
                WHERE
                        1 = 1
                    AND seq_num = l_ar_inv_infopro_data(i).seq_num
                    AND batch_num = p_batch_num
                    AND l_ar_inv_infopro_data(i).error_msg IS NOT NULL
                    AND instance_id = p_instance_id; --Redesign

            COMMIT;
			    -- IMPORTANT: FREE MEMORY
            l_ar_inv_infopro_data.DELETE;
            l_ar_inv_iface.DELETE;
        END LOOP;

        CLOSE c_ar_inv_data;
--Redesign		
        COMMIT;
        EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
        SELECT /*+ PARALLEL(2) */
            COUNT(1)
        INTO v_processed_count
        FROM
            rsi_otc_ar_inv_infopro_iface_tbl
        WHERE
            instance_id = p_instance_id;

        INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
            job_name,
            filename,
            instance_id,
            status,
            error_msg,
            created_date,
            interfaced_record_count
        ) VALUES (
            'RSI_INFOPRO_TRANSFORM_AND_LOAD_DATA'
            || p_batch_num
            || '_'
            || upper(replace(p_instance_id, '-', '_')),
            p_file_name,
            p_instance_id,
            'SUCCESS',
            NULL,
            sysdate,
            v_processed_count
        );
/* 		-- For demonstration purposes, setting p_err_buff to a sample message
        p_err_buff := 'TRANSFORM_AND_LOAD_DATA completed successfully for instance_id: '
                      || p_instance_id
                      || ', batch_num: '
                      || p_batch_num;
        p_ret_code := 0; -- Indicating success */

        COMMIT;
--Redesign

    EXCEPTION
        WHEN OTHERS THEN
--Redesign
/*             p_err_buff := sqlerrm;
            p_ret_code := -1; -- Indicating failure */
            l_errors := sqlerrm;
            dbms_output.put_line('Error:' || l_errors);
            ROLLBACK;
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date,
                interfaced_record_count
            ) VALUES (
                'RSI_INFOPRO_TRANSFORM_AND_LOAD_DATA'
                || p_batch_num
                || '_'
                || upper(replace(p_instance_id, '-', '_')),
                p_file_name,
                p_instance_id,
                'FAILED',
                l_errors,
                sysdate,
                v_processed_count
            );

            COMMIT;
            RAISE;
--Redesign
    END transform_and_load_data;

    PROCEDURE splitvaliddata (
        p_instance_id IN VARCHAR2,
        p_file_name   IN VARCHAR2
    ) IS

        TYPE t_rowid_rec IS RECORD (
            oracle_bill_to_site_num VARCHAR2(100), --Redesign from obligration_id
            count                   NUMBER
        );
        TYPE t_rowid_tbl IS
            TABLE OF t_rowid_rec INDEX BY PLS_INTEGER;
        l_rowid_tbl         t_rowid_tbl;
        CURSOR c_inv_cursor IS
        SELECT
            nvl(a.oracle_bill_to_site_num, 0) AS oracle_bill_to_site_num, --Redesign from obligration_id
            COUNT(*)                          AS count
        FROM
            rsi_otc_ar_invoices_infopro_tbl a
        WHERE
                a.status = 'NEW'
            AND a.instance_id = p_instance_id --Redesign
        GROUP BY
            nvl(a.oracle_bill_to_site_num, 0) --Redesign from obligration_id
        ORDER BY
            nvl(a.oracle_bill_to_site_num, 0); --Redesign from obligration_id

        l_temp_count        NUMBER;
        l_total_invoices    NUMBER;
        l_inv_from          VARCHAR2(100);
        l_inv_to            VARCHAR2(100);
        l_sequence_number   NUMBER := 1;
        c_commit_size       CONSTANT NUMBER := 25000;
        v_errors            CLOB;
        v_transformed_count NUMBER := 0;
    BEGIN
        OPEN c_inv_cursor;
        LOOP
            FETCH c_inv_cursor
            BULK COLLECT INTO l_rowid_tbl;
            EXIT WHEN l_rowid_tbl.count = 0;
            l_temp_count := 0;
            l_total_invoices := l_rowid_tbl.count;
            l_inv_from := l_rowid_tbl(1).oracle_bill_to_site_num;  --Redesign from obligration_id
            FOR l_idx IN 1..l_total_invoices LOOP
                l_temp_count := l_temp_count + l_rowid_tbl(l_idx).count;
                IF l_temp_count >= c_commit_size OR l_idx = l_total_invoices THEN
                    l_inv_to := l_rowid_tbl(l_idx).oracle_bill_to_site_num;  --Redesign from obligration_id
                    UPDATE rsi_otc_ar_invoices_infopro_tbl
                    SET
                        batch_num = l_sequence_number,
                        error_msg = NULL
                    WHERE
                        nvl(oracle_bill_to_site_num, 0) BETWEEN l_inv_from AND l_inv_to  --Redesign from obligration_id
                        AND instance_id = p_instance_id;  --Redesign

                    COMMIT;
                    l_sequence_number := l_sequence_number + 1;
                    IF l_idx < l_total_invoices THEN
                        l_inv_from := l_rowid_tbl(l_idx + 1).oracle_bill_to_site_num;   --Redesign from obligration_id
                        l_temp_count := 0;
                    END IF;

                END IF;

            END LOOP;

        END LOOP;

        CLOSE c_inv_cursor;

		-- Update instance details status
        UPDATE rsi_otc_ar_invoices_infopro_tbl
        SET
            status = 'TRANSFORMED'
        WHERE
                instance_id = p_instance_id
            AND batch_num IS NOT NULL;

        COMMIT;
--Redesign
        EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
        SELECT /*+ PARALLEL(4) */
            COUNT(1)
        INTO v_transformed_count
        FROM
            rsi_otc_ar_invoices_infopro_tbl
        WHERE
                instance_id = p_instance_id
            AND status = 'TRANSFORMED';

        INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
            job_name,
            filename,
            instance_id,
            status,
            error_msg,
            created_date,
            validated_record_count
        ) VALUES (
            'RSI_INFOPRO_SPLIT_DATA_'
            || upper(replace(p_instance_id, '-', '_')),
            p_file_name,
            p_instance_id,
            'SUCCESS',
            NULL,
            sysdate,
            v_transformed_count
        );

        COMMIT;

		-- For demonstration, setting output parameters
/*         p_err_buff := 'SPLITVALIDDATA completed successfully for instance_id: ' || p_instance_id;
        p_ret_code := 0; -- Indicating success */
 --Redesign
    EXCEPTION
        WHEN OTHERS THEN
 --Redesign
/*             p_err_buff := sqlerrm;
            p_ret_code := -1; -- Indicating failure */
            v_errors := sqlerrm;
            ROLLBACK;
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date,
                validated_record_count
            ) VALUES (
                'RSI_INFOPRO_SPLIT_DATA_'
                || upper(replace(p_instance_id, '-', '_')),
                p_file_name,
                p_instance_id,
                'FAILED',
                v_errors,
                sysdate,
                v_transformed_count
            );

            COMMIT;
            RAISE;

 --Redesign
    END splitvaliddata;

	-- Purge data from Data Table and Interface Table
    PROCEDURE purge_ar_data_iface (
        p_instance_id IN VARCHAR2,
        p_file_name   IN VARCHAR2
    ) IS
        v_errors CLOB;
    BEGIN
		-- Purge records which are processed to Archive table

        COMMIT;
        EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
        INSERT /*+ APPEND PARALLEL(4) */ INTO rsi_otc_ar_invoices_infopro_arch_tbl
            SELECT /*+ PARALLEL(4) */
                *
            FROM
                rsi_otc_ar_invoices_infopro_tbl
            WHERE
                    status = 'INTERFACED'
                AND instance_id = p_instance_id;

        INSERT /*+ APPEND PARALLEL(4) */ INTO rsi_otc_ar_inv_infopro_iface_arch_tbl
            SELECT /*+ PARALLEL(4) */
                *
            FROM
                rsi_otc_ar_inv_infopro_iface_tbl
            WHERE
                    status = 'PROCESSED'
                AND instance_id = p_instance_id;

/*         EXECUTE IMMEDIATE 'TRUNCATE TABLE RSI_OTC_AR_INVOICES_INFOPRO_TBL';
        EXECUTE IMMEDIATE 'TRUNCATE TABLE RSI_OTC_AR_INV_INFOPRO_IFACE_TBL';
        EXECUTE IMMEDIATE 'TRUNCATE TABLE RSI_OTC_AR_INV_INFOPRO_FBDI_TBL'; */
        DELETE FROM rsi_otc_ar_invoices_infopro_tbl
        WHERE
            instance_id = p_instance_id;

		DELETE FROM rsi_otc_ar_invoices_infopro_err_tbl
        WHERE
            instance_id = p_instance_id;

        DELETE FROM rsi_otc_ar_inv_infopro_iface_tbl
        WHERE
            instance_id = p_instance_id;

        DELETE FROM rsi_otc_ar_inv_infopro_fbdi_tbl
        WHERE
            instance_id = p_instance_id;

        COMMIT;
	 --Redesign
        INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
            job_name,
            filename,
            instance_id,
            status,
            error_msg,
            created_date
        ) VALUES (
            'RSI_INFOPRO_PURGE_DATA_'
            || upper(replace(p_instance_id, '-', '_')),
            p_file_name,
            p_instance_id,
            'SUCCESS',
            NULL,
            sysdate
        );

        COMMIT;
    EXCEPTION
        WHEN OTHERS THEN
 --Redesign
/*             p_err_buff := sqlerrm;
            p_ret_code := -1; -- Indicating failure */

            v_errors := sqlerrm;
            ROLLBACK;
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date
            ) VALUES (
                'RSI_INFOPRO_PURGE_DATA_'
                || upper(replace(p_instance_id, '-', '_')),
                p_file_name,
                p_instance_id,
                'FAILED',
                v_errors,
                sysdate
            );

            COMMIT;
            RAISE;

 --Redesign
    END purge_ar_data_iface;

-- Copy exported data 
    PROCEDURE copy_export_data_fbdi (
        p_instance_id IN VARCHAR2,
        p_file_name   IN VARCHAR2
    ) IS
        v_errors     CLOB;
        v_fbdi_count NUMBER := 0;
    BEGIN
		-- Insert records to FBDI table

        INSERT /*+ APPEND */ INTO rsi_otc_ar_inv_infopro_fbdi_tbl (
            org_id,
            batch_source_name,
            cust_trx_type_name,
            term_name,
            trx_date,
            gl_date,
            trx_number,
            orig_system_bill_customer_ref,
            orig_system_bill_address_ref,
            orig_system_bill_contact_ref,
            orig_sys_ship_party_ref,
            orig_sys_ship_party_site_ref,
            orig_sys_ship_pty_contact_ref,
            orig_system_ship_customer_ref,
            orig_system_ship_address_ref,
            orig_system_ship_contact_ref,
            orig_sys_sold_party_ref,
            orig_system_sold_customer_ref,
            bill_customer_account_number,
            bill_customer_site_number,
            bill_contact_party_number,
            ship_customer_account_number,
            ship_customer_site_number,
            ship_contact_party_number,
            sold_customer_account_number,
            line_type,
            description,
            currency_code,
            conversion_type,
            conversion_date,
            conversion_rate,
            amount,
            quantity,
            quantity_ordered,
            unit_selling_price,
            unit_standard_price,
            interface_line_context,
            interface_line_attribute1,
            interface_line_attribute2,
            interface_line_attribute3,
            interface_line_attribute4,
            interface_line_attribute5,
            interface_line_attribute6,
            interface_line_attribute7,
            interface_line_attribute8,
            interface_line_attribute9,
            interface_line_attribute10,
            interface_line_attribute11,
            interface_line_attribute12,
            interface_line_attribute13,
            interface_line_attribute14,
            interface_line_attribute15,
            primary_salesrep_number,
            tax_code,
            legal_entity_identifier,
            acctd_amount,
            sales_order,
            sales_order_date,
            ship_date_actual,
            warehouse_code,
            uom_code,
            uom_name,
            invoicing_rule_name,
            accounting_rule_name,
            accounting_rule_duration,
            rule_start_date,
            rule_end_date,
            reason_code_meaning,
            last_period_to_credit,
            trx_business_category,
            product_fisc_classification,
            product_category,
            product_type,
            line_intended_use,
            assessable_value,
            document_sub_type,
            default_taxation_country,
            user_defined_fisc_class,
            tax_invoice_number,
            tax_invoice_date,
            tax_regime_code,
            tax,
            tax_status_code,
            tax_rate_code,
            tax_jurisdiction_code,
            first_pty_reg_num,
            third_pty_reg_num,
            final_discharge_location_code,
            taxable_amount,
            taxable_flag,
            tax_exempt_flag,
            tax_exempt_reason_code,
            tax_exempt_reason_code_meaning,
            tax_exempt_number,
            amount_includes_tax_flag,
            tax_precedence,
            credit_method_for_acct_rule,
            credit_method_for_installments,
            reason_code,
            tax_rate,
            fob_point,
            ship_via,
            waybill_number,
            sales_order_line,
            sales_order_source,
            sales_order_revision,
            purchase_order,
            purchase_order_revision,
            purchase_order_date,
            agreement_name,
            memo_line_name,
            document_number,
            orig_system_batch_name,
            link_to_line_context,
            link_to_line_attribute1,
            link_to_line_attribute2,
            link_to_line_attribute3,
            link_to_line_attribute4,
            link_to_line_attribute5,
            link_to_line_attribute6,
            link_to_line_attribute7,
            link_to_line_attribute8,
            link_to_line_attribute9,
            link_to_line_attribute10,
            link_to_line_attribute11,
            link_to_line_attribute12,
            link_to_line_attribute13,
            link_to_line_attribute14,
            link_to_line_attribute15,
            reference_line_context,
            reference_line_attribute1,
            reference_line_attribute2,
            reference_line_attribute3,
            reference_line_attribute4,
            reference_line_attribute5,
            reference_line_attribute6,
            reference_line_attribute7,
            reference_line_attribute8,
            reference_line_attribute9,
            reference_line_attribute10,
            reference_line_attribute11,
            reference_line_attribute12,
            reference_line_attribute13,
            reference_line_attribute14,
            reference_line_attribute15,
            link_to_parentline_context,
            link_to_parentline_attribute1,
            link_to_parentline_attribute2,
            link_to_parentline_attribute3,
            link_to_parentline_attribute4,
            link_to_parentline_attribute5,
            link_to_parentline_attribute6,
            link_to_parentline_attribute7,
            link_to_parentline_attribute8,
            link_to_parentline_attribute9,
            link_to_parentline_attribute10,
            link_to_parentline_attribute11,
            link_to_parentline_attribute12,
            link_to_parentline_attribute13,
            link_to_parentline_attribute14,
            link_to_parentline_attribute15,
            receipt_method_name,
            printing_option,
            related_batch_source_name,
            related_trx_number,
            egp_system_items_seg1,
            egp_system_items_seg2,
            egp_system_items_seg3,
            egp_system_items_seg4,
            egp_system_items_seg5,
            egp_system_items_seg6,
            egp_system_items_seg7,
            egp_system_items_seg8,
            egp_system_items_seg9,
            egp_system_items_seg10,
            egp_system_items_seg11,
            egp_system_items_seg12,
            egp_system_items_seg13,
            egp_system_items_seg14,
            egp_system_items_seg15,
            egp_system_items_seg16,
            egp_system_items_seg17,
            egp_system_items_seg18,
            egp_system_items_seg19,
            egp_system_items_seg20,
            customer_bank_account_name,
            reset_trx_date_flag,
            payment_server_order_num,
            last_trx_debit_auth_flag,
            approval_code,
            address_verification_code,
            translated_description,
            cons_billing_number,
            promised_commitment_amount,
            payment_set_id,
            original_gl_date,
            invoiced_line_acctg_level,
            override_auto_accounting_flag,
            historical_flag,
            deferral_exclusion_flag,
            payment_attributes,
            billing_date,
            attribute_category,
            attribute1,
            attribute2,
            attribute3,
            attribute4,
            attribute5,
            attribute6,
            attribute7,
            attribute8,
            attribute9,
            attribute10,
            attribute11,
            attribute12,
            attribute13,
            attribute14,
            attribute15,
            header_attribute_category,
            header_attribute1,
            header_attribute2,
            header_attribute3,
            header_attribute4,
            header_attribute5,
            header_attribute6,
            header_attribute7,
            header_attribute8,
            header_attribute9,
            header_attribute10,
            header_attribute11,
            header_attribute12,
            header_attribute13,
            header_attribute14,
            header_attribute15,
            header_gdf_attr_category,
            header_gdf_attribute1,
            header_gdf_attribute2,
            header_gdf_attribute3,
            header_gdf_attribute4,
            header_gdf_attribute5,
            header_gdf_attribute6,
            header_gdf_attribute7,
            header_gdf_attribute8,
            header_gdf_attribute9,
            header_gdf_attribute10,
            header_gdf_attribute11,
            header_gdf_attribute12,
            header_gdf_attribute13,
            header_gdf_attribute14,
            header_gdf_attribute15,
            header_gdf_attribute16,
            header_gdf_attribute17,
            header_gdf_attribute18,
            header_gdf_attribute19,
            header_gdf_attribute20,
            header_gdf_attribute21,
            header_gdf_attribute22,
            header_gdf_attribute23,
            header_gdf_attribute24,
            header_gdf_attribute25,
            header_gdf_attribute26,
            header_gdf_attribute27,
            header_gdf_attribute28,
            header_gdf_attribute29,
            header_gdf_attribute30,
            line_gdf_attr_category,
            line_gdf_attribute1,
            line_gdf_attribute2,
            line_gdf_attribute3,
            line_gdf_attribute4,
            line_gdf_attribute5,
            line_gdf_attribute6,
            line_gdf_attribute7,
            line_gdf_attribute8,
            line_gdf_attribute9,
            line_gdf_attribute10,
            line_gdf_attribute11,
            line_gdf_attribute12,
            line_gdf_attribute13,
            line_gdf_attribute14,
            line_gdf_attribute15,
            line_gdf_attribute16,
            line_gdf_attribute17,
            line_gdf_attribute18,
            line_gdf_attribute19,
            line_gdf_attribute20,
            bu_name,
            comments,
            internal_notes,
            cc_token_number,
            cc_expiration_date,
            cc_first_name,
            cc_last_name,
            cc_issuer_code,
            cc_masked_number,
            cc_auth_request_id,
            cc_voice_auth_code,
            header_gdf_attribute_number1,
            header_gdf_attribute_number2,
            header_gdf_attribute_number3,
            header_gdf_attribute_number4,
            header_gdf_attribute_number5,
            header_gdf_attribute_number6,
            header_gdf_attribute_number7,
            header_gdf_attribute_number8,
            header_gdf_attribute_number9,
            header_gdf_attribute_number10,
            header_gdf_attribute_number11,
            header_gdf_attribute_number12,
            header_gdf_attribute_date1,
            header_gdf_attribute_date2,
            header_gdf_attribute_date3,
            header_gdf_attribute_date4,
            header_gdf_attribute_date5,
            line_gdf_attribute_number1,
            line_gdf_attribute_number2,
            line_gdf_attribute_number3,
            line_gdf_attribute_number4,
            line_gdf_attribute_number5,
            line_gdf_attribute_date1,
            line_gdf_attribute_date2,
            line_gdf_attribute_date3,
            line_gdf_attribute_date4,
            line_gdf_attribute_date5,
            freight_charge,
            insurance_charge,
            packing_charge,
            miscellaneous_charge,
            commercial_discount,
            enf_seq_date_correlation_code,
            payment_trxn_extension_id,
            interface_status,
            attribute_number1,
            attribute_number2,
            attribute_number3,
            attribute_number4,
            attribute_number5,
            attribute_date1,
            attribute_date2,
            attribute_date3,
            attribute_date4,
            attribute_date5,
            header_attribute_number1,
            header_attribute_number2,
            header_attribute_number3,
            header_attribute_number4,
            header_attribute_number5,
            header_attribute_date1,
            header_attribute_date2,
            header_attribute_date3,
            header_attribute_date4,
            header_attribute_date5,
            additional_line_context,
            additional_line_attribute1,
            additional_line_attribute2,
            additional_line_attribute3,
            additional_line_attribute4,
            additional_line_attribute5,
            additional_line_attribute6,
            additional_line_attribute7,
            additional_line_attribute8,
            additional_line_attribute9,
            additional_line_attribute10,
            additional_line_attribute11,
            additional_line_attribute12,
            additional_line_attribute13,
            additional_line_attribute14,
            additional_line_attribute15,
            instance_id,
            filename,
            batch_num
        )
            SELECT
                org_id,
                batch_source_name,
                cust_trx_type_name,
                term_name,
                trx_date,
                gl_date,
                trx_number,
                orig_system_bill_customer_ref,
                orig_system_bill_address_ref,
                orig_system_bill_contact_ref,
                orig_sys_ship_party_ref,
                orig_sys_ship_party_site_ref,
                orig_sys_ship_pty_contact_ref,
                orig_system_ship_customer_ref,
                orig_system_ship_address_ref,
                orig_system_ship_contact_ref,
                orig_sys_sold_party_ref,
                orig_system_sold_customer_ref,
                bill_customer_account_number,
                bill_customer_site_number,
                bill_contact_party_number,
                ship_customer_account_number,
                ship_customer_site_number,
                ship_contact_party_number,
                sold_customer_account_number,
                line_type,
                '"'
                || replace(description, '"', '""')
                || '"',
                currency_code,
                conversion_type,
                conversion_date,
                conversion_rate,
                amount,
                quantity,
                quantity_ordered,
                unit_selling_price,
                unit_standard_price,
                interface_line_context,
                '"'
                || replace(interface_line_attribute1, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute2, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute3, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute4, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute5, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute6, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute7, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute8, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute9, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute10, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute11, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute12, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute13, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute14, '"', '""')
                || '"',
                '"'
                || replace(interface_line_attribute15, '"', '""')
                || '"',
                primary_salesrep_number,
                tax_code,
                legal_entity_identifier,
                acctd_amount,
                sales_order,
                sales_order_date,
                ship_date_actual,
                warehouse_code,
                uom_code,
                uom_name,
                invoicing_rule_name,
                accounting_rule_name,
                accounting_rule_duration,
                rule_start_date,
                rule_end_date,
                reason_code_meaning,
                last_period_to_credit,
                trx_business_category,
                product_fisc_classification,
                product_category,
                product_type,
                line_intended_use,
                assessable_value,
                document_sub_type,
                default_taxation_country,
                user_defined_fisc_class,
                tax_invoice_number,
                tax_invoice_date,
                tax_regime_code,
                tax,
                tax_status_code,
                tax_rate_code,
                tax_jurisdiction_code,
                first_pty_reg_num,
                third_pty_reg_num,
                final_discharge_location_code,
                taxable_amount,
                taxable_flag,
                tax_exempt_flag,
                tax_exempt_reason_code,
                tax_exempt_reason_code_meaning,
                tax_exempt_number,
                amount_includes_tax_flag,
                tax_precedence,
                credit_method_for_acct_rule,
                credit_method_for_installments,
                reason_code,
                tax_rate,
                fob_point,
                ship_via,
                waybill_number,
                sales_order_line,
                sales_order_source,
                sales_order_revision,
                '"'
                || replace(purchase_order, '"', '""')
                || '"',
                purchase_order_revision,
                purchase_order_date,
                agreement_name,
                memo_line_name,
                document_number,
                orig_system_batch_name,
                link_to_line_context,
                '"'
                || replace(link_to_line_attribute1, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute2, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute3, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute4, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute5, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute6, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute7, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute8, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute9, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute10, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute11, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute12, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute13, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute14, '"', '""')
                || '"',
                '"'
                || replace(link_to_line_attribute15, '"', '""')
                || '"',
                reference_line_context,
                reference_line_attribute1,
                reference_line_attribute2,
                reference_line_attribute3,
                reference_line_attribute4,
                reference_line_attribute5,
                reference_line_attribute6,
                reference_line_attribute7,
                reference_line_attribute8,
                reference_line_attribute9,
                reference_line_attribute10,
                reference_line_attribute11,
                reference_line_attribute12,
                reference_line_attribute13,
                reference_line_attribute14,
                reference_line_attribute15,
                link_to_parentline_context,
                link_to_parentline_attribute1,
                link_to_parentline_attribute2,
                link_to_parentline_attribute3,
                link_to_parentline_attribute4,
                link_to_parentline_attribute5,
                link_to_parentline_attribute6,
                link_to_parentline_attribute7,
                link_to_parentline_attribute8,
                link_to_parentline_attribute9,
                link_to_parentline_attribute10,
                link_to_parentline_attribute11,
                link_to_parentline_attribute12,
                link_to_parentline_attribute13,
                link_to_parentline_attribute14,
                link_to_parentline_attribute15,
                receipt_method_name,
                printing_option,
                related_batch_source_name,
                related_trx_number,
                egp_system_items_seg1,
                egp_system_items_seg2,
                egp_system_items_seg3,
                egp_system_items_seg4,
                egp_system_items_seg5,
                egp_system_items_seg6,
                egp_system_items_seg7,
                egp_system_items_seg8,
                egp_system_items_seg9,
                egp_system_items_seg10,
                egp_system_items_seg11,
                egp_system_items_seg12,
                egp_system_items_seg13,
                egp_system_items_seg14,
                egp_system_items_seg15,
                egp_system_items_seg16,
                egp_system_items_seg17,
                egp_system_items_seg18,
                egp_system_items_seg19,
                egp_system_items_seg20,
                customer_bank_account_name,
                reset_trx_date_flag,
                payment_server_order_num,
                last_trx_debit_auth_flag,
                approval_code,
                address_verification_code,
                translated_description,
                cons_billing_number,
                promised_commitment_amount,
                payment_set_id,
                original_gl_date,
                invoiced_line_acctg_level,
                override_auto_accounting_flag,
                historical_flag,
                deferral_exclusion_flag,
                payment_attributes,
                billing_date,
                attribute_category,
                '"'
                || replace(attribute1, '"', '""')
                || '"',
                '"'
                || replace(attribute2, '"', '""')
                || '"',
                '"'
                || replace(attribute3, '"', '""')
                || '"',
                '"'
                || replace(attribute4, '"', '""')
                || '"',
                '"'
                || replace(attribute5, '"', '""')
                || '"',
                '"'
                || replace(attribute6, '"', '""')
                || '"',
                '"'
                || replace(attribute7, '"', '""')
                || '"',
                '"'
                || replace(attribute8, '"', '""')
                || '"',
                '"'
                || replace(attribute9, '"', '""')
                || '"',
                '"'
                || replace(attribute10, '"', '""')
                || '"',
                '"'
                || replace(attribute11, '"', '""')
                || '"',
                '"'
                || replace(attribute12, '"', '""')
                || '"',
                '"'
                || replace(attribute13, '"', '""')
                || '"',
                '"'
                || replace(attribute14, '"', '""')
                || '"',
                '"'
                || replace(attribute15, '"', '""')
                || '"',
                header_attribute_category,
                header_attribute1,
                header_attribute2,
                header_attribute3,
                header_attribute4,
                header_attribute5,
                header_attribute6,
                header_attribute7,
                header_attribute8,
                header_attribute9,
                header_attribute10,
                header_attribute11,
                header_attribute12,
                header_attribute13,
                header_attribute14,
                header_attribute15,
                header_gdf_attr_category,
                header_gdf_attribute1,
                header_gdf_attribute2,
                header_gdf_attribute3,
                header_gdf_attribute4,
                header_gdf_attribute5,
                header_gdf_attribute6,
                header_gdf_attribute7,
                header_gdf_attribute8,
                header_gdf_attribute9,
                header_gdf_attribute10,
                header_gdf_attribute11,
                header_gdf_attribute12,
                header_gdf_attribute13,
                header_gdf_attribute14,
                header_gdf_attribute15,
                header_gdf_attribute16,
                header_gdf_attribute17,
                header_gdf_attribute18,
                header_gdf_attribute19,
                header_gdf_attribute20,
                header_gdf_attribute21,
                header_gdf_attribute22,
                header_gdf_attribute23,
                header_gdf_attribute24,
                header_gdf_attribute25,
                header_gdf_attribute26,
                header_gdf_attribute27,
                header_gdf_attribute28,
                header_gdf_attribute29,
                header_gdf_attribute30,
                line_gdf_attr_category,
                line_gdf_attribute1,
                line_gdf_attribute2,
                line_gdf_attribute3,
                line_gdf_attribute4,
                line_gdf_attribute5,
                line_gdf_attribute6,
                line_gdf_attribute7,
                line_gdf_attribute8,
                line_gdf_attribute9,
                line_gdf_attribute10,
                line_gdf_attribute11,
                line_gdf_attribute12,
                line_gdf_attribute13,
                line_gdf_attribute14,
                line_gdf_attribute15,
                line_gdf_attribute16,
                line_gdf_attribute17,
                line_gdf_attribute18,
                line_gdf_attribute19,
                line_gdf_attribute20,
                bu_name,
                comments,
                internal_notes,
                cc_token_number,
                cc_expiration_date,
                cc_first_name,
                cc_last_name,
                cc_issuer_code,
                cc_masked_number,
                cc_auth_request_id,
                cc_voice_auth_code,
                header_gdf_attribute_number1,
                header_gdf_attribute_number2,
                header_gdf_attribute_number3,
                header_gdf_attribute_number4,
                header_gdf_attribute_number5,
                header_gdf_attribute_number6,
                header_gdf_attribute_number7,
                header_gdf_attribute_number8,
                header_gdf_attribute_number9,
                header_gdf_attribute_number10,
                header_gdf_attribute_number11,
                header_gdf_attribute_number12,
                header_gdf_attribute_date1,
                header_gdf_attribute_date2,
                header_gdf_attribute_date3,
                header_gdf_attribute_date4,
                header_gdf_attribute_date5,
                line_gdf_attribute_number1,
                line_gdf_attribute_number2,
                line_gdf_attribute_number3,
                line_gdf_attribute_number4,
                line_gdf_attribute_number5,
                line_gdf_attribute_date1,
                line_gdf_attribute_date2,
                line_gdf_attribute_date3,
                line_gdf_attribute_date4,
                line_gdf_attribute_date5,
                freight_charge,
                insurance_charge,
                packing_charge,
                miscellaneous_charge,
                commercial_discount,
                enf_seq_date_correlation_code,
                payment_trxn_extension_id,
                interface_status,
                attribute_number1,
                attribute_number2,
                attribute_number3,
                attribute_number4,
                attribute_number5,
                attribute_date1,
                attribute_date2,
                attribute_date3,
                attribute_date4,
                attribute_date5,
                header_attribute_number1,
                header_attribute_number2,
                header_attribute_number3,
                header_attribute_number4,
                header_attribute_number5,
                header_attribute_date1,
                header_attribute_date2,
                header_attribute_date3,
                header_attribute_date4,
                header_attribute_date5,
                additional_line_context,
                additional_line_attribute1,
                additional_line_attribute2,
                additional_line_attribute3,
                additional_line_attribute4,
                additional_line_attribute5,
                additional_line_attribute6,
                additional_line_attribute7,
                additional_line_attribute8,
                additional_line_attribute9,
                additional_line_attribute10,
                additional_line_attribute11,
                additional_line_attribute12,
                additional_line_attribute13,
                additional_line_attribute14,
                additional_line_attribute15,
                instance_id,
                filename,
                batch_num
            FROM
                rsi_otc_ar_inv_infopro_iface_tbl
            WHERE
                instance_id = p_instance_id;

        COMMIT;
--Redesign
        EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
        SELECT /*+ PARALLEL(4) */
            COUNT(1)
        INTO v_fbdi_count
        FROM
            rsi_otc_ar_inv_infopro_fbdi_tbl
        WHERE
            instance_id = p_instance_id;

        INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
            job_name,
            filename,
            instance_id,
            status,
            error_msg,
            created_date,
            fbdi_record_count
        ) VALUES (
            'RSI_INFOPRO_COPY_EXPORT_DATA_'
            || upper(replace(p_instance_id, '-', '_')),
            p_file_name,
            p_instance_id,
            'SUCCESS',
            NULL,
            sysdate,
            v_fbdi_count
        );
--Redesign
        COMMIT;
    EXCEPTION
        WHEN OTHERS THEN
--Redesign
/*             p_err_buff := sqlerrm;
            p_ret_code := -1; -- Indicating failure */
            v_errors := sqlerrm;
            ROLLBACK;
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date,
                fbdi_record_count
            ) VALUES (
                'RSI_INFOPRO_COPY_EXPORT_DATA_'
                || upper(replace(p_instance_id, '-', '_')),
                p_file_name,
                p_instance_id,
                'FAILED',
                v_errors,
                sysdate,
                v_fbdi_count
            );

            COMMIT;
--Redesign
            RAISE;
    END copy_export_data_fbdi;
--Redesign
    PROCEDURE schedule_infopro_prc (
        p_procedure_name  IN VARCHAR2,
        p_job_id          IN VARCHAR2,
        p_credential_name IN VARCHAR2,
        p_os_url          IN VARCHAR2,
        p_namespace_name  IN VARCHAR2,
        p_bucket_name     IN VARCHAR2,
        p_file_name       IN VARCHAR2,
        p_instance_id     IN VARCHAR2,
        p_batch_num       IN VARCHAR2,
        p_from_batch_num  IN VARCHAR2,
        p_to_batch_num    IN VARCHAR2,
        p_status          OUT VARCHAR2,
        p_error_message   OUT VARCHAR2,
        p_job_name        OUT VARCHAR2
    ) IS
        l_job_action VARCHAR2(20000);
        lv_job_name  VARCHAR2(500);
    BEGIN
        IF p_procedure_name = 'INFOPRO_COPY_DATA' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.INFOPRO_COPY_DATA(p_file_uri => '''
                            || trim(p_os_url)
                            || trim(p_namespace_name)
                            || '/b/'
                            || trim(p_bucket_name)
                            || '/o/'
                            || trim(p_file_name)
                            || ''',p_credential => '''
                            || p_credential_name
                            || ''',
                        p_file_name => '''
                            || p_file_name
                            || ''', 
                         p_instance_id => '''
                            || p_instance_id
                            || '''); 
						 END;';

            lv_job_name := 'RSI_INFOPRO_LOAD_DATA_' || p_job_id;
        ELSIF p_procedure_name = 'SPLITVALIDDATA' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.splitvaliddata( 
						p_instance_id => '''
                            || p_instance_id
                            || ''',p_file_name => '''
                            || p_file_name
                            || '''); 
						 END;';
            lv_job_name := 'RSI_INFOPRO_SPLIT_DATA_' || p_job_id;
        ELSIF p_procedure_name = 'INFOPRO_INV_LINE_VALIDATION' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.infopro_inv_line_validation( 
						p_instance_id => '''
                            || p_instance_id
                            || ''',p_batch_num => '''
                            || p_batch_num
                            || ''',p_file_name => '''
                            || p_file_name
                            || '''); 
						 END;';

            lv_job_name := 'RSI_INFOPRO_VALIDATE_DATA'
                           || p_batch_num
                           || '_'
                           || p_job_id;
        ELSIF p_procedure_name = 'TRANSFORM_AND_LOAD_DATA' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.transform_and_load_data( 
						p_instance_id => '''
                            || p_instance_id
                            || ''',p_batch_num => '''
                            || p_batch_num
                            || ''',p_file_name => '''
                            || p_file_name
                            || '''); 
						 END;';

            lv_job_name := 'RSI_INFOPRO_TRANSFORM_AND_LOAD_DATA'
                           || p_batch_num
                           || '_'
                           || p_job_id;
        ELSIF p_procedure_name = 'COPY_EXPORT_DATA_FBDI' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.copy_export_data_fbdi( 
						p_instance_id => '''
                            || p_instance_id
                            || ''',p_file_name => '''
                            || p_file_name
                            || '''); 
						 END;';
            lv_job_name := 'RSI_INFOPRO_COPY_EXPORT_DATA_' || p_job_id;
        ELSIF p_procedure_name = 'INFOPRO_EXPORT_DATA' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.infopro_export_data(
                        p_credential_name => '''
                            || trim(p_credential_name)
                            || ''', 
                        p_file_uri_list => '''
                            || trim(p_os_url)
                            || trim(p_namespace_name)
                            || '/b/'
                            || trim(p_bucket_name)
                            || '/o/'
                            || trim(p_file_name)
                            || ''', 
						 p_file_name => '''
                            || p_file_name
                            || ''',
							p_instance_id => '''
                            || p_instance_id
                            || ''',
							p_from_batch_num => '''
                            || p_from_batch_num
                            || ''',
							p_to_batch_num => '''
                            || p_to_batch_num
                            || ''');
						 END;';

            lv_job_name := 'RSI_INFOPRO_INFOPRO_EXPORT_DATA'
                           || p_from_batch_num
                           || '_'
                           || p_to_batch_num
                           || p_job_id;
        ELSIF p_procedure_name = 'INFOPRO_INV_LINE_REPROCESS_VALIDATION' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.infopro_inv_line_reprocess_validation( 
						p_instance_id => '''
                            || p_instance_id
                            || ''',p_filename => '''
                            || p_file_name
                            || ''',p_insert => ''N''); 
						 END;';
            lv_job_name := 'RSI_INFOPRO_REPROCESS_DATA_' || p_job_id;
        ELSIF p_procedure_name = 'INFOPRO_INV_LINE_REPROCESS_INSERT' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.infopro_inv_line_reprocess_validation( 
						p_instance_id => '''
                            || p_instance_id
                            || ''',p_filename => '''
                            || p_file_name
                            || ''',p_insert => ''Y''); 
						 END;';
            lv_job_name := 'RSI_INFOPRO_REPROCESS_DATA_' || p_job_id;
        ELSIF p_procedure_name = 'PURGE_AR_DATA_IFACE' THEN
            l_job_action := 'BEGIN
                         rsi_otc_ar_inv_transform_and_load.purge_ar_data_iface( 
						p_instance_id => '''
                            || p_instance_id
                            || ''',p_file_name => '''
                            || p_file_name
                            || '''); 
						 END;';
            lv_job_name := 'RSI_INFOPRO_PURGE_DATA_' || p_job_id;
        END IF;

        dbms_scheduler.create_job(job_name => lv_job_name, job_type => 'PLSQL_BLOCK', job_action => l_job_action, start_date => systimestamp,
        auto_drop => true,
                                 enabled => true);

       --for debugging
		--dbms_output.put_line(l_job_action);
        p_status := 'SUBMITTED';
        p_error_message := NULL;
        p_job_name := lv_job_name;
    EXCEPTION
        WHEN OTHERS THEN
            p_status := 'ERROR';
            p_error_message := sqlerrm;
            p_job_name := NULL;
    END schedule_infopro_prc;

    PROCEDURE infopro_copy_data (
        p_file_uri    IN VARCHAR2,
        p_credential  IN VARCHAR2,
        p_file_name   IN VARCHAR2,
        p_instance_id IN VARCHAR2
    ) IS
        v_errors         CLOB;
        v_total_count    NUMBER := 0;
        v_trailer_record NUMBER := 0;
    BEGIN

    -- Load data into GTT RSI_OTC_AR_INVOICES_INFOPRO_STG_TBL

        dbms_cloud.copy_data(table_name => 'RSI_OTC_AR_INVOICES_INFOPRO_STG_TBL', credential_name => p_credential, file_uri_list => p_file_uri,
        format =>
                                                                                                                                 JSON_OBJECT(
                                                                                                                                     'ignoremissingcolumns'
                                                                                                                                     VALUE
                                                                                                                                     'true',
                                                                                                                                     'blankasnull'
                                                                                                                                     VALUE
                                                                                                                                     'true',
                                                                                                                                     'removequotes'
                                                                                                                                     VALUE
                                                                                                                                     'true',
                                                                                                                                     'delimiter'
                                                                                                                                     VALUE
                                                                                                                                     '|'
                                                                                                                                 )
        );



   -- Insert Into Main table
        INSERT INTO rsi_otc_ar_invoices_infopro_tbl (
            line_num,
            subline_num,
            invoice_num,
            obligation_date,
            oracle_bill_to_acct_num,
            oracle_bill_to_site_num,
            oracle_ship_to_acct_num,
            oracle_ship_to_site_num,
            container_grp,
            contract_num,
            contract_group,
            payment_terms,
            invoice_date,
            fromdate,
            todate,
            recurring_chg_freq,
            charge_code,
            charge_code_desc,
            charge_amount,
            original_charge,
            container_type,
            container_size,
            compactor,
            container_description,
            special_handling_code,
            disposal_tkt_num,
            disposal_tkt_seq,
            igrevd,
            landfill_code,
            landfill_price_code,
            uom,
            po_num,
            acct_type,
            print_note,
            charge_note,
            receipt_num,
            oracle_division,
            oracle_lob,
            oracle_local,
            schedule,
            quantity,
            charge_rate,
            site_po_num,
            source_code,
            infopro_obligation_id,
            tax_line_identifier,
            landfill_price_code_desc,
            business_unit,
            currency,
            quantity_on_order,
            bill_code,
            consolidation_flag,
            consolidation_desc,
            infopro_site_name,
            service_site_address,
            service_site_city,
            service_site_state,
            service_site_zip,
            infopro_site_number,
            infopro_company,
            infopro_account,
            filename,
            instance_id,
            status
        )
            SELECT
                line_num,
                subline_num,
                invoice_num,
                obligation_date,
                oracle_bill_to_acct_num,
                oracle_bill_to_site_num,
                oracle_ship_to_acct_num,
                oracle_ship_to_site_num,
                container_grp,
                contract_num,
                contract_group,
                payment_terms,
                invoice_date,
                fromdate,
                todate,
                recurring_chg_freq,
                charge_code,
                charge_code_desc,
                charge_amount,
                original_charge,
                container_type,
                container_size,
                compactor,
                container_description,
                special_handling_code,
                disposal_tkt_num,
                disposal_tkt_seq,
                igrevd,
                landfill_code,
                landfill_price_code,
                uom,
                po_num,
                acct_type,
                print_note,
                charge_note,
                receipt_num,
                oracle_division,
                oracle_lob,
                oracle_local,
                schedule,
                quantity,
                charge_rate,
                site_po_num,
                source_code,
                infopro_obligation_id,
                tax_line_identifier,
                landfill_price_code_desc,
                business_unit,
                currency,
                quantity_on_order,
                bill_code,
                consolidation_flag,
                consolidation_desc,
                infopro_site_name,
                service_site_address,
                service_site_city,
                service_site_state,
                service_site_zip,
                infopro_site_number,
                infopro_company,
                infopro_account,
                p_file_name,
                p_instance_id,
                'NEW'
            FROM
                oic_atp_user.rsi_otc_ar_invoices_infopro_stg_tbl;

        COMMIT;
        EXECUTE IMMEDIATE 'ALTER SESSION ENABLE PARALLEL DML';
        SELECT /*+ PARALLEL(4) */
            COUNT(1)
        INTO v_total_count
        FROM
            rsi_otc_ar_invoices_infopro_tbl
        WHERE
                instance_id = p_instance_id
            AND line_num != 'T';

        SELECT /*+ PARALLEL(4) */
            to_number(coalesce(MAX(subline_num), '0'))
        INTO v_trailer_record
        FROM
            rsi_otc_ar_invoices_infopro_tbl
        WHERE
                instance_id = p_instance_id
            AND line_num = 'T';

        INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
            job_name,
            filename,
            instance_id,
            status,
            error_msg,
            created_date,
            total_count,
            trailer_record
        ) VALUES (
            'RSI_INFOPRO_LOAD_DATA_'
            || upper(replace(p_instance_id, '-', '_')),
            p_file_name,
            p_instance_id,
            'SUCCESS',
            NULL,
            sysdate,
            v_total_count,
            v_trailer_record
        );

        DELETE /*+ PARALLEL(4) */ rsi_otc_ar_invoices_infopro_tbl
        WHERE
                instance_id = p_instance_id
            AND line_num = 'T';

        COMMIT;
    EXCEPTION
        WHEN OTHERS THEN
            v_errors := sqlerrm;
            ROLLBACK;
		--For Debugging
        --DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date,
                total_count,
                trailer_record
            ) VALUES (
                'RSI_INFOPRO_LOAD_DATA_'
                || upper(replace(p_instance_id, '-', '_')),
                p_file_name,
                p_instance_id,
                'FAILED',
                v_errors,
                sysdate,
                v_total_count,
                v_trailer_record
            );

            COMMIT;
            RAISE;
    END infopro_copy_data;

    PROCEDURE infopro_export_data (
        p_credential_name IN VARCHAR2,
        p_file_uri_list   IN VARCHAR2,
        p_file_name       IN VARCHAR2,
        p_instance_id     IN VARCHAR2,
        p_from_batch_num  IN NUMBER,
        p_to_batch_num    IN NUMBER
    ) IS
        v_errors CLOB;
    BEGIN
        dbms_cloud.export_data(credential_name => p_credential_name, file_uri_list => p_file_uri_list, format =>
                                                                                                               JSON_OBJECT(
                                                                                                                   'type' VALUE 'csv',
                                                                                                                   'delimiter' VALUE ',',
                                                                                                                   'singlefile' VALUE
                                                                                                                   'true'
                                                                                                               ), query => 'SELECT ORG_ID,BATCH_SOURCE_NAME,CUST_TRX_TYPE_NAME,TERM_NAME,TRX_DATE,GL_DATE,TRX_NUMBER,ORIG_SYSTEM_BILL_CUSTOMER_REF,ORIG_SYSTEM_BILL_ADDRESS_REF,ORIG_SYSTEM_BILL_CONTACT_REF,ORIG_SYS_SHIP_PARTY_REF,ORIG_SYS_SHIP_PARTY_SITE_REF,ORIG_SYS_SHIP_PTY_CONTACT_REF,ORIG_SYSTEM_SHIP_CUSTOMER_REF,ORIG_SYSTEM_SHIP_ADDRESS_REF,ORIG_SYSTEM_SHIP_CONTACT_REF,ORIG_SYS_SOLD_PARTY_REF,ORIG_SYSTEM_SOLD_CUSTOMER_REF,BILL_CUSTOMER_ACCOUNT_NUMBER,BILL_CUSTOMER_SITE_NUMBER,BILL_CONTACT_PARTY_NUMBER,SHIP_CUSTOMER_ACCOUNT_NUMBER,SHIP_CUSTOMER_SITE_NUMBER,SHIP_CONTACT_PARTY_NUMBER,SOLD_CUSTOMER_ACCOUNT_NUMBER,LINE_TYPE,DESCRIPTION,CURRENCY_CODE,CONVERSION_TYPE,CONVERSION_DATE,CONVERSION_RATE,AMOUNT,QUANTITY,QUANTITY_ORDERED,UNIT_SELLING_PRICE,UNIT_STANDARD_PRICE,INTERFACE_LINE_CONTEXT,INTERFACE_LINE_ATTRIBUTE1,INTERFACE_LINE_ATTRIBUTE2,INTERFACE_LINE_ATTRIBUTE3,INTERFACE_LINE_ATTRIBUTE4,INTERFACE_LINE_ATTRIBUTE5,INTERFACE_LINE_ATTRIBUTE6,INTERFACE_LINE_ATTRIBUTE7,INTERFACE_LINE_ATTRIBUTE8,INTERFACE_LINE_ATTRIBUTE9,INTERFACE_LINE_ATTRIBUTE10,INTERFACE_LINE_ATTRIBUTE11,INTERFACE_LINE_ATTRIBUTE12,INTERFACE_LINE_ATTRIBUTE13,INTERFACE_LINE_ATTRIBUTE14,INTERFACE_LINE_ATTRIBUTE15,PRIMARY_SALESREP_NUMBER,TAX_CODE,LEGAL_ENTITY_IDENTIFIER,ACCTD_AMOUNT,SALES_ORDER,SALES_ORDER_DATE,SHIP_DATE_ACTUAL,WAREHOUSE_CODE,UOM_CODE,UOM_NAME,INVOICING_RULE_NAME,ACCOUNTING_RULE_NAME,ACCOUNTING_RULE_DURATION,RULE_START_DATE,RULE_END_DATE,REASON_CODE_MEANING,LAST_PERIOD_TO_CREDIT,TRX_BUSINESS_CATEGORY,PRODUCT_FISC_CLASSIFICATION,PRODUCT_CATEGORY,PRODUCT_TYPE,LINE_INTENDED_USE,ASSESSABLE_VALUE,DOCUMENT_SUB_TYPE,DEFAULT_TAXATION_COUNTRY,USER_DEFINED_FISC_CLASS,TAX_INVOICE_NUMBER,TAX_INVOICE_DATE,TAX_REGIME_CODE,TAX,TAX_STATUS_CODE,TAX_RATE_CODE,TAX_JURISDICTION_CODE,FIRST_PTY_REG_NUM,THIRD_PTY_REG_NUM,FINAL_DISCHARGE_LOCATION_CODE,TAXABLE_AMOUNT,TAXABLE_FLAG,TAX_EXEMPT_FLAG,TAX_EXEMPT_REASON_CODE,TAX_EXEMPT_REASON_CODE_MEANING,TAX_EXEMPT_NUMBER,AMOUNT_INCLUDES_TAX_FLAG,TAX_PRECEDENCE,CREDIT_METHOD_FOR_ACCT_RULE,CREDIT_METHOD_FOR_INSTALLMENTS,REASON_CODE,TAX_RATE,FOB_POINT,SHIP_VIA,WAYBILL_NUMBER,SALES_ORDER_LINE,SALES_ORDER_SOURCE,SALES_ORDER_REVISION,PURCHASE_ORDER,PURCHASE_ORDER_REVISION,PURCHASE_ORDER_DATE,AGREEMENT_NAME,MEMO_LINE_NAME,DOCUMENT_NUMBER,ORIG_SYSTEM_BATCH_NAME,LINK_TO_LINE_CONTEXT,LINK_TO_LINE_ATTRIBUTE1,LINK_TO_LINE_ATTRIBUTE2,LINK_TO_LINE_ATTRIBUTE3,LINK_TO_LINE_ATTRIBUTE4,LINK_TO_LINE_ATTRIBUTE5,LINK_TO_LINE_ATTRIBUTE6,LINK_TO_LINE_ATTRIBUTE7,LINK_TO_LINE_ATTRIBUTE8,LINK_TO_LINE_ATTRIBUTE9,LINK_TO_LINE_ATTRIBUTE10,LINK_TO_LINE_ATTRIBUTE11,LINK_TO_LINE_ATTRIBUTE12,LINK_TO_LINE_ATTRIBUTE13,LINK_TO_LINE_ATTRIBUTE14,LINK_TO_LINE_ATTRIBUTE15,REFERENCE_LINE_CONTEXT,REFERENCE_LINE_ATTRIBUTE1,REFERENCE_LINE_ATTRIBUTE2,REFERENCE_LINE_ATTRIBUTE3,REFERENCE_LINE_ATTRIBUTE4,REFERENCE_LINE_ATTRIBUTE5,REFERENCE_LINE_ATTRIBUTE6,REFERENCE_LINE_ATTRIBUTE7,REFERENCE_LINE_ATTRIBUTE8,REFERENCE_LINE_ATTRIBUTE9,REFERENCE_LINE_ATTRIBUTE10,REFERENCE_LINE_ATTRIBUTE11,REFERENCE_LINE_ATTRIBUTE12,REFERENCE_LINE_ATTRIBUTE13,REFERENCE_LINE_ATTRIBUTE14,REFERENCE_LINE_ATTRIBUTE15,LINK_TO_PARENTLINE_CONTEXT,LINK_TO_PARENTLINE_ATTRIBUTE1,LINK_TO_PARENTLINE_ATTRIBUTE2,LINK_TO_PARENTLINE_ATTRIBUTE3,LINK_TO_PARENTLINE_ATTRIBUTE4,LINK_TO_PARENTLINE_ATTRIBUTE5,LINK_TO_PARENTLINE_ATTRIBUTE6,LINK_TO_PARENTLINE_ATTRIBUTE7,LINK_TO_PARENTLINE_ATTRIBUTE8,LINK_TO_PARENTLINE_ATTRIBUTE9,LINK_TO_PARENTLINE_ATTRIBUTE10,LINK_TO_PARENTLINE_ATTRIBUTE11,LINK_TO_PARENTLINE_ATTRIBUTE12,LINK_TO_PARENTLINE_ATTRIBUTE13,LINK_TO_PARENTLINE_ATTRIBUTE14,LINK_TO_PARENTLINE_ATTRIBUTE15,RECEIPT_METHOD_NAME,PRINTING_OPTION,RELATED_BATCH_SOURCE_NAME,RELATED_TRX_NUMBER,EGP_SYSTEM_ITEMS_SEG1,EGP_SYSTEM_ITEMS_SEG2,EGP_SYSTEM_ITEMS_SEG3,EGP_SYSTEM_ITEMS_SEG4,EGP_SYSTEM_ITEMS_SEG5,EGP_SYSTEM_ITEMS_SEG6,EGP_SYSTEM_ITEMS_SEG7,EGP_SYSTEM_ITEMS_SEG8,EGP_SYSTEM_ITEMS_SEG9,EGP_SYSTEM_ITEMS_SEG10,EGP_SYSTEM_ITEMS_SEG11,EGP_SYSTEM_ITEMS_SEG12,EGP_SYSTEM_ITEMS_SEG13,EGP_SYSTEM_ITEMS_SEG14,EGP_SYSTEM_ITEMS_SEG15,EGP_SYSTEM_ITEMS_SEG16,EGP_SYSTEM_ITEMS_SEG17,EGP_SYSTEM_ITEMS_SEG18,EGP_SYSTEM_ITEMS_SEG19,EGP_SYSTEM_ITEMS_SEG20,CUSTOMER_BANK_ACCOUNT_NAME,RESET_TRX_DATE_FLAG,PAYMENT_SERVER_ORDER_NUM,LAST_TRX_DEBIT_AUTH_FLAG,APPROVAL_CODE,ADDRESS_VERIFICATION_CODE,TRANSLATED_DESCRIPTION,CONS_BILLING_NUMBER,PROMISED_COMMITMENT_AMOUNT,PAYMENT_SET_ID,ORIGINAL_GL_DATE,INVOICED_LINE_ACCTG_LEVEL,OVERRIDE_AUTO_ACCOUNTING_FLAG,HISTORICAL_FLAG,DEFERRAL_EXCLUSION_FLAG,PAYMENT_ATTRIBUTES,BILLING_DATE,ATTRIBUTE_CATEGORY,ATTRIBUTE1,ATTRIBUTE2,ATTRIBUTE3,ATTRIBUTE4,ATTRIBUTE5,ATTRIBUTE6,ATTRIBUTE7,ATTRIBUTE8,ATTRIBUTE9,ATTRIBUTE10,ATTRIBUTE11,ATTRIBUTE12,ATTRIBUTE13,ATTRIBUTE14,ATTRIBUTE15,HEADER_ATTRIBUTE_CATEGORY,HEADER_ATTRIBUTE1,HEADER_ATTRIBUTE2,HEADER_ATTRIBUTE3,HEADER_ATTRIBUTE4,HEADER_ATTRIBUTE5,HEADER_ATTRIBUTE6,HEADER_ATTRIBUTE7,HEADER_ATTRIBUTE8,HEADER_ATTRIBUTE9,HEADER_ATTRIBUTE10,HEADER_ATTRIBUTE11,HEADER_ATTRIBUTE12,HEADER_ATTRIBUTE13,HEADER_ATTRIBUTE14,HEADER_ATTRIBUTE15,HEADER_GDF_ATTR_CATEGORY,HEADER_GDF_ATTRIBUTE1,HEADER_GDF_ATTRIBUTE2,HEADER_GDF_ATTRIBUTE3,HEADER_GDF_ATTRIBUTE4,HEADER_GDF_ATTRIBUTE5,HEADER_GDF_ATTRIBUTE6,HEADER_GDF_ATTRIBUTE7,HEADER_GDF_ATTRIBUTE8,HEADER_GDF_ATTRIBUTE9,HEADER_GDF_ATTRIBUTE10,HEADER_GDF_ATTRIBUTE11,HEADER_GDF_ATTRIBUTE12,HEADER_GDF_ATTRIBUTE13,HEADER_GDF_ATTRIBUTE14,HEADER_GDF_ATTRIBUTE15,HEADER_GDF_ATTRIBUTE16,HEADER_GDF_ATTRIBUTE17,HEADER_GDF_ATTRIBUTE18,HEADER_GDF_ATTRIBUTE19,HEADER_GDF_ATTRIBUTE20,HEADER_GDF_ATTRIBUTE21,HEADER_GDF_ATTRIBUTE22,HEADER_GDF_ATTRIBUTE23,HEADER_GDF_ATTRIBUTE24,HEADER_GDF_ATTRIBUTE25,HEADER_GDF_ATTRIBUTE26,HEADER_GDF_ATTRIBUTE27,HEADER_GDF_ATTRIBUTE28,HEADER_GDF_ATTRIBUTE29,HEADER_GDF_ATTRIBUTE30,LINE_GDF_ATTR_CATEGORY,LINE_GDF_ATTRIBUTE1,LINE_GDF_ATTRIBUTE2,LINE_GDF_ATTRIBUTE3,LINE_GDF_ATTRIBUTE4,LINE_GDF_ATTRIBUTE5,LINE_GDF_ATTRIBUTE6,LINE_GDF_ATTRIBUTE7,LINE_GDF_ATTRIBUTE8,LINE_GDF_ATTRIBUTE9,LINE_GDF_ATTRIBUTE10,LINE_GDF_ATTRIBUTE11,LINE_GDF_ATTRIBUTE12,LINE_GDF_ATTRIBUTE13,LINE_GDF_ATTRIBUTE14,LINE_GDF_ATTRIBUTE15,LINE_GDF_ATTRIBUTE16,LINE_GDF_ATTRIBUTE17,LINE_GDF_ATTRIBUTE18,LINE_GDF_ATTRIBUTE19,LINE_GDF_ATTRIBUTE20,BU_NAME,COMMENTS,INTERNAL_NOTES,CC_TOKEN_NUMBER,CC_EXPIRATION_DATE,CC_FIRST_NAME,CC_LAST_NAME,CC_ISSUER_CODE,CC_MASKED_NUMBER,CC_AUTH_REQUEST_ID,CC_VOICE_AUTH_CODE,HEADER_GDF_ATTRIBUTE_NUMBER1,HEADER_GDF_ATTRIBUTE_NUMBER2,HEADER_GDF_ATTRIBUTE_NUMBER3,HEADER_GDF_ATTRIBUTE_NUMBER4,HEADER_GDF_ATTRIBUTE_NUMBER5,HEADER_GDF_ATTRIBUTE_NUMBER6,HEADER_GDF_ATTRIBUTE_NUMBER7,HEADER_GDF_ATTRIBUTE_NUMBER8,HEADER_GDF_ATTRIBUTE_NUMBER9,HEADER_GDF_ATTRIBUTE_NUMBER10,HEADER_GDF_ATTRIBUTE_NUMBER11,HEADER_GDF_ATTRIBUTE_NUMBER12,HEADER_GDF_ATTRIBUTE_DATE1,HEADER_GDF_ATTRIBUTE_DATE2,HEADER_GDF_ATTRIBUTE_DATE3,HEADER_GDF_ATTRIBUTE_DATE4,HEADER_GDF_ATTRIBUTE_DATE5,LINE_GDF_ATTRIBUTE_NUMBER1,LINE_GDF_ATTRIBUTE_NUMBER2,LINE_GDF_ATTRIBUTE_NUMBER3,LINE_GDF_ATTRIBUTE_NUMBER4,LINE_GDF_ATTRIBUTE_NUMBER5,LINE_GDF_ATTRIBUTE_DATE1,LINE_GDF_ATTRIBUTE_DATE2,LINE_GDF_ATTRIBUTE_DATE3,LINE_GDF_ATTRIBUTE_DATE4,LINE_GDF_ATTRIBUTE_DATE5,FREIGHT_CHARGE,INSURANCE_CHARGE,PACKING_CHARGE,MISCELLANEOUS_CHARGE,COMMERCIAL_DISCOUNT,ENF_SEQ_DATE_CORRELATION_CODE,PAYMENT_TRXN_EXTENSION_ID,INTERFACE_STATUS,ATTRIBUTE_NUMBER1,ATTRIBUTE_NUMBER2,ATTRIBUTE_NUMBER3,ATTRIBUTE_NUMBER4,ATTRIBUTE_NUMBER5,ATTRIBUTE_DATE1,ATTRIBUTE_DATE2,ATTRIBUTE_DATE3,ATTRIBUTE_DATE4,ATTRIBUTE_DATE5,HEADER_ATTRIBUTE_NUMBER1,HEADER_ATTRIBUTE_NUMBER2,HEADER_ATTRIBUTE_NUMBER3,HEADER_ATTRIBUTE_NUMBER4,HEADER_ATTRIBUTE_NUMBER5,HEADER_ATTRIBUTE_DATE1,HEADER_ATTRIBUTE_DATE2,HEADER_ATTRIBUTE_DATE3,HEADER_ATTRIBUTE_DATE4,HEADER_ATTRIBUTE_DATE5,ADDITIONAL_LINE_CONTEXT,ADDITIONAL_LINE_ATTRIBUTE1,ADDITIONAL_LINE_ATTRIBUTE2,ADDITIONAL_LINE_ATTRIBUTE3,ADDITIONAL_LINE_ATTRIBUTE4,ADDITIONAL_LINE_ATTRIBUTE5,ADDITIONAL_LINE_ATTRIBUTE6,ADDITIONAL_LINE_ATTRIBUTE7,ADDITIONAL_LINE_ATTRIBUTE8,ADDITIONAL_LINE_ATTRIBUTE9,ADDITIONAL_LINE_ATTRIBUTE10,ADDITIONAL_LINE_ATTRIBUTE11,ADDITIONAL_LINE_ATTRIBUTE12,ADDITIONAL_LINE_ATTRIBUTE13,ADDITIONAL_LINE_ATTRIBUTE14,ADDITIONAL_LINE_ATTRIBUTE15 FROM RSI_OTC_AR_INV_INFOPRO_FBDI_TBL WHERE INSTANCE_ID = '''
                                          || p_instance_id
                                          || '''
              AND batch_num BETWEEN '
                                          || p_from_batch_num
                                          || ' AND '
                                          || p_to_batch_num);

        INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
            job_name,
            filename,
            instance_id,
            status,
            error_msg,
            created_date
        ) VALUES (
            'RSI_INFOPRO_INFOPRO_EXPORT_DATA'
            || p_from_batch_num
            || '_'
            || p_to_batch_num
            || upper(replace(p_instance_id, '-', '_')),
            p_file_name,
            p_instance_id,
            'SUCCESS',
            NULL,
            sysdate
        );

        COMMIT;
    EXCEPTION
        WHEN OTHERS THEN
            v_errors := sqlerrm;
            ROLLBACK;
		--For Debugging
        --DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
            INSERT INTO rsi_otc_ar_infopro_log_details_tbl (
                job_name,
                filename,
                instance_id,
                status,
                error_msg,
                created_date
            ) VALUES (
                'RSI_INFOPRO_INFOPRO_EXPORT_DATA'
                || p_from_batch_num
                || '_'
                || p_to_batch_num
                || upper(replace(p_instance_id, '-', '_')),
                p_file_name,
                p_instance_id,
                'FAILED',
                v_errors,
                sysdate
            );

            COMMIT;
            RAISE;
    END infopro_export_data;
--Redesign
    PROCEDURE get_exported_file (
        p_status          OUT VARCHAR2,
        p_file_name       OUT VARCHAR2,  -- Added OUT parameter for file name
        p_credential_name IN VARCHAR2,
        p_namespace_name  IN VARCHAR2,
        p_bucket_name     IN VARCHAR2,
        p_fbdi_file_name  IN VARCHAR2
    ) IS
        lv_sql VARCHAR2(4000);
        lv_url VARCHAR2(4000);
    BEGIN
    -- Construct the URL dynamically
        lv_url := 'https://objectstorage.us-ashburn-1.oraclecloud.com/n/'
                  || p_namespace_name
                  || '/b/'
                  || p_bucket_name
                  || '/o/';

    -- Construct the dynamic SQL
        lv_sql := 'SELECT MAX(object_name) FROM TABLE(DBMS_CLOUD.LIST_OBJECTS(:cred, :url)) WHERE object_name LIKE '''
                  || p_fbdi_file_name
                  || '%''';

    -- Execute the dynamic SQL and fetch the file name
        EXECUTE IMMEDIATE lv_sql
        INTO p_file_name
            USING p_credential_name, lv_url;

    -- Set status
        p_status := 'SUCCESS';
        dbms_output.put_line(p_status);
        dbms_output.put_line(p_file_name);
    EXCEPTION
        WHEN OTHERS THEN
            p_status := 'ERROR: ' || sqlerrm;
            p_file_name := NULL;
            dbms_output.put_line(p_status);
    END get_exported_file;

	-- Function to get site level payment terms
    FUNCTION get_payment_terms (
        p_bill_to_site_num VARCHAR2
    ) RETURN VARCHAR2 IS
        l_payment_terms VARCHAR2(100) := NULL;
    BEGIN
        SELECT
            payment_term
        INTO l_payment_terms
        FROM
            rsi_otc_common_cust_sites_tbl
        WHERE
                party_site_number = p_bill_to_site_num
            AND ROWNUM = 1;
			--and SITE_USE_TYPE  = 'BILL_TO';
			-- l_payment_terms := 'RSI-NET20'; -- Mapping table data has to be loaded into ATP Database from DBCS
        RETURN l_payment_terms;
    EXCEPTION
        WHEN OTHERS THEN
            l_payment_terms := NULL; -- Or set a default value
            RETURN l_payment_terms;
    END;

    FUNCTION get_ar_division (
        p_bill_to_site_num VARCHAR2
    ) RETURN VARCHAR2 IS
        l_ar_division VARCHAR2(100) := NULL;
    BEGIN
        SELECT
            customer_ar_division
        INTO l_ar_division
        FROM
            rsi_otc_common_cust_sites_tbl
        WHERE
                party_site_number = p_bill_to_site_num
            AND ROWNUM = 1;
			--and SITE_USE_TYPE  = 'BILL_TO';
			-- l_ar_division := '0000'; -- Mapping table data has to be loaded into ATP Database from DBCS
        RETURN l_ar_division;
    EXCEPTION
        WHEN OTHERS THEN
            l_ar_division := NULL; -- Or set a default value
            RETURN l_ar_division;
    END;

    FUNCTION get_invoice_by_po_type (
        p_bill_to_site_num VARCHAR2
    ) RETURN VARCHAR2 IS
        l_invoice_by_po_type VARCHAR2(100) := NULL;
    BEGIN
        SELECT
            invoice_by_po_type
        INTO l_invoice_by_po_type
        FROM
            rsi_otc_common_cust_sites_tbl
        WHERE
                party_site_number = p_bill_to_site_num
            AND ROWNUM = 1;

        RETURN l_invoice_by_po_type;
    EXCEPTION
        WHEN no_data_found THEN
            RETURN NULL; -- Return NULL if no record is found
        WHEN OTHERS THEN
            RETURN NULL; -- Return NULL on any error
    END;

    FUNCTION check_customer_exists (
        p_bill_to_account_num VARCHAR2
    ) RETURN VARCHAR2 IS
        l_bill_to_account_num VARCHAR2(100) := NULL;
    BEGIN
        SELECT
            account_number
        INTO l_bill_to_account_num
        FROM
            rsi_otc_common_cust_account_tbl
        WHERE
                account_number = p_bill_to_account_num
            AND ROWNUM = 1;

        RETURN l_bill_to_account_num;
    EXCEPTION
        WHEN no_data_found THEN
            RETURN NULL; -- Return NULL if no record is found
        WHEN OTHERS THEN
            RETURN NULL; -- Return NULL on any error
    END;

    FUNCTION check_bill_to_site_exists (
        p_bill_to_account_num VARCHAR2,
        p_bill_to_site_num    VARCHAR2
    ) RETURN VARCHAR2 IS
        l_bill_to_site_num VARCHAR2(100) := NULL;
    BEGIN
        SELECT
            party_site_number
        INTO l_bill_to_site_num
        FROM
            rsi_otc_common_cust_sites_tbl
        WHERE
                account_number = p_bill_to_account_num
            AND party_site_number = p_bill_to_site_num
            AND ROWNUM = 1;

        RETURN l_bill_to_site_num;
    EXCEPTION
        WHEN no_data_found THEN
            RETURN NULL; -- Return NULL if no record is found
        WHEN OTHERS THEN
            RETURN NULL; -- Return NULL on any error
    END;

END rsi_otc_ar_inv_transform_and_load;