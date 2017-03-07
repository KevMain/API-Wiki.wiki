Structure of an invoice line. Each invoice can have several lines.

## InvoiceLine

`InvoiceLine members`

<table>
<tr><th>Name </th><th>Type</th><th>Description</th><th>Constraints</th></tr>
<tr><td>Description</td><td>String</td><td>The line description.</td>
<td></td></tr>
<tr><td>DepartmentCode</td><td>String</td><td>The line department code.</td>
<td></td></tr>
<tr><td>CostCentre</td><td>String</td><td>The line cost centre.</td>
<td></td></tr>
<tr><td>NominalCode</td><td>String</td><td>The nominal account code.</td> 
<td></td></tr>
<tr><td>NetAmount</td><td>Decimal</td><td>The net amount of the line.</td>  
<td></td></tr>
<tr><td>GrossAmount</td><td>Decimal</td><td>The gross amount of the line.</td>  
<td></td></tr>  
<tr><td>TaxCode</td><td>String</td><td>The tax code that will be applied to the line.</td>  
<td></td></tr>
<tr><td>PupilAccountCode</td><td>String</td><td>The pupil account code that will be applied to the line.</td>  
<td></td></tr>
</table>