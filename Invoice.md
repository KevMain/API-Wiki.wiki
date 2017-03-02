Represents an invoice in the iSAMS system.
 
## Invoice
`Invoice members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>CustomerCode</td><td>String</td><td>The unique customer code for the customer on the invoice.</td><td></td></tr></td></tr>
<tr><td>Description</td><td>String</td><td></td><td>Get/Set the invoice description.</td></tr></td></tr>
<tr><td>ExternalReference</td><td>String</td><td></td><td>Get/Set the invoice external reference.</td></tr></td></tr>
<tr><td>ExchangeRate</td><td>String</td><td></td><td>Get/Set the exchange rate between the customer currency and the base currency.</td></tr></td></tr>
<tr><td>InvoiceDate</td><td>String</td><td></td><td>Get/Set the invoice date.</td></tr></td></tr>
<tr><td>Lines</td><td>InvoiceLine</td><td></td><td>Get the array of lines making up the invoice.</td></tr></td></tr>
</table>

## See Also
Concepts
* [[InvoiceLine]]