# EBS Payee IDs

| Details | Payment information keys (should be sent with the same order) | PayeeName | payeeId |
| --- | --- | --- | --- |
|  | 1. MPHONE | Zain Top Up | 0010010001 |
|  | 1. MPHONE | Zain Bill payment | 0010010002 |
|  | 1. MPHONE | MTN Top Up | 0010010003 |
|  | 1. MPHONE | MTN Bill Payment | 0010010004 |
|  | 1. MPHONE | Sudani Top Up | 0010010005 |
| MPHONE field allows any digits since it include payment for both phone numbers and Broadband service numbers. No certain format, length or prefix. | 1. MPHONE | Sudani Bill payment | 0010010006 |
|  | 1. METER | NEC | 0010020001 |
| Student seat number | 1. SETNUMBER | Higher Education | 0010030002 |
| Student course ID, see Appendix I: Payee-Specific Payment Details | 2. STUDCOURSEID |  |  |
| Student form kind, see Appendix I: Payee-Specific Payment Details | 3. STUDFORMKIND |  |  |
| 1. Customs invoice to be paid (رقم البوليصة).2. رقم المخلص | 1. BANKCODE 2. DECLARANTCODE | Customs | 0010030003 |
| Student name, only English chars are allowed | 1. STUCNAME | Higher Education Arab | 0010030004 |
| Student phone, 10 digits starting with 09 or 01 | 2. STUCPHONE |  |  |
| Student course ID, see Appendix I: Payee-Specific Payment Details | 3. STUDCOURSEID |  |  |
| Student form kind, see Appendix I: Payee-Specific Payment Details | 4. STUDFORMKIND |  |  |
| Currently use the static value “2” for bill inquiry and “6” for payment | 1. SERVICEID | Government Payment | 0010050001 |
| Government invoice to be paid | 2. INVOICENUMBER |  |  |
| Customer phone number | 3. PHONENUMBER |  |  |
| The type of Bashair entity used for the transaction, see Appendix I: Bashair entity Types | REFTYPE | Bashair Petroleum | 0010060002 |
| REFVALUE: Bashair Card, Account or Station numbers, according to REFTYPE value | REFVALUE |  |  |
| Consists of 2 parts:
Part One: The first five digits contain SADDID biller service code (ex: 11001). Which is formatted as:
• First two digits contain service subcategory, see Appendix I 
• Last three digits contain the service id within the service subcategory. See Appendix I to know the available subcategories.
Part Two: The last digits (variant 15 from digit 6 to 20) contains the actual customer biller service reference (ex: 123454321876587). | SERVICEREFERENCE | SADDID Biller | 0010060003 |
| Service reference, same as above | SERVICEREFERENCE | SADDID Biller MP_2 | 0010060004 |
| Service reference, same as above | SERVICEREFERENCE | SADDID Biller MP_6 | 0010060005 |
|  | 1.customerBillerRef | E-Invoice | 0055555555 |
|  | 1.customerBillerRef | IATA Payments | 0010017801 |
|  | customerBillerRef | DAL Biller | 0055555556 |