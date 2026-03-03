
/* *********************************************************************
--
-- Source Code Control Hdr  :
-- File name                : DM_10_ReceivingReceiptImport_RCV_HEADERS_INTERFACE
-- Author                   : Maalavica R
-- Date                     : 16-OCT-2020
--
-- Description: This script is to extract AP Invoice Headers Data. 
--
-- Usage: Run this File from TOAD/SQL Developer Tool
--
-- Notes: Pass appropriate values in the below parameters/columns
-- 
--
-- Change History Information
--  --------------------------
-- Version   Date         Author                   Change Reference / Description
-------     ---------    --------------            ------------------------------
--  1.0	   16-OCT-2020	Maalavica R			Initial                                    
--
-- *********************************************************************/
SELECT DISTINCT
    rsh.shipment_header_id                                  "Header Interface Number",
    rsh.receipt_source_code                                 "Receipt Source Code",
    rsh.asn_type                                            "ASN Type",
    'NEW'                                                   "Transaction Type",
    rsh.notice_creation_date                                "Notice Creation Date",
    rsh.shipment_num                                        "Shipment Number",
    rsh.receipt_num                                         "Receipt Number",
    asp.vendor_name                                         "Supplier Name",
    asp.segment1                                            "Supplier Number",
    asps.vendor_site_code                                   "Supplier Site Code",
    NULL                                                    "From Organization Code",
       --mp.organization_code "From Organization Code",
           mp1.organization_code                                   "Ship-to Organization Code",
    (
        SELECT
            location_code
        FROM
            hr_locations
        WHERE
            location_id = rsh.ship_to_location_id
    )                                                       "Location Code",
    rsh.bill_of_lading                                      "Bill of Lading",
    rsh.packing_slip                                        "Packing Slip",
    to_date(rsh.shipped_date, 'YYYY/MM/DD')                  "Shipped Date",
    rsh.freight_carrier_code                                "Carrier Name",
    to_date(rsh.expected_receipt_date, 'YYYY/MM/DD')         "Expected Receipt Date",
    rsh.num_of_containers                                   "Number of Containers",
    rsh.waybill_airbill_num                                 "Waybill",
    rsh.comments                                            "Comments",
    rsh.gross_weight                                        "Gross Weight",
    rsh.gross_weight_uom_code                               "Gross Weight UOM",
    rsh.net_weight                                          "Net Weight",
    rsh.net_weight_uom_code                                 "Net Weight UOM",
    rsh.tar_weight                                          "Tar Weight",
    rsh.tar_weight_uom_code                                 "Tar Weight UOM",
    rsh.packaging_code                                      "Packaging Code",
    rsh.carrier_method                                      "Carrier Method",
    rsh.carrier_equipment                                   "Carrier Equipment",
    rsh.special_handling_code                               "Special Handling Code",
    rsh.hazard_code                                         "Hazard Code",
    rsh.hazard_class                                        "Hazard Class",
    rsh.hazard_description                                  "Hazard Description",
    rsh.freight_terms                                       "Freight Terms",
    rsh.freight_bill_number                                 "Freight Bill Number",
    rsh.invoice_num                                         "Invoice Number",
    to_date(rsh.invoice_date, 'YYYY/MM/DD')                  "Invoice Date",
    rsh.invoice_amount                                      "Total Invoice Amount",
    rsh.tax_name,
    rsh.tax_amount,
    rsh.freight_amount,
    rsh.currency_code,
    rsh.conversion_rate_type,
    rsh.conversion_rate,
    rsh.conversion_date,
    (
        SELECT
            name
        FROM
            ap_terms_tl
        WHERE
            term_id = rsh.payment_terms_id
    )                                                       "Payment Terms Name",
    (
        SELECT
            paaf.full_name
        FROM
            per_all_people_f paaf
        WHERE
                person_id = rsh.employee_id
            AND sysdate BETWEEN paaf.effective_start_date AND paaf.effective_end_date
    )                                                       "Employee Name",
    trunc(rsh.creation_date)                                "Transaction Date",
    (
        SELECT
            hca.account_number
        FROM
            hz_cust_accounts hca
        WHERE
            cust_account_id = rsh.customer_id
    )                                                       "Customer Account Number",
    (
        SELECT
            hp.party_name
        FROM
            hz_parties        hp,
            hz_cust_accounts  hca
        WHERE
                hp.party_id = hca.party_id
            AND hca.cust_account_id = rsh.customer_id
    )                                                       "Customer Name",
    (
        SELECT
            hp.party_number
        FROM
            hz_parties        hp,
            hz_cust_accounts  hca
        WHERE
                hp.party_id = hca.party_id
            AND hca.cust_account_id = rsh.customer_id
    )                                                       "Customer Number",
    (
        SELECT
            name
        FROM
            hr_operating_units
        WHERE
            organization_id = ph.org_id
    )                                                       "Business Unit",
    NULL                                                    "Logistics Out Cust Party Name",
    NULL                                                    "Receipt Advice Number",
    NULL                                                    "Receipt Advice Document Code",
    NULL                                                    "Receipt Adv Document Number",
    NULL                                                    "Receipt Adv Document Revision",
    NULL                                                    "Receipt Doc Revision Date",
    NULL                                                    "Receipt Doc Last Update Date",
    NULL                                                    "Receipt Out Contact Name",
    NULL                                                    "Receipt Adv Supplier Site Name",
    NULL                                                    "Receipt Adv Notes to Receiver",
    NULL                                                    "Receipt Adv Source System Name",
    rsh.attribute_category                                  "Attribute Category",
    rsh.attribute1                                          "Attribute1",
    rsh.attribute2                                          "Attribute2",
    rsh.attribute3                                          "Attribute3",
    rsh.attribute4                                          "Attribute4",
    rsh.attribute5                                          "Attribute5",
    rsh.attribute6                                          "Attribute6",
    rsh.attribute7                                          "Attribute7",
    rsh.attribute8                                          "Attribute8",
    rsh.attribute9                                          "Attribute9",
    rsh.attribute10                                         "Attribute10",
    rsh.attribute11                                         "Attribute11",
    rsh.attribute12                                         "Attribute12",
    rsh.attribute13                                         "Attribute13",
    rsh.attribute14                                         "Attribute14",
    rsh.attribute15                                         "Attribute15",
    NULL                                                    "Attribute16",
    NULL                                                    "Attribute17",
    NULL                                                    "Attribute18",
    NULL                                                    "Attribute19",
    NULL                                                    "Attribute20",
    NULL                                                    "Attribute_Number1",
    NULL                                                    "Attribute_Number2",
    NULL                                                    "Attribute_Number3",
    NULL                                                    "Attribute_Number4",
    NULL                                                    "Attribute_Number5",
    NULL                                                    "Attribute_Number5",
    NULL                                                    "Attribute_Number6",
    NULL                                                    "Attribute_Number7",
    NULL                                                    "Attribute_Number8",
    NULL                                                    "Attribute_Number9",
    NULL                                                    "Attribute_Number10",
    NULL                                                    "Attribute_Date1",
    NULL                                                    "Attribute_Date2",
    NULL                                                    "Attribute_Date3",
    NULL                                                    "Attribute_Date4",
    NULL                                                    "Attribute_Date5",
    NULL                                                    "Attribute_Timestamp1",
    NULL                                                    "Attribute_Timestamp2",
    NULL                                                    "Attribute_Timestamp3",
    NULL                                                    "Attribute_Timestamp4",
    NULL                                                    "Attribute_Timestamp5"
    ,NULL                                                       "GL_DATE"
    ,NULL                                                       "RECEIPT_HEADER_ID"

