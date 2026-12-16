---
document type: cmdlet
external help file: SqlServerConfiguration-Help.xml
HelpUri: https://github.com/netsec4u/SqlServerConfiguration/blob/main/docs/Copy-DatabaseCertificate.md
Locale: en-US
Module Name: SqlServerConfiguration
ms.date: 12/05/2026
PlatyPS schema version: 2024-05-01
title: Copy-DatabaseCertificate
---

# Copy-DatabaseCertificate

## SYNOPSIS

Copies a database certificate.

## SYNTAX

### SourceDatabaseName_TargetDatabaseName (Default)

```
Copy-DatabaseCertificate
  -SourceServerInstance <string>
  -SourceDatabaseName <string>
  -TargetServerInstance <string>
  -TargetDatabaseName <string>
  -CertificateName <string>
  [-PrivateKeyDecryptionPassword <securestring>]
  [-WhatIf]
  [-Confirm]
```

### SourceDatabaseName_TargetDatabaseObject

```
Copy-DatabaseCertificate
  -SourceServerInstance <string>
  -SourceDatabaseName <string>
  -TargetDatabaseObject <Database>
  -CertificateName <string>
  [-PrivateKeyDecryptionPassword <securestring>]
  [-WhatIf]
  [-Confirm]
```

### SourceDatabaseObject_TargetDatabaseObject

```
Copy-DatabaseCertificate
  -SourceDatabaseObject <Database>
  -TargetDatabaseObject <Database>
  -CertificateName <string>
  [-PrivateKeyDecryptionPassword <securestring>]
  [-WhatIf]
  [-Confirm]
```

### SourceDatabaseObject_TargetDatabaseName

```
Copy-DatabaseCertificate
  -SourceDatabaseObject <Database>
  -TargetServerInstance <string>
  -TargetDatabaseName <string>
  -CertificateName <string>
  [-PrivateKeyDecryptionPassword <securestring>]
  [-WhatIf]
  [-Confirm]
```

## ALIASES

This cmdlet has the following aliases:
  None

## DESCRIPTION

Copies a certificate from one database to another.

## EXAMPLES

### Example 1

```powershell
Copy-DatabaseCertificate -SourceServerInstance 'Server1' -SourceDatabaseName 'DB1' -TargetServerInstance 'Server2' -TargetDatabaseName 'DB2' -CertificateName 'Cert1'
```

Copies Cert1 from DB1 on Server1 to database DB2 on Server2.

### Example 2

```powershell
$DatabaseObject = Get-SmoDatabaseObject -ServerInstance 'Server2' -DatabaseName DB2
Copy-DatabaseCertificate -SourceServerInstance 'Server1' -SourceDatabaseName 'DB1' -TargetDatabaseObject $DatabaseObject -CertificateName 'Cert1'
```

Copies Cert1 from DB1 on Server1 to DB2 using the database object.

### Example 3

```powershell
$DatabaseObject = Get-SmoDatabaseObject -ServerInstance 'Server2' -DatabaseName DB2
Copy-DatabaseCertificate -SourceDatabaseObject $DatabaseObject -TargetServerInstance 'Server2' -TargetDatabaseName 'DB2' -CertificateName 'Cert1'
```

Copies Cert1 using database object from source to copy to DB2 on Server2.

### Example 4

```powershell
$DatabaseObject1 = Get-SmoDatabaseObject -ServerInstance 'Server1' -DatabaseName DB1
$DatabaseObject2 = Get-SmoDatabaseObject -ServerInstance 'Server2' -DatabaseName DB2
Copy-DatabaseCertificate -SourceDatabaseObject $DatabaseObject1 -TargetDatabaseObject $DatabaseObject2 -CertificateName 'Cert1'
```

Copies Cert1 between two database objects.

## PARAMETERS

### -CertificateName

Specifies the certificate name to copy.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Confirm

Prompts you for confirmation before running the cmdlet.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: ''
SupportsWildcards: false
Aliases:
- cf
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -PrivateKeyDecryptionPassword

Specifies the password to decrypt the private key.

```yaml
Type: System.Security.SecureString
DefaultValue: ''
SupportsWildcards: false
Aliases:
- DecryptionPassword
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -SourceDatabaseName

Specifies the source database name.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: SourceDatabaseName_TargetDatabaseObject
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: SourceDatabaseName_TargetDatabaseName
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -SourceDatabaseObject

Specifies the source database object.

```yaml
Type: Microsoft.SqlServer.Management.Smo.Database
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: SourceDatabaseObject_TargetDatabaseObject
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: SourceDatabaseObject_TargetDatabaseName
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -SourceServerInstance

Specifies source server instance.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: SourceDatabaseName_TargetDatabaseObject
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: SourceDatabaseName_TargetDatabaseName
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -TargetDatabaseName

Specifies the target database name.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: SourceDatabaseObject_TargetDatabaseName
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: SourceDatabaseName_TargetDatabaseName
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -TargetDatabaseObject

Specifies the target database object.

```yaml
Type: Microsoft.SqlServer.Management.Smo.Database
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: SourceDatabaseObject_TargetDatabaseObject
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: SourceDatabaseName_TargetDatabaseObject
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -TargetServerInstance

Specifies the target server instance.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: SourceDatabaseObject_TargetDatabaseName
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: SourceDatabaseName_TargetDatabaseName
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -WhatIf

Runs the command in a mode that only reports what would happen without performing the actions.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: ''
SupportsWildcards: false
Aliases:
- wi
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable,
-InformationAction, -InformationVariable, -OutBuffer, -OutVariable, -PipelineVariable,
-ProgressAction, -Verbose, -WarningAction, and -WarningVariable. For more information, see
[about_CommonParameters](https://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void



## NOTES



## RELATED LINKS



