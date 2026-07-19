# How I automated an SAP Fiori process without navigating the graphical interface

## Tool: 
- UiPath (because it was approved, but it works with others)

## Requirements:
- Register an RPA user with access to Fiori by Launchpad, without SSO.
  - Example: https://{{empresa}}/sap/bc/ui5_ui5/ui2/ushell/shells/abap/Fiorilaunchpad.html
- Inspect the Fiori web page using DevTools.
  - Example: Simulate operations on the Fiore page and capture the endpoints in the Network tab.
  - In the Payload tab, capture the GET and POST endpoints, including headers and the body.
  - In the example below, you would use the Fiori URL + the endpoint suffix.
  - Example: https://empresa/sap/opu/odata/sap/{{table_name}}/BPSearch?sap-client=086&$format=json
  - 
  <img width="766" height="533" alt="print_devtools_sap_fiori" src="https://github.com/user-attachments/assets/7c8b4131-b308-46a3-9d9f-328e8bc6cbeb" />
  

## How to do it
- Convert the Fiori access username and password to Base64.
  - auth_base64 = ```"Basic " & Convert.ToBase64String(System.Text.Encoding.UTF8.GetBytes(strUser & ":" & strPass))```
- Prepare an HTTP GET request to authenticate and obtain the X-CSRF-Token and the cookie containing the session ID.
- GET request header:
  - Authorization = auth_base64
  - X-CSRF-Token = "Fetch"
  - Accept = "application/json"
  - Note. Request with SSL disabled
  -
  <img width="1164" height="708" alt="image" src="https://github.com/user-attachments/assets/8c51c1f6-db08-4cfb-84d3-541d0b31df16" />


- Extract session ID and X-CSRF-Token
- Use UiPath Invoke Code (vb.net)
 - Input: dictHeaders
 - Output: session_id, x_csrf_token, session_id_name, session_id_value
```vbnet
' x-csrf-token
If dictHeaders.ContainsKey("x-csrf-token") Then
    x_csrf_token = dictHeaders("x-csrf-token").ToString().Trim()
End If

' session_id — get the cookie that contains SESSIONID
If dictHeaders.ContainsKey("Set-Cookie") Then
    Dim allCookies As String = dictHeaders("Set-Cookie")
    Dim cookieParts As String() = allCookies.Split(","c)
    Dim sessionCookie = cookieParts.FirstOrDefault(Function(c) c.ToUpper().Contains("SESSIONID"))
    If sessionCookie IsNot Nothing Then
        session_id = sessionCookie.Split(";"c)(0).Trim()
    End If
End If


If dictHeaders.ContainsKey("Set-Cookie") Then
    Dim allCookies As String = dictHeaders("Set-Cookie")
    Dim cookieParts As String() = allCookies.Split(","c)
    Dim sessionCookie = cookieParts.FirstOrDefault(Function(c) c.ToUpper().Contains("SESSIONID"))
    If sessionCookie IsNot Nothing Then
        Dim fullCookie As String = sessionCookie.Split(";"c)(0).Trim()
        ' Separates key and value
        Dim parts As String() = fullCookie.Split("="c, 2)
        session_id_name = parts(0).Trim()   ' SAP_SESSIONID_...
        session_id_value = parts(1).Trim()  ' KV61g73L...
    End If
End If
```

- POST request header:
  - Authorization = auth_base64
  - X-CSRF-Token = x_csrf_token
  - Accept = "application/json"
  - Content-Type = "application/json"
  - Note. Request with SSL disabled, and now we have added the x_csrf_token variable.
  -

<img width="1236" height="709" alt="image" src="https://github.com/user-attachments/assets/42e3d7d6-7db2-4335-8fc1-0b0889541b0c" />

<img width="1122" height="291" alt="image" src="https://github.com/user-attachments/assets/5e49aa1c-5a58-46ab-b592-8e5ffafcba31" />




  

