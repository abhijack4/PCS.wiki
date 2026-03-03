
/* *********************************************************************
--
-- Source Code Control Hdr  :
-- File name                : DM_10_ReceivingReceiptImport_RCV_TRANSACTIONS_INTERFACE
-- Author                   : 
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
--  1.0	   16-OCT-2020				Initial                                    
--
-- *********************************************************************/
SELECT
    transaction_id            "Interface Line Number",
  --rsh.transaction_type ,

    'RECEIVE'                 "Transaction Type",
    'DELIVER'                 "Auto Transact Code",
    rt.transaction_date,
    'PO'                      "Source Document Code",
    'VENDOR'                  "Receipt Source Code",
    rsh.shipment_header_id,
    NULL                      "Parent Transaction Id",
    NULL                      "Parent Interface Line Number",
    ''                        organization_code,
    (
        SELECT
            segment1
        FROM
            mtl_system_items_b msi
        WHERE
                msi.inventory_item_id = rsl.item_id
            AND msi.organization_id = mp.organization_id
    )                         "Item Number",
    rsl.item_description      "Item Description",
    NULL                      "Item Revision",
    ph.segment1               "Document Number",
    pl.line_num               "Document Line Number",
    pll.shipment_num          "Document Schedule Number",
    pd.distribution_num       "Document Distribution Number",
    ''                        "Business Unit",
    NULL                      "Shipment Number",
    NULL                      "Expected Receipt Date",
    rt.subinventory           "Sub Inventory",
    NULL                      "Locator",
    round((pll.quantity - pll.quantity_billed), 2) quantity,
    rt.unit_of_measure,
    NULL                      "Primary Quantity",
    NULL                      "Primary UOM",
    NULL                      "Secondary Quantity",
    NULL                      "Secondary UOM",
    NULL                      "Supplier Name",
    NULL                      "Supplier Number",
    NULL                      "Supplier Site Code",
    NULL                      "Customer Name",
    NULL                      "Customer Number",
    NULL                      "Customer Account Number",
    NULL                      "Ship To Location Code",
    NULL                      "Location Code",
    NULL                      "Reason Name",
    NULL                      "Deliver to Person Name",
    NULL                      "Deliver to Location Code",
    NULL                      "Receipt Exception Flag",
    NULL                      "Routing Header ID",
    NULL                      "Destination Type Code",
    NULL                      "Interface Source Code",
    NULL                      "Interface Source Line ID",
    NULL                      "Amount",
    NULL                      "Currency Code",
    rsh.conversion_rate_type,
    rsh.conversion_rate,
    rsh.conversion_date,
    NULL                      "Inspection Status Code",
    NULL                      "Inspection Quality Code",
    NULL                      "From Organization Code",
    NULL                      "From Subinventory",
    NULL                      "From Locator",
    NULL                      "Carrier Name",
    NULL                      "Bill Of Lading",
    NULL                      "Packing Slip",
    NULL                      "Shipped Date",
    NULL                      "Number of Containers",
    NULL                      "Waybill",
    NULL                      "RMA Reference",
    NULL                      "Comments",
    NULL                      "Truck Number",
    NULL                      "Container Number",
    NULL                      "Substitute Item Number",
    NULL                      "Notice Unit Price",
    NULL                      "Item Category",
    NULL                      "Intransit Own Org Code",
    NULL                      "Routing Name",
    NULL                      "Barcode Label",
    NULL                      "Country of Origin Code",
    NULL                      "Create Debit Memo Flag",
    NULL                      "Source Packing Unit",
    NULL                      "Transfer Packing Unit",
    NULL                      "Packing Unit Group Number",
    NULL                      "ASN Line Number",
    NULL                      "Employee Name",
    NULL                      "Source Transaction Number",
    NULL                      "Parent Source Trans Number",
    NULL                      "Parent Interface Trans Id",
    NULL                      "Matching Basis",
    NULL                      "Receipt Advice Party Name",
    NULL                      "Receipt Adv Document Number",
    NULL                      "Receipt Adv Doc Line Number",
    NULL                      "Receipt Adv Notes to Receiver",
    NULL                      "Receipt Adv Vendor Site",
    rsh.attribute_category    "Attribute Category",
    rsh.attribute1            "Attribute1",
    rsh.attribute2            "Attribute2",
    rsh.attribute3            "Attribute3",
    rsh.attribute4            "Attribute4",
    rsh.attribute5            "Attribute5",
    rsh.attribute6            "Attribute6",
    rsh.attribute7            "Attribute7",
    rsh.attribute8            "Attribute8",
    rsh.attribute9            "Attribute9",
    rsh.attribute10           "Attribute10",
    rsh.attribute11           "Attribute11",
    rsh.attribute12           "Attribute12",
    rsh.attribute13           "Attribute13",
    rsh.attribute14           "Attribute14",
    rsh.attribute15           "Attribute15",
    NULL                      "Attribute16",
    NULL                      "Attribute17",
    NULL                      "Attribute18",
    NULL                      "Attribute19",
    NULL                      "Attribute20",
    NULL                      "Attribute_Number1",
    NULL                      "Attribute_Number2",
    NULL                      "Attribute_Number3",
    NULL                      "Attribute_Number4",
    NULL                      "Attribute_Number5",
    NULL                      "Attribute_Number6",
    NULL                      "Attribute_Number7",
    NULL                      "Attribute_Number8",
    NULL                      "Attribute_Number9",
    NULL                      "Attribute_Number10",
    NULL                      "Attribute_Date1",
    NULL                      "Attribute_Date2",
    NULL                      "Attribute_Date3",
    NULL                      "Attribute_Date4",
    NULL                      "Attribute_Date5",
    NULL                      "Attribute_Timestamp1",
    NULL                      "Attribute_Timestamp2",
    NULL                      "Attribute_Timestamp3",
    NULL                      "Attribute_Timestamp4",
    NULL                      "Attribute_Timestamp5",
    NULL                      "Consigned Flag",
    NULL                      "Sold to Legal Entity",
    NULL                      "Consumed Quantity",
    NULL                      "Default Taxation Country",
    NULL                      "Trx Business Category",
    NULL                      "Document Fiscal Classification",
    NULL                      "User Defined Fisc Class",
    NULL                      "Product Fisc Classification",
    NULL                      "Intended Use",
    NULL                      "Product Category",
    NULL                      "Tax Classification Code",
    NULL                      "Product Type",
    NULL                      "First Party Number",
    NULL                      "Third Party Number",
    NULL                      "Tax Invoice Number",
    NULL                      "Tax Invoice Date",
    NULL                      "Final Discharge Location Code",
    NULL                      "Assessable Value",
    NULL                      "Physical Return Required"
   ,NULL "External Packing Unit"
   ,NULL "E-Way Bill"
   ,NULL "E-Way Bill Date"