FROM
    rcv_shipment_headers   rsh,
    rcv_shipment_lines     rsl--,mtl_parameters mp,
    ,
    mtl_parameters         mp1,
    po_headers_all         ph,
    po_lines_all           pl,
    po_line_locations_all  pll,
    po_distributions_all   pd,
    ap_suppliers           asp,
    ap_supplier_sites_all  asps
WHERE
        1 = 1
    AND rsh.shipment_header_id = rsl.shipment_header_id
    AND rsh.ship_to_org_id = mp1.organization_id
    AND ph.po_header_id = pl.po_header_id
    AND ph.po_header_id = rsl.po_header_id
    AND pl.po_line_id = rsl.po_line_id
    AND pll.line_location_id = rsl.po_line_location_id
    AND pd.po_distribution_id = rsl.po_distribution_id
    AND pl.po_line_id = pll.po_line_id
    AND ph.po_header_id = pll.po_header_id
    AND pll.line_location_id = pd.line_location_id
    AND pl.po_line_id = pd.po_line_id
    AND ( ph.closed_code IS NULL
          OR ph.closed_code NOT IN ( 'FINALLY CLOSED', 'CLOSED' ) )
    AND rsh.vendor_id = asp.vendor_id
    AND nvl(pl.cancel_flag, 'N') = 'N'
    AND ( pl.closed_code IS NULL
          OR pl.closed_code NOT IN ( 'FINALLY CLOSED', 'CLOSED' ) )
    AND ph.type_lookup_code IN ( 'STANDARD' )
    AND nvl(ph.cancel_flag, 'N') = 'N'
    AND ph.authorization_status IN ( 'APPROVED', 'PRE-APPROVED' )
    AND pll.closed_code IN ( 'OPEN', 'CLOSED FOR INVOICE' )
    AND rsh.vendor_site_id = asps.vendor_site_id
    AND asp.vendor_id = asps.vendor_id
    AND TRUNC(SYSDATE) BETWEEN NVL(asp.start_date_active,TRUNC(SYSDATE)-1)
                          AND NVL(asp.end_date_active , TRUNC(SYSDATE)+1) 
AND TRUNC (NVL (asps.inactive_date, SYSDATE+1))    >= TRUNC (SYSDATE) 
    AND pll.quantity > pll.quantity_billed;
/