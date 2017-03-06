Represents an invoice in the iSAMS system.
 
## Invoice
`Invoice members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>CustomerCode</td><td>String</td><td>The unique customer code for the customer on the invoice.</td><td></td></tr></td></tr>
<tr><td>Description</td><td>String</td><td>The invoice description.</td><td></td></tr></td></tr>
<tr><td>ExternalReference</td><td>String</td><td>The invoice external reference.</td><td></td></tr></td></tr>
<tr><td>ExchangeRate</td><td>String</td><td>The exchange rate between the customer currency and the base currency.</td><td></td></tr></td></tr>
<tr><td>InvoiceDate</td><td>String</td><td>The invoice date.</td><td></td></tr></td></tr>
<tr><td>Lines</td><td>InvoiceLine</td><td>The array of lines making up the invoice.</td><td></td></tr></td></tr>
</table>

## See Also
Concepts
* [[InvoiceLine]]