FROM
    rcv_transactions       rt,
    mtl_parameters         mp,
    rcv_shipment_lines     rsl,
    rcv_shipment_headers   rsh,
    po_headers_all         ph,
    po_lines_all           pl,
    po_line_locations_all  pll,
    po_distributions_all   pd,
    ap_suppliers           asp,
    ap_supplier_sites_all  asps
    where 1=1
AND rt.vendor_id = asp.vendor_id
    AND asp.vendor_id = asps.vendor_id
        AND ph.vendor_site_id = asps.vendor_site_id
            AND trunc(sysdate) BETWEEN nvl(asp.start_date_active, trunc(sysdate) - 1) AND nvl(asp.end_date_active, trunc(sysdate) +
            1)
                AND trunc(nvl(asps.inactive_date, sysdate + 1)) >= trunc(sysdate)
                    AND rt.organization_id = mp.organization_id
                        AND rt.shipment_header_id = rsh.shipment_header_id
                            AND rt.shipment_line_id = rsl.shipment_line_id
                                AND rsl.shipment_header_id = rsh.shipment_header_id
                                    AND rt.destination_type_code = 'RECEIVING'
                                        AND rt.transaction_type = 'RECEIVE'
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
                                                                                      OR ph.closed_code NOT IN ( 'FINALLY CLOSED',
                                                                                      'CLOSED' ) )
                                                                                    AND nvl(pl.cancel_flag, 'N') = 'N'
                                                                                        AND ( pl.closed_code IS NULL
                                                                                              OR pl.closed_code NOT IN ( 'FINALLY CLOSED',
                                                                                              'CLOSED' ) )
                                                                                            AND ph.type_lookup_code IN ( 'STANDARD' )
                                                                                                AND nvl(ph.cancel_flag, 'N') = 'N'
                                                                                                    AND ph.authorization_status IN (
                                                                                                    'APPROVED' )
                                                                                                        AND pll.closed_code IN ( 'OPEN',
                                                                                                        'CLOSED FOR INVOICE' )
                                                                                                        and pll.quantity>pll.quantity_billed;
/