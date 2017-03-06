Structure of an invoice line. Each invoice can have several lines.

## InvoiceLine

`InvoiceLine members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>Description</td><td>String</td><td>The line description.</td>
<td></td></tr>
<tr><td>DepartmentID</td><td>String</td><td>The line department ID.</td>
<td></td></tr>
<tr><td>GLAccountCode</td><td>String</td><td>GL account code that the Net posting line will hit.</td> 
<td></td></tr>
<tr><td>NetAmount</td><td>Decimal</td><td>The net amount of the line.</td>  
<td></td></tr> 
<tr><td>TaxCode</td><td>String</td><td>The tax code that will be applied to the line.</td>  
<td></td></tr> 
<tr><td>TaxRate</td><td>Decimal</td><td>The line tax rate. The tax rate is independent from the tax code.</td>
<td></td></tr>
</table>