The `GetCustomer`function should retrieve a single Customer given its customer code from an entity. 

## Declaration
### `C#` 

```c#
public Customer GetCustomer(string token, string customerCode)
```
 
### Parameter List

<table>
<tr><th>Parameter</th><th>Type</th><th>Description</th></tr>
<tr><td>token</td><td>String</td><td>The session token retrieved during authentication.</td></tr>
<tr><td>customerCode</td><td>string</td><td>The code of the customer to retrieve.</td></tr>
</table>

## See Also

[[Customer]]