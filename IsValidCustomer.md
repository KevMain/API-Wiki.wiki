The `IsValidCustomer` function should take a customer code and return if the customer exists in the external system or not. 

## Declaration
### `C#` 

```c#
public bool IsValidCustomer(string token, string customerCode)
```
 
### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>customerCode</td><td>string</td><td>The code of the customer to retrieve.</td></tr>
</table>